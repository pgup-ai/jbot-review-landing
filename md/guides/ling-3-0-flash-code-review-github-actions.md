# Ling 3.0 Flash code review in GitHub Actions

Published July 23, 2026 · updated December 27, 2026 after the free routes ended · applies to pgup-ai/jbot-review-action v0

**The four free Ling 3.0 Flash routes this page listed have ended.** On December 27, 2026, OpenCode, OpenRouter and Command Code no longer listed the model. Kilo still lists it at $0.021 per million input tokens and $0.063 per million output. For a model that is $0 today, see [which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review).

> **Metered on Kilo · checked December 27, 2026**
>
> We ran the free Kilo route with J-Bot Review in July. We haven't rerun the metered one. Newer Ling models exist, and we haven't tested those.

## Kilo setup in three steps

1. **Save your Kilo login.** Run `kilo auth login`, then save the login file as the repository secret `KILO_AUTH_CONTENT`. The [Kilo guide](https://www.pgupai.com/guides/kilo-code-review-github-actions) covers the details. Use it only on repositories whose pull request authors you trust.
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
          model: kilo/inclusionai/ling-3.0-flash
          kilo-auth: ${{ secrets.KILO_AUTH_CONTENT }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What Ling 3.0 Flash offers

- **It spends compute selectively.** [Kilo's launch note](https://blog.kilo.ai/p/announcing-ling-30-flash-free-on) describes a 124B-parameter mixture-of-experts model that activates about 5.1B parameters per token, aiming for useful agentic work without frontier-model latency.
- **Context.** Kilo lists a 256,000-token window.
- **It supports agent workflows.** The launch description emphasizes coding, tool use, multi-turn execution, and token efficiency rather than chat-only benchmarks.
- **J-Bot adds $0.** The Action is MIT-licensed, with no reviewer service and no per-seat fee. You pay Kilo and normal GitHub Actions minutes.

## Where the diff goes

- **Your runner stays in control.** The review session runs headless on your GitHub Actions runner with read-only repository access.
- **The route determines the destination.** Each provider uses its corresponding account or authenticated CLI backend. J-Bot does not proxy the diff through a hosted reviewer service.
- **Trusted pull requests only.** Kilo runs in its own read-only mode, but it inherits the job’s environment, including the GitHub token and your Kilo login. Pull requests from branches in your repository get those secrets, so don’t use this setup if you don’t trust everyone who can push.
- **Fork PRs cannot read the key.** GitHub does not pass repository secrets to `pull_request` workflows from forks.
- **Findings are verified.** A separate session tries to disprove each finding before J-Bot posts it.

## FAQ

### Is Ling 3.0 Flash free for pull-request review?

Not any more. On December 27, 2026 we found no $0 route. Kilo lists it at $0.021 per million input tokens and $0.063 per million output. J-Bot adds no charge of its own.

### What model id does Ling 3.0 Flash use on each provider?

Kilo uses `kilo/inclusionai/ling-3.0-flash`. OpenCode, OpenRouter and Command Code no longer list the model as of December 27, 2026.

### Which free model should I use instead?

Muse Ember 1.1 for speed, if OpenCode offers it in your region, or DeepSeek V4.1 Flash for depth. Both are $0 on OpenCode Zen for a limited time as of December 27, 2026.

### Has Ling 3.0 Flash been tested with J-Bot?

Yes, on the free Kilo, OpenRouter and Command Code routes on 2026-07-23. Those routes have ended, and we have not rerun the metered Kilo route.

## Related

- **Guide** — [Kilo code review in GitHub Actions](https://www.pgupai.com/guides/kilo-code-review-github-actions): Capture Kilo auth once, then pin Ling or another model available to your account.
- **Guide** — [Command Code review in GitHub Actions](https://www.pgupai.com/guides/command-code-review-github-actions): Reuse the access key from your Command Code account inside GitHub Actions.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/ling-3-0-flash-code-review-github-actions](https://www.pgupai.com/guides/ling-3-0-flash-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
