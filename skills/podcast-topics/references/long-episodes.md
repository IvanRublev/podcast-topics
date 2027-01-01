# Long episodes (above about 60K tokens)

Estimate tokens as characters / 4. Above 60K, work in parts.

1. Split `<work>/transcript.md` at `##` headings into parts of about 25K tokens. Write each to `<work>/parts/part_NN.md`.
2. Start every part after the first with the last 250 words of the previous part (whole paragraphs, at least 3, even when that is more than 250 words; speech runs about 150 words a minute, so 250 words is about 90 seconds) under the line `<!-- context only -->`. Those paragraphs orient the model; sections start in the part's own text.
3. Run PASS1 on each part, saving `<work>/outline_NN.json` at once. Merge them with the MERGE rules into `<work>/outline.json`.
4. Run PASS2 on each part to collect candidates, then run SELECT2 once over all of them (read `references/quote-filter.md` first). One part's best quote is judged only against that part, so SELECT2 is what makes the final picks episode-wide and removes repeats.
5. Run PASS3 on each part to collect candidates in `<work>/materials-trace_NN.md`, then run SELECT3 once over all of them (read `references/materials-filter.md` first). One part's signal notes cover only that part, so SELECT3 is what scores each item episode-wide: when one item is noted in adjacent parts it adds their paragraph counts and unions their speakers, and it removes repeats and every item already in `key_terms`. It writes `<work>/materials.md` and the merged `<work>/materials-trace.md`.
