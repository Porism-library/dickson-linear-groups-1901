# Notes: ch2 (Chapter II, printed pp. 14-19, PDF 30-35)

## What was done

- Pass 1: read the OCR text and the page images of PDF 30-35, and wrote `manifest.md`.
  The closeups `030-1.png`, `032-1.png` and `034-1.png` are broken (each is a tiny fragment),
  so PDF 30, 32 and 34 were read entirely from `./scan zoom` images at about 278 dpi
  (`zoom/p30a`, `p30b`, `p32a`-`p32c`, `p34a`-`p34e`). Every relation sign that could be
  mistaken for another was read at 600 dpi (`zoom/s*.png`).
- Pass 2: `source/entries/ch2.ptx`, from the chapter heading (PDF 30, below the end of
  ch1) to the end of Ex. 3 (PDF 35, just before "CHAPTER III."). Articles §§ 19-28 are
  `section`s with empty titles, then an `exercises` division (Ex. 1-3).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page, original vs file: PDF 30: 3/3; 31: 9/9; 32: 11/11; 33: 6/6;
  34: 6/6; 35: 5/5 (the three lines of decompositions are one `md`).

## Renumbered divisions

PreTeXt numbers the articles as sections of chapter 2. Each reference inside the entry is an
`xref` with the printed words as custom text.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 19 | 2.1 | ch2-art-19 |
| § 20 | 2.2 | ch2-art-20 |
| § 21 | 2.3 | ch2-art-21 |
| § 22 | 2.4 | ch2-art-22 |
| § 23 | 2.5 | ch2-art-23 |
| § 24 | 2.6 | ch2-art-24 |
| § 25 | 2.7 | ch2-art-25 |
| § 26 | 2.8 | ch2-art-26 |
| § 27 | 2.9 | ch2-art-27 |
| § 28 | 2.10 | ch2-art-28 |
| EXERCISES. | (exercises division) | ch2-exercises |
| Ex. 1-3 | exercises 2.11.1-3 (or as PreTeXt numbers them) | ch2-ex-1 ... ch2-ex-3 |

Equations 5)-9) have `number="yes"` (ids `ch2-eq-5` ... `ch2-eq-9`), so PreTeXt numbers them
in the chapter's own sequence; the printed label is in each `Original` comment, and in-entry
references use the printed label as custom text. Other entries citing "formula 7)" and so on
should point to these ids.

References to other entries (printed text plus `<!-- XREF -->`): § 7 (PDF 30), § 15 (PDF 32),
§ 13 (PDF 33), § 6 twice (PDF 34, 35). All of these are in ch1.

## Errata (p. 312, PDF 328): left as printed, needs a decision

The survey says both that the errata "should be applied by the transcribers of the chapters
concerned" and that the chapter title "is recorded as printed". I kept the printed text and
added a comment at each place. **A reviewer should decide** for the whole book whether
errata are applied.
- Heading (p. 14, line 12, PDF 30): the page prints GF[p^n]; the errata says to read GF[p^m].
- p. 17, line 31 (PDF 33): the page prints `y ≡ x^{p^{nm_1}} - 1`; the errata says to read
  `y = x^{p^{nm_1}-1}`, with the -1 in the exponent. The mathematics needs the errata's
  reading. A reader's pen mark on the scan touches the "-1".

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 30, § 21: "P[x]" with square brackets, where P(x) is used everywhere else.
- PDF 33, § 26: in `V_{m,p^n} = (xp^{nm} - x)/(xp^n - x)`, the p of both terms is on the
  line after x, not raised as x's exponent (600-dpi zoom `zoom/p33frac.png`). Transcribed
  `xp^{nm}`, `xp^n`. The sense is x^{p^{nm}}, x^{p^n}. **Reviewer: confirm that the
  as-printed reading is wanted.**
- PDF 34, § 27: "multiplied by the degree m of must equal" (a word is missing after "of").

## Judgments for the reviewer

- Signs printed with "=" **above** "<" or ">" (bars over the sign, not under): PDF 32
  (0 ≦ r), PDF 34 (k ≦ s_1; exponents ≧ 1; number ≧ 1), PDF 35 (both signs of Ex. 2).
  Written `\leqq`/`\geqq` (they mean ≤/≥). Glyphs are in `zoom/s32le`, `s34le`, `s34ge1`,
  `s34ge2`, `s35ex2`.
- PDF 31: "=" with a vertical stroke (X_j ≠ X_0) is `\neq`; "≡" with a vertical stroke
  (Π X_i ≢ 0) is `\not\equiv` (zooms `s31ne`, `s31neq`).
- Π: as the name of a term (Π_k, Π_0) it is `\Pi`. As the product sign (PDF 31; the
  fraction and the definition of Π_k on PDF 34; Π X_i on PDF 31) it is `\prod`. In
  "Π_k ≡ Π[...]" the page sets the second Π at letter size; `\prod` makes it display size.
- "mod" in brackets is `[\operatorname{mod} F(x)]`, and "(mod p)" / "(mod 2)" is `\pmod`.
- § 26 (PDF 33): the unheaded italic statement "An IQ[m_1, p^n] is a divisor of ..." is
  marked up as a `theorem` (standing rule), so PreTeXt adds a "Theorem" heading.
- The theorems of §§ 20-25 are printed "Theorem. —". They are `theorem`s whose argument
  follows as plain paragraphs, since no "Proof" is printed.
- Ex. 2 "Hint:" is a `hint` element, which PreTeXt prints as "Hint".
- Ex. 3's three decompositions are set flush left on the page. They are aligned at their
  left edge, not at ≡.
- The chapter title has a `shorttitle` "Proof of the existence of the GF[p^n], etc." (the
  running head's wording), because validation asks for one when a title contains `m`.
- "i. e.," (PDF 30) and "viz.," are kept as printed.
- Inline in § 27 (PDF 34), m/(q_1 q_2 … q_{s_1}) and m/q_j are set in the line as built-up
  fractions, not as a display. They are `<m>\dfrac...</m>`.

## Conventions to add

- `\leqq`/`\geqq` for the book's "=" over "<"/">" signs (whichever way the bars stand).
- `\neq` and `\not\equiv` for = and ≡ with a vertical stroke.
- `[\operatorname{mod} F(x)]` for the bracketed modulus. `\pmod{p}` for the parenthesised one.
- Articles as `section`s with `<title/>` and id `chN-art-K`. References to them as
  `<xref ref="chN-art-K" text="custom">§ K</xref>`.
- `\prod` for Π as a product sign, `\Pi` for Π as a name.

## Faint marks

- PDF 30: a speck above "GF[p^n]" in the heading, and a dot after the last display of § 21.
  These are noise, not transcribed.
- PDF 33: a speck on the "m" of "if m be prime". Read as m.
