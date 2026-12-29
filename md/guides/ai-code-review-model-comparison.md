Engineering notes · Benchmark

# Which AI model is best for code review? We tested eight

GPT-6.2 Sol, DeepSeek V4.1 Flash, Amazon Ergo 1.0, Muse Ember 1.1, GLM 5.4, GLM 5.3, GLM 5.3 Flash and Kimi K3.2 Flash reviewed the same two pull requests.

By [PGUP AI](https://www.pgupai.com/about) · Published December 28, 2026

GPT-6.2 Sol found the most bugs in our test, 13 across two pull requests, at a list price of $8.79. DeepSeek V4.1 Flash found 5 for $0.28. Amazon Ergo 1.0 also found 5, but it cost ten times as much as DeepSeek and took twice as long. Muse Ember 1.1 was the fastest and cheapest, with 4 bugs for $0.06 in 3.2 minutes.

No model caught everything. Two of the four most serious bugs got past all eight. Each model got one run per pull request, so a gap of a bug or two doesn't mean much.

**13 bugs** — GPT-6.2 Sol, for $8.79

**5 bugs** — DeepSeek V4.1 Flash, for $0.28

**4 bugs** — Muse Ember 1.1, for $0.06

**2 bugs** — rated P0 and found by no model

**Figure 1. Confirmed bugs against cost**

Distinct real bugs across both pull requests. The cost axis is logarithmic, so each gridline is about three times the last.

Scatter chart of confirmed bugs against list-price cost for both pull requests. GPT-6.2 Sol: 13 bugs, $8.79; DeepSeek V4.1 Flash: 5 bugs, $0.28; Amazon Ergo 1.0: 5 bugs, $2.71; Muse Ember 1.1: 4 bugs, $0.06; GLM 5.4: 3 bugs, $0.96; Kimi K3.2 Flash: 2 bugs, $0.20; GLM 5.3: 2 bugs, $0.94; GLM 5.3 Flash: 1 bug, $0.15.

Sol found 2.6 times as many bugs as DeepSeek and cost about 32 times as much.

## Results for all eight models

These are totals for both pull requests. Costs use list prices from the models.dev catalog on December 28, 2026, and aren't what we were billed.

Scroll the table horizontally to see every column.

| Model | Effort | Ran on | Bugs | Comments | Time | Cost | Cost per bug | Input (cached) | Output |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2 Sol | high | Codex CLI | 13 | 37 | 14.8 min | $8.79 | $0.68 | 25.8M (91%) | 158k |
| DeepSeek V4.1 Flash | low | OpenCode, Vercel | 5 | 9 | 9.3 min | $0.28 | $0.06 | 4.1M (87%) | 132k |
| Amazon Ergo 1.0 | high | OpenCode, Vercel | 5 | 10 | 19.4 min | $2.71 | $0.54 | 16.6M (94%) | 415k |
| Muse Ember 1.1 | high | OpenCode, Go | 4 | 5 | 3.2 min | $0.06 | $0.01 | 2.8M (84%) | 57k |
| GLM 5.4 | high | OpenCode, Vercel | 3 | 3 | 5.8 min | $0.96 | $0.32 | 1.3M (72%) | 64k |
| Kimi K3.2 Flash | high | OpenCode, Go | 2 | 3 | 5.5 min | $0.20 | $0.10 | 1.2M (71%) | 71k |
| GLM 5.3 | high | Mistral Vibe | 2 | 3 | 7.0 min | $0.94 | $0.47 | 1.3M (80%) | 95k |
| GLM 5.3 Flash | high | Mistral Vibe | 1 | 2 | 7.4 min | $0.15 | $0.15 | 1.8M (76%) | 89k |

DeepSeek V4.1 Flash is the 1214 version. "OpenCode, Vercel" is the OpenCode engine calling the model through Vercel AI Gateway, and "Go" is OpenCode's own subscription. The [numbers behind every chart](https://www.pgupai.com/assets/data/model-review-benchmark-20261228.json) are available as JSON.

## How we ran the benchmark

Both pull requests come from a private TypeScript backend, and each changes four files. The first changes how recurring payments are matched when a customer moves to another payment provider. The second changes how imported records are replaced when their type changes. We picked them because earlier reviews had already found real bugs in both.

J-Bot Review ran the same three steps for every model. The main review reads the diff and explores the repository, a second pass checks the repository's written rules, and a verification step tries to disprove each finding before it's posted. Each model did all three steps itself.

We counted a bug if we could confirm it in the source, in the fix that was later merged, or with a test that reproduced it. Several comments about one bug counted once. Missing tests and style comments didn't count, even when they were right.

Claude did that checking and could see which model wrote each comment. Nobody graded the results a second time. No Claude model was in the comparison.

## GPT-6.2 Sol found seven bugs the other models missed

Sol also posted the most comments, so we checked those seven more carefully. Six were in the first pull request. We wrote a test that runs each case, and all six happened. The seventh matched a problem that an earlier review had found. Sol's logs show no sign that it looked up the original pull requests.

**Figure 2. Who found which bug**

Each row is one confirmed bug. A filled cell means the model reported it.

Scroll the table horizontally to see every column.

| Bug | Sol | DeepSeek | Ergo | Ember | GLM 5.4 | Kimi | GLM 5.3 | GLM 5.3 Flash |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pull request 1 |  |  |  |  |  |  |  |  |
| Record discards itself when only its source changes | found | missed | missed | missed | missed | missed | missed | missed |
| Old record not linked once its history stops matching | found | found | found | found | missed | found | found | missed |
| Older IDs dropped during the move | found | found | found | missed | found | missed | missed | missed |
| Changed payment memo creates a duplicate | found | missed | missed | found | missed | found | found | found |
| Old and new records both exist and stay duplicated | found | missed | found | found | found | missed | missed | missed |
| Second provider switch breaks the chain | missed | found | missed | missed | missed | missed | missed | missed |
| Two plans moving to one card collide | found | missed | missed | missed | missed | missed | missed | missed |
| Ambiguous match picked instead of rejected | found | missed | missed | missed | missed | missed | missed | missed |
| Re-running an older date range creates a duplicate | found | missed | missed | missed | missed | missed | missed | missed |
| Unrelated plan blocks a valid match | found | missed | missed | missed | missed | missed | missed | missed |
| Two vendors with the same name get merged | found | missed | missed | missed | missed | missed | missed | missed |
| Pull request 2 |  |  |  |  |  |  |  |  |
| Voided replacement never checked P0 | found | found | found | missed | missed | missed | missed | missed |
| Replacement filtered out before the check P0 | found | missed | missed | missed | missed | missed | missed | missed |
| User edits lost with the old record P0 | missed | missed | missed | missed | missed | missed | missed | missed |
| Failed removal leads to a double count P0 | missed | missed | missed | missed | missed | missed | missed | missed |
| Long loop has no heartbeat or cancellation check P3 | found | found | found | found | found | missed | missed | missed |
| Total | 13 | 5 | 5 | 4 | 3 | 2 | 2 | 1 |

Severity labels on pull request 2 come from its earlier reviews. P0 is the most serious. We didn't assign one severity scale to pull request 1.

The other seven models found seven distinct bugs between them, and Sol had six of those. The one it missed needs a customer to switch payment providers twice. Only DeepSeek V4.1 Flash reported it.

GLM 5.3, GLM 5.3 Flash and Kimi K3.2 Flash posted nothing on the second pull request, which had five known bugs. From the outside, that looks just like a clean review.

## Which models knew a bug was serious?

Earlier reviews had rated four bugs in the second pull request P0, our highest severity. All four could lose or misstate financial data.

**Figure 3. How the four P0 bugs were rated**

The severity each model gave, where it found the bug at all.

Scroll the table horizontally to see every column.

| Bug | Sol | DeepSeek | Ergo | Ember | GLM 5.4 | Kimi | GLM 5.3 | GLM 5.3 Flash |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Voided replacement never checked | **P0** | **P3** | **P3** | missed | missed | missed | missed | missed |
| Replacement filtered out before the check | **P0** | missed | missed | missed | missed | missed | missed | missed |
| User edits lost with the old record | missed | missed | missed | missed | missed | missed | missed | missed |
| Failed removal leads to a double count | missed | missed | missed | missed | missed | missed | missed | missed |

DeepSeek and Ergo described the voided-record bug correctly, then rated it P3.

GPT-6.2 Sol found two and rated both P0. DeepSeek V4.1 Flash and Amazon Ergo 1.0 each found one of those two, described it correctly and rated it P3, the level we use for minor issues. An author skimming for blockers could easily miss it. The other five models found none of the four.

Sol overrated something too. It gave a P0 to a missing heartbeat in a long loop, which an earlier review had rated P3.

In the first bug that every model missed, removing an old record also removes the edits a user made to it. In the second, the removal can be refused while the replacement is still booked, so the amount counts twice.

## How many of the comments were useful?

GPT-6.2 Sol posted 37 comments. Thirteen were new bugs, 6 repeated a bug it had already reported, and the other 18 covered tests, style and repository rules, or made claims we couldn't confirm.

**Figure 4. What the comments contained**

Every comment each model posted across both pull requests.

Stacked bar chart of posted comments. GPT-6.2 Sol: 37 comments, of which 13 new bugs, 6 repeats and 18 other; DeepSeek V4.1 Flash: 9 comments, of which 5 new bugs, 0 repeats and 4 other; Amazon Ergo 1.0: 10 comments, of which 5 new bugs, 1 repeat and 4 other; Muse Ember 1.1: 5 comments, of which 4 new bugs, 0 repeats and 1 other; GLM 5.4: 3 comments, of which 3 new bugs, 0 repeats and 0 other; Kimi K3.2 Flash: 3 comments, of which 2 new bugs, 1 repeat and 0 other; GLM 5.3: 3 comments, of which 2 new bugs, 0 repeats and 1 other; GLM 5.3 Flash: 2 comments, of which 1 new bug, 0 repeats and 1 other.

Of 72 comments, 35 were the first report of a confirmed bug and 8 repeated one.

Most of Sol's extra comments came from the pass that checks written rules. Its main review found all 13 bugs, and the rules pass added 22 comments without a new one. Four of those 22 repeated the main review, which is a flaw in how J-Bot merges findings.

GLM 5.4 posted three comments, and all three contained a real bug. Muse Ember 1.1 posted five. Four were real bugs and the fifth was a valid note about test style.

## Review time, cost and token use

Muse Ember 1.1 was the fastest at 3.2 minutes for both reviews. Kimi K3.2 Flash took 5.5 and GLM 5.4 took 5.8. Amazon Ergo 1.0 took 19.4 minutes, longer than GPT-6.2 Sol, and wrote three times as many output tokens as DeepSeek V4.1 Flash.

**Figure 5. Time, cost and tokens per review**

Pick a measure. Bars split by pull request.

Bar chart of time by pull request. Amazon Ergo 1.0: 6.5 min and 13.0 min, 19.4 min in total; GPT-6.2 Sol: 7.0 min and 7.8 min, 14.8 min in total; DeepSeek V4.1 Flash: 6.5 min and 2.8 min, 9.3 min in total; GLM 5.3 Flash: 4.4 min and 3.0 min, 7.4 min in total; GLM 5.3: 5.2 min and 1.8 min, 7.0 min in total; GLM 5.4: 3.9 min and 1.9 min, 5.8 min in total; Kimi K3.2 Flash: 4.3 min and 1.2 min, 5.5 min in total; Muse Ember 1.1: 1.8 min and 1.4 min, 3.2 min in total.

### See the numbers for each pull request

| Model | Pull request | Time | Cost | Input tokens | Output tokens |
| --- | --- | --- | --- | --- | --- |
| GPT-6.2 Sol | 1 | 7.0 min | $5.04 | 14.3M | 91k |
| GPT-6.2 Sol | 2 | 7.8 min | $3.75 | 11.6M | 66k |
| DeepSeek V4.1 Flash | 1 | 6.5 min | $0.20 | 2.9M | 99k |
| DeepSeek V4.1 Flash | 2 | 2.8 min | $0.07 | 1.2M | 33k |
| Amazon Ergo 1.0 | 1 | 6.5 min | $1.35 | 6.0M | 214k |
| Amazon Ergo 1.0 | 2 | 13.0 min | $1.36 | 10.6M | 201k |
| Muse Ember 1.1 | 1 | 1.8 min | $0.04 | 1.5M | 40k |
| Muse Ember 1.1 | 2 | 1.4 min | $0.02 | 1.3M | 17k |
| GLM 5.4 | 1 | 3.9 min | $0.53 | 575k | 37k |
| GLM 5.4 | 2 | 1.9 min | $0.43 | 732k | 27k |
| Kimi K3.2 Flash | 1 | 4.3 min | $0.16 | 912k | 61k |
| Kimi K3.2 Flash | 2 | 1.2 min | $0.04 | 291k | 10k |
| GLM 5.3 | 1 | 5.2 min | $0.71 | 930k | 78k |
| GLM 5.3 | 2 | 1.8 min | $0.23 | 408k | 17k |
| GLM 5.3 Flash | 1 | 4.4 min | $0.10 | 1.2M | 62k |
| GLM 5.3 Flash | 2 | 3.0 min | $0.05 | 619k | 27k |

Input counts include tokens read from cache. Rounded values may not add up exactly.

Sol read 25.8 million input tokens over the two reviews, about 20 times as many as GLM 5.4. We think that's where many of its extra bugs came from, since it went back to the repository far more often than the others. But Ergo read 16.6 million tokens and found 5 bugs, so the amount of reading doesn't explain everything.

**Figure 6. Where the money goes**

Share of each model's list-price cost. The total is at the end of the bar.

Stacked bar chart of cost share. GPT-6.2 Sol: 55% new input, 27% cached input, 18% output, $8.79 total; DeepSeek V4.1 Flash: 46% new input, 6% cached input, 47% output, $0.28 total; Amazon Ergo 1.0: 37% new input, 17% cached input, 46% output, $2.71 total; Muse Ember 1.1: 56% new input, 9% cached input, 35% output, $0.06 total; GLM 5.4: 53% new input, 18% cached input, 29% output, $0.96 total; Kimi K3.2 Flash: 54% new input, 3% cached input, 44% output, $0.20 total; GLM 5.3: 39% new input, 16% cached input, 45% output, $0.94 total; GLM 5.3 Flash: 43% new input, 27% cached input, 29% output, $0.15 total.

Sol spent 82% of its cost on reading. For DeepSeek, Ergo and GLM 5.3 reading and writing cost about the same.

Prompt caching kept Sol's cost down. It got 91% of its input from the cache, at a twentieth of the normal input price. Without caching, the input alone would have listed at about $52.

## Can several cheaper models replace GPT-6.2 Sol?

Not in this test, but one pair did well for its price. DeepSeek V4.1 Flash and Muse Ember 1.1 together found 7 bugs for $0.33. The other five models added nothing new.

**Figure 7. Adding cheaper models together**

Distinct bugs found by the combined comments of several models.

Bar chart of distinct bugs found by combinations. DeepSeek V4.1 Flash: 5 bugs for $0.28; + Muse Ember 1.1: 7 bugs for $0.33; All seven cheaper models: 7 bugs for $5.29; GPT-6.2 Sol alone: 13 bugs for $8.79.

We picked these combinations after seeing the results, so they flatter the cheaper models.

All seven cost $5.29 together and still found only about half as many bugs as Sol. They mostly found the same ones as each other.

## Limits of this benchmark

- It covers two pull requests from one codebase, with one run per model. In [earlier tests](https://www.pgupai.com/guides/opencode-vs-deepseek-harness-code-review), repeating the same setup changed the result by a couple of bugs and about 30% in time. Sol's lead is bigger than that. We wouldn't rely on the order of the other seven.
- The models didn't all run the same way. Sol used Codex, GLM 5.3 and GLM 5.3 Flash used Mistral's Vibe CLI, and the rest used OpenCode. DeepSeek ran at low effort, J-Bot's setting for it, and the others at high.
- Sixteen is the number of bugs we know about. There may be others that nobody has found.
- Sol's $8.79 is probably low. It leaves out cache-write charges and any higher rate for very long prompts. We ran it on a ChatGPT plan, so we never saw a real bill.
- We added Muse Ember 1.1 later the same day, after scoring the other seven. It used the same J-Bot version and settings.
- We ran two reviews at a time, and provider load changes through the day, so the times are rough.

## Which model we'd use for code review

We'd run [DeepSeek V4.1 Flash](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions) on every push. It costs about 14 cents a review. Don't skip its P3 comments, because one of them here was really a P0.

Muse Ember 1.1 is worth adding as a second reviewer. It costs about 3 cents a review and found two bugs here that DeepSeek missed. We wouldn't swap DeepSeek for it. It found none of the P0 bugs, and in [an earlier test](https://www.pgupai.com/guides/free-ai-models-code-review) it found 4 of 24 known issues to DeepSeek's 7.

For payments, permissions and other changes that are hard to undo, we'd pay the $4.39 for GPT-6.2 Sol. We can't recommend it in CI yet, though. The Codex version in J-Bot's image refused Sol on a ChatGPT login, so we ran it from a newer Codex CLI on our own machine.

We wouldn't let any of them be the only reviewer. Earlier reviews had caught the two P0 bugs that all eight models missed here.

To run DeepSeek the way we did, follow the [Vercel setup](https://www.pgupai.com/guides/vercel-token-pass-code-review#setup). To repeat the test on your own pull requests, see [how to evaluate AI code review](https://www.pgupai.com/guides/evaluate-ai-code-review).

## FAQ

### Which AI model is best for code review?

GPT-6.2 Sol found the most bugs in our December 2026 test, 13 of 16 across two pull requests. DeepSeek V4.1 Flash and Amazon Ergo 1.0 came next with 5 each. Muse Ember 1.1 was the fastest and cheapest, with 4 bugs for $0.06. The test covered one codebase with one run per model, so check the result on your own code.

### Is GPT-6.2 Sol better than DeepSeek V4.1 Flash for code review?

It found more, 13 bugs to 5, and it rated the two P0 bugs it found as P0. DeepSeek V4.1 Flash rated its one P0 bug P3. Sol also cost about 32 times as much and took 14.8 minutes for both reviews, against 9.3. DeepSeek found one bug that Sol missed.

### How much does an AI code review cost?

In our test, from about $0.03 per pull request with Muse Ember 1.1 to $4.39 with GPT-6.2 Sol, at list prices. DeepSeek V4.1 Flash averaged $0.14. Both pull requests changed four files.

### Is Muse Ember 1.1 good for code review?

It's a good fast second reviewer. It found 4 of 16 bugs for $0.06, and both reviews together took 3.2 minutes. It missed all four P0 bugs, so we wouldn't use it alone. Paired with DeepSeek V4.1 Flash, it brought the total to 7 bugs for $0.33.

### Are GLM 5.4 and Kimi K3.2 Flash good at code review?

They were fast and nearly everything they posted was a real bug, but they missed most of the bugs. GLM 5.4 found 3 of 16 and Kimi K3.2 Flash found 2. Kimi posted nothing on the second pull request, which had five known bugs.

### Can I use GPT-6.2 Sol with J-Bot Review in GitHub Actions?

We haven't confirmed it. We ran Sol from a local Codex CLI because the version bundled with J-Bot's Codex adapter refused the model on a ChatGPT login. We haven't tested a newer adapter or an OpenAI API key.

---

_Markdown representation of [https://www.pgupai.com/guides/ai-code-review-model-comparison](https://www.pgupai.com/guides/ai-code-review-model-comparison). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
