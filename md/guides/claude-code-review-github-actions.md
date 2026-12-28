# Claude code review in GitHub Actions

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

To get **Claude reviewing your pull requests inside your own GitHub Actions**, add one workflow file and one repo secret (`ANTHROPIC_API_KEY`). J-Bot Review — an open-source (MIT) action — drives Claude on **your key and your runner**, and comments on the changed lines after a separate session checks each finding. No reviewer SaaS, **$0 per seat** added.

> **Using a Claude Pro/Max subscription?**
>
> A Claude _subscription seat_ is not a supported CI credential today — Claude runs on your Anthropic API key, per-token. If you want to reuse a subscription you already pay for, **Codex (ChatGPT Plus/Pro), Cursor, Devin, Kilo, Command Code, Grok Build, and Qoder** seats are supported: [CLI subscription code review →](https://www.pgupai.com/guides/cli-subscription-code-review)

## Setup in three steps

1. **Add the secret.** Create an API key in the [Anthropic Console](https://console.anthropic.com/) and save it as the repository secret `ANTHROPIC_API_KEY` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`.
3. **Open a pull request.** Claude reviews the pull request on your runner and posts review comments with a verdict.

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
          model: anthropic/claude-sonnet-4-6   # or another Claude model
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What Claude reviews, exactly

- **The changes in the PR,** with access to your checkout for context. After a later push, J-Bot may review only the affected files.
- **Your house rules:** the reviewer discovers `AGENTS.md`, `REVIEW.md`, `.coderabbit.yaml`, `greptile.json`, and Cursor rules, and reviews against them.
- **Checked findings:** a separate session tries to confirm or refute each finding. Refuted findings are dropped, and unconfirmed ones are listed apart in the review summary.

## Cost & privacy

- **You pay Anthropic only.** J-Bot adds no per-seat or per-review charge. The defaults are one review pass with prompt caching on.
- **Effort is the biggest lever.** On Claude Haiku 5.5 one review cost $0.015 at low effort and $1.25 at max; [the Haiku 5.5 benchmark](https://www.pgupai.com/guides/claude-haiku-5-5-code-review-github-actions) shows what each level found.
- **Data path:** only the diff and the context the agent requests reach the Anthropic API, under your own account and its retention terms. If you route Claude through an OpenCode gateway, that gateway sees them too. By default, no other service does. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.
- **Fork PRs:** on `pull_request` events GitHub strips secrets from fork PRs, so outside contributors can't spend your key.
- **Untrusted PRs:** the reviewer can run shell commands on your runner. J-Bot blocks common ones that change files, which stops accidents, not a deliberate prompt injection. [Security notes](https://github.com/pgup-ai/jbot-review/blob/main/docs/providers.md#security).

## FAQ

### Can I use my Claude Pro or Max subscription instead of an API key?

Not today — a Claude Pro/Max subscription seat is not a supported CI credential in J-Bot Review, so Claude runs on your own Anthropic API key (pay-per-token) or through an OpenCode gateway. If you want to reuse a subscription you already pay for, [Codex (ChatGPT Plus/Pro), Cursor, Devin, Kilo, Command Code, Grok Build, and Qoder seats are supported](https://www.pgupai.com/guides/cli-subscription-code-review).

### Which Claude models can review my PRs?

Any Claude model your Anthropic account can call. Set `model` to `anthropic/<model>`, such as `anthropic/claude-sonnet-4-6` or `anthropic/claude-haiku-5-5`. You can also route Claude through an OpenCode gateway instead of the direct Anthropic provider.

### Does Anthropic see my whole repository?

No. The action reads your checkout on your own runner. What reaches the API is the pull-request diff and the context the reviewing agent requests, sent under your own Anthropic account and its data-retention terms. No third-party reviewer service is involved.

### What does Claude code review cost per PR?

Whatever your Anthropic API usage costs — J-Bot Review itself adds no charge and no per-seat fee. By default J-Bot makes one review pass and checks each finding in a separate session. A lower reasoning effort cuts the cost further.

## Related

- **Benchmark** — [Claude Haiku 5.5 code review](https://www.pgupai.com/guides/claude-haiku-5-5-code-review-github-actions): Five effort levels on one pull request: cost, time and bugs found.
- **Guide** — [Review PRs with a CLI subscription](https://www.pgupai.com/guides/cli-subscription-code-review): Codex, Cursor, Devin, Kilo, Command Code, Grok Build, Qoder — reuse the seat you pay for.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.
- **Guide** — [Codex code review in GitHub Actions](https://www.pgupai.com/guides/codex-code-review-github-actions): Prefer the seat-reuse path? Your ChatGPT Plus/Pro subscription works today.

---

_Markdown representation of [https://www.pgupai.com/guides/claude-code-review-github-actions](https://www.pgupai.com/guides/claude-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
