# Manifest: ch15 (Chapter X of the Second Part)

Dickson, *Linear Groups* (1901), Second Part, Chapter X, "Canonical form and
classification of linear substitutions", printed pp. 221–241, PDF 237–257.
The chapter begins below the end of § 213 (ch14) on p. 221 and ends at the foot of
p. 241; ch16 begins on p. 242 (PDF 258).

## 1. Front matter

Heading: "CHAPTER X." / "CANONICAL FORM AND CLASSIFICATION OF LINEAR SUBSTITUTIONS."
(PDF 237). The running head is the same as the title, so no `shorttitle`.

## 2. Divisions

| printed | id | pages (PDF) |
|---|---|---|
| § 214 (with the italic group heading "Canonical form of linear homogeneous substitutions³), §§ 214—216.") | ch15-art-214 | 237–244 |
| § 215 | ch15-art-215 | 244 |
| § 216 | ch15-art-216 | 244–245 |
| § 217 (with "§§ 217—220." and the italic heading "Substitutions commutative with a given linear substitution¹).") | ch15-art-217 | 245–248 |
| § 218 | ch15-art-218 | 248–250 |
| § 219 | ch15-art-219 | 250–251 |
| § 220 | ch15-art-220 | 251–252 |
| § 221 (with the italic heading "Distribution of the substitutions ... §§ 221—223.") | ch15-art-221 | 252 |
| § 222 | ch15-art-222 | 252–255 |
| § 223 | ch15-art-223 | 255–257 |

Each article is a `section` with an empty `title`, as in ch12/ch13. The italic group
headings are the first paragraph of the first article they cover (ch12's practice).

## 3. Numbered and unnumbered items

| original | page (PDF) | class | id |
|---|---|---|---|
| Theorem (§ 214), "By a suitable transformation of indices ..." | 239 | theorem | ch15-thm-214 |
| properties 1)–6) of that theorem | 239 | ol items | ch15-property-1 … -6 |
| italic claim "The coefficients β_ij belong to the GF[pⁿ]." | 240 | claim | ch15-claim-coefficients-field |
| Theorem (§ 216) | 244 | theorem | ch15-thm-216 |
| sets a), b), c) | 246 | md rows, \tag | ch15-set-a/b/c |
| 233) | 246 | md, number="yes" | ch15-eq-233 |
| italic claim "In order that T₁ be commutative with S₁ ..." | 246 | claim | ch15-claim-commutative-eta |
| Theorem (§ 217) | 248 | theorem | ch15-thm-217 |
| 234) | 248 | md, number="yes" | ch15-eq-234 |
| italic statement "The determinant D equals ..." | 250 | theorem | ch15-thm-219-determinant |
| italic statement "The total number of m-ary ... is given by the product" | 251 | theorem | ch15-thm-219-total |
| a), b), c), d), e) (counts of substitutions of G₃) | 253–255 | md, \tag | ch15-count-a … -e |
| table of canonical forms of G₄ (no caption) | 256 | bare tabular | — |
| table of commutative substitutions (no caption) | 257 | bare tabular | — |

Footnotes (numbered per page in the original): 3) p. 221 (ch15-fn-canonical);
1) p. 227 (ch15-fn-jordan-proof); 1) p. 229 (ch15-fn-commutative); 1) p. 233
(ch15-fn-zero-deltas); 1) p. 234 (ch15-fn-method-proof); 1) p. 235
(ch15-fn-jordan-accord); 1) p. 239 (ch15-fn-putnam); 1) p. 240 (in the table head:
a `tn`, no id allowed).

## 4. Numbering

The book's own: formulae 233), 234) continue the book-wide run (232) is in ch14);
they get `number="yes"` and PreTeXt's chapter-prefixed numbers, the printed label in
an `Original` comment (as ch13). Local labels a)–e) and a)–c) are `\tag{a}` etc.

## 5. Macros and notation

No new macros. ϰ = `\varkappa`, ϱ = `\varrho` (as ch12/ch13), φ = `\varphi`,
≠ (= with a vertical stroke) = `\neq`, "=" set above "<"/">" = `\leqq`/`\geqq`
(as ch13), the sans-serif H, Z of § 217–218 = `\mathsf{H}`, `\mathsf{Z}`, upright Ψ =
`\Psi`, bars = `\overline`.

## 6. Bibliography

None; references are in footnotes (journal titles as `pubtitle`).

## 7. Figures and tables

No figures. Two tables (PDF 256, 257), set as bare `tabular`s since neither has a
caption.

## 8. Render risks

`\mathsf{H}`, `\mathsf{Z}` with subscripts; the wide arrays on PDF 249 and the
determinants D_λ on PDF 250 (very wide: may overflow the PDF text block); `ul
marker=""` for the unmarked list of C₁, C₂, C₃; `tn` inside a bare tabular.

## 9. Unreadable

PDF 250: the right end of the last row of D_{λ₃} runs off the scan; ")" and the
closing bar supplied (UNREADABLE comment).

## 10. Looks wrong in the original (kept as printed)

See notes.md.

## 11. Judgments

See notes.md.
