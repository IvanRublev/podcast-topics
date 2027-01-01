# Source: podscripts.co (checked first)

PodScripts carries the full text with a timestamp on every paragraph. Its limits: no speaker labels, no sections, no guest field, and the text is speech-to-text, so names can be misspelled ("Tetragrammatin"). The last paragraphs are often ad and promo text.

## Find

1. The shows: `https://podscripts.co/podcasts` lists every show; the page for a show is `https://podscripts.co/podcasts/<show-slug>` (example: `/tetragrammaton-with-rick-rubin`). If the show is not in the list, search the web for `site:podscripts.co <show name>`.
2. The show page lists about 20 episodes; `?page=2`, `?page=3` ... give the rest. Each entry carries: title (the guest's name for interview shows), date (`Episode Date: January 1, 2027`, convert to `2027-01-01`), a summary line, and the link `/podcasts/<show-slug>/<episode-slug>`. It has no length.

## Download

The episode page is `https://podscripts.co/podcasts/<show-slug>/<episode-slug>`. The transcript is in the page HTML (no script run needed); a page with no `psb-ep__paragraph` elements holds no transcript.

## Page structure (as of Jan 2027)

- Metadata: `og:title` is the episode title; the JSON-LD block holds `datePublished` (first ten characters) and `partOfSeries` `name` (the show); `<link rel="canonical">` is the episode URL, which goes into `source:`. Duration is the last paragraph's start time rounded up to the next minute, written as `1h 55m`. `guests:` is `unknown` unless the description names them; the description is cut off with `...`, so the names the user confirms in step 6 complete it.
- Transcript: inside the element with class `psb-ep__segments`, a run of `<div class="psb-ep__paragraph">`. Each holds `<span class="psb-ep__time">` with the timestamp (`00:00`, `01:10`, `01:54:06`) and one `<span class="psb-ep__sentence">` per sentence. Join the sentences of a paragraph with a space and decode entities.
- Write every paragraph as `[P0001] (00:00) **Speaker:** text`, the timestamp as the page gives it. The page has no speaker names, so the label stays `Speaker`; the passes attribute speakers by context (`references/prompts.md`).
- Slug parts (see Naming in `SKILL.md`): the show is `partOfSeries` `name`; the date is from `datePublished`; the guests come from the description when it names them, otherwise the guest part is left out; the title is the first three words of `og:title`.
