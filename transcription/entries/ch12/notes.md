# Notes: ch12, Second Part, Chapter VII. Linear homogeneous group in the GF[p^n], p > 2, defined by a quadratic invariant

Printed pages 156-197, PDF 172-213. §§ 166-198, formulae 142)-186).

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers, block classes), the conventions,
  `survey.yml`, and the finished ch10 as the model for this book's markup.
- Pass 1: OCR text of PDF 172-213 (`./scan pagetext`); manifest written.
- Pass 2: `source/entries/ch12.ptx`. The supplied close-ups are cropped (they show only
  part of the text block, as ch10's notes report), so every page was read from two zooms of
  the page image at 270-278 dpi (`zoom/pNNNa.png`, `pNNNb.png`), with 400-600 dpi zooms of
  doubtful places (`zoom/p175m`, `p177ge1-3`, `p177v`, `p181d`, `p182prod`, `p187o`,
  `p188g`, `p192m`, `p193v`, `p193fn`, `p199nu`, `p207s`, `p209l1`, `p209l2`, `p212t`,
  `p212s`, `p212q1`, `p212q2`, `p213i2`). Prose from the OCR checked against the zooms;
  all mathematics from the zooms.
- Pass 3: `./scan validate`: clean; every reference has its target.
- Displays counted page by page against the scan (PDF 172-212): 6, 8, 8, 7, 10, 6, 9, 7,
  7, 5, 7, 5, 9, 6, 9, 4, 7, 4, 5, 6, 4, 8, 4, 5, 4, 6, 4, 8, 11, 7, 5, 9, 10, 11, 8, 4,
  7, 6, 6, 6, 3: the file has the same. PDF 213 has none.
- The errata (p. 312, PDF 328) were not available to this job as a page of the entry; the
  survey lists errata for pp. 14-300, so a reviewer should check whether any concern
  pp. 156-197.

## Structure

- Each article § 166-§ 198 is a `section` with an empty title, `ch12-art-N`.
- Theorems (`ch12-thm-N`) for "N. Theorem. —" in §§ 167, 168, 172, 173, 174, 178, 180,
  182, 183, 184, 189, 190, 196, 197, 198, and the "Theorem. —" inside § 194. The unheaded
  italic statements after "We may therefore state the theorem:" (§ 169), "the theorem:"
  (§ 187) and "Applying § 163, we have the theorem:" (§ 188) are theorems too (standing
  rule). No "Proof" is printed: arguments are plain paragraphs.
- The statement of § 173 includes the generators and the exceptions 1°-3° (all italic on
  PDF 177).
- Formulae 142)-186) have `number="yes"` and ids `ch12-eq-N`; references are xrefs with
  the printed "N)" as custom text. Two-line formulae with one label (154, 155, 158, 160,
  162, 163, 164, 181, 182) are one `mrow` holding `aligned`/`cases`.
- The heading's footnote hangs on the first words of § 166.
- The italic subheading "The structure of the first and second orthogonal groups,
  §§ 181—198." (above § 181, PDF 185) is the first paragraph of § 181, in `em`.
- Footnote on "Theorem." of § 190 (PDF 199) hangs on the first words of the statement.

## Renumbered divisions

None beyond the book's general scheme (articles are untitled sections; the chapter
number is PreTeXt's).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 177 (p. 161), § 173, 3°: third line of V_{12m} is "ξ_m = − ξ_1 − ξ_2" with no prime
  on ξ_m (zoom p177v).
- PDF 182 (p. 166): "defined in § 181" ends a sentence with no period.
- PDF 183 (p. 167): "Hence, if n > 1, we can avoid the case α_1² = 1": unprimed α_1 after
  "four make α'_1² = 1".
- PDF 187 (p. 171), § 183: "O^{κ,σ}_{1,2} O^{κ,σ}_{2}" — the second subscript is "2" alone
  (zoom p187o); the pattern suggests 2,3.
- PDF 188 (p. 172), § 186: "G_{4,2} is a subgroup of index two", without the prime of
  G'_{4,2} used just above (zoom p188g). Likewise PDF 191 "the form taken by G_{4,2}".
- PDF 193 (p. 177), footnote 2): "solutions ... for which is an arbitrary square" — no
  symbol (s) between "which" and "is" (zoom p193fn).
- PDF 197 (p. 181), § 189: "Hence G_6 is holoedrically isomorphic with O_1(5, p^n)",
  where the group of the case is G.
- PDF 207 (p. 191), § 194: "By § 72, FO(m, p^n) has the order" (zoom p207s): the order
  formula is that of § 172. Written "§ 72" with an XREF comment.
- PDF 209 (p. 193), § 196: "The transposition (ξ_1η_1) serves to extend L_{2,2^n} to
  L_{2,2^n}" — no prime on the first (zoom p209l1); "the group L_{2,p^n} of the
  substitutions 183) satisfying 185)" — no prime (zoom p209l2).
- PDF 209: "αδ − βγ = κ^{-1}α²  AD − BC = κα^{-2}" with no comma between.
- PDF 206 (p. 190): "is then zero only when β ≠ 0. If β ≠ 0" (as printed).
- PDF 210 (p. 194), § 197: the substitutions "ξ_1 = α(ξ_1 − η_1), ξ_2 = ..." print the
  same letters on both sides, without primes.
- PDF 213 (p. 197): "Then S = I gives δᾱ = 1" — italic capital I, after "S = Q = 1"
  (zoom p213i2).
- PDF 212 (p. 196): the first term of Q is printed with one bar over "σα"
  (`\overline{\sigma\alpha}\delta`), zoom p212q1.

## Judgments for the reviewer

- Faint marks read at their sensible value, with a comment: PDF 175, a speck like a prime
  on the upper limit m of the sum in S (read m, zoom p175m); PDF 181, "δ² = a − bi" where
  specks make the minus look like ÷ (zoom p181d); PDF 201, a speck by the upper limit 5
  of the sum in "J²ξ_6² − Σ ξ_i²".
- PDF 183, the exponent 2 of α'_1 printed at the end of the line above its base: written
  α_1^{\prime 2}. PDF 184 and 205: exponents 2 set directly above primes (α'², α''²):
  written `\alpha^{\prime 2}`.
- PDF 190 "(106)" in "the substitutions T_κ (106)": left as printed with
  `<!-- XREF: formula 106) in ch9 -->`; it could also be a page reference (p. 106).
  A reviewer should settle which.
- ϰ written `\kappa` (as ch10). ν (Greek nu) for the not-square throughout; the
  typeface's ν is close to v, but the text names it as the not-square ν (PDF 174) and
  the subscript of O_ν on PDF 199 was confirmed (zoom p199nu).
- "1°." ordinals: `1<degree/>` (PreTeXt's degree element; validation warns on U+00B0).
- Tabular substitutions with column heads and a vertical rule are `array{r|ccc...}` with
  `\hline`; the printed rule spans only the coefficient columns.
- Two displays in the footnote to § 180 (PDF 183: O^{2,1}_{i,m} as a braced pair, and
  R_{123} = ...) are inline in the footnote, since an `fn` holds no display (comment in
  the source).
- Matrix "But [α 0; 0 α^{-1}], which is an O_{2,3}, transforms ..." (PDF 182) and the
  bracket matrices on PDF 183 are inline: the page sets them in the line of text.
- References to §§ in other entries are plain text with XREF comments: § 100, § 101,
  §§ 100 and 108 (ch6); § 114, § 115 (ch7); § 132 (ch9); § 144 (ch10); §§ 161-164 (ch11);
  §§ 64-67, § 73 (ch4); §§ 265-266 (ch18); § 204 (ch13).

## Conventions to add

- Italic run-in subheadings over a group of articles ("The structure of ..., §§ 181—198.")
  are a paragraph in `em` at the start of the first article they cover, with the § range
  as xrefs.
- Ordinal "1°." is `1<degree/>`.
- Dickson's tabular substitutions (column heads, rule) are `array` with `\hline`.
- An unheaded italic theorem introduced by "the theorem:" is a `theorem` (with an
  `Original: unnumbered theorem` comment).
