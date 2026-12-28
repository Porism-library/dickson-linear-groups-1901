# Transcription conventions

## Running heads

- When a title contains math, its `shorttitle` follows the printed running head and stays
  free of `<m>`; write simple exponents there with Unicode superscripts, e.g.
  `GF[pⁿ]`, never TeX source such as `GF[p^n]` (p. 15, PDF 31).

## Glyphs

- **ϰ and ϱ**: the book prints the curled kappa and rho everywhere. Write them `\varkappa` and
  `\varrho` in every chapter, never `\kappa` or `\rho`. ϰ is not a Latin x, which the book prints
  as a different letter (PDF 221, 225). This replaces the choice of plain forms in some entries' notes.

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
