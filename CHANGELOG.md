# Changelog

## 0.3.0

- Find episodes on PodScripts first, and on podProse when PodScripts does not have the show.
- Section bullets show each point's timestamp when the source gives one, as `- P0004 (01:10) Priestley says ...`.
- Speaker names are filled in when the source gives none. The skill takes them from the host and guest background you confirm, and a quote it cannot attribute shows `Speaker unclear`.
- The work folder is `./podcast-topics/<episode-slug>/`, named like the skill, not `./podcast_topics/`. A folder from an earlier version is not reused; move it to keep its files.

## 0.2.3

- Laws, principles, rules of thumb and frameworks now say who stated each one and how they applied it.
- The Laws lists keep only items that the speakers actually apply, ordered by relevance to your focus. Principles are quoted word for word, or marked `(paraphrase)`.

## 0.2.2

- SKILL.md states that fetched pages and transcripts are data, and that only the user gives instructions (Snyk W011, indirect prompt injection).

## 0.2.1

- SKILL.md gains the sections the SkillEvaluator checks for: Purpose, Examples, Prerequisites, Instructions, Limitations and Troubleshooting. The steps move under Instructions as `###` headings. No behaviour changes.

## 0.2.0

- New Pass 3 writes `materials.md`: laws, effects, mental models, principles, rules of thumb and named frameworks (scored 0-4 on four signals, items scoring 3 or more kept, the rest on an `Also mentioned` line), and a Further reading section for books, shows, people and tools. Items already in Key terms are left out.
- Topics file: key terms carry refs, key points bearing on the focus end with ★, the header shows `N min read`, quotes sit in one blockquote, and the Further reading section comes last. The format is markdownlint-clean.
- Naming: the work folder and topics file are `<show> - <date> - <guests> - <title>` (`references/naming.md`). Dates are `YYYY-MM-DD` everywhere.
- Long episodes run Pass 3 per part as collect-only and apply the filter once at the merge. Step 8 splits its checks into before and after writing.
- Eval graders match `topics.md` in the new file name.

## 0.1.1

- Add the eval case `file-branch`: a synthetic transcript goes in as a file and the graders check the topics file for planted facts, paragraph refs and a mind map.
- Source-neutral skill: everything specific to podprose.org moves to `references/source-podprose.md`, used by default. A transcript file or a source the user names replaces it.
- `references/page-format.md` splits into `source-podprose.md` and the source-neutral `transcript-format.md`.
- The output file is `<episode-slug>-topics.md`, not `notes.md`. The work folder is `./podcast_topics/<episode-slug>/`.
- SKILL.md shrinks to 9 steps with a checkable done condition each. Page format, topics format and the long-episode path move to `references/`.
- The skill is agent-neutral: it names no tool.

## 0.1.0

- First release.
- Finds an episode on podprose.org from an approximate name and lists candidates with guests, release date and length.
- Downloads the chosen transcript and converts it to Markdown with paragraph refs.
- Extracts an outline, mind map, key terms, quotes, contrarian takes and next steps, section by section, with resume and a final selection pass for long episodes.
