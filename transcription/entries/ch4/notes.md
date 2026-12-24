# Notes: Chapter IV, Intersections of chains on a manifold (printed pp. 161–219, PDF 177–235)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers, numbering, block classes, macros,
  figures), `transcription/conventions.md`, `survey.yml`, the Chapter III entry, its notes and
  the reviews of Chapters I–III as models.
- Pass 1: structure from the OCR (`./scan pagetext 177 235`); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx` page by page. Every page was read on two 300-dpi zooms
  (top and bottom of the text block); dense or doubtful places at 450–600 dpi (`zoom/`). Prose
  from the OCR checked against the zooms; all mathematics from the zooms. A page comment
  `<!-- page N (PDF M) -->` at the start of each of the 59 pages (inside the word where the page
  turns mid-word: "inter|section" PDF 182, "com|puted" PDF 225).
- Figure: Fig. 14 cropped with `./scan crop 186 90 300 158 124 14` (`assets/ch4-figure-14.pdf`,
  `.svg`), checked by reading the cropped PDF; width 55 % (158 pt of a 287-pt text block).
- Pass 3: `./scan validate` is clean and every reference has its target.
- No macros added to `main.ptx`.

## Counts

7 sections, 61 articles (subsections), 1 figure, 0 footnotes, 0 tables (the schematic table of
No. 16 is an `array` in a display). Equations (1)–(48) auto-numbered (they run in step with the
printed labels, 5.1–5.48); hand tags (18'), (25'), (32'), (33'), (36'), (37'), (42'), (42'') and
the repeated (17) of No. 13. Blocks: 7 theorems (incl. I–III of No. 17 and the Fundamental
Theorem), 2 lemmas, 7 propositions (I–V of No. 10, Properties I, II), 3 definitions, 1
assumption, 6 remarks, 1 example, 1 titled `paragraphs` (Conclusion).

Displays per PDF page (each checked against the scan): 180: 2, 181: 1, 182: 5, 183: 5, 184: 7,
185: 3, 187: 1, 188: 1, 189: 4, 191: 8, 192: 7, 193: 3, 194: 5, 195: 8, 196: 4, 197: 4, 201: 2,
202: 1, 203: 3, 204: 4, 205: 3, 207: 2, 208: 4, 209: 4, 210: 2, 211: 1, 212: 2, 213: 1, 214: 2,
215: 2, 216: 6, 217: 4, 219: 4, 220: 5, 221: 4, 222: 4, 224: 4, 225: 3, 226: 2, 227: 1, 228: 5,
229: 2, 230: 2, 233: 5, 234: 1, 235: 2 (no displays on 177–179, 186, 190, 198–200, 206, 218, 223,
231, 232). A braced group of lines with one brace is one `mrow`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Chapter IV | Chapter 5 (the Introduction is chapter 1 of the main matter) | ch4 |
| § 1 … § 7 (Ch. IV) | Section 5.1 … 5.7 | ch4-sec-1 … ch4-sec-7 |
| No. 1 … No. 61 (Ch. IV) | Subsections 5.s.k (numbered within their section) | ch4-art-1 … ch4-art-61 |

Other entries citing "Ch. IV, No. n" should point to `ch4-art-n`, "Ch. IV § s" to `ch4-sec-s`,
"Ch. IV (k)" to `ch4-eq-k` (primes: `ch4-eq-18-prime`, `-25-prime`, `-32-prime`, `-33-prime`,
`-36-prime`, `-37-prime`, `-42-prime`, (42'') `ch4-eq-42-second`), Fig. 14 to `ch4-fig-14`.
Named items: Fundamental assumption `ch4-assumption-fundamental`, Fundamental Theorem (No. 41)
`ch4-thm-fundamental`, No. 10 I–V `ch4-prop-10-1` … `-5`, Properties I, II `ch4-property-1`,
`-2`, No. 17 Theorems I–III `ch4-thm-17-1` … `-3`, theorem of No. 20 `ch4-thm-20`, of No. 30
`ch4-thm-30`, of No. 34 `ch4-thm-34`, associative law (No. 11) `ch4-thm-associative`, Lemma of
No. 33 `ch4-lemma-33`, of No. 56 `ch4-lemma-56`, definitions `ch4-def-10`, `ch4-def-22`,
`ch4-def-34`.

## Conventions to add

- Fraktur letters: 𝔈 (intersection cell; deformed cells, PDF 216) `\mathfrak{E}`; 𝔑, 𝔑′, 𝔑⁰
  (neighbourhoods of G) `\mathfrak{N}`; 𝔖 (homologous set, PDF 199) `\mathfrak{S}`; 𝔎, 𝔏 (a second
  complex coincident with K, L, PDF 214 ff.) `\mathfrak{K}`, `\mathfrak{L}`; ℜ (region, PDF 186)
  `\mathfrak{R}`; 𝔎 − 𝔉 of No. 12 as in Ch. III.
- An arc printed over an expression (the intersection elements of the second complex, PDF
  214–217) is `\overset{\frown}{…}` over the whole expression inside the parentheses.
- Words in formulas: Lc (looping coefficient) `\mathit{Lc}`, trace `\mathit{trace}\ C_p` (after
  Ch. III's `\mathit{trace}`); the looping cycle Lγ (PDF 223, the second letter is a Greek γ on a
  600-dpi zoom) `L\gamma`.
- ≡ (three bars, PDF 228, 235) is `\equiv`; ⊄ (PDF 219) `\not\subset`; ≉ (PDF 196)
  `\not\approx`.
- ϰ, ϱ (PDF 189, 192–193, 202 ff.) are `\varkappa`, `\varrho`; ξ, η, θ, ε (`\varepsilon`) as usual.
- Bold matrices (convention): 𝒂, 𝒃, 𝒙, 𝒚 and the bold Greek matrices ζ, η of Nos. 14–15
  (`\boldsymbol{\zeta}^p`, `\boldsymbol{\eta}^{*q}`); their entries ζ^p_i, η^p_ij are in light
  italic and are plain `\zeta`, `\eta`. The bold 1 of a unit matrix (PDF 192, 234) is
  `\mathbf{1}`.
- Small printed fractions (1/10 ϱ, 1/4 d) are `\tfrac{1}{10}`.
- Two items set one above the other between braces inside a display (No. 53) are
  `\left.\begin{array}{c}…\end{array}\right\}`, with the italic words `\textit{…}`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 179: "Since F(E_p) is an absolute M_p" (the boundary of E_p would be an M_{p−1}).
- PDF 183: "E_p · η_i E^*_{q−1}" — no superscript i on E^*_{q−1} (600 dpi). Comment in source.
- PDF 193: in the first braced group for the starred sets, lines 1 and 3 are identical
  ("Γ^{*i}_{n−p+1} or Δ^{*i}_{n−p+1} → 0"). Comment in source.
- PDF 196: "Γ_p = Σ x_i · Γ^i_p ≉ 0" (capital Γ^i_p where the cycles are γ^i_p); "(γ_p · γ^{*j}_{n−p})"
  without i. Comment in source for the first.
- PDF 201: "comparison of the Γ' and Δ's" (apostrophe, no s, after Γ). Comment in source.
- PDF 204: "conseqnence" (the u is set upside down, 600 dpi). Comment in source.
- PDF 203: second line of (28) has "(C^α − D)" without subscripts.
- PDF 205: "if there any" (no "are"); "D_p · C^*_q ∼ C^α_p · C^{*α}_q" (no α on the left C^*_q).
- PDF 208: "which implies (32)" after the Lemma whose formula is (33). xref to (32) as printed.
- PDF 209: (34) reads "C^{*α}_q ∼ C^{*β}_q".
- PDF 211: "(𝔑^i as in No. 34)" — the 𝔑^i are introduced in No. 35. xref to No. 34 as printed.
- PDF 213: "[C^{h_{i+1}}_{q_i} · C^{h_i}_{q_i+1}]" (q_i + 1, not q_{i+1}); "some one C_q on L"
  (no index). Comment in source for the first.
- PDF 218: "when A ⊂ G_i" (subscript i, the circuits are G^i elsewhere); "with C_p·C_{n−p} and
  C_p·C_{n−p}." (the two expressions are identical, no arcs visible).
- PDF 221: "(C_p − C^β_p · (C^*_q · E^{**h}_{n−s})) = 0" (no parentheses round C_p − C^β_p).
- PDF 220: "(Σ x_i 𝔈^i · E^{**h}_{n−s})" (no s on 𝔈^i).
- PDF 228: "(a) When p = s and E_s occurs in C_s" (C_s for C_p).
- PDF 230: "(trace C_p, trace C_q)_{Lk}" with a comma (a dot in (47)).
- PDF 233: "for n a multiple of four, i. e. for M_{4n}".

## Faint, broken or covered marks (kept at their sensible reading)

- PDF 189: the second σ of "σ_s σ_ϱ" has a faint top stroke and looks like an o; read σ.
- PDF 202: the superscript of "K^{*α}" (first list) is damaged and looks like an upright a; read α.
- PDF 208: the label of the second display "(33)" has only a speck where the prime stands; the
  text cites it as (33') on PDF 209, so it is tagged (33'). Reviewer may check.
- PDF 217: a library stamp "DEPARTMENT OF MATHEMATICS" is printed diagonally over No. 43. Not
  transcribed. Under it: "Since", "(Ch. III", "simplify" partly covered; the two E_n ("with E_n as
  indicatrix", "other than E_n") show only in outline; the sign between (E·A)⌢ and (G·A)⌢ shows
  the left ends of two bars. Supplied as E_n, E_n, "=", with UNREADABLE comments.
- PDF 222: "p = n −− 1": the minus is broken in two; read n − 1.
- PDF 228: "trace C_p ≡ 0": the three bars are faint; read ≡.
- PDF 233: the left edge of the text is cut by the binding in the scan; first letters read with
  the OCR (e.g. the n of "n, α, β, ⋯, λ").
- PDF 197: "a subcycle of Φ." — the stop after Φ is a damaged mark; read as a full stop
  (capital follows).

## Judgments for the reviewer

1. Equation numbering (book rule): (1)–(48) auto-numbered, in step with the printed labels;
   primed labels hand-tagged; displays of two lines with one label ((6), (23), (27), (28), (46),
   (47)) are single numbered displays with `aligned`, braces as printed.
2. β of No. 3 (indicatrix signs, PDF 179–181) look heavy, but so does every Greek letter of the
   font (σ too, which the conventions write `\sigma`); written plain `\beta`. The ζ, η matrices of
   Nos. 14–15 are clearly heavier than their entries and are `\boldsymbol` (compared on PDF 192,
   193 at 600 dpi).
3. Blocks: the italic properties I–V of No. 10 and Properties I, II of No. 26 are `proposition`s
   titled with their labels; "Fundamental Assumption" (No. 21) is an `assumption`; "Definitions"
   (No. 22) one `definition` titled "Definitions" holding both paragraphs; the theorems run in
   after the article number (Nos. 30, 38's Remark) are blocks inside an untitled subsection.
   "Conclusion" (No. 57, spaced capitals) is a titled `paragraphs`.
4. Italic statements run into paragraphs are `em` (not blocks): No. 4 end, No. 10 (IV
   equivalent), No. 27, No. 29, No. 35, No. 36, No. 37, No. 38, No. 39 (Th. V in new form), No. 40
   (two), No. 43 (two), No. 47 (two), No. 51, No. 53 (a)–(c), No. 57, No. 59, No. 60, No. 61. The
   Definition of No. 34 (wholly italic) is a `definition` without `em`.
5. Fig. 14 is placed after the paragraph it stands beside (No. 10, PDF 186); empty caption (the
   print has "Fig. 14." only); description written from the crop.
6. Citations split into one xref per number, brackets in the link text, as in Chs. II–III.
   "Veblen and Alexander [15, 16, 17, 18]" (PDF 232) and "Alexander [15, 16, 17, 18]" go to
   Alexander 15–18; "Heegard [1]" to `bibliography-heegaard-1` (spelled as printed in the text).
7. References to Ch. I–III items are xrefs (Ch. I Nos. 27, 28, 61; Ch. II Nos. 25, 45, 49, (7);
   Ch. III Nos. 4, 5, 8, 12, 13, 18, 24, 26, 27, 29, 30, 33, 35 Corollary, 37, 41, § 3).
   Ch. VII and Ch. VIII are printed text with XREF comments (entries not transcribed). No page
   references in the chapter.
8. Line-end hyphens joined (inter-section, com-ponent, inde-pendent, sub-division …); kept
   hyphenated as printed mid-line: "zero-divisor", "non-intersecting", "point-sets",
   "orientation-preserving", "skew-symmetric", "Veblen-Weyl", "double-starred". "fundam-ental"
   (bold heading, PDF 184) joined as "fundamental".
9. "a priori" is roman on PDF 191, italic on PDF 226 and 233 (`em` there only); "a fortiori",
   "ab initio", "not", "unmodified", "convex" italic as printed; "loc. cit." roman.
10. The schematic index table of No. 16 (PDF 194) is an `array` with a vertical rule after the
    first column and a rule under the head row, as printed.

## Unreadable

Only the stamp-covered marks of PDF 217 listed above (supplied from the sense, with comments).
