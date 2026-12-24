# Notes: Chapter V, Product complexes (ch5)

Printed pp. 220-243, PDF 236-259. The chapter begins at the top of PDF 236 under "CHAPTER V"
and ends at the foot of PDF 259; Chapter VI starts on a new page (PDF 260), so no page is
shared with a neighbour.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`. The prose comes from the OCR, checked against the page
  images. The mathematics was read from the page images and from 300-dpi zooms of every display
  and of the dense inline formulas (zooms in `zoom/`).
- Pass 3: `./scan validate`: clean, and every reference has its target.
- No macros added to `main.ptx`. No figures, no tables, no footnotes in this chapter.

Structure: three sections (`ch5-sec-1` to `ch5-sec-3`). Articles 1-30 are `subsection`s
`ch5-art-N`: an empty title, or the bold run-in head as the title. The numbered propositions
(roman numerals) are `theorem`s titled with the bare numeral. The properties I-IV of No. 3 are
set in roman type, not italic, and are made `proposition`s. Remarks are `remark`s; where one
"Remarks" heading covers I. and II. (Nos. 4 and 13), the two are paragraphs of one `remark`,
each beginning with its numeral. Equations (1)-(31) are `number="yes"`, and (14') and (15') are
hand-tagged.

Displays per page (the file has the same number): 236: 1; 237: 1 (three numbered rows (1)-(3));
238: 2; 239-240: 0; 241: 2; 242: 3; 243: 5; 244: 4; 245: 7; 246: 4; 247: 5; 248: 2; 249: 4;
250-251: 0; 252: 2; 253: 3; 254: 6; 255: 4; 256: 2; 257: 4; 258: 4; 259: 5.

## Cross-references

Internal references (Nos., formulas, propositions I, II, ...) are `xref`s. References to other
entries are `xref`s to ids that exist and validate: ch1-art-27, ch1-art-35, ch1-art-36,
ch1-art-46, ch2-sec-8, ch3, ch3-art-5, ch3-art-24, ch3-art-29, ch3-art-30, ch4-eq-18,
ch4-sec-3, ch6, introduction. Bibliography: lefschetz-5, -8, -9, -10; kunneth-3, -4.

The OCR reads "(Ch. II, No. 5)" on PDF 252; the page prints "Ch. III, No. 5", and that is what is
transcribed.

## Renumbered divisions

None. The articles keep their own numbers in the comments; PreTeXt prints nothing for an empty
subsection title at this level, as in the other chapters.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 239, Theorem II of No. 4: "If the boundaries of the two cells are respectively p- and
  q-spheres" ((p-1)- and (q-1)- would be expected).
- PDF 239, Theorem III of No. 4: the first term is printed E_{p-1} × H_q (H_{p-1} × E_q would be
  expected).
- PDF 240, No. 6: the simplex ends "A^0 × B^1 ⋯ A^0 × B^q" (A^p × B^1 ⋯ A^p × B^q would be
  expected).
- PDF 249, No. 16: "t' H_{p-1} × E_q", with no prime on E_q (the display below it has E'_q).
- PDF 252, No. 21: "Let again L, L' be subcomplexes of K × K'" (K, K' would be expected).
- PDF 252, No. 22: Betti numbers "1 for k = 1, p, q, p + q". The sentence before names the
  dimensions 0, p, q, p + q.
- PDF 253, No. 23: "with notations as in No. 14" (orientation was set up in No. 6). Kept, with an
  xref to No. 14.
- PDF 254, the unnumbered display before (18): E'_j has no superscript μ, unlike (18).
- PDF 255, No. 26: "K-neigborhood" (spelling).
- PDF 256, No. 27: "If P ⊄ N" (the sense seems to want P ⊂ N). The stroke is clearly printed.
- PDF 258, No. 28: the sign exponent of the canonical bases is (r - μ)(k - μ), against
  (r + 1 - μ)(k - μ) in (27).

## Faint marks kept at their sensible reading (comments in the file)

- PDF 238: a speck after "For let" (not a comma); left out.
- PDF 244: in "a^i_s × Σ x_j t'_j b'^j_{k-s-1} ≡ 0" the middle bar is faint; read as ≡, as in
  "its boundary must be ≡ 0" just above.
- PDF 245, (12): a dot over the equals sign; read as a speck and written =.
- PDF 256: the mark between 𝔉 and 𝔉' is a broken comma.
- PDF 237: a stray dot in "represented by . algebraic"; left out.

## Judgments for the reviewer

- PDF 238: the point of the product space is a Fraktur lower-case z, written \mathfrak{z}.
- PDF 240, No. 5: the points α × β, α' × β' and α_t, β_t look heavy. The book's italic Greek is
  heavy throughout (cf. σ in the conventions), so they are written plain \alpha, \beta. Bold was
  kept only where the letters are matrices: |x|, |y| in No. 6 (Latin bold, as in Ch. I § 3) and
  η, β, ε, α in (30), (31) and "α^μ = 1, β^μ = 1" on PDF 259. In the coefficient display before
  (30), and in α^μ_{ij}, β^μ_{ij}, the letters are ordinary weight and are written plain.
- Fraktur capitals: 𝔈 (singular cells, PDF 241), 𝔑 (neighborhood of the product, PDF 254, 256,
  257), 𝔎 (PDF 256, 257), 𝔉 (PDF 255, 256). Written \mathfrak{E}, \mathfrak{N}, \mathfrak{K},
  \mathfrak{F}. The 𝔉 and 𝔎 should agree with Ch. III, Nos. 29-30, which I did not open.
- The not-homologous sign on PDF 249, 252 (a wave crossed by a vertical stroke) is \not\sim. The
  sign on PDF 244 (two waves crossed) is \not\approx. The sign on PDF 242, 256 (⊂ crossed) is
  \not\subset.
- "trace" in (30), (31) is printed in italic and is written \mathit{trace}.
- The italic proposition of No. 13 ("When K, K' have no torsion coefficients ..."), the italic
  sentence at the end of No. 28 and the one after (26) are run into their paragraphs with no
  number or heading. They are kept as <em>, as Ch. IV does for such sentences, not made theorem
  blocks.
- No. 9's list (a)-(c), No. 19's (a)-(b) and No. 29's cases I-IV are paragraphs that begin
  with their label, not PreTeXt lists.
- (7), (8), (11) are left-braced groups, written \left\{\begin{aligned}...\end{aligned}\right.
  as in Ch. IV. (16), (17), (26), (28), (30) are two-line displays with one label, written as
  aligned. The display on PDF 249 with a right brace "} ∼ 0 on 𝒜" is written
  \left.\begin{aligned}...\end{aligned}\right\}.

## Conventions to add

- Not-homologous (wave crossed by a stroke): \not\sim; not-homologous with division: \not\approx;
  not-subset: \not\subset.
- Fraktur lower-case z for a point of a product space: \mathfrak{z}.
- The italic word "trace" inside formulas: \mathit{trace}.
