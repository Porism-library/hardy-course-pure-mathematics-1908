# Notes: Appendix II, A Note on Double Limit Problems (PDF 440-442, pp. 420-422)

## What was done

- Pass 1: I read the three page images beside the OCR text (`./scan pagetext 440 442`) and wrote `manifest.md`.
  The entry fills PDF 440-442 by itself. It starts on a fresh page, and the rest of PDF 442 is blank.
- Pass 2: I wrote `source/entries/appendix-2.ptx`. The prose comes from the OCR, checked against the page images, and every
  italic word was read on the image. All mathematics was read from 300-dpi zooms (`zoom/p440a`, `p440b`,
  `p441a`-`c`, `p442a`, `p442b`). The pages are clean, and nothing is unreadable.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: PDF 440 has 6, PDF 441 has 6 and PDF 442 has 1, 13 in all. The file has the same 13 `md`s.
  The three two-line displays are `mrow`s aligned at the first "=".
- No figures, footnotes, numbered items or macros. `main.ptx` is unchanged.

## Heading

- The printed heading is "APPENDIX II." / "(To Chapters IX, X.)" / "*A Note on Double Limit Problems.*". The title is
  "A Note on Double Limit Problems", in the case the page prints, without the final period.
- The schema allows no `subtitle` on an `appendix`, and validation refused one. So "(To Chapters IX, X.)" is the
  first paragraph, with each chapter numeral an `xref` to `ch9`/`ch10`, plus a comment. **Reviewer:** check
  that this placement is acceptable (PDF 440).

## Cross-references

- Whole chapters: "Chapters IX and X" (PDF 440) and "Ch. IX" (twice, PDF 442) are `xref text="custom"` to `ch9`/`ch10`.
- Into entries not yet transcribed (XREF comments):
  - § 195 → ch9 (PDF 440).
  - §§ 187, 194 → ch9 (PDF 440).
  - Ex. xxxviii. 1 → ch5 (PDF 441). Examples XXXVIII is in Chapter V, according to the OCR of the whole book.
  - § 94 → ch6 (PDF 441).
  - § 144 → ch7 (PDF 441).

## Looks wrong in the original (kept as printed; checked on zooms)

- PDF 441, instance (4): the page prints lim Σ₁^∞ (−1)ⁿxⁿ/n = lim log(1+x) = log 2, and Σ₁^∞ (−1)ⁿ/n = log 2. The series
  actually sums to −log(1+x), so both values should be −log 2. Both signs are as printed.
- PDF 442: the page prints Σ₁^∞ (xⁿ − xⁿ⁺¹) = lim{(1−x) + (x−x²) + …}. These written-out terms are the ones from n = 0.
  The middle "lim" has no subscript on the page. Both are kept.

## Judgments for the reviewer

- "Ex. XXXVIII. 1" is printed in small capitals (PDF 441). It is written "Ex. xxxviii. 1", the lower-case roman the
  book uses in citations, because PreTeXt has no small-capitals element.
- The real-part sign R (PDF 441, instance (2)) is printed slanted on this page, so it is written as plain math `R`, not upright.
  The survey's notation says R and I are upright elsewhere. Check this against the book's choice.
- ≠ in "LL′z ≠ L′Lz" (PDF 442) is printed as = crossed by a vertical stroke. It is written `\neq`, following the skill's rule for old signs.
- Instances (1)-(4) (PDF 441) are kept as ordinary paragraphs that begin "(1)", "(2)", and so on, as printed, not as a list.
  The same applies to the inline "(1) … (2) … (3)" on PDF 442.
- Words hyphenated at line ends were joined: "exponential", "commutative", "continuous". "non-commutative" (PDF 441) and
  "limit-operations" (PDF 442) are hyphenated mid-line, so they keep the hyphen.
- The single quotes around 'general.' and 'in a great majority … naturally' are `<sq>`. The full stop inside
  'general.' is kept where the page has it.

## Conventions to add

- An appendix's "(To Chapters …)" line is the first paragraph, because `subtitle` is not allowed on an `appendix`.
  appendix-1 should do the same for "(To Chapters III, IV, V.)".

## Renumbered divisions

None.
