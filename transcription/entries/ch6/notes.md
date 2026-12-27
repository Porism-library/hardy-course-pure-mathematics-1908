# Notes: Chapter VI, Derivatives and integrals (PDF 205-270, printed 185-250)

## What was done

- Pass 1: read the skill, `scans.md`, `pitfalls.md`, the book's `conventions.md`, the reviews
  of ch1 and ch4, and ch4's source as the model for markup (articles as `section`s with
  custom-text `§` references, Examples sets as `exercises`, small type marked by comments,
  hand-labelled displays with `\tag`). Manifest in `manifest.md`.
- Pass 2: transcribed every page from the 150-dpi page image, with 300-600 dpi zooms of
  every dense display, of every a/α doubt and of every place that looked wrong. Page
  comments `<!-- page N (PDF M) -->` for all 66 pages. 17 figure crops
  (`assets/ch6-figure-1` … `-17`), each checked with a zoom of its box.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Contents of the entry: §§ 91-128 (38 `section`s, `ch6-art-91` … `ch6-art-128`), Examples
XLI-LVI (16 `exercises` divisions, `ch6-examples-XLI` …), Miscellaneous Examples 1-48
(`ch6-misc-examples`, `ch6-misc-1` … `-48`), 14 footnotes (`ch6-fn-1` … `-14`), Figs. 42-54
(`ch6-figure-42` … `-54`, with 49 a/b/c, 51 a/b, 53 a as separate figures), theorems A-E,
the Mean Value Theorem and the function-of-a-function theorem, corollaries, the nine
numbered rules of § 94 (`proposition` `ch6-art-94-1` … `-9`), the bold proposition of § 98,
the Definitions of § 111.

## Judgments a reviewer should check

- **Numbered rules of § 94** (PDF 212-214): the italic statements "(1)" … "(9)" are
  `proposition`s without titles, so they print as Proposition 6.n; the printed label is in
  the `Original` comment, and every reference ("Theorem (8) of § 94", "(3) and (4)") is a
  custom-text `xref` keeping the printed words.
- **Theorems A-E** and the unnumbered "Theorem." of §§ 106, 108 are `theorem`s without
  titles (as ch4 did with Theorem I); references are "Theorem A" etc. in custom text.
- **Bold run-in subheads** inside articles: "(3) Rates of Variation" (§ 92, PDF 208) and
  "A. Polynomials" (§ 97, PDF 216) are titled `paragraphs` (as ch2 did); "The meaning of
  the sign of φ'(x)." (§ 102, PDF 225), which runs straight into Theorem A, is a paragraph
  of its own in `<alert>`, since `paragraphs` cannot hold a theorem.
- **Italic statements inside sentences** left as `<em>`, not blocks, because the page runs
  them into the sentence: § 103 "will certainly be a maximum …" (PDF 227), § 110 both
  results (PDF 238), § 116 the rule (PDF 246), § 116 "If we can find a variable t …"
  (PDF 247), § 127 the rule (PDF 258), Ex. XLIII. 10 (an exercise, PDF 218).
- **Hand labels**: displays numbered (1), (2), … restart in each article, so they carry
  `\tag{n}` on an `mrow` with `xml:id` `ch6-art-N-eq-n` (also `ch6-ex-XLVIII-19-eq-1`).
  The dotted leaders and the full stop or comma after each label are recorded in comments.
  § 114 prints only "(3)" and "(4)" (continuing from § 112-113 in effect); tagged as printed.
- **Left-hand labels** (1)-(5) and (9) in § 96 (PDF 215), (i)-(v) in Misc. Ex. 27,
  (i)-(iii) in § 118: written as `\text{(n)}` at the start of the display line.
- **Footnote marks inside displays** (§ 112 display (3), Ex. LI. 5, § 128, PDF 222, 245,
  259): the `fn` follows the display, with a comment.
- **Footnote on a heading**: "Examples L*." (PDF 237) — the note hangs on the first word of
  Ex. 1, with a comment.
- **Figures 49 a, b, c; 51 a, b; 53 and 53 a** are separate `figure`s (each printed with
  only its label), so PreTeXt gives each its own number; references keep the printed text.
- **Two dots** "∫ . . dx" (§ 111, PDF 241) and "+ . . +" (Leibniz' theorem, PDF 222) are
  kept as two dots.
- `\surd(...)` for the old surd with parentheses, `\sqrt{x}` for simple √x, √a, √2,
  `{}^n\!\surd(ax+b)` and `{}^3\!\surd(1+x)` (as ch4 wrote `{}^q\!\surd`), `\sqrt[3]{x}`
  for ∛x in the prose of § 111 (PDF 239).
- Big surds over braces (Ex. L. 9, 10; Ex. LV. 3; Misc. 38, 39) written `\surd\left\{…\right\}`.

## a / α readings (conventions rule; only conflicts are listed)

α was read wherever the bold, hookless glyph agreed with the words (roots of Q(x), paired
with β, an angle). Places where glyph and context disagree, transcribed as the glyph shows:

- PDF 220, Ex. XLIV. 4: the a of "(x − a)^{m+1}" is bolder than its neighbours and looks
  like α; written a (same factor as "(x − a)^m").
- PDF 245, Ex. LI. 3: the display "Σ P(a)/Q'(a) log(x − a)" has italic a's (with hook);
  the following text "the roots α of Q(x)=0" and the hint "P(α)/Q'(α) · 1/(x − α)" have α.
  Transcribed a in the display, α elsewhere.
- PDF 262, Misc. Ex. 8: "β = φ(α)/a and α is any root of φ(α) − aφ'(α) = 0" — the a after
  "/" and before "φ'" are italic a with hook, the others α (600 dpi).
- PDF 267, Misc. Ex. 37 hint: "∫ (at + β)/(ρt² + σ) …": the first letter is an italic a with
  hook, though paired with β, ρ, σ. Written a.
- PDF 250, § 119: the three integrals ∫dt/√(t² ± α²), ∫dt/√(α² − t²) print α (600 dpi),
  whereas the analogous integrals of § 120 print a. Transcribed as printed.
- PDF 267, Misc. Ex. 39: "log(α² + β²x²)" and "log(α + βx)/(a + bx)²" — α in the
  numerators, a in the denominator (600 dpi).
- PDF 211, Ex. XLI. 9: "a given angle α" — bold glyph and "angle"; α.
- In small type (e.g. Ex. LII. 1, 20; § 118 "c = a²"; Ex. LVI. 14) the italic a often looks
  bolder; read as a where the words give a constant a. Not raised individually.

## What looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 218, Ex. XLIII. 10: "(y − β)" throughout the proof, where x − β is meant.
- PDF 227, § 103: "less than but near to x" and "greater than but near to x" (ξ meant).
- PDF 229, Ex. XLVIII. 5: "C_m ≷ 0" where C_{2m} is defined.
- PDF 230, Ex. XLVIII. 19: "(Ax² + 2Bx + c)" and "(Bx + c)" with small c.
- PDF 236, § 108: numerator "F{f(x + h) − f(x)}".
- PDF 237, Ex. L. 1: "F'(y) = ½√y".
- PDF 240, § 111 Definitions: "The operation of forming ψ(x) from φ(x) we call integration."
- PDF 249, § 118 (4): "∫ dt/√(x² + a²)" (dt for dx).
- PDF 223, Ex. XLVII. 12: "x Dy" and "x D^{n+1}y" without the suffix x.
- PDF 265, Misc. Ex. 26: "lim_{x→a} f(a)".
- PDF 268, Misc. Ex. 40 (i): "in terms of ∫dx/(x² + px + q)^{n+1}".
- PDF 268, Misc. Ex. 40 (vii): "(tan^{n−1} θ)/(n − 1)".
- PDF 269, Misc. Ex. 40 (xii): "−(1/2n) d²I_n/dx²" (kept; may be intended).

## Faint marks (sensible reading kept, comment in the source)

- PDF 216: the second coefficient in "(a₀, a., …, aₙ ≬ x, 1)ⁿ" has a broken subscript;
  read a₁.
- PDF 209: a speck before "there" in § 92.

## References to other entries

- To ch5 (not yet transcribed): Fig. 38 (PDF 205), Exs. XXXVIII. 17, XXXVIII. 7,
  XXXVII. 14, XXXVII. 4, XXXVI. 1, § 88 (twice), § 89 Theorem 2 — printed text followed by
  `<!-- XREF: ch5, … -->`. "Chap. V." (Ex. XLVIII. 45) is an `xref` to `ch5`.
- To ch7: § 137 (footnote, PDF 259) — `<!-- XREF: ch7, § 137 -->`; "Ch. VII." to `ch7`.
- To ch2, ch3 (transcribed): `xref`s to `ch2-figure-16`, `ch2-art-13`, `ch2-figure-11`,
  `ch2-art-16`, `ch2-art-20`, `ch2-examples-XVIII`, `ch2-ex-XVIII-5`, `ch2-ex-XVII-11`,
  `ch2-ex-XV-6`, `ch3-art-30`; chapters ch9, ch10 by `xref`.
- Page references "p. 225" and "p. 236" (footnotes, PDF 256, 267) are custom-text `xref`s
  to the footnotes on those pages (`ch6-fn-9`, `ch6-fn-12`).

## Renumbered divisions

None beyond the book's general scheme: articles §§ 91-128 are `section`s numbered by
PreTeXt (6.1 …), as in the other chapters, with the printed number in the `Original` comment
and in every custom-text reference.

## Conventions to add

- The crossed-parentheses sign of the symbolic binomial form "(a₀, a₁, …, aₙ ≬ x, 1)ⁿ"
  (PDF 216, 262, 270): `\between`.
- "≷" printed with > above < (PDF 229, 230, 255): `\gtrless`.
- cosec: `\operatorname{cosec}`; Cis: `\operatorname{Cis}` (as ch4).
- Multiplication dot "7.6.5", "1.2", "OP.OQ": `\,.\,` (as ch4).
- Hand-labelled displays with dotted leaders: `\tag{n}` on an `mrow` with an `xml:id`,
  the leader and trailing punctuation recorded in a comment.

## Not done

HTML and PDF builds are the worker's and reviewer's (per the job). No redrawing of figures.
