# DeepSeek V4 Flash code review in GitHub Actions

Published July 31, 2026 · updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

**Use [DeepSeek V4.1 Flash](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions) instead of this model for new setups.** It is the newer version, it is J-Bot Review's default model, and it is $0 on OpenCode for a limited time. V4 Flash's free OpenCode, Cline and OpenRouter routes have ended. This page keeps the metered setup for V4 Flash 0731 and the benchmarks DeepSeek published in July 2026.

Official replaces Preview · same API id

On July 31, DeepSeek replaced V4-Flash-Preview with **DeepSeek-V4-Flash-0731** behind the unchanged `deepseek-v4-flash` id. It launched as a public beta. DeepSeek says the architecture and size are unchanged; the improvement comes from new post-training focused on agent work. The V4 Pro API and DeepSeek's app/web models were not part of this update.

## OpenRouter setup in three steps

1. **Create an OpenRouter API key.** Save it as the repository secret `OPENROUTER_API_KEY` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`.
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
          model: openrouter/deepseek/deepseek-v4-flash-0731
          openrouter-api-key: ${{ secrets.OPENROUTER_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What happened to the free routes

We checked the live catalogs on December 27, 2026. OpenCode, Cline and OpenRouter no longer list a $0 V4 Flash id. This page also used to list free aliases on three smaller gateways. We didn't recheck those, so we removed them. OpenRouter lists `deepseek/deepseek-v4-flash-0731` at $0.06 per million input tokens and $0.18 per million output.

## The official 0731 agent benchmarks

DeepSeek published nine agent and coding-agent results with the official release. These are DeepSeek's reported scores, not J-Bot evaluations:

82.7Terminal-Bench 2.1

54.2NL2Repo

76.7Cybergym

54.4DeepSWE

70.3Toolathlon verified

25.2Agent Last Exam

25.1Automation Bench (Public)

68.7DSBench-FullStack

59.6DSBench-Hard

DeepSeek identifies DSBench-FullStack and DSBench-Hard as internal test sets. For the public code-agent benchmarks, it used the not-yet-released DeepSeek Harness in minimal mode, max effort, `temperature=1.0`, and `top_p=0.95`. [Read the release notes →](https://api-docs.deepseek.com/updates/)

## Same agent-performance band, very different price

The overlapping vendor tables put official V4 Flash in Gemini 3.6 Flash's agentic coding range. DeepSeek's reported scores are slightly higher on the two named overlaps—but this is **directional, not a controlled head-to-head**.

Published measureDeepSeek V4 FlashGemini 3.6 Flash

Terminal-Bench 2.182.778.0

DeepSWE54.449.0 (v1.1)

Input / 1M tokens$0.14 (cache miss)$1.50 (no cache)

Output / 1M tokens$0.28$7.50

> **≈11× cheaper**uncached input list price
>
> **≈27× cheaper**output list price

Why the qualification matters: DeepSeek used its own forthcoming harness at max effort; Google's Terminal-Bench result uses the Terminus-2 harness, and Google labels its software-engineering result DeepSWE v1.1. Prices are directly comparable public API list rates checked July 31, 2026. DeepSeek says a future peak window will charge 2× its regular rates, with the effective date still to be announced. Sources: [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/) and [Google's Gemini 3.6 Flash model card](https://deepmind.google/models/gemini/flash/).

## Normal reviews versus the published benchmark setup

J-Bot's native-provider default is medium reasoning effort. DeepSeek ran the released code-agent benchmarks at max effort. To ask J-Bot for the closest available effort setting, add this input:

```
model-options: '{"reasoningEffort":"max"}'
```

This still does not reproduce DeepSeek's benchmark: its harness has not been released, and J-Bot uses its own review prompts, read-only tools, finding schema, and verification pass. Use max when depth matters more than latency; keep the default medium for everyday PR throughput.

## Where the diff goes

- **Your runner stays in control.** The review runs inside GitHub Actions with read-only repository access; write permissions are used only to post review output.
- **The provider you select receives the diff and the files the reviewer reads.** With the setup above, that is OpenRouter and the host it picks. They set the retention and training terms, so read both policies before you send private code.
- **Fork PRs cannot read the key.** GitHub does not pass repository secrets to `pull_request` workflows from forks.

## FAQ

### Is this the official DeepSeek V4 Flash or the Preview model?

It is the official DeepSeek-V4-Flash-0731 model, released as an API public beta on 2026-07-31. DeepSeek replaced V4-Flash-Preview behind the existing `deepseek-v4-flash` id, so the calling method did not change. DeepSeek says the architecture and size are unchanged; the model was re-post-trained for stronger agent capabilities.

### Which J-Bot route gets the official DeepSeek V4 Flash?

OpenRouter lists the July 31 version as `deepseek/deepseek-v4-flash-0731`. In J-Bot, set `model: openrouter/deepseek/deepseek-v4-flash-0731`.

### Is DeepSeek V4 Flash on par with Gemini 3.6 Flash, and how much cheaper is it?

The vendors' published agent results place them in the same performance band: DeepSeek reports 82.7 on Terminal-Bench 2.1 and 54.4 on DeepSWE; Google reports 78.0 and 49.0 for Gemini 3.6 Flash. This is directional rather than a controlled head-to-head because the harnesses differ. At direct API list rates checked 2026-07-31, DeepSeek cost $0.14 per million uncached input tokens and $0.28 per million output tokens, versus Gemini's $1.50 and $7.50—about 11 times and 27 times cheaper respectively.

### Where is DeepSeek V4 Flash free for J-Bot Review?

Nowhere we could confirm on December 27, 2026. OpenCode, Cline and OpenRouter no longer list a $0 V4 Flash id. The newer DeepSeek V4.1 Flash is $0 on OpenCode for a limited time as `opencode/deepseek-v4.1-flash-free`.

## Related

- **Guide** — [DeepSeek V4.1 Flash code review](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions): The newer model, with routes, prices and review times.
- **Guide** — [Which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review): The $0 models that work now.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/deepseek-v4-flash-code-review-github-actions](https://www.pgupai.com/guides/deepseek-v4-flash-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
