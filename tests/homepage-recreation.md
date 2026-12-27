# Claude in Chrome vs browser harness vs Firecrawl: homepage recreation

**Date:** 2026-12-27
**Task:** recreate the homepage layout of nirvanacanada.com as a static HTML, CSS and JS page with placeholder brand, text and images.

## My review

For rebuilding a basic site, I find Firecrawl the best choice. For complex sites, browser harness and Claude in Chrome both do better, but browser harness usually takes more time and tokens than Claude in Chrome.

Browser harness is also useful for searching and for doing tasks in the browser. For a repetitive task, such as following 50 people on Instagram, I find it much faster than the Claude in Chrome extension, which often stops to take screenshots.

## Summary

- All three tools produced a working page.
- **Firecrawl was fastest and cheapest:** 4m 05s, $0.88 plus 2 credits.
- **Claude in Chrome was close:** 4m 58s, $0.93.
- **Browser harness was slowest:** 11m 34s, $0.97.
- The cost gap between cheapest and dearest is $0.09. Time differs far more than cost.
- Which page looks most like the original was not scored.

## Method

- One agent per tool, same model (claude-sonnet-5-6), same brief.
- Each agent could study the source site with its own tool only.
- The three ran in parallel.
- Token counts come from each agent's session log. Times come from the agent completion reports.

## Results

| | Claude in Chrome | Browser harness | Firecrawl |
|---|---|---|---|
| Time | 4m 58s | 11m 34s | **4m 05s** |
| Model requests | 19 | 19 | 16 |
| Tool calls | 29 | 27 | 28 |
| Uncached input tokens | 40 | 38 | 36 |
| Cache write tokens | 175,084 | 181,003 | 181,490 |
| Cache read tokens | 2,669,913 | 2,693,453 | 2,254,720 |
| Output tokens | 22,999 | 25,068 | 20,087 |
| **Total tokens** | 2,868,036 | 2,899,562 | **2,456,333** |
| **Cost (API list price)** | $0.93 | $0.97 | **$0.88** |
| Firecrawl credits | 0 | 0 | 2 |
| Page height at 1440px | 10,962px | 12,535px | 9,692px |
| Sideways scroll at 375px | none | none | none |

## Cost

| Item | Cost |
|---|---|
| Three builder agents | $2.78 |
| Coordinating chat, up to the first report | $0.94 |
| **Total** | **about $3.72** |

Prices per million tokens: input $2, output $10, cache write $2.50, cache read $0.10. This is the API list price.

Cache reads are about 92% of each builder's tokens. They are the conversation being reread on every request.

## What each agent reported

| | Claude in Chrome | Browser harness | Firecrawl |
|---|---|---|---|
| Studied the site with | about 24 calls, shared with its local check | 4 CLI runs, 1 timed out | 2 scrapes (desktop and mobile) |
| Checked | upper desktop sections, hero and services at 390px | desktop scroll, six sections at 390px, menu and accordion clicks | 1440px render, 390px down to news |
| Could not observe | source mobile layout, menu states, animation | source menu, hover and motion | animation, hover states, video |

## Recommendation

- **Copying a page's layout:** use Firecrawl. It needed two calls and no browser.
- **Logged-in sites or clicking through flows:** use browser harness or Claude in Chrome. Neither was tested for that here.

## Limits

- One run per tool, so differences of a few percent may be noise.
- Parallel runs share the machine and browser, which can affect times.
- Likeness to the original, tablet width and clicks were not checked by the coordinator.

