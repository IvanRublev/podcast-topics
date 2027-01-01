# Topics file format (`<work>/<episode-slug> - topics.md`)

````markdown
---
title, show, guests, published, duration, source, speakers   (YAML)
---
<!-- markdownlint-disable-next-line MD025 -->
# Title
*show · duration · date (`YYYY-MM-DD`) · N min read* (N = words of the finished file after the front matter, divided by 230, rounded up; count it last)
> Source: <source name and its limits>. `P0123` = paragraph number in the transcript. Focus (user): <the confirmed focus>; key points that bear on it end with ★.

## TL;DR
## Outline            (one line per section: `P0123` Section title; with timestamps: `P0123` (01:10) Section title, the timestamp of that paragraph; sections with worth_listening=false are left out)
## Sections           (### `P0123` Title, *Speakers: ...*, then the key_points as bullets; sections with worth_listening=false are left out)
## Mind map           (the mermaid block below)
## Key terms         (`- **Term**: explanation (P0123)`)
## Laws, rules, principles and mental models named    (from materials)
## Quotes              (from insights)
## Contrarian takes
## Things to try
## Further reading, listening and tools named          (from materials; last section)
````

Refs. Every claim, bullet and sentence that points to the transcript carries its own `P0123` ref, in every section (TL;DR, Sections, Key terms, Laws and Further reading, Quotes, Contrarian takes, Things to try), whether or not a heading holds it. A section bullet starts with the ref of the paragraph it comes from, as in `- P0221 Bartlett says ...`; a bullet that merges paragraphs starts with each (`- P0219, P0220 ...`). When the transcript has timestamps, the bullet also carries the timestamp of its first paragraph after the refs (`- P0221 (01:10) Bartlett says ...`, `- P0219, P0220 (00:58) ...`). A quote's speaker is the name the attribution rule of `references/prompts.md` gives, or `Speaker unclear`. A ref written in prose (for example the TL;DR) is a real paragraph that exists in `transcript.md`. A reader can then jump from any line to the cited paragraph.

Mind map. Mermaid renders as a tree in Obsidian, GitHub and the VS Code preview; elsewhere it reads as an indented list.

````text
```mermaid
mindmap
  root((Central topic))
    Branch label
      Sub-point · P0123
```
````

Remove `() [] {} " :` and backticks from labels, or the diagram breaks. 3-7 branches, 2-5 children each.

Materials sections (from `<work>/materials.md`, the Laws section after Key terms and before Quotes, the Further reading section last). Include only what the speakers name or state. The priority filter applies to the four lists of the Laws section only; the Further reading section is not scored. An item already in Key terms is left out.

`## Laws, rules, principles and mental models named` opens with one note line (the lists hold what the speakers discuss and apply, most relevant first; Key terms items are left out), then holds four lists, each keeping the items that pass, without scores, and ending with one `- *Also mentioned*:` line of names and refs (omitted when empty), each in the order of `materials.md`:

- *Named laws, effects, biases and mental models*: `- **Name**: definition; how the speaker applies it, naming the speaker (P0123)`
- *Principles stated by the guests*: `- "The advice sentence" Speaker says it about when they apply it (P0123)`, the sentence as written in `materials.md`
- *Rules of thumb with numbers or sizes*: `- **The number or size**: what it measures and the decision the speaker makes with it, naming the speaker (P0123)`
- *Named frameworks*: `- **Name**: one sentence that says what it is and how the speaker applies it, naming the speaker (P0123)`

`## Further reading, listening and tools named` holds three lists (*Books, essays, reports*; *Shows, people, products*; *Tools named*). Each item is `- **Item name**: where it came up and why the speaker raised it. P0123`. Name only what the transcript names, and only works that exist outside the episode: a concept, model or framework belongs in the Laws lists, and a work cited without a title is listed as that work with a note that the transcript gives no title. End with one line on what the transcript does not name (own podcasts, books, video links).

Lint-friendly spacing: one blank line around every heading, list, blockquote and code fence; every code fence names a language; one `# Title` heading with the `markdownlint-disable-next-line MD025` comment above it; quotes joined in one blockquote by lines holding only `>`.
