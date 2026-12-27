# Notes: ch1, Chapter I, Real variables (printed pp. 1–24, PDF 21–44)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md, numbering.md), the book's conventions.md and survey.yml.
- Pass 1: looked at every page image (PDF 21–44) next to its OCR and wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch1.ptx`. The prose comes from the OCR, checked against the page images. The mathematics comes from the page images, zoomed (300 dpi, 600 dpi where a sign was in doubt) on every dense display: zooms are in `zoom/`. I added no macros, so `main.ptx` is unchanged.
- Cropped Figs. 1–4 to `assets/ch1-figure-1` … `4`, and checked each crop's edges with a zoom of the same box.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counted the displays on each page against the file: 4, 6, 3, 1, 1, 3, 3, 2, 3, 5, 7, 4, 2, 5, 3, 5, 2, 5, 3, 4, 11, 5, 9, 7 (PDF 21 to 44). The counts agree.

## Structure

- Articles §§ 1–8 are `section`s with ids `ch1-art-1` … `ch1-art-8`, so their printed numbers show. § 6 prints no title, so its `title` is empty.
- Each "Examples I." … "Examples VI." set is an `exercises` division at the end of its article. The title carries the printed numeral ("Examples I"), and the items are `exercise`s numbered 1, 2, … as printed. The "Miscellaneous Examples on Chapter I." set is a chapter-level `exercises` division.
- Hints and remarks in square brackets stay as bracketed paragraphs inside the exercise. They are not made into `hint`, which would add a word and drop the brackets.
- "Definitions." (PDF 23) and "Definition." (PDF 26) are `definition`s, "Theorem." (PDF 30) is a `theorem`, and "Corollaries. (i) … (ii) …" (PDF 30) is a single `corollary`, all without titles. PreTeXt will print its own headings and numbers ("Definition 1.1", …). The printed headings are recorded in `Original` comments. The argument after the theorem has no printed "Proof", so it is plain paragraphs.
- Displays labelled (1)–(5) in § 1 and (1) in § 2 are hand-labelled with `\tag`, because the numbering restarts in every article. They are cited with `xref text="custom"`. Where the page prints punctuation after the label ("(1),", "(2)."), it is moved before the tag.

## Renumbered divisions

None. The §§ keep their printed numbers through the `-art-` ids. The Examples sets keep their roman numerals in their titles, although PreTeXt also gives each `exercises` division a number of its own.

## Judgments for a reviewer (with PDF page)

1. **a / α (the convention leaves this unsettled; each occurrence is flagged here).** I chose α in these places, from the words (paired with β) and from the glyph, which is bolder and rounder than the page's italic a:
   - PDF 29: √M = (p/q)√(α/β), √N = (r/s)√(α/β).
   - PDF 39, Misc. 2: αx + βy + γz = 0 (twice).
   - PDF 40, Misc. 12 hint: α + β√p + γ√q + δ√pq; "where α, β, etc.".
   - PDF 42, Misc. 24: "rational numbers α, β", ∛(7+5√2) = α + β√2.
   - PDF 43, Misc. 25 hint: {α + β√(…)}³, "where α and β are rational".
   - PDF 43, Misc. 26: α = ⁿ√A, "polynomial in α", and the α in each of x, x², …, xⁿ. This glyph matches the α of the Misc. 25 hint and differs from the italic a of "a − b³" just above.
   - PDF 44, Misc. 32: α₀, α₁, …, αₙ (algebraical coefficients) and αᵣ in the hint, against the Latin coefficients a₀,ᵣ, a₁,ᵣ, … (integers). This one changes the mathematics, so the reviewer should look.
2. **Cube roots of bracketed quantities** (∛(4+√15), ∛(p/q), ∛{n+√(n²−1)}, ∛(7+5√2)) are printed as old-style surds with index 3 and no vinculum. I wrote them `{}^3\!\surd(...)`, by analogy with the convention's `\surd(...)`. Simple ones (∛2, ∛A, ⁿ√A, ^q√(n^p)) are `\sqrt[3]{2}` and the like. Misc. 25, where the page prints a vinculum, is `\sqrt[3]{…}`.
3. **Short radicals over two letters.** √MN (PDF 29) and d√pq (Misc. 11 and 12, PDF 40) are read as covering MN and pq, as the mathematics requires. Misc. 9 prints d√(pq) for the same thing. Each place has a comment.
4. **Small type.** Besides all the Examples, these passages of the text are set in small type: the alternative proof that √2 is irrational (PDF 26); the formal proofs in § 5 (PDF 32–33); all of § 7 (i), PDF 35–36. They are ordinary paragraphs, marked by `<!-- small type begins/ends -->` comments.
5. **Figures inside paragraphs.** Fig. 2 is printed between "triangle" and "ABC such that…" (PDF 25), and is placed after that paragraph. Figs. 1, 3 and 4 fall between paragraphs and stay where they are printed. None has a caption beyond "Fig. N.", so the captions are empty.
6. **Footnote † on PDF 28** has two paragraphs ("I.e. there are two values…" and "When b² = ac…"). It is joined into one `fn`, with a comment.
7. **Small-capital abbreviations**: "Euc. vi. 12", "Euc. vi. 13", "Euc. ii. 11" and "l.c.m." are printed in small capitals. They are written "Euc. VI. 12", "VI. 13", "II. 11", "L.C.M.".
8. **Baseline-dot products** "1 . 2 . 3 … k" (Misc. 3), "k . BC" (PDF 24), "AB . AC" (Misc. 6) and "√p . √q" (PDF 29) are written `1\,.\,2`. The raised dots in "7·1611 + 3" (Misc. 3, where they mean multiplication) are written `7{\cdot}1611`.
9. "**text-books**" (Misc. 4, PDF 40) is hyphenated at a line end. The entry does not print the word anywhere else, so the hyphen is kept.
10. **Displays with a word at the margin** ("Then", PDF 21; "If", Ex. IV. 4, Misc. 20, 25, 32; "[The result is", Misc. 33; "[We have equations", Misc. 31; "Similarly"/"Hence", Misc. 26; "[For example", Misc. 3) are displays, with the word left in the prose. Ex. IV. 8's bracketed "[We obtain …]" line is one display, with the brackets and words inside it.
11. **Old not-equal sign** (= with a vertical stroke), Ex. II. 6 (PDF 27), is written `\neq`. The "ab ≠ 0" on PDF 42 is printed with a slash.
12. **Misc. 28 and 33.** The hint's closing "]" falls at the end of the displayed formula, so it is written inside the `md`.

## What looks wrong in the original (kept as printed)

- PDF 36: z₁ = A₀P′ = ∛(4 − √15). It should be 4 + √15. Confirmed at 600 dpi; it is not an OCR error.
- PDF 43, Misc. 26: x² = l₂ + m₂α + … + r₁α^{(n−1)/n}. The page has r₁ where the pattern gives r₂.
- PDF 24: "any segment of it by all the points which lie between its end points": a word seems missing ("is bounded"?). As printed.
- PDF 22: "we agree to regard BB" just after the display A₀A₀/A₀A₁ = 0. As printed.

## OCR errors corrected from the image (not the printer's)

"y is nearly equal to x" (OCR "2"), PDF 33; "Euc." (OCR "Hue."/"Buc,"); "ab initio" (OCR "ab tnitio"); "x³ = 2" (PDF 36); and the usual errors in the mathematics. Every formula was taken from the image.

## Conventions to add

- Cube (or nth) root of a bracketed quantity printed without vinculum: `{}^3\!\surd(...)`. A simple argument: `\sqrt[3]{2}`.
- A stacked < over > (PDF 38): `\lessgtr`.
- Baseline multiplication dot: `1\,.\,2`. A raised multiplication dot between numerals: `7{\cdot}1611`. A raised decimal point: `1{\cdot}4` (braced, so that no binary-operator space appears).
- Small type in running text: a pair of comments, `<!-- small type begins -->` … `<!-- small type ends -->`.
- Examples sets: an `exercises` division titled "Examples N" at the end of the article. Exercise ids `<entry>-ex-<roman>-<n>`, misc ids `<entry>-misc-<n>`. Citations "Ex. II. 4" are `xref text="custom"`.
- Small-capital roman numerals and abbreviations (Euc. vi. 12, l.c.m.) are written in capitals.
- Tripos attributions "(*Math. Tripos*, 1903.)" stay at the end of the statement, with "Math. Tripos" as `em`.

## Cross-references out of the entry

- "Chap. IV" (Ex. I. 4), "Chap. II" (footnote, PDF 28), "Chap. III" (footnote, PDF 28): `xref` to ch4, ch2, ch3.
- "Misc. Exs. 41" of Chap. II: `<!-- XREF: ch2, Miscellaneous Examples on Chapter II, 41 -->`.
