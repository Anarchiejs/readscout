# Changelog

The latest release published on GitHub is v0.1.6 (2026-10-15). 0.1.7 below is merged into main and will be published once its end-to-end check passes.

## 0.1.7

- Log digests of JSON lines, access logs and builds with many distinct warnings no longer start a model (9 to 31 s, during which the agent polled the call): a hex id no longer gives each line its own event shape, the level of a JSON line is read from its field, an access-log status of 500 or more is an error-level event (400 or more an event), and when a log has more distinct events than can be listed its error-level events are listed and the others counted. Each repeat of an error is cited when there are at most 12, an error line is quoted up to 500 characters, and the exception line a JVM test report prints under its `[ERROR]` line belongs to it.
- `extract=routes` and `extract=endpoints` read every supported framework present: Python decorators, Express, and now Spring (`@GetMapping`... with the class `@RequestMapping` prefix and security annotations, Java and Kotlin), NestJS (`@Get`... with the `@Controller` prefix, `@UseGuards` and a stated `setGlobalPrefix`) and Go routers (gin, echo, chi, gorilla, with `Group`/`Route`/`PathPrefix` prefixes resolved through variables and through groups passed to registration functions). The `!A,B` filter applies to all of them. These projects used to get an `undetermined` receipt describing Python decorators.
- A prefix added in another file to a router (Python `include_router(..., prefix=...)` without dependencies, a Go group created by a caller outside the files read) is stated in the coverage with its line instead of making the receipt partial: every endpoint is listed, only its full path is not.
- The skill description and the tool descriptions name the supported frameworks and log formats, and say to call the tool directly (the agent opened SKILL.md before half of its calls, one more request each). The tool catalog stays within its budget (3 553 characters).
- Includes the deterministic reading work committed after 0.1.6 and the baseline audit fixes.
- Restore edits when a check cannot start, raises unexpectedly or is cancelled. Preserve CRLF and the existing concurrent-change safeguards.
- Never stop a loading llama.cpp model through the idle watchdog. Refuse a model switch while the shared server is busy or loading; unknown slot state is treated as busy. A session exiting leaves another session's request running.
- Scope Python router dependencies by file and report unresolved external routers. Environment extraction ignores strings and inline/block comments.
- Read the `${...}` interpolations of JavaScript templates and, from Python 3.12, the expressions of formatted strings as code: environment reads inside them are found instead of making the receipt partial. Before 3.12 a formatted string is reported only when it mentions the environment.
- Endpoint paths include the `APIRouter(prefix=...)` and `include_router(..., prefix=...)` prefixes declared in the same file; computed prefixes and prefixes added from another file are reported as not resolved.
- MCP tools return their receipt once, as text, without a structured copy of the same text.
- Receipts say what the agent may do with them: a complete deterministic receipt is answered from without re-reading, a partial one names the only lines to check, a complete model receipt reminds that its sentences are not proof. The tool descriptions carry the same contract, in a smaller catalog (3 452 characters instead of 3 680), and the skill's checking rule matches it.
- The skill's description line and the tools' descriptions now name the tasks where delegating measurably pays, so that an agent choosing before it opens the skill picks them: a long log or command output (`local_digest`), the routes or endpoints of a folder or those lacking a protection (`local_ask` with `extract`), and facts spread over many files. They still say to skip it when one grep answers.
- An extracted fact on a line longer than 120 characters is quoted by a contiguous fragment of at most 120 characters around the fact, starting at a word boundary when one is close, and marked as a fragment, instead of the start of the line.
- A filtered endpoint receipt (`endpoints!A,B`) shows the source a protection check reads: the imports, router declarations and include_router calls of each file, and each listed handler (25 lines at most, 8 000 characters in all; what does not fit is named). An unfiltered inventory asked with a negative question points to the filter.
- The endpoint receipt states which router prefixes were applied in each file. Same-file extra locations are line numbers only and the default "read" detail is not repeated, because a receipt is resent with every later request.
- In a log that has error-level events, values or trace lines omitted from warning and info events are listed without making the digest partial.
- A log digest whose focus asks what failed stays deterministic when the log is simple, error-level events are counted from the level field, short error traces are shown whole, and a partial digest names the lines it did not show. A model digest that leaves error-level events uncited is partial and lists them.
- Preserve long log traces for filtering, flag omitted variants/trace excerpts and truncated lines as partial, and normalize ISO timestamps correctly.
- Enforce input limits on real bytes before redaction/truncation, including UTF-8 and CRLF. Keep actual bytes in reading metrics.
- Ignore malformed metric rows and show setup action errors instead of false success messages.
- Register the MCP server from the current Python environment, check all installed skill references, and expose offline package identity with `readscout info`.
- Deterministic environment, routes, endpoints and Supabase inventories; statused receipts; bounded output and model-free simple log grouping. Skill core shortened with supporting references. Local-text estimates remain distinct from measured agent savings.
- Clarify the CLI/dashboard local-text estimate after the campaign. It is not measured agent savings;
  the estimate formula and delegation rules are unchanged, and all recorded runs predate this wording change.

## 0.1.6

- **Models re-measured (2026-10-15)** with the current scoring and chunk size: `gemma4:12b` 0.94, `gemma4:26b` 0.93,
  `gemma4:e4b` 0.83 (negative questions 0.28), `gemma4:e2b` 0.70; catalog scores, timings and the texts shown in the
  setup page follow. New tables in docs/BENCHMARK.md: the benchmark per engine, a large read per engine, raw speeds.
- **Fix: chunks no longer overfill the context.** Chunk sizes assumed 3.2 characters per token; Python source measured
  2.8 with Gemma 4, so a "32k" chunk was 31k tokens and left almost no room for the answer. llama.cpp then cut the
  answer, and Ollama silently drops the start of the prompt (the instructions and the top of the excerpt) instead.
  Now 2.6, with the same 10 % margin.
- **Optional llama.cpp engine.** `readscout engine llamacpp --fast ollama:gemma4:e4b --quality ollama:gemma4:26b` makes
  readscout run `llama-server` itself on the files Ollama already downloaded (or any `.gguf`), with flash attention,
  an 8-bit KV cache, a 2048 micro-batch and Ollama's repeat penalty (without it Gemma 4 looped until the output limit),
  one model at a time shared by every session, stopped after the idle delay or when the process ends. A `url` instead
  uses your own llama-server as is. `doctor`, `stop` and `bench` (`--models llamacpp:quality`) know the new engine;
  `llama-server` is found in winget's package folder too. Ollama stays the default: on an RTX 4060 Ti 8 GB the CUDA build
  reads prompts 2x faster with `gemma4:26b` (a 181 KB folder of new files: 181 s on Ollama, 127 s on llama.cpp) but writes
  1.8x slower (the same folder asked again: 30 s on Ollama thanks to its prompt cache, 54 s on llama.cpp), ties on the
  public benchmark, and is 2x to 3x slower with `gemma4:12b` and `gemma4:e4b`; the Vulkan build winget installs was slower
  than Ollama (README, "Faster with llama.cpp", docs/BENCHMARK.md).
- **Engine per model.** Only the models named in `readscout engine llamacpp` run on llama.cpp, the others stay on
  Ollama: `readscout engine llamacpp --quality ollama:gemma4:26b` (no `--fast` needed) keeps `gemma4:e4b` on Ollama,
  where it is 3x faster, and reads with the 26B on llama.cpp, 2x faster. `--fast ollama` moves a model back;
  `readscout engine ollama` still puts every model on Ollama and keeps the llama.cpp ones for later. The engines take
  turns on the GPU: llama.cpp unloads Ollama's models before it starts one, and an Ollama call first stops readscout's
  idle llama-server (never during another session's request). `readscout engine` and `doctor` show and check each model
  on its engine, and `bench` measures each one on its engine by default.
- `readscout bench` frees each model before the next one, so two engines never share the GPU during a run.
- **llama.cpp: secret key, devices, CUDA advice.** readscout starts `llama-server` with a random per-server key
  (`LLAMA_API_KEY`, in the environment, kept in `llamacpp.json`), because llama-server allows every web origin and has no
  key by default: any web page open in the browser could otherwise query it on a guessed loopback port. `readscout doctor`
  lists the devices llama-server sees (`CUDA0`, `Vulkan0`...) and, on an NVIDIA GPU without a CUDA device, says to take the
  CUDA build (CUDA 13 builds need NVIDIA driver 580 or newer) and, with several devices, to pick one with `--device`.
- The setup page shows which engine runs each model (llama.cpp, with the devices and the same advice, or Ollama) and checks
  each model on its own engine; `scripts/e2e.sh` and `scripts/e2e.ps1` have an optional llama.cpp stage
  (`READSCOUT_E2E_LLAMA_SERVER`, `-LlamaServer`).
- Docs: requirements (llama.cpp and CUDA, optional), troubleshooting rows, SECURITY.md (the llama.cpp server threat) and
  the skill (the first call loads a model, with two engines the two models take turns on the GPU) say what the code now does.
- `local_edit`'s gate risk is said when an agent is connected and by `readscout doctor`: the gate commands run with
  your rights even when the agent itself may not use a shell (`readscout gate off`).
- Receipts and READMEs say plainly that the quote and its line are verified, not the model's sentence next to them.
- Questions such as "whether or not", "or not", "not only", "n'importe", "ou pas" no longer count as negative questions
  (they were sent to the slower quality model for nothing).
- `scripts/bump_version.py X.Y.Z` writes a new version everywhere; `check_version.py` now also checks the READMEs and
  fails on any stale release URL. CONTRIBUTING.md gains commit message rules.
- The setup page decodes its query parameters (`%20`, `+`).
- **Optional limits for restricted agents.** `readscout folders add <dir>` limits the local models to a list of folders
  (reads, edits and new files), `readscout gate off` forbids `local_edit` gate commands. readscout cannot see Claude
  Code's own permission rules, so an agent without Bash or with `Read` deny rules could otherwise get around them. By
  default nothing changes: any folder, gate on. `readscout doctor` shows both settings.
- **Wider secret masking:** GitLab, Stripe, npm, PyPI, Hugging Face, SendGrid and Google OAuth tokens, AWS temporary
  keys, JWTs, Slack webhooks, passwords in URLs (`postgres://user:pass@host`), `Authorization: Bearer/Basic` headers,
  and more names (`passphrase`, `credentials`, `AccountKey`, `connection_string`...).
- **Fix:** a `token:` or `password =` at the end of a line no longer masks the start of the next line.
- `local_edit` split into small, separately readable steps (targets, reading, applying, writing and restoring); no
  behaviour change. The setup server no longer relies on `assert` to validate request bodies (`python -O` drops them).
- The French README no longer mentions the project-folder list removed in 0.1.3.
- Tests for the command line, the Ollama client and the benchmark logs: coverage from 62 % to 76 %; CI now requires 72 %.
- **Fix: short quotes no longer verify a claim.** A quote under 10 characters (`None`, `return`) was accepted wherever it
  appeared in a line, so it "proved" almost anything; it is now accepted only when it is a whole line.
- **Fix:** an empty `search` block from the model is refused on an existing file. On a file with exactly one blank line
  it used to replace that line.
- `local_edit` moved to its own module, `editing.py`; `tasks.py` keeps the reading tools. Tests for the MCP tools.
- CI type-checks the package with mypy (Windows, macOS and Linux).

## 0.1.5

- **Model recommendations.** The 12B is now offered from 8 GB of VRAM with 16 GB of RAM (it was measured on 8 GB of VRAM
  with 32 GB of RAM) and from 10 GB of VRAM with 8 GB of RAM, instead of needing 15 GB of RAM.
- **Context size follows the machine:** 64k tokens for big cards (fast model from 12 GB of VRAM, quality model from 24 GB
  or, for the 12B, 14 GB), 32k otherwise. Not benchmarked yet.

## 0.1.4

- **Windows installer:** it closes a running readscout (your agent's MCP server, the setup page) before reinstalling.
  Those processes locked the files and the reinstall failed with "Access denied". Restart your coding agent afterwards.

## 0.1.3

- **No more folder allow-list.** The local models read whatever files and folders the coordinating agent names, in any
  folder; the "Project folders" card, `readscout register`, `unregister` and `projects` are gone. The model is local and
  the agent already has the user's file access, so the list protected nothing. Sensitive files (`.env*`, `.git`, keys,
  credentials) and binaries are still refused.

## 0.1.2

Fixes from a full audit of the code, the skill and the release process.

- **Files and secrets.** Exclusions (`.env*`, `.git`, credentials...) ignore the letter case and also apply to files
  `local_edit` creates; secrets in JSON and in prefixed names (`client_secret`, `DB_PASSWORD`...) are masked; masking a
  multi-line key no longer shifts the line numbers below it; a folder containing a credentials file is read instead of
  failing, and excluded folders such as `node_modules` are not walked.
- **Quotes.** Only whitespace and line breaks between adjacent lines may differ from the source; text from distant lines
  of a filtered log can no longer be glued into a quote. Two projects with the same relative path are told apart.
- **local_edit.** Atomic writes, nothing is written when the file changed while the model was working, a failed gate or
  a write error restores only what was written, one project per call, gate shape validated.
- **Local only.** Ollama cloud models are refused (by name and by remote host) and Ollama is started with
  `OLLAMA_NO_CLOUD=1`. `readscout stop` says when a model could not be unloaded.
- **Reading.** The context budget counts the prompt, the question and the merge of summaries; long lines that were cut
  are reported; model prose in receipts is flattened to one bounded line.
- **Setup.** Small machines (no GPU, 8 GB RAM) get a matching recommendation; unknown web actions are rejected instead of
  uninstalling; errors reach the page; config writes are locked and atomic; the Codex install validates the TOML, handles
  sub-tables and CRLF and keeps a backup.
- **Benchmark.** A finding about the wrong subject on the right line no longer counts, and a log task needs the root
  cause. Scores published before this change used the lenient rule and are to be re-measured.
- **Release.** Tests and a version check run before a release is built; `SHA256SUMS` is published; actions are pinned;
  permissions are per job; the e2e scripts are isolated and return a real exit code; `install.sh` installs nothing
  without a terminal to ask; `mcp>=1.23`.

## 0.1.1

- **Models free the memory by themselves.** Ollama now unloads a model one minute after the last call (it kept it
  30 minutes before, so a 26B model could hold about 14 GB of RAM long after the agent was done), and readscout
  unloads the models it used as soon as the agent session ends. Nothing for the agent to remember or check.
- `readscout stop` frees the memory immediately; the skill tells agents never to start models or inference servers
  themselves.
- On Windows, when readscout has to start Ollama, Ollama now outlives the agent session instead of being killed with it.

## 0.1.0 (unreleased)

First public version.

- MCP server with `local_ask`, `local_digest` and `local_edit`; verified quotes, host-computed line numbers,
  chunking of large inputs, log pre-filtering, gated edits with byte-exact restore.
- Automatic model choice: bigger model for negative questions and when the fast one finds nothing.
- Cross-platform installers (Windows, macOS, Linux) that install uv and Ollama after asking.
- Local setup page: hardware detection with overridable sliders, model recommendations from `catalog.json`,
  one-click model install, agent wiring (Claude Code, Codex), project folders, readiness check.
- CLI: `setup`, `doctor`, `hardware`, `pull`, `install-agent`, `register`, `ask`, `digest`, `edit`, `stats`, `dashboard`, `bench`.
- Public benchmark: 25 reading tasks on 4 MIT repositories pinned by commit and content fingerprint, 7 edit tasks
  with hidden checks; `readscout bench` prints a report to share.
- Identical quotes (the same line repeated in a file) now land on distinct, correct lines; quotes glued across
  lines are recognised. Found by the public benchmark.
- `local_edit` refuses files that contain a secret, are not UTF-8 or exceed 60 KB, instead of sending them to the model.
- Receipts say when a list hit the per-chunk cap; credential files (`.npmrc`, `.netrc`, SSH keys...) are refused;
  very long lines (minified files) are cut so they cannot overflow the model context.
- Installers download the release wheel: Git is no longer required.
- Claude Code plugin (`/plugin marketplace add Anarchiejs/readscout`): skill + MCP server started with `uvx`;
  `doctor` and the setup page recognise it, and error hints give the right command in plugin mode.
