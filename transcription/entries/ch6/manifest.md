# Manifest: Chapter VI, Derivatives and integrals (PDF 205-270, printed 185-250)

## 1. Front matter

Chapter heading on PDF 205: "CHAPTER VI." / "DERIVATIVES AND INTEGRALS" / "(A FIRST CHAPTER IN THE
DIFFERENTIAL AND INTEGRAL CALCULUS)." in capitals and small capitals. Title kept as in the
placeholder (survey's form). No author line (a chapter of a single-author book).

## 2. Divisions

Articles §§ 91-128, each a `section` with `xml:id="ch6-art-N"`, title as printed in bold
(run-in), or `<title/>` where none is printed. The chapter ends with "Miscellaneous Examples on
Chapter VI." (from p. 242, PDF 262), an `exercises` division `ch6-misc-examples`.

From the contents (PDF 17): 91-93 Derivatives or differential coefficients; 94, 95 Rules for
differentiation; 96 Notation; 97 Polynomials; 98 Rational functions; 99 Algebraical functions;
100 Transcendental functions; 101 Repeated differentiation; 102 General theorems concerning
derived functions; 103-105 Maxima and minima; 106, 107 Mean Value theorem; 108, 109 Function of
a function; 110-112 Integration; 113 Polynomials; 114 Rational functions; 115-120 Algebraical
functions; 121 Integration by parts; 122-126 Transcendental functions; 127, 128 Areas and
lengths of plane curves.

## 3. Numbered items

- Examples sets XLI onward: `exercises` `ch6-examples-<roman>`, items `ch6-ex-<roman>-<n>`.
  A second set within one article becomes an `exercisegroup` (as in ch4).
- Numbered theorems inside articles ((1)-(9) of § 94 etc.): `proposition` blocks
  `ch6-art-94-<n>` where they are stated in italics as results.
- Displays labelled (1), (2), ...: numbering restarts in each article, so hand labels
  `\tag{n}` on an `mrow` with `xml:id="ch6-art-N-eq-n"`.
- Unnumbered "Example." paragraphs in small type: `example` `ch6-example-N[-k]`.
- Footnotes (*, † restarting each page): `fn` `ch6-fn-k`, numbered through the chapter.
- Figures 42 onward: `figure` `ch6-figure-<printed number>`, image `ch6-figure-<k>` (k counted
  from 1 in this chapter), empty caption (the page prints only "Fig. N.").

The full list of items as transcribed is in notes.md (counts) and in the source.

## 4. Numbering

The book's publication file is used unchanged (chapter-prefixed numbering of sections; printed
article numbers kept in the `Original` comments and in custom-text cross-references).

## 5. Macros and notation

`\arc` exists. Inverse functions written `\arc\sin` etc. as in ch4? (see notes). Old not-equal
sign (= with a vertical stroke) written `\neq`; ≧, ≦ as `\geqq`, `\leqq`; ϕ as `\phi`;
ψ, τ, ξ, η, ε as usual. Decimal point raised: `\cdot`.

## 6. Bibliography

None. Book titles in footnotes and text (Bromwich's *Infinite Series*, Hobson's *Theory of
Functions of a Real Variable*, Chrystal's *Algebra*) are `pubtitle`.

## 7. Figures

Cropped from the scan with `./scan crop`, one PDF/SVG per figure, `assets/ch6-figure-k`.

## 8. Render risks

Large braces in displays; `\surd` forms; stacked limits.

## 9-12

See notes.md.
