# Notes: ch9, Chapter IV (Second Part), The hyperabelian group

Printed pp. 115-126, PDF 131-142, §§ 129-138, displays 97)-114).

## What was done

- Pass 1: read the OCR (`./scan pagetext 131 142`) and every page. The supplied close-ups
  of PDF 132, 133 and 134 are cropped at the edges (they show only part of the text
  width), so every page from 132 on was read from full-width zooms of my own
  (`zoom/p132a-c`, `p133a-b`, ... `p142a`), with 600-900 dpi zooms where a glyph was in doubt.
  Manifest in `manifest.md`.
- Pass 2: `source/entries/ch9.ptx`. Each article is a `section` with an empty title (as in
  ch8); page comments at every printed page; displays numbered 97)-114) with
  `number="yes"` and `Original` comments; statements set as theorems or corollaries.
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count, page by page (printed = file): 131: 5, 132: 8, 133: 9, 134: 9, 135: 6,
  136: 6, 137: 4, 138: 8, 139: 8, 140: 3, 141: 3, 142: 4.

## References to other entries (written as printed, with an XREF comment)

- § 99 (PDF 140) → ch6-art-99.
- § 119 (PDF 136) → ch7-art-119.
- §§ 145, 148 (PDF 136) → ch10-art-145, ch10-art-148. § 138 in the same parenthesis is an
  `xref` to ch9-art-138 with the link text "§§ 138".

## Renumbered divisions

None. (Articles are sections with empty titles. PreTeXt numbers them 9.1-9.10 rather than
§ 129-138; the `Original` comments keep the printed numbers, the same choice ch8 made.)

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 135, display 104): the range reads "(i, j = 1, ..., 2m; i ≦ j)", though the relation
  is in j and k (compare 98)). Kept.
- PDF 137, top line: "subgroup of HA(2m, pⁿ)" where HA(2m, p²ⁿ) is used everywhere else
  (zoom `p137ha`). Kept.
- PDF 140, theorem of § 134: "H(4, pⁿ) contains exactly N ..." where the rest of the
  theorem has H(4, p²ⁿ) (zoom `p140thm`). Kept.
- PDF 141, theorem of § 135: "in the GF]pⁿ]" with the first bracket reversed (zoom
  `p141br`). Kept as `GF]p^n]`.
- None of these appear in the errata as summarized in survey.yml; the reviewer may wish to
  check the errata page (PDF 328) for pp. 115-126.

## Judgments for the reviewer

- **= set above < / >** (PDF 132 in 98) and 99), PDF 135 in 104), PDF 136, PDF 140 "pⁿ ⋝ 2"):
  written `\leqq` and `\geqq`, following ch8's choice for the same glyph (zooms `p132rel`,
  `p140geq`). The page's glyph has the bar(s) above the angle, the reverse of ≦/≧.
- **Faint signs read as ≡**: PDF 138, end of the first line of the corollary's display, and
  PDF 140, "N ≡ ½(...)". Both are faint; at 900 dpi three bars show (zooms `p138sign`,
  `p140N`). Written `\equiv`.
- **ν, not v**: PDF 134 ("α₂₂ = να₁₁, ν being") and PDF 137 ("V_ν V_{β²}, ν being") have the same
  glyph, set with λ, μ, ρ, σ; read as Greek ν (zooms `p134nu`, `p137nu2`).
- **Latin a_{ij}** on PDF 141 (form of S for m = 1, and the two relations after it) is
  distinct from α on the page; kept as a.
- **ρ and ϰ**: the typeface prints the curly forms (ϱ, ϰ). Written `\rho` and `\kappa`
  following the standing rule (plain standard form). ch8 wrote `\varrho` for the same glyph;
  see Conventions to add.
- **ε** written `\varepsilon` (the page's curly epsilon).
- **Upright r** in "(in which r ≠ s)" on PDF 134: set as math <m>r \neq s</m>; comment in the
  source.
- PDF 132: a speck like a centred dot before the minus sign of the display after
  "Similarly, SS⁻¹ replaces ξ₂ₗ by" is not transcribed (comment in the source).
- The displays with a range on a line of its own (S⁻¹ on PDF 132, 98), 99), 104), the ξ'ᵢ
  display on PDF 133) are set as two `mrow`s, the second holding the range; the number goes
  on the first.
- The corollary's display on PDF 138 is two `mrow`s, as printed, with ≡ ending the first.
- Displays printed as two columns of equations (109), T, T₁, T₂, the three Abelian
  substitutions on PDF 134) are `array`s inside one `mrow`; T has its left brace.
- Hyphenated line ends joined to the entry's spelling: "hyperabelian", "substitutions",
  "transform", "contains", "otherwise", "therefore", "subgroups" (§ 135's statement prints
  "sub-/groups" at a line end; the entry writes "subgroups" elsewhere). Mid-line hyphens
  kept: "quotient-group", "self-conjugate", "non-vanishing", "not-square(s)".
- The signature mark "8*" at the foot of PDF 131 is omitted.

## Conventions to add

- The relation printed as "=" over "<" (or ">"): `\leqq` / `\geqq` (ch8 and ch9 agree).
- Curly ρ (ϱ) and ϰ: one choice for the book is needed. ch9 uses `\rho`, `\kappa` (standing
  rule: plain form); ch8 used `\varrho`.
- The curly ε of this typeface: `\varepsilon`.
- Double indices of α, ε, λ, μ separated by a thin space: `\alpha_{2l-1\,2j}` (as ch8).

## Unreadable

Nothing.
