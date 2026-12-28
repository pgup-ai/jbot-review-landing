# Muse Spark 1.3 code review in GitHub Actions

Published August 20, 2026 · updated December 27, 2026, when the free route was gone · applies to pgup-ai/jbot-review-action v0

**Meta's Muse Spark 1.3, released on 2026-09-02, no longer has a $0 route we can find.** OpenCode dropped the free contributor id this page used to recommend. The metered routes cost $1.25 per million input tokens and $4.25 per million output. In our tests it ran fast but often posted nothing, so we don't recommend it as a first choice. For a free model that works today, see [which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review).

> **Checked December 27, 2026 · paid only**
>
> If your workflow still names `opencode/muse-spark-1.3-contributor-free`, change `model`. `opencode/muse-spark-1.3` is the same model at the metered price. `opencode/muse-ember-1.1-free` is a different Meta model that is $0 for a limited time.

## OpenCode setup in three steps

1. **Create an OpenCode API key.** Save it as the repository secret `OPENCODE_API_KEY` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`. The `opencode/` prefix selects the provider, so no separate `provider` input is needed.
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
          model: opencode/muse-spark-1.3
          opencode-api-key: ${{ secrets.OPENCODE_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Four routes, four exact model ids

Pick the route where you already manage credentials. The first segment of each id selects the provider, so the Action's deprecated `provider` input can stay unset. The OpenCode, Kilo and OpenRouter prices are list rates per million input and output tokens, read from their live catalogs on December 27, 2026. Command Code runs on your seat.

**OpenCode** (Catalog · $1.25 / $4.25)

`model: opencode/muse-spark-1.3`
`opencode-api-key`

**Kilo** (Catalog · $1.25 / $4.25)

`model: kilo/meta/muse-spark-1.3`
`kilo-auth`

**OpenRouter** (Catalog · $1.25 / $4.25)

`model: openrouter/meta/muse-spark-1.3`
`openrouter-api-key`

**Command Code** (CLI seat)

`model: commandcode/meta/muse-spark-1.3`
`commandcode-access-key`

## What changed from 1.2

Meta released Muse Spark 1.3 on 2026-09-02, and described these changes from 1.2.

- **Fewer tool calls, fewer tokens.** Meta reports about 20% fewer tool calls and about 25% fewer tokens per coding task than 1.2. J-Bot's review is a loop of file reads and self-checks, so fewer calls mean a shorter wall clock, and on a metered route fewer tokens mean a smaller bill.
- **Stronger prompt-injection resistance.** A pull request is untrusted input to the reviewer. Meta lists improved adversarial robustness and better calibration on irreversible actions among 1.3's agentic gains.
- **Longer-horizon agentic work.** Meta says 1.3 sustains multi-step tasks better and maps them out more reliably, which is what a multi-shard review of a large diff asks of a model.
- **Same context window.** The context window stays at 1,048,576 tokens and the catalog output limit on the OpenCode route at 131,072.

Still on 1.2? OpenCode, Kilo and OpenRouter list it at the same $1.25 / $4.25 rate. Its free contributor route has ended too.

## What it found in our tests

In September we ran 1.3 on two pull requests from a production TypeScript monorepo with 15 issues developers had already accepted. It averaged 1.0 known issue at low effort and 0.5 at medium, and its main review often posted nothing. It was fast. This is a small sample, but it is why we point people to other models first.

## What Muse Spark 1.3 offers

- **The context window has room for large changes.** The catalog lists 1,048,576 input tokens with up to 131,072 output tokens on the OpenCode routes.
- **It calls tools.** Review is an agentic loop, not a single completion. The catalog advertises tool calling and reasoning on every Muse Spark 1.3 route listed above.
- **Caching cuts the metered routes.** Kilo and OpenRouter list cached input at $0.15 per million against $1.25 uncached. J-Bot keeps the expensive shared prefix stable across shards, so a multi-shard review reuses it.
- **J-Bot adds $0.** The Action is MIT-licensed, with no reviewer service and no per-seat fee. You pay the provider and normal GitHub Actions minutes.

## When the runner's egress is the problem

Some providers decide what a caller may reach based on the IP it arrives from, and a GitHub-hosted runner egresses from address ranges you do not pick. If your account is provisioned for a route your CI cannot reach, the optional `opencode-proxy-url` input sends OpenCode's traffic through a proxy you control: a static-IP egress your platform team already runs, or a host in a region your account is provisioned for.

`.github/workflows/jbot-review.yml · proxy input`

```yaml
      - uses: pgup-ai/jbot-review-action@v0
        with:
          model: opencode/muse-spark-1.3
          opencode-proxy-url: ${{ secrets.OPENCODE_PROXY_URL }}
          opencode-api-key: ${{ secrets.OPENCODE_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

A proxy that quietly breaks should not cost you a review, so the wiring is cautious:

- **Verified before it is trusted.** J-Bot performs an egress check through the proxy and requires a valid IP back. Only then does it inject the proxy environment and pin SDK sessions to OpenCode.
- **It fails open.** An absent secret is logged as information; a failed verification is logged as a warning. Either way J-Bot continues on the direct route and the review still runs.
- **Fork pull requests never use it.** The proxy is skipped for fork-head PRs, so the credential is not exposed to code you have not merged.
- **It is scoped to the OpenCode child.** No global proxy is exported, and loopback is excluded by default so the local SDK listener is never intercepted.
- **Use a dedicated low-privilege credential.** An authenticated proxy URL is inherited by OpenCode and the processes it spawns. Treat it as a CI-only secret, and rotate it like any other.

A proxy changes where your request appears to come from, not what you are entitled to. Check your provider's terms before using one to reach a route your account is not provisioned for.

## Where the diff goes

- **Contributor and standard tiers differ.** Meta's page marks its contributor tier as used to improve its products and the standard tier as not. The OpenCode, Kilo and OpenRouter routes above are standard. Command Code is a CLI seat, and its own policy applies. Whichever you pick still receives the diff and the files the reviewer reads under its own policy, so read that policy before sending private code.
- **Your runner stays in control.** The review session runs headless on your GitHub Actions runner with read-only repository access.
- **The route determines the destination.** Each provider uses its corresponding account or authenticated CLI backend. J-Bot does not proxy the diff through a hosted reviewer service.
- **A configured proxy is one more hop.** If you set `opencode-proxy-url`, OpenCode's traffic transits a host you chose. Point it at infrastructure inside your own trust boundary.
- **Fork PRs cannot read the key.** GitHub does not pass repository secrets to `pull_request` workflows from forks.
- **Findings are verified.** A separate session tries to disprove each finding before J-Bot posts it.

## FAQ

### Is Muse Spark 1.3 free for pull-request review?

Not any more. On December 27, 2026 we found no $0 route on OpenCode, OpenRouter, Kilo or Cline. OpenCode, Kilo and OpenRouter charge $1.25 per million input tokens and $4.25 per million output, and Command Code runs it on your seat. J-Bot adds no charge of its own.

### What model id does Muse Spark 1.3 use on each provider?

OpenCode uses `opencode/muse-spark-1.3`, Kilo uses `kilo/meta/muse-spark-1.3`, OpenRouter uses `openrouter/meta/muse-spark-1.3`, and Command Code uses `commandcode/meta/muse-spark-1.3` through your seat. The first segment of each id selects the J-Bot provider. We read the first three from live catalogs on December 27, 2026. The Command Code id comes from J-Bot's own model list.

### My runner cannot reach the model provider. What are my options?

Some providers gate access on the caller's egress IP, and GitHub-hosted runners egress from address ranges you do not choose. The optional `opencode-proxy-url` input routes OpenCode's traffic through a proxy you control, such as a static-IP egress your platform team already runs. J-Bot verifies the proxy before using it, skips it entirely on fork-head pull requests, and falls back to the direct route if verification fails, so the review still runs. Check your provider's terms before using a proxy to reach a route your account is not provisioned for.

### Has Muse Spark 1.3 been tested end to end with J-Bot?

Yes, in September 2026, on the contributor routes that have since ended. On two pull requests with 15 known issues it averaged 1.0 found at low effort and 0.5 at medium, and it often posted nothing.

### What changed from Muse Spark 1.2 for code review?

Meta says 1.3 completes coding tasks with about 20% fewer tool calls and about 25% fewer tokens than 1.2, sustains longer-horizon agentic work better, and resists prompt injection more strongly. A reviewer reads files in a loop and treats the pull request as untrusted input, so fewer tool calls mean a faster review and injection resistance matters directly. The context window is unchanged at 1,048,576 tokens.

## Related

- **Guide** — [Which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review): The $0 models that work now, with their limits and data terms.
- **Guide** — [Command Code code review](https://www.pgupai.com/guides/command-code-review-github-actions): Run Muse Spark 1.3 through a seat you already pay for, with no per-token bill.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/muse-spark-code-review-github-actions](https://www.pgupai.com/guides/muse-spark-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
