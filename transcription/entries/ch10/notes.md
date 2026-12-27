# Notes: ch10, Chapter X, The general theory of the logarithmic, exponential, and circular functions (printed pp. 376–414, PDF 396–434)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md), the book's conventions.md, survey.yml, and ch1's transcription and notes as the book's model.
- Pass 1: looked at every page image (PDF 396–434) next to its OCR and wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch10.ptx`. Prose comes from the OCR, checked against the page images. Mathematics comes from the page images, with 300-dpi zooms of the dense displays and 600-dpi zooms where a glyph was in doubt (zooms in `zoom/`). No macros added; `main.ptx` is unchanged.
- Cropped Figs. 69–79 to `assets/ch10-figure-69` … `79` and checked the crop boxes with zooms (Figs. 70, 71, 76, 79).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counted the displays on each page against the file: 3, 3, 8, 8, 2, 4, 6, 4, 5, 7, 4, 8, 4, 8, 7, 6, 10, 7, 5, 7, 12, 11, 7, 9, 12, 9, 11, 5, 7, 7, 7, 8, 8, 3, 6, 6, 2, 0, 7 (PDF 396 to 434). The counts agree.

## Structure

- §§ 199–220 are `section`s `ch10-art-199` … `ch10-art-220`. §§ 200, 202 and 219 print no title, so their `title` is empty.
- The Examples sets XCV–C are `exercises` divisions at the end of their article (XCV in § 204, XCVI in § 210, XCVII in § 214, XCVIII in § 217, XCIX in § 219, C in § 220). The Miscellaneous Examples are a chapter-level `exercises`. Bold run-in heads in exercises ("The functional equation satisfied by Log z", "Logarithms to any base", …) are the exercise's `title`.
- Definition, Theorem, Corollary (PDF 407), Definition (PDF 409), Theorem (PDF 426) are blocks without titles; "Example." (PDF 419) is an `example`. No "Proof" is printed, so the arguments are plain paragraphs.
- Labelled displays are hand `\tag`s, since the numbering restarts in each article (and inside Ex. XCV. 3, Ex. XCVII. 10, Misc. 20). Punctuation printed after a label ("(1),") is left out and noted in a comment.
- Small type, marked by `<!-- small type begins/ends -->`: all of § 202, § 205, § 213, § 214's text, § 215; the "principal value" paragraphs of § 210 (PDF 410); the ±iz paragraphs of § 219 (PDF 424); and all the Examples.
- The footnote on the heading of § 216 ("exp z*") hangs on "We saw", the first words of the article, since a `title` holds no footnote.
- Figures 75–79 are printed between Misc. Exs. 27/28, 29/30 and after 30; each is placed at the end of the exercise it follows (a `figure` may not stand directly in a chapter after an `exercises`). Figs. 70–73, set beside the text, follow the paragraph they stand beside. None has a caption beyond "Fig. N.", so captions are empty.

## Renumbered divisions

None. The §§ keep their printed numbers through the `-art-` ids; the Examples sets keep their roman numerals in their titles.

## Questions for a reviewer (with PDF page)

1. **a or α where glyph and context disagree.** The clear α of this chapter (PDF 409, § 209/210: `e^α`, `pα/q`, `α = log ρ`) has a crossed tail; I wrote α only there. In the following places the words would suggest α but the page prints an italic a; following the conventions I wrote **a**:
   - PDF 428, Misc. Ex. 2: θ = mπ + a ± i log …, "and a is the least angle whose cosine and sine are a/√(a²+b²) …" — the angle and the coefficient a are printed with the same letter (600-dpi zoom). This one changes the mathematics if read as printed.
   - PDF 428, Misc. Ex. 7 hint: f(a cos a, b sin a), u = exp ia, Σa — the eccentric angle and the semi-axis a share the letter.
   - PDF 416–417, Ex. XCVII. 10–13, 15: cos ζ = a + iβ, (a/cosh η)² + (β/sinh η)² = 1 — paired with β, but the glyph has the hooked top of Latin a (600-dpi zoom). Likewise Misc. Ex. 36 (PDF 434), a + iβ.
   - PDF 418, § 215: φ(x, a, β, …), "where a, β, … are constants" (hooked a). In the same article the display ∫dx/(x²−a²) = (1/2a) log{(x−a)/(x+a)} and "when a is real", "write ia instead of a" use a rounder, heavier a, while equation (3) and what follows use the ordinary a; all are read a, as one quantity.
   - PDF 432, Misc. Ex. 26: Σ a_n z^{nai}, "where a is real": the rounder a again, read a (it continues Misc. Ex. 24, Z = z^{ai}, "where a is real").
2. **"Log z" in § 203** (PDF 400): "The value of Log z is thus defined …", "the value of Log z resulting …", where the article otherwise writes Log ζ. As printed (300-dpi zoom).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 399, § 202: the second line of the inequality has the lower limit t₂ (∫_{t₂}^{t₁} √(φ′²+ψ′²) dt) where t₀ is meant.
- PDF 418, § 215 (2): ∫dx/√(x²−a) = arc sin{x/√(−a)} "according as a > 0 or a < 0"; the root should be √(−a−x²) or the like.
- PDF 421, Ex. XCVIII. 6: the hint opened by "[We have" has no closing bracket; the last line ends in a run of dots.
- PDF 422, § 218: the general term is printed (−1)^m z^m/m, where the series z − ½z² + ⅓z³ − … gives (−1)^{m−1}.
- PDF 424, § 219: log(1 ± iz) = ±iz − ½z² ∓ ⅓iz³ + ¼z⁴ ± ⅕iz⁵ − …: the z⁴ term is printed with a plus sign (it should be −¼z⁴).
- PDF 431, Misc. Ex. 24 ends a question with a full stop ("… along the real axis.").

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 396: "polynomials, as a 'rational function'": a comma with a speck above it, which could be taken for a semicolon.
- PDF 416, Ex. XCVII. 8: the ζ in the heading "cos ζ = a" is partly blotted.
- PDF 431, Misc. Ex. 23: a stray mark below the exponent i of Z^i.

## Other judgments

- References to Examples sets whose chapter the page does not name are written with `<!-- XREF: chN, … (probably; the chapter is not printed) -->`: Ex. LVIII. 1 (ch7), Exs. LXXXII. 3, LXXXIII. 6, 7 (ch8), Ex. XVIII. 5 (ch2). § numbers were assigned to chapters by the survey's ranges (ch2 §§ 9–24, ch3 25–42, ch5 77–90, ch6 91–128, ch7 129–147, ch8 148–177, ch9 178–198).
- "pp. 228–9" (§ 205, PDF 406) points into ch6 § 118: printed words kept, with `<!-- XREF: ch6, § 118, pages 228-229 (PDF 248-249), equations (2) et seq. -->`. "pp. 225 et seq. of Mr Bromwich's Infinite Series" is outside the book, plain text.
- Small-capital roman numerals in references (Ex. xcv. 3, lxxxix, lviii, lxxxii, lxxxiii, xviii, i–vii, i–viii) are written in capitals, as ch1 did.
- "arc tan", "arc cos", "arc sin", "arc cot" are printed as two words: `\operatorname{arc\,tan}` etc. "Log", "am", "Cis", "cosec" are `\operatorname`.
- Baseline-dot products in Ex. C. 3 (1 . 3 . 5) are `1\,.\,3`, as in ch1.
- Line-end hyphens: "ex-pressions" (PDF 425), "hyper-bolas" (PDF 430), "equi-angular" (PDF 429) are joined, as the entry prints "expressions", "hyperbolas", "equiangular" elsewhere; "right-hand" and "left-hand" keep their hyphens (printed mid-line).
- The italic words in Misc. Ex. 27's display ("concentric circles", …) are `\textit{}` inside the display.

## Conventions to add

- Inverse circular functions printed as two words: `\operatorname{arc\,tan}`, `\operatorname{arc\,cos}`, `\operatorname{arc\,sin}`, `\operatorname{arc\,cot}`.
- General logarithm and amplitude: `\operatorname{Log}`, `\operatorname{am}`, `\operatorname{Cis}`, `\operatorname{cosec}`.
- ϖ (perpendicular, § 218): `\varpi`.
- A brace grouping several lines under one label: `\left.\begin{aligned} … \end{aligned}\right\} \tag{1}` in one `mrow`.
- a / α: this chapter prints, besides the ordinary italic a and the crossed-tail α, a rounder, heavier italic a (PDF 418, 428, 432) that is not α; it should not be read as α by shape alone.

## Cross-references out of the entry

- Whole chapters: Ch. III, VI, VIII, IX as `xref` to ch3, ch6, ch8, ch9.
- §§ 16, 17, 23 (ch2); §§ 34, 35, 36 (6), 37, 40, 41, 36 and 42 (ch3); § 90 (ch5); §§ 94, 95, 118 (ch6); §§ 137, 139, 146, 147 (ch7); §§ 173, 176, 177 (ch8); §§ 187, 194–198 (ch9): printed text plus `XREF` comments.
- Ex. LXXXIX. 4, 5, 19, 21 (ch9); Misc. Exs. 29, 34 and Exs. 21 of Ch. III (ch3).
