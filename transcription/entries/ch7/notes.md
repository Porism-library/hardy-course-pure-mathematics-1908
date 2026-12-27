# Notes: ch7, Chapter VII, Additional theorems in the differential and integral calculus (printed pp. 251–295, PDF 271–315)

## What was done

- Read the job, the skill's SKILL.md, `references/scans.md` and `references/pitfalls.md`, `conventions.md`, `survey.yml`, the review files, and ch4's transcription and notes as a model for structure (sections `chN-art-§`, `exercises` per Examples set, chapter-level Miscellaneous Examples, small-type comments, hand `\tag` labels).
- Pass 1: went through every page (PDF 271–315) with its OCR beside it and wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch7.ptx` page by page. The prose comes from the OCR, checked against each page image. All the mathematics was read from the page images, with zooms (in `zoom/`) for every dense display and every doubtful glyph, and 600 dpi where a/α or a misprint had to be settled. No macros were added, so `main.ptx` is unchanged.
- Cropped Figs. 55–63 (eleven assets, `assets/ch7-figure-1` … `-11`) and checked each crop against the page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counted the displays on each page against the file. Lines with a word at the left margin ("Now", "Hence", "where", "then", "and", "or", "but", "so that") are displays, with the word left in the prose or set as `\text{}` inside the row when it belongs to a multi-row display.

## Structure

- §§ 129–147 are `section`s `ch7-art-129` … `ch7-art-147`. §§ 138, 139 and 140 print no title and have an empty `title`.
- Each Examples set (LVII–LXVIII) is an `exercises` division at the end of its section. Exercises that print a bold run-in title ("Approximation to the roots of equations", "The Binomial Series", "Contact of a circle with a curve", "Independent and non-independent functions", "Fourier's integrals", "The Second Mean Value Theorem", "Bonnet's form of the Second Mean Value Theorem", "Homogeneous functions", "Approximate Values of definite integrals") have it as their `title`. Examples LXV's heading includes "Calculation of the definite from the indefinite integral", which is kept in the division title.
- No section had two Examples sets, so ch4's `exercisegroup` workaround was not needed.
- Small type (§ 141, § 147, and the passages in §§ 133, 136, 142, 144, 146) is marked with `<!-- small type begins/ends -->` comments. All Examples are in small type, as everywhere in the book; that is not marked.

## Renumbered divisions

None.

## Judgments for a reviewer (with PDF page)

1. **Italic statements made into blocks (standing rule).** The § 131 test (PDF 277) is a `proposition`; the § 132 theorem (PDF 278) and § 144 (6), (7), (8) (PDF 301–302) are `theorem`s; the definitions in § 137 (PDF 293) and § 139 (PDF 294) are `definition`s. The printed labels (6), (7) stay at the start of the statements; (8) is the display's `\tag`; (9) is in the title "(9) The Generalised Mean Value Theorem for integrals". § 132's cases (1)–(4) are paragraphs inside the theorem's statement. References to these ("apply (6)", "follows from (7)", "Theorem (9) of § 144") are `xref text="custom"`.
2. **Labels printed at the left.** § 137 (2), (3), § 144 (1)–(5), Ex. LXIV. 11 (i), (ii) and Misc. Exs. 1 and 8 print their labels at the left of the display. They are `\tag`s, which set them at the right (typographic). § 137's (1) is a paragraph, not a display, so it is a `p` with an id.
3. **§ 142 prints (1) twice** (PDF 297, "area PpqQ = ∫…", and PDF 298, "The number ∫…"). Both are kept as `\tag{1}` (`ch7-art-142-eq-1`, `-eq-1b`). Nothing cites either.
4. **a / α, following conventions.md.** α was read where the glyph is the bold, round one and the words make it an angle or pair it with β: § 130 interval (a − α, a + α) (PDF 275); Ex. LXI. 5 denominator αx² + 2βx + γ (PDF 280; the glyph difference from the numerator's a is slight, and here the pairing with β, γ decides it); Ex. LXI. 16 (a cos α, b sin α) (PDF 282); § 141 angle α (PDF 296); Ex. LXV. 6 (PDF 299); Ex. LXVII. 12 (PDF 303); Misc. Exs. 4–7 (a < α < b and f‴(α), f⁽⁵⁾(α), checked at 600 dpi, PDF 309); Misc. Exs. 24, 26, 32, 40–42 and the cubic α + βx + γx² + δx³ in 43 (PDF 312–315). **Ex. LVII. 11 (PDF 274)** prints "where a is small" with a glyph a little rounder than the a of "ax", but the words make it the same constant as in ax, (1 − a)π, so it is written a throughout. A reviewer may want to look at this one.
5. **Ex. LXIII. 2 labels (a), (b)** are written as italic letters in math, as printed.
6. **Figures.** Figs. 55, 56, 57, 59, 60 are printed beside the text; each is placed after the paragraph that holds it. Fig. 56 stays inside Ex. LXII. 2. Fig. 58a–c is one `figure` with three subfigures in a `sidebyside`, so references to "Fig. 58 b" etc. go to the subfigures (PreTeXt labels them (a), (b), (c)). No figure prints a caption besides its label, so captions are empty.
7. **Footnote marks on numbers or titles.** Ex. LXVII. 8 ("8*.", PDF 303) and Misc. Ex. 17 (on the title "Homogeneous functions*", PDF 311): the notes hang on the first word "If", with comments.
8. **The page references** "p. 169, footnote" (§ 141, PDF 296) and "quoted on p. 236" (footnote, PDF 313) point into ch5 and ch6, which are not transcribed yet. They are printed text with `XREF` comments. "equation (2), p. 252" (Ex. LVII. 13) is an `xref` to § 129's display (2).
9. **References to ch6 and ch5, which are not transcribed:** §§ 102, 103–4, 106, 108, 112, 127, Theorem (3) of § 94, Th. B of § 102 (ch6); §§ 86, 90, Ch. V Misc. Ex. 9 (ch5). Examples sets outside this chapter: "Ex. xli. 6", "Ex. xlviii. 22" (probably ch6), "Ex. lv. 3", "Ex. lv. 9" (ch6, since ch6 ends with LVI), "Ex. xxxvii. 14" (probably ch5). All have `XREF` comments. References into ch4 (Ex. xxx. 12, Misc. Ex. 5) and ch2 (§ 23) are `xref`s, since those files hold the targets.
10. **Faint marks kept at their sensible reading** (comments in the file):
    - PDF 274, Ex. LVII. 11: the last letter of "are" is damaged.
    - PDF 293: a speck above the space after "follows".
    - PDF 296: a speck beside the last plus sign of "AD + DE + EB".
    - PDF 315: a reader's pencil mark over the fraction ⅙ in Misc. Ex. 43 (not transcribed).

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 275, Ex. LVIII. 1: "|fⁿ(x)| ≦ 1", the index printed without brackets.
- PDF 278, § 132 case (4): "as x → 0", where x → ξ is meant.
- PDF 287, § 136: "φ(x + h) − φ(x) = hf′(x + θh)" and "δy = f′(x + θδx) δx": f′ where φ′ is meant (600 dpi).
- PDF 294, § 139: the common limit is printed with a lower-case s, where § 138 calls it S.
- PDF 296, § 141: "two sequence of numbers".
- PDF 302, § 144 (7): "L ≦ F(x) ≦ G", a capital F where f is meant.
- PDF 304, Ex. LXVII. 13: the first line of the display has ∫ φ(x) dx without modulus signs on the left (still true as written, but the result being proved has them).
- PDF 305, Ex. LXVIII. 2: "f⁽ᵐ⁻¹⁾x", "f⁽ᵐ⁻²⁾x", without brackets round the argument.

## OCR errors corrected from the image

The OCR's mathematics was not used. In the prose, among others: "/’(x)" for f′(x), "arp" for "are", "seg." for "seq.", "ereater" for "greater", "Hence" read as "“ence", "Oalculation" for "Calculation", "d/ath. Trip." for "Math. Trip.", ≦/≧ read as S/Z, and "A" for Δ in Ex. LXIV. 2.

## Conventions to add

- Product points as printed, "(1 . 1)", "2 . 4 . 6 .. (n−1)", "1 . 2 … (n−1)": `1\,.\,1`, as ch4 wrote `1\,.\,2`.
- Determinants: `\begin{vmatrix} … \end{vmatrix}` with `\amp`.
- The Jacobian is printed d(u, v)/d(x, y), with an ordinary d: `\frac{d(u, v)}{d(x, y)}`. Partial derivatives print ∂ only where the book introduces the ∂ notation (§ 134, Ex. LXIII. 3): `\partial`.
- Display labels printed at the left of the display are written as `\tag{…}` (they print at the right).
- Squares of suffixed letters, printed y₁², η₁²: `y_1{}^2`, so that the index sits after the suffix as printed.
- κ: `\kappa`.

## Effort

One session: pass 1 and pass 2 together, page by page, then validation.
