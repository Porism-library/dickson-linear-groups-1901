# Notes: ch7, "The Abelian linear group" (Second Part, Chapter II)

Printed pp. 89–109, PDF 105–125; §§ 110–123, displays 74)–86).

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers, block classes), the conventions,
  survey.yml and ch6 (for the book's established forms: empty-titled article sections,
  `Theorem. —` as `theorem`, `number="yes"` displays, footnotes, `\varrho`, `\leqq`).
- The close-ups for even pages show only a narrow strip of the page, so every page was read
  from two full-width `zoom`s (≈226 dpi), with 300–600 dpi zooms of every doubtful spot
  (all in `zoom/`). Prose from `pagetext`, checked against the zooms; mathematics from the
  zooms only.
- Transcribed the whole entry into `source/entries/ch7.ptx`, page comments at every printed
  page. `./scan validate`: clean, every reference has its target.
- Displays counted per page against the scan; all match (89–109: 4, 5, 4, 6, 10, 5, 7, 9, 8,
  6, 7, 5, 5, 5, 6, 4, 3, 7, 4, 5, 6).
- No macros added to `main.ptx`.

## Cross-references

Targets in other entries exist and are linked with `xref`: § 160 (ch11-art-160), § 100 and
its Corollary I (ch6-art-100, ch6-cor-100-1), § 103 (ch6-art-103), § 64 (ch4-art-64),
§ 264 (ch18-art-264), Ex. 8 end of Ch. VIII (ch13-ex-8). Other entries already point at
this one through XREF comments ("ch7, § 110/112/114/118/119/121/122", "display 76)"): the ids
they need are `ch7-art-N` and `ch7-eq-76`, which now exist.

## Renumbered divisions

The articles §§ 110–123 are sections with empty titles (as in ch6); PreTeXt numbers them
within the chapter, so the printed § number survives only in the `Original` comments and in
the link text of every `xref` ("§ 116"). ids: `ch7-art-110` … `ch7-art-123`.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 107, display 80): subscript of C printed "2l−1 2l" with no comma, where 79) has
  "2l−1, 2l" (zoom z107sub).
- PDF 109, product S₁: α'₁₂ and γ'₁ₘ carry primes, γ₁₂ and α₁ₘ do not (zoom z109s1).
- PDF 111, definition of σ: the first denominator is a Latin italic a₂₁, the second α₂₁
  (zoom z111sig, 600 dpi).
- PDF 111, last display: opens with "{" and closes with "]".
- PDF 113: "Then *I* contains the product" where J is meant (zoom z113M2).
- PDF 118: "transform it by T_m, α₁ₘ" and "T⁻¹_{m−1}, δ_{1 m−1}": the second subscript is set
  on the line (zoom z118T); likewise "R_{1,m}, −γ₁₁⁻¹" on PDF 124. Kept as printed;
  T_{m,α₁ₘ} etc. is meant.
- PDF 119, case a): "α_{im} = β_{im} = γ_{im} = δ_{im} (i = 2, …, m − 1)" with no "= 0"
  (zoom z119cond); the parallel line on PDF 123 has "= 0".
- PDF 123: "S'₁ affects only ξᵢ, ηᵢ" where the factor S' of S = S₁S' is meant (zoom z123S).
- PDF 124/125: the matrices of cases b) and c) are transcribed entry by entry as printed,
  including entries that look odd (e.g. −β₁₁ in the last row of Σ₂, PDF 124).

## Faint or broken marks (read at the sensible reading, with a comment)

- PDF 111: no comma visible between 1 and 2 in N⁻¹_{1 2,μ} (hidden under the superscript);
  written N_{1,2,μ}⁻¹ (zoom z111N2).
- PDF 111: "R_{3.2,…}" has a period for the comma; written with a comma (zoom z111T).
- PDF 113: first index of the middle L in "M₂ ≡ L_{2,1}·M₂⁻¹L_{?,1}M₂·L_{2,1}" is broken;
  read as 2 (zoom z113M2b).
- PDF 118: subscript of the last ξ in the Σ₁ line is worn; read as m (zoom z118Sig).
- PDF 119: second factor of "Σ₁ ≡ Σ'₁Σ''₁" has a worn double prime; read as Σ''₁ (zoom z119sig).

## Judgments for the reviewer

- Heading footnote 1) hung on the first word of § 110 (PDF 105), as ch6 does.
- The two italic group headings (PDF 116, 121) are set as an `em` first paragraph of § 120
  and § 122, as ch4 does; the footnote on "period two" (PDF 116) stays in that paragraph.
- The italic statement ending § 122 ("According as m is even or odd …", PDF 121), printed
  without a heading, is a `theorem` (standing rule).
- "Case a)." etc.: "Case" in `em`, as printed, followed by the upright letter.
- The coefficient tables of § 118 (PDF 116), § 121 (PDF 119) and § 123 (PDF 123) are `array`s
  with a rule under the column heads and left of the entries, as printed; the scheme of § 112
  (PDF 107) is an `array` with all its rules.
- Systems with a brace (75), 77), S⁻¹, S₂, S₃, 84) …) are `\left\{ aligned \right.`; the
  label of 75)–78) and the range "(i = 1, 2, …, m)" follow the brace on the same line.
- Matrices printed with large round brackets are `pmatrix`; the bracket beside the matrix
  on PDF 120 is `bmatrix`.
- "Traité" in footnotes is treated as a book title (`pubtitle`), as ch6 does, though it
  is printed roman on PDF 105 and 115.
- Display 76) and 78) put the range "(j, k = 1, …, m; j ≠ k)" after the right-hand
  brace-less block; the page sets it to the right of the two lines.

## Conventions to add

- "=" set over "<" (PDF 114, 119): `\leqq` (as ch6 already does).
- The open-tailed rho (PDF 107 ff.): `\varrho` (as ch6).
- Curly kappa ϰ (PDF 113): `\varkappa`.
- A long subscript of the form "m−1 m" (two indices without comma): written with a thin
  space, `\delta_{1\, m-1}`, `\alpha_{m-1\, m}`.
- Italic group headings above an article: first paragraph of that article, in `em`, with the
  printed § range as `xref`s (following ch4).

## Unsettled

Nothing unreadable; no question needs a person.
