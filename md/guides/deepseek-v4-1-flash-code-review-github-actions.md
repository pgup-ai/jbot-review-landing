# DeepSeek V4.1 Flash code review in GitHub Actions

Published September 26, 2026 · routes and prices checked December 27, 2026 · tests run in September 2026 unless dated · applies to pgup-ai/jbot-review-action v0

**DeepSeek V4.1 Flash is free for code review on OpenCode Zen for a limited time, and metered routes start at $0.02 per million input tokens.** It’s a thorough reviewer and a slow one. On OpenCode Go, small pull requests took 7 to 13 minutes in our tests and a 234 KB change took up to 29. Through Command Code, a 16 KB change took about six minutes. One review on OpenCode’s free route in December took 344 seconds.

> **Current version: December 14, 2026 · separate from V4 Flash**
>
> DeepSeek released V4.1 Flash on September 10, 2026 and updated it on December 14. OpenCode’s ids now serve the December version. The review times below are from earlier versions. OpenRouter describes V4.1 Flash as a sparse mixture-of-experts model and the first built on DeepSeek’s Causal Encoder-Decoder architecture. Its model ids differ from V4 Flash’s. For the older model, see the [DeepSeek V4 Flash guide](https://www.pgupai.com/guides/deepseek-v4-flash-code-review-github-actions).

## Free OpenCode setup in three steps

1. **Create an OpenCode API key.** Save it as the repository secret `OPENCODE_API_KEY` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`. The `-free` suffix selects the $0 route.
3. **Open a pull request.** J-Bot reads the base…head diff and posts diff-anchored findings with a verdict. A separate session tries to disprove each finding before it posts.

`.github/workflows/jbot-review.yml`

```yaml
name: J-Bot Code Review
on:
  pull_request: { types: [opened, reopened, ready_for_review, synchronize] }

concurrency:
  group: jbot-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write
  issues: write
  checks: read

jobs:
  review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - uses: pgup-ai/jbot-review-action@v0
        with:
          model: opencode/deepseek-v4.1-flash-free
          opencode-api-key: ${{ secrets.OPENCODE_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

The free route has a 200,000-token context and OpenCode doesn’t publish its limits. For steady daily use, a metered route is cheap. The same key works for OpenCode Go:

`.github/workflows/jbot-review.yml · OpenCode Go route`

```yaml
      - uses: pgup-ai/jbot-review-action@v0
        with:
          model: opencode-go/deepseek-v4.1-flash
          opencode-api-key: ${{ secrets.OPENCODE_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Ten routes, ten exact model ids

The first segment of each id selects the provider. Prices are per million input and output tokens from each live catalog on 2026-12-27. Ids that end in `-1214` pin the December 14 version. Some hosts charge double at DeepSeek’s peak hours.

**OpenCode Zen free** (Limited time · $0 / $0)

`model: opencode/deepseek-v4.1-flash-free`
`opencode-api-key`

**OpenCode Zen** (Catalog · $0.12 / $0.48)

`model: opencode/deepseek-v4.1-flash`
`opencode-api-key`

**OpenCode Go** (Go plan · $0.15 / $0.60)

`model: opencode-go/deepseek-v4.1-flash`
`opencode-api-key`

**OpenRouter** (Catalog · $0.02 / $0.10)

`model: openrouter/deepseek/deepseek-v4.1-flash-1214`
`openrouter-api-key`

**Vercel AI Gateway** (Catalog · $0.25 / $1.00)

`model: vercel/deepseek/deepseek-v4.1-flash-1214`
`ai-gateway-api-key`

**Fireworks** (Catalog · $0.15 / $0.60)

`model: fireworks-ai/accounts/fireworks/models/deepseek-v4p1-flash-1214`
`fireworks-api-key`

**Kilo** (Catalog · $0.25 / $1.00)

`model: kilo/deepseek/deepseek-v4.1-flash-1214`
`kilo-auth`

**Command Code** (CLI seat · low, high, max)

`model: commandcode/deepseek/deepseek-v4.1-flash`
`commandcode-access-key`

**Cline credits** (Metered · ends Jan 15, 2027)

`model: cline/deepseek/deepseek-v4.1-flash`
`cline-auth`

**ClinePass** (Subscription · ends Jan 15, 2027)

`model: cline-pass/deepseek-v4.1-flash`
`cline-auth`

Command Code accepts `low`, `high` and `max` effort for this model, with no `medium`, and J-Bot maps its effort setting onto those tiers. On Vercel, a [Token Pass](https://www.pgupai.com/guides/vercel-token-pass-code-review) ($5 per team per month) includes a capped monthly allowance for this model. Cline credits and ClinePass [stop working on January 15, 2027](https://docs.cline.bot/joining-replit).

## How it performed

Review time grows with the pull request. These are OpenCode Go runs from September 23 to 26, two to four per pull request. Some used J-Bot’s defaults and some used variants we were testing, so read the ranges as rough.

| Pull request | Review time | Tool calls | Cost on OpenCode Go |
| --- | --- | --- | --- |
| Small: 3 to 7 files, 12 to 30 KB of diff | 7 to 13 min | 56 to 110 | $0.08 to $0.20 |
| Medium: 11 or 12 files, 28 to 54 KB | 10 to 21 min | 190 to 330 | $0.26 to $0.45 |
| Large: 45 files, 234 KB | 18 to 29 min | 170 to 260 | $0.42 to $0.74 |

- **Handing it context barely helps.** J-Bot’s context pack cut DeepSeek’s turns by 8%. It cut another free model’s by 45%.
- **Command Code was quicker.** Through Command Code, the same model reviewed a 4-file, 16 KB change to J-Bot’s own repository in 339 to 380 seconds, with 12 to 22 tool calls per session.
- **It went to the web.** A production review of a two-file frontend change took 12 minutes. Nine of them went mostly to web searches, page fetches and short scripts that pulled a grid library’s source from a CDN. The model wanted to know how the library groups rows. J-Bot now strips the web and code-execution tools from OpenCode review sessions and blocks `curl` and `wget` in their shell. A claim about a library’s internals has to come from the library’s code in the repository. Without it, the reviewer has to phrase it as an open question at advisory severity.
- **Reading less cost a finding.** We tried telling the guideline pass to read only the guidance J-Bot hands it. It made 41% fewer tool calls across two pull requests. On one of them it also missed a written testing rule in both runs, and the unchanged pass caught it both times. The rule was in its prompt the whole time. We kept the pass free to read.
- **On Cline’s free tier, which has since ended for this model, it ran out of time verifying.** With Cline reading the checkout, a 12-file review took 706 seconds. Most of its tool calls were shell commands, and verification hit its 300-second budget, so its three findings were held back.
- **Low effort still reasons a lot.** OpenCode passes the effort setting through and DeepSeek honors it, but at low effort it still produced about 44,000 reasoning tokens on a 25 KB diff.

If you need a review in minutes, run the model through Command Code or pick a [faster free model](https://www.pgupai.com/guides/free-ai-models-code-review). On OpenCode Go, give big changes room. The 234 KB change took up to 29 minutes, and J-Bot’s default budget is 30 minutes. A main review that runs out of time now posts what it finished, lists what it didn’t, and fails the job by default, so raise `time-budget-minutes` for changes that size.

## Where the diff goes

- **The free route runs under OpenCode’s terms.** As of December 27, 2026, OpenCode says its provider keeps no data and doesn’t train on it. That is OpenCode’s statement, not a J-Bot guarantee.
- **Open weights, hosted routes.** The weights are public, so you can serve the model yourself and connect J-Bot through the [OpenAI-compatible provider](https://www.pgupai.com/guides/openai-compatible-code-review-github-actions).
- **On Cline, every tool is approved.** Cline works in the checkout in plan mode with its shell and write tools auto-approved, and a checkout’s `.cline/hooks` and `.clinerules` load. Its tools include web search, so the model can send search queries of its own. J-Bot documents this as an accepted risk on CI runners, so use the Cline route on repositories where you trust the people opening pull requests.
- **Your code goes to the provider you configure.** The review runs on your GitHub Actions runner. By default, J-Bot sends the diff and the files it reads only to that provider. A gateway can pass them on to the company hosting the model, under the gateway’s terms. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.
- **Fork pull requests can’t read the key.** GitHub doesn’t pass repository secrets to `pull_request` workflows from forks.

## FAQ

### Is DeepSeek V4.1 Flash free for code review?

Yes, on OpenCode Zen for a limited time, as of December 27, 2026: `opencode/deepseek-v4.1-flash-free`. OpenCode says the provider keeps no data and doesn’t train on it. Cline’s free tier no longer includes this model. The other routes are paid, by token, plan, subscription or CLI seat.

### How is DeepSeek V4.1 Flash different from V4 Flash?

It’s a new model, released 2026-09-10. OpenRouter describes it as the first DeepSeek model built on the Causal Encoder-Decoder architecture. The model ids differ too: V4.1 uses `deepseek-v4.1-flash`, while V4 Flash uses `deepseek-v4-flash`.

### Why is DeepSeek V4.1 Flash slow at code review?

It reads and searches a lot before it answers. On OpenCode Go it made 56 to 110 tool calls on small pull requests and up to about 330 on bigger ones. Even at low reasoning effort it produced about 44,000 reasoning tokens on a 25 KB diff. Small pull requests took 7 to 13 minutes and a 234 KB change took up to 29. Through Command Code, a 16 KB change took about six minutes.

### Which DeepSeek V4.1 Flash route is cheapest?

OpenCode Zen’s free route costs nothing while it lasts. Among metered routes on December 27, 2026, OpenRouter lists the December 14 version at $0.02 per million input tokens and $0.10 per million output, OpenCode Zen lists $0.12 and $0.48, OpenCode Go and Fireworks $0.15 and $0.60, and Vercel and Kilo $0.25 and $1.

## Related

- **Guide** — [Which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review): DeepSeek V4.1 Flash against the other free models.
- **Guide** — [DeepSeek V4 Flash code review](https://www.pgupai.com/guides/deepseek-v4-flash-code-review-github-actions): Routes and benchmarks for the previous model.
- **Guide** — [Cline code review](https://www.pgupai.com/guides/cline-code-review-github-actions): Save a Cline login for CI and pick a billing mode.

In October, Step 5 Preview found the same number of known issues as DeepSeek V4.1 Flash on two production pull requests. It was slower on one and faster on the other. Read the [Step 5 Preview vs DeepSeek V4.1 Flash comparison](https://www.pgupai.com/guides/step-5-preview-code-review-github-actions).

In December, DeepSeek V4.1 Flash found 5 bugs for $0.28 on two pull requests. GPT-6.2 Sol found 13 for $8.79. The [eight-model code review benchmark](https://www.pgupai.com/guides/ai-code-review-model-comparison) has the full results.

We later tested whether extra search context and slimmer compliance could improve this baseline. Read the [DeepSeek V4.1 Flash optimization results](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-optimization).

---

_Markdown representation of [https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
