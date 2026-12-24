# Manifest: Chapter I, Elementary combinatorial theory of complexes

Printed pp. 7-71, PDF 23-87 (printed page n = PDF n + 16). Entry file `source/entries/ch1.ptx`,
root `chapter` with `xml:id="ch1"`.

## 1. Front matter

Heading on PDF 23: "CHAPTER I / ELEMENTARY COMBINATORIAL THEORY OF COMPLEXES". No byline, date,
abstract. Two unnumbered paragraphs before § 1 form the chapter's `introduction`.

## 2. Divisions

| printed | element | xml:id | PDF |
|---|---|---|---|
| (opening paragraphs) | `introduction` | — | 23 |
| § 1. The Simplex, the Cell, the Sphere and the Complex | `section` | ch1-sec-1 | 23 |
| § 2. Orientation, Chains, Cycles | `section` | ch1-sec-2 | 30 |
| § 3. Arithmetical Digression on Matrices and Moduli | `section` | ch1-sec-3 | 39 |
| § 4. The Betti and Torsion Numbers of a Complex and their Calculation | `section` | ch1-sec-4 | 50 |
| § 5. Circuits and their Orientation | `section` | ch1-sec-5 | 60 |
| § 6. Orientation of S_n | `section` | ch1-sec-6 | 70 |
| § 7. Convex Complexes and their Subdivision. Invariance of the Homology Characters under Subdivision | `section` | ch1-sec-7 | 74 |

Articles 1-62 (numbered straight through the sections) are `subsection`s `ch1-art-1` ...
`ch1-art-62`, with an empty `<title/>`, except those with a bold run-in heading, which take it as
title: 29 "Homology characters mod (L, m)", 32 "The Euler-Poincaré characteristic",
35 "Definition of circuits", 57 "Elementary subdivision", 58 "Regular subdivision",
59 "Subdivision by section".

Articles by section: § 1: 1-10; § 2: 11-17; § 3: 18-25; § 4: 26-32; § 5: 33-42; § 6: 43-48;
§ 7: 49-62.

## 3. Numbered and unnumbered items

Theorem-like blocks (printed label → element, id, PDF):

- No. 9 italic statement, no heading → theorem ch1-thm-complex-determined (30)
- No. 14 Remark → remark ch1-remark-boundary (33)
- No. 15 properties I-V (italic, numeral-headed) → proposition ch1-prop-15-1 … ch1-prop-15-5 (35-36)
- No. 18 "Notations for Matrices" → paragraphs ch1-notations-matrices (39)
- No. 19 Theorem of Frobenius → theorem ch1-thm-frobenius (41)
- No. 20 Theorem (unnumbered) → theorem ch1-thm-quasi-canonical (43)
- No. 21 italic statement → theorem ch1-thm-finite-fundamental-set (44)
- No. 22 Theorem I → theorem ch1-thm-1 (45); No. 23 Theorem II → theorem ch1-thm-2 (47)
- No. 25 Remark → remark ch1-remark-rational-moduli (50)
- No. 26 Remark → remark ch1-remark-betti-terminology (51-52)
- No. 27 Theorem I, Theorem II (second pair) → theorem ch1-thm-27-1, ch1-thm-27-2 (54)
- No. 28 Conclusions I-III → corollary ch1-cor-28-1 … -3 (56); Remark → remark ch1-remark-connected-zero-cycles (56)
- No. 31 statements I-V → proposition ch1-prop-31-1 … -5 (59)
- No. 35 Theorem → theorem ch1-thm-simple-circuit (63)
- No. 36 italic statement → theorem ch1-thm-multiple-of-delta (64); Theorem → theorem ch1-thm-fundamental-cycle (64)
- No. 38 italic statement → corollary ch1-cor-fundamental-cycle-simple (66)
- No. 39 Theorem → theorem ch1-thm-torsion-simple-circuit (66)
- No. 47 Lemma I, Lemma II → lemma ch1-lemma-1, ch1-lemma-2 (73)
- No. 48 Theorem → theorem ch1-thm-region-orientable-circuit (74)
- No. 50 italic question → question ch1-question-combinatorial (76)
- No. 53 italic statement → proposition ch1-prop-convex-cell-boundary (77)
- No. 55 italic statement → theorem ch1-thm-cell-subdivision-circuit (79); "Application" → paragraphs ch1-application-subdivision (80); Theorem → theorem ch1-thm-boundary-subdivision (81); Remark → remark ch1-remark-subdivision-restricted (81)
- No. 60 Theorem → theorem ch1-thm-section-invariance (84)
- No. 61 Lemma I, Lemma II (second pair) → lemma ch1-lemma-61-1, ch1-lemma-61-2 (86); Remark → remark ch1-remark-simplicial-subdivision (86)
- No. 62 Theorem → theorem ch1-thm-subdivision-invariance (86-87); Corollary I, II → corollary ch1-cor-62-1, -2 (87)

Equations: printed (1)-(39), ids ch1-eq-1 … ch1-eq-39, `number="yes"`, except the lettered
labels, written by hand with `\tag`: (18a), (18b), (19a), (19b), (19c) (PDF 53, ids ch1-eq-18a …
ch1-eq-19c) and (28a), (28b), (28c), (29a), (29b), (30a), (30b), (30c) (PDF 57, ids ch1-eq-28a …
ch1-eq-30c). (13)-(14) are numbered `mrow`s of one display; (35) is a two-line display numbered
on its first row. No (18), (19), (28), (29), (30) without letter is printed.

Footnotes: three, all marked *: ch1-fn-1 (PDF 23), ch1-fn-2 (PDF 26), ch1-fn-3 (PDF 28).

Figures: Fig. 1-9, ids ch1-fig-1 … ch1-fig-9, images `assets/ch1-figure-1` … `-9`:
Fig. 1 PDF 28, Fig. 2 PDF 29, Fig. 3 PDF 62, Fig. 4 PDF 67, Fig. 5 and 6 PDF 69, Fig. 7 PDF 75,
Fig. 8 PDF 81, Fig. 9 PDF 82 (three drawings, kept as one image). No printed captions beyond
"Fig. n."

## 4. Numbering

Book numbering (publication file: divisions level 2, blocks level 1, equations level 1, figures
distinct). PreTeXt prints the chapter as Chapter 2 (the Introduction is chapter 1), sections 2.1
… 2.7, articles as subsections 2.s.k, equations 2.k, figures 2.k. The printed numbers are kept in
`<!-- Original: ... -->` comments.

## 5. Macros and notation

No new macros. Conventions used: `\subset` (incl. membership), `\varepsilon`, `\sim`,
`\approx`, `\mathfrak{M}`, `\mathfrak{R}`, `\mathfrak{K}` (PDF 34), `\boldsymbol{...}` for
matrices, bold `\mathbf{0}`, `\mathbf{1}`, `\leq`/`\geq` for ≦/≧, `\neq` for the barred =,
`\varrho` for the rank ϱ, `\Pi_n` for the simplicial polyhedron, `\Delta`, `\Gamma`, `\bmod`.

## 6. Bibliography

Citations written as printed with `<!-- XREF: Bibliography, Author [n] -->`.

## 7. Figures and tables

See § 3. Crops made with `./scan crop`; no tables.

## 8. Render risks

`\boldsymbol` on Greek (α, β, γ, δ, ε) and on Latin; block matrices with `array` and `\hline`;
`\tag` in unnumbered `md` rows.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

See notes.md, "Looks wrong in the original".

## 11. Judgments

See notes.md, "Judgments for the reviewer".

## 12. Advice for the authors

None (public-domain book).
