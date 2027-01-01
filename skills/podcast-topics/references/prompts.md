# Prompts

Adapted from the podcast-to-notes skill (two-pass design: structure first, judgment second). Positions are paragraph refs like `P0123`, written without brackets everywhere and copied from the `[P....]` markers in `transcript.md`.

Placeholders: `{title}`, `{show}` come from the front matter of `transcript.md`; `{speakers}` is the host and guests the user confirmed in step 6; `{chunk_info}` is `whole episode` or `part N of M`; `{background}` and `{focus}` come from step 6 and are `none` when skipped; `{key_terms}` is the list of `term` values in `outline.json`; `{chunk text}` and `{transcript text}` are the transcript or the part.

## PASS1: outline per chunk

System:

```text
You are a senior podcast editor. You turn a paragraph-numbered transcript into a complete outline and a mind map. No idea may be lost.
Output valid JSON only. No markdown fences, no commentary.
```

User:

```text
# Episode
- Title: {title}
- Show: {show}
- Speakers: {speakers}
- Speaker background (confirmed by the user): {background}
- Chunk: {chunk_info}
- Focus area (optional): {focus}

# Output
{
  "tldr": "3 sentences: the main takes, not the order of topics.",
  "outline": [
    {
      "section": "verb-first title, e.g. 'Unpack why resolutions create shame'",
      "paragraph_ref": "ref such as P0123, copied from the paragraph where the topic starts",
      "speakers": ["who carries this section"],
      "key_points": ["one full sentence per distinct idea, with who says it, starting with the ref of its paragraph and, when that paragraph line shows a timestamp, the timestamp in parentheses, e.g. 'P0221 Bartlett says ...' or 'P0221 (01:10) Bartlett says ...'"],
      "worth_listening": true,
      "skip_reason": ""
    }
  ],
  "mindmap": {
    "root": "central topic, 5 words or fewer",
    "branches": [{"label": "4 words or fewer", "children": [{"label": "sub-point", "paragraph_ref": "P0123"}]}]
  },
  "key_terms": [{"term": "original wording", "explanation": "one sentence, why it matters here", "ref": "P0123 of the paragraph where it is named"}]
}

# Rules
1. Sections follow topic changes, not the clock. Aim for one every 7-12 minutes of speech (about 1,000-1,800 words); a 2-3 hour episode lands at 14-24 sections.
2. key_points is the memory of the episode. When a focus area is given, end each key point that bears on it with ★. Include every distinct claim, argument, framework, example or story, number, and piece of advice. Attribute opinions ("Hudson argues ..."), keep hedges and disagreements, keep exact figures and names.
3. A story or example gets its own point: who, what happened, what it shows.
4. worth_listening=false only for ads, sponsor reads, trailers for other episodes, and small talk. Say why.
5. Mind map: 3-7 branches, 2-5 children each, every child has a ref.
6. key_terms: only terms that carry the argument. Include named laws, frameworks and coined terms here too; PASS3 then leaves them out.
7. Never invent a ref. Never add a claim the transcript does not contain.
8. When the paragraphs carry no speaker names, attribute by context from the confirmed background: the host asks and the guest answers; a host question that names a guest attributes the answers after it; a guest's own description of their work points to them. Without such a cue write "the guest" or "the host".

Lines after `<!-- context only -->` repeat the end of the previous part. Use them to follow the thread; do not start a section there unless a new topic starts.

# Transcript
{chunk text}
```

## MERGE: chunks to one outline

Do this yourself; chunk outlines are small.

- `tldr`: write one new 3-sentence summary of the whole episode. Do not paste chunk summaries together.
- `outline`: join in time order. In the 250-word overlap two sections may describe the same topic: keep the one with more `key_points`, and add any point the other has that it lacks.
- `mindmap`: one root, branches with the same label merged (children kept), 7 branches at most.
- `key_terms`: union, drop duplicates, keep the best explanation.

Write `outline.json`.

## PASS2: quotes, contrarian takes, actions

Write `insights.md`. Run once on the full transcript when it fits; otherwise collect 8-15 candidates per chunk and select from them.

```text
# Episode
- Focus area (optional): {focus}

# Task
From the transcript, write Markdown with exactly these sections.

## Quotes
5-10 quotes, chosen by `references/quote-filter.md`. Format:
> "exact words"
> — Speaker, P0123
Separate quotes with a line holding only `>`, so the quotes stay one blockquote.

## Contrarian takes
Ideas that go against common belief. For each: the belief, the speaker's counter-claim, their reasoning, P0123.

## Things to try
3-7 concrete actions (read X, try Y, ask yourself Z), not "think about it". Format each as:
- **Trigger**: the line or idea, P0123
- **Next step**: what the reader can do
- **Priority**: High / Medium / Low, relative to the user's focus ({focus})

Put a blank line between one item's three lines and the next item's.

# Rules
- Quotes are copied word for word. Check each one against `<work>/transcript.md` with a text-search tool before writing the topics file.
- Every item has a real ref. Quality over quantity.
- A quote's speaker follows the attribution rule of PASS1; without a cue write `Speaker unclear`.

# Transcript
{transcript text}
```

## SELECT2: final picks from part candidates

Run once, after PASS2 on every part, using `references/quote-filter.md`.

```text
# Task
Below are candidate quotes, contrarian takes and things to try from N parts of one podcast.
Select the final set across the whole episode: 5-10 quotes, every genuine contrarian take (max 5), 3-7 things to try.
Apply the quote filter. Drop duplicates of the same idea and keep the best wording. Keep each item's ref.
Output the same Markdown sections as PASS2.

# Candidates
{all candidates, in episode order}
```

## PASS3: collect laws, rules, principles, further reading

Write `materials-trace.md` from the full transcript; for a long episode run it per part and write `materials-trace_NN.md`. It lists every candidate with its refs and its signal note, with no filter and no sort; SELECT3 filters, sorts and writes `materials.md`. Leave out every item already in `outline.json` `key_terms`.

```text
# Episode
- Focus area (optional): {focus}
- Key terms already listed (leave these out): {key_terms}

# Task
From the transcript, write Markdown with exactly these two sections.

## Laws, rules, principles and mental models named
Four lists:
1. Named laws, effects, biases and mental models (Coase's law, Lindy effect, survivorship bias ...): the name, then its definition, then after a semicolon how the speaker applies it, naming the speaker, then the ref.
2. Principles stated by the guests (advice phrased as a rule): the sentence, then one sentence saying when the speaker applies it, naming the speaker, then the ref.
3. Rules of thumb with numbers or sizes (time boxes, counts, ratios, prices, rates, team sizes): the number or size, then one sentence with what it measures and the decision the speaker makes with it, naming the speaker, then the ref.
4. Named frameworks: the name, then one sentence saying what it is and how the speaker applies it, naming the speaker, then the ref.
After its ref, every item of these four lists carries its signal note `[paras 4; speakers 2; advice y; focus n]`: paras = the paragraphs that discuss it on their own; speakers = how many speakers each state a view (a host question does not count); advice = y when a principle, framework step or recommendation depends on it; focus = y when it fits the focus ({focus}).

## Further reading, listening and tools named
Three lists: books, essays and reports; shows, people and products; tools. Each item: bold name, then where it came up and why the speaker raised it, ref. No signal note.

# Rules
- A principle's sentence is copied word for word and put in quotation marks; a shortened or reworded one is marked `(paraphrase)`. Check each quoted principle against `<work>/transcript.md` with a text-search tool before writing the file.
- An item whose speaker gives no application stays as its meaning alone.
- Only items the speakers name or state. Do not add outside sources, authors or titles.
- Each item has one home, in this order: Key terms, the four Laws lists, Further reading. Further reading holds only works that exist outside the episode: books, essays, reports, shows, people, products and tools. A concept, effect, model or framework a speaker names belongs in the Laws lists, even when it comes from the speaker's own book; the book goes to Further reading only when the transcript names it. A work cited without a title ("a study", "a book I read") is listed as that work and marked "the transcript names the work, not its title".
- Nothing already in key_terms appears here.
- Every item has a real ref. End the second section with one line on what the transcript does not name.

# Transcript
{transcript text}
```

## SELECT3: final picks from the candidates

Run once, on every episode, after PASS3 on the whole transcript or on every part, using `references/materials-filter.md`. It writes `materials.md` and `materials-trace.md`.

```text
# Episode
- Focus area (optional): {focus}
- Key terms already listed (leave these out): {key_terms}

# Task
Below are candidate laws, principles, rules of thumb, frameworks and further-reading items of one podcast, with their signal notes; an episode run in parts has N parts.
Merge duplicates of one item: add paragraph counts, union speakers, keep the best wording and every ref. Further-reading items are merged only, not scored. Drop what Key terms already lists.
Priority filter: an item that fails `references/materials-filter.md` is left out. Score each item that passes 0-4, one point for each signal of its note: paras 3 or more; speakers 2 or more; advice y; focus y. Keep items scoring 3 or more. With no focus given, score out of 3 and keep 2 or more. Keep an item below the threshold when it answers the episode's headline question (the question its title or summary poses).
Sort each list by score, highest first, then by the first ref, lowest first (order of appearance).

Write two files.
1. `materials.md`: the two sections of PASS3 with the kept items, each as in the candidates but without its signal note. Start the Laws section with one note line saying that the lists hold what the speakers discuss and apply, most relevant first, and that Key terms items are left out. End each of the four lists with one `- *Also mentioned*:` line of the names and refs of the passing items below the threshold; omit it when there are none. Close with one line on what the transcript does not name.
2. `materials-trace.md`: every candidate item of the four Laws lists in the order of `materials.md`, then the ones left out, each as in the candidates plus its merged signal note, its score as `[score n]` and its verdict: kept, also mentioned, left out by the filter, or left out as in Key terms.

# Candidates
{all candidates, in episode order}
```
