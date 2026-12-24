# Notes: Chapter VI, Transformations of manifolds, their coincidences and fixed points (ch6)

Printed pp. 244-290, PDF 260-306. The chapter begins at the top of PDF 260 under "CHAPTER VI"
and ends at the foot of PDF 306 (No. 46). Chapter V ends on PDF 259 and Chapter VII begins on a
new page (PDF 307), so no page is shared with a neighbour.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch6.ptx`. Prose from the OCR checked against the page images;
  every display and the dense inline mathematics read from 300-dpi zooms (600 dpi where a glyph
  had to be told apart). Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- No macros added to `main.ptx`. No footnotes in the chapter.
- Figures: Fig. 15 (PDF 265) cropped as `assets/ch6-figure-1`, Fig. 16 (PDF 281) as
  `assets/ch6-figure-2`, each in a `figure` with an empty caption (the original prints only the
  label) and a description. Not redrawn. (The crop boxes were taken from `./scan lines`, whose
  coordinates are the crop's points; the 150-dpi pixel ×0.48 rule did not match on this page.)
- Two small tables in No. 24 (PDF 285-286) as bare `tabular`s, as Ch. III does.

Structure: introduction (PDF 260-261); seven sections `ch6-sec-1` ... `ch6-sec-7`; articles 1-46
as `subsection`s `ch6-art-N`, empty title or the bold run-in head as title. Unnumbered theorems
are `theorem`s (Nos. 10, 11 twice, 27, 42, 44, 46); "Alexander's Theorem" and "Duality Theorem for
the Pseudocycles" are titled theorems; Theorems I, II of No. 29 are `theorem`s titled with the
numeral. Hopf's consequences I-IV of No. 34 (set in roman type) are `proposition`s titled with
the numeral, as Ch. V does for its roman-type properties. "Fundamental Problem" and "The Restricted
Problem" are `problem`s; "Assumptions" (No. 4) and "Assumption" (No. 42) are `assumption`s;
Definition (No. 10) a `definition`; Remark(s) `remark`s (one block per "Remarks" heading, items as
paragraphs beginning with their numeral, as in Ch. V); "Application" (Nos. 11, 27, 46) and
"Conclusion" (No. 38) titled `paragraphs`, as Ch. II and IV do for "Conclusion".

Equations (1)-(39) are `number="yes"` (book numbering, 6.1 ...); (12') and (14') are hand-tagged.
Two-line displays with one label ((1), (2), (11), (18), (19), (21), (33)) are single `mrow`s
with aligned/gathered, braced where the original braces them.

Displays per page (the file has the same number): 260: 1; 261-263: 0; 264: 1; 265-267: 0;
268: 5; 269: 1; 270: 1; 271: 1; 272: 2; 273-274: 0; 275: 2; 276: 2; 277: 2; 278: 2; 279: 3;
280: 2; 281: 4; 282: 7; 283: 4; 284: 4; 285: 4; 286: 3; 287: 1; 288: 5; 289: 1; 290: 1; 291: 0;
292: 1; 293: 1; 294: 0; 295: 8; 296: 5; 297: 1; 298: 0; 299: 5; 300: 5; 301: 0; 302: 2; 303: 0;
304: 4; 305: 1; 306: 0.

## Cross-references

Internal references (Nos., formulas, theorems, Fig. 15, 16, §§) are `xref`s. References to other
entries are `xref`s to ids that exist: ch1-art-61; ch2-sec-1, -sec-2, -sec-5, -art-15, -art-25,
-art-45, -art-49; ch3, ch3-art-34, -35, -44, -45, ch3-eq-3, -7, -9; ch4, ch4-sec-2, -3, -4, -7,
ch4-art-17, -39; ch5, ch5-sec-3, ch5-art-4, -29, -30, ch5-eq-21, -22, -30. Bibliography: brouwer-1,
-2, -7; lefschetz-8, -9, -14, -17, -18; birkhoff-1, -3; nielsen-6; hopf-6, -7, -8, -11;
alexander-9, -19; feigl-2; poincare-1; kampen-3.

References into entries not yet transcribed are printed text with an `XREF` comment:
"Ch. VII, § 6" (PDF 260, ch7-sec-6), "Ch. VIII, § 2" (PDF 293, ch8-sec-2), "Ch. VIII, No. 15"
(PDF 294, ch8-art-15). Citations of numbered formulas of the author's papers ("(59.2) of [8]",
"[40.5] of [9]", "(39.1) of [9]", "(10.4) loc. cit.", "(35.3)", "(36.2)", "(37.1)") are kept as
text with the bracketed paper as an `xref`.

## Renumbered divisions

None. Articles keep their printed numbers in comments; sections are numbered 1-7 as printed.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 262, Remark II of No. 2: "similarly for L' and K' − L'" has no bar over K' − L', unlike
  the other two closures in the paragraph (comment in the file).
- PDF 268, No. 7: "in the sense of the extension of No. 5, Remark II" (the extension is
  Remark II of No. 4; No. 5 has a single Remark). Kept, no link (comment in the file).
- PDF 278, (11): the first line is Δ_n · C*_p × K' (no star on K'), the last term ends · K'*.
- PDF 279, (13): C_p = Proj_K ℭ_p (No. 17 defines C'_p as the projection on K').
- PDF 281: "But b'^j × K' = b'^j" (the display just above has b'^j · K'); a dot is printed above
  the equals sign, read as a speck (comment in the file).
- PDF 286, second table, Case A: 𝒜¹ = K × L'¹ + L × K'¹ (No. 4 has L¹ × K').
- PDF 287: β^p = (−1)^{p(n+1)} (α^{n−p})' while (27) has the exponent n(p+1).
- PDF 293, display: "(−1)^n ζ = (Γ_n · Γ⁰_n,)" with a comma inside the parenthesis (600 dpi;
  comment in the file).
- PDF 293, No. 32: "by No. 28 ζ = the Euler-Poincaré characteristic" (the theorem is in No. 27).
  Kept with an xref to No. 28.
- PDF 294, No. 33: the simplexes "are projected on K into +E' and the others into −E'".
- PDF 296, III: the right-hand side of (35) "is R_p(M_n)".
- PDF 306, No. 46: "continous" (comment); "in its strict form, Coupling ..." with a comma before
  the capital (comment).

## Faint marks kept at their sensible reading

- PDF 281: the dot over "=" in b'^j × K' = b'^j, and a stray dot at the left of "But", left out.
- PDF 282: the bar over a^i_{n−p} · b^h_p in the "Therefore" display is dashed/broken; written as
  an overline, as in the next display.
- PDF 288, Theorem of No. 27: the bar over "K − L" sits between the lines; read as
  \overline{K - L} (zoom p288d).

## Judgments for the reviewer

- Fraktur letters, each settled at 600 dpi against a neighbour: 𝔈 (\mathfrak{E}, with a middle
  tongue) for the cells of Γ_n in (5)-(7) and No. 33 (PDF 275-276, 294); ℭ (\mathfrak{C}, no
  tongue) for the chain over C_p from No. 17 on (PDF 277-283); 𝔑 (neighbourhood, PDF 277-280)
  against ℜ (the region of S_n, PDF 292); 𝔇 (deformation 𝔇^ε, PDF 277-278, and vector
  distributions, PDF 290-293); 𝔎 (the auxiliary manifold, PDF 298-306); 𝔏 (PDF 299-306);
  𝔗 (extension, PDF 303-305); 𝔖 (PDF 304).
- Bold matrices. The book sets matrices in heavy letters, but the weight in this chapter is
  uneven: in (2), (3), (19), (21)-(27), (31), (33)-(36) and in the text that names "the matrices"
  ε, η, α, β, f, g, φ, γ, λ, μ the letters are heavy and are written \boldsymbol. Entries with
  subscripts (ε^s_{ij}, α^{n−p}_{ih}, f^p_{hj}, g^p_{ij}, φ^p_{ij}, γ^p_{ij}) are plain. Scalars
  printed light are plain: ε⁰ = f^n, η^n = g⁰ (PDF 283), ε^n = g⁰, ε⁰ = g^n and the degree g^n
  (PDF 284), g⁰, g^n (PDF 289-290), f⁰ (PDF 306). ε⁰, ε^n on PDF 269-270 look heavy and are bold.
  In (22) β^p looks lighter than α, g, f; written bold as a matrix of the same product. The unit
  matrix "1" printed heavy (f^p = 1, g^p = 1) is \boldsymbol{1}. A reviewer may prefer one rule.
- The a, b, c of Remark I(a)-(b) of No. 23 (PDF 285) are heavy sans-serif matrix letters:
  \boldsymbol{a}, \boldsymbol{b}, \boldsymbol{c}.
- "trace" and "Proj" are italic in the formulas: \mathit{trace}, \mathit{Proj}_K (as Ch. V).
- Not-homologous (a wave crossed by a vertical stroke, PDF 263, 289): \not\sim. ⊄ with a
  stroke (PDF 268, No. 7(b)): \not\subset.
- The index of a fixed point is τ, the sum ζ (PDF 292-293); the Betti numbers of the
  pseudocycles ρ (PDF 302), written \rho. Φ (boundary of N, PDF 287, 303, 305) is \Phi;
  Π_n (PDF 298) \Pi.
- The italic statement inside Remark I of No. 4 ("For absolute manifolds ...") and the italic
  sentences run into paragraphs (Nos. 2, 3, 7, 8, 11, 16, 20, 32, 33, 45, 46) are `em`, not blocks,
  as in Ch. IV-V.
- Fundamental Problem / Restricted Problem as `problem` (PreTeXt prints "Problem"); the original
  prints them as run-in headings in capitals and small capitals.
- No. 20 (PDF 279-280): the italic phrase "the intersection cycle at the left in accordance with
  the procedure" runs across the page turn; "in" is the last word of PDF 279.
- Fig. 15's labels Λ-like are the script 𝒜 of the text; descriptions say 𝒜¹, 𝒜².
- In No. 43 and No. 45 the article number is followed directly by "Remarks." / "Remark."; each
  article is a subsection with an empty title holding the remark.

## Conventions to add

- Fraktur letters of this chapter: \mathfrak{E} (𝔈, with middle tongue) vs \mathfrak{C} (ℭ);
  \mathfrak{N} vs \mathfrak{R}; \mathfrak{D}, \mathfrak{K}, \mathfrak{L}, \mathfrak{T},
  \mathfrak{S}.
- Index τ and sum ζ (Ch. VI No. 32); pseudocycle Betti numbers \rho (Ch. VI No. 41).
- Unit matrix printed as a heavy 1: \boldsymbol{1}.
- Italic operator words in formulas: \mathit{trace}, \mathit{Proj}.
