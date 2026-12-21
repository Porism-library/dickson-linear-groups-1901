# Notes: ch10, Second Part, Chapter V. The hyperorthogonal and related linear groups

Printed pages 126-144, PDF 142-160. §§ 139-152, formulae 115)-132).

## What was done

- Pass 1: read the OCR text of PDF 142-160 and every page at 246-270 dpi (two zooms per
  page). The supplied close-ups in `closeups/` were not used: they are offset (they show
  only the right-hand part of the text block, and 142-1 is a sliver), so each page was
  zoomed from the page image instead. Wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch10.ptx`: prose from the OCR checked against the zooms,
  every formula from the zooms, the doubtful places at 600 dpi (zoom/ p142b, p145c, p148c,
  p151c, p152c, p154c-e, p155c, p156c, p160c). The errata (p. 312, PDF 328) were read for
  pp. 126-144 (zoom/errata.png): two entries concern this chapter (pp. 132 and 139); both
  are recorded in comments and the text is kept as printed.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted page by page against the scan: 3, 7, 6, 9, 8, 6, 8, 8, 11, 12, 9, 7, 7,
  11, 10, 12, 8, 9, 9 (PDF 142-160): the file has the same.

## Structure

- Each article § 139-§ 152 is a `section` with an empty title (`ch10-art-N`), as in ch2.
- Theorems (§§ 140, 142, 144, 146, 149, 150, 151, 152), Lemma (§ 147), Corollary (§ 144),
  and the "Note." of § 147 (`note`). No "Proof" is printed; arguments are plain paragraphs.
  §§ 151 and 152 print "Theorem." without the dash (PDF 158, 160); recorded in comments.
- Formulae 115)-132) have `number="yes"` and ids `ch10-eq-N`; every reference is an xref
  with the printed label "N)" as custom text (ch2's practice).
- The footnote on the chapter heading (PDF 142) hangs on the first words of § 139.
- The theorem statement of § 146 includes the displays of T, O and W (all italic on PDF
  151), ending after W.

## Renumbered divisions

None beyond the book's general scheme (articles are untitled sections; the chapter number
is PreTeXt's).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 143 (p. 127): "j_1, j_2 . . ., j_s" with no comma after j_2.
- PDF 145 (p. 129): in the identity before 117), the second inner sum has lower limit
  "i = 1" though its summand is in j (zoom p145c).
- PDF 146 (p. 130): (λ_i/λ_j)^{(p^{2ns}-1)/(p^s+1)} after raising to the power
  (p^{2ns}-1)/(p^{2s}-1): the two denominators differ as printed.
- PDF 148 (p. 132), lines 28 and 33: the linear fractional forms have a separate fraction
  bar under each column; the errata ask for one long bar. Kept as printed (comment).
- PDF 151 (p. 135): S ≡ T_{1,α_11} T_{2,α_22} … T_{m,α_1m} S_1: second subscript α_22
  (zoom p151c), where the pattern suggests α_12.
- PDF 152 (p. 136): "S_2 O_{2,1}^{0,1} replaces ξ_2 by the function 2βξ_2 + …" (zoom p152c).
- PDF 154 (p. 138): "Unless α_1^{p^s+1} + α_13^{p^s+1} = 0": subscript 1, not 12 (zoom p154c).
- PDF 154 (p. 138): "If m_1 > 3, the terms in 128) must all be equal" (zoom p154e).
- PDF 155 (p. 139), line 8: ᾱ_11 exponent printed "ps+1" with the s on the line (zoom
  p155c); errata: "read ᾱ_11^{p^s+1} ≠ 1". Written p^s+1 (the reading the errata confirm,
  no change of meaning), with a comment.
- PDF 157 (p. 141): "S_1 T und T S_1" ("und" for "and").
- PDF 157 (p. 141): T_{1τ} T_{2τ^{-1}} written without the comma in the subscripts.
- PDF 160 (p. 144): ξ^{p^s+1} = x_i^2 + … with no subscript on ξ (zoom p160c).
- PDF 160 (p. 144): Ψ in the theorem, "the quadratic form ψ" (lower case) in the proof.

## Judgments for the reviewer

- Faint signs, kept at their sensible reading with a comment: PDF 148, sign between the
  two arrays of the last display, read "="; PDF 156, second sign of
  S' ≡ S^{-1}·T^{-1}ST ≡ S_1T, read "≡".
- The repeated label 120) on PDF 153 (D^{p^s+1} = 1, a restatement of 120)) is written
  `\tag*{120)}` in an unnumbered display, so the printed label shows; references to 120)
  point to the first occurrence (PDF 146).
- The invariant subgroup I (§§ 148-151) is printed sometimes italic, sometimes upright
  (e.g. "The group I will contain", PDF 157-160): written `<m>I</m>` throughout (one
  symbol, a font variation). On PDF 154 "I coincides with H" prints an italic H, kept as
  `H`; elsewhere the subgroup is the sans-serif 𝖧 (`\mathsf{H}`), as on PDF 157 ("belonging
  to 𝖧,").
- Sans-serif capitals 𝖠_{ji} (PDF 146), 𝖯_{m,p,s} (PDF 149-150), 𝖧_{m,p,s} (PDF 153 on):
  `\mathsf{A}`, `\mathsf{P}`, `\mathsf{H}`.
- ϰ (PDF 154-159) written `\kappa` (plain form, standing rule on clarity); ϱ `\varrho`;
  φ_r (PDF 146-147, curly phi, distinct from Φ_r) `\varphi`.
- Inequality "=" with a vertical stroke: `\neq`. "=" combined with ">" or "<" (PDF 143,
  144, 151, 153, 158): `\geqq` / `\leqq`, as ch2 did.
- Dickson's linear fractional notation (PDF 148): two fractions side by side in large
  parentheses, commas kept where printed.
- The "Setting / we have / Hence" words at the left of three displays (PDF 150) are set as
  words of the paragraph before each display.
- The 3×3 arrays on PDF 160 are printed in tall built-up parentheses: `pmatrix`.
- Ω_{m,p,s} ≡ Q_{m,p,s} 𝖯_{m,p,s} (PDF 149): a speck above the subscript of Q is not a multiplication dot (zoom p149d).
- Coefficients α (alpha) vs a: in § 152 (PDF 160) α_ij = a_ij + I c_ij, Latin a distinct
  from α on the same line; elsewhere every coefficient is α.

## References to other entries (plain text with XREF comments)

§ 97, § 109 (ch6); §§ 137—138, § 138, § 137 corollary II (ch9); § 65 (ch4); § 171 (ch12);
Ex. 4 of § 210 (ch13). "Chapter VII", "Chapters VII and VIII" are xrefs to ch12, ch13 with
the printed words.

## Conventions to add

- Sans-serif capitals of the original (𝖠, 𝖯, 𝖧) are `\mathsf{...}`.
- ϰ is written `\kappa`.
- A display that repeats an earlier formula's printed label gets `\tag*{N)}` in an
  unnumbered `md`; references go to the first occurrence.
- Substitution names before a display ("S:", "T_{i,τ}:") are written `S\colon` in the
  display.
- "=" combined with ">"/"<" in one glyph: `\geqq` / `\leqq` (ch2's choice, not yet in
  conventions.md).
