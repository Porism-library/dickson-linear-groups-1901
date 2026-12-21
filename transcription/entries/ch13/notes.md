# Notes: ch13, Chapter VIII (printed pp. 197-218, PDF 213-234)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md, the
  book's conventions.md and the review files of ch2, ch10, ch11, and followed the markup of
  the finished chapters (ch2, ch10, ch11): sections with empty titles for the §§, `theorem`
  for each "Theorem. —", the printed equation labels as `number="yes"` with
  `<!-- Original: N) -->`, references to equations as `xref text="custom"` with the printed
  "N)".
- The close-ups of several pages (214, 215, ...) are clipped at the left or right edge, so
  every page was read from full-width zooms of my own (two halves per page, about 256 dpi,
  in `zoom/pNNNa.png`, `zoom/pNNNb.png`), with 400-600 dpi zooms of doubtful glyphs.
  Prose from the OCR checked against the zooms; all mathematics from the zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (see manifest for the equation list).

## Renumbered divisions

| printed label | PreTeXt | xml:id |
|---|---|---|
| § 199 ... § 209 | sections 1-11 of the chapter (title empty, number shown) | ch13-art-199 ... ch13-art-209 |
| § 210 MISCELLANEOUS EXERCISES UPON CHAPTERS I-VIII | an `exercises` division titled "Miscellaneous exercises upon Chapters I–VIII" (PreTeXt gives it its own number) | ch13-art-210 |
| Ex. 1 ... Ex. 12 of § 210 | `exercise`s | ch13-ex-1 ... ch13-ex-12 |

References inside the entry to §§ 199, 201-206 and to Ex. 3, 5, 6 are `xref`s with the
printed words as custom text.

## References to other entries (XREF comments; targets not yet transcribed)

- ch7: relations 76) and 78) (many times), §§ 114, 115, 117.
- ch12: §§ 181, 190, 196, 197-198; formula 181) (PDF 224).
- ch10 § 143 and ch11 §§ 163, 164, 165 exist and are `xref`s (ch10-art-143, ch11-art-163/164/165).

## Errata

The errata list (p. 312, PDF 328) has one entry for this chapter: "Page 209, line 1, for
hyperabelian read hypoabelian." The text keeps "hyperabelian" as printed in Theorem § 207
(PDF 225), with the erratum in a comment (as ch10 does).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 214, § 199: "If α ξ_{m-1} + β ξ_{m-1} ξ_m + γ ξ_m^2 be reducible": no square on the
  first ξ_{m-1} (the display just above has α ξ_{m-1}^2).
- PDF 215, § 199: "ξ'_m = δ^{-1/4} ξ'_m": a prime on the right-hand ξ_m as well.
- PDF 216, § 200: the first line of S' ends "i = 1, ..., m)" with no opening parenthesis.
- PDF 229, § 209 c): "η'_j + λ ξ'_3" with λ where ϰ is expected (500-dpi zoom: λ).
- PDF 229, § 209 b): "γ_12 = γ_13 = ... = γ_{1 m-1} together with γ_1m = 0": no "= 0" after
  γ_{1 m-1}.
- PDF 230, § 209 b): "commutative with R_{2,3,λ} and R_{m,3,λ}" with λ, while the next
  sentences use R_{2,3,ϰ}, R_{m,3,ϰ} (500-dpi zoom: λ).
- PDF 231-232, § 209: "K will contain all the sub- / stitutions of J_λ will affect only the
  last six indices": the sentence reads as printed (a word such as "which" seems missing).
- PDF 233, Ex. 7: "if p^n be of the form 4l + 1" in the case where -1 is a not-square
  (600-dpi zoom: a plain +; there is a speck below it, not a sign).

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 215: "(i = 1, . ., m - 2)" printed with two dots; written `\dots`.
- PDF 216: a hairline bar between λ and η_m in the f_λ display; read λ η_m^2.
- PDF 218: the final period of the last display of § 202 b) sits between f and its
  subscript ("f.1"); read f_1.
- PDF 223: the second T in "T_{i,μ} T_{j,μ^{-1}}" has a worn crossbar and looks like I;
  600-dpi zoom shows a T.
- PDF 226: a speck before "=" in the last of the six Abelian relations; ignored.
- PDF 222: the right ends of the two Ω formulae touch the page edge; the scan shows "2^{2n};"
  and "2^{2n}." (zoomed).

## Judgments for the reviewer

- PDF 234, Ex. 11: the subscript in "O'_ν(4, p^n) of O_ν(4, p^n)" is read as Greek ν (pointed
  foot), not italic v; the chapter prints no other ν to compare with. The symbol is defined
  in § 181 (ch12): whoever transcribes ch12 should settle it there, and this entry should
  follow.
- PDF 221 and 225: "primitive root of x^{2^n+1} = 1" is an italic Latin x (zoomed; it is
  not the ϰ used elsewhere), kept as x.
- The two coefficient schemes (PDF 224 general substitution [α]_2; PDF 225 formula 211))
  are arrays with a vertical rule after the row labels and a horizontal rule under the
  column heads, as printed.
- Displays with several lines and two printed numbers (199), 200), PDF 219) are one `md`
  with two numbered `mrow`s; the braced systems 193), 194) are one numbered `mrow` each,
  as printed (one label per brace).
- Ex. 5's label "c)" is a hand label `\tag{c}` (ch13-eq-c), and the later "for which c)
  hold" is an `xref` to it.
- The footnote of p. 201 holds a sum printed in the line of text; it stays inline (`m`),
  since a footnote holds no display.
- "Traité des substitutions" is printed in roman in footnote 2) of p. 201, but is a book
  title, so `pubtitle` (per the standing rules).
- The heading "MISCELLANEOUS EXERCISES UPON CHAPTERS I—VIII." became an `exercises`
  division (ch2 uses `exercises` for its exercises); its § number 210 is kept only in the
  Original comment.

## Conventions to add

- "Not equal" printed as "=" crossed by a vertical stroke: `\neq` (ch10 already does so).
- ϰ: `\varkappa`; ϱ: `\varrho`.
- A determinant printed in bars: `\begin{vmatrix} ... \end{vmatrix}`; the two-row minor
  symbol (|1 3 / 1 2|) keeps the book's `\umbral` macro.
- An empty pair of parentheses standing for an unspecified coefficient ("( ) ξ_2"):
  `(\quad)`.
- A numbered "Miscellaneous exercises" § at the end of a chapter: an `exercises` division
  with the printed title, the § number in the Original comment.
