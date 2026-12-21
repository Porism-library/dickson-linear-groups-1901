# Notes: ch5, Chapter V, Analytic representation of substitutions on the marks of a Galois field

Printed pages 54-71, PDF 70-87. From the heading "CHAPTER V." in the lower half of p. 54
(below the end of § 75, which is ch4's) to the end of § 96 (Exercises) on p. 71. p. 72
(PDF 88) is blank.

## What was done

- Pass 1: every page read. The close-ups of the even pages and of PDF 79 and 81 are cropped
  (to a margin strip or a side), so those pages were read from `./scan zoom` images of the
  whole text block (zoom/p70a, p72a-c, p74a-c, p76a-c, p78a-c, p79a-d, p80a-c, p81a-d,
  p82a-d, p83a-d, p84a-d, p85a-d, p86a-d, p87a-d); PDF 71, 73, 75, 77 from the close-ups.
  Manifest in `manifest.md`.
- Pass 2: `source/entries/ch5.ptx`. Prose from the OCR checked against the images; all
  mathematics from the images. Articles §§ 76-96 are sections with empty titles
  (`ch5-art-76` ... `ch5-art-95`), as ch2 and ch4; § 96, headed "EXERCISES ON THE TEXT OF
  CHAPTER V.", is `ch5-art-96` titled "Exercises on the text of Chapter V" (small capitals
  in ordinary case), holding six `exercise`s. The italic group heading "The Betti-Mathieu
  Group, §§ 91—94." is the first paragraph of § 91, as ch4 does.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count per printed page, scan against file: p. 54: 2, 55: 8, 56: 8, 57: 10,
  58: 10, 59: 8, 60: 13 (the σ_t / σ_{p^n−1} pair and the γ_i / σ_p pair are each one
  `md` of two rows), 61: 6, 62: 7, 63: 9, 64: 5 (+ the end of the table), 65: 7, 66: 5,
  67: 3, 68: 9 (58)-60) one `md` of three rows, 61)-62) one `md` of three rows),
  69: 6, 70: 6, 71: 6.

## Counts

21 sections (§§ 76-96); 11 theorems: §§ 78-85 and 92 (`ch5-thm-78` ... `ch5-thm-85`,
`ch5-thm-92`), and the unlabelled italic statements of §§ 93, 94 (`ch5-thm-93`,
`ch5-thm-94`); 1 corollary
(§ 81); 3 remarks (§ 82); 1 note (§ 83); 7 exercises; numbered displays 44)-63)
(`ch5-eq-44` ... `ch5-eq-63`, 20, all `number="yes"`, continuing ch4's 36)-43)); hand-tagged
displays a), b) in Ex. 4 (`ch5-eq-a`, `ch5-eq-b`); 13 footnotes; 1 uncaptioned table.

## Unreadable

- PDF 78 (p. 62), § 88: the long product display runs past the right edge of the scan;
  the scan ends at the last "ξ" of the factor (ξ³ + α₁ξ² + α₂ξ (zoom p78prodEdge). The
  closing parenthesis, which the mathematics forces, is supplied, with an `UNREADABLE`
  comment. Nothing else seems lost (the display is centred and its left end, also beyond
  the margin, is complete).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 72 (p. 56), § 80: "5 is a not-square in the GF[5ⁿ]" where the argument concerns
  the GF[pⁿ] (zoom p72gf).
- PDF 75 (p. 59), § 84: "add the resulting indentities".
- PDF 85 (p. 69), § 95, display 63): the summation index under Σ is "i = 0" while the sum
  is over j (zoom p85idx).
- PDF 86-87 (pp. 70-71), § 96: "Ex. 3." is printed twice ("Ex. 3. (Rogers.)" and
  "Ex. 3. By the theorem given by Weber"), then "Ex. 4." PreTeXt numbers the exercises
  itself, so the build shows 1-6 in sequence; the second is `ch5-ex-3b`.
- PDF 87 (p. 71), Ex. 3 (second): "reducing by means of z_i^p ≡ 2_i (mod p)": an upright
  2 with subscript i where z_i is meant (zoom p87zi).
- PDF 87 (p. 71), Ex. 6: "[λ⁻¹λ, ..., λ⁻¹λ_m]", no subscript on the second λ (zoom
  p87lam). The errata (p. 312, PDF 328, zoom errata2) say "71, line 5 of Ex. 6, read
  λ⁻¹λ₁ for λ⁻¹λ." Kept as printed with a comment citing the errata, as ch2, ch10, ch11,
  ch13 do. This is the only errata entry for pp. 54-71.
- PDF 79 (p. 63), § 89: "5(m + 2) = pⁿ + 7" is printed with "=" (two bars), where "≡"
  might be expected; kept.

## Judgments for the reviewer

- **ν or v** (PDF 74-75, § 83 and its Note): the statement prints, in the italic text,
  a letter shaped like an italic v ("ν be not a d^th power", zoom p74v), while the
  displays print a pointed ν ("η ≡ ξ^d − ν", zoom p74v2). Both are written `\nu`, as ch4
  did for the same pair. The ν of § 86 (ν³ = −1) and § 90 ("not-square ν", "ν = 5") is
  clearly Greek.
- **a or α as subscript** (PDF 71, § 77): μ_{a_0}, μ_{a_1}, ..., μ_{a_i} read as italic
  Latin a (zoom p71sub, p71lag). In § 95 (PDF 85) "a_i^{(k)}" is likewise Latin a (zoom
  p85a_ik), distinct from α_{ij} in 63).
- **ϰ** (PDF 86, § 95): the curly kappa written `\varkappa` (as ch4); ϱ is `\varrho`
  (§§ 82, 93, 94), ε `\varepsilon` (§ 82 Remark 3).
- **≠ and ≢**: the crossed "=" is `\neq`, the crossed "≡" `\not\equiv` (PDF 76, 79).
  "=" over "<" is `\leqq` (PDF 75, 76, 85), "=" over ">" `\geqq` (PDF 76), as ch4, ch10,
  ch11.
- **± read on a zoom** (PDF 72, § 80): "p = 5m ± 2" (a + with a bar beneath, zoom p72pm),
  as in the statement "5m ± 2".
- **Footnote exponent** (PDF 79, footnote 1): "ξ^{2(pn−1)}" in small type, with no visible
  raised n; read p^n (zoom p79fn).
- **Speck after dots** (PDF 85, § 95): "γ₂R² + ⋯: + γ_{m−1}R^{m−1}" shows a colon-like
  mark after the dots (zoom p85colon); read as `\cdots` alone (comment in the source).
- **Footnotes on "Theorem.N)"** (§§ 83, 84, 85): the mark is on the word "Theorem"; the
  theorems have no title, so each footnote is hung at the start of the statement (as ch4
  § 64).
- **Unlabelled italic statements** (§ 93, PDF 84: "Hence the totality of substitutions
  57) ..."; § 94, PDF 84: "Hence those substitutions 57) ..."): marked up as `theorem`
  (standing rule), so the build prints a heading the page does not.
- **§ 76 definition**: "is said *to represent the substitution* [display] *on the marks of
  the* GF[pⁿ]": the italic words are `em` on either side of the display.
- **Corollary of § 81** is set upright on the page; PreTeXt sets it italic.
- **Remark 1, 2, 3** (§ 82) are `remark`s with no title; PreTeXt gives its own numbers,
  the printed ones are in the Original comments. "Note. —" (§ 83) is a `note`.
- **Exercise attributions** "(Hermite)", "(Rogers.)", "(Moore.)" are the exercises'
  titles.
- **Table of § 90** (PDF 79-80): a bare `tabular` with no caption (as ch20); the rows of
  leader dots between the columns are left out; the column heads, printed again at the
  top of p. 64, are a second header row.
- **Detached coefficients** (§ 92, PDF 82): an `array` with a vertical rule; the page's
  horizontal rule spans only the coefficient columns, `\hline` spans the whole array.
  Rows of dots in determinants are `\cdots` cells.
- **Footnote 1 of PDF 81** sets "A: [X / Ψ_A(X)]" on a line of its own; a footnote holds
  no display, so it is inline `m`.
- **Hand tags a), b)** (Ex. 4): `\tag{a}`, `\tag{b}`, so the build shows "(a)", "(b)";
  references are `xref text="custom"` "a)", "b)".
- Display 62) is printed on two lines with the label on the first; the second line is an
  unnumbered `mrow`. 58)-60) and 61)-62) are each one `md`.
- Ordinals "1⁰.", "2⁰." are `1<degree/>.` (as ch4); "2^d", "4^th", "k^th", "(p^r−1)^st"
  are `^{\text{d}}`, `^{\text{th}}`, `^{\text{st}}`.
- Footnote titles: "Annals of Math.", "Annals of Mathematics", "Comptes Rendus",
  "Proc. Lond. Math. Soc.", "American Journal", "Annali di Scienze Mat. e Fisiche",
  "Journal de Math." (italic on the page) and "Disquisitiones Arithmeticae", "Formes
  imaginaires en Algèbre", "Algebra" (Weber; roman on the page) are all `pubtitle`.

## References out of the entry

- xref into ch4 (transcribed): § 62 (`ch4-art-62`), § 63 (`ch4-art-63`), § 72
  (`ch4-art-72`), § 75 (`ch4-art-75`), formulae 40), 41), 42) (`ch4-eq-40/41/42`).
- xref into ch15: § 214 (`ch15-art-214`, Ex. 4).
- XREF comments (targets not yet in the book): § 15 (ch1, `ch1-art-15`, PDF 71), § 7 note
  (ch1, `ch1-art-7`, PDF 72), § 31 corollary (ch3, `ch3-art-31`, PDF 74), § 37 (ch3,
  `ch3-art-37`, PDF 74), § 97 (ch6, `ch6-art-97`, PDF 85). When those entries exist these
  can become xrefs.

## Renumbered divisions

Articles §§ 76-96 are sections, `ch5-art-76` ... `ch5-art-96`; PreTeXt gives them its own
section numbers within the chapter, so every reference to them is an `xref` with
`text="custom"` and the printed "§ N". Other entries that cite §§ 76-96 should point to
these ids.

## Conventions to add

- None new beyond those ch4 proposed (`\varkappa`, `<degree/>`); this entry follows them.
- Exercise attributions in parentheses ("(Hermite)") as the exercise `title`.
