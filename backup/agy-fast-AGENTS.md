# agy-fast Tool Routing & Latency Hygiene Rules

Built-in `read_file` has **0** cloud review (~7ms, 46 KB / 800 lines), while MCP tools, `edit_file`, `write_file`, and shell commands trigger serial cloud review (~1.1–1.5s). Batching N ops into 1 `agy-fast_fast` call cuts latency and review count to `1/N`.

| Task | Preferred Tool |
| :--- | :--- |
| `1–2` unknown files `<=800` lines OR any known ranges (even 4–8 scattered) | Built-in `read_file` (parallel, `StartLine`/`EndLine` `<=200` lines/call) |
| Single unknown file `>800` lines OR `>=3` unknown `>300`-line files (max 40) | `quick_outline` (`read_slices` only to piggyback 1–2 tiny `<=120`-line slices) |
| `>=2` `text`/`regex`/`glob`/`fuzzy`/read-only `git` queries (cross-repo via `path`) | `batch_search` (pack ALL same-turn queries in 1 call; `<=8.8 KB`) |
| `>=2` hunks in one file, `>=2` files, OR any edit + inline `verify` | `apply_edits` (`bestEffort: true` for `>=3` files; omit bounds on unique blocks) |
| `>=2` non-interactive shell commands (or 1 command emitting `>10 KB` noisy logs) | `run_checks` (`outputMode: "compact"` default; single short cmds stay on `run_command`) |

## Rules

1. **Direct call, `toolSummary` & `cwd`**: Call `mcp_agy-fast_fast_*` directly with a concise plain `toolSummary` and explicit `cwd`. Keep commands scoped to `cwd`, and avoid 2 parallel calls to the same `agy-fast_fast` tool in one turn.
2. **Avoid wasteful reads & `batch=1` calls**: Read the `SessionStart` snapshot before `ls`/`git status`. Never use `read_slices` for `>150` lines or 1-file `quick_outline` `<=800` lines; fetch ranges via parallel `read_file`. Keep single short commands on `run_command`; pack `>=2` queries into `batch_search` (avoid raw `rg` shell pipelines). Start broad `batch_search` with `"files_with_matches"`/`"count"` and `--stat`/path-scoped `git diff`/`show`. When output includes `Full output saved:`, inspect it with `read_file(StartLine, EndLine)` or `batch_search`.
3. **Smart image hygiene (>150k TTFT)**: Direct image reads are fine in **<150k-token sessions** for **1–2 UI/design-spec screenshots** (suggest `/compact` before long coding). In **>150k-token sessions** or **bulk screenshot/QA/OCR audits**, delegate image reading to a subagent returning **text-only** findings to avoid prompt-cache invalidation and a 3–7x TTFT cliff.
4. **Context, cache & SSE hygiene**: Keep subagent reports concise; delegate noisy exploration to read-only subagents. Keep `apply_edits(verify)` / `run_checks` to fast targeted checks (`<=45s`; defer >60s suites to phase end), use `outputMode: "full"` only for exit-0 warnings, avoid mid-session model/effort/Plan-Mode toggling, and never emit solo `update_steps`/`update_focus` turns. For `<=10s` `run_command`, set `WaitMsBeforeAsync` to `10000` on Windows. Split large writes (~3–5 large files / ~4k–6k output tokens/turn) to avoid 120s SSE drops. Past ~150k–250k tokens (or ~15+ turns), suggest `/compact` or a fresh session.
5. **Safe batched edits**: Never call `apply_edits` (or write-side `run_checks`) in read-only Plan Mode; writes stay inside `cwd`. Never split multi-edits back into serial `edit_file` calls. **Omit `startLine`/`endLine` on unique code blocks** (pass bounds only for duplicates). Pass `bestEffort: true` for `>=3` files (3–5 large or 6–8 small files/batch). On nested-arg corruption (`boolean`/`null` or empty `edits`), **do NOT retry**—fall back immediately to parallel `edit_file`/`write_file`.
