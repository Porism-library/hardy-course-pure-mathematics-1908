# Manifest: ch1, Chapter I, Real variables

Printed pages 1–24, PDF pages 21–44. Entry before: preface (PDF 9–14). Entry after: ch2 (starts PDF 45).
The chapter starts at the heading "CHAPTER I. / REAL VARIABLES." at the top of PDF 21 and ends at the foot of PDF 44 (Misc. Ex. 36). It shares no page with another entry.

## 1. Front matter

None. The chapter heading is printed in capitals ("CHAPTER I.", "REAL VARIABLES."); the title stays "Real variables", as the placeholder had it. No author line (it is a book chapter).

## 2. Divisions

| printed | page (PDF) | element | xml:id |
|---|---|---|---|
| 1. The aggregate of rational numbers and their representation on a straight line | 1 (21) | section | ch1-art-1 |
| Examples I. | 3 (23) | exercises | ch1-examples-I |
| 2. Irrational numbers | 4 (24) | section | ch1-art-2 |
| Examples II. | 6 (26) | exercises | ch1-examples-II |
| 3. Quadratic surds | 7 (27) | section | ch1-art-3 |
| Examples III. | 8 (28) | exercises | ch1-examples-III |
| 4. Some theorems concerning quadratic surds | 9 (29) | section | ch1-art-4 |
| Examples IV. | 10 (30) | exercises | ch1-examples-IV |
| 5. Irrational numbers in general | 11 (31) | section | ch1-art-5 |
| Examples V. | 14 (34) | exercises | ch1-examples-V |
| 6. (no title) | 14 (34) | section, empty title | ch1-art-6 |
| 7. The continuum | 15 (35) | section | ch1-art-7 |
| Examples VI. | 18 (38) | exercises | ch1-examples-VI |
| 8. The continuous real variable | 18 (38) | section | ch1-art-8 |
| Miscellaneous Examples on Chapter I. | 19 (39) | exercises (chapter level) | ch1-misc-examples |

Each "Examples" set comes at the end of its article, so each is an `exercises` division closing its section.

## 3. Numbered and unnumbered items

- Definitions (unnumbered, "Definitions."), p. 3 (PDF 23): `definition` ch1-def-rational.
- Definition (unnumbered), p. 6 (PDF 26): `definition` ch1-def-irrational.
- Theorem (unnumbered, "Theorem."), p. 10 (PDF 30): `theorem` ch1-theorem-surds. No "Proof" printed: the argument is plain paragraphs.
- Corollaries (unnumbered, "Corollaries. (i) ... (ii) ..."), p. 10 (PDF 30): one `corollary` ch1-corollaries-surds.
- Displays with labels: § 1 (1)–(5), PDF 21–23: ch1-art-1-eq-1 … eq-5; § 2 (1), PDF 24: ch1-art-2-eq-1. Hand-labelled with `\tag`, since the numbering restarts in each article.
- Exercises: ch1-ex-I-1 … I-5, II-1 … II-7, III-1 … III-3, IV-1 … IV-13, V-1 … V-5, VI-1, VI-2; ch1-misc-1 … misc-36 (Misc. 30 titled "Algebraical numbers").
- The paragraph § 7 (i), cited from Ex. VI. 1: ch1-art-7-i.
- Footnotes: ch1-fn-1 (* p. 8), ch1-fn-2 († p. 8), ch1-fn-3 (* p. 9), ch1-fn-4 († p. 9).
- Figures: Figs. 1–4, ch1-figure-1 … 4 (PDF 21, 25, 28, 33).

## 4. Numbering

The book's publication file is used unchanged. Articles show their printed § numbers through the `-art-` ids (porism.section-number = printed). Blocks get PreTeXt's chapter-prefixed numbers. Equation labels are hand `\tag`s.

## 5. Macros and notation

No new macros. Conventions used: `\geqq`/`\leqq` (≦ on PDF 36, 39, 42), `\epsilon`, `\sim` (Ex. I. 3), raised decimal point `1{\cdot}4`, old-style surd `\surd(...)`. Added: cube root with brackets `{}^3\!\surd(...)` (see notes), `\lessgtr` (PDF 38).

## 6. Bibliography

None. Works cited in passing: Klein, *Leçons sur certaines questions de Géométrie Élémentaire* (footnote, PDF 29); Bromwich, *Infinite Series* (Misc. Ex. 6, PDF 40); Euclid (Euc. VI. 12, VI. 13, II. 11).

## 7. Figures

| Fig. | PDF | crop (points) | asset |
|---|---|---|---|
| 1 | 21 | 155 459 296 26 | ch1-figure-1 |
| 2 | 25 | 172 518 286 94 | ch1-figure-2 |
| 3 | 28 | 236 466 192 92 | ch1-figure-3 |
| 4 | 33 | 183 365 250 100 | ch1-figure-4 |

None has a caption beyond "Fig. N."

## 8. Render risks

`{}^3\!\surd`, `\lessgtr`, `vmatrix` (Misc. 26), `\left[\text{We obtain } ... \right]` (Ex. IV. 8). These are standard commands in MathJax and LaTeX.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept as printed)

- PDF 36: z₁ = A₀P′ = ∛(4 − √15), where the context requires 4 + √15 (confirmed at 600 dpi).
- PDF 43, Misc. 26: in the line for x² the last coefficient is r₁ (not r₂).
- PDF 24: "any segment of it by all the points which lie between its end points" (a word seems to be missing).
- PDF 22: "we agree to regard BB" just after the display A₀A₀/A₀A₁ = 0.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1908).
