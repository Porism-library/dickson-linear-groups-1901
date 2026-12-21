# Notes: ch8, Second Part, Chapter III. A generalization of the Abelian linear group

Printed pages 110-115, PDF 126-131. File: `source/entries/ch8.ptx`.

## What was done

- Pass 1: read the six pages (OCR text from `./scan pagetext 126 131` alongside the page
  images); manifest in `manifest.md`. The close-ups of PDF 127-130 cut off part of the
  margins, so each page was also read from full-width zooms (`zoom/p127a`, `p127b`,
  `p128a`-`d`, `p129a`-`c`, `p130a`-`c`, `p131a`).
- Pass 2: the chapter from its heading (top of p. 110) to "...is therefore completely
  determined." (top of p. 115), stopping before the heading of Chapter IV (ch9). Prose
  comes from the OCR, checked line by line against the images. All mathematics comes from the zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- §§ 124-128: one `section` each, with an empty `title` (`ch8-art-124` ... `ch8-art-128`), as in ch6.
- The footnote on the chapter heading hangs on the first words of § 124, as in ch6
  (`ch8-fn-title`).
- Displays 87)-96): `number="yes"` with `xml:id` `ch8-eq-87` ... `ch8-eq-96`, the
  printed label in an `Original` comment, and every reference is `xref text="custom"` with
  the printed label "87)", following ch6. Display count per page: 6, 4, 7, 7, 7, 1
  (32 in all), and the file has 32.

## Judgments for the reviewer

- PDF 126-127, § 125: the italic statement "The inverse of the general substitution
  87) ... in the determinant [det]." has no heading. Under the standing rule it is a `theorem`
  (`ch8-thm-125`), and PreTeXt adds a heading the page does not print. The argument after it
  ("In fact, ...") is plain paragraphs, because no "Proof" is printed.
- PDF 129, end of § 126: the italic sentence "A substitution S belongs to the group
  G(m, q, p^n), q > 2, if and only if ..." has no heading either, and is a `theorem` (`ch8-thm-126`).
- PDF 127: "Note. —" is a `note` (`ch8-note-125`). The reference on PDF 130 to "the Note of § 125"
  is an `xref` to it (link text "Note") and an `xref` to `ch8-art-125` (link text "§ 125").
- PDF 127: "Chapter II" in § 126 links to ch7 (`xref ref="ch7" text="custom"`), since the
  book's chapter numbers restart in the Second Part.
- PDF 131: "(§ 103)" links to `ch6-art-103`.
- PDF 128: the sign printed as "=" set above "<" ("distinct integers ⪋ q", twice) is
  written `\leqq`, as ch10 and ch11 write it.
- PDF 126, footnote: the paper's title is set in quotation marks on the page, and is written as
  `articletitle`. *Quarterly Journal* is italic on the page (`pubtitle`). "Traité"
  is printed upright, but it is a book's title, so it is a `pubtitle` too, as ch6 has it.
- PDF 127: the constant in the Note is ρ, written `\varrho` as every other entry writes it
  (zoom `rho127`).
- PDF 130: the T in "where T and R" is worn and nearly looks like I (zoom `T130`). It is read
  as T, the substitution named on PDF 129. Kept as T, with a comment.
- PDF 127: the subscripts printed "r s−1" and "r s+1" in the determinant for the coefficient of x_kl
  are written `r\,s-1` and `r\,s+1`.
- Multi-line conditions in large parentheses (89), the displays on PDF 128 and 130) are
  `\left(\begin{array}{l}...\end{array}\right)`. Where a display prints its conditions on a
  second line (87), 90)), they are a second unnumbered `mrow`.
- The row of dots in each determinant is a row of `\cdot` cells. In the system R (PDF 129)
  the dotted middle line is a spaced row of `\cdot`.

## What looks wrong in the original (kept as printed)

- PDF 129 (p. 113), line 3: "say j ≠ j_2". The errata (p. 312, PDF 328) say "113, line 3, read
  j_1 for j". It is kept as printed, with a comment. Other entries handle errata the same way.
- The running head of PDF 130 (p. 114) reads "CHAPTER II." for III. Running heads are
  not transcribed.

## Unreadable

Nothing.

## Renumbered divisions

None. The articles are `section`s with empty titles, so PreTeXt prints its own
section numbers (8.1-8.5) where the page has §§ 124-128. That is the same handling as ch6,
and every reference is an `xref` with the printed "§ N" as its link text.

## Conventions to add

- "=" set above "<" is `\leqq` (already the practice in ch10 and ch11).
- A reference to a chapter of the Second Part by its printed number ("Chapter II") is an
  `xref` to the entry with `text="custom"` and the printed words.
