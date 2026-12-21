# Notes: ch15 (Second Part, Chapter X), PDF 237–257, printed pp. 221–241

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers, block classes), the book's
  conventions file, survey.yml, and the finished ch12/ch13 for the book's practice
  (articles as `section`s with empty titles, italic group headings as the first
  paragraph, `\varkappa`, `\varrho`, `\neq`, `\leqq`/`\geqq`, `number="yes"` for
  the book-wide formula numbers, `\tag{c}` for letter labels).
- Prose from `./scan pagetext`, checked line by line against the page images.
  The supplied close-ups were cropped wrongly for most pages (even pages showed only
  a sliver; odd pages lost their left or right edge), so every page was read from
  `./scan zoom` bands instead (saved in `transcription/entries/ch15/zoom/`), with
  300-dpi zooms of every doubtful glyph.
- Mathematics entirely from the zooms.
- `./scan validate`: clean, every reference resolves.
- Displays counted page by page against the scan: 4, 6, 3, 5, 6, 4, 4, 9, 5, 6, 5, 6,
  6, 4, 8, 4, 3, 5, 6 (PDF 237–255); the file has the same.

## Renumbered divisions

The articles keep their printed numbers in `Original` comments and their ids; PreTeXt
numbers them as sections of chapter 15 (the book's existing practice):

| printed | PreTeXt | xml:id |
|---|---|---|
| § 214 … § 223 | 15.1 … 15.10 | ch15-art-214 … ch15-art-223 |

References to them inside the chapter are `xref`s with the printed text ("§ 218",
"§§ 214—216").

## Cross-references to other entries (left as text with XREF comments)

- § 101 (PDF 241) → ch6; § 99 (PDF 250) → ch6; § 102, Corollary (PDF 253) → ch6.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 238: "(not necessarily in the initial GF[pⁿ], we reach … which S multiplies by)
  K₁, …": the parenthesis closes after "by".
- PDF 240: "S multiplies by K₀, K₀, …, K_{k−1}" (second K₀ for K₁).
- PDF 240: in S′, the first sum is Σ_{j=1}^{m} β_ij ξ_j (upper limit m, where S₁ on
  p. 225 has m − k).
- PDF 241: "Δ(K)/F_k(K) ≡ [F_k(K)^{α−1}[F_l(K)]^β …" with no closing bracket.
- PDF 241: first line of S̄ is "λ_i = K_i λ_i", with no prime on the left.
- PDF 242: "[α′_{2i} − L₀B_{1i} + (K_i − L₀)B_{2i}) λ_i": bracket closed by a parenthesis.
- PDF 242: "Ψ(K_i)" (capital) in the second line of S₂; ψ(K_i) in the text.
- PDF 243: "Y_is ≡ y_s + y′_sK_i + y″_sK_i² + y_s^{(k−1)}K_i^{k−1}" with no "+ ⋯ +".
- PDF 244: "ζ′_ij = L_i(ζ_i1 + ζ_{i j−1})" (ζ_i1 for ζ_ij).
- PDF 246: "ψ′_iC = Q_iψ_cC + Q_iψ_{iC−1}" (ψ_cC for ψ_iC).
- PDF 250: last row of D_{λ₁}: second entry printed "(λ₁A₁ − A₁ + 1, 1)", the same as
  the first.
- PDF 254: "Hence C₃ is one of N ÷ (pⁿ − 1)³ conjugate substitutions within G₃" with
  no period before "The most general …".
- PDF 255: "consists is verifying" (for "in").
- PDF 250–251: H₀ is italic from § 219 on, sans-serif (𝖧₀) in §§ 217–218; kept as
  printed (`H_0` vs `\mathsf{H}_0`).

## Faint or damaged marks (sensible reading, comment in the source)

- PDF 241: "Σ α′_{ji} λ" followed by a damaged glyph in the ζ′_{0j} line: read λ_i.
- PDF 241: "Then S̄ replaces Y₀₁. Y₀₂, Y₀₃": the mark after Y₀₁ is a comma with its
  tail lost; read as a comma.
- PDF 245: "Let T′ denote": the top bar of the T is faint, so it looks like I′.
- PDF 251: "impcrtant": the o is broken; transcribed "important".
- PDF 257, row IV₁: a speck after ϱ^{pⁿ}z, not transcribed.

## Unreadable

- PDF 250: the right end of the last row of D_{λ₃} runs off the edge of the scan after
  "…+λ₃A₃−A₃+1"; the closing ")" and the determinant bar are supplied, matching
  D_{λ₁}, D_{λ₂} (UNREADABLE comment in the source).

## Judgments for the reviewer

1. **Italic statements as blocks** (standing rule): the italic sentences "The
   coefficients β_ij belong to the GF[pⁿ]." (PDF 240) and "In order that T₁ be
   commutative with S₁ …" (PDF 246) are `claim`s; the italic "The determinant D
   equals …" with the D_λ determinants (PDF 250) and "The total number of m-ary …
   is given by the product" (PDF 251) are `theorem`s. PreTeXt prints headings the
   original does not.
2. **Footnote in the table head** (PDF 256, "Canonical substitutions¹)"): PreTeXt
   allows no `fn` in a tabular, so it is a `tn` (table note, lettered and set under
   the table). The tables are bare `tabular`s, since the page gives neither a
   caption, and a `table` would need an invented title. Please check in the builds
   that the `tn` of a bare tabular is printed.
3. **α vs a** (PDF 248): in 234) the third relation's second subscript, "δ_{A−1 α}",
   and the closing "or else α" read as Greek α on the zoom (rounder, with the tail),
   against Latin a in "δ_{aA}" and "a − 1". Transcribed α in both places; please
   check (PDF 248, formula 234) and the line below the next display).
4. **"=" above "<"/">"**: PDF 242, 246, 253, 254 print a "<" with two bars above it,
   written `\leqq`; PDF 250 prints ">" with two bars above, written `\geqq`
   (ch13's choice for the same glyphs).
5. **Ψ upright, H and Z sans-serif** in § 217 (PDF 248–249): `\Psi`,
   `\mathsf{H}`, `\mathsf{Z}`.
6. **Overline** "(\overline{r+1} a_{r+1})" on PDF 251 kept as an overline.
7. **Lists**: properties 1)–6) of the theorem of § 214 are an `ol marker="1)"`, so
   that "properties 1)—4)", "1) and 2)" are `xref`s to the items. The three lines
   "pⁿ − 1 of type C₁ …" (PDF 254), set with hanging indents and no marks, are a
   `ul marker=""`.
8. **Wide displays**: the general matrix of H₀ (PDF 249) and the determinants
   D_{λ₁}, D_{λ₂}, D_{λ₃} (PDF 250) are very wide; they may overflow the PDF text
   block. Kept on single `mrow`s, as their layout is that of one array.
9. **"Traité"** (footnotes PDF 237, 243, 251) is printed in roman, but it is a book
   title, so it is a `pubtitle` (as in ch12). "ibid" (PDF 255) is italic, so it is `em`.
10. The italic group heading "§§ 217—220. Substitutions commutative with a given
    linear substitution¹)." (two lines on the page, the first centred) is one
    paragraph opening § 217.
11. Formula 233) and 234) are `number="yes"` (PreTeXt prints 15.1, 15.2), the printed
    numbers in `Original` comments; references use `text="custom"` with "233)".

## Conventions to add

- ≠ printed as "=" or "+" crossed by a vertical stroke: `\neq` (already the book's
  practice in ch13; not yet in conventions.md).
- "=" set above "<" / ">": `\leqq` / `\geqq` (ch13's practice).
- The book's kappa ϰ: `\varkappa`; its rho ϱ: `\varrho`.
- Letter labels on displays (a), b), …): `\tag{a}`, referenced as
  `<xref text="custom">a)</xref>`.
- A table with no caption: a bare `tabular`; its footnote: `tn`.
