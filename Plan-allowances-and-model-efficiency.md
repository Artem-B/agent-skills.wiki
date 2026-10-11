How much work the three $20 plans buy, estimated from T3 Code's local usage records, and how far that goes per task for each model. October 2026. Companion to [Offloading watch tasks to cheaper models](Offloading-watch-tasks-to-cheaper-models), whose benchmark supplies the per-task numbers.

All dollar figures are **API-equivalent**: the tokens priced at public API list rates. They are not charges on top of the subscription. They are a way to compare plans whose limits are only shown as usage percentages.

## Summary

| Plan | Price/month | Est. tokens/month | API-equivalent/month | Main-model tasks/month | Quick-model tasks/month |
|---|---:|---:|---:|---:|---:|
| ChatGPT Plus (Codex) | $20.00 | 1.19B | ~$247 | ~1,950 (Sol high) | ~30,300 (Luna medium) |
| Claude Pro | $20.00 | 2.24B | ~$1,026 | ~2,660 (Opus 5.5 high) | ~59,500 (Haiku 5.5 medium) |
| Google AI Pro (Antigravity) | $19.99 | 14.80B | ~$2,601 | ~10,000 (Gemini 3.8 Flash medium) | Same model |

- **Google AI Pro buys the most by far,** but Gemini spends it fast. It processes 1.8× Sol's tokens per task and writes 10× Sol's output. Its 10.5× API-equivalent allowance over ChatGPT Plus becomes about 5× as many tasks, not the 12× that raw token allowances suggest.
- **Claude Pro is worth about 4× ChatGPT Plus in API-equivalent dollars.** Opus costs 3× Sol per task, so the two plans run a similar number of solo tasks.
- **Quick models draw from their own plan:** Luna uses ChatGPT Plus; Haiku uses Claude Pro. The table gives each model the entire estimated allowance for the broader benchmark mix. These are alternative allocations of one shared pool, so the task counts cannot be added.
- **Delegating also stretches the heavy model's plan:** a non-polling Sol heavy with a Haiku or Gemini worker runs about 5,900 tasks/month, 3× Sol solo. In the measured runs Sol polled for the result, and the same pairings managed only 2,000–3,100.
- **Medium is a practical worker default in this sample.** On three paired instant jobs, xhigh used 27–32% more worker tokens and 31–51% more worker API-equivalent cost. Haiku tied; Luna recovered one additional summary fact. One run per job does not establish a reliable quality gain.

## Plan allowance estimates

Period: Oct 9 09:29 to Oct 11 09:29 PDT, 2026. Plans: ChatGPT Plus, Claude Pro, Google AI Pro.

Monthly allowance = usage since the latest reset ÷ fraction of the weekly meter used × 4.348 weeks per month. This estimates a full quota at the observed model and caching mix.

| Baseline (PDT) | Tokens used | API-equivalent | Weekly meter used |
|---|---:|---:|---:|
| Codex, from Oct 11 00:40 | 21.95M | $4.54 | 8% |
| Claude, from Oct 11 00:43 | 87.61M | $40.12 | 17% |
| Gemini, from Oct 10 09:26 | 385.56M | $67.77 | 11.33% |

Each baseline starts at the latest reset. Claude and Codex each had a manual reset in the window. Claude's meter fell from 14% to 0% at 00:43 while its scheduled reset date stayed the same. Codex's weekly start moved twice. Gemini's window started at its scheduled weekly reset.

Usage over the full 48 hours:

| Provider | Tokens | Cached-input share | API-equivalent | Weekly allowance consumed |
|---|---:|---:|---:|---:|
| Codex | 393.12M | 97.4% | $95.80 | ~81% across resets |
| Claude | 155.81M | 95.6% | $78.88 | ~31% across resets |
| Gemini | 550.37M | 89.7% | $94.67 | 11.33% in the current cycle |

**Sensitivity:**
- **Workload mix matters most for Codex.** Calibrating on the full 48 hours instead of the latest interval gives $514/month (2.11B tokens) instead of $247. The earlier workload had longer, more cache-heavy prompts. Claude barely moves: $1,106 against $1,026.
- **Meter resolution:** ±1 point on the integer meters gives $219–282 for Codex and $969–1,090 for Claude.
- **Gemini compaction calls:** $137 of the $2,601 assumes unlabeled compaction calls bill at Gemini 3.8 Flash rates. They are 2.9% of tokens.

**Counting:**
- Tokens include fresh input, cached input, cache writes and output. Reasoning is counted once, inside output.
- Pricing uses published API rates, including Codex's tier above 272k input, Claude's 1-hour cache-write rate and Haiku's above-100k prompt tier.
- Gemini's records store most requests 3 times (one step copy and two generation copies). Each is counted once ([pingdotgg/t3code#17071](https://github.com/pingdotgg/t3code/issues/17071)): 550M tokens instead of 1,631M.

## Tasks per month by model

A task is one completed benchmark job from the [offloading benchmark](Offloading-watch-tasks-to-cheaper-models): CI or build log analysis, or a session summary. There are 11–22 runs per model, over the same job mix.

| Plan / model | Effort | Runs | Tokens/task | Output/task | API-equivalent/task | Tasks/month (cost-adjusted) | Tasks/month (token-only) | Mean quality |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| ChatGPT Plus / GPT-6.1-Sol | high | 11 | 429k | 2.4k | $0.126 | 1,951 | 2,781 | 0.992 |
| ChatGPT Plus / GPT-6.1-Sol | low | 22 | 595k | 1.8k | $0.154 | 1,598 | 2,005 | 0.994 |
| ChatGPT Plus / GPT-6-Luna | medium | 22 | 391k | 2.4k | $0.008 | 30,327 | 3,048 | 0.971 |
| Claude Pro / Opus 5.5 | high | 11 | 315k | 2.7k | $0.386 | 2,659 | 7,105 | 0.996 |
| Claude Pro / Haiku 5.5 | medium | 22 | 344k | 4.0k | $0.017 | 59,538 | 6,511 | 0.994 |
| Google AI Pro / Gemini 3.8 Flash | medium | 22 | 779k | 23.5k | $0.260 | 10,018 | 19,007 | 0.992 |

- **Cost-adjusted** = monthly API-equivalent allowance ÷ API-equivalent cost per task. It weighs fresh input, cached input and output at each model's prices.
- **Token-only** = monthly token allowance ÷ tokens per task. It treats every token alike, which flatters models whose tokens are mostly cheap cache reads.

Neither column is an official limit. They are separate assumptions, not confidence bounds. The cost-adjusted column assumes subscription model weights follow API-equivalent consumption. The token-only column assumes every processed token has equal quota weight. Neither assumption was calibrated against a Luna-only or Haiku-only weekly meter, so quick-model estimates are less firm than the main-model estimates.

Each row allocates the whole plan allowance to that model. If you mix models, they share the allowance; do not add their row capacities.

### Quick-model capacity on instant simple jobs

These are the later paired runs: one build-error report, one interrupted-CI report, and one long session summary per model and effort. The log replays emit their original bytes immediately. The monthly allowance estimates above are unchanged.

| Plan / worker | Effort | Runs | Tokens/task | API-equivalent/task | Tasks/month (cost-adjusted) | Tasks/month (token-only) |
|---|---|---:|---:|---:|---:|---:|
| ChatGPT Plus / GPT-6-Luna | medium | 3 | 185k | $0.0055 | ~44,710 | ~6,431 |
| ChatGPT Plus / GPT-6-Luna | xhigh | 3 | 235k | $0.0083 | ~29,574 | ~5,080 |
| Claude Pro / Haiku 5.5 | medium | 3 | 330k | $0.0468 | ~21,915 | ~6,787 |
| Claude Pro / Haiku 5.5 | xhigh | 3 | 435k | $0.0612 | ~16,760 | ~5,151 |

Keep this workload separate from the eight-job benchmark above. Haiku medium gives about 59,500 worker tasks/month on the broader mix, but about 21,900 on this three-job mix. Here the long summary accounts for one-third of tasks instead of about one-eleventh. It also crosses Haiku's above-100k prompt tier and creates a large one-hour cache entry. The task mix changes the estimate even when effort stays the same.

**Real investigation tasks** use far more than benchmark jobs. These are completed delegated runs from T3 history, not a controlled comparison:

| Model | Runs | Mean tokens/task | Median | API-equivalent/task | Tasks/month (cost-adjusted) |
|---|---:|---:|---:|---:|---:|
| Opus 5.5 | 34 | 980k | 109k | $0.654 | ~1,570 |
| Gemini 3.8 Flash high | 58 | 7.94M | 7.62M | $1.317 | ~1,975 |
| GPT-6.1-Sol | 14 | 263k | 84k | $0.111 | ~2,215 |

On real investigations Gemini high drops to about 2,000 tasks/month, close to the other two plans. Its generous allowance is matched by heavy token use. The Opus and Sol means are pulled up by a few large tasks. For repeated work from the same mix, the mean is the right denominator.

## Heavy model plus worker

A delegated job charges the heavy model's plan and the worker's plan separately. Capacity is set by whichever runs out first. These figures use the non-polling heavy cost from the offloading benchmark: Sol $0.042 per job, Opus about $0.255 per job.

| Heavy + worker | Tasks/month | Limited by | Solo heavy for comparison |
|---|---:|---|---:|
| Sol + Haiku | ~5,870 | ChatGPT Plus | 1,951 |
| Sol + Gemini | ~5,870 | ChatGPT Plus | 1,951 |
| Sol + Luna | ~4,920 | ChatGPT Plus | 1,951 |
| Opus + Luna | ~4,020 | Claude Pro | 2,659 |
| Opus + Gemini | ~4,020 | Claude Pro | 2,659 |
| Opus + Haiku | ~3,770 | Claude Pro | 2,659 |

- **Sol triples its capacity by delegating,** as long as it blocks rather than polls. With polling, Sol + Gemini managed only about 2,300 tasks/month.
- **Opus gains about 1.5×.** Each delegation still carries Opus's start-up cost of about $0.25.
- **Worker plans have room to spare.** Haiku on Claude Pro could carry about 60,000 tasks and Gemini about 10,000, so the heavy model's plan sets the ceiling.

On the broader benchmark mix, the original runs, in which Sol polled `task_status` (~$0.11 per job), give about 2,170 tasks/month for Sol + Haiku, 2,289 for Sol + Gemini and 1,996 for Sol + Luna. All are limited by ChatGPT Plus and barely above Sol solo's 1,951. Opus + Gemini comes to about 3,916, limited by Claude Pro.

### Measured Sol/high coordination on the instant jobs

These use each instant run's measured Sol parent cost, rather than substituting the separate $0.042 non-polling floor. Parent costs averaged about $0.08 per job.

| Sol/high + worker | Required plans | Tasks/month (cost-adjusted) | Tasks/month (token-only) | Limiting plan under cost assumption |
|---|---|---:|---:|---|
| Sol/high + Luna/medium | ChatGPT Plus | ~2,864 | ~3,100 | ChatGPT Plus |
| Sol/high + Luna/xhigh | ChatGPT Plus | ~2,787 | ~2,551 | ChatGPT Plus |
| Sol/high + Haiku 5.5/medium | ChatGPT Plus, Claude Pro | ~3,012 | ~6,589 | ChatGPT Plus |
| Sol/high + Haiku 5.5/xhigh | ChatGPT Plus, Claude Pro | ~3,141 | ~4,902 | ChatGPT Plus |

- Sol and Luna both consume Plus. Add their costs before dividing the Plus allowance.
- Sol and Haiku use separate pools. Compute capacity for Plus and Claude Pro separately, then take the smaller count.
- Under the API-cost assumption, Plus limits all four measured instant workflows. The worker-only counts in the preceding table exclude coordination.
- Parent cache variation is larger than the small medium/xhigh whole-workflow cost differences. The apparent difference in workflow capacity is inconclusive and does not show xhigh increasing capacity.

## Worker effort: medium vs xhigh

Sol (high) coordinated Haiku 5.5 and GPT-6-Luna at medium and at xhigh on three jobs (build-medium, ci-killed and the session summary), with instant log replay.

| Worker | Effort | Original key-match quality | Reviewed quality | Worker tokens/task | Worker API-equivalent/task |
|---|---|---:|---:|---:|---:|
| Luna | medium | 0.928 | 0.913 | 185k | $0.0055 |
| Luna | xhigh | 0.942 | 0.928 | 235k | $0.0083 |
| Haiku 5.5 | medium | 0.971 | 0.986 | 330k | $0.0468 |
| Haiku 5.5 | xhigh | 0.971 | 0.986 | 435k | $0.0612 |

The two log jobs scored 1.000 in every setting, including exact warning counts and build fanout. Only the summaries separated the settings.

| Summary worker | Medium keyword | Xhigh keyword | Medium reviewed | Xhigh reviewed |
|---|---:|---:|---:|---:|
| Luna | 18/23 | 19/23 | 17/23 | 18/23 |
| Haiku 5.5 | 21/23 | 21/23 | 22/23 | 22/23 |

Semantic review corrected four keyword-scoring errors. Luna's summaries described a no-lyrics policy, which the matcher incorrectly credited as a lyric-overlap validation. The matcher missed Haiku's explicit "3-gram check" and "must really run Codex" correction. The original scores remain available for comparison with the older timed runs, whose summaries were not semantically rescored.

- **Haiku tied at both efforts.** Both summaries recovered 22/23 weighted points after review.
- **Luna gained one summary fact at xhigh.** It read different parts of the transcript in each run, so coverage may explain the gain. Its older timed medium runs had the same original 0.942 mean as the new xhigh runs.
- **Worker consumption increased at xhigh.** Luna used 26.6% more processed tokens and 51.2% more API-equivalent cost than its fresh medium control. Haiku used 31.8% more tokens and 30.8% more cost.
- **Haiku summary cost is dominated by the large prompt.** One above-100k, one-hour cache write accounts for about $0.103 of the medium summary's $0.118 and $0.116 of the xhigh summary's $0.149. The xhigh run also generated more output and made another request.

This is one attempt per job and effort. Medium remains a practical default for these simple tasks, not a statistically established ranking. Whole-workflow differences are inconclusive because Sol parent caching varies between runs.

### Execution and scoring checks

- The final dataset contains 12 scored trials: two workers, two effort settings, and three jobs. All eight CI/build outputs matched their original log bytes and expected exit codes.
- Codex native turn-context records confirm Luna medium/xhigh and Sol/high. All six Haiku SDK request records confirm the assigned model and medium/xhigh setting. These are client-side request values; server-applied effort is not independently observable.
- Two Haiku summary attempts were excluded. A quota-failed worker automatically resumed after reset despite its parent's cancellation. The retry reused its directory and read the earlier summary. The scored replacement used a fresh directory.
- The 12 scored workflows consumed 6,125,742 processed tokens, worth $1.3288 at API-equivalent rates. The two excluded attempts added 963,301 tokens and $0.3413. These totals exclude the orchestrator and review agent.
- One Luna medium worker searched outside its task folder for AGENTS.md. The search returned no files. Its report was correct, but the protocol violation remains recorded.

## Caveats

- **Usage limits, not contracts.** These plans publish usage limits, not fixed token or dollar allowances. The estimates assume the weekly meter scales roughly linearly with this workload and can be used in full. Five-hour windows still limit how fast the allowance can be spent.
- **Meters are account-wide.** Usage from the web or other devices doesn't appear in T3's records, so the allowances may be understated.
- **Timed replays inflate Codex workers.** Benchmark jobs replayed their logs over 3–5 minutes. Codex models pay a request for each shell yield while waiting, about 10 extra requests per job. Claude Code's Bash blocks through the wait in one call. Sol's and Luna's per-task tokens are therefore higher than pure analysis would need. Sol solo would likely go further than 1,951 tasks/month on instant jobs.
- **Small sample.** The allowance calibration covers 48 hours. The broader benchmark has 11–22 runs per model, while the later instant comparison has one run per job and effort. The log jobs are easy enough that quality reaches a ceiling.
- **No Fable data.** There is no comparable Fable benchmark, so no Fable task count is given.
