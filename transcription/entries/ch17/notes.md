# Notes: ch17 — Chapter XII. Subgroups of the linear fractional group LF(2, p^n)

PDF 276–303, printed pages 260–287, §§ 239–263.

## What was done

- Pass 1: read the OCR text for PDF 276–293, then surveyed every page with page-width zooms
  (three per page, `zoom/pNNNa|b|c.png`; the supplied close-ups were cut at the right edge
  in the viewer, so I used zooms instead). Manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/ch17.ptx`, from the § 239 heading
  (after the last lines of ch16 on PDF 276) to the end of § 263 (before "CHAPTER XIII." on
  PDF 303). I read the prose from the zooms, checked it against the OCR, and took all the
  mathematics from the zooms. I made narrow zooms (`zoom/v*.png`) for every look-alike
  sign or doubtful glyph listed below.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, checked page by page against the scan: 276: 2; 277: 4; 278: 4; 279: 4;
  280: 5; 281: 3; 282: 7; 283: 0; 284: 1; 285: 3; 286: 4; 287: 0; 288: 2; 289: 4; 290: 4;
  291: 5; 292: 4; 293: 8; 294: 2; 295: 1; 296: 4; 297: 7; 298: 2; 299: 5; 300: 5; 301: 4;
  302: 2; 303: 0 (the displays on 303 belong to ch18). A display of several lines counts
  once. Displays that sit inside an italic enunciation are inside the `theorem`.

## Structure decisions (reviewer, please check)

- Articles are `section`s `ch17-art-NNN`. Where an article opens with an italic run-in
  heading (§§ 241, 242, 243, 245, 246, 249, 250, 251, 256, 257, 258, 259), I used that
  heading as the section `title`, with a comment. The others have `<title/>`. I found no
  earlier entry with titled articles to follow.
- Each italic enunciation without a heading is a `theorem` (standing rule), with an
  `Original: unnumbered statement in italics` comment. Where the opening words are upright
  ("Hence," § 246, PDF 283; "By § 255," § 258, PDF 299), they are kept inside the statement
  and the comment says so, as ch16 did. The italic statement that the text introduces as
  "The following lemma" (§ 251, PDF 290) is a `lemma`. Where no "Proof" is printed, the
  argument after a statement is plain paragraphs.
- The footnote on the chapter heading (PDF 276) hangs on the first word of § 239, as in ch16.
- § 260 (summary) and the two cases in § 261 are `ul marker=""` lists, because the page
  sets them as unbulleted hanging lines.
- Case labels [A], [B] (PDF 290) are `\tag*{[A]}` rows with ids, and the later "case [A]"
  and "case [B]" are xrefs to them. Labels (f = 1), (f = 3) (PDF 293) are `\tag*`.
- Displays 249) (PDF 282), 256)/257) (PDF 296) and 260) (PDF 299) are multi-line. 249) has
  one label for two lines, so it is a single `mrow` holding an `array`. 256) and 257) are
  two numbered rows. 260) is the second row of a display whose first row is unlabelled.
- The cross-page theorem in § 246 (PDF 283–284) carries its page comment inside the
  statement.

## Renumbered divisions

None. The articles keep their § numbers in `Original` comments and in the ids. PreTeXt
numbers them 17.x, as in the other entries.

## Conventions to add

- The relation signs printed as two bars over "<" (or over ">") (PDF 285, 290, 293, 296,
  297, 302) are written `\leqq` / `\geqq`. The survey describes the glyph as "⪋/⪌, < over
  =", but the 600-dpi zoom `v290leq` shows "=" over "<" (Unicode ⪙). I chose \leqq as the
  standard two-bar ≤. A book-wide choice is needed.
- The curly kappa (ϰ) used for the elements κ (PDF 277, 279, 285–291, 300) is `\kappa`.
  Its shape is the ϰ form throughout, never a Latin x.
- The printed ϱ is `\rho` (clarity rule).
- The fractional-substitution symbol (two rows separated by a rule, in large parentheses)
  is written `\left(\frac{\alpha,\ \beta}{\gamma,\ \delta}\right)`.
- Dickson's alternatives "(2; 1)", "(2, 1; 1)" are written `(2;\, 1)`, `(2, 1; 1)`.
  Subscripts of the form s(s−1)/(2;1) are written `G_{\frac{s(s-1)}{2;\, 1}}`.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 276, footnote 2): "Sweedish Acad." is printed so.
- PDF 285 (§ 247): there is no comma between the second and third relations of the first
  display line. A period closes the display "(V_3V_2)^3 = I." although the sentence runs on
  ("of the tetrahedral group, ...").
- PDF 285 (§ 248): "Now the G_24^(4) is of the octahedral type": no final period.
- PDF 277 (§ 240): "(α+δ)² = 4": no final period (zoom v277end).
- PDF 288 (§ 251): "over the an additive-group".
- PDF 289 (§ 251): "V_{η,λ}V_j is of period p": no period before "Hence".
- PDF 290 (§ 251): "e = (2,1;1)(p^k−1)": no period before "Finally".
- PDF 291 (§ 252): "δ_j/γ_j = λ^j", with the j raised (zoom v291lj). λ_j is meant.
- PDF 293 (§ 253): "α_j/η_j = η²λ/(1−η²)" (zoom v293eta). α_j/γ_j is meant.
- PDF 294 (§ 253): "takes p^n distinct values" (zoom v294pn). p^k is expected.
- PDF 294 (§ 253): "follows from § 259": no period.
- PDF 295 (§ 255): the second matrix has "−β²ϱ" (zoom v295rho). −β²σ is meant.
- PDF 296 (§ 255): "by the p^n marks of the multiplier GF[p^k]": p^k is expected. This one
  was read on the 250-dpi strip only.
- PDF 297 (§ 256): "The case f_1 = 2, f_1 = 1" (zoom v297f). f_2 = 1 is meant.

## Faint marks (sensible reading kept, with a comment)

- PDF 302 (§ 262): in "G_{M(2^2)} ≡ G_60", the exponent of the inner 2 is worn (zoom
  v302m). I read it as 2, because G_M(4) is the G_60.
- PDF 287: "G_{d_-}" (zoom v287d1). The minus is a subscript to d. It is the d_- of the
  § 260 summary (PDF 302), not a stray dash.

## Points for a reviewer

- The section titles taken from the italic run-in heads (see above).
- Upright book and journal titles in footnotes are marked `<pubtitle>` too (PDF 276:
  "Mathematical Papers Chicago Congress of 1893", "Sweedish Acad.", "Modulfunctionen";
  PDF 303: "The Theory of Groups"). The italic ones ("Math. Ann.", "Proc. Lond. Math. Soc.")
  are pubtitles anyway.
- "à fortiori" (PDF 287) is printed with the grave accent and upright.
- References to articles in chapters not yet transcribed are printed text with XREF
  comments: § 108 (ch6), § 15 (ch1), § 31 (ch3), §§ 62, 69, 70, 71, 73 (ch4), §§ 265, 267,
  280 (ch18). §§ 142 and 144 (PDF 280) are real xrefs to `ch10-art-142` and `ch10-art-144`,
  which already exist.
