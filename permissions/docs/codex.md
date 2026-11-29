# Codex permissions

This page is **Codex CLI / IDE only**. Claude Code: [claude.md](claude.md). Cursor: [cursor.md](cursor.md).

Codex does **not** use `Bash(curl *)` or `"git status"` tokens. Do not paste those here.

Two layers:

| Layer | Question it answers |
| --- | --- |
| Sandbox | What can the command **do** (disk, network)? |
| Approval | When must Codex **ask** you? |

Default in a git repo: workspace write, **network off**. Commands inside the box run with **no** prompt. `/status` **Ask for approval** means Codex may ask to *leave* the box (network or `$HOME`) — it does not mean it asks before `curl`. A sandboxed `curl` often just fails with connection refused. `/permissions` changes the preset.

## Where the rules live

| File | Applies to | Put it in git? |
| --- | --- | --- |
| `~/.codex/config.toml` | Only you, in every repo | **No.** It lives in your home directory. |
| `<repo>/.codex/config.toml` | Everyone who clones this repo | **Yes**, if it has no secrets. Loaded **only when the project is trusted.** |

Pick **one** shape in a given file. Do not mix `sandbox_mode` with `default_permissions`. If `sandbox_mode` is set in **any** loaded file (home, project, or `--sandbox`), Codex uses the old sandbox keys and **ignores** profiles.

## Sandbox + approval (what most configs still have)

| Key | Typical values |
| --- | --- |
| `sandbox_mode` | `read-only` · `workspace-write` · `danger-full-access` |
| `approval_policy` | `on-request` · `never` |

| Intent | Config | What happens |
| --- | --- | --- |
| Default Auto | `workspace-write` + `on-request` | edits and commands in the repo with no prompt; **may ask** to leave the workspace or to use the network. The model can also fail inside the box and never ask. |
| Read-only | `read-only` + `on-request` | inspect; **ask** to write or escape the sandbox |
| The shortcut | `danger-full-access` + `never`, or `--yolo` (`--dangerously-bypass-approvals-and-sandbox`) | no sandbox, no prompts |

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = false
```

`workspace-write` still keeps `.git`, `.codex`, and `.aws` **read-only** inside the repo.

### Network

Off by default. Turning it on without a proxy is **every host**.

| Setting | Effect |
| --- | --- |
| `network_access = false` | no outbound from commands |
| `network_access = true` and no proxy | network on, unrestricted |
| `network_access = true` **and** `features.network_proxy = true` plus a domain list | network on, only those hosts |

```toml
[features]
network_proxy = true

[sandbox_workspace_write]
network_access = true
```

Then put hosts on the proxy / profile allow list (`api.openai.com`, `docs.stripe.com`). A domain list with the proxy **off** does not restrict anything.

## Permission profiles (newer)

If the file has `default_permissions` instead of `sandbox_mode`, that is a **profile**.

| Built-in | Meaning |
| --- | --- |
| `:read-only` | commands cannot write |
| `:workspace` | write inside the workspace |
| `:danger-full-access` | the shortcut — same idea as `danger-full-access` |

Filesystem values: `read`, `write`, `deny`. Narrower `deny` wins over a broader write (so you can write the repo and still deny `**/*.env`).

```toml
default_permissions = "project-edit"

[features]
network_proxy = true

[permissions.project-edit]
extends = ":workspace"

[permissions.project-edit.filesystem.":workspace_roots"]
"**/*.env" = "deny"

[permissions.project-edit.network]
enabled = true

[permissions.project-edit.network.domains]
"docs.stripe.com" = "allow"
```

`network.enabled = true` without the proxy is unrestricted outbound. The domain table only counts when the proxy is on.

Worked example: [`../codex-specific.toml`](../codex-specific.toml). Recommended baseline: [`../codex-manage.toml`](../codex-manage.toml). Org lock (no `--yolo`): [`../codex-manage-requirements.toml`](../codex-manage-requirements.toml). Worked lab: [`../ex4/codex_readme.md`](../ex4/codex_readme.md). Vs Claude Code: [`../ex4/codex_vs_claude.md`](../ex4/codex_vs_claude.md).

## Default when nothing is set

| Folder | Codex starts as |
| --- | --- |
| Git repo, trusted | Auto: `workspace-write` + `on-request` |
| Git repo, not trusted yet | project `.codex/` ignored until you trust it |
| Not a git repo | `read-only` until you trust it |

Unlisted is not “curl is denied.” Curl is denied because **network is off**. Turn network on with no domain list and curl goes anywhere.

## Traps

| Trap | What actually happens |
| --- | --- |
| Paste Claude-style `Bash(curl *)` into `config.toml` | ignored — wrong product |
| `network_access = true` without `network_proxy` | the domain list is ignored; `curl` can reach any host |
| Project `.codex/config.toml` on an untrusted folder | ignored — trust the project first |
| `sandbox_mode` anywhere in the loaded stack | `default_permissions` / profiles are ignored |
| `approval_policy = "untrusted"` | retired — can prevent Codex from starting. Use project `trust_level = "untrusted"` instead |
