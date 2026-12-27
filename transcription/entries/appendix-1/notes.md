# Notes: Appendix I (PDF 435-439, printed 415-419)

## What was done

- Pass 1: read the five page images with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/appendix-1.ptx`. Prose from the OCR, checked against the
  page images; every formula read from 300-dpi zooms (600 dpi for the mixed number in
  Ex. 2 and the α of Ex. 5). Page comments at each printed page.
- Figures A-D cropped with `./scan crop` (`assets/appendix-1-figure-1` to `-4`), each crop
  checked; empty captions, since the page prints only the label "Fig. A." etc.
- Pass 3: `./scan validate` clean, every reference has its target.
- Displays: 21 (PDF 435: 1, 436: 0, 437: 6, 438: 9, 439: 5); the file has 21 `md`.
- No macros added to `main.ptx`.

## Judgments for the reviewer

- **Title** (PDF 435): kept with the printed capitalization, "The Proof that every Equation
  has a Root", not the survey's lower-case form. The line "(To Chapters III, IV, V.)" is a
  paragraph at the start, with `xref`s to ch3, ch4, ch5 and the numerals as link text.
- **Italic statements** (PDF 435, "We shall now prove that *if the amplitude ...*"; PDF 437,
  "We leave it as an exercise ... that *when z describes ...*"): set in italics inside a
  running sentence, not as a free-standing statement, so kept as `em`, not as a `theorem`.
- **Figures side by side** (PDF 435, 436): each pair is printed side by side in the middle of
  a paragraph; set as a `sidebyside` of two `figure`s after the paragraph they interrupt.
  PreTeXt numbers them; the text's references keep "Fig. A"... as custom link text.
- **α in Ex. 5** (PDF 439): "if α and β are real", "α²x^{2n−1}": the glyph is rounder and
  heavier than the italic a of Ex. 3 (PDF 438) and paired with β, so α (per conventions).
- **The a of "P(x₀+iy₀) = a"** (PDF 437): italic a, an ordinary constant (the centre of the
  circle), not α.
- **Mixed number** in Ex. 2 (PDF 438): read at 600 dpi as 2 1/67, written `2\frac{1}{67}`.
- **Ex. 1** (PDF 438): "the increment of {log f(z)}/2πi" transcribed exactly as printed.
- **Math. Trip.** (PDF 439, Ex. 5): `(<em>Math. Trip.</em> 1891.)`, following ch1's handling
  of "(Math. Tripos, 1903.)".
- **Hints in square brackets** (Exs. 3, 8, 9) kept in the exercise's paragraph, as printed
  and as ch1 does.

## Faint marks (kept at their sensible reading)

- PDF 435, last line: the full stop after the final "γ" is a faint speck; kept, with a comment.
- PDF 438: "rearrange" has a speck over the first r that the OCR reads as an accent; the word
  is "rearrange", with a comment.

## What looks wrong in the original

Nothing confirmed.

## Unreadable

Nothing.

## References to other entries

- `§ 34<!-- XREF: ch3, § 34 -->` (PDF 437).
- `§ 89<!-- XREF: ch5, § 89 -->` three times (PDF 437).
- Chapters III, IV, V in the subtitle: `xref` to `ch3`, `ch4`, `ch5`.

## Renumbered divisions

None. (Figures A-D are numbered by PreTeXt, but they are figures, not divisions; every
reference to them is an `xref` with the printed label.)

## Conventions to add

- **am (amplitude)**: written `\operatorname{am} Z`, `\operatorname{am}(1+\rho)`; no macro.
- **Small ½ in formulas**: `\tfrac{1}{2}`.
- **=|= (not equal)**: `\neq` (PDF 437), as scans.md advises.
