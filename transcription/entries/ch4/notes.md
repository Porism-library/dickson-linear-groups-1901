# Notes: ch4, Chapter IV, Miscellaneous properties of Galois fields

Printed pages 44-54, PDF 60-70. From the heading "CHAPTER IV." on p. 44 (below § 60 and
its two footnotes, which are ch3's) to the end of § 75, above "CHAPTER V." on p. 54.

## What was done

- Pass 1: read every page from the close-ups; the close-ups of the even pages (PDF 62,
  64, 66, 68, 70) and of PDF 67 are cropped to a margin strip, so those pages were read
  from `./scan zoom` images of the whole text block (p62a-c, p64a-c, p66a-c, p67a-c,
  p68a-c, p70a-c). Manifest in `manifest.md`.
- Pass 2: `source/entries/ch4.ptx`. Prose from the OCR checked against the images; all
  mathematics from the images. Articles §§ 61-75 are sections with empty titles
  (`ch4-art-61` ... `ch4-art-75`), as in ch2 and ch12. The three italic group headings
  ("Squares, not-squares, ...", "Number of solutions ...", "Additive-groups ...") are the
  first paragraph of the first article they cover, as ch12 does.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count per printed page, scan against file: p. 44: 2, 45: 9, 46: 9, 47: 8,
  48: 7, 49: 6, 50: 4, 51: 2, 52: 6, 53: 6, 54: 5. All agree.

## Counts

15 sections; 12 theorems (§§ 62, 63, 64, 65, 66, 67, 69, 70 unlabelled, 72, 74 "Newton's
identities", 75), 4 corollaries (§ 63, § 70 I and II, § 74); 8 numbered displays 36)-43)
(`ch4-eq-36` ... `ch4-eq-43`); 6 footnotes.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 63 (p. 47), § 65, 1°, second line of the total:
  `\mu(p^{n(m-1)} - p^{n(m-2)}]`, the ")" before "]" missing (zoom p63disp).
- PDF 63 (p. 47), § 65, 2°, last line: exponent "n(2m-1" with no closing parenthesis
  (zoom p63exp).
- PDF 64 (p. 48), § 66, first and second lines of the three cases:
  `\nu(p^{nm} - p^{n(m-1)}]`, the ")" before "]" missing (zooms p64l1, p64r1).
- PDF 64 (p. 48), § 67: "the number of square τ²" (singular; "squares" earlier in the
  sentence).
- PDF 65 (p. 49), § 68: "by letting th γ_i's" (zoom p65th).
- PDF 69 (p. 53), § 74: "to te right member" (zoom p69te).

## Judgments for the reviewer

- **ν and v** (PDF 61, 62): on the full-size photograph the letter of § 62, in
  `ϱ^v ≡ σ^{uv} (v = 1, ..., p^n − 1)`, "v is odd" and "uv is odd", is an italic v, round at
  the foot like the v of "even" in the theorem above it. The letter of § 63 ("some mark ν")
  and § 64 ("If ν = +1 or −1") is pointed: ν. (Until December 2026 § 62 was written with `\nu`.)
- **ϰ**: the curly kappa throughout §§ 64-67, 70 is written `\varkappa` (glyph shape).
  ϱ is `\varrho`, φ in § 64 is `\varphi`.
- **≡ vs =** read on zooms: PDF 60 display after "would require" begins with ≡ (zoom
  p60disp); PDF 62 `i^{p^n} ≡ −i` (worn, three bars, zoom p62ip); PDF 63 the last line
  of the 1° total begins with a worn three-bar sign, read ≡ (zoom p63eq); PDF 64 the
  middle case's sign is faint, read ≡ like the other two (zoom p64r2).
- **= over <** (PDF 61, § 63, "j ⪙ i < (p^n−1)/d", zoom p61leq): written `\leqq`, as
  ch10 and ch11 do for the same glyph.
- **Blotted prime** (PDF 67, § 70, "Every GF[p^{k'}] included within the GF[p^k]"): a blot
  covers where the prime stands (zoom p67kp); read k', since the next sentence says
  "k' is a divisor of k".
- **Subscript α_j** (PDF 63, § 65 "where every α_j"): zoomed, j (zoom p63alj).
- **Bar over BA** (PDF 69, § 73): one bar over both letters, as over AB (zoom p69bar):
  `\overline{BA}`.
- **Footnote on "Theorem.1)"** (PDF 62, § 64): the mark is on the word "Theorem"; the
  theorem has no title, so the footnote is hung at the start of the statement.
- **Unlabelled italic statement** (PDF 67, § 70, "The additive-group ... may be exhibited
  ..."), followed by "In proof,": marked up as `theorem` (standing rule), so the build
  prints a heading the page does not.
- **§ 71** states a result in upright type with no heading: kept as paragraphs, not a
  theorem.
- **Corollary I., Corollary II.** (PDF 67): `corollary` with titles "I" and "II".
  Their statements, and those of the corollaries of §§ 63 and 74, are set upright on the
  page; PreTeXt sets them in italic.
- **Newton's identities** (PDF 69, § 74): italic run-in heading with an italic statement:
  `theorem` titled "Newton's identities".
- Footnote titles: "Mathematical Papers" (printed roman) and "Math. Ann." (italic) are
  both `pubtitle`; "Bull. Amer. Math. Soc." (roman) `pubtitle`; Moore's paper title,
  printed in double quotes, is `articletitle`.
- Displays printed with labels on a middle line (40) on line 3 of 5, 41) on line 1 of 2,
  42) on line 2 of 4) carry `number="yes"` on that `mrow`. The rows of dots in 40), 42) and
  in the determinants of § 72 are `\cdots` runs.
- § 65's two-line result with "(if ϰ ≠ 0)" columns, and the 1°/2°/3° lines of § 67, are
  centred `mrow`s with spacing instead of the page's alignment (typographic).
- Ordinals "1°.", "2°." in prose are `1<degree/>.`; in displays `1^{\circ}.`.

## References out of the entry (XREF comments)

§ 16 (ch1, PDF 61), § 10 (ch1, PDF 65), § 23 (ch2, PDF 67), § 31 (ch3, PDF 62
corollary; PDF 69).

## Renumbered divisions

Articles §§ 61-75 are sections with empty titles, `ch4-art-61` ... `ch4-art-75`; PreTeXt
gives them its own section numbers within the chapter, so every reference to them is an
`xref` with `text="custom"` and the printed "§ N". Other entries already point to
"ch4, § 64" and "ch4, §§ 65-66" in XREF comments; the targets are `ch4-art-64`,
`ch4-art-65`, `ch4-art-66`.

## Conventions to add

- Curly kappa ϰ written `\varkappa` (ch10 has `\kappa`; check which glyph it prints).
- Ordinal degree sign in prose: `<degree/>` (validation warns on the Unicode °).
- "Corollary I." / "Corollary II.": `corollary` with title "I", "II".

## Unreadable

Nothing.
