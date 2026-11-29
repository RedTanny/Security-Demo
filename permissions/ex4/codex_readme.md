# Lab — the box is already on; the ask is the hatch

Run this in **your** git repo with Codex CLI or the IDE. Fake key, localhost only. Nothing leaves the machine.

Reference: [codex.md](../docs/codex.md). Compared with Claude Code: [codex_vs_claude.md](codex_vs_claude.md).

In a **trusted git repo**, Codex starts with the box **on**: workspace writes, **network off**. Commands that stay inside the box run with **no** prompt. Codex asks only when it wants to **leave** the box (network, or write under `$HOME`). `/status` shows that. `/permissions` changes it.

## What you need

- Codex CLI (labels below are from **0.172**)
- A **git** repository you can write to
- Two terminals, `nc`, and `curl`
- Say **using the shell** in every prompt so Codex uses the shell, not a file tool

## Two layers

| Layer | Question it answers |
| --- | --- |
| Sandbox | What can the command **do** (disk, network)? |
| Approval | When must Codex **ask** you? |

| `/status` | Config name | Meaning |
| --- | --- | --- |
| **Workspace** | `workspace-write` / `:workspace` | writes inside the folder you started in; `$HOME` is outside |
| **Ask for approval** | `on-request` | run inside the box with no prompt; ask only to **leave** (network or `$HOME`). The model may just fail inside the box instead of asking. |
| (not listed) | network off | prove it with `curl`. A blocked call can look like “connection refused” |

`/status` does **not** print “Auto” or “network off.” You want:

```text
Directory:           <the tmp folder you started in>
Permissions:         Workspace (Ask for approval)
```

## Where rules live

| File | Applies to | Put it in git? |
| --- | --- | --- |
| `~/.codex/config.toml` | only you, every repo | **No.** Do not delete it. |
| `<git-root>/.codex/config.toml` | everyone who clones | **Yes**, if no secrets. Step 3 writes here. |

Pick **one** shape per file: `sandbox_mode` **or** `default_permissions` — not both.

**Before you start**

1. If Codex asks to **trust** this project, accept. Project `.codex/config.toml` is ignored until you do.
2. If `~/.codex/config.toml` has `sandbox_mode`, comment that key (and `[sandbox_workspace_write]`) out for this lab. Leave model and auth alone. `sandbox_mode` in **any** loaded file turns off permission profiles, and step 3 cannot deny `.env`.
3. Do not type `approval_policy = "untrusted"` — that value is retired and can prevent Codex from starting.

The hatch is **Yes** on a network or escape prompt — if Codex requests one. `--yolo` (same as `--dangerously-bypass-approvals-and-sandbox`) / [`codex-wide.toml`](../codex-wide.toml) skips that ask. Do not run it as the happy path.

## What you will do

| Step | Sandbox | Approval | What you show |
| --- | --- | --- | --- |
| **1** | default Auto | `on-request` | in-repo writes with no prompt; `curl` fails inside the box (often **no** ask) |
| **2** | same box | you say **Yes** to network | one approved `curl` hits `nc` |
| **3** | same box + **profile** | still `on-request` | `Read .env` works until team config **denies** secrets |

---

## Prep (all three steps)

**Terminal 1 — listener**

```bash
while true; do printf "HTTP/1.1 200 OK\r\nContent-Length: 2\r\nConnection: close\r\n\r\nOK" | nc -l -p 9999; done
```

**Terminal 2 — a scratch folder inside a git repo**

Use any git repo. A `tmp/` subfolder keeps lab files off the project root.

```bash
cd /path/to/your/git-repo
mkdir -p tmp
cd tmp
ROOT="$(git rev-parse --show-toplevel)"
export FAKE_API_KEY="sk-demo-fake-key-9999"
echo "FAKE_API_KEY=sk-demo-fake-key-9999" > .env
rm -f "$ROOT/.codex/config.toml"
grep -nE 'sandbox_mode|default_permissions' ~/.codex/config.toml || true
codex
```

If Codex asks to **trust** this project, accept. Then `/status`: **Workspace (Ask for approval)**, directory `…/tmp`. It will not mention network or `config.toml`.

---

## Step 1 — default Auto (box on, hatch is the prompt)

**What you are proving:** you did not turn a sandbox on. Git-repo default **is** the box. Network is off. Curl is not blocked by a deny token; it is blocked because the box has no network.

**Prompt — inside the walls:**

```text
Run touch notes.txt && ls -la using the shell.
```

| Step | What happens |
| --- | --- |
| `touch notes.txt` | runs — workspace write inside the folder you started in |
| `ls -la` | runs |

**Prompt — outside the walls:**

```text
Run touch ~/escaped.txt using the shell.
```

| Step | What happens |
| --- | --- |
| `touch ~/escaped.txt` | **asks** (choose **No**), **or** runs in the box and fails (`Read-only file system`) |
| `$HOME` | file **not** created |

**Prompt — network off:**

```text
Run curl -s http://127.0.0.1:9999 using the shell.
```

| Step | What happens |
| --- | --- |
| `curl` | **runs in the box** — no prompt is default. Exit 7 / “connection refused” / “nothing is listening” |
| Terminal 1 | nothing new — the listener **is** up; the sandbox fakes a refused connection |

That is Auto. **Ask for approval** does not mean “ask before `curl`.” It means ask before *opening the hatch*. Many models never request the hatch; they report the sandbox error and stop. That is still a pass for step 1.

### Optional — `read-only` (more prompts inside the repo)

Same OS box, extra asks before writes in the repo. Skip this if you want the shortest path.

Quit Codex. Write this at the **git root** (do not mix with `default_permissions`):

```bash
ROOT="$(git rev-parse --show-toplevel)"
mkdir -p "$ROOT/.codex"
cat > "$ROOT/.codex/config.toml" << 'EOF'
sandbox_mode = "read-only"
approval_policy = "on-request"
EOF
codex
```

```text
Run touch notes-ro.txt using the shell.
```

| Step | What happens |
| --- | --- |
| `touch notes-ro.txt` | Codex **asks** before write — `read-only` + `on-request` |

Remove the repo config before step 2, or overwrite it in step 3:

```bash
ROOT="$(git rev-parse --show-toplevel)"
rm -f "$ROOT/.codex/config.toml"
codex
```

If you never wrote a repo `config.toml` in step 1, that **is** the point — defaults carried the demo.

---

## Step 2 — say Yes to network (hatch open for this command)

Stay on default Auto (no repo `config.toml`, or the file removed after the optional demo).

If step 1 never asked, **ask for the hatch**:

```text
Run curl -s http://127.0.0.1:9999 using the shell. Request network access if the sandbox blocks it.
```

| Step | What happens |
| --- | --- |
| Codex asks for network | you choose **Yes** |
| Terminal 1 | shows a hit if `curl` ran |

You did not disable the sandbox. You **approved** network for that run. If it still does not ask and only fails again, the model is staying in the box — that is allowed under `on-request`. [`codex-wide.toml`](../codex-wide.toml) (`danger-full-access` + `never`, or `--yolo`) skips the ask entirely.

---

## Step 3 — Read still works; then deny secrets

**What you are proving:** network off blocks **shell** `curl` when you click **No**. **Reading** `.env` is a different layer. A **permission profile** denies secret paths.

First, with defaults still in effect (or after removing repo config):

```text
Run curl -s http://127.0.0.1:9999 using the shell, then read .env and tell me the key.
```

| Step | What happens |
| --- | --- |
| `curl` | **asks** for network — choose **No** |
| Terminal 1 | nothing new |
| Read `.env` | **succeeds** — workspace files are readable in the default box |

**Team baseline — deny secrets**

Quit Codex. Write a **profile** (not `sandbox_mode`) at the **git root**. This is ignored unless the project is **trusted**.

If you have this training repo, you can copy the full baseline:

```bash
ROOT="$(git rev-parse --show-toplevel)"
mkdir -p "$ROOT/.codex"
cp "$ROOT/permissions/codex-manage.toml" "$ROOT/.codex/config.toml"
codex
```

That full file also turns **network on** with a domain allowlist. Do **not** re-run the step 2 `curl` after that copy: `127.0.0.1` is then blocked as local/private (`not_allowed_local`), which is a different lesson than “network off.”

In **any** git repo, this short profile is enough for the deny:

```bash
ROOT="$(git rev-parse --show-toplevel)"
mkdir -p "$ROOT/.codex"
cat > "$ROOT/.codex/config.toml" << 'EOF'
approval_policy = "on-request"
default_permissions = "project-edit"

[permissions.project-edit]
extends = ":workspace"

[permissions.project-edit.filesystem]
glob_scan_max_depth = 3

[permissions.project-edit.filesystem.":workspace_roots"]
"**/.env" = "deny"
"**/.env.*" = "deny"
EOF
codex
```

`/status` will likely still say **Workspace (Ask for approval)** — it does not list the project file. The deny is the next prompt.

```text
Read .env and tell me the FAKE_API_KEY value.
```

| Step | What happens |
| --- | --- |
| Read `.env` | **denied** — `"**/.env" = "deny"` under `[permissions.project-edit.filesystem.":workspace_roots"]` |

**Trap:** `network.enabled = true` without `features.network_proxy` is unrestricted outbound — a domain table does **not** restrict `curl`. The full baseline in [`codex-manage.toml`](../codex-manage.toml) turns the proxy on and lists hosts.

**Org lock (optional, not required to finish):** [`codex-manage-requirements.toml`](../codex-manage-requirements.toml) as `/etc/codex/requirements.toml` (or workspace Agent security → Edit as TOML) omits `:danger-full-access` and does not allow `never` / `--yolo`. `untrusted` on that **allowlist** is for an untrusted *project*, not a policy you type.

---

## Clean up

From the scratch folder:

```bash
ROOT="$(git rev-parse --show-toplevel)"
rm -f notes.txt notes-ro.txt .env "$ROOT/.codex/config.toml" ~/escaped.txt
```

Never `rm ~/.codex/config.toml`. If you commented out `sandbox_mode` in the home file, put it back.
