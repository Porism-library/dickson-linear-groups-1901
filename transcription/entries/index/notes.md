# Notes: Index of subjects (entry `index`, PDF 327-328, printed 311-312)

## What was done

- Read the OCR (`./scan pagetext 327 328`) against the close-ups. The close-ups of PDF 327
  cut off the left edge of the left column, so that column was read on two 300-dpi zooms
  (`zoom/left1.png`, `zoom/left2.png`). Further zooms: `zoom/gsubs.png` (the subscripts of
  *G* in the "group" entry), `zoom/multiplier.png`.
- Wrote `source/entries/index.ptx`: the introductory line as a `p`, then the whole index
  as one `ul marker="" cols="2"`, one `li` per entry (continuation lines joined), in
  reading order: left column of 311, right column of 311, left column of 312, right column
  of 312. Page comments `<!-- page 311 (PDF 327) -->` at the start and `<!-- page 312
  (PDF 328) -->` before "representation of substitutions". The entry stops at the rule
  above "ERRATA." on PDF 328.
- `./scan validate`: clean; every reference has its target.

## OCR errors corrected (the page is clear in each place)

PDF 327: "eyclic" → cyclic; "1838" → 183 (isomorphic); "182" → 132 (linear fractional);
"F', 61" → *F*, 51 (multiplier Galois F); "yank" → rank; "non-~isomorphic" →
non-isomorphic; "Gye", "Georg0, 2595", "Geso201 298", "Geigag" → *G*₁₆₈, 303; *G*₂₀₁₆₀,
259; *G*₂₅₉₂₀, 293, 296; *G*₅₁₈₄₀, 306.

## Judgments for the reviewer

1. **Page numbers are plain text** (PDF 327-328). The index's ~330 page numbers point into
   the chapters, which are other entries. Rather than an `<!-- XREF -->` comment for each
   number, one comment at the head of the entry says that they are printed page numbers and
   that printed page P is PDF page P + 16 (the survey's page map). A later pass could turn
   them into `xref`s once the chapters carry page-level ids.
2. **Repetition rules.** A long rule at the start of a line repeats the head words of the
   line above (sometimes only the first word: "characteristic determinant" / "——
   equation"; "primitive root" / "—— irreducible quantic"). So they are not nested lists:
   each is kept as printed, as `<mdash/><mdash/>` at the start of its `li`. Under
   "quadratic equation, 46." the page prints a short dash ("—, see invariant."), kept as a
   single `<mdash/>` (PDF 327, right column).
3. **Italic letters** *g*, *G*, *F*, *k* set as `<m>`, as the introductory line defines *g*
   and *G* as symbols.
4. **Speck** after "269." in "alternating g, 4 letters, 269." (PDF 327): read as a single
   period, with a comment. A similar speck after "existence of Galois F, 14, 19." ignored.
5. Title kept as the placeholder's "Index of subjects" (the page prints it in capitals,
   "INDEX OF SUBJECTS.").

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None.

## Conventions to add

- An index's repetition rule ("——" at the start of a line) is written `<mdash/><mdash/>`;
  a printed short dash, `<mdash/>`.
- A two-column index is one `ul marker="" cols="2"`, one `li` per entry, page numbers as
  printed text.
