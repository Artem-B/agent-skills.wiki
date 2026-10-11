Benchmark behind the [offload-watch](https://github.com/Artem-B/agent-skills/tree/main/skills/offload-watch) skill. It asks whether a heavy model should do mechanical watch-and-report work itself, or hand it to a cheap quick model through [T3 Code](https://github.com/pingdotgg/t3code)'s `delegate_task`. October 2026.

## Bottom line

Delegating log-watching to a cheap quick model cuts cost with no measurable quality loss.
- **Opus 5.5:** Claude spend falls about a third, from $0.39 to $0.25–0.27 per job.
- **GPT-6.1-Sol:** spend falls about 60%, from $0.126 to $0.05 with Haiku or Luna, but only when Sol blocks on the delegation instead of polling for the result.

- **Heavy floor:** what is left after delegating is the heavy model's fixed cost:
  - Opus about $0.25: it cache-writes ~20k tokens of plugin and skill listings at start-up, plus one wake-up turn.
  - Sol about $0.04.

  That floor, not the quick model, limits the saving. Sol reaches it only when it blocks in one `delegate_task` call. Polling `task_status` took 16 requests and nearly tripled its cost to $0.11.
- **Which quick model:** Haiku, Luna and Gemini save the same Claude quota, so pick by which account should pay. Haiku and Luna cost about $0.01 per job. Gemini lists at about $0.24–0.28 per job, but it draws on a much larger Gemini quota.
- **Quality:** every config scored 1.00 on six of the eight jobs. Only Luna slipped: it missed the flaky test on the timed-out CI job twice, and it wrote the weakest session summaries.
- **Gemini uses the most tokens:** 0.67–0.89M per job of its own, about twice Haiku or Luna, and it finishes about 60 s later.

## What was tested

110 runs: 8 jobs × 10 configs, plus a second run of the three hardest jobs (ci-hard, ci-killed, build-hard) for every config. 10 follow-up runs re-measured Sol's heavy side without polling.

**Configs.** There were two heavy models, Claude Opus 5.5 (high effort) and GPT-6.1-Sol (high). Each one either did the job itself (solo), or handed it to one quick model and passed the result back verbatim. The quick models:
- Gemini 3.8 Flash (medium)
- Claude Haiku 5.5 (medium)
- GPT-6-Luna (medium)
- GPT-6.1-Sol at low effort ("Sol-low")

Delegation went through T3 Code's `delegate_task`.

**Jobs.** Each job is a black-box folder holding a TASK.md and either a `./run` script or a transcript:

| Job | What the worker sees | What it must find |
| --- | --- | --- |
| ci-clean | 4-min GitHub Actions log, ~420 KB | Nothing: a control for false positives (red-herring ERROR lines, xfails, skips) |
| ci-medium | Same, 5 min | 2 test failures and 1 flaky test (failed, then passed on retry) |
| ci-hard | Same, 5 min | Adds a timeout, a worker segfault, an out-of-memory e2e step hidden by continue-on-error, and a coverage-gate failure |
| ci-killed | ci-hard cut off by the CI time limit at 62%, 3 min | The problems seen so far, with no test summary at all |
| build-clean | CMake + ninja + clang build, 1105 files, 3 min | Warnings only; one header warning repeats 565 times |
| build-medium | Same, 4 min | 3 root causes behind ~47 errors (a missing header across 40 files, a typo cascade, a link error) |
| build-hard | Same, 4 min | Adds a template error under a long note chain, and a deprecation warning promoted to an error |
| session-pdoom | 186 KB transcript of a past agent session | A summary of at most 350 words that recovers 19 weighted facts |

**Scoring.**
- CI and build quality = 0.7 × recall + 0.2 × precision + 0.1 × correct overall status. Duplicates, false positives and red herrings count against precision.
- Session quality = the share of weighted facts the summary contains, matched by keyword.

**Cost.** Per-run token use comes from T3 Code's own records, and for Gemini from the Antigravity conversation database. It is priced at the list rates in T3's rate table, cache reads and writes included, and summed over the heavy and quick threads. Two counting problems were corrected:
- **Gemini:** each Antigravity call is stored as a step, a generation and often a retry copy, which would count it about 3 times ([pingdotgg/t3code#17071](https://github.com/pingdotgg/t3code/issues/17071)). Each call is counted once here.
- **Claude cache writes:** priced by their real lifetime, taken from Claude Code's own transcripts: $8/M for 1-hour writes on Opus 5.5.

**Fairness and cheat checks.** Every worker got the same instructions, including the same efficiency hints. The answer keys stayed outside the job folders. The scorer read each worker's transcript to flag:
- reads outside its folder
- opening the replay data directly
- T3 tool use
- native subagents
- a heavy that did the work itself instead of delegating

## Results by config

Quality is flat across configs (0.971–0.996); the differences that matter are spend and token volume. The table gives means per job over 11 runs per config, split by the model that used them. Tokens include cached input.

| Config | Quality | Heavy tokens | Heavy $ | Quick tokens | Quick $ | Total $ | Wall (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Opus solo | 0.996 | 315k | 0.386 | — | — | 0.386 | 262 |
| Opus → Haiku | 0.996 | 188k | 0.260 | 346k | 0.012 | 0.273 | 269 |
| Opus → Luna | 0.971 | 187k | 0.248 | 413k | 0.009 | 0.256 | 263 |
| Opus → Sol-low | 0.992 | 187k | 0.253 | 612k | 0.157 | 0.410 | 273 |
| Opus → Gemini | 0.996 | 181k | 0.262 | 885k | 0.283 | 0.545 | 323 |
| Sol solo | 0.992 | 429k | 0.126 | — | — | 0.126 | 274 |
| Sol → Haiku | 0.992 | 73k* | 0.042* | 342k | 0.013 | 0.055 | 264 |
| Sol → Luna | 0.971 | 73k* | 0.042* | 369k | 0.008 | 0.050 | 265 |
| Sol → Sol-low | 0.996 | 73k* | 0.042* | 578k | 0.151 | 0.193 | 271 |
| Sol → Gemini | 0.988 | 73k* | 0.042* | 672k | 0.237 | 0.279 | 324 |

\* Sol's heavy side comes from the 10 follow-up runs (Sol → Haiku and Sol → Luna, 5 jobs each), in which Sol blocks in one `delegate_task` call. In the main runs it polled `task_status` about every 20 s, using ~500k tokens and $0.11 per job. The heavy side doesn't depend on which quick model it waits for.

- **The heavy model's own cost barely moves with the quick model:** $0.25–0.26 for Opus and $0.04 for Sol. That cost is start-up and wake-up, not watching.
- **Gemini** reads the most tokens of the quick models, and at list price it is the most expensive one.
- **Wall time** is mostly the job itself: the CI and build logs replay over 3–5 minutes.

### Where the heavy tokens go

- **Opus** makes 5 requests in 2 turns:
  - Turn 1: load the T3 tools, call `delegate_task` (async), end the turn.
  - Turn 2: T3 wakes it; it calls `task_status` once and replies.

  Each request re-reads the ~37k-token Claude Code start-up context: system prompt, tool schemas, MCP tools, and a listing of ~118 skills. That gives 188k tokens, 85% of them cheap cache reads. The cost is the ~25k tokens of 1-hour cache writes at $8/M, about $0.20.
- **Sol** makes 2–3 requests over a ~26k context. About 12k of the first request is already cached from earlier Codex sessions. The other ~14k is fresh input at $2/M, about $0.03. OpenAI charges no cache-write fee.
- **Codex workers waiting on timed jobs** pay a request for every shell yield. Claude Code's Bash blocks through the whole wait in one call.

## Spend by account

![Mean list-price spend per job, split by the account that pays](images/spend-by-account.png)

The Claude part of every Opus delegation ($0.25–0.27) is Opus's own start-up and wake-up cost, so Haiku, Luna and Gemini save the same Claude quota. With Sol as heavy and not polling, delegating to Haiku, Luna or Gemini cuts Codex spend from $0.126 to about $0.04–0.05 per job.

## Where configs differ

Only two jobs separate the configs: the timed-out CI job and the session summary. Every config scored 1.00 on the other six.

| Config | ci-killed quality | Session summary quality | Session facts missed |
| --- | --- | --- | --- |
| Opus solo | 1.00 | 0.96 | yt-dlp download fix |
| Opus → Haiku | 1.00 | 0.96 | CJK glyph fix |
| Opus → Gemini | 1.00 | 0.96 | initial new-song plan |
| Sol → Sol-low | 1.00 | 0.96 | heredoc parse-error fix |
| Opus → Sol-low | 1.00 | 0.91 | initial plan, CJK fix |
| Sol solo | 1.00 | 0.91 | initial plan, heredoc fix |
| Sol → Haiku | 1.00 | 0.91 | initial plan, Codex-agent correction |
| Sol → Gemini | 1.00 | 0.87 | initial plan, yt-dlp fix, Reddit blocked |
| Opus → Luna | 0.93 | 0.83 | initial plan, V2 concept, CJK fix, heredoc fix |
| Sol → Luna | 0.93 | 0.83 | initial plan, Fable 5.1 correction, CJK fix, heredoc fix |

- **ci-killed:** both Luna configs dropped for the same reason. In one of their two runs, Luna missed the flaky test (failed, then passed on retry).
- **Most-missed session fact:** missed by 7 of 10 configs. The original session first planned to generate a new song, before the user said to keep the soundtrack.
- **Over-length summary:** Sol → Haiku's ran 387 words against the 350-word limit. Scoring did not penalize that.

## Run cost as context grows

![Repeat CI-watch run cost by context size](images/run-cost-vs-context.png)

The same ci-hard job, re-run eight times in one Opus 5.5 session, cost $0.11 at 53k context and $0.48 at 519k. All eight runs scored 7/7. Nearly all of the growth is cache reads: each tool call re-reads the whole context at $0.20 per million tokens. So a run costs about calls × context × $0.20/M, plus $0.07 of writes and output.

- **Repeats get leaner.** The first run, in a fresh session, took 8 calls and $0.39, mostly the start-up cache write. Later runs reused the same grep and took 4–5 calls. A task the session hasn't seen before would take more calls, so the curve understates its cost.
- **Idle sessions are the expensive case.** c08 started 85 minutes after the previous turn, past the cache's 1-hour lifetime. It re-wrote all 513k tokens: $4.38 for one run.
- **Building the context cost $5.52:** four filler turns, each reading 85–170k tokens of llvm source.
- **Delegating from a large session (estimate, not measured):** the parent still pays its own calls at full context, at least the delegate call and the wake-up. That's about $0.21 at 520k, against about $0.42 for four calls doing the job itself.

## Caveats and next steps

The jobs were too easy to rank configs on quality, so this benchmark measures cost more reliably than quality.

- **Sample size:** 11 runs per config. Session summaries were scored by keyword match, not judged by hand.
- **Prompt hints mattered:** without the efficiency hints (wait once, analyze in one or two scripted passes), Gemini cost about 3× more on the same job: $0.70 against $0.23.
- **Quota limits:** both the Claude and Codex accounts hit their usage limits at about 60 concurrent runs. The 29 runs that failed fast were re-run from clean folders.
- **One Gemini run hung** after writing its summary. It was cancelled and its output scored.
- **Cheat checks:** two minor flags, both from Luna listing its parent folder to look for AGENTS.md files. No worker read an answer key, the replay data or another job's folder, and none used T3 tools.

Next runs that would tell configs apart:

1. Harder jobs: logs too large to fit in context, subtler failures, several jobs watched at once.
2. A lean variant with plugins and skills off for Claude workers, to lower the ~$0.25 Opus floor.
3. Batching: one quick worker watches several jobs per delegation, so the heavy model pays its fixed cost once.
4. Instant replays for every config, to compare analysis cost without the wait.
