# Manifest: Appendix II, A Note on Double Limit Problems

Printed pp. 420-422 (PDF 440-442). The entry fills its pages alone: it begins at the top of
PDF 440 (a fresh page) and ends on PDF 442, the rest of which is blank; the Index begins on PDF 443.

## 1. Front matter

- Heading (PDF 440): "APPENDIX II." / "(To Chapters IX, X.)" (small capitals) /
  "*A Note on Double Limit Problems.*" (italic). No byline, no footnotes.
- Title as printed: "A Note on Double Limit Problems" (final period dropped).
- "(To Chapters IX, X.)" becomes the first paragraph: the schema allows no `subtitle` on an appendix.

## 2. Divisions

None. The appendix is one run of paragraphs. Root `appendix`, `xml:id="appendix-2"`.

## 3. Numbered items

No theorems, numbered equations or figures. The instances (1)-(4) on PDF 441 are run-in
labels at the start of paragraphs, not a list the text cites by number. They are kept as text in the paragraphs.

Displays (each becomes an `md`, with no number):

| PDF | display | lines |
|---|---|---|
| 440 | log(1+x) = x − ½x² + ⅓x³ − … | 1 |
| 440 | 1/(1+t) = 1 − t + t² − … | 1 |
| 440 | ∫₀ˣ dt/(1+t) = … | 1 |
| 440 | exp x = 1 + x + x²/2! + … | 1 |
| 440 | D_x(1 + x + x²/2! + …) = … | 1 |
| 440 | lim_{x→ξ}(1 + x + …) = … | 1 |
| 441 | lim…, D_x…, ∫…dx | 1 |
| 441 | 2×3×x = 3×2×x | 1 |
| 441 | i×R(x+iy) = ix, R{i×(x+iy)} = −y | 1 |
| 441 | lim{lim(x+y)} = … ; lim{lim(x+y)} = … | 1 |
| 441 | lim(lim (x−y)/(x+y)) two lines | 2 |
| 441 | lim{Σ (−1)ⁿxⁿ/n} two lines | 2 |
| 442 | lim{Σ(xⁿ − xⁿ⁺¹)} two lines | 2 |

Pages 440, 441 and 442 have 6, 6 and 1 displays, 13 in all.

## 4. Numbering

Nothing is numbered inside the entry.

## 5. Macros and notation

No new macros. Arrows `\to`; Σ with its limits as `\sum_{1}^{\infty}`; the not-equal sign
(=|= on PDF 442) as `\neq`; R (the real part) is set as an ordinary math letter, since it is printed italic on PDF 441.

## 6. Bibliography

None. Bromwich's *Infinite Series* is named in the text only (`pubtitle`).

## 7. Figures and tables

None.

## 8. Render risks

None.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original (kept as printed)

- PDF 441, instance (4): the sum is given as Σ₁^∞ (−1)ⁿxⁿ/n = log(1+x), and the second line has Σ₁^∞ (−1)ⁿ/n = log 2.
  The series actually equals −log(1+x) and −log 2.
- PDF 442: Σ₁^∞ (xⁿ − xⁿ⁺¹) is written out as (1−x) + (x−x²) + …, which are the terms from n = 0.

## 11. Judgments

- References to sections (§§ 94, 144, 187, 194, 195) and to Ex. xxxviii. 1 point into chapters that are not
  yet transcribed, so they get XREF comments. Chapters IX and X are `xref`s to `ch9` and `ch10`.
- "Ex. XXXVIII. 1" is set in small capitals; it is written "Ex. xxxviii. 1", the lower-case form the book uses in citations.
