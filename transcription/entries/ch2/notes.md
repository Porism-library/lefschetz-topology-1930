# Notes: Chapter II, Topological invariance of the homology characters. Generalized complexes (printed pp. 72–114, PDF 88–130)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md),
  `transcription/conventions.md`, `survey.yml`, and the Chapter I entry and notes as a model.
- Pass 1: structure from the OCR text and page images; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch2.ptx` a few pages at a time. Prose from `./scan pagetext`,
  checked against each page image; every formula, italic phrase and doubtful glyph read from
  300-dpi zooms, 600 dpi where needed (`zoom/`). A page comment `<!-- page N (PDF M) -->` at the
  start of each of the 43 pages.
- Figures: three crops with `./scan crop` (`assets/ch2-figure-10`, `-11`, `-12`, PDF and SVG),
  each checked by reading the cropped PDF; Figs. 10 and 11 recropped wider (the first crops cut
  off their right edge). The "Fig. n." labels are left out of the crops.
- Pass 3: `./scan validate` is clean and every reference has its target.
- No macros added to `main.ptx`.

## Counts

8 sections, 51 articles (subsections), 60 `md` displays (checked page by page against the scan:
PDF 90: 7, 91: 1, 94: 7, 95: 3, 97: 1, 99: 1, 104: 3, 111: 3, 118: 4, 119: 4, 120: 6, 121: 1,
122: 2, 123: 1, 124: 2, 125: 1, 126: 1, 127: 7, 128: 3, 129: 2), 12 printed equation labels
(11 auto-numbered, (9') hand-tagged), 3 figures, 0 footnotes, 19 theorems, 2 lemmas,
5 corollaries, 3 propositions, 4 definitions, 12 remarks, 5 examples, 2 titled `paragraphs`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Chapter II | Chapter 3 (the Introduction is chapter 1 of the main matter) | ch2 |
| § 1 … § 8 (Ch. II) | Section 3.1 … 3.8 | ch2-sec-1 … ch2-sec-8 |
| No. 1 … No. 51 (Ch. II) | Subsections 3.s.k (numbered within their section, e.g. No. 7 = 3.2.1) | ch2-art-1 … ch2-art-51 |

Other entries citing "Ch. II, No. n" should point to `ch2-art-n`, "Ch. II § s" to `ch2-sec-s`,
"Ch. II (k)" to `ch2-eq-k` ((9') is `ch2-eq-9-prime`). Ch. I's footnote "the end of Ch. II"
(PDF 28) means § 8 (`ch2-sec-8`).

## Conventions to add

- `\mathfrak{D}` for the deformation chain/complex/polyhedron (𝔇C_p, 𝔇Π_n, PDF 94 ff.);
  `\mathfrak{E}` for the cells of No. 24 (PDF 109); `\mathfrak{K}`, `\mathfrak{L}`, `\mathfrak{N}`
  for the homeomorphic pair and its neighbourhoods (No. 28, PDF 112–113).
- ⋚ (< over = over >, PDF 101 "K_p (p ⋚ n)") is `\lesseqgtr`.
- ∼ with a vertical stroke (PDF 129 "≁ 0 on itself") is `\nsim`; ⊂ with a vertical stroke
  (PDF 117) is `\not\subset`.
- The bar over a simplex or cell (closure: σ̄_n, Ē_n, the bar over "B^0 σ'_p" or "σ_i σ'_j") is
  `\overline{...}` over exactly the symbols it covers in print.
- The product sign of Riemann's relation (PDF 99) is printed as an italic capital Π at letter
  size; written `\Pi` (it is the same glyph as the polyhedron Π_n).
- Unnumbered "THEOREM." run-in headings named by a phrase ("THE FUNDAMENTAL DEFORMATION THEOREM.",
  "INVARIANCE OF DIMENSIONALITY. THEOREM.") become theorems titled with the phrase.
- "CONCLUSION." in small capitals (Nos. 4, 17) is a `paragraphs` titled Conclusion.
- Italic run-in headings "Combinatorial n-cell." etc. (No. 43) are `definition`s with that title.
- Italic Roman-numbered properties with proofs (No. 38 I–III) are `proposition`s titled with the
  numeral, as in Ch. I; "REMARKS. I. … II." and "COROLLARIES. I. …" are separate remarks or
  corollaries titled with the numerals; "EXAMPLES. I. … II." likewise.
- A byline-free chapter: no `author`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 90: "with {e_q^j} as the set of its cells. Let e_q^j have … the (singular) cell E_q^j",
  and "the set {E_q^j}" — subscript q where the chain is c_p (kept, no comment).
- PDF 91: "image of the non-singular chain C_p^i" — capital C (the next line has c_p^i). Comment
  in source.
- PDF 100: "each 1-cell of the final deformation of K, covers" — K followed by a comma, no
  subscript (K_1 is meant). Comment in source.
- PDF 103: "into a vertex of E_n … over E_n into the face of E_n" (cell called E_n^i just before).
- PDF 109: "locally connnected" (three n's).
- PDF 114: "hence mod F on tself" — the i of "itself" is not printed (600-dpi zoom shows nothing
  there). Kept as "tself" with a comment.
- PDF 115: "η < d(E, K − N)" — E without subscript (E_p before it). Kept.
- PDF 121: the boundary relations "E_0 → 0, E_1^1 → 0, E → 0, E_2 → 0": the third E has no
  subscript or superscript, only blank space (E_1^2 is meant). Kept as printed with a comment.
- PDF 122: "Poinaré [7]" (for Poincaré). Comment in source.
- PDF 127: (9') second line "(A, C'_q) → C_q + (A, F(C'_q))" — C_q without prime. Kept.
- PDF 117/118: No. 38 II calls H_n an "absolute orientable simple circuit", III calls E_n "an
  absolute orientable circuit mod L" (absolute and mod L together). Kept.

## Faint or broken marks (kept at their sensible reading, not raised as questions)

- PDF 89: a speck over the e of "studied" (OCR "studiéd") is dirt.
- PDF 97: the two ≡ of "p-cells ≡ 0, or ≡ 0 mod m" are faint; read ≡.
- PDF 99: a speck before "i = 1, 2, …"; PDF 102: a speck after σ̄_q; PDF 105: specks before "In
  regard" and after "18"; PDF 109: a speck in "subdivision .of mesh"; PDF 116: "N.." (speck after
  the period); PDF 120: a dot before the display E_2 → E_1^1 + …; PDF 121: a dot under the first
  comma of the display; PDF 129: a dot before "It is scarcely necessary". All dirt.
- PDF 106: two stray rules ("this for the", "general") repeat, one line off, the overlines of
  Ā−B̄ in the next line; PDF 126 a stray rule under "(i+j+1)" repeats the overline of σ̄_iσ'_j
  below, and one over "absolute cycle" repeats the bar of Ē_n. Printing artifacts, not
  transcribed.

## Judgments for the reviewer

1. PDF 101, No. 14: "If now we attach to each vertex B^s of σ̄_q": the superscript of this B is
   ill-formed and could be read q; written s, as in "correspond to B^s" on the next line
   (comment in source). The reading affects the formula's letter.
2. PDF 117: a library stamp ("DEPARTMENT OF MATHEMATICS") is printed diagonally across seven lines
   of No. 37. The covered words were read through the stamp at 600 dpi: "Q is on an n-cell …"
   (Q with no prime visible; the context is K − L, so unprimed), "is on", "on such", "incident
   n-cells", "same structure", "of S_n, hence". Comment in source.
3. Equation numbering (book rule): the auto-numbered displays get chapter-prefixed numbers
   (3.1 … 3.12, (9') hand-tagged); the run matches the printed one apart from the prefix.
   (10), printed as two lines with one label, is a single numbered display with `aligned`;
   (9'), two braced lines with one label, a single display with `cases` and `\tag{9'}`.
4. Italic statements with no block heading kept as `em` inside paragraphs (they are sentences of
   the argument, not set apart): No. 4 "The totality …" and "Every one of the above classes is a
   modulus."; No. 11's restatement "In order that Γ_p ∼ 0 …"; No. 18's last clause; No. 22 "The
   different orders of local connectedness are independent …" (run on into prose); No. 26 (a),
   (b); No. 27 "Let now K be once more an n-complex."; No. 42 the question; No. 45's last
   sentence; No. 50 "By simplicial subdivision of K …"; No. 51 two clauses. Candidates for
   blocks if the reviewer prefers: No. 22's independence statement and No. 50's convention.
5. "Brouwer [6]" and "Brouwer [8,11]" (PDF 115, 116), printed at the end of the italic theorem
   statements, are kept inside the statements (not moved to `creator`).
6. "THEOREM I/II", "LEMMA I/II" are blocks titled with the bare numeral; references "Theorem I",
   "Lemma I", "Corollary I", "V of No. 25", "No. 32 Corollary II" are xrefs to those blocks.
7. No. 38's paragraphs "I. … II. … III." (italic, each followed by its proof) are propositions;
   No. 49's "I. … II." are roman and stay paragraphs.
8. Figures: placed after the paragraph each interrupts (Fig. 10 in No. 10, Fig. 11 in No. 12,
   Fig. 12 in No. 13). Captions empty, as printed ("Fig. n." only); PreTeXt numbers them 3.1–3.3.
9. References to other entries: Ch. I, Nos. 9, 14, 15, 27, 35, 58 and "Ch. I" are xrefs into the
   transcribed Chapter I (`ch1-art-n`, `ch1`); "Ch. V" (PDF 126) an xref to `ch5`; "Ch. 6, § 3"
   (PDF 105, printed with an arabic 6) and "Ch. V Nos. 11, 13", "formula (6) of Ch. V" (PDF 127)
   are printed text with XREF comments. No page references in the chapter.
10. "Kerekjartó" (PDF 116) is printed without the first accent; kept. "Knaster-Kuratowski-
    Masurkiewicz" printed with spaced hyphens; written with plain hyphens.
11. Line-end hyphens joined: Regard-ing, sub-complex, defor-mations, homo-logical, corre-sponds,
    Correspon-ding, oppo-sitely, re-lations, homeo-morphically, etc.; "non-singular",
    "non-boundary", "Betti-numbers", "arc-wise" kept hyphenated as printed mid-line.
    "homology-/preserving" (PDF 104/105, across the page turn) kept as "homology-preserving",
    the page comment set inside the word with no space.
12. "a priori", "a fortiori" are italic in print: `em`.

## Unreadable

Nothing.
