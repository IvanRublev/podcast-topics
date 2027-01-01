# Source: podprose.org (checked second)

podProse carries the full text with speaker names and section headings. Its limits: no timestamps, and the text is edited, not word for word.

## Find

1. The show's channel page: `https://podprose.org/channels` lists the channels; the page for a show is `https://podprose.org/<show-slug>` (example: `/the-diary-of-a-ceo`). If the show is not in the list, search the web for `site:podprose.org <show name>`.
2. The channel page lists about 50 episodes; `?page=2`, `?page=3` ... give the rest. Each entry carries: title (guests usually follow the last ` | `), date (`24 Dec 2026`, convert to `2026-12-24`), length (`2h 4m`), a summary line, and the link `/post/<id>/<slug>`.

## Download

The episode page is `https://podprose.org/post/<id>/<slug>`. It holds the transcript when it contains `<h2>FULL TRANSCRIPT</h2>`.

## Page structure (as of Dec 2026)

- Metadata: `<meta property="og:title">`, `article:published_time`, `description`, and a length like `2h 45m` in the page text. The summary and key takeaways sit above `<h2>FULL TRANSCRIPT</h2>`.
- Transcript: after `<h2>FULL TRANSCRIPT</h2>`, a run of `<h3>section title</h3>` and `<p><strong>Speaker:</strong> text</p>`. The run ends at the first element that is neither.
- Set `source:` in the transcript header to the episode page URL.
- Slug parts (see Naming in `SKILL.md`): the show name comes from the channel page or the start of `og:title`; the title is the text after `Transcript:` and before the last ` | `, with the guests after that ` | ` split on ` & `; the date is the first ten characters of `article:published_time`.
