# pomotroid

Set up by `kit add` (claude-code-toolkit). The project's facts for every AI (Claude Code, Codex, Cursor, agy, …);
the toolkit's global rules apply too. Edit freely: kit never overwrites this file.

## Map
| Folder | Stack | Checks (run from that folder) |
|---|---|---|
| `.` | TypeScript/JavaScript (npm) | `npm run build` · `npx tsc --noEmit` |
| `src-tauri` | Rust | `cargo test` · `cargo clippy` · `cargo build` |

## Checks
Run the checks of the folder you changed (table above) before reporting; never claim a result you did not run.
Stack checklists: the `kit-<stack>` skills.

## Agents
`researcher` (cheap, read-only) · `architect` (strong, plans, no edits) · `coder` (mid, implements a plan) ·
`failure-hunter` (review before payments/auth/migrations). Installed per AI by `kit update`.

## Memory
`.kit/memory.md` (lasting facts) and `.kit/handoff/` (session handoffs) are shared by every AI, per machine.
