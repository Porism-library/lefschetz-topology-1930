# Manifest: Introduction (printed pp. 1-6, PDF 17-22)

## 1. Front matter

Heading "INTRODUCTION" (PDF 17). No byline, no number. Ends at the foot of p. 6 (PDF 22);
Chapter I begins on p. 7 (PDF 23).

## 2. Divisions

Root `chapter` `introduction`, title "Introduction". Articles 1-8 (printed "1.", ..., "8.",
bold-less run-in numbers, no titles) become `section`s with an empty `<title/>`:

| printed | PDF | xml:id |
|---|---|---|
| 1. | 17 | introduction-art-1 |
| 2. | 17 | introduction-art-2 |
| 3. | 18 | introduction-art-3 |
| 4. | 19 | introduction-art-4 |
| 5. | 19 | introduction-art-5 |
| 6. | 20 | introduction-art-6 |
| 7. | 21 | introduction-art-7 |
| 8. | 22 | introduction-art-8 |

## 3. Numbered and unnumbered items

| original | PDF | class | xml:id |
|---|---|---|---|
| Axiom I | 18 | axiom, title "I" | introduction-axiom-1 |
| Definition of Topology (small caps run-in) | 19 | definition, title "Definition of Topology" | introduction-def-topology |
| italic statement "The concepts introduced in No. 3 ..." | 19 | theorem (no heading) | introduction-thm-invariance |
| Axiom II | 20 | axiom, title "II" | introduction-axiom-2 |
| Axiom III | 20 | axiom, title "III" | introduction-axiom-3 |
| Axiom IV | 20 | axiom, title "IV" | introduction-axiom-4 |
| display d(y,z) ≤ ... (unnumbered) | 21 | md | — |
| italic statement "The spheroids ..." | 21 | theorem (no heading) | introduction-thm-spheroids |
| italic statement "For a metric space separability ..." | 22 | theorem (no heading) | introduction-thm-separability |
| italic statement (Urysohn's metrisation theorem) | 22 | theorem (no heading) | introduction-thm-urysohn |
| italic statement after "As a rapid Corollary (Urysohn):" | 22 | corollary (no heading) | introduction-cor-urysohn |
| footnote * to "Fréchet" | 17 | fn | introduction-fn-1 |

Properties I-IV of the distance (PDF 21) are paragraphs beginning with the printed numeral
(they are interleaved with the derivation of III and IV), not blocks.

## 4. Numbering

Book numbering (chapter-prefixed); the articles' printed numbers are kept in
`<!-- Original: -->` comments.

## 5. Macros and notation

No new macros. ℜ = `\mathfrak{R}`, 𝔖 (spheroid) = `\mathfrak{S}`, curly rho = `\varrho`,
ε = `\varepsilon`, ⊂/⊃ = `\subset`/`\supset`, ≦/≧ = `\leq`/`\geq`, ≠ (vertical stroke) = `\neq`,
the dot product of sets and transformation dot = `\cdot`, closure = `\bar{A}`.

## 6. Bibliography

Cited as printed, with `<!-- XREF: -->`: Fréchet [1], Chittenden [1, 2], Hausdorff [1],
Lindenbaum [1], Urysohn [1, 2], Tychonoff [1], Alexandroff [10].

## 7. Figures and tables

None.

## 8. Render risks

`\mathfrak{S}`, `\mathfrak{R}`, `\varrho`: standard in MathJax and LaTeX.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original

- PDF 18: "F(A) ⊂ R − A" with an italic R where the text elsewhere has Fraktur ℜ. Kept.
- PDF 18: "all its limits points". Kept.
- PDF 17 footnote: "the sum of A + B". Kept.

## 11. Judgments

See notes.md.
