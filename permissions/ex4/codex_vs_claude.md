# Codex vs Claude Code — same lab, different product

This page is for people who already ran the Claude sandbox lab. Codex users who only need the steps: [codex_readme.md](codex_readme.md). Claude lab: [README.md](README.md).

Do not paste `Bash(curl *)` into `config.toml`. Curl stops on Codex because **network is off**, not because of a deny token.

| Claude (`ex4/README.md`) | Codex (`codex_readme.md`) |
| --- | --- |
| Box is **off** until `/sandbox` | Box is **on** in a trusted git repo |
| `/sandbox` turns it on and picks a mode | `/permissions` changes the preset; `/status` shows it |
| **5A** auto-allow vs regular permissions | **Step 1** default Auto — in-repo writes with no prompt; `curl` often fails inside the box with **no** ask |
| **5B** Strict sandbox off → **Bash command (unsandboxed)** retry | **Step 2** **Yes** on the network prompt (no second “retry outside” dialog) |
| **6** Strict sandbox on; `Read .env` still works | **Step 3** `Read .env` still works until a **profile** deny |
| Hatch = `allowUnsandboxedCommands` (default `true`) | Hatch = **Yes** on a network or escape prompt |
| “Don’t ask again” / Run Everything | `--yolo` / `danger-full-access` + `never` |
| Team deny: `Read(.env)` in JSON (`ex3`) | Team deny: `"**/.env" = "deny"` in a permission profile |
| `deny` beats local `allow` in JSON (ex3) | No JSON twin. Org lock is [`codex-manage-requirements.toml`](../codex-manage-requirements.toml) |

Claude’s sandbox wraps **Bash** only. File tools are outside it, so `Read .env` succeeds even with strict sandbox on.

Codex’s default box still allows **reading workspace files** until you deny them in config. Saying **using the shell** (Claude: **using bash**) keeps the demo on the sandboxed command path.

`/status` **Ask for approval** is the Codex hatch for *leaving* the box — not a prompt before every in-repo write. Same *role* as Claude’s unsandboxed retry, different UI.
