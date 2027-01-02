# Changelog

## 0.5.5

- MCP tools are remembered between sessions, so they are ready at startup and each server starts when it is first needed.
- One-shot runs with `-p` can now use MCP tools. A server that takes more than a second to start can still miss the run.
- Cairn now warns you at startup when an MCP server's program is missing.
- Auto mode now asks before common Git commands that throw away all your uncommitted work or stashes, such as `git restore .` and `git stash drop`, unless you already allowed them. Restoring single files, or using an unusual file pattern, is still left to the automatic check.
- Approval checks no longer fail when a reasoning model needs more room to reach its verdict.
- x-si now uses only Cairn's own sign-in. If you relied on another app's sign-in, sign in again.

## 0.5.4

- Sandbox ask prompts now do what they say. "Always allow" removes the entry from your ask list, auto-approve mode shows the prompt instead of refusing, and Yes on a network request is no longer read as No.
- Saved conversations open without waiting for MCP servers. Tools from a slow server join on a later turn.
- Starting a command no longer hangs in rare cases.
- File tools now follow the same credential rules as shell commands, so reading a private SSH key is refused in both unless you allow it. Auto mode also flags commands that contain a live API key.
- OpenCode Go is now a custom provider instead of a built-in one. If you already use it, Cairn moves your setup over, and `/limits` still shows your usage.
- MCP tools that run for a long time are followed until they finish.
- Cairn can page through and search large tool results, and suggests close matches when a file name is wrong.
- ChatGPT models show their real context window, and long slash command descriptions stay in their column.

## 0.5.3

- Jobs with two or more tool calls no longer hang, and the runtime no longer crashes at startup. The hang came from an upstream bug in V's garbage collector (vgc), not from Cairn's runtime; 0.5.3 ships with the fix, and we proposed it upstream in [vlang/v#39351](https://github.com/vlang/v/pull/39351). The startup crash was a Cairn bug and is fixed.
- The default Anthropic model is now Claude Sonnet 5.6, and the frontend refuses an effort a model does not support before switching to it.
- New: `--verbosity` and `--reasoning-summary` CLI flags and session options.
- Config files accept comments and trailing commas, and an auxiliary model can be configured for side tasks.
- Sandbox filesystem ask lists now prompt after the turn, with a session grant or a permanent removal from the ask list.
- Composer suggestions open above the composer.
- Twigpine OpenGateway keys are now redacted from commands, logs and outbound text.

## 0.5.2

- Skill folders are scanned for malware indicators on every load; a skill with a severe finding is refused and cannot be approved to run, and deleting it takes a separate approval.
- Hard-blocked actions are rechecked at execution time, and a saved `ask` now outranks a saved `allow` grant.
- New: `cairn-runtime check-integrity` reports weakened tests, assertions, coverage thresholds, CI steps, or added suppressions against a base ref.
- Claude Sonnet 5.6 thinking is always on, and stops caused by rejected schema enforcement are retried instead of shown to users.
- Compaction notes name the skills read in the session, and the summarizer has a larger token budget.
- Goal objectives can be up to 8,000 characters, and a refused goal no longer runs as an ordinary turn.
- New: `/stats` shows renderer counters, the turn footer counts tool calls and searches, and the exit guard and status probe handle multiple tabs correctly.

## 0.5.1

- Two cases where a call could run without asking are fixed: subagents now inherit the parent's approval posture instead of auto-approving, and the read-only skill tool no longer saves files.
- Prompt approvals are bound to the exact call shown, and an approval spent on one call never covers another.
- Unlisted network hosts in the sandbox are now asked about during the turn, not only after it ends.
- ChatGPT sign-in now completes reliably and accepts that account's models.
- New: `/plugin` browser with a review step, `/mcp` reconnect, `/goal clear` with stop-check state, `/snow` snowfall toggle, horizontal scrolling for wide code blocks, tool-result images in the transcript, per-session draft autosave, and an exit guard while work is running.
- Print mode reads the whole prompt from stdin or a file, keeping line breaks, blank lines and indentation.
- The runtime prices Claude 5.6, preserves redacted thinking blocks, carries MCP tool-result images to the model, and warns when a model is nearing retirement.
- Hooks now run at session end and in one-shot runs.
- Hardening across OAuth, MCP, JSON, tar, sandbox addresses and secret masking.

## 0.5.0

- Cairn's runtime is now a separate program, `cairn-runtime`. It ships in every release next to `cairn`, has its own signed update, and installs itself the first time you start Cairn.
- Auto mode is stricter. It can block a call outright, judges a call by what it touches, and no longer takes a tool's word that it only reads. Build commands need a trusted workspace, and scripts run in the sandbox.
- The sandbox blocks network hosts you haven't allowed and asks about them once the turn ends. It refuses credential reads by default and stops agents editing Cairn's own settings.
- Cairn can run as an MCP server, and supports hooks for every Claude hook event.
- Next-prompt suggestions are back.
- New: `/usage`, a `/limits` picker, a context usage breakdown, notebook editing, and messages to running subagents. Each tab keeps its own pickers, panels and search.
- New Wafer provider, and custom headers for gateways.
- Usage counting: in Auto mode, Cairn sends a daily anonymous count of how the approval check went, with no identifiers. The same opt-outs apply.
- Known issue, to be fixed in 0.5.1: in two cases a call that should ask for approval runs without asking. Until then, take care running Cairn on repositories or pages you don't trust.

## 0.4.1

- Ollama and llama.cpp are now one local provider. With no host set, Cairn finds whichever is running, and llama.cpp models report their real context size. Saved Ollama settings keep working.
- The model string shows the reasoning effort in use, including the provider's own default, and the effort picker drops its separate "default" entry.
- The status bar shows how much memory Cairn's own processes use. When that runs high, new subagents, background shells, and MCP servers wait until memory frees up; your turn is never held.
- The model now knows the approval mode on every turn, plus the session's working directory, date, and git state.
- A turn against a local model server that is not running fails in seconds instead of after about 80 seconds of retries.
- Fixes: CPU spin while a permission prompt is open, Windows console input, and file search on Windows network shares.

## 0.4.0

- `cairn update` works again. Since 0.3.6 it has required a signed release, and 0.4.0 is the first one. If you are on 0.3.6 through 0.3.12, update to 0.4.0 by hand once (re-run the install one-liner or download the binary from this release).
- New sessions start in Auto approval mode, and the mode cycle is simpler: the Interactive and accept-edits modes are gone, and a saved Interactive setting now means Auto.
- Queued prompts stack into one block instead of separate lines.
- Images opened with `read_file` are shown instead of failing.
- Edits and file writes are checked after they land, and edits keep each file's line endings and final newline as they were.
- A cleaner screen: the welcome-screen cairn and the transcript scrollbar are removed, and the permission prompt takes the todo panel's place while it is up.
- Tabs keep their own pickers, warnings, and overlays.
- Fixes to the shell sandbox, MCP servers, and sign-in token handling.

## 0.3.12

- Data loss fix: `edit_file` could silently delete the text it matched when a model sent a misspelled parameter name; it now requires `new_string`, and multi-edits apply atomically, all or nothing.
- Compaction is now a first-class part of the session: fold boundaries persist across resume, idle folds are named with their cache timing and an off switch, the turn footer shows how long each run took, returning after time away leaves a single recap line, and Ctrl+L opens the compacted transcript.
- Auto approval mode arrives, with goal runs able to engage it for one-time tool grants, and the mode cycles with Shift+Tab and shows in the status bar.
- Cairn can drive external agents (Claude Code, Codex, OpenCode, Pi), with in-progress tool calls closed cleanly on cancel.
- Antigravity is gone entirely, and the Cohere provider is removed.
- Tabs keep their own state: verbose mode, turn durations, recaps, and composer undo are per tab.
- New Omarchy theme, theme previews on a real sample session, in-chat search with regex mode, and a "Waiting on" header naming what holds the queue.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

## 0.3.11

- A full bug review sweep: twenty-five confirmed bugs found and fixed across Cairn and its runtime, including the items below.
- Tabs no longer share state: recaps, checkpoints, the rewind picker, and composer undo history are kept per tab instead of leaking from one tab into another.
- Saving an MCP server's configuration no longer deletes custom HTTP headers you added by hand, and `cairn mcp get` masks headers whose names look like secrets. Servers configured from the command line are honoured the same way as servers from the settings file.
- Sessions follow a moved project reliably: a project whose folder moved is reunited with its sessions by comparing its remotes properly, and project memory keys correctly for projects whose remote is a local path.
- Provider replies are checked as they stream: a malformed or cut-off stream is rejected instead of corrupting the turn, and unusable pricing figures are refused rather than shown.
- The session log repairs itself: a half-written final line left by a crash is trimmed on open so later entries survive, and conflicting edits resolve the same way regardless of order.
- `cairn -C` in exec and ACP modes fails clearly when the directory is missing or unusable, instead of starting in the wrong place.
- Wide characters no longer stall the typewriter effect, and file edits you undid stay undone after a restart.
- Usage counting: alongside the daily anonymous launch count, Cairn now sends one further anonymous count, once per machine, the first time a provider works on it (version, operating system, and architecture only, no identifiers). The same opt-outs apply.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

## 0.3.10

- Memory now has a shared scope: a fact saved once follows you across every project, alongside each project's own memory, and project memory follows the project itself, so a moved or second checkout keeps its memories. A save that looks like it contains a secret is refused.
- `cairn mcp add`, `list`, `get`, and `remove` now work in the main `cairn` binary.
- Tabs: Ctrl+Tab switches and Ctrl+W closes, and the tab bar stays hidden until a second tab is open.
- The composer has undo and redo.
- Token counts in thought lines are dimmed.
- A session woken from standby shows as running again.
- Cairn can draw charts as text inside the transcript.
- The built-in OpenAI and DeepSeek providers are removed. OpenAI models remain available through ChatGPT sign-in and OpenRouter, and DeepSeek models through OpenRouter and OpenCode Go.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

## 0.3.9

- A finished turn now closes with Cairn's own mark, a small stacked cairn, and its own stone-work verbs (Stacked, Settled, Balanced, and their kin), replacing the borrowed asterisk and verbs earlier builds used.
- Standby: Cairn can be asked to wait for a file, a process, or a time; it holds quietly without spending a turn and resumes on its own when the moment comes, and a typed message wakes it at once.
- The prompt box spans the full width of the terminal, framed by a coloured rule above and below.
- Long sessions on Claude models keep their thinking intact, and the to-do reminder no longer repeats itself turn after turn.
- Saved sessions can be listed over the agent protocol, so connected clients such as the desktop app can show and resume earlier conversations.
- Deleting a pasted image's chip no longer strands the cursor on the composer's top rule; the caret stays on the input row.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

Verify downloads against `sha256sum.txt`.
## 0.3.8

- Cairn now sends one anonymous usage count a day (version, operating system, and architecture only, with no identifiers), so real users can be told apart from download noise. Opt out any time in settings.
- The session tab bar is always on, keeping open sessions visible and one keystroke away.
- The transcript takes the Claude Code shape by default; the verbose view gives each tool call its own emoji row, blinking while the tool runs and steady once it finishes.
- Terminal input handles the kitty keyboard protocol and pasted images properly.
- The cursor is restored when Cairn exits instead of staying hidden.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

Verify downloads against `sha256sum.txt`.
## 0.3.7

- Cairn Code is now just Cairn: the banner, the system prompt, and the docs carry the new name. Technical identifiers and the `cairn-code-*` release asset names are unchanged.
- Sign in to OpenRouter in the browser from `/auth login`, with no API key to paste.
- The OpenGateway and Nous Portal providers are removed; eleven built-in providers remain, plus custom providers.
- Custom providers gain per-model overrides, discover their model lists live with a fallback when discovery fails, and require https for remote base URLs.
- `/teamwork` is renamed `/team` and `/swarm` is renamed `/parallel`.
- `ask_user` questions render in the transcript with their recommended answers, alongside the live picker.
- The transcript folds runs of shell commands in the default view and brackets each tool call to its output in the verbose view; Ctrl+F searches the transcript, and mermaid flowcharts are drawn as text diagrams.
- `/status` and the F12 debugger show a session provenance ledger, and resuming a session adopts the provider and model recorded with it.
- Subagent nesting depth is configurable, subagents have a default model setting, and Cairn reads `~/.cairn/AGENTS.md` as a global rules file.
- Cairn's own git calls skip repository hooks by default; hooks are opt-in.
- The memory inspector reads Claude Code's memory store, compaction folds history before the image budget shrinks images, DeepSeek's off-peak rates show in cost figures, the composer completes file paths, worktrees carry uncommitted changes, and MCP server credentials are redacted when a server is read back.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

Verify downloads against `sha256sum.txt`.

## 0.3.6

- `/teamwork` runs a larger job as a coordinated team effort: you approve a short framing first, answer the whole interview at once in the transcript, and the team works to the brief you agreed.
- ChatGPT sign-in now completes on Windows, and Cairn trusts the operating system's root certificates alongside its bundled set, so sign-in and provider connections work behind antivirus web shields, local proxies, and workplace networks that re-sign TLS.
- Hardening: invisible characters are stripped from prompts, approval text, tool text, and anything you paste into the terminal, with a notice whenever something is removed; tools, hooks, and git run with injection-prone environment variables stripped; and the updater verifies a signed release manifest before installing when a release publishes one.
- `/remote-control` supervises a session from another client, voice dictation runs locally with no audio leaving the device, and `/plugins` and `/agents` browse plugin packages and subagent types.
- The ChatGPT model picker lists only the current model generation and new sessions default to the newest Luna model; `/status` opens as a picker, background shells get a status chip and their own picker, and a `/diff` panel sits beside the transcript.
- This release is unsigned, as the signing key is not yet in place: downloads are checked against the published checksums exactly as in previous releases.

Verify downloads against `sha256sum.txt`.

## 0.3.5

- Fixed the installer: a warning message in `install.sh` used backticks inside a double-quoted string, so the shell ran the quoted command (`cargo install --path .` in the caller's current folder) while printing the warning, before any prompt. Anyone with a `cairn` or `cairn-runtime` binary already in `~/.cargo/bin` hit it, including people with the unrelated crates.io `cairn` crate. The message now prints literally. Update by re-running the install one-liner.

## 0.3.4

- Windows (x86_64), macOS (Apple Silicon & Intel) and Linux (x86_64 & ARM64) release binaries. This is the first release with a Windows binary.
- `/init` writes or updates the project's `CAIRN.md`, and Cairn loads that file as project instructions in later sessions.
- Next prompt suggestions: when a turn ends, Cairn suggests a likely next prompt as ghost text in the composer. The `next_steps` setting controls both the suggestion and the recap's Next line, and declining a question picker skips the recap and the suggestion for that turn.
- Screenshots get a dedicated tool and finer consent: approving an app covers captures of that app, and the capture prompt can allow screen capture for the rest of the session. Full-screen and free-region captures still ask every time.
- Security: before Cairn first works in a repository, it checks that repository's own git settings for entries that would run commands of their own (a custom monitor program, hooks path, or ssh command, for example). If any are present, a permission prompt names them before anything runs there, and changing a repository's git settings file needs its own separate approval.
- Recaps can be turned off in `/config`.
- A connection dropped mid-stream is retried instead of failing the turn, dead MCP servers are marked as errors and dropped, and one step's combined tool output is capped so a single noisy command cannot flood the context.
- The xAI provider is now SpaceXSI (`x-si`), and an xAI sign-in that yields no token falls back to a configured API key instead of presenting an empty model list.
- Polish: diffs render in a box, status notices fade in and out, an unknown slash command shows as a brief status notice instead of an error block, pickers are keyboard only apart from the model picker's small-models chip, the provider picker lists the current provider first, the compaction divider shows how much was saved, resuming a huge session shows the splash while it loads, and pasted-image refusals appear as brief status notices instead of errors.

Verify downloads against `sha256sum.txt`.

## 0.3.2

- macOS (Apple Silicon & Intel) and Linux (x86_64 & ARM64) release binaries.
- Steering a turn no longer triggers an automatic recap, recaps can be cancelled with Esc like any other generation, and interrupting a turn no longer ends with a recap either.
- Ctrl+T cycles the thinking level.
- Images on free models are checked, not assumed: Cairn tests whether a free model actually accepts images when a session starts or the model changes, and remembers the answer. Models that reject images are treated as text-only, and an image already in the history no longer fails every later turn.
- Tokens-per-minute rate limits are recognised as rate limits instead of being misread as context overflows.
- Task lists belong to the session: two Cairn instances in the same project no longer share a list or its reminders, a finished list stays retired when a session is reopened, and the task panel announces its retirement instead of vanishing.
- Background update checks only ever use the official release source.
- Polish: the prompt history position shows in the composer's top border while browsing, the queued-prompt limit appears as a brief status notice, wrapped list rows hang under their text, ordered list markers of any length render correctly, code boxes without a language label get a clean unbroken top border, and Windows terminals get a background fallback.

Verify downloads against `sha256sum.txt`.

## 0.3.1

- macOS (Apple Silicon & Intel) and Linux (x86_64 & ARM64) release binaries.
- Every turn closes with a `Worked for` line giving its duration, end time, and date, followed by a short recap of what the turn did. Recaps stream in and can be cancelled with Esc like any other generation.
- Custom providers: add your own OpenAI-compatible or Anthropic-compatible endpoint from `/provider`, with configurable context size and response-token limits, alongside the built-in providers.
- New settings in `/config`: commit attribution (the bot co-author, the model that wrote the commit, or both), approval mode, default reasoning effort, and mouse capture.
- Running subagents appear below the composer, above the status bar, instead of scrolling through the transcript.
- Code blocks in replies are boxed with a copy affordance, so Ctrl+C inside a box copies the raw source exactly as written.
- Compaction shows as a centred divider naming how many earlier messages were folded away, including compactions that happen while idle.
- Tool call rows use the full width of the terminal and adapt as it resizes, and pickers size to their contents instead of reserving blank rows.
- Tool durations round to the nearest second, so quick calls no longer read as 0s.
- Safer approvals: commands that can execute project code, now including `cargo check` and `cargo clippy` (both run build scripts and procedural macros), ask for approval unless the project is trusted.
- Repeated reads of an unchanged file are answered from context instead of re-reading the file, saving tokens on long sessions.

Verify downloads against `sha256sum.txt`.

## 0.2.5

- macOS (Apple Silicon & Intel) and Linux (x86_64 & ARM64) release binaries.
- Editor integration: Cairn speaks the Agent Client Protocol over stdio, so editors and GUI clients can drive it natively. Sessions reopen after a restart or crash, tool approvals and questions appear right in your editor, and concurrent approvals arrive as one prompt.
- New `/fingerprint` command guesses which lab built a stealth or codenamed model from a short probe battery and shows the evidence behind its verdict; `--raw` prints every probe's reply. It runs in the background so typing stays responsive.
- Lower idle memory: `/new` and `/clear` release freed memory immediately instead of leaving the process at its peak.
- Word-wise cursor movement in the composer with Alt/Option+arrow keys.
- URLs inside code fences are clickable.
- ChatGPT turns keep their thinking across context compaction and reuse cached prompts more often, so follow-ups come back faster.
- Pull request descriptions come prefilled with title, summary, and test plan, ready to submit.
- Credentials are stored only in your system keychain; there is no plaintext fallback file.
- A stray `.git` folder at the temp directory or filesystem root is ignored instead of confusing repository detection.

Verify downloads against `sha256sum.txt`.

## 0.2.3

- macOS (Apple Silicon & Intel) and Linux (x86_64 & ARM64) release binaries.
- The native Windows build is discontinued. Windows is no longer a supported platform and no Windows binary is published.
- Linux write-jail sandbox built on Landlock (implemented and tested; not yet wired into command execution, so commands are not confined by it yet).
- Native ChatGPT device-code login via `/auth login chatgpt`.
- Nous Portal provider (`NOUS_API_KEY`).
- `/recap` command summarizing the session without touching history.
- Compaction reports why it folded nothing instead of failing silently, and streams the summarizer live.
- Terminal UI redraw capped at 144 Hz, and Up restores a queued prompt to the composer.

## 0.2.2

- macOS (Apple Silicon & Intel), Linux (x86_64 & ARM64), and Windows (x86_64) release binaries.
- macOS write-jail sandbox built on Seatbelt (implemented and tested; not yet wired into command execution, so commands are not confined by it yet).
- `/limits` command showing provider quota usage.
- OpenCode Zen free models listed under `/model`.
- Read-only MCP tools allowed in plan mode.
- `apply_patch` uses a distinct bandage emoji in the terminal UI.
- Sandbox, voice, self-update, and terminal UI fixes.

## 0.2.1

- macOS (Apple Silicon & Intel), Linux (x86_64 & ARM64), and Windows (x86_64) release binaries.
- Self-update support via `cairn update`.
- Search, installer, and terminal UI improvements.

## 0.2.0

- Windows and Linux (x86_64) release binaries.
- Performance, stability, and terminal UI improvements.

## 0.1.0

- First public binaries: Windows and Linux (x86_64). macOS is not built yet.
