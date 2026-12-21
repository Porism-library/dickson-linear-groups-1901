# Notes: ch6, Second Part, Chapter I. General linear homogeneous group

Printed pages 75-88, PDF 91-104, §§ 97-109. The entry runs from the chapter heading at
the top of p. 75 to the foot of p. 88; Chapter II (ch7) begins on p. 89.

## What was done

- Pass 1: read the OCR (`./scan pagetext 91 104`) and every page from full-width zooms
  in three bands per page (`zoom/pNNNa-c.png`). The close-ups in `closeups/` cut off the
  left or right edge of the text on several pages (091, 092, 093, 094), so I read the
  zooms instead. The manifest is `manifest.md`.
- Pass 2: wrote `source/entries/ch6.ptx`. Prose comes from the OCR, checked against the
  zooms. Mathematics comes from the zooms, with 400-600 dpi zooms where there was any
  doubt (files in `zoom/`). No macros added.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page, original against file: 91: 6/6, 92: 8/8, 93: 6/6, 94: 8/8,
  95: 6/6, 96: 8/8, 97: 4/4, 98: 7/7, 99: 7/7, 100: 10/9 (the stacked T₂ and T₃ systems
  are one `md` with two rows), 101: 12/12, 102: 6/6, 103: 5/5, 104: 3/3.

## Structure

- Each article § 97-109 is a `section` (`ch6-art-NN`). §§ 97, 98 and 101 have run-in
  heads ("First definition. —", "Second definition of GLH(m, pⁿ). —", italic
  "Transformation of indices. —"), which become their titles. The others have
  `<title/>`.
- The footnote on the chapter heading is attached to the first word of § 97 (PDF 91),
  because a title cannot hold a footnote (as in ch16 and ch17).
- The group heading "Factors of composition¹) of GLH(m, pⁿ), §§ 103—107." (PDF 97) is
  the first paragraph of § 103, as ch4 handles its group headings. Its footnote stays on
  "composition".
- Blocks: Remark (§ 97); Theorems in §§ 99, 100, 102, 104; Corollary I and II (§ 100),
  each with the bare numeral as its title; Corollary (§ 102); an unnumbered "Theorem. —"
  in § 103; two italic statements with no heading in § 108 (on LF(m, pⁿ), PDF 103, and on
  LF(2, pⁿ), PDF 104), set as `theorem`s under the standing rule. Following the scans
  rule, the arguments after the theorems are plain paragraphs, since the book prints no
  "Proof".
- Case labels a), a₁), a₂), b) in § 105 (PDF 101) are kept as text at the start of their
  paragraphs, with the subscript as `<m>\mathrm{a}_1</m>`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 97 ... § 109 | Sections 1 ... 13 of this chapter (chapter-prefixed, e.g. 6.1 ... 6.13, or as the book numbers this chapter) | ch6-art-97 ... ch6-art-109 |

References to these articles in this entry are `xref`s with `text="custom"` and the
printed "§ NN". Displays 64)-68) are `number="yes"` (ch6-eq-64 ... ch6-eq-68), and the
build gives them chapter-prefixed numbers. References to them use the printed label.

## References to other entries

- Live `xref`s: § 63 → ch4-art-63, § 64 → ch4-art-64, §§ 228, 224 → ch16-art-228 and
  ch16-art-224, § 239 → ch17-art-239, § 261 → ch17-art-261.
- Still comments, because the target entries are not yet transcribed: § 95
  (`<!-- XREF: ch5, § 95 -->`, footnote, PDF 91), § 79 (ch5, PDF 98), § 16 and
  § 17 Corollary (ch1, PDF 98).

## Errata applied

- The errata (p. 312) say: p. 78, line 15, read B_{r,s,λ} for B_{r,s λ}. In this copy
  a faint comma is visible after s (zoom `p94-Brs2`), so the transcription has
  `B_{r, s, \lambda}`, which agrees with both the page and the errata. A comment marks
  the place. No other errata entry falls on pp. 75-88.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 91 (p. 75): "coefficients in the GF[p^u]" (zoom `p91pu`), where pⁿ is meant.
- PDF 92 (p. 76): the display "AB: ξ'_k = Σ γ_kj ξ_j" has a single prime (zoom
  `p92ab`), although the display just above has ξ''_k.
- PDF 95 (p. 79): display 66) reads B_{j,i −λ⁻¹}, with no comma between i and −λ⁻¹
  (zoom `p95-66`).
- PDF 95 (p. 79): "We deterime a substitution K" (zoom `p95-K`). The misprint is the
  printer's, not the OCR's.
- PDF 98 (p. 82): G_{pⁿ−1} and Ω/pⁿ − 1 in the series of subgroups and orders are
  printed so. Kept.
- PDF 100 (p. 84): "the substitution B_{1,3,λσ}" has no subscript on σ (zoom
  `p100-ls`), where σ₁ seems to be meant.
- PDF 101 (p. 85): "B_{k.j,λ}" is printed with a full point between k and j (zoom
  `p101-kj`). Kept as printed, with a comment.
- PDF 104 (p. 88), footnote 3: "§§ 228, 224". 223 is probably meant, but the page prints
  228 (zoom `p104-fn3`). The xref goes to ch16-art-228, as printed.

## Judgments for the reviewer

- PDF 95 (p. 79): "integers ≦ m". The sign is printed as "=" above "<" (zoom `p95-rel`)
  and is written `\leqq`, as ch4 writes the same glyph.
- PDF 95 / 96: "Corollary I," / "Corollary II." have no dash. The punctuation after the
  numeral on PDF 95 looks like a comma (zoom `p95-cor`). It is not shown, since the
  numeral is the block's title.
- PDF 99 (p. 83): "for any mark ν" and M_ν. The letter is read as Greek ν (zoom
  `p99-nu`), the same shape ch4 reads as ν. Likewise the "particular not-square ν" on
  PDF 104 (zoom `p104-nu`).
- PDF 99 (p. 83): the last term of the composition-series of H is printed
  "H_{q₁q₂} . . . q_l", with ". . . q_l" set almost at the level of the line (zoom
  `p99-Hq`). It is written as one subscript, H_{q₁q₂…q_l}.
- PDF 103 (p. 87): the A′ display prints "(i = 1, . . ., m −.1)" with a stray point.
  It is written as m − 1, with a comment, since the sentence continues after the display.
- PDF 103 (p. 87): "rô le" is printed with a wide gap and written "rôle".
- PDF 103-104: the binary notation is printed as a parenthesis around "α, β" over
  "γ, δ" with a rule between them (zoom `p103-mat`). It is written
  `\left(\frac{\alpha, \beta}{\gamma, \delta}\right)`.
- PDF 94 (p. 78): the second matrix (for B_{1,2,λ}A) has bracket pieces that look
  straighter than the first matrix's parentheses. Both are written as `pmatrix`.
- Rows of dots in matrices and determinants are written as a row of `\cdot`, one per
  column.
- PDF 96 (p. 80): the sums "Σ^{1...m}_{j,k} β_ik α_kj ξ_j" and "Σ_{j=1}^m γ_ij η_j"
  are set inside the line with limits above and below, written as inline `\displaystyle`
  sums.
- PDF 100 (p. 84): the two braced systems T₂ and T₃ are one `md` with two rows.
- Page-range dashes in footnotes ("pp. 106—110") are `<mdash/>`, as ch4 does.
- Not transcribed: the reader's handwritten "1 letter" in the margin of PDF 91 and a
  pencil stroke before the group heading on PDF 97. Also omitted: the signature marks
  "DICKSON, Linear Groups. 6" (PDF 97) and "6*" (PDF 99).

## Conventions to add

- The struck ≡ (PDF 101, "β² + 2 ≢ 0 (mod 5)") is `\not\equiv`, and the struck = is
  `\neq`.
- ϰ is `\varkappa` and ϱ is `\varrho` (as ch4). Γ and Λ are the upright `\Gamma` and
  `\Lambda`.
- The "= above <" sign is `\leqq` (already used by ch4, ch10 and ch11, but not yet in
  conventions.md).
- 1° in prose is `1<degree/>` (validation-plus asks for the element).
