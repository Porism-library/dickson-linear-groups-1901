# Notes: ch18 (Chapter XIII, §§ 264–282, PDF 303–319)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md, the
  book's conventions.md, survey.yml, and ch14/ch15/ch16 for house style (articles as
  `section` with `<title/>`, `§` references, run-in subheadings, footnotes, `\tag*{a)}`).
- The close-ups of several pages (305, 306, 307) were cut off at the left or right, so every
  page was read from full-width `./scan zoom` bands (about 263 dpi), with 300–600 dpi zooms
  for dense subscripts and doubtful glyphs. The OCR was used only for the prose.
- Wrote the whole entry from the chapter heading (PDF 303, below the end of § 263) to the end
  of § 282 (PDF 319, above the heading of Chapter XIV). Page comments for pp. 287–303.
- `./scan validate`: clean; every reference has its target.
- Displays checked page by page against the images; all 23 numbered displays 261)–283) and
  the lettered a)–f'), D) are present.

## Judgments for the reviewer

1. **Worn italic T read as T** (PDF 317, 319). On these pages about fifteen italic T's are
   printed with a short, worn crossbar so that they look like I (e.g. PDF 319 "the operator
   T in terms of A and B", "a), D), T² = I"; PDF 317 the condition
   "S_α T S_τ T S_{-τ₁} T …", "S_{σ₁} T S_{α₁} T S_{τ₁} T³", relation f), the f) condition,
   "T S_{(1-α)/ν} T⁻¹ S_ν T …"; PDF 319 the four N = 4 relations and the two reductions after
   them). At 600 dpi the glyph keeps a stub of crossbar to the right that the I's of the same
   lines lack, and in every case only T makes sense (the ch16 reviewers ruled the same way on
   this font). Each is read as T, with a comment at the place. Please confirm.
2. **The chapter-heading footnote 2)** is hung on the first word of the § 264 theorem; the
   footnotes on "Theorem.2)" (§ 268) and "Theorem.1)" (§ 278) likewise on the first word of
   their statements.
3. **The § 269 theorem** ("By simple transformations, we complete the proof of the /
   Theorem. — The correspondences 270) give reciprocally …") is a `theorem` whose statement
   runs on, in italics, through "on 8 letters." (PDF 308).
4. **The three unnumbered italic theorems of § 270** (G_60, G_16, A_960; PDF 309) are
   `theorem` blocks; the italic subheading "Abstract form of the simple group FO(5, 3)1),
   §§ 270—274." is the first paragraph of § 270 (as ch15 did with its subheading).
5. **Footnote displays**: the footnotes on PDF 306 (1) and 312 (1) set a formula on a line
   of its own; a `fn` cannot hold `md`, so they are `m`, with a comment.
6. **"S_σ T S_α T S_α^{-1}"** (PDF 316, the first of the two sets of operators): the −1 stands
   above the subscript α, as an exponent of S; written `S_\alpha^{-1}`. Elsewhere on the page
   the same operator is printed with subscript `α^{-1}`.
7. **ϱ and ϰ** (PDF 317) are printed in their curled forms; written `\rho` and `\kappa`
   (plain forms, by the standing rule).
8. **Glyph ≧/≦**: the page prints "=" above ">" / "<"; written `\geqq`/`\leqq`, as ch14.
9. Displays with labels set against several lines (270, 275 with its brace, 276, 278, 281)
   are single `mrow`s holding a `gathered`/`aligned` block, so the label is kept once.
10. Faint marks kept at their sensible reading, with comments: a worn subscript 2 in
    "B_3 E_2 W" (PDF 314, R_131 E_3) and a speck above "=" before R_132 (PDF 314, R_142 E_3).

## What looks wrong in the original (kept as printed, zoomed to confirm)

- PDF 306: "(E₂E₃)² = (V²WV⁻²W)² = V²WV²WV⁻²WV²W" — the expansion prints V² (not V⁻²) in
  the third factor.
- PDF 310: "E₃E₁B₃E₁²E₃ = B₂B₃ · E⁻¹B₄E₁" — the E⁻¹ has no subscript.
- PDF 311: "B₃B₄ with B₃" (by 275) one expects B₄).
- PDF 312: "when applied as a right-hand multipliers" (sic).
- PDF 314: "R_222 E_3 = … = R_232 E_3 E_1² = R_232 E_1² = R_112." as printed; and
  "R_221 E_3 = … = G W E_3 E_2 E_1 W E_3 · E_2 E_1 W." with a period mid-chain.
- PDF 314: "R_142 E_3 ≡ G W E_3 W² E_3" with ≡ where the other lines have =.
- PDF 303: in the footnote, "vol. XXXI, 351—353" has no "pp.".

## References to other entries (XREF comments)

§ 99, § 100 (ch6); § 132 (ch9); §§ 181, 189, 194 (ch12). § 100, Cor. II (ch6) on PDF 316.

## Renumbered divisions

None. (Articles are sections with empty titles; PreTeXt numbers them 18.1, 18.2, …, the
printed § numbers are kept in `Original` comments and in the link text of every `xref`.)

## Conventions to add

- An italic T printed with a worn crossbar (I-like) is read as T where the sense requires
  it, with a comment (PDF 317, 319; ch16 PDF 259–270 the same).
- Lettered display labels "a)" … are `\tag*{a)}`, primes as `\tag*{f')}` (ch18 follows
  ch12/ch16).
- A formula a footnote sets on its own line is `m` in the `fn`, with a comment.
- Curled ϱ, ϰ are written `\rho`, `\kappa`.
