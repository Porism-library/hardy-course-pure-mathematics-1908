# Notes: ch2, Chapter II, Functions of real variables (printed pp. 25–65, PDF 45–85)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, the identifier and numbering references), the book's conventions.md, survey.yml, and ch1's finished file, manifest, notes and review, to follow the same patterns.
- Pass 1: looked at every page image (PDF 45–85) next to its OCR and wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch2.ptx`. The prose comes from the OCR, checked line by line against the page images. All mathematics was read from the page images, with zooms of every dense display and of every a/α, relation sign, and doubtful glyph (300 dpi; 600 dpi where needed). The zooms are in `zoom/`.
- Added one macro to `source/main.ptx`: `\newcommand{\arc}{\operatorname{arc}}`, so that "arc cos x" is written `\arc\cos x` and prints as two words, as the book has it.
- Cropped Figs. 5–24 (`assets/ch2-figure-5` … `24`, with panels 17a–d and 24a–c). I checked the edges of the tight crops with zooms of the same boxes and widened four of them (Figs. 6, 11, 18, 20).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Page comments: one for every printed page, 25–65.
- Displays: I counted the displays on each page against the file. Per page, PDF 45–85: 0, 1, 5, 1, 0, 2, 2, 6, 8, 3, 5, 1, 0, 2, 2, 3, 2, 11, 3, 7, 0, 6, 0, 4, 0, 6, 5, 7, 6, 3, 3, 2, 0, 2, 3, 6, 7, 6, 5, 5, 2. Misc. 22's display runs from PDF 81 onto PDF 82. Where a word stands at the margin of a display line ("then", "or if", "and", "give", "where", "Let"), it stays in the prose and the formula is its own display, following ch1.

## Structure

- §§ 9–24 are `section`s `ch2-art-9` … `ch2-art-24`. § 15 prints no title, so its `title` is empty.
- Lettered kinds of function. The page prints "A. Polynomials." as a run-in heading inside § 13, and "E. The direct and inverse trigonometrical or circular functions." inside § 18; both are titled `paragraphs` (ch2-art-13-A, ch2-art-18-E). In §§ 14, 16, 17 and 19 the letter follows the article number in the heading ("14. B. Rational Functions."), so the letter is part of the section title ("B. Rational Functions").
- Each Examples set is an `exercises` division at the end of its article, titled "Examples N", with the items numbered as printed. The Miscellaneous Examples are a chapter-level `exercises` division.
- **§ 11 closes with two sets, Examples IX and Examples X** (PDF 52–54). PreTeXt allows only one `exercises` division in a section. I made them two `subexercises` (ch2-examples-IX, ch2-examples-X) inside one `exercises` division (ch2-art-11-examples). That division's title, "Examples IX and X", is not printed. **Reviewer, please check in the build** how PreTeXt numbers the exercises of the second subexercises: if it continues from IX (16–20 instead of 1–5), the printed numbers live only in the comments and in the custom text of the xrefs. Every reference to them ("Ex. X. 4", "Exs. IX. 3–9, 11–14") is an `xref` with the printed label.
- The lists of characteristics (1)–(3) in § 9 and of points (1)–(6) in § 14 are `ol marker="(1)"`, with ids on the items so that "(1), (2), (3) of § 9" and "under (3)" are xrefs.
- In § 14, the two paragraphs after point (6) ("The use of the word rational…", "Again, any function…") are set in small type like the points themselves. I put them after the list as ordinary paragraphs, not inside item (6).
- Run-in bold names of exercises ("Change of axes.", "Cylinders.", "Right circular cones.", "Approximate quadrature of the circle.", and others) are exercise `title`s.
- Hints in square brackets stay as bracketed paragraphs, as in ch1.
- Small type in the text (besides all the Examples) is marked with `<!-- small type begins/ends -->`: the convexity paragraph of § 13 (PDF 56), the two paragraphs on Fig. 12 (PDF 58), § 14 from point (1) to the end (PDF 59–60), and the paragraph "We can of course draw any number of planes…" in § 24 (PDF 75).
- Figures stand where they are printed, or after the paragraph that a figure interrupts (recorded in the `Original` comments). Figs. 13 and 14 belong to Ex. XIII. 1 but are printed before the Examples, inside the sentence that opens § 15, so they stay there. Fig. 20 is cited in Ex. XXI. 5 but printed in Ex. XXI. 7, and stays in Ex. 7. Fig. 7 belongs to Ex. VIII. 5 but is printed in Ex. 6, and stays in Ex. 6. Figs. 17 and 24 are one `figure` each, with subfigures for the panels (17a–d in an `sbsgroup` of two rows, 24a–c in one `sidebyside`). PreTeXt letters the panels itself.

## Renumbered divisions

None. The §§ keep their printed numbers through the -art- ids. The Examples sets keep their roman numerals in their titles. The § 11 subexercises are described above.

## Judgments for a reviewer (with PDF page)

1. **a / α.** Following the settled convention, I read α only where the glyph is the heavier, rounder form without the top hook and the words agree. The places:
   - Ex. VII. 4, (p + α/v²)(v − β) = γ and "where α, β, γ" (PDF 47). The page sets "pv = a" (Latin, hooked) just above.
   - Ex. VIII. 1–3 and 6 (PDF 49–50); Ex. IX. 6 and 11 (PDF 52–53); § 13, αx + βy + γ = 0 (PDF 55); Ex. XI. 1, 3 (PDF 54); Ex. XVI. 1 (an angle, PDF 64); Ex. XVI. 10, "say α … 2nπ ± α" (PDF 66); § 22 and § 24 (paired with β, γ, δ, PDF 72, 75–76); Ex. XX. 4 "(α)" (PDF 74); Ex. XXI. 9–12, the semi-vertical angle and qOQ′ = α (PDF 78–79); Misc. 12 (5), 14, 22, 26–31, 41 (PDF 81–84).
   - **Ex. X. 1, "(α) by geometrical reasoning, (β) by means of …" (PDF 53).** I wrote α because of the pairing with (β), but at 300 dpi this glyph is hard to tell from the "(a)" at the start of the example. Please look.
   - **Misc. 6, "the symbols arc cos a, arc tan a denote, for any value of a, … whose cosine or tangent is a" (PDF 80).** At 600 dpi these four letters have the α form (no hook), unlike the hooked a of "(ii) arc tan a" just above (zoom p80-m6c). The words do not call for α, since the letter is a generic value, so I wrote a, as the convention asks. **The glyph and the context disagree here: please decide.**
2. **Upright "0" where the origin O is meant.** In Ex. IX. 5 ("on the same side as 0", PDF 52) and Ex. XXI. 11 ("a cone whose vertex is 0", PDF 78) the page prints an upright zero, not the italic O. I kept 0 as printed, with a comment.
3. **Old-style surds.** Bracketed arguments without a vinculum: `\surd(...)`, `\surd\{...\}`, `\surd[...]`. Cube and fourth roots of bracketed arguments: `{}^3\!\surd(...)`, `{}^4\!\surd\{...\}` (ch1's form). A simple argument: `\sqrt{x}`, `\sqrt[3]{2}`. Where the page prints a vinculum (Ex. XIV. 2, PDF 62; § 23, y = −f ± √(f² − x² − 2gx − c), PDF 73), I wrote `\sqrt{...}`. Misc. 18's large radical over a parenthesised fraction is `\surd\left(\dfrac{2-x}{3}\right)`.
4. **Stacked relation signs.** <, = and > stacked (Misc. 26, 28, 33; PDF 82–83) are written `\lesseqgtr`. < over > without the bar (Misc. 30, PDF 83) is written `\lessgtr`, as in ch1.
5. **"arc cos", "arc tan".** These are written with the new macro: `\arc\cos x`, `\arc\tan\lambda`, `\arc\operatorname{cosec} x`. "cosec" is `\operatorname{cosec}`.
6. **Ex. XVII. 7 table** (PDF 68) is an aligned two-row display, with `\phantom` spacing to keep the columns roughly under each other. **Ex. XVIII. 4** (PDF 71) is written with `cases` for the braces, and *two or none*, *one*, etc. are in `\textit` as printed.
7. **Ex. XVII. 10** (PDF 68). The four aligned lines are printed as one display with "and" at the margin of the fourth. They are written as a three-row display, the word "and", and a one-line display (the convention for marginal words).
8. **Ex. VII. 8** (PDF 48). Only the words are italic in "*the height in inches of policeman C.x, in the Metropolitan Police, at* 5.30 *p.m. on* 8 *Aug.* 1907"; the numbers are roman, and the markup follows that.
9. **Line-end hyphens.** "Co-/ordinate" in the heading of § 10 and "polar co-/ordinates" (PDF 54) are written "coordinate(s)", since the entry prints "coordinates" unhyphenated elsewhere. "dis-/continuous" (PDF 70) is "discontinuous", as printed mid-line on the same page. "sub-class" (PDF 59), "table-napkin" (PDF 79), "common-sense" (PDF 75) and "Gamma-functions" (PDF 67) are hyphenated mid-line and are kept.
10. **Footnote and source styling.** Carslaw's *Introduction to the Calculus* is a `pubtitle`. "Math. Trip." is `em`, as in ch1.
11. **Baseline multiplication dots** ("λ . AP²", Ex. X. 3; "1 . 2", Misc. 19; "√146 . R", Misc. 42) are written `\,.\,`, as in ch1. Numbers with thousands separators are `1{,}000{,}000`.

## What looks wrong in the original (kept as printed)

- PDF 55, § 13: "x = ½, 2, 3, −½, −2, 3". The last value has no minus sign, though the pattern needs −3 (zoom p55-a).
- PDF 80, Misc. 9: the coefficient of x in the circle is printed (⅛n² − ½pn + ½n + q). The elimination gives ⅛n³ (confirmed at 600 dpi, zoom p80-m9b).
- PDF 83, Misc. 37: "If λᵣ = aᵣx + bᵣy + cᵣ", where Lᵣ is meant (zoom p83-m37).
- PDF 49, Ex. VIII. 3: "the line which divides PQ in the ratio μ : λ is the point …" ("line" where "point" is meant). As printed.
- PDF 81, Misc. 18: "use tables.." prints a stray second dot. I wrote one full stop, with a comment, since the mark changes nothing.

## OCR errors corrected from the image (not the printer's)

"CHAPTER IL." for II; "Fie." for "Fig."; "posscbilities" for "possibilities"; "sard" for "said"; "varrables" for "variables"; "eguateon" for "equation"; "Huclidean" for "Euclidean"; "conmon" for "common"; "iP" and other noise in the Misc. 6 display. All mathematics was taken from the image.

## Cross-references out of the entry

- "Ch. I." / "Chapter I." (PDF 55, 58, 75, 84) is an `xref` to ch1. "Misc. Exs. 30" of the last chapter (PDF 63) is an `xref` to `ch1-misc-30`.
- "Ch. IV." (PDF 56) is an `xref` to ch4. "Chh. IX. and X." (PDF 67) are `xref`s to ch9 and ch10.
- ch1's footnote reference "Chap. II, Misc. Exs. 41" can now link to `ch2-misc-41` (Geometrical Constructions for irrational numbers).

## Conventions to add

- Hardy's inverse circular functions, "arc cos x": macro `\arc` (`\operatorname{arc}`), written `\arc\cos x`, with `\operatorname{cosec}` for cosec.
- <, = and > stacked: `\lesseqgtr`.
- Two Examples sets closing one article: one `exercises` division with two titled `subexercises` (pending the reviewer's check of the numbering).
- A run-in lettered heading inside an article ("A. Polynomials."): a titled `paragraphs`. When the letter follows the article number in the heading ("14. B. Rational Functions."), the letter goes into the section title.
- Old barred equals (≠ drawn as = with a vertical stroke): `\neq` (scans.md says the same; ch1 did this too).
