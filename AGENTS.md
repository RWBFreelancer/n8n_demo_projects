# n8n Demo Projects

## Sources (checked 2026-11-24)

- **Live:** `C:\Projects\n8n_demo_projects`, branch `master`. No other copy on this PC.
- **Runs today:** `docs/` (shared rules) and `projects/<client-slug>/` (README, workflows, prompts, `build.py`).
- **Frozen:** `projects/<client-slug>/workflows/` hold exported workflow JSON copies only.
- **Rule:** see `C:\Projects\AGENTS.md`, "Sources". New copy, branch or frozen file: add it to `~/.claude/old-copies.json` and to this block in the same step.

n8n demo workflows for client job applications (automation specialist).

## Git rules (standard)

Set by Rey on 2026-11-28. The same block is in every repo under `C:\Projects`.
Change it in all repos at once, never in one repo only.

- Repo type: code
- Deploy branch: none

1. Run `git pull --rebase` before you start.
2. Commit when a change is done. Write a short, plain message that says what changed.
3. Push:
   - **notes** repo: push after each commit.
   - **code** repo: push after each commit. Before you push to the deploy branch, ask Rey.
   - **client-data** repo: commit and push only when Rey asks. When you finish, say what changed and stop.
4. Never force push. Never rewrite commits that are already pushed. On a conflict, stop and tell Rey.
5. Never commit secrets (`.env`, keys, tokens) or a file over 50 MB. Large files go to Google Drive.
6. To save and upload by hand, run `sync.bat`.

## Always
- Never print, commit, or hardcode a secret. Keys live in `.env` only. Missing key: ask me.
- Check the app's current official docs before you build or debug. No deprecated nodes or API calls.
- Report in ASD-STE100 plain English.
- Commit and push as "Git rules (standard)" above says.

## Read when needed
| Task | File |
|---|---|
| New workflow or brief | `docs/workflow-process.md` |
| Check app docs / API versions | `docs/docs-check.md` |
| n8n API, shared workspace, credentials | `docs/n8n-access.md` |
| Secrets, `.env` keys | `docs/secrets.md` |
| Git, push, large files | `docs/git.md` |
| Reports, client emails, prompts, notes | `docs/writing-style.md` |

## Folders
- `docs/` — shared rules for all demos (this index points to them).
- `projects/<client-slug>/` — one folder per demo. Keep everything for that demo here:
  - `README.md` — brief, chosen route, IDs, doc links, test results, Loom talk track
  - `email.md` — client email and any short replies
  - `prompts/` — AI prompts
  - `workflows/` — exported workflow JSON (no secrets)
  - `build.py` — optional script that builds the workflow JSON
- Example: `projects/antonio-ferraz/`.

<!-- client-comms-rules:start -->
## Client communication rules
Follow these rules for every message, reply, brief or summary written for Rey or for a client.
@client-comms-rules.md
<!-- client-comms-rules:end -->
