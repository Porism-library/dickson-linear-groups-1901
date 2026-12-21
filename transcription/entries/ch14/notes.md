# Notes: ch14, Chapter IX (printed pp. 218–221, PDF 234–237)

## What was done
- Read the skill (SKILL.md, scans, pitfalls, identifiers) and transcription/conventions.md; followed the
  style of the transcribed ch11/ch12 (articles as `section` with `<title/>`, `ch14-art-N`, equations
  `ch14-eq-N` with `number="yes"`, equation references as `xref text="custom"` with the printed label "216)").
- Prose from `./scan pagetext 234 237`, checked line by line against full-width zooms (the close-ups crop the
  margins); all mathematics read from the zooms, doubtful places at 300–600 dpi.
- Wrote source/entries/ch14.ptx from the chapter heading on PDF 234 to just before the Chapter X heading on
  PDF 237. Footnote 3) on PDF 237 belongs to Chapter X and is left out.
- `./scan validate`: clean; every reference has its target.
- Display count per page matches the original: PDF 234: 4; PDF 235: 9 (216–224, each line); PDF 236: 10;
  PDF 237: 2.

## Looks wrong in the original (kept as printed)
- PDF 236, § 212: "by L₁₁x₁, μ₁₁y₁, n₁₁z₁. respectively" — the page prints a period after n₁₁z₁ (zoomed,
  zoom/zresp.png). Kept, with a comment.
- PDF 237, § 213: "the quotient-group {L}/R" — the page clearly prints L (zoom/zL2.png), though the group
  meant is that of the substitutions B. Kept, with a comment.
- PDF 235: "similar identities 225) and 226)" are named but never displayed; 225) is cited again on PDF 236.
  They stay plain text (no target); a comment marks it.
- PDF 236: display 230) ends with a period before "together with ..." in the theorem statement. Kept.

## Judgments for the reviewer
- PDF 235: the "=" over "<" sign in "any fixed integer ≦ r" written `\leqq`, as ch10/ch11 did.
- PDF 235, 236: the old not-equal sign (= with vertical stroke) in "k ≠ j", "t ≠ j, k", "L₁₁ ≠ 0", etc. is `\neq`.
- PDF 235, 236: ν (Greek nu) in ν_ij and in the text "N, ν, n": the glyph is the same in both places and
  matches the ν of the displays; read as Greek throughout.
- PDF 237, footnote 1): "t₁! t₂! … t_r!" — the last subscript is a small worn glyph (zoom/ztr2.png) that looks
  like r with a broken stroke; read as r. Does not change the sense.
- PDF 235, 220): the right side is printed as "1 over 0" with "(if j = k = t)" / "(unless j = k = t)," beside
  it, without a brace; written as a `matrix` of 1, 0 and an `array` of the two conditions.
- Displays 215)–220) are one `md` (the conditions run continuously from p. 218 to p. 219, with a page comment
  between mrows 215 and 216).
- Theorem and corollary of § 212 are run-in "Theorem. —" / "Corollary. —", marked up as `theorem` and
  `corollary`; the argument after the theorem has no printed "Proof", so it is plain paragraphs.
- Chapter title holds `<m>q \gt 2</m>`; shorttitle from the running head of p. 219, "q &gt; 2" in plain text
  (conventions: no `<m>` in shorttitle).
- Footnote page ranges "200—208", "203—204" written with `<mdash/>` as ch11 does.
- "§ 195" (PDF 237) points into ch12; written as printed with `<!-- XREF: ch12, § 195 (ch12-art-195) -->`
  per rule 4.

## Renumbered divisions
None (articles §§ 211–213 are untitled sections; PreTeXt's section numbers differ from the printed § numbers,
as in the other chapters).

## Conventions to add
None new; reused \leqq and \neq as in ch10/ch11.
