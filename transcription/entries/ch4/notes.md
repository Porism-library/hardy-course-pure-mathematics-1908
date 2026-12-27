# Notes: ch4, Chapter IV, Limits of functions of a positive integral variable (printed pp. 108–158, PDF 128–178)

## What was done

- Read the job, the skill's SKILL.md and its references (scans, pitfalls, identifiers, block classes, numbering), `conventions.md`, `survey.yml`, and ch1's finished transcription and review as a model.
- Pass 1: looked at every page image (PDF 128–178) beside its OCR and wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx` page by page. The prose comes from the OCR, checked against each page image. The mathematics comes from zooms: 300 dpi for every dense display and table, 600 dpi wherever a glyph was in doubt (zooms are in `zoom/`). No macros were added, so `main.ptx` is unchanged.
- Cropped Fig. 35 (PDF 139) and Fig. 36 (PDF 142) to `assets/ch4-figure-1` and `ch4-figure-2`, and checked each crop against a zoom of the same box.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counted the displays on every page (PDF 128–178) against the file; the counts agree. Lines with a word at the left margin ("Let", "Then", "and", "or", "Hence") are displays, with the word left in the prose.

## Structure

- §§ 43–76 are `section`s `ch4-art-43` … `ch4-art-76`. Articles that print no title have an empty `title`.
- Each Examples set is an `exercises` division at the end of its article, titled "Examples XXVI" and so on. The Miscellaneous Examples are a chapter-level `exercises` (`ch4-misc-examples`).
- The definitions, Theorems I–V, the unnumbered "Theorem." of § 64 and its Cor. 1 and Cor. 2 are `definition`, `theorem` and `corollary` blocks. PreTeXt prints its own headings (Definition 4.x, …), and the printed labels are in `Original` comments. Citations are `xref text="custom"` with the printed words ("Definition I.", "Theorem II").
- § 57's numbered italic results 1–7, and the italic statements (7), (9), (10) and (11) of § 70, are `proposition`s, as the standing rule asks for statements set as theorems without a heading. § 70's upright statements (1)–(6) and (8), and all of § 74's (1)–(11), which are upright, stay numbered paragraphs.
- "Example." (§ 46) and "Ex." (§§ 66, 68) are `example` blocks.
- The tables of §§ 57, 59 and 61 are bare `tabular`s. On PDF 152 the example tables for Cases 7 and 9, and for Cases 11 and 13, are printed side by side under a vertical rule; here each case is its own `tabular`, one after another (a typographic difference).

## Renumbered divisions

None. The §§ keep their numbers through the `-art-` ids and the `Original` comments. The labels A, B, C are words in the titles of §§ 56, 58 and 61, not divisions.

## Judgments for a reviewer (with PDF page)

1. **Two Examples sets in one article (PDF 143–147 and 165–169).** § 55 ends with Examples XXVII *and* XXVIII, and § 71 with XXXI *and* XXXII. PreTeXt allows only one `exercises` division per section. So XXVIII is an `exercisegroup` titled "Examples XXVIII" inside the division of XXVII, and XXXII likewise inside XXXI. The consequences:
   - PreTeXt numbers those exercises on from the first set: XXVIII's 1–12 print as 22–33, and XXXII's 1–18 as 10–27.
   - The `exercisegroup` must have an `introduction`, and the page prints none, so it is an empty `<p/>`, with a comment.
   - Every citation ("Ex. XXVIII. 7", "Ex. XXXII. 9") is an `xref text="custom"` that keeps the printed number.

   The reviewer may prefer another arrangement. The book will need the same rule wherever two sets share an article.
2. **a / α (PDF 161, 162, 166, 168, 175–177).** At 600 dpi the book's small type has two shapes: a lighter, round italic a and a bolder, hooked α. The case that settles it is Misc. Ex. 20, on PDF 176–177, where the roots α, β and the coefficients a, b, c stand side by side. I read α where the bold glyph and the words agree: § 68's "if α > 1 … α^{n(n−1)} = β" (which refers back to § 67's α); Ex. XXXI. 5's "the greater of α and β"; the recurring (dotted) digits in Ex. XXXI. 2; the "positive root α" of Misc. Exs. 10–12; and Misc. Exs. 19–22. Everywhere else I wrote a. Two places should be checked:
   - **Ex. XXXII. 3 (PDF 168)** prints the first label "(a)" with the light glyph, though the next two labels are (β) and (γ). It is written as the glyph shows: (a).
   - **Misc. Ex. 19 (PDF 176)** says nothing in its own words to make the letter α, but its glyph is the bold one, and Ex. 20 cites it for expanding 1/(x − α). Written α.
3. **Ex. XXXI. 2 (PDF 166).** The formula is ·a₁a₂…a_m α̇₁α₂…α̇_n = (a₁a₂…a_m α₁…α_n − a₁a₂…a_n)/(99…900…0), with the letters as the glyphs show. The last group is printed with subscript n.
4. **Bold words in running text.** "a class", "finite", "infinite", "an infinite number", "tends to infinity", "large", "limit", "oscillates", "convergent infinite series" and "divergent" are definitions in bold, written `term`. Bold used for emphasis ("simply", PDF 131; "There is no number 'infinity':", PDF 134; "purely negative", PDF 143; "A limit is not a value of the function:", PDF 141) is written `alert`.
5. **The quotation that closes inside a display (PDF 138).** The short form of Definition I opens a single quote before "if, given …" and closes it after the display's full stop ("… = l.'"). It is written `<lsq/>` at the opening and `\text{'}` inside the display.
6. **Small type.** Besides all the Examples, these are in small type, marked with `<!-- small type begins/ends -->` comments: the illustrations in §§ 43, 46, 49, 51, 54, 56–59, 61, 65, 66, 70 and 74, and all of §§ 44 and 68.
7. **Figures inside the text.** Fig. 35 is printed between the display "lim φ(n) = l," and "if, when once …" (PDF 139); it is placed after that paragraph. Fig. 36 stays inside Ex. XXVI. 1, where it is printed.
8. **Footnote † on Misc. Ex. 9 (PDF 175)** follows the number "9". PreTeXt allows no footnote there, so the note hangs on the first word "If", with a comment.
9. **"For the functions φ(n) = 0, 1," (PDF 141).** The formula stands on the same line as the words, set apart from them. It is written as a display.
10. **Pencil marks (PDF 156).** A reader underlined "Definition" and marked above "if". They are not transcribed; there is a comment.
11. **Faint marks kept at their sensible reading:**
    - PDF 132, Example (v): a speck above the minus sign (read as a minus).
    - PDF 130: a speck between "or" and "positive".
    - PDF 155: a speck in "show that.in all cases" (read "that in").

## What looks wrong in the original (kept as printed, each confirmed on a 300-dpi zoom)

- PDF 138: "Thus if φ(x) = 1/n, l = 0" (φ(x) where φ(n) is meant).
- PDF 142: "the following functions of x as n tends to ∞" (Examples XXVI).
- PDF 145: Ex. XXVII. 6, "n³ + (−1) n²", with no index on (−1).
- PDF 146: Ex. XXVII. 12, "If n is integral … If n is rational" (θ meant).
- PDF 148: "|φ(n) + ψ(n) − a − b| ≦ |φ(n) − a| + |φ(n) − b| < δ" (the second modulus should be ψ(n) − b).
- PDF 158: "if e.g. φ(n) < 3 − (1/n)" (= expected).
- PDF 161: "Hence, by the theorem of § 65" (the theorem is in § 64). The xref goes to § 65 as printed.
- PDF 163: the series is printed u₀ + u₁ + … from "Thus to say that the series …" on, though u₁ + u₂ + … is used just above and s_n is "the sum of the first n terms".
- PDF 166: Ex. XXXI. 2, the last group of the numerator has subscript n (see Judgment 3).
- PDF 168: Ex. XXXII. 7, "s = 1 + r(1 + r² + …)" (1 + r + r² + … expected).
- PDF 169: "Thus in § 69 we came across the function f(x)": f was found in § 68. The xref goes to § 69 as printed.
- PDF 173: § 76, "unless n = 1" (x = 1 expected).
- PDF 175: Misc. Ex. 13, "their common limit is ⅓(a₁ + 2a₂)" (x₁, x₂ expected).
- PDF 178: Misc. Ex. 28, "lim s_n = l" with "x → ∞" printed under the lim.

## OCR errors corrected from the image

These were the OCR's, not the printer's: "Britesh" for British, "lamt" for limit, "svmply" for simply, "Napierian" (OCR "MVamerian"), and the usual misreadings of ∞ as "o"/"0" and ≧ as "Z". Every formula was taken from the image.

## Conventions to add

- A two-letter old-style root of a bracketed quantity, or of a symbol with a compound index (ᵍ√(p/q)^p, ⁿ⁺¹√(n+1), ⁿ√(n!), ⁿ⁻¹√β): `{}^q\!\surd(p/q)^p`, as ch1 proposed. A simple root (ⁿ√x, ᵏ√G, ⁿ√β): `\sqrt[n]{x}`.
- "Cis" (PDF 173, 177): `\operatorname{Cis}`.
- An arrow with "(n → ∞)" printed under it (1/n → 0): `1/n \underset{(n\to\infty)}{\to} 0`. A lim with its subscript: `\lim_{n\to\infty}`, kept with parentheses where the page prints them ("lim" over "(n→∞)", PDF 137).
- The stacked > over < (PDF 162, 177): `\gtrless`.
- The old not-equal sign (= with a vertical stroke, PDF 154, 168, 174): `\neq`, as in ch1.
- Recurring decimals with dots: `\cdot 217\dot{1}\dot{3}`.
- "sgn" printed in italics: `<em>sgn</em>` in prose, `\mathit{sgn}` in mathematics.
- "Math. Trip." is printed in this chapter (not "Math. Tripos"), so it is kept as "(<em>Math. Trip.</em> 1903.)".
- Bold for emphasis in running text is `alert`; bold for a term being defined is `term`.
- Two Examples sets in one article: the second is a titled `exercisegroup` with an empty introduction (Judgment 1).
- "A.D." printed in small capitals: written "A.D.".

## Cross-references out of the entry

- `xref`s to whole entries: Chapter II / Chap. II / Ch. II (PDF 128, 131, 169), Chap. I (PDF 129, 156), Ch. III / Chapter III / Chap. III (PDF 138, 147, 174, 177), Ch. IX (footnote, PDF 175).
- `xref`s into ch1, which is transcribed: Chap. I. § 8 → `ch1-art-8` (PDF 129); Ex. I. 4 → `ch1-ex-I-4` (PDF 167).
- XREF comments: "§§ 25 et seq." → `<!-- XREF: ch3, § 25 -->` (Ex. XXXIV. 5, PDF 174); "§ 34" → `<!-- XREF: ch3, § 34 -->` (Misc. Ex. 20, PDF 177).
