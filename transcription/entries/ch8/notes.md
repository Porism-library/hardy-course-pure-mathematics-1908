# Notes: Chapter VIII (ch8), The convergence of infinite series and infinite integrals

Printed pp. 296–340, PDF 316–360. The whole chapter, from its heading (top of PDF 316) to the
last Miscellaneous Example (foot of PDF 360); Chapter IX begins on PDF 361.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch8.ptx`, page by page. Prose comes from the OCR, checked
  against the page images. The mathematics was read from the images, with 300-dpi zooms of
  every dense display and 450–600-dpi zooms where a glyph was in doubt (zooms are in
  `zoom/`). There is a page comment for each of the 45 pages, and 198 displays.
  Figures 64, 65 and 66 are cropped (`assets/ch8-figure-64/65/66`) and each crop was
  checked against a zoom of the same box.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macro was added to `main.ptx`.

## Renumbered divisions

- § 162, parts "(1) Transformation by substitution" and "(2) Integration by parts"
  (PDF 334, 336). These are subsections `ch8-art-162-1` and `ch8-art-162-2`, which PreTeXt
  numbers as the first and second subsection of the section for § 162, in place of the
  printed (1) and (2). The reason: Examples LXXVI stands between the two parts, and an
  exercises division has to close the division that holds it. Nothing in the book cites
  these parts by their labels; § 163 and Ex. LXXVIII. 13 cite "§ 162" as a whole, which is an
  `xref` to the section.

## Conventions to add

- Lettered theorems "A.", "B.", ... (§§ 150, 173, 174) are `theorem` blocks titled with the
  bare letter ("C. The comparison theorem" for C). Numbered results "1.", "2.", "2 a." of
  § 151 are `proposition` blocks with no title, as ch4 did for § 57.
- Unheaded italic statements that close a sentence ("Hence *if ...*", "is as follows: *if
  ...*") are `theorem` (or `definition`) blocks starting with the lower-case word, and the
  lead-in words stay in the preceding paragraph.
- Heads printed "Definition." and "Theorem." in small capitals become untitled `definition`
  and `theorem` blocks.
- A run-in bold head that names a test but whose statement comes several paragraphs later
  (Abel's Test, PDF 349) is a titled `paragraphs` for the lead-in, followed by an untitled
  `theorem` for the statement.
- A cube root printed with parentheses: `{}^3\!\surd(A-x)` (following ch4's `{}^q\!\surd`).
  A short cube root over a single letter: `\sqrt[3]{x}`.
- The old not-equal sign (= with a vertical stroke, PDF 319): `\neq`, as scans.md says.
- Products set with a baseline dot, "1 . 2 ... r": `1\,.\,2\dots r`, as in ch4.
- Small type: `<!-- small type begins -->` / `<!-- small type ends -->`, as in ch4. The
  articles §§ 164, 171 and 176 are wholly in small type.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 322, § 153: the group sum prints "(u₀+u₁+u₂)(v₀+v₁+v₂) − (u₀+u₁)(u₀+u₂)"; the second
  factor should presumably be (v₀+v₁).
- PDF 324, § 156: "n₃ − n₁ > ½n₃" (n₃ − n₂ would match the rest of the argument; the
  printed inequality is also true).
- PDF 328, § 158: "ξ^{1−s} → +∞ with x" (ξ is meant).
- PDF 335, Ex. LXXVI. 3: the lower limit of the second integral is printed "(a−β)/α",
  copied from Ex. 2, although the first integral starts at 0.
- PDF 339, Ex. LXXVIII. 1: the lower limits are printed "a − ε" (twice) where the
  definition uses a + ε.
- PDF 352, § 175: "nearer to O than P:" where P′ is meant.
- PDF 353, Ex. LXXXII. 3: "lim |a_{n+1}x^{n+1}|/|a_n xⁿ| = λx" (λ|x| is meant).
- PDF 353, § 176: in Σ₀ⁿ a_ν x^ν the upper limit is n, but ν is used in the rest of the
  display.
- PDF 354, Ex. LXXXIII. 5: the third term of the binomial series is printed "n(n+1)/1.2 n²"
  (x² is meant).
- PDF 356, Misc. Ex. 13: the hint opens with "[" and never closes it.
- PDF 320, Ex. LXIX. 15: the second series omits 1/4² and 1/8². This is correct (it is the
  sum over n not divisible by 4), so it is not a misprint.
- PDF 348, § 171: "as a particular test case": odd wording, but it is what the page prints.

## Faint or broken marks (kept at their sensible reading, with a comment in the file)

- PDF 350, § 172: specks like small superscripts beside "Σ|v_n|" and "Σ|u_n|"; read as the
  plain moduli.
- PDF 320, Ex. LXIX. 9: the 24 decimals of 1·200200002000000200000000 were counted on a zoom,
  and they agree with the sum of the first five terms.

## Questions for the reviewer: a or α (glyph and context disagree)

The conventions say to write α only where the glyph and the words agree. In these places
the glyph is the hooked italic a, but the context would suggest α. Each is transcribed
as **a**, as the glyph shows:

- PDF 333, Ex. LXXV. 3: the last denominator "a + 2βx² + γx⁴" (600 dpi). In Ex. LXXV. 2 on
  the same page, "αx^r + βx^{r−1} + ... + λ" and "where α and A are positive" show the bold
  round α, and are written α.
- PDF 335, Ex. LXXVI. 2 and 3: inside the arguments "φ(at+β)", "φ(an+β)" and in
  "x = at+β" the letter is the italic a, while the factor "α∫", the limits ".../α" and
  "α and β are any positive numbers" show α (500 dpi). Written φ(at+β) and so on, with α
  elsewhere.
- PDF 343, § 166, the small-type example: "a_n = 1/(n+1)²", where the text above it uses
  α_n (320 dpi).
- PDF 360, Misc. Ex. 32: "if a, β, and γ are positive", "ax⁴ + 2βx² + γ", "√(aγ)",
  "√(2aA)": a clear italic a (540 dpi). This is consistent with the a of the first part of
  the example, so it may well be intended.

Places where I wrote α on the glyph's evidence, with the words agreeing: Ex. LXIX. 4 and 7
(α, β, λ), Ex. LXXV. 4 and 5 (cos(αx+β)), Ex. LXXVI. 1 (x = t^α), Misc. Exs. 5, 12 and 13, and
α_n in § 166, § 167 and Misc. Ex. 14.

## Other judgments to check

- PDF 321, § 153: the "doubly infinite array" with its stepped rules (the rectangles
  that p. 302 calls "the diagram on p. 301") is an `array` display. The rules are
  approximated by `\underline` on the cells and a `\vert` after the last cell of each
  rectangle. The page reference "p. 301" is an `xref` to the paragraph that holds the array.
- PDF 321, Dirichlet's Theorem: its footnote is marked on the heading. PreTeXt allows no
  footnote in a title, so it hangs on "The sum". The same applies on PDF 325, § 157 (the
  footnote on "Integral Test*"), where it hangs on "If u_n".
- PDF 349: "identity of p. 328" (Ex. LXXXI. 2) is an `xref` to the paragraph holding the
  identity (`ch8-art-171-identity`).
- PDF 333, Ex. LXXV. 3: the six integrals printed on one line are split into two rows, so
  that the line does not overrun the page.
- PDF 336–337, § 163: the general definition ("if the integral ... is convergent, and has
  the value l") is a `definition` block. So is the definition in § 160.
- Exercise titles: Ex. LXXV. 6, 7, 11; LXXVIII. 13; LXXX. 6; LXXXIII. 5, 9; Misc. Exs. 14, 15
  carry their bold run-in heads as `title`.
- Hints in square brackets are kept inside the exercise paragraph, as ch4 does.

## References to other entries (XREF comments, for the later linking script)

- ch7: §§ 137 et seq., § 138, § 139, § 142, § 145 (three times). ch7 is not yet
  transcribed. "Ch. VII" alone is an `xref` to ch7.
- ch5: § 77.
- ch9: Ex. LXXXIX. 33 (footnote, PDF 318); § 195 (PDF 348).
- ch4: § 70 theorems (8) and (6) (PDF 320): ch4 gives no id to those two paragraphs, so this
  is an `xref` to ch4-art-70 with an XREF comment.
- "Ex. LVII. 15" (PDF 354): probably ch7. In the OCR, Examples LVII comes after LVI and
  before LIX, which belongs to ch7's material, but I did not check its page. Written as
  printed, with an XREF comment saying "probably".
- These are already `xref`s to existing ids: ch4-art-70, ch4-art-76, ch4-ex-XXIX-4,
  ch4-ex-XXX-1, -2, -7, -11, ch4-ex-XXXII-18, ch4-ex-XXXIV-1, -2, ch4-misc-9, -18, -19, -28,
  ch3-art-41.
