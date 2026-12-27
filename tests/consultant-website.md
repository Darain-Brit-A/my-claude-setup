# Browser tool comparison: one website, three builds

## My review

For rebuilding a basic site, I find Firecrawl the best choice. For complex sites, browser harness and Claude in Chrome both do better, but browser harness usually takes more time and tokens than Claude in Chrome.

Browser harness is also useful for searching and for doing tasks in the browser. For a repetitive task, such as following 50 people on Instagram, I find it much faster than the Claude in Chrome extension, which often stops to take screenshots.

## Verdict

**Claude in Chrome** gave the best-looking result for a middle cost. This is a judgement from the top two screens of each page at desktop width, not a full design review.

| Need | Pick |
| --- | --- |
| Best design | Claude in Chrome |
| Most thorough testing | Browser harness |
| Lowest cost and fastest | Firecrawl |

## Task

Redesign the "My Claude setup" website in the feel of https://consultant-website.framer.website/, with original design and the same content. Plain HTML, CSS and JavaScript. Each build was done by a separate agent on Claude Sonnet 5.6, using only its own web tool.

## Numbers

| Measure | Browser harness | Claude in Chrome | Firecrawl |
| --- | --- | --- | --- |
| Total tokens processed | 2,760,951 | 1,590,203 | 1,128,220 |
| Cache read | 2,566,967 | 1,407,717 | 981,590 |
| Cache write | 172,695 | 164,350 | 130,513 |
| Uncached input | 36 | 22 | 18 |
| Output | 21,253 | 18,114 | 16,099 |
| Final context size | 174,236 | 165,542 | 162,672 |
| Cost at API list price | $0.90 | $0.73 | $0.59 |
| Time | 8m 26s | 3m 6s | 2m 13s |
| Model requests | 18 | 11 | 8 |
| Tool calls | 23 | 13 | 14 |
| Browser work | 11 CLI calls | 9 calls, about 65 actions | 2 scrapes |
| Screenshots | about 58 taken, 7 viewed | about 17 | 2 |
| Page size | 30.6 KB | 38.9 KB | 38.2 KB |

Prices used, per million tokens: input $2, 5-minute cache write $2.50, cache read $0.10, output $10. All three together: about $2.22. A Claude subscription is not billed this way. Firecrawl credits are extra and were not counted.

## Findings

### Browser harness
- Strengths: tested menu, theme toggle and Copy button; checked 320px and 390px widths; fixed problems it found.
- Problems: two screenshot timeouts, delayed clicks in a background tab, a Chrome permission prompt. Its Copy test replaced the clipboard.
- In my screenshot, the "Which one to use" cards looked very faint, possibly mid-fade.

### Claude in Chrome
- Strengths: clearest hero, with a coloured chart and legend, and large readable sections.
- Problems: window resize did not work, so mobile was checked in narrow frames. JavaScript results were cut off at 1,000 characters.
- Not tested: Copy buttons and theme toggle.

### Firecrawl
- Strengths: fewest requests, lowest tokens.
- Problems: cannot reach a local server, so it never saw its own page. Reference motion could not be seen.
- In my screenshot, the hero chart looked uneven and broken.

## Checked on all three

All 29 GitHub links from the source, 17 plugin install commands, and no sideways scroll at 1280px and 375px.

## Limits

- One run per tool, so small differences may be chance.
- All three agents shared one temporary folder.
- Not tested: a real phone, screen readers, keyboard-only use, external links.
- Costs exclude the main chat that coordinated the builds.

