# Kimi K3 code review in GitHub Actions

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

**Kimi K3 can review your pull requests inside your own GitHub Actions.** J-Bot Review is an open-source (MIT) GitHub Action that reviews with the model you choose. This page uses OpenCode Go; you can also use a Kimi Coding Plan key or OpenRouter. It takes one secret and one workflow file, and J-Bot adds **$0** of its own.

## Setup in three steps

1. **Get the key.** Subscribe to [OpenCode Go](https://opencode.ai/docs/console/go/) ($10/month) and create an API key. Save it as the repository secret `OPENCODE_API_KEY` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`.
3. **Open a pull request.** K3 reviews the pull request on your runner and comments on the changed lines, with a verdict.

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
  issues: write        # PR reactions use the issues API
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
          model: opencode-go/kimi-k3
          opencode-api-key: ${{ secrets.OPENCODE_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What K3 review costs

- **OpenCode Go is flat-rate, not unlimited.** It costs $10 per month. How much K3 usage that includes depends on [OpenCode's current limits](https://opencode.ai/docs/console/go/): you can use up to 20% of the monthly allowance in 5 hours and 50% in a week.
- **API rates:** $3 per million input tokens, $0.30 on cache hits, and $15 per million output, with a 1M-token context.
- **A cheaper option:** `model: opencode-go/kimi-k3.1-pro` uses Kimi K3.1 Pro, priced at $2 input, $0.20 cached input, and $10 output.
- **J-Bot's own line item is $0.** You pay the gateway plus normal CI minutes.

Prices checked December 27, 2026.

## Other ways to run K3

- **Kimi Coding Plan:** save your key as `KIMI_API_KEY` and pass it through `kimi-api-key`. Use `model: kimi-code-plan-global/k3` for keys from kimi.ai or `model: kimi-code-plan-cn/k3` for keys from kimi.com.
- **OpenRouter:** use `model: openrouter/moonshotai/kimi-k3` with `openrouter-api-key`. Several hosts serve K3 there, and their prices differ.
- **Your own servers:** [K3's weights](https://huggingface.co/moonshotai/Kimi-K3) are public. Serve them behind an [OpenAI-compatible endpoint](https://www.pgupai.com/guides/openai-compatible-code-review-github-actions).
- **ClinePass:** it includes `cline-pass/kimi-k3`, but [ClinePass ends January 15, 2027](https://www.pgupai.com/guides/cline-code-review-github-actions).

## K3 on a test diff

On July 17, 2026 we gave K3 a planted regression: a pagination helper where `Math.ceil` became `Math.floor` behind a new zero-guard. It flagged the dropped last page with a counterexample (`total=10, perPage=3` gives 4 pages, not 3) and said the guard itself was fine. This was one small test, not a benchmark.

## Where the diff goes

- **Your runner.** The review session runs headless on your GitHub Actions runner with `contents: read`; write scopes exist only to post comments and reactions. It can run shell commands there. J-Bot blocks common ones that change files, which stops accidents, not a deliberate prompt injection. [Security notes](https://github.com/pgup-ai/jbot-review/blob/main/docs/providers.md#security).
- **One recipient by default.** The diff and any code the reviewer reads go to the gateway you configured, here OpenCode, on your own key. The gateway can pass them on to the company hosting the model. There is no reviewer service in the loop. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.
- **Fork PRs can't leak the key.** GitHub strips secrets from `pull_request` events on fork PRs, so outside contributors never see `OPENCODE_API_KEY`.
- **Findings are checked before they post.** A separate session tries to confirm or refute each finding. Refuted findings are dropped, and unconfirmed ones are listed apart in the review summary.

## FAQ

### Is Kimi K3 free to use for PR review?

We found no free K3 option in OpenCode Go, OpenCode Zen, or Kilo when we checked on December 27, 2026. OpenCode Go costs $10 per month. API rates are $3 per million input tokens ($0.30 on cache hits) and $15 per million output.

### What do I set for model?

Use `opencode-go/kimi-k3` for OpenCode Go, `openrouter/moonshotai/kimi-k3` for OpenRouter, and `kimi-code-plan-global/k3` or `kimi-code-plan-cn/k3` for a Kimi Coding Plan key. The part before the first slash selects the provider.

### Does K3 work with a Cline subscription?

Yes, until January 15, 2027, when ClinePass and Cline credits end. If you already have ClinePass, set `model: cline-pass/kimi-k3` and replace the OpenCode key with `cline-auth`. The [Cline guide](https://www.pgupai.com/guides/cline-code-review-github-actions) shows how. New Cline account sign-ups are closed.

### Are K3's weights open, and under what license?

The weights are on Hugging Face under Moonshot's own Kimi K3 License. It allows commercial use, with extra terms for large model-hosting businesses and very large products. Read the license before you serve K3 to others.

## Related

- **Guide** — [Review PRs with a CLI subscription](https://www.pgupai.com/guides/cli-subscription-code-review): Codex, Cursor, Devin, Kilo, Command Code, Grok Build, Qoder — reuse the seat you pay for.
- **Guide** — [Kilo code review in GitHub Actions](https://www.pgupai.com/guides/kilo-code-review-github-actions): Uses a free gateway model by default, so you can try J-Bot at $0.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/kimi-code-review-github-actions](https://www.pgupai.com/guides/kimi-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
