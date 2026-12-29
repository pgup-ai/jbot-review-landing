Engineering notes · Experiment

# Vercel Token Pass for AI code review, and why we stayed on OpenCode

By [PGUP AI](https://www.pgupai.com/about) · Published December 27, 2026

J-Bot Review can now run on Vercel Token Pass, a $5-a-month plan for open-weight models on Vercel's AI Gateway. While adding it, we had to decide what should drive the reviews: OpenCode, which already runs most of our models, or a new engine built on Vercel's own AI SDK. We wrote a throwaway AI SDK engine and ran both on the same pull request. It generated tokens faster than OpenCode and still finished later, so we shipped Token Pass on OpenCode.

If you only want to use it, [skip to the setup](https://www.pgupai.com/guides/vercel-token-pass-code-review#setup).

## One pull request, two engines

A J-Bot review is a loop. The model gets the diff, reads files and searches the checkout, and keeps going until it has findings to report. [OpenCode](https://opencode.ai) runs that loop for us. The [AI SDK](https://ai-sdk.dev) is a library for building one, so we'd control every step, and we'd also have to write and maintain it.

On December 27, 2026, we ran the two engines at the same time against a pull request from a private codebase. It had 7 known issues. Both engines called `deepseek/deepseek-v4.1-flash-1214` at low effort, and each got one run.

Scroll the table horizontally to see every column.

| Measure | OpenCode 2.3.2 | AI SDK 7.1.21 (test engine) |
| --- | --- | --- |
| Raw speed, median of 4 calls | 247 tokens/s, 0.28 s to first token | 278 tokens/s, 0.35 s to first token |
| Review time | 241 s | 277 s |
| Speed during the review | 158 tokens/s | 174 tokens/s |
| Output and reasoning tokens | 80k | 97k |
| Model calls | 34 | 43 |
| Input read from cache | 73% | 85% |
| Findings posted | 5 | 3 |
| Known issues found, of 7 | 1 | 2 |

During the review, the AI SDK engine generated tokens about 10% faster. But it made 43 model calls to OpenCode's 34 and wrote 21% more tokens, which more than used up the lead. It finished 36 seconds behind.

Neither engine did well on this pull request. OpenCode found 1 of the 7 known issues and the AI SDK engine found 2. We wouldn't read anything into that difference. When we [tested DeepSeek Harness](https://www.pgupai.com/guides/opencode-vs-deepseek-harness-code-review), repeat runs of the same setup varied by about 30% in time and by a couple of issues, which is more than separates these two.

### What the test can't tell you

One run each on one pull request would only reveal a large difference, and we didn't see one. A smaller advantage for either engine would look the same as normal variation between runs.

The speed numbers also mix two things. OpenCode called the gateway's OpenAI-compatible `/v1` endpoint, while the AI SDK used its own `/v4/ai`, so some of the gap may belong to the endpoint and not the engine. And we tested OpenCode 2.3.2 when J-Bot had 2.5.0 pinned.

We only scored findings against the 7 issues we already knew about. If either engine found a real bug outside that list, the table doesn't show it.

## Why we didn't build the new engine

The prototype was the cheap part. A production engine also needs tool permissions, error handling and usage tracking, and every later change to J-Bot's reviews has to work on it too. We'd take that on for a clear improvement. A tie doesn't justify it.

We have taken it on before. DeepSeek Harness is in J-Bot as an opt-in engine because it found 5 or 6 of 12 known issues in each of four rounds of testing, against 3 or 4 for OpenCode. The AI SDK engine showed nothing like that, so we stopped at the prototype.

## Adding Token Pass to OpenCode

OpenCode already has a Vercel provider. Most of our change was one entry in J-Bot's provider table, with the key name, a default model and the reasoning effort for each model. DeepSeek V4.1 Flash runs at low effort and GLM 5.3 at high, and you can override either with `model-options`.

Most of the rest handles errors. You can give J-Bot a pool of models, and when one is refused it moves to another. To pick the right one, it has to know why the first was refused, and a Token Pass key can be refused for three reasons:

- The monthly allowance is gone. Vercel returns a `403`, and J-Bot would have treated that as a bad key and failed the review. It now counts it as spent credit, and the pool moves to a different provider.
- The model isn't part of the plan. The key is fine, so J-Bot skips that model and tries the next one.
- The 5-hour limit is reached. This is a `429`, and J-Bot treats it like any other rate limit. It retries, but the review can still fail if the window doesn't reset soon.

## Set it up

Subscribe to [Token Pass](https://vercel.com/docs/ai-gateway/token-pass) on Vercel, then create a key for J-Bot:

`Terminal`

```
vercel ai-gateway api-keys create --name jbot-review --token-pass
```

Don't leave out `--token-pass`. Without it you get a standard key, which switches to your paid AI Gateway credits when the allowance runs out.

Save the key as a repository secret named `AI_GATEWAY_API_KEY`, then change the review step in your workflow. If you don't have a workflow yet, copy the full file from the [homepage](https://www.pgupai.com/#setup) first.

`.github/workflows/jbot-review.yml · review step`

```yaml
      - uses: pgup-ai/jbot-review-action@v0
        with:
          model: vercel/deepseek/deepseek-v4.1-flash-1214
          ai-gateway-api-key: ${{ secrets.AI_GATEWAY_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

These were Vercel's prices and limits on December 27, 2026:

Scroll the table horizontally to see every column.

| Term | Token Pass | Token Pass Plus |
| --- | --- | --- |
| Price | $5 per team per month | $20 per team per month |
| List-price usage it covers | Up to $100, depending on the model | Up to $200, depending on the model |
| DeepSeek V4.1 Flash usage | $50 at the off-peak rate | $100 at the off-peak rate |
| 5-hour limit | 20% of the monthly allowance | None |
| Unused allowance | Doesn't roll over | Doesn't roll over |

The allowance only covers DeepSeek V4.1 Flash (including the 1017 and 1214 versions), GLM 5.3, GLM 5.3 Flash, GLM 5.4, Kimi K3, Kimi K3.1 Pro and Amazon Ergo 1.0. We haven't measured how many reviews $5 buys.

For prices on other gateways, see the [DeepSeek V4.1 Flash guide](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions). For how we score findings, see [how to evaluate AI code review](https://www.pgupai.com/guides/evaluate-ai-code-review). We also [compared DeepSeek V4.1 Flash, GLM 5.4 and Amazon Ergo 1.0 with five other models](https://www.pgupai.com/guides/ai-code-review-model-comparison).

## FAQ

### How much does Vercel Token Pass cost?

As of December 27, 2026, $5 per team per month, or $20 for Token Pass Plus. J-Bot Review adds no charge of its own.

### What happens when the Token Pass allowance runs out?

A key created with `--token-pass` is refused until the allowance resets. A standard AI Gateway key keeps working, but it bills your paid credits and may use another host. If you gave J-Bot a pool of models, it moves on to one from a different provider.

### Does Token Pass keep my code?

Vercel says no. Token Pass requests have zero data retention and aren't used for training. That doesn't cover a standard key that falls back to another host. To cover that, turn on two separate team settings, Zero Data Retention and Disallow Prompt Training. If you add your own provider keys, zero data retention skips them unless you mark them as compliant, and the training setting doesn't apply to them.

---

_Markdown representation of [https://www.pgupai.com/guides/vercel-token-pass-code-review](https://www.pgupai.com/guides/vercel-token-pass-code-review). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
