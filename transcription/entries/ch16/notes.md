# Notes: ch16, Chapter XI, Operators and cyclic subgroups of the simple group LF(3, p^n)

Printed pp. 242–260, PDF 258–276, §§ 224–238, displays 235)–246).

## What was done

- Pass 1: read the OCR text (`./scan pagetext 258 276`) and every page image. The close-ups of the
  odd pages (259, 261, 263, 265, 267, 269, 271, 273, 275) cut off a strip at the left or right
  margin (and 274-1 was empty), so those pages were read again from `./scan zoom` bands of the whole
  width; the zooms are in `zoom/`. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch16.ptx`: 15 sections (`ch16-art-224` … `ch16-art-238`, empty
  titles, as in ch12 and ch14), 12 numbered displays, 13 theorem blocks for the italic statements,
  6 footnotes, 1 table. Prose from the OCR checked against the images; every formula is from the
  images.
- Pass 3: `./scan validate`: clean, and every reference has a target.
- Errata (p. 312, PDF 328) checked: no entry for pp. 242–260.

## References to other entries (written as printed, with XREF comments)

§ 108 (ch6, twice: PDF 258), § 102 (ch6: PDF 260, 270), § 63 Corollary (ch4: PDF 259),
§ 222, § 216, § 220, § 218 (ch15: PDF 258, 259, 261, 263, 270). References inside the entry
(§ 229, §§ 226—231, formulae 235)–246), the types a)–d)) are `xref`s.

## Renumbered divisions

None beyond the book's practice: articles are `section`s with empty titles (PreTeXt numbers them
within the chapter); the § number is in each `<!-- Original: § N -->` comment, and each § reference
inside the entry is an `xref` with the printed text.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 263 (p. 247), § 227: "The only distinct powers of S which have the same multipliers as S
  are S and S^{p^n}": the section is about T.
- PDF 265 (p. 249), § 229: "z' = αz + ρ'y + ρ''z": last term z where x is meant (zoom `p265z`).
- PDF 267 (p. 251) "the form 230)" and PDF 268 (p. 252) "The p^{2n} − 1 substitutions 230)":
  240) is meant. Left as plain text (not linked: the book's 230) is in ch14).
- PDF 262 (p. 246): "s ≡ N / (1/d (p^{2n}+p^n+1))" is printed with the slash form "1/d" in the
  denominator; kept.
- PDF 264 (p. 248): Z ≡ z + α'/(α−β) y + α''/(α−γ) x, but PDF 265 sets Z ≡ z + α''x/(β−γ); both
  as printed.
- PDF 270 (p. 254): "z' = c''z" (double prime) after "x' = ax + by, y' = a'x + b'y"; as printed.

## Faint or broken marks (kept at the sensible reading)

- PDF 258, § 224 line 1: the opening parenthesis of "LF(3, p^n)" is broken (looks like "\").
- PDF 260, line 1: "V'_1 W ≡ W'_1": the subscript of the second W' is a worn blot; read 1.
- PDF 261: a speck over the n in λ^{sp^n}; ignored.

## Judgments for the reviewer

1. **Italic statements as theorems.** The italic sentences listed in the manifest are `theorem`
   blocks (standing rule). Several are a single sentence inside a paragraph, so the paragraph is
   split around them. Where an italic sentence begins with upright words ("Also," PDF 269;
   "In particular," PDF 276) or ends with an upright clause ("all of whose substitutions are
   conjugate under G", PDF 268), the whole sentence is put in the theorem, so that no sentence
   is cut in two; a comment says so at each place.
2. **§ 225 theorem** spans two pages and two paragraphs (PDF 260–261); one theorem with two `p`.
3. **(i), (ii)** in § 229 are printed with an italic i; written `(<em>i</em>)` in prose and plain
   `(i)` in the display of the theorem. In § 235 the cases are upright "i)", "ii)", "(iii)" (as
   printed, including the inconsistent brackets) and are plain text.
4. **Displays set as a line of their own but beginning at the margin** (PDF 262 "t = p^{2n}−1, when
   …"; PDF 269 "1 + 1/3(…), for d = 3; …"; PDF 263 "{Aξ_1+…}, {A'ξ_1+…}" after "respectively";
   PDF 270 "(p^{2n}−1)(p^{2n}−p^n)" after "unity is") are displays. Fractions such as "1/d(p^{2n}+p^n+1)"
   that begin a line of running text (PDF 261, 264) are inline.
5. **Canonical forms A–E_2** (PDF 260): one display with an `mrow` per line, aligned after the label.
6. **Table of § 238** (PDF 275): a bare `tabular`, one column per word of the first row, with the
   ditto marks printed as „ (U+201E), as on the page; the rule above the total 20160 is a bottom
   border on the cell "1". A stray dash-like speck in the 315 row is ignored.
7. **ϰ** (open kappa, PDF 271–274) is written `\kappa`; **ϱ** is `\rho` (clarity rule). The letters
   are not in doubt.
8. **Footnote on the chapter heading** hangs on "By", the first word of § 224 (as ch12).
9. **Types a)–d)** of the § 235 theorem are an `ol` with `marker="a)"`; the references in § 237 are
   `xref`s to the items with the printed text.
10. "i. e." is written "i.<nbsp/>e." as printed with a space.

## Conventions to add

- "≧" printed as = over > (PDF 272, "k ≧ 3"): `\geqq` (companion of the `\leqq` of ch10, ch11, ch14).
- Ditto marks in tables: the character „ (U+201E), one per word repeated.
- Open kappa ϰ: `\kappa`; ϱ: `\rho`.

## Display count (by page, PDF)

258: 5; 259: 4; 260: 5; 261: 6; 262: 9; 263: 8; 264: 8; 265: 8; 266: 7; 267: 10; 268: 8; 269: 6;
270: 7; 271: 2; 272: 5; 273: 4; 274: 3 (one of them inside item c)); 275: 4 and the table; 276: 0.
