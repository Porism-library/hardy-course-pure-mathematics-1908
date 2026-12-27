# Notes: Index (printed pp. 423–425, PDF 443–445)

## What was done
- Read the OCR for PDF 443–445 and checked every entry against 300-dpi zooms of each column
  (six zooms per page, in `zoom/`), with 600-dpi zooms of the inequality and the integrals
  on PDF 445.
- Wrote `source/entries/index.ptx`: the bracketed note, then one unmarked list
  (`ul marker=""`) per letter group, one `li` per printed entry. Page comments for 423, 424
  and 425. `./scan validate`: clean, every reference has its target.
- Every page number was classified as ordinary or clarendon (bold) on the zoom. Bold
  numbers are `<alert>`, the markup ch4 already uses for clarendon type.

## Incomplete original
The scan ends at the foot of p. 425 (PDF 445) with "Leibniz's theorem, 202". The printed index
runs to p. 428. Pages 426–428 are missing from this copy (survey, scan_problems), so the rest
of the index is not transcribed. A comment at the end of the file says so. To finish the
entry, those pages are needed from another copy of the 1908 edition.

## Judgments for the reviewer
1. **Page numbers are not linked.** Rule 4 asks for an `xref` or `<!-- XREF -->` comment for each
   page reference. The index has about 400 of them, mostly into entries that are not yet
   transcribed, and the XREF form asks for the article that holds each page, which this job
   cannot find out. So the numbers are left as printed text, and a comment at the head of the
   file says that each one is a printed page (printed n = PDF n + 20). A script could link them
   to the `<!-- page N (PDF M) -->` comments in the other entries. The reviewer should decide
   whether to do that or to keep the index as plain text.
2. **Dash entries kept flat.** Sub-entries printed with a leading em dash ("—, higher", "— of a
   conic") are separate items with `<mdash/>`, as printed, not nested lists. The comma after
   the dash, or its absence, follows the page.
3. **Displays (PDF 445).** Four formulas stand on lines of their own and are `<md>`: the
   inequality under "Inequalities" (it starts at the continuation indent, with "165" on the
   next line, so I treated it as set off), and three formulas under "Integration", which are
   indented further. The integrals in "— ∫_a^∞ x^{-s} dx, 307, 312; …" sit in the line and stay
   inline.
4. **α in "1/√(x²+α²)" and "√(x²+α²)" (PDF 445, right column, Integration entry).** At 600 dpi
   the glyph is rounder and bolder than the hooked italic a of "ax²" in the line above, and it
   has no hook at the top, so I read it as α. Elsewhere (a/(a²+x²) on PDF 444, e^{ax}, a^x,
   1/(a+b cos x)) the glyph is the hooked a. Please check this one.
5. **Exponent −s** in ∫ x^{-s} dx (PDF 445). The OCR reads it as "8". On the zoom it is an italic s.
6. **≷ (PDF 445, Inequalities).** The sign is > set over <, so I wrote `\gtrless` (ch4 uses the
   same command).
7. **φ″ (PDF 444, "— equations").** Written `\phi''`.
8. **"et seq."** is italic in print, and is set in `<em>` outside the bold number even after a
   bold number ("**217** *et seq.*"): on the zoom, the words are in light italic.
9. Words broken at line ends are joined: concerning, implicit, derivatives, illustration,
   rearrangement, complex, coefficients, functions, transcendental, logarithmic, inverse,
   Exponential, exponential, constant, trigonometrical, determinant, *Differential equations*,
   *Numbers, irrational*. Hyphens printed mid-line are kept (Difference-equations,
   Power-series, power-series, non-independent).
10. The spaced colon and semicolon ("functions : explicit") are typography, set as plain ":"
    and ";". The italic list in "—: see also *Algebraical functions; …*" is one `<em>`.

## Looks wrong in the original (kept as printed)
- PDF 444: "—, functional, 292, 344, **344**, 349, …": 344 appears twice, once in ordinary
  and once in bold type. The zoom confirms it.

## Renumbered divisions
None.

## Conventions to add
- Clarendon (bold) type for page numbers, and generally for bold numbers in running text, is
  `<alert>` (already the practice in ch4).
- Stacked > over < is `\gtrless` (already the practice in ch4).
