# Notes: Preface (PDF 9–14, printed v–x)

## What was done
- I read the skill's SKILL.md, scans.md and pitfalls.md, and `transcription/conventions.md`.
- I took the prose from `./scan pagetext 9 14` and checked every line against the page images. I read the mathematics from zooms: the fractions on PDF 12, the lim notation and inverse functions on PDF 13, and the series on PDF 10.
- I wrote `source/entries/preface.ptx` with page comments `<!-- page v (PDF 9) -->` through `<!-- page x (PDF 14) -->`.
- `./scan validate`: clean, and every reference has its target.
- Displays: PDF 13 has one (the three lim's). The file has one `md`. The other pages have none.

## OCR errors corrected (not misprints)
- "1s" → "is" (PDF 9); "T'raité d Analyse" → *Traité d'Analyse* (PDF 9); "functions of #" → `x` (PDF 10); "1+a+a7+..." → `1 + x + x^2 + \dots` (PDF 10); "[IX" → "IX" (PDF 11); "Tt" → "It" (PDF 12); "am I! fully" → "am I fully" (PDF 12); "JI have" → "I have" (PDF 13); "Serves" → *Series*, "Legons d' Algébre et d Analyse" → *Leçons d'Algèbre et d'Analyse*, "IIT"/"ILI"/"[X" → III/III/IX (PDF 14).
- There are no true misprints in this entry.

## Line-end hyphens joined
- corre-/sponding (PDF 9), dimen-/sions and trans-/formation (PDF 10), conse-/quences, par-/ticularly and any-/thing (PDF 11), in-/trinsically (PDF 12), sugges-/tions (PDF 14). All are joined because the entry prints these words, or their stems, unhyphenated elsewhere ("suggestions", "consequences", "transformation"). "text-book", "book-work", "limit-operations" and "power-series" keep their hyphens because they are printed mid-line with one.

## Judgments for the reviewer
- **References to chapters** (PDF 9, 10, 11, 14): each printed chapter numeral is an `xref` with `text="custom"` to the chapter's entry id (ch1–ch10), so the page keeps its own wording ("Chapters II and III"). "the first chapter" (PDF 9) is a custom `xref` to ch1. I left vague phrases unlinked: "the next four chapters", "the two chapters on the Calculus", "the last two".
- "Miscellaneous Examples to Chapter X" (PDF 14): the `xref` goes to ch10 as a whole, not to the Miscellaneous Examples inside it.
- *Traité d'Analyse* (PDF 9) is italic and generic ("any Traité d'Analyse"), not a particular book, so it is `<em>`, not `<pubtitle>`. *Calculus* in "a new Calculus" (PDF 9) is italic in the print and is `<em>`.
- The fractions d²f/dxdy and d²f/dydx (PDF 12) are inline in the printed line at full size: written `\dfrac{d^2 f}{dx\, dy}` inside `<m>`.
- The "and not lim_{n=∞} …" forms (PDF 13) are in the running line, with their subscripts set below: inline `<m>\lim\limits_{n = \infty}</m>`. Only the preceding line, which stands alone and centred, is a display.
- The arrows under lim (PDF 13) are heavy, barbed arrows: written `\to`. I left a comment.
- arc cos, arg cosh and arg ch (PDF 13): `\arc\cos x` (existing macro), `\arg\cosh x`, `\arg\operatorname{ch} x`.
- **Signature** (PDF 14): "G. H. HARDY." (set right, capitals) and "Trinity College, Cambridge, / September 1908." (small capitals, with *September* in italic) are two plain paragraphs, with a comment describing the layout. The small capitals are written in ordinary case (scans.md). The OCR's "—" after "treatises" on PDF 13 is a speck, not printed text.

## Conventions to add
- `arg ch x` (hyperbolic cosine written "ch"): `\arg\operatorname{ch} x`. A macro `\ch` might be wanted if the chapters use it often.
- Inline lim with a subscript set below, in the running text: `\lim\limits_{...}`.
- References to whole chapters by printed numeral: `Chapter <xref ref="chN" text="custom">N-roman</xref>`.

## Renumbered divisions
- None.

## Unreadable
- None.
