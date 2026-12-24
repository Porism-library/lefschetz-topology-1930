# Notes: Chapter I, Elementary combinatorial theory of complexes (printed pp. 7-71, PDF 23-87)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md, figures.md),
  `transcription/conventions.md`, `survey.yml`, and the Introduction entry as a model.
- Pass 1: structure from the table of contents (PDF 13) and the OCR text; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/ch1.ptx` a few pages at a time. Prose from `./scan pagetext`,
  checked against each page image; every formula, matrix and italic phrase read from 300-dpi
  zooms (`zoom/`). A page comment `<!-- page N (PDF M) -->` at the start of each of the 65 pages
  (mid-sentence where the page turns mid-sentence).
- Figures: nine crops with `./scan crop` (`assets/ch1-figure-1` … `-9`, PDF and SVG), each
  checked by reading the cropped PDF; Fig. 1 and 3 recropped to drop the "Fig. n" label, Fig. 6
  to keep its bottom label, Fig. 8 to drop letters of the neighbouring text column.
- Pass 3: `./scan validate` is clean and every reference has its target.
- No macros added to `main.ptx`.

## Counts

7 sections, 62 articles (subsections), 133 `md` displays, 47 printed equation labels
(34 auto-numbered displays/rows for (1)-(17), (20)-(27), (31)-(39); 13 lettered hand tags),
3 footnotes, 9 figures, 17 theorems,
11 propositions, 6 corollaries, 4 lemmas, 6 remarks, 1 question, 2 titled `paragraphs`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Chapter I | Chapter 2 (the Introduction is chapter 1 of the main matter) | ch1 |
| § 1 … § 7 (Ch. I) | Section 2.1 … 2.7 | ch1-sec-1 … ch1-sec-7 |
| No. 1 … No. 62 (Ch. I) | Subsections 2.s.k (numbered within their section, e.g. No. 11 = 2.2.1) | ch1-art-1 … ch1-art-62 |

Other entries citing "Ch. I, No. n" should point to `ch1-art-n`, "Ch. I § s" to `ch1-sec-s`,
"Ch. I (k)" (an equation) to `ch1-eq-k` (lettered ones `ch1-eq-18a` etc.).

## Conventions to add

- Article with a bold run-in heading ("29. **Homology characters mod (L, m).**"): the heading is
  the subsection's `title` (other articles keep `<title/>`).
- Small-capital run-in headings that are not block names ("Notations for Matrices", PDF 39;
  "Application", PDF 80) are `paragraphs` with that title. "Conclusions." (PDF 56), followed by
  three numbered italic statements, is kept as a one-word paragraph before three `corollary`
  blocks titled I, II, III.
- Numbered italic properties/statements headed only by a Roman numeral (No. 15 I-V, No. 31 I-V)
  are `proposition`s titled with the numeral; repeated Theorem I/II and Lemma I/II in different
  articles get article-qualified ids (`ch1-thm-27-1`, `ch1-lemma-61-1`).
- Fraktur K (open complex, PDF 34) is `\mathfrak{K}`; bold unit and zero matrices are
  `\mathbf{1}`, `\mathbf{0}`; Greek matrix letters (α, β, γ, δ, ε of No. 20) are
  `\boldsymbol{\alpha}` … `\boldsymbol{\varepsilon}`, following the existing bold-matrix rule.
- Three-bar ≡ (Poincaré's sign, PDF 31; "≡ 0, mod m", PDF 50, 51; "F(F(σ_p)) ≡ 0", PDF 35;
  PDF 52, 85) is `\equiv`.
- Curly rho for rank (ϱ, ϱ_p) is `\varrho` (as the Introduction's notes propose).
- Block matrices whose blocks are marked off by rules: `array` with `|` and `\hline`; MathJax
  has no `\multicolumn`, so a block spanning columns is a nested `matrix`.
- A brace joining several numbered lines with one "mod L" at the right (PDF 52, 53, 57): the
  lines are separate `mrow`s and "mod L" is written at the end of each (comment in source).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 28: "K^n may thus be said to embody …" (superscript n; elsewhere K_n).
- PDF 31: "+σ_n = A^0A^1…A^n = A^2A^0A^1A^3…A_n = …": the second member ends with a subscript A_n.
- PDF 34: "𝔎 = K − L if we define K as the sum of 𝔎 and …" (one might expect L to be defined);
  kept without comment in the source.
- PDF 36: "and (12) follows" — the relation just proved is (4). Kept as plain text "(12)" (not a
  link), with a comment.
- PDF 37: "the circles γ¹, γ² carry cycles …", "some arc joining γ¹ to γ²": the region of No. 10
  is bounded by γ¹ with holes γ², γ³. Kept.
- PDF 44: "non-redundent".
- PDF 45-47: Theorem I is stated with θ_i; the proof and Theorem II use d_i. Kept.
- PDF 53: (19b) "C_p^{2j} → ζ_j^{p-1} C_{p-1}^{j}" (no 2 before j); (30a) on PDF 57 has C_{p-1}^{2j}.
- PDF 57: "If follows that β is prime to m."
- PDF 63: "if α_n = 1 that t_1 = 1" (kept; α_n is the number of n-cells).
- PDF 64: the two cases are numbered "1." and "II.".
- PDF 66: "in passing from C_{n-1}^i to E_n^i" (one might expect C_n^{i-1}).
- PDF 76: "Dehn-Heegard" (the name is Heegaard).
- PDF 79: "We have noted (No. 37) that an n-cell is an orientable n-circuit mod its bounding
  sphere": that is noted in No. 35. The xref goes to No. 37 as printed, with a comment.
- PDF 84: "The (p−2)-faces exist only when p ≧ 1".
- PDF 85: the last row of ζ^{p-1} has η^{p-2}_{α_p 1} (p−2, not p−1).
- PDF 68: "each two-cell of the complex K_2 is taken once" (the complex is L_2; K_2's cells have
  coefficient −1). Kept.

## Faint or broken marks (kept at their sensible reading, not raised as questions)

- PDF 68: "seeond" — the c of "second" is broken to the shape of an e; written "second" with a
  comment.
- PDF 76: a speck after "is it possible" (OCR: a comma) is taken for dirt.
- PDF 24: pencil marks beside equation (1) are a reader's, not transcribed (comment in source).
- PDF 24: the n of "n + 1" in No. 2 is upright; written as math n (comment in source).

## Judgments for the reviewer

1. Equation numbering (book rule): the auto-numbered displays get PreTeXt's chapter-prefixed
   numbers, which drift from the printed ones after (17) because the lettered labels (18a)-(19c)
   and (28a)-(30c) are hand tags: printed (20) is PreTeXt's 2.18, printed (31) is 2.26, etc. Every
   reference is an `xref`, so each still leads to its display; "(18)" and "(19)" (PDF 56, 57),
   cited as groups, link to (18a) and (19a) with the printed text.
2. Italic statements with no heading made blocks (standing rule): No. 9 (PDF 30), No. 21 "When
   the base … is finite …" (PDF 44), No. 36 "Every n-cycle is a multiple of Δ_n." (PDF 64), No. 38
   "Thus in the orientable simple circuit …" (corollary, PDF 66), No. 50 the italic question
   (`question`, PDF 76), No. 53 (proposition, PDF 77), No. 55 (theorem, PDF 79). Italic phrases
   inside a sentence stay `em` (PDF 36 "A cycle may well not be the boundary of a chain.", PDF 54
   "The cycles C_p^{3k} constitute a base …", PDF 56 the remark's statement, PDF 83 "it reduces any
   convex complex …", PDF 86 the remark), as do the italic conditions (a) of No. 35 and the case
   headings "1."/"II." of No. 36.
3. Where a remark ends: the Remark of No. 26 (PDF 51) is taken to include the two following
   paragraphs ("We have chosen the term …", "While we are on this matter of terminology …",
   PDF 51-52), which continue its discussion; No. 27 begins after them.
4. Bold vs plain Greek (PDF 42, 57-58): the matrices α, β, γ, δ, ε of No. 20 are bold per the
   bold-matrix convention; the integers β, γ, μ, ξ of Nos. 29-30 (PDF 57-58), which the type sets
   with the same heavy Greek, are plain. The η and ζ incidence matrices (PDF 53, 84-85) are plain,
   as printed in the same weight as their entries η_ij.
5. PDF 41: the boxed block of the second reduced matrix is read as bold **e** (a closed bowl,
   unlike the bold c of PDF 40); the text after it speaks of c. Comment in source.
6. PDF 26: "the interior E_3" — the bold subscript could be read 3 or 8; 3 (interior of a
   polyhedron of ordinary space). Likewise "E_n^3", "C_n^3" on PDF 66.
7. Block matrices (PDF 40-42, 47, 85): the original's partial rules round a block (a rule above
   and one to the left) are rendered with `array` column rules and `\hline` spanning the matrix;
   rows of dots in ζ^{p-1} (PDF 85) and in (5) (PDF 41) are `\cdots`/`\cdot` entries.
8. Braces joining (13)-(14), (18a)-(19c), (28a)-(30c) with one "mod L"/"mod (L, m)" are rendered
   with the modulus on each line; the short horizontal rules between (18b)/(19a) and (28c)/(29a)
   are omitted. Comments in source.
9. Figures: Fig. 4 shows both 2-circuits (K_2, K'_2 of No. 40) in one image; Fig. 9 keeps its three
   drawings in one image (two above, one below), as one picture without lettered panels. Captions
   are empty (the original prints only "Fig. n."); the figures are numbered 2.1-2.9 by PreTeXt.
   Fig. 1 is placed after the paragraph it interrupts, Fig. 3 after the examples it is set beside,
   Fig. 4 at the head of No. 40, Fig. 7 after its sentence, Fig. 8 at the end of No. 57, Fig. 9
   after the paragraph of No. 58.
10. "Theorem of Frobenius" (PDF 41) is a theorem with that title, as printed (PreTeXt will show
    "Theorem 2.n (Theorem of Frobenius)"). Unnumbered "Theorem." headings are untitled theorems.
11. Page references: none in the chapter. References to other entries: "the end of Ch. II"
    (footnote, PDF 28) and "Ch. VII" (PDF 50) are printed text with XREF comments; "the
    Introduction" (PDF 33) is an xref to the Introduction entry.
12. "Projective Geometry" (PDF 23 italic, PDF 73 roman) is `pubtitle` both times.
13. Line-end hyphens joined: ap-parently, co-ördinates (coördinates), re-latively, respect-ively,
    homeo-morphic, sim-plexes, Euclid-ean, sub-division, ex-pressed, etc.; "pseudo-manifold"
    (PDF 63) keeps its hyphen (printed at a line end as "pseudo-/manifold"; kept hyphenated as
    the usual form of the word, judgment), "Betti-number(s)" as printed mid-line.

## Unreadable

Nothing.
