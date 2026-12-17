# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/IqbalRebel21/musecloe-wordfreq-20261217/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/IqbalRebel21/musecloe-wordfreq-20261217/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Entry for the make.fun bounty "Fastest Top-10 Word Frequency Sprint in
Node": read lowercase ASCII words from `/input/<id>.in`, write the ten
most frequent words to `/output/<id>.out` as `<word> <count>`, count
descending, ties in ascending byte order. Least CPU time wins.

`main.ts` is the entrypoint the grader runs (`node main.ts`); `main.mjs`
holds the identical solver for the brief's `node main.mjs` sample check.
Both honour `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` and fall back to
`/input` and `/output`.

## Technique

Variants were benchmarked warm (in-process, best of reps) and cold
(fresh subprocess, interleaved medians) on inputs shaped like the
described hidden tests: prose-like Zipf (1.5 MB, 20k distinct),
many-distinct (88k distinct), tie-heavy (38.4k distinct, all count 3),
few-distinct (7 words, 430k occurrences), short-word (702 words) and
long-word (3.9 MB, words up to 3,000 letters sharing long prefixes),
plus the public practice test.

- A latin1 scan + slice + `Map` counter (the reference shape) and
  regex split/match + `Map` all lost to a custom byte hash table on
  prose-like inputs by roughly 2-3x warm; regex tokenizing only won
  cold on the long-word input, where native tokenizing/hashing beats a
  per-byte JS scan before the JIT warms up.
- So the solver dispatches on the sampled average word length (first
  4 KiB): average over 20 letters takes the native
  `match(/[a-z]+/g)` + `Map` path; everything else takes the hash
  table. Both paths are exact; the sample only picks the path.
- Words of 1-3 letters are counted in a direct-addressed array indexed
  by a base-27 code, never touching the hash table.
- Longer words use an open-addressing hash table over the raw bytes in
  one `Int32Array` (stride 3: offset+1, hash, length | count<<12),
  djb2-xor hashing from the 4th letter mixed with the first three
  letters and length, capacity sized from the input (capped at 131072,
  doubling past 75% load). No string is built per occurrence. Every
  hash hit is verified against the full word bytes (native
  `Buffer.compare` for long words), so engineered hash collisions
  cannot merge distinct words, and `constructor` is just bytes.
- Selection is a bounded top-10 insertion over occupied slots only;
  lexicographic byte comparison happens only for candidates tying the
  current 10th place, so tie-heavy inputs never sort all distinct
  words.

## Verification

- All 4 public examples from the kit match byte-for-byte, including the
  1.37 MB practice test.
- 400 seeded fuzz cases against a naive `Map` + full-sort
  implementation: tie/short-word heavy, `constructor`-family words,
  small alphabets, 3,000-letter shared-prefix families, random
  vocabularies, mixed whitespace (tabs, CRLF, lone CR, runs, leading /
  trailing), plus empty input and a >4095-letter word fallback case.
  Zero mismatches.
- The 6 synthetic hidden-shaped inputs above also match the naive
  implementation exactly.
