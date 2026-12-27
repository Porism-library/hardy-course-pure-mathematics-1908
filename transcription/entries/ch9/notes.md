# Notes: ch9, The logarithmic and exponential functions of a real variable

Printed pp. 341-375, PDF 361-395. Model claude-opus-5-5, scan-to-pretext skill 019af3b.

## What was done

- Pass 1: read every page image (PDF 361-395) with its OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch9.ptx` in full, from the heading "CHAPTER IX." (PDF 361)
  to the end of Misc. Ex. 56 (PDF 395); Chapter X begins on PDF 396. Prose from the OCR,
  checked against the page; every display and every dense inline formula read from 300 dpi
  zooms (some at 400-600 dpi), saved in `zoom/`.
- Structure: §§ 178-198 are `section`s (ids `ch9-art-N`; §§ 178, 183, 188 print no title and
  have `<title/>`), the Misc. Examples an `exercises` division at chapter level
  (`ch9-misc-examples`, `ch9-misc-1` ... `-56`). Example sets LXXXIV-XCIV are `exercises`
  divisions at the end of their sections (`ch9-examples-N`, `ch9-ex-N-k`).
- Figures 67 and 68 cropped with `./scan crop` (assets/ch9-figure-67, -68), caption empty
  (the page prints only the label), with descriptions. Crops checked: no caption text inside.
- Page comments for every printed page 341-375. Small type marked with
  `<!-- small type begins/ends -->` as in ch4 and ch10.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (all 35 pages match).
- No macros were added to main.ptx. The existing `\arc` is used for arc tan and arc sin.

## Renumbered divisions

None renumbered beyond the book's usual practice: the §§ print as sections 9.1-9.21, and the
printed § is in each `Original` comment. Examples XCI is an `exercisegroup` inside the
`exercises` of Examples XC, because PreTeXt allows only one `exercises` per section (ch4 does
the same). Its exercises are therefore numbered 8-13 in the build, not 1-6. References to
them use `text="custom"` with the printed label (Ex. XCI. 1, Ex. XCI. 6), PDF 379-380.

## Readings a reviewer should check

1. **α printed as a heavy upright "a" in small type** (PDF 366, 367, 390-395). In the small
   type the Greek alpha has a glyph that looks like a bold, upright a, and is not the
   slanted italic a. Misc. Ex. 37 (PDF 392) prints the two side by side ("0 < α < a =
   e^{1/√2}…", "α > a"). Misc. Ex. 28 (PDF 391) does the same in "L cosh(ax − α)". Read as α:
   Ex. LXXXVI 2, 3, 4, 9 (PDF 366-367), and Misc. Exs. 11, 23, 24, 26, 28 (the α in
   cosh(ax−α) and Le^{±α}), 36, 37, 38, 40, 48, 52. In each case context agrees
   (paired with β, or matching α in an exponent). This is a refinement of the a/α
   convention, so a reviewer may want to add it to conventions.md.
2. **Misc. Ex. 44 (PDF 393)**: the letter in e^a, a², a³ looks heavier than the a in "1+ax".
   The formula needs a single letter throughout, so it is read as a. This one is a real
   conflict between glyph and context.
3. **Short radical, Misc. Ex. 48 (PDF 394)**: "√αγ" is printed without parentheses or bar.
   It is written \sqrt{\alpha\gamma}, because covering α alone is wrong. There is a comment
   in the source.
4. **Not-equal sign, Ex. LXXXVI 4 (PDF 367)**: printed in the old form, an equals sign
   crossed by a vertical stroke. Written \neq.
5. **≷ in Misc. Ex. 34 (PDF 391)**: written \gtrless.
6. **Italic statements**: § 180's statement is a `theorem`, because the text says "which
   proves the theorem". § 187 (2) and § 188 (3) are `proposition`s, and their printed labels
   (2), (3) are kept only in comments, as ch4 does. The italic statements inside running
   sentences are kept as `<em>`, not as blocks. These are § 181 "The logarithm of x …",
   § 187 "the derivative of the exponential function …", § 193 "Hence *the series and
   integral* … *divergent if s ≦ 1*" (PDF 377-378), and Ex. XC 4 (PDF 379). The § 193
   statement is later cited as "the theorem of § 193". It might also be made a `theorem`,
   but that would split the sentence that begins "Hence".
7. **Misc. Ex. 51 (PDF 395)**: the formula is set well apart on the line of "Prove that",
   like the first line of Ex. 47, and is taken as a display. Exs. LXXXIX 6, 11, 12, XCIII 8, 9
   (first part) and Misc. 55 are run into their text lines and are kept inline.
8. **Ex. LXXXVIII 1 (PDF 372)**: "2.5 < e < 2.9" is printed with points on the line, not
   raised as elsewhere in the book. It is kept as 2.5, 2.9.
9. **Misc. Ex. 50 (PDF 395)**: the + in the second √(a²+1) of the denominator is blotted (it
   looks like a dagger). It is read as +, matching the numerator, with a comment.
10. **Figures**: crops only. Redrawing them is a later job.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 364, Ex. LXXXV 1: "But if this if true".
- PDF 366, § 184: "(log x)/x^α → 0, for all positive values of x" (sense: of α).
- PDF 370, Ex. LXXXVII 3: "e^{ax} − 1 = ae^{aξ}" (no factor x on the right).
- PDF 370, § 189: "When a is rational and positive" (sense: when x is rational).
- PDF 375, Ex. LXXXIX 24: "If y = sinh x, x = log{y + √(y² − 1)}" (should be y² + 1).
- PDF 379, Ex. XC 4: "log₂x > 0 requires x > e, log log x > 0 requires x > e^e" (the second
  should be log₃x).
- PDF 382, Ex. XCII 5: "p/q = 1 + 1/2! + 1/3! + …" (only one leading 1).
- PDF 382, Ex. XCII 8: "where k any positive integer" (no "is").
- PDF 383, § 195: "∫₀^ξ u^m du = ξ^m/((m+1)(1−ξ))" (ξ^m for ξ^{m+1}).
- PDF 386, Ex. XCIV 3: "√(N²+x) = N + (x/4N) + …" (the expansion that follows has x/2N).
- PDF 389, Misc. Ex. 13: "→ −½ log x" (the limit is ½ log x).
- PDF 391, Misc. Ex. 27: "the n values of x for which φ_κ = 0" (sense: κ values).

## Cross-references to other entries (XREF comments, for the linking script)

Into ch4 (already transcribed) the links are direct xrefs: § 67, § 68, Ex. XXX. 10, 11, 12,
and Ch. IV, Misc. Ex. 29. The others are comments. For example sets in chapters not yet
transcribed, the chapter is inferred from the § ranges and set numbers and marked
"probably":

- ch5: § 88, Ex. XXXVI. 8 (probably).
- ch6: Ex. XLIV. 5, Ex. XLVII. 14, Ex. LI. 7 (all probably); Misc. Exs. 29, 43 on Ch. VI;
  "p. 225" in the footnote on PDF 362 (PDF 245, the place that quotes the author's tract).
- ch7: Ex. LXV. 3 (the text says Ch. VII), Ex. LVIII. 2 (probably; possibly ch6),
  Exs. LXVI. 5, 6 (probably), § 147.
- ch8: § 157, § 158, Ex. LXXVIII. 2, Ex. LXXXIII. 2, 6, 7 (probably).

Other entries already point into this one with `XREF: ch9, § 18x/19x` and
`Ex. LXXXIX. 4, 5, 19, 21`. These match the ids `ch9-art-N` and `ch9-ex-LXXXIX-k`.

## Conventions to add

- Cube and nth roots: a single symbol under the root is `\sqrt[3]{x}`, `\sqrt[n]{x}`. A printed
  ∛(log x) (root sign, parentheses, no bar) is written `\sqrt[3]{(\log x)}`, keeping the
  parentheses (PDF 366). A large bare root sign before a big bracketed fraction is
  `\sqrt{\left(…\right)}` (PDF 394).
- A product dot printed on the line between numerals ("1 . 2", "1 . 3 / 2 . 4", "8 . 64²",
  "exp x . exp y") is written `1\,.\,2`. This keeps it distinct from the raised decimal point
  `\cdot` that the book uses for decimals (13·82, ·0003) (PDF 381, 386, 387, 394).
- Hyperbolic functions: `\cosh`, `\sinh`, `\tanh`, `\coth`, `\operatorname{sech}`,
  `\operatorname{cosech}`. Inverse functions are written `\arg\cosh x` ("arg cosh x"). The
  circular inverses use the existing macro: `\arc\tan x`.
- In small type, Greek α has the heavy upright a-shaped glyph described above (see item 1).
- Bold words in running text (exponential series, exponential theorem, Euler's constant,
  PDF 379, 381) are `<term>`. The bold "any" inside an italic sentence (PDF 365) is `<alert>`.

## Not done here

No HTML or PDF build (the worker and reviewer do that), as the job instructs.
