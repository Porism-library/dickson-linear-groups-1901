# Notes: ch1, Chapter I. Definition and properties of finite fields

Printed pp. 3-14, PDF 19-30. Written in `source/entries/ch1.ptx`; `./scan validate` is clean
(and every reference has its target).

## What was done
- Pass 1: read every page (close-ups, and zooms where the close-ups were unusable),
  manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; all mathematics
  read from the images. The close-ups for PDF 19 (left edge cut), 20, 24 (empty or
  sliver images), and the even pages 26, 28, 30 were replaced by zooms of the half pages
  (`zoom/p19a` ... `p30a`). Look-alike glyphs zoomed: `z24`, `z25`, `z25b`, `z27`,
  `z27b`, `z29a`-`c`, `z30`.
- Displays per page (page / original / file): 19: 2/2, 20: 7/7, 21: 4/4, 22: 5/5,
  23: 5/5, 24: 7/7, 25: 10/10, 26: 7/7, 27: 6/6, 28: 9/9, 29: 4/4, 30: 0/0.
- Pass 3: `./scan validate` clean.

## Looks wrong in the original (kept as printed)
- PDF 25, § 9, first display: `u_i + u_{(0)} = u_{(0)}`. The property of zero would read
  `u_i + u_{(0)} = u_i`. Confirmed on a 500-dpi zoom (`zoom/z25b.png`). Comment in source.
  Not in the errata.
- PDF 27, § 14: "exponents e₁ e₂ which are relatively prime", no comma between e₁ and
  e₂ (zoom `z27`). Kept.
- PDF 24, § 7: "None of the integers r₁ . . ., r_m", no comma after r₁. Kept, comment in source.

## Judgments for the reviewer
- § 5 and § 6 (PDF 21, 22): the run-in heads "Definition of a field. —" and "Definition of a
  *Galois Field*. —" became the section titles (as ch6 did for § 97, "First definition").
- § 5 (PDF 22): the italic formal definition ("A set of s distinct elements forms a field
  ...") is a `definition`, and the italic sentence after "The results of § 3 may now be
  stated in the form:" is a `theorem` (unheaded statement). "A field may therefore be
  defined by the property that *the rational operations ...*" stays a paragraph with `em`,
  since the italic part is in the middle of a sentence.
- § 7 Note (PDF 24-25): the Note is a `note` holding its sentence; the italic theorem it
  announces (on p. 9) follows as a `theorem` (ch1-thm-7-integers). ch5 refers to "§ 7,
  note" with the comment `ch1-art-7`; it could now point to `ch1-note-7` or
  `ch1-thm-7-integers`.
- Unheaded italic statements in §§ 13, 15, 17 are `theorem`s; § 17's "Corollary." is
  printed with no dash and is a `corollary`.
- No "Proof" is printed anywhere; arguments are plain paragraphs after their blocks.
- § 3 "by the corollary of § 4": "corollary" links to `ch1-cor-4`, "§ 4" to `ch1-art-4`.
- 4₁) (PDF 22) is hand-labelled `\tag{4_1}`; 1)-4) are `number="yes"` (shown 1.1-1.4).
- § 12 (PDF 27) rectangular array: one `mrow` with `\begin{array}{llll}`; the last row
  of dots is set as spaced `\cdot`s.
- § 7 (PDF 24) the two systems of congruences are aligned at ≡; their rows of dots are
  `\ldots` runs.
- § 14 (PDF 27) the ranges of d₁, d₂ are in one pair of large parentheses: `pmatrix`.
- § 14 (PDF 28): `u_2^{te_1}` is printed with the exponent set a little to the right
  of the subscript; written as an ordinary sub- and superscript.
- Primes on F'(x) (§ 7 corollary) and F'[pⁿ] (§ 18) were zoomed (`z24`, `z29a`, `z29c`,
  `z30`): single primes everywhere, though the OCR read some as double.
- § 8 (PDF 25): the page prints "integer n," (the OCR's "m" is wrong).
- "Moore (loc. cit.)" (PDF 30) refers to the footnote of § 5 (`ch1-fn-moore`); left as
  printed text with a comment, since it is not a page reference.
- Footnote titles: "Mathematical Papers" and "Bull. Amer. Math. Soc." (PDF 22) and
  "Vorlesungen über Zahlentheorie" (PDF 28) are `pubtitle` (printed roman).
- "u_σ" (PDF 21): the subscript is a sigma (u₁, u₂, ..., u_σ), distinct from the later s.
- The `xi:include` comment in `main.ptx` still says "printed pages 3-4"; this job may not
  edit it (only macros). The reviewer may want it changed to 3-14.

## References to other entries
- § 8 "§§ 19—27" → ch2 (ch2-art-19 to ch2-art-27), printed text + XREF comment.
- Footnote on PDF 29, "§ 23" → ch2-art-23, printed text + XREF comment.

## Renumbered divisions
Articles §§ 1-18 are sections 1.1-1.18 (`ch1-art-1` ... `ch1-art-18`), as in every other
chapter of the book.

## Conventions to add
- "modd" (double modulus) is `[\operatorname{modd} p,\ P(x)]`, matching ch2's
  `\operatorname{mod}`.
- A sub-numbered display label such as 4₁) is `\tag{4_1}`.

## Unreadable
None.

## Errata
The errata (p. 312) have no correction for pp. 3-14 apart from the heading of Chapter II
on p. 14, which belongs to ch2.
