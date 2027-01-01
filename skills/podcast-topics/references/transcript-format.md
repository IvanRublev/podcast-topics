# Transcript format (`<work>/transcript.md`)

Every source is converted to this format, and every later file takes its positions from it.

```markdown
---
title: ...
show: ...
guests: [...]
published: YYYY-MM-DD
duration: 2h 45m
source: https://...
---
## Section heading
[P0001] **Speaker Name:** paragraph text
[P0002] **Other Speaker:** paragraph text
[P0003] (01:10) **Speaker Name:** paragraph text, from a source that gives timestamps
```

- `P0001...` are paragraph numbers in source order: the position marker in place of timestamps.
- A source with timestamps puts the paragraph's timestamp in parentheses after the ref, as the source writes it (`00:00`, `01:54:06`); a source without timestamps has none.
- Guests are the people invited on; the host is not a guest. Speakers are everyone who talks: the host and the guests.
- A header field you cannot find is `unknown`.
- Every date is `YYYY-MM-DD`; convert other forms (`24 Dec 2026` becomes `2026-12-24`).
- A paragraph with no speaker label takes the previous paragraph's speaker (`Speaker` if there is none).
- A source without section headings: insert `## Part N` at a paragraph break about every 1,800 words.
- The text is plain Markdown: no HTML tags or entities; inline emphasis becomes `*text*`; any other markup is dropped and its text kept.
