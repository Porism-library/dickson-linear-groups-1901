# Notes: ch20, Chapter XV, Summary of the known systems of simple groups

Printed pages 307–310, PDF 323–326. From the heading "CHAPTER XV." on p. 307 (below the end
of ch19, whose footnotes 1) and 2) on that page are not part of this entry) to the foot of
p. 310.

## What was done

- Pass 1: read the OCR of PDF 323–326 and every page on the close-ups and zooms. The close-ups
  of PDF 324 (a tiny fragment) and 325–326 (cut off at the left or right) were unusable in
  part, so each of those pages was read on full-width zooms (`zoom/p324a–c`, `p325a–b`,
  `p326a–b`), and the dense formulas on zooms at 300 dpi (`z324-*`, `z325-7920`,
  `z326-HO`). Manifest in `manifest.md`.
- Pass 2: `source/entries/ch20.ptx`. Four articles, §§ 287–290, as sections with empty
  titles (`ch20-art-287` … `ch20-art-290`), as in the other chapters. The theorem of § 289
  is a `theorem` (`ch20-thm-289`); the argument after it has no printed "Proof" and is plain
  paragraphs. No macros added.
- Pass 3: `./scan validate` is clean, every reference has its target.

Displays: p. 307 (PDF 323) 2, p. 308 (PDF 324) 10, p. 309 (PDF 325) 3; the file has the
same, all unnumbered (nothing in the chapter is numbered except the articles).

## Judgments for the reviewer

- **Table notes** (PDF 325, 326). PreTeXt allows no `fn` in a `tabular` and no `xml:id` on a
  `tn`. The three footnotes anchored in the tables (Cole, p. 309; Mathieu and Miller,
  p. 310) are `tn` table notes, lettered by PreTeXt below their table.
- **One footnote, three marks** (PDF 326). Footnote 2) of p. 310 (Miller) is marked after
  "Group on 22 letters" (first table), "Group on 23 letters" and "Group on 24 letters"
  (second table). The note hangs on the first mark; the other two are recorded in
  comments, since a `tn` can be neither repeated nor cited. A reader of the second table
  therefore sees no mark on those two rows.
- **Table layout** (PDF 325–326). The table of § 290 and the list of groups between one
  million and one billion are kept in their printed layout: four columns (order | group |
  order | group), read down the left half and then the right, one `tabular` for each
  printed page of the first table (p. 309, 12 + 13 rows; p. 310, 14 + 14 rows: 53 groups,
  as the text says) and one for the second list (13 + 12). Blank cells fill the shorter
  half. Vertical rules: thin after each order column, thick between the halves, as
  printed. Thousands are separated by a no-break space where the page sets a thin space
  ("51 888"); four-digit orders on p. 309 are printed without a space and kept so.
- **Theorem footnote** (PDF 325). Footnote 1) is printed on the run-in word "Theorem."; it
  hangs on the first word of the statement ("The"), as ch18 does.
- **Group-order displays** (PDF 323–324). Each "LF(m, pⁿ): …" line is one display with
  its label, as printed; the two-line ones (HO, FO(2m+1), FH) are two `mrow`s, broken
  where the page breaks them. "where m > 2." after FH(2m, 2ⁿ) belongs to FH (it is set
  between FH and SH).
- **Isomorphism block** (PDF 324): four lines, the page aligning the second column of the
  first two; written as four `mrow`s separated with `\quad`, not aligned.
- "By chapter XIII" (PDF 324) is an `xref` to `ch18` with the printed words as custom text
  (Chapter XIII of the Second Part).
- References to articles in other chapters are printed text with `<!-- XREF: chN, § k -->`
  (§§ 102, 108, 119, 122, 148, 178, 187–190, 194, 197–198, 198, 206, 207, 209, 238); the
  chapters were assigned from `survey.yml`'s article ranges. "§ 288" in §§ 289, 290 is an
  `xref` to `ch20-art-288`.
- The article ranges "187—190", "197—198" use `<mdash/>`, as ch18 does for printed long
  dashes in ranges.
- Faint marks, kept at their sensible reading: the n of the first "pⁿ > 3" in the
  conditions of A(2m, pⁿ) is worn (PDF 324); a speck before "The proof" (PDF 325) is not
  a mark of the text.

## Looks wrong in the original (kept as printed)

- PDF 325, § 290 table: "7 920 | Group on 9 letters²)". The simple group of order 7920 is
  Mathieu's group on 11 letters; the page prints "9", clearly, on a 300-dpi zoom. The
  errata (p. 312) do not mention it. Kept.

## Unreadable

Nothing.

## Renumbered divisions

None (§§ 287–290 are sections with empty titles; PreTeXt numbers them in the chapter).

## Conventions to add

- A footnote anchored in a `tabular` is a `tn` (as ch15 already does); a footnote mark
  printed on several cells of a table is a `tn` on the first and comments on the others.
