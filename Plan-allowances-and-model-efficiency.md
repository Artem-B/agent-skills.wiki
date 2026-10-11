How much work the three $20 plans buy, estimated from T3 Code's local usage records, and how far that goes per task for each model. October 2026. Companion to [Offloading watch tasks to cheaper models](Offloading-watch-tasks-to-cheaper-models), whose benchmark supplies the per-task numbers.

All dollar figures are **API-equivalent**: the tokens priced at public API list rates. They are not charges on top of the subscription. They are a way to compare plans whose limits are only shown as usage percentages.

## Bottom line

| Plan | Price/month | Est. tokens/month | API-equivalent/month | Benchmark tasks/month, main model |
|---|---:|---:|---:|---:|
| ChatGPT Plus (Codex) | $20.00 | 1.19B | ~$247 | ~1,950 (GPT-6.1-Sol high) |
| Claude Pro | $20.00 | 2.24B | ~$1,026 | ~2,660 (Opus 5.5 high) |
| Google AI Pro (Antigravity) | $19.99 | 14.80B | ~$2,601 | ~10,000 (Gemini 3.8 Flash medium) |

- **Google AI Pro buys the most by far,** but Gemini spends it fast. It processes 1.8× Sol's tokens per task and writes 10× Sol's output. Its 10.5× API-equivalent allowance over ChatGPT Plus becomes about 5× as many tasks, not the 12× that raw token allowances suggest.
- **Claude Pro is worth about 4× ChatGPT Plus in API-equivalent dollars.** Opus costs 3× Sol per task, so the two plans run a similar number of solo tasks.
- **Cheap workers stretch a plan furthest:**
  - Haiku: about 60,000 tasks/month on Claude Pro.
  - Luna: about 30,000 on ChatGPT Plus.
- **Delegating also stretches the heavy model's plan:** a non-polling Sol heavy with a Haiku or Gemini worker runs about 5,900 tasks/month, 3× Sol solo.
- **Medium effort is the right default for workers.** xhigh used 27–32% more worker tokens for no reliable quality gain.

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

Neither column is an official limit, and subscription quota weights need not match API prices. The two columns bracket the estimate. The cost-adjusted one is the better guide when switching models, because the quota was calibrated on a different model mix. Cross-model figures (Luna, Haiku) are less firm than those for each plan's main model.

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

## Worker effort: medium vs xhigh

Sol (high) coordinated Haiku 5.5 and GPT-6-Luna at medium and at xhigh on three jobs (build-medium, ci-killed and the session summary), with instant log replay.

| Worker | Effort | Mean quality | Worker tokens/task | Worker API-equivalent/task |
|---|---|---:|---:|---:|
| Luna | medium | 0.928 | 185k | $0.0055 |
| Luna | xhigh | 0.942 | 235k | $0.0083 |
| Haiku | medium | 0.971 | 330k | $0.0468 |
| Haiku | xhigh | 0.971 | 435k | $0.0612 |

- **Haiku tied.** Both efforts scored 1.00 on both log jobs and 22/23 on the summary when judged by hand.
- **Luna gained one summary fact at xhigh,** but read different parts of the transcript in each run, so the gain may come from coverage rather than effort. Its older timed medium runs scored the same 0.942.
- **xhigh cost more:** +27% worker tokens and +51% worker cost for Luna, +32% and +31% for Haiku. The worker is a small part of the whole job, though. Run-to-run variation in the parent's caching was larger than the effort effect.

This is one attempt per job and effort, so treat medium as a practical default, not a ranking.

## Caveats

- **Usage limits, not contracts.** These plans publish usage limits, not fixed token or dollar allowances. The estimates assume the weekly meter scales roughly linearly with this workload and can be used in full. Five-hour windows still limit how fast the allowance can be spent.
- **Meters are account-wide.** Usage from the web or other devices doesn't appear in T3's records, so the allowances may be understated.
- **Timed replays inflate Codex workers.** Benchmark jobs replayed their logs over 3–5 minutes. Codex models pay a request for each shell yield while waiting, about 10 extra requests per job. Claude Code's Bash blocks through the wait in one call. Sol's and Luna's per-task tokens are therefore higher than pure analysis would need. Sol solo would likely go further than 1,951 tasks/month on instant jobs.
- **Small sample.** The quota window is 48 hours, with 11–22 benchmark runs per model. The jobs are easy enough that quality barely separates the models.
- **No Fable data.** There is no comparable Fable benchmark, so no Fable task count is given.
