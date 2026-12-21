# Notes: ch3 (Chapter III, Classification and determination of irreducible quantics)

Printed pp. 19-44, PDF 35-60. Transcribed into `source/entries/ch3.ptx`; manifest in
`manifest.md`. Validation of the whole book (`./scan validate`): clean, every reference has
its target.

## What was done

- Pass 1: read the OCR of PDF 35-60 and every page image. The close-ups of PDF 36, 38, 40,
  42, 46, 48, 50, 56, 58 were unusable (036-1 is a thin strip) and the others cut the right
  margin, so every page was read from `./scan zoom` images of three bands each (about 256
  dpi), with 450-600 dpi zooms of every doubtful glyph, sign, and exponent (in
  `zoom/`).
- Pass 2: prose read from the page images against the OCR; all mathematics from the
  images. Structure follows ch2 (and ch15 for the italic group headings): each article a
  `section` with `<title/>`, theorem-like blocks for "Theorem. —", "Corollary. —",
  "Definition. —", "Note. —", "Example(s). —" and for every unheaded italic statement;
  numbered displays 10)-35) with `number="yes"`; 23₁) hand-labelled.
- Displays counted on every page against the file: they agree (PDF 36: 8, 37: 8, 38: 6,
  39: 4, 40: 7, 41: 6, 42: 9, 43: 10, 44: 10, 45: 11, 46: 11, 47: 6, 48: 6, 49: 10, 50: 8,
  51: 4, 52: 7, 53: 14, 54: 10, 55: 13, 56: 14, 57: 9, 58: 7, 59: 5, 60: 1 + the table).
- Pass 3: `./scan validate` clean.

## Renumbered divisions

PreTeXt numbers the articles as sections of chapter 3. Each reference to an article inside
the entry is an `xref` with the printed words ("§ 31", "§§ 34—38") as custom text.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 29 | 3.1 | ch3-art-29 |
| § 30 | 3.2 | ch3-art-30 |
| § 31 | 3.3 | ch3-art-31 |
| § 32 | 3.4 | ch3-art-32 |
| § 33 | 3.5 | ch3-art-33 |
| § 34 | 3.6 | ch3-art-34 |
| § 35 | 3.7 | ch3-art-35 |
| § 36 | 3.8 | ch3-art-36 |
| § 37 | 3.9 | ch3-art-37 |
| § 38 | 3.10 | ch3-art-38 |
| § 39 | 3.11 | ch3-art-39 |
| § 40 | 3.12 | ch3-art-40 |
| § 41 | 3.13 | ch3-art-41 |
| § 42 | 3.14 | ch3-art-42 |
| § 43 | 3.15 | ch3-art-43 |
| § 44 | 3.16 | ch3-art-44 |
| § 45 | 3.17 | ch3-art-45 |
| § 46 | 3.18 | ch3-art-46 |
| § 47 | 3.19 | ch3-art-47 |
| § 48 | 3.20 | ch3-art-48 |
| § 49 | 3.21 | ch3-art-49 |
| § 50 | 3.22 | ch3-art-50 |
| § 51 | 3.23 | ch3-art-51 |
| § 52 | 3.24 | ch3-art-52 |
| § 53 | 3.25 | ch3-art-53 |
| § 54 | 3.26 | ch3-art-54 |
| § 55 | 3.27 | ch3-art-55 |
| § 56 | 3.28 | ch3-art-56 |
| § 57 | 3.29 | ch3-art-57 |
| § 58 | 3.30 | ch3-art-58 |
| § 59 (Exercises on Chapter III) | 3.31 | ch3-art-59 |
| § 60 | 3.32 | ch3-art-60 |

Exercises: Ex. 1-12 of § 59 are `ch3-ex-1` ... `ch3-ex-12`. Formula 23₁) is `ch3-eq-23-1`.

References out of the entry, written as printed with `<!-- XREF -->`: § 6, 7 (Note), 14 (ch1);
§§ 22-26 (ch2); § 82 (ch5, in the footnote of p. 27).

## Looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 36 (p. 20), § 30, denominator of the fraction: "q^i" with the i raised. The errata
  (p. 312) read "Page 20, line 21, read q_i for qi." Kept as printed, with a comment
  quoting the erratum (as ch2 does for its errata).
- PDF 37 (p. 21), § 32: "all belong te the same exponent" ("te" for "to").
- PDF 39 (p. 23), formula 12): no "+" between the last "⋯" and (p^{nm} − 1)^{q−1}.
- PDF 43 (p. 27), § 37: "u^{p^n} − 1/u_j^{p^n}", the first u without the subscript j.
- PDF 43 (p. 27), § 38: the product "∏ (x⁴ − ξ_j 5^l x² − 5^{2l} (mod 7)" has no closing
  parenthesis; in the three decompositions that follow, line 1 has "≡", lines 2 and 3 "=".
- PDF 46 (p. 30), § 43: "QF[p^n]" for GF[p^n]; also "if σ be suitable chosen".
- PDF 48 (p. 32), § 46: the IQ[p², pⁿ] is written F(x^p − x), with x^p − x inside, where
  the theorem of § 45 has x^{p^n} − x.
- PDF 50 (p. 34), § 49: "x + x^p + x^{p²} + — ⋯ — + x^{p^{nm−1}} ≠ 0": the rules on each
  side of the dots are printed as minus signs; transcribed "+ - \cdots - +".
- PDF 50 (p. 34), § 49: "X_m by X_0" (the indices run 0 to m − 1).
- PDF 51 (p. 35), § 50: "φ¹(X)", "m¹ ≧ 1", "(pⁿ)^{m¹}", "m¹ = m₁" print a superscript 1
  (clearly a 1, not a prime); kept as \varphi^1, m^1.
- PDF 52 (p. 36), formula 29): the denominator has "∏(x^{(p^{nm}−1)/q_j} − 1)" with q_j,
  where § 30 has q_i.
- PDF 54 (p. 38), § 54: "the product … gives ρ^{16} + ρ^{12} − ρ⁴ + 1", while the next
  display begins "ρ^{16} − ρ^{12} + ρ⁴ + 1".
- PDF 55 (p. 39), formula 32): the terms are in the order "x³ + x + x² + 1".
- PDF 59 (p. 43), Ex. 9: the base of the exponent is an italic i, not x.
- PDF 60 (p. 44), Ex. 12: "GH[p^{nm}]" for GF[p^{nm}].

## Judgments for the reviewer

- **Relation signs.** "=" printed above "<" or ">" is \leqq / \geqq (ch2's choice): PDF 36
  (0 ≦ r), 38 (≦ m; 0 ≦ r), 39 (≧ in the third-factor display; k ≧ 2; k ≧ 3), 40 (i ≧ 2,
  j ≧ 2: the bars of the second are faint but present at 600 dpi), 41 (l ≧ 2; j ≦ i twice),
  42 (i ≧ 2), 51 (m¹ ≧ 1). "=" or "≡" crossed by a vertical stroke is \neq / \not\equiv
  (PDF 45, 47, 48, 50, 56, 57). Faint signs read at their sensible value, with a comment:
  PDF 36 (10): ≡, faint); PDF 48 (F(ξ) ≡); PDF 52 (last ≡ of "F_t ≡ … ≡ ⋯"); PDF 54
  (x⁸ + 1 ≡ ∏); PDF 56 (x⁷ ≡ 1, read ≡); PDF 58 (product of roots "=", faint).
- **Latin v against Greek ν.** Settled on 600-dpi zooms by the shape (round bottom with a
  curl = v; pointed, no curl = ν): Greek ν in §§ 34-36 (PDF 38-41), in ν_j (PDF 44), in
  X₁ − ν and the footnote "ν = 0" (PDF 45), in § 48 (PDF 49-50) and Ex. 5, Ex. 9 (PDF 59).
  Latin v in § 37 ("v = 2^{i−1}λ", x^v, PDF 42) and in § 39 ("i = 1, 2, …, v", u + v, PDF 44).
- **Rho.** The curled ρ is written \varrho throughout (§§ 35-37, 54-56, Ex. 1).
- **Product signs.** The italic capital Π used as a product sign without limits (PDF 36,
  46, 52, 54, 60) is written \prod, as ch2 does.
- **Damaged glyphs** read at their sensible value with a comment: PDF 41, the i of
  2^{i(l−1)} blotted; PDF 57, the 4 of x⁴ in ρ³ with a broken crossbar; PDF 56, the last
  exponent 124 (the 4 thin).
- **PDF 42, upper limit of the sum in E(ξ)**: printed "2^{i−2}" with "−1" set lower, on the
  line of the 2; read 2^{i−2} − 1.
- **PDF 60, footnote 1**: "x³ + x + 2 is divisible by x − 5 mod 11"; the exponent could be
  read 3 or 8 (both make x − 5 a factor mod 11); its shape (flat top) is a 3.
- **Unheaded italic statements** are `theorem`s (standing rule): PDF 36 (two), 39-40 (§ 35),
  42 (§ 37), 45 (§ 40, after "the theorem:"), 48 (§ 45), 57 (§ 57, whose statement begins
  with display 34)). In § 35 (PDF 40) and § 43 (PDF 47) the italic phrases inside running
  prose ("we obtain by this theorem every binomial …", "the roots of every IQ[p, pⁿ] of
  class μ …") are `em`, not blocks.
- **Group headings** (§§ 34-38, 39-46, 47-49, 50-58) are the first paragraph of the first
  article they cover, as ch15 does. The footnote on "classification" (PDF 44) stays in that
  paragraph.
- **Footnote on a heading**: "Theorem.¹)" of § 48 (PDF 49): hung on the first word of the
  statement ("An").
- **§ 59** keeps its printed title "Exercises on Chapter III" (the article number 59 is in
  the `Original` comment); the exercises are `exercise` blocks in that section, with the
  attributions (Moore), (Pellet), (Schönemann), (Mathieu) as titles.
- **§ 60 table**: set as a bare `tabular` (label column "Modulo p:", continuation lines with
  an empty label cell) so that footnote 2) on "Modulo 7" can stay where it is printed, as a
  table note (`tn`), following ch15. A reviewer may prefer an `md` with the footnote moved.
- **23₁)** is hand-labelled `\tag*{$23_1$)}`, cited as `<m>23_1</m>)`; check that the
  subscript renders in the tag in both outputs.
- **Pubtitles.** Book and journal titles in the footnotes are `pubtitle`, including
  "Algèbre" (p. 28) and "Calculus of Finite Differences" (p. 31), which the page sets in
  roman; "Cours d'Algèbre Supérieure" is roman on p. 26-27 and italic on p. 32 and p. 44.
- **Faint marks not changing the sense**: a speck under "=" in "x^f − 1 = 0" (PDF 37); a
  stray mark after "we have the" (PDF 60). Ignored.

## Conventions to add

- The italic capital Π printed as a product sign is written `\prod` (ch2 already does so).
- Latin v and Greek ν are told apart by the curl at the top right of v (PDF 42 against
  PDF 41).
