# Notes: ch5, Chapter V, Limits of functions of a continuous variable. Continuous and discontinuous functions (printed pp. 159–184, PDF 179–204)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, figures.md), the book's conventions.md, survey.yml, and ch1 with its notes and review, to follow the house style.
- Pass 1: looked at every page image (PDF 179–204) next to its OCR. The manifest is `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`. The prose comes from the OCR, checked against the page images. The mathematics comes from the page images, zoomed at 300 dpi on every dense passage and at 600 dpi wherever a sign or letter was in doubt. The zooms are in `zoom/`. I added no macros, so `main.ptx` is unchanged.
- Cropped Figs. 37–41 to `assets/ch5-figure-37` … `41` (named by their printed numbers) and checked each crop box on a zoom.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counted the displays on each page against the file. PDF 180–204: 5, 3, 3, 6, 7, 4, 4, 3, 3, 2, 3, 1, 0, 0, 3, 0, 1, 1, 1, 0, 0, 1, 1, 7, 1 (PDF 179 has none). They agree.

## Structure

- §§ 77–90 are `section`s `ch5-art-77` … `ch5-art-90`. §§ 83, 85 and 87 print no title, so their titles are empty.
- Examples XXXV–XL are `exercises` at the end of their articles, and the Miscellaneous Examples are a chapter-level `exercises`. Ids follow ch1: `ch5-ex-XXXVII-14`, `ch5-misc-9`. Bracketed hints stay as bracketed paragraphs.
- The two unnumbered "Ex." items (§ 79, PDF 181; § 80, PDF 182) are inline `exercise`s, `ch5-art-79-ex` and `ch5-art-80-ex`.
- "Definition 1/2/3." (PDF 179–180), "Definition." (PDF 192), "Theorem 1/2." (PDF 201) are `definition`/`theorem` blocks. "A." and "B." (PDF 182–183) are definitions titled "A" and "B". The unheaded italic definitions on PDF 183 (limit as y → 0) and PDF 202 (continuity in two variables) are `definition`s. The unheaded italic statements on PDF 196 (intermediate values) and PDF 199 (inverse function) are `theorem`s, following the standing rule. On PDF 196 the theorem begins with the printed lower-case "if", and "In other words" (printed roman) is inside the italic statement. On PDF 199 the opening "Thus" (printed roman) is inside the statement. Each place has a comment.
- Smaller italic phrases set inside a sentence (§ 80's definition of steadily increasing, § 82's ε–η definition, § 84's restatement, § 90's second definition) stay as `em` in the paragraph.
- Small type: all the Examples (comment at Examples XXXV), the passage and Ex. at the end of § 80 (comments), the Ex. of § 79, and all of § 90 (comment).
- Bold words: defined terms ("an infinity", "simple discontinuity", "oscillatory discontinuity", "upper limit", "lower limit", "limited", "continuous" in § 90) are `term`. Bold emphasis ("and", "numerically", PDF 183) and the bold run-in heads inside examples ("Orders of smallness.", "Orders of greatness.", "Functions which steadily increase…", "Classification of discontinuities.") are `alert`.

## Renumbered divisions

None. The articles keep their printed §-numbers through their ids. PreTeXt also numbers the sections 5.1 … 5.14, as it does in ch1.

## Judgments for a reviewer (with PDF page)

1. **a or α where the glyph and the words disagree.** Following the convention, I wrote a wherever the page prints the hooked italic a, even where the words call for α. Each place was zoomed at 600 dpi and has a comment:
   - PDF 203, Misc. 4: "a + (β/x) + (γ/x²)(1 + ϵ_x)": the first letter is the hooked a, although the words pair it with β and γ (compare Misc. 3's α + (β/x)).
   - PDF 203, Misc. 7: "Find values of α and β such that √(ax² + 2bx + c) − ax − β …", "… − ax − β} = (ac − b²)/2a": α is the round glyph in "values of α", but the hooked a in "− ax" (twice) and in "/2a".
   - PDF 203, Misc. 9: "a = −d/e" (hooked a), though "y = αx + …" and the hint's "y − αx", "(η + αx)" use the round α.
2. **α chosen on the glyph alone, the words being neutral.** PDF 190, Exs. XXXVII. 16, 17, 20: "(sin αx)/x = α. Is this true if α = 0?", "(1 − cos αx)/x² = ½α²", "(tan αx)/x = α, (arc tan αx)/x = α". The glyph is the bold round one of the α in Ex. XXXVI. 5, not the hooked a.
3. **α and a told apart within one formula.** PDF 185, Ex. XXXVI. 5: (a + bx + … + kx^m)/(α + βx + … + κx^μ) → a/α "unless α = 0 … according as a, β have like or unlike signs". Likewise PDF 186, § 83: "a, a/α, a^m, P(a), R(a)"; PDF 199, § 88: φ(a) = α, φ(b) = β, and so on; PDF 203–204, Misc. 3, 9, 10, 11: "α = a/A", "α = 1/a".
4. **"(a)" in Ex. XXXVIII. 20 (PDF 195).** The case labels are "(a)" and "(β)". The first is printed as the italic a of "φ(a)" on the same line, so I wrote a, but the pairing with (β) suggests α. This should be checked.
5. **Conditions printed beneath a function**, as in φ(y) → +∞ with (y → +0) under φ(y), are written `\underset{(y\to+0)}{\phi(y)} \to +\infty`. The parentheses round the condition are kept where printed, and left out where the page has none (y → 0 under lim on PDF 183).
6. **Quotation marks round displayed formulas** (PDF 183, ‘φ(y) → +∞,’ …) cannot be `sq` inside `md`. They are `\text{‘}` and `\text{’}` inside the mathematics.
7. **Footnote mark before an example number** (PDF 189, "*8."): the footnote is attached at the very start of Ex. XXXVII. 8, with a comment.
8. **Footnote on the title of § 89** (PDF 200): hung on the first words "In this paragraph", with a comment.
9. **Figures.** Fig. 38 is printed in the middle of a paragraph of § 84 (PDF 191) and is placed after that paragraph. Fig. 39 is printed in the middle of § 85's paragraph (PDF 193) and is placed after it. Figs. 40 and 41 are side by side in a `sidebyside`. Fig. 37 sits inside Ex. XXXVII. 18. The captions are empty, as in ch1.
10. **Ex. XXXV. 5 cases (i)–(vi)** (PDF 181) are set as a small-type paragraph whose last lines are centred. I made them a paragraph, not a display. The page's first line is indented and the second starts at the margin.
11. **"Ex. 13" of Examples XXXVII** (PDF 189): the numerator and denominator are printed identical, which the hint confirms ("y = 1 except for …"). Not a misprint.
12. **Old not-equal sign** (= with a vertical stroke), PDF 181 (a ≠ b) and PDF 197 (φ(ξ₀) ≠ η): written `\neq`.
13. **Worn figure** (PDF 204, Misc. 14): the exponent of φ(x)/x⁶ is worn (OCR "3"). At 600 dpi it has the bowl of a 6, which "sixth order" agrees with.
14. **Specks**: PDF 181 "is*known" and PDF 188 (before the second φ(x) in Ex. XXXVII. 6) are specks, not printed. Comments only.
15. **"hy no means"** (PDF 181): the page prints "hy" (a damaged or wrong sort for "by"), confirmed on a zoom. It is kept as printed, with a comment.

## What looks wrong in the original (kept as printed)

- PDF 180, end of § 77: "Thus we may say that φ(x) is small … when *n* is large": n where the context calls for x (zoomed).
- PDF 181, Ex. XXXV. 1: "the converse is hy no means true" ("hy" for "by").
- PDF 190, Ex. XXXVII. 14 hint: "lim_{x→+0} (sin x)/x = 0", where the argument gives 1; and "2 sin² ½x < 2(½x)² < ½x²", whose last two members are equal. Both confirmed at 600 dpi.
- PDF 184, § 82: the definition begins "|φ(x) − l| < ϵ … then lim φ(x) = l" just after the text has used ψ(x). As printed.
- PDF 201, Theorem 1 proof: "putting ξ in T if φ(ξ) is limited in (a, ξ)" (φ(ξ) for φ(x)). As printed.
- PDF 203, Misc. 4, 7, 9: hooked a where α is meant (see judgment 1).

## OCR errors corrected from the image (not the printer's)

"Ch. II, l.c." (OCR "Ch. I,"), PDF 187; "Ex. XXXVIII. 1" (OCR "xxxvil"), PDF 202; "Exs. XVI." (OCR "xv."), PDF 181; and every formula (OCR "¢" for φ, "Z"/"S" for ≧/≦, "1" for l, and so on), each read from the image.

## Conventions to add

- A condition printed under a function or an arrow: `\underset{(y\to+0)}{\phi(y)} \to +\infty`, keeping the parentheses as printed. Under lim: `\lim_{x\to a}`.
- ⋛ / ⋚ ("greater than, equal to or less than"): `\gtrless` (> on top), `\lessgtr` (< on top).
- Quotation marks inside a display: `\text{‘}` … `\text{’}`.
- Unnumbered "Ex." in the text of an article: an inline `exercise` with id `<entry>-art-<n>-ex`.
- arc sin, arc cos, arc tan, cosec: `\text{arc sin } x`, `\text{cosec } x`.
- Bold defined terms in the text: `term`. Bold emphasis and bold run-in heads inside examples: `alert`.
- nth root without a vinculum: `{}^n\!\surd(...)` (as ch1 proposed for cube roots).

## Cross-references out of the entry

- To whole chapters: `xref` to ch1, ch2, ch4, ch7.
- To ch1: § 5 is an `xref` to `ch1-art-5` (PDF 197, 200).
- With `<!-- XREF: ... -->` comments: ch4 § 48, § 51 Definition I, § 52, §§ 56–63, § 56, Theorem I, § 64, § 67 (3), the table on p. 130, Examples XXXIII and Ex. XXXIII. 5; ch2 Examples XVI, XVII, Ex. XVII. 11 and 12, § 14 (2), § 21.
- The title of § 79 prints "Ch. IV, §§ 56—63". It is left as text with XREF comments, since an `xref` in a title is avoided.
