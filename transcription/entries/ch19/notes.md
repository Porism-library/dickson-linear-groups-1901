# Notes: ch19 (Second Part, Chapter XIV, §§ 283-286), printed pp. 303-307, PDF 319-323

## What was done

- Pass 1: manifest written (`manifest.md`) from the OCR text and the close-ups of PDF 319-323.
- Pass 2: `source/entries/ch19.ptx` written: chapter heading, §§ 283-286 as sections with
  empty titles (as in ch14-ch17), two theorems, five footnotes, ten displays. Prose from the
  OCR checked line by line against the close-ups. All mathematics read from the close-ups and
  from zooms at 300-600 dpi (zoom/ directory). The close-ups of PDF 322 are cut off at the
  right, so that page was read entirely from zooms (p322a-e).
- Pass 3: `./scan validate` is clean, and every reference has its target. (The first run
  warned about the Unicode degree sign in "1°", "2°"; these are now `<degree/>`.)

Entry boundaries: it begins at the "CHAPTER XIV." heading on PDF 319, below the Corollary of
§ 282 and its matrices (ch18), and ends after footnote 2) "Jordan, pp. 354—369." on PDF 323.
The heading of Chapter XV and its § 287 (ch20) start on the same page. Footnote 1) of PDF 319
(Dyck, Burnside) belongs to ch18. Footnote 3) of PDF 323 belongs to ch20.

Display count per page: PDF 320: 4, PDF 321: 3, PDF 322: 3 (PDF 319 and 323: none in this
entry). The file has the same number.

## Looks wrong in the original (kept as printed)

- PDF 322, § 285: "Hence they must permute the pairs R₁₁₁, R₂₁₁; R₁₂₁, R₂₂₁; **R₁₃₁, R₂₃₂**;
  R₁₄₁, R₂₄₁". Zoomed at 600 dpi (zoom/f1.png): the page prints R₂₃₂. The triangle of the
  notation is R₁R₁₃₁R₂₃₁, and the next sentence ("the elements R₁₁₁, R₁₂₁, R₂₃₁, R₁₄₁
  common to the two sets") requires R₂₃₁. Kept as printed, with a comment.

## Judgments for the reviewer

- PDF 319: footnote 2) on the chapter heading is hung on the first words of § 283 ("A
  general"), as ch17 does, since a title can hold no footnote. A comment records this.
- PDF 319: in footnote 2), "873--875" shows two short strokes. Read as a worn dash and set as
  `<mdash/>`, as the other page ranges are set (ch12, ch17 do the same). A comment records it.
- PDF 319, 320, 322, 323: the relation signs `≡` (5·27/3 ≡ 45; t ≡ 0, 1, 2 (mod 3) in the
  display and in the text after the trieders; T ≡ Π(...); 25920 ÷ 8·3⁴ ≡ 40) were each
  zoomed at 600 dpi (zoom/e1-e6) and show three bars. The `=` signs elsewhere (27·10·8·24 =
  51840, s = 1, 2, j = 2, 3, 4) show two bars.
- PDF 322: the product sign in "T ≡ Π(R_{s2t}R_{s4t})" is printed as a capital Π at text
  size, not a large operator. It is set as `\Pi`.
- Subscripts such as R_{s3 t±1} are printed with a small gap before the t-part. This is set
  as `R_{s3\,t\pm1}`. Subscripts with no visible gap (R_{2sj1}, R_{2s42}) are run together.
- PDF 323: the italic sentence "Hence the simple group O has subgroups of indices 27, 36, 40,
  45, 216." has no heading. Following the standing rule, it is a `theorem` (as ch17 did with
  such statements), and so it splits the printed paragraph in three.
- § 285's proof has no printed "Proof", so it is plain paragraphs after the theorem.
- The properties "1°." and "2°." of § 283 are paragraphs that begin with the ordinal (ids
  ch19-property-1, -2). They are not a list.
- Line-end hyphenations joined: "sub-stitutions" → substitutions, "there-fore" →
  therefore, "con-figuration" → configuration, "sub-group" (PDF 323) → subgroup (the entry
  prints "subgroup" mid-line throughout), "quotient-group" (PDF 323) keeps its hyphen,
  since it is printed hyphenated mid-line on the same page.
- The letter O (the abstract group, [O]) is an italic capital O, not a zero. The xi in
  "leave ξ₁ fixed" (PDF 323) is a Greek ξ.
- "Traité" is printed roman in the footnotes but is marked as `<pubtitle>` (a book title),
  as in ch12, ch15 and ch17. Crelle and Comptes Rendus are printed italic and are also
  `<pubtitle>`.

## Cross-references to other entries (XREF comments)

§ 272, § 273, § 274 (twice), § 275, §§ 270—274 → ch18; §§ 114, 118, 121 → ch7; §§ 133,
136 → ch9; § 189 → ch12. They are written as printed, with `<!-- XREF -->` comments, since
those entries' article ids are not settled here.

## Renumbered divisions

None. (The sections are §§ 283-286, with empty titles.)

## Conventions to add

- The ordinal degree sign of "1°.", "2°." (survey: "Ordinal enumerations use a degree
  sign") is written `1<degree/>`, not the Unicode °, which validation flags.

## Macros

None added.
