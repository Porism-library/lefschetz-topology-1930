# Notes: Chapter VII, Infinite complexes and their applications (ch7)

Printed pp. 291-360, PDF 307-376. The chapter begins at the top of PDF 307 ("CHAPTER VII") and
ends at the foot of PDF 376 (end of No. 63). No page is shared with Ch. VI or Ch. VIII.

## What was done

- Pass 1: OCR read with `./scan pagetext`, every page image viewed; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch7.ptx`. Prose from the OCR checked against the page images;
  every display and the dense inline mathematics read from 300-dpi zooms (600-1200 dpi where a
  glyph had to be told apart). Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- No macros added to `main.ptx`. No footnotes, figures or tables in the chapter.

Structure: introduction (PDF 307-308); sections `ch7-sec-1` ... `ch7-sec-6` as printed;
articles 1-63 as `subsection`s `ch7-art-N` (empty title, or the bold run-in head as title).
Theorem-like blocks as listed in the manifest. Equations (1)-(49) are `number="yes"`; primes and
the label (a) of No. 52 are `\tag`s.

Displays per page (the file has the same number; a display of several lines counts once):
307: 0; 308: 1; 309: 1; 310: 0; 311: 1; 312-313: 0; 314: 7; 315: 5; 316: 0; 317: 5; 318: 2;
319: 4; 320: 1; 321: 3; 322: 3; 323: 1; 324: 1; 325: 2; 326-327: 0; 328: 1; 329: 0; 330: 6;
331: 0; 332: 3; 333: 7; 334: 6; 335: 4; 336: 3; 337: 3; 338: 0; 339: 1; 340: 2; 341: 0;
342: 1; 343: 0; 344: 1; 345: 0; 346: 3; 347: 4; 348: 5; 349: 0; 350: 1; 351: 3; 352: 2;
353: 7; 354: 6; 355: 5; 356: 5; 357: 0; 358: 2; 359: 1; 360-363: 0; 364: 2; 365: 3; 366: 4;
367: 2; 368: 5; 369: 3; 370: 1; 371: 1; 372: 2; 373: 3; 374: 2; 375: 2; 376: 0.

## Cross-references

Internal references (Nos., formulas, theorems, §§, Remarks) are `xref`s. References to other
entries are `xref`s to ids that exist: ch1-art-5, -21, -51; ch2, ch2-sec-5, ch2-art-15, -24,
-43, -45, -50; ch3, ch3-sec-4, ch3-art-31, -34, ch3-eq-7, -9, -17, -20; ch4, ch4-sec-1, -2, -3,
-4, -6, ch4-art-17, -20, -29, -39, ch4-eq-19, -20; ch5, ch5-sec-3, ch5-art-26, -28, -29,
ch5-eq-6, -26; ch6, ch6-sec-4, -7, ch6-art-21, ch6-eq-22, -23, -28, -29. No XREF comments
remain. Ch. VI's notes list "Ch. VII, § 6" as pointing to ch7-sec-6, which now exists.

## Renumbered divisions

None. Sections are numbered 1-6 as printed; articles keep their printed numbers in comments and
in the `ch7-art-N` ids.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 308, introduction: "basic and final theorem in that direction (No. 61)"; the
  Fundamental Coincidence and Fixed Point Theorem is stated in No. 62 (No. 61 prepares it).
  Linked to No. 61 as printed.
- PDF 312, No. 3 (b): "such that every N′ is an exact sum" (no superscript i on N′; comment).
- PDF 321, No. 11: "⊂ K_{i−h−1}" with a subscript, where the text has K^{i−1} (superscript).
- PDF 324, No. 15: "Δ′^i_μ = F(E′^i_{μ+1})" (μ for the K′ dimension, where ν is used elsewhere).
- PDF 325, (14): Γ^h_μ (superscript h) where the base is {Γ^i_μ}.
- PDF 330, (16): "(Γ^α_p · G^α_{n−p}) = δ_{αβ}" (G carries α, not β; 600-dpi zoom).
- PDF 337, No. 25: "justify passing from (23) to (27) ... the coefficients in (27) are all
  finite. Hence (25) represents ..."; kept.
- PDF 338, No. 25: "Our Theorems I, II, III of Nr. 19" ("Nr." for "No."); linked.
- PDF 340, No. 29: "difinition" (zoom).
- PDF 344, No. 34: "reducible by subdivion, section, deformation" (zoom).
- PDF 347, No. 36: "D′^{h_i}_p → Δ^{h_i}_p − Δ^{h_{i+1}}_p" (subscript p on D′, a
  (p+1)-chain).
- PDF 349, Remark II of No. 38: "An equivalent precedure" (zoom).
- PDF 358, No. 45: "reduced by the deformation theorem (No. 3)"; the deformation theorems are
  in Nos. 2 and 34. Linked to No. 3 as printed.
- PDF 358, No. 46: "bounds a chain g_{p−1} on the cell" (for g_{r−p}).
- PDF 361, No. 47: "If Γ^{1h}_r is the image of 𝔗_{1h}. then," (full stop before "then").
- PDF 369: "We have, in, addition for the cycles Δ" (comma after "in").
- PDF 370, No. 56: "Suppose that the inequality holds" after a ≦ (the strict inequality is
  meant); all signs ≦ as printed.
- PDF 371, No. 56: "t^p = t^p_{i−1}, i < q; t^p = t^p_i, i > q" (i where p is meant).
- PDF 376, No. 63: "Birkhoff-Kellogg [1] (1922)": the bibliography has no Kellogg entry; the
  joint paper of 1922 is Birkhoff 5. The citation keeps the printed "[1]" and links to
  `bibliography-birkhoff-5` (comment in the file).

## Faint marks kept at their sensible reading

- PDF 317: a library stamp ("Department of Mathematics") lies diagonally across six lines of
  No. 7; every word under it is legible (we have, say i, remains, say that, first, independent,
  take). Comment in the file.
- PDF 325: a dot above the first × in "E × E′ → E × Δ′ ± Δ × E′ ≈ 0": speck, left out.
- PDF 334 (inserted page), last display: "G^α_{n−p.} =" with a dot after the subscript, read
  as a speck (comment).
- PDF 338, Remark of No. 26: a raised dot after "On the other hand,": speck.
- PDF 342: the bar over the right-hand side of F^{*α} = (G^α − G^α Σ F^β) is printed in two
  pieces; written as one overline over the whole right-hand side (comment).
- PDF 348: in Γ^i_{p+1} = C^i − C^{i+1} − (D^i − D^{i+1}) → 0 the plus of the last
  superscript is faint; read i+1 (comment).
- PDF 355, No. 42: "Γ_p ≈ 0 mod N^{α_i}" has a dot over N (the line above has N̄): written N
  without bar (comment). Same for "on N^i" at the end of the Theorem of No. 53, PDF 367
  (comment).

## Judgments for the reviewer

- Total ideal element: the Λ-like letter with a hook (PDF 313 on) is the same glyph as the
  script 𝒜 of Ch. V (checked against PDF 264): `\mathcal{A}`. The total ideal elements of
  K, K′ in Nos. 14-18, 31 on, are a bold-looking λ, λ′: `\lambda`.
- Fraktur letters, each compared at 600-1200 dpi: the compact space of No. 17-18 and the
  complex of No. 56 have a closed round loop at the top (𝔎, `\mathfrak{K}`), unlike the flat
  top of ℜ on PDF 18; the region of No. 18 and the regions ℜ^1, ℜ^2 of No. 44 are ℜ
  (`\mathfrak{R}`); neighbourhoods 𝔑 (`\mathfrak{N}`); the generic cell and the joining cell
  𝔈 (`\mathfrak{E}`, with tongue); 𝔐 moduli; 𝔏 (No. 29); 𝔗 extensions (No. 47 on).
  The extension of the identity {𝔍_h} (PDF 363, 364, 372) is a Fraktur I/J whose lower bowl
  reaches just below the baseline: written `\mathfrak{J}`; it could be ℑ (`\mathfrak{I}`).
- Matrices: in Nos. 55-62 (PDF 369-375) φ, ψ, ρ, τ, ω and the zero blocks are printed heavy
  and are `\boldsymbol`; their entries with subscripts (φ^p_{αβ}, ψ^{pi}_{αβ}, ρ^p_{λβ},
  τ^p_{λμ}, ω_{αμ}) are plain, as in Ch. VI. On PDF 338 (No. 27) "the matrices α^p, β^p" and
  "α^p = 1, β^p = 1" look light and are written plain. "trace" is italic: `\mathit{trace}`.
- The ϱ of Remark II, No. 38 and ϱ_{r−p}(L) (No. 45-46), and ϱ, ϱ_0 of No. 50, are written
  `\rho` (plain form), as Ch. VI does.
- Theorems I-VII of No. 19, I-III of No. 39 (set in roman type in the original) and Lemmas I,
  II of No. 46 are theorem/lemma blocks titled with the numeral. The italic sentences run into
  paragraphs (Nos. 1, 4, 17, 18, 31, 48, 49, 57) are `em`, not blocks, as in Chs. IV-VI. The
  cases I, II of No. 49 are paragraphs beginning with the numeral, their italic part `em`.
- No. 52: the two-line display printed with "(a)" in the margin is one display with
  `\tag{a}`, and the later "(a)" references to it are `xref`s; the italic proposition (b) is a
  paragraph beginning "(b)", and its references stay plain text.
- No. 28 "Conclusion" is a titled `paragraphs`, as in Ch. VI; No. 38 "Remarks" is one
  `remark` titled Remarks with the items I-IV as paragraphs.
- The display "I. N^i ⊃ N̄^{i+1}; II. ∏N^i = 0" (PDF 311) keeps the labels I., II. as text
  inside the display; the text refers to "conditions I, II" in plain words.
- Several two-part displays printed on one line with a semicolon (e.g. PDF 346, 358) are kept
  on one line; the braced display on PDF 368 is one `mrow` with `\left. ... \right\}`.
- The wording "No. 11, Remark" (PDF 332) links to the remark block `ch7-remark-11`;
  "No. 38, Remark III" (PDF 376) links to the remarks block `ch7-remarks-38`.

## Conventions to add

- mod written `\bmod` throughout this chapter (Ch. VI uses `\text{ mod }`; one form should be
  fixed for the book).
- Total ideal element 𝒜 is `\mathcal{A}` (same glyph as Ch. V's script A).
- Fraktur 𝔎 (closed top loop) vs ℜ (flat top) as above; 𝔍 for the identity's extension
  (Ch. VII No. 49), unsettled between `\mathfrak{J}` and `\mathfrak{I}`.
- Matrix notation in double bars: `\left\| \begin{matrix} ... \end{matrix} \right\|`;
  bold zero block `\boldsymbol{0}`.
