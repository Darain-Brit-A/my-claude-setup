# Comparison report: Exa vs Claude search

Date: 27 December 2026

## My review

I find Exa a good choice for general searching and fetching pages. For basic searches, I prefer Claude search because it uses fewer tokens in my chat.

## Verdict

Exa did better on this task. It found the release details faster and with fewer total tokens.
Claude search added less text to the chat.

## Task given to both

Find breaking changes, new CLI flags, new API endpoints and curl examples in the latest Ollama release of December 2026.

## Results

| | Exa | Claude search |
|---|---|---|
| Calls | 2 searches, 2 page fetches | 2 searches, 1 fetch agent (3 pages) |
| Tokens added to chat | about 24,100 | about 4,600 |
| Fetch agent tokens | 0 | 48,126 |
| Total visible tokens | about 24,100 | about 52,700 |
| Tool time | 7 s | 29 s |

### Tokens added to chat, per call

| Exa call | Tokens | Claude call | Tokens |
|---|---|---|---|
| Search 1 | 9,332 | Search 1 | 1,561 |
| Search 2 | 6,419 | Search 2 | 1,446 |
| Fetch 1 | 4,430 | Fetch agent | 1,553 |
| Fetch 2 | 3,948 | | |

## Quality

| | Exa | Claude search |
|---|---|---|
| Search returns | page text | links and a summary |
| Found the release notes | yes | not from search alone |
| Found the new `-x` flags | yes | only from a page Exa had found |
| Official source pages in results | GitHub releases, pull requests, docs | mostly third-party pages |
| Said when it could not confirm something | not applicable, returns raw text | yes |

## When to use which

- **Exa:** release notes, pull requests and anything where exact wording matters.
- **Claude search:** quick questions in a long session, where the chat should stay small.

## How it was measured

Token counts come from the session log: the growth of the conversation after each call.
The fetch agent's total comes from its own usage report. Tool time is the sum of call durations.

## Limits

- One test with one topic.
- Claude's fetch used page addresses that Exa had found.
- The two sides fetched slightly different pages.
- Tokens used inside either search service are not counted.
- Cost in money was not measured.
