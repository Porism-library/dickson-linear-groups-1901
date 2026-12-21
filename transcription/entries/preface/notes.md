# Notes: Preface (printed iii–iv, PDF 9–10)

## What was done
- Pass 1: read the OCR for PDF 9–10 and the page images, and wrote `manifest.md`. The close-up `010-1.png` was broken (a tiny fragment), and `010-2.png` was missing. Page 10 was read instead from three zooms of my own (`zoom/p10a.png`, `p10b.png`, `p10c.png`).
- Pass 2: wrote `source/entries/preface.ptx`. The prose comes from the OCR, checked line by line against the images. There are page comments for iii (PDF 9) and iv (PDF 10).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## OCR errors corrected (checked on the image)
- "Kérper" → Körper, "Schénemann" → Schönemann, "Algébre" → Algèbre (PDF 9–10).
- "fourn. de mathématiques" → Journ. de mathématiques (PDF 9).
- "pp.881—389" → pp. 381—389 (PDF 10, Dickson).
- "p”" → p^n (PDF 9).
- The OCR left out the comma in "Journ. de math., 1873"; the image prints it (PDF 10).

## Looks wrong in the original (kept as printed)
- PDF 10, line 16 of the page: "have all be generalized" (for "been"). The zoom confirms "be".

## Judgments for the reviewer
- PDF 9, line 1: there is a speck over the o of "Jordan". It is transcribed "Jordan", with a comment. It does not change the sense.
- PDF 9–10: the list of references is an unmarked `ul` inside a `p`; the original sets it with hanging indents.
- The author's line breaks are kept. Words split at the end of a line are joined: collineation, generalizations, corresponding, calculations. "function-theory" is printed with a hyphen in mid-line, so it keeps the hyphen.
- PDF 10: the line "Annals of Math., vol. 11, …; Chicago Univ. Record, …" belongs to Dickson's references, but it is printed flush left like a new entry. I kept it as a separate list item, with a comment.
- Titles:
  - Italic journal titles are `pubtitle`.
  - Book titles printed in upright type are also `pubtitle`, following the standing rule and the practice of other entries: *Algèbre supérieure*, *Traité des substitutions*, *Congress Mathematical Papers*, *Théorie des nombres et algèbre supérieure*.
  - "Sur la théorie des nombres" (printed in quotation marks) is `articletitle`.
  - In "Bulletin des sciences mathématiques de M. Férussac", only the italic part is the `pubtitle`. In "Chicago Univ. Record", only "Record" is italic, and only it is marked.
- Page ranges are printed with a long dash ("269—325"). They are `<mdash/>`, as in the other entries (ch3, ch18, ch19).
- "ab initio" is printed in upright type, so it is not `em`. "Chicago" in the signature is italic, so it is `em`.
- PDF 10: "Chapter XIV" is `<xref ref="ch19" text="custom">Chapter XIV</xref>`; the Second Part's chapter XIV is entry `ch19` in `survey.yml`.
- PDF 10: "m > 6" was read on the zoom as a plain greater-than sign.

## Renumbered divisions
None.

## Conventions to add
- Page ranges in references: `<mdash/>`, as printed (already the practice in ch3, ch18, ch19).
