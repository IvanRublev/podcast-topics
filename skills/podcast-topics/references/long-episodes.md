# Long episodes (above about 60K tokens)

Estimate tokens as characters / 4. Above 60K, work in parts.

1. Split `<work>/transcript.md` at `##` headings into parts of about 25K tokens. Write each to `<work>/parts/part_NN.md`.
2. Start every part after the first with the last 250 words of the previous part (whole paragraphs, at least 3, even when that is more than 250 words; speech runs about 150 words a minute, so 250 words is about 90 seconds) under the line `<!-- context only -->`. Those paragraphs orient the model; sections start in the part's own text.
3. Run PASS1 on each part, saving `<work>/outline_NN.json` at once. Merge them with the MERGE rules into `<work>/outline.json`.
4. Run PASS2 on each part to collect candidates, then run SELECT once over all of them (read `references/quote-filter.md` first). One part's best quote is judged only against that part, so SELECT is what makes the final picks episode-wide and removes repeats.
5. Run PASS3 on each part, then merge: union the lists, drop duplicates, keep the best wording, re-sort each list from less known to best known, remove every item already in `key_terms`, then apply the priority filter once over the merged lists. Score from the merged signal notes: when one item is noted in adjacent parts, add its paragraph counts and union its speakers. Write the Laws note line, the `Also mentioned` lines and the closing line on what the transcript does not name, as the PASS3 prompt requires. Write `<work>/materials.md`.
