# Notes: Definition of symbols (printed p. x, PDF 16)

## What was done
- The page was read from 300-dpi zooms (`zoom/top.png`, `zoom/bottom.png`, plus close
  zooms `gmps`, `lsp`, `ho`, `note`). The supplied close-up `closeups/016-1.png` holds
  only a strip of the heading, so it was not usable for the list.
- Written to `source/entries/symbols.ptx` as a `preface` holding one two-column `ul`
  (26 items, 13 in each printed column; the count was checked against the page).
- `./scan validate`: clean; every reference has its target.
- No macros added, no figures, no displays.

## Page references
Each item's page numbers are references into other entries (no element ids exist yet),
so they are kept as printed text, each followed by `<!-- XREF: page N (PDF N+16), chX -->`.
The chapter was taken from the page ranges in `survey.yml`. Pages where two chapters
meet are given with both candidates; a reviewer linking them should check:
- 19 (PDF 35), for Φ(t): end of ch2 or start of ch3.
- 14 (PDF 30), for GF[pⁿ]: end of ch1 or start of ch2.
- 89 (PDF 105), 110 (PDF 126), 115 (PDF 131), 261 (PDF 277) are first pages of ch7, ch8,
  ch9, ch17 respectively, assigned to those chapters (89, 110 and 115 are also the last
  pages of ch6, ch7 and ch8; 261 is after ch16 ends on 260).

## Judgments for the reviewer (all PDF 16)
- Reading order: the list is alphabetical down the left column, then down the right;
  transcribed in that order. `ul cols="2"` reproduces two columns; whether a renderer flows
  down or across is its choice.
- Title: printed in capitals "DEFINITION OF SYMBOLS."; given as "Definition of Symbols"
  (the final period is left out, as for every title in PreTeXt).
- `G_{m, p, s}`, 131: the letters m, p, s after G are printed almost full size and only a
  little below the line; read as subscripts (as with `G_λ`, `J_λ`). Check on the scan.
- `G^{s+1}_{M(s)}`, 261: superscript s+1 over subscript M(s), as printed.
- `HO(m, p^{2s})`, 138: exponent 2s (the s is small and a speck sits under it); OCR's
  "p**" is wrong.
- `L_{s, p^n}`, 191: subscript "s, pⁿ".
- Φ in Φ(t) is upright, as normal for a Greek capital.
- `O_μ`: subscript is Greek μ (clear descender).

## Looks wrong in the original (kept as printed)
- "NS(m, pⁿ), 191, Note 1)." — unmatched closing parenthesis (zoom `note.png` confirms).
  A comment marks it in the source.

## Renumbered divisions
None.

## Conventions to add
- A list of symbols printed in two columns is a `ul cols="2"`, items in reading order down
  the columns; page numbers referring to other entries stay as text with an XREF comment.
