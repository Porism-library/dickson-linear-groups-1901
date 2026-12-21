# Manifest: ch1, Chapter I. Definition and properties of finite fields

Printed pages 3-14, PDF 19-30. Begins at the chapter heading on p. 3 (PDF 19); ends with the
theorem closing § 18 on p. 14 (PDF 30), above the heading of Chapter II.

## 1. Front matter
None. Heading "CHAPTER I. / DEFINITION AND PROPERTIES OF FINITE FIELDS." (capitals);
title set in sentence case like the other chapters. Running head on odd pages is the whole
title, so no `shorttitle`.

## 2. Divisions
Articles §§ 1-18, each a `section` with id `ch1-art-N`; §§ 1-4, 7-18 with empty titles;
§ 5 titled "Definition of a field" and § 6 "Definition of a *Galois Field*" (run-in heads,
as ch6 did for § 97).

## 3. Numbered and unnumbered items

| original | page (PDF) | class | id |
|---|---|---|---|
| Example (§ 1) | 3 (19) | example | ch1-example-1 |
| display 1) | 4 (20) | md number=yes | ch1-eq-1 |
| Fermat's Theorem (§ 4) | 4 (20) | theorem, titled | ch1-thm-4-fermat |
| Corollary (§ 4) | 4 (20) | corollary | ch1-cor-4 |
| display 2) | 6 (22) | md number=yes | ch1-eq-2 |
| formal definition of a field (italic, unheaded) | 6 (22) | definition | ch1-def-field |
| statement "The complete system ... prime number" (italic, unheaded) | 6 (22) | theorem | ch1-thm-5-residues-field |
| display 3) | 6 (22) | md number=yes | ch1-eq-3 |
| display 4) | 6 (22) | md number=yes | ch1-eq-4 |
| display 4₁) | 6 (22) | md, \tag{4_1} | ch1-eq-4-1 |
| Theorem (§ 7) | 8 (24) | theorem | ch1-thm-7 |
| Corollary (§ 7) | 8 (24) | corollary | ch1-cor-7 |
| Note (§ 7) | 8 (24) | note | ch1-note-7 |
| theorem of the Note (italic, unheaded) | 9 (25) | theorem | ch1-thm-7-integers |
| Theorem (§ 10) | 10 (26) | theorem | ch1-thm-10 |
| Definition (§ 10), linearly independent | 10 (26) | definition | ch1-def-linearly-independent |
| Definition (§ 10), belong / irreducible | 10 (26) | definition | ch1-def-belong-irreducible |
| Theorem (§ 11) | 10 (26) | theorem | ch1-thm-11 |
| Theorem (§ 12) | 11 (27) | theorem | ch1-thm-12 |
| generalization of Fermat (italic, unheaded, § 13) | 11 (27) | theorem | ch1-thm-13 |
| Theorem (§ 14) | 11 (27) | theorem | ch1-thm-14 |
| statement of § 15 (italic, unheaded) | 12 (28) | theorem | ch1-thm-15 |
| Theorem (§ 16) | 12 (28) | theorem | ch1-thm-16 |
| statement of § 17 (italic, unheaded) | 13 (29) | theorem | ch1-thm-17 |
| Corollary (§ 17) | 13 (29) | corollary | ch1-cor-17 |
| Theorem (§ 18) | 14 (30) | theorem | ch1-thm-18 |
| footnote 1) p. 5 | 5 (21) | fn | ch1-fn-subtraction |
| footnote 2) p. 5 | 5 (21) | fn | ch1-fn-division |
| footnote 1) p. 6 (Moore) | 6 (22) | fn | ch1-fn-moore |
| footnote 1) p. 12 (Φ, Dirichlet) | 12 (28) | fn | ch1-fn-phi |
| footnote 1) p. 13 (§ 23) | 13 (29) | fn | ch1-fn-another-proof |

## 4. Numbering
Book-wide displays 1)-4) and 4₁); in PreTeXt chapter-prefixed (1.1-1.4) with
`number="yes"`, 4₁) hand-labelled `\tag{4_1}`.

## 5. Macros and notation
No new macros. ≡ `\equiv`; crossed = `\neq`; crossed ≡ `\not\equiv`; "=" over "<" `\leqq`,
"=" over ">" `\geqq` (as ch2, ch3); "(mod p)" `(\operatorname{mod} p)`; "[modd p, P(x)]"
`[\operatorname{modd} p,\ P(x)]`. Marks `u_{(c)}`, fields `F[s]`, `F'[p^n]`, `GF[p^n]`.

## 6. Bibliography
None; citations in footnotes only (Moore; Dirichlet).

## 7. Figures
None. § 2 describes "an instructive diagram" but none is printed.

## 8. Render risks
`\begin{array}` (§ 12) and `\begin{pmatrix}` (§ 14) inside `mrow`.

## 9. Unreadable
Nothing.

## 10. Looks wrong in the original
- § 9, p. 9 (PDF 25): `u_i + u_{(0)} = u_{(0)}` (zero property would give `u_i`); kept.
- § 14, p. 11 (PDF 27): "exponents e₁ e₂" without comma; kept.
- § 7, p. 8 (PDF 24): "r₁ . . ., r_m" without comma after r₁; kept.

## 11. Judgments
See notes.md.
