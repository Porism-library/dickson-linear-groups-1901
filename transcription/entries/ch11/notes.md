# Notes: ch11, Second Part, Chapter VI, "The compounds of a linear homogeneous group"

Printed pp. 145-155, PDF 161-171. The whole entry is in `source/entries/ch11.ptx`, from the
chapter heading (top of p. 145) to the foot of p. 155. ch12 begins on p. 156 (PDF 172).

## What was done

- Pass 1: read every page from full-width zooms (the close-ups cut off both margins of
  these pages, so `zoom/p161b` ... `zoom/p171c` were used instead), with the OCR beside
  them. Manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the image; all mathematics read from the
  zooms. Articles §§ 153-165 are `section`s with empty titles (`ch11-art-153` ...),
  as ch10 does. Displays 133), 139), 140), 141) are `number="yes"`, with ids
  `ch11-eq-133`, `-139`, `-140`, `-141`, and cited by `xref text="custom"` with the
  printed label (ch10's practice).
- Display count per page checked against the page: 161: 6, 162: 4, 163: 6, 164: 4,
  165: 7, 166: 6, 167: 7, 168: 5, 169: 7, 170: 5, 171: 6.
- Pass 3: `./scan validate` clean; every reference has its target.
- Macro added to `source/main.ptx`: `\umbral{top}{bottom}` (Sylvester's umbral minor, two
  rows between bars; a subscript after it, `\umbral{..}{..}_{\alpha}`, sets the matrix
  letter). Used for every two-row umbral minor in the chapter.
- The errata (p. 312, PDF 328) were read; only "152, line 5, read 139) for 139,." concerns
  this chapter (kept as printed, see below).

## Looks wrong in the original (kept as printed)

- PDF 164 (p. 148), line of D̄₁: "Y_{ij} = Y_{ij} (i, j = 2, …, m)": no prime on the
  left-hand Y (zoom `p164d2`). Comment in the source.
- PDF 165 (p. 149): "Hence B_{r,j,λ} induces …" and "the particular substitutions
  B_{r,s,λ}, D₁" are printed without the bar used elsewhere in this proof (B̄). Kept.
- PDF 166 (p. 150): "the two products R_{r,s,λ}S and S_{r,s}Σ": R for B (zoom `p166R2`).
  Also S_{rs}Σ in the display just above, S_{r,s}Σ here. Kept.
- PDF 167 (p. 151): subscript of Y in "Y_{1 2 i₁−1 i₁+1…i_q−1 i_q+1…m} ≡ Z_{i₁ i₂…i_q}"
  has no dots between "2" and "i₁−1" (zoom `p167Y`). Kept.
- PDF 167 (p. 151), Theorem § 160: "its C_{m,2} variables" for a 2m-ary group (zoom
  `p167C2`). Kept.
- PDF 168 (p. 152): "the relations 139, follow." The errata correct it to "139)". Kept
  as "139," as the link text of the xref to display 139), with a comment citing the errata.
- PDF 169 (p. 153): the last term of the expression for the image of Y ends
  "}Z₁ − Y)." with no opening parenthesis. Kept.
- PDF 163 (p. 147): "(i, k = 1, 2 …, q, j; i ≠ k)": no comma after 2. Kept.
- PDF 163 (p. 147): § 154 ends "Hence Δ ≠ 0 and therefore Δ^q = 1." (the theorem speaks of
  d). As printed.

## Judgments for the reviewer

- **ν or v** (PDF 170-171, display 140), the Note, § 164): read as Greek ν from the 600-dpi
  zoom (`p170nu`): pointed base and a hooked right arm, unlike the italic text v of
  "variables" (`p167var`), whose base is rounded.
- **Relation signs**: "=" set above "<" (PDF 162, 165, 167 twice) written `\leqq`, as ch10
  does; "=" crossed by a vertical stroke (PDF 163 twice) written `\neq` (survey's
  notation). On PDF 169 the ≡ in "SLH(4, pⁿ) ≡ G'₄" carries a speck; read ≡ (`p169eq`).
- PDF 165: in "−F_j + (−1)^{j−2}λ[2 3 … ]" a speck sits over the minus of the first
  exponent (`p165sign`); read j−2 (the same exponent is j−2 two lines earlier and in the
  right member). Comment in the source.
- Unheaded italic statements are marked `theorem` (standing rule): § 153 ("Any linear
  homogeneous group …"), § 158 (run into the sentence "We can establish in an analogous
  manner the theorem:", which stays a paragraph before the block), § 161, § 162, § 163.
  The arguments after them are plain paragraphs (no "Proof" printed).
- The Corollary of § 157 (PDF 166) is printed upright, not italic; marked `corollary`
  all the same. The "Note. —" of § 164 is a `note`.
- The chapter-heading footnote hangs on the first words of § 153 ("It was shown"), as in
  ch10.
- Footnote book titles (Scott, Muir: "Theory of determinants") are printed roman; set as
  `pubtitle` per the standing rule. Journal titles of the heading footnote are italic on
  the page and `pubtitle`.
- Large arrays: the Pfaffians (PDF 163, 165) are triangular arrays between bars; the
  column placement of the entries follows the page approximately (typography). The
  rows of dots are written as spaced `\cdot`s. The tables of umbral minors (PDF 168, 170)
  are `array`s with a rule under the header and a rule left of the body; on the page the
  vertical rule does not extend into the header row (`\hline`/`|` in an `array` cannot
  reproduce that exactly). The four-rowed determinant of § 165 has its printed rule
  between rows 2 and 3 as `\hline`.
- Multi-line displays: the "by" between the two displays of PDF 165 is a word of the text
  (printed at the left of the first line). The range lines "(i = 1, …, j − 1, …)" of S_rj
  and "(j, k = 1, …, 2m; j ≦ k)" of 139) are second `mrow`s, the latter unnumbered.
- "mod2" (PDF 171, relation of § 165) is set with `\pmod{2}`, which prints "(mod 2)".
- References to other entries: § 16 (ch1), §§ 98, 100, 103-104 (ch6), §§ 110, 112, 114,
  119 and display 76) (ch7), § 129 (ch9), each as printed with an `XREF` comment.
  "Chapters VII and VIII" are `xref`s to ch12 and ch13 with the printed numerals.

## Renumbered divisions

None beyond the book's convention (articles as sections; ch10 does the same).

## Conventions to add

- `\umbral{top}{bottom}` for Sylvester's umbral minors (two-row array between bars,
  matrix letter as a subscript after it).
- Ordinals in mathematics as `q^{\text{th}}`, `(m - 2)^{\text{nd}}`,
  `m - 1^{\text{st}}` (ch10 already writes `^{\text{st}}`).
- A barred substitution name (B̄, D̄) is `\overline{B}`.

## Unreadable

Nothing.
