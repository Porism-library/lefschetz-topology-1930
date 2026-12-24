# Notes: Chapter VIII (ch8), Applications to analytical and algebraic varieties

PDF 377–408, printed pp. 361–392. File: `source/entries/ch8.ptx`.

## What was done

- Pass 1: read the OCR of all 32 pages beside each page image; wrote `manifest.md`.
- Pass 2: transcribed the whole chapter, from the heading on PDF 377 to the foot of PDF 408
  (the Bibliography starts on PDF 409). Prose from the OCR checked against the images; every
  formula read from the page image, with zooms (in `zoom/`) wherever it was dense, at
  400–600 dpi for primes, bars and relation signs.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Count check: 61 displays in the scan (counted page by page) and 61 `md` in the file.
  8 numbered displays ((1), (2), (1'), (3)–(7)), 23 theorem-like blocks, 2 examples,
  1 remark. No footnotes, figures or tables.
- No macros added to `main.ptx`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 378, No. 1: "i = 1, 2, ···, r. a set of real functions": a full stop where a comma is
  expected.
- PDF 390, No. 14: heading printed "Histortcal note." (for "Historical"). Kept in the title.
- PDF 397, No. 19: "the orders u'_1, u''_1, ⋯, u''_r; u'_{r+1}, ⋯, u''_{2p} and
  u'_1, ⋯, u''_{2p}": the subscript 2p (where p is expected) is printed twice.
- PDF 400, No. 23: "(𝔙_r · 𝔚_{p−r}) = Σμ_i": the second factor is a Fraktur W, not V.
- PDF 400, No. 23: "it follows from (12)": the chapter has no display (12) (its displays
  are (1)–(7)). Kept as text with an `XREF` comment. The target is not identified. It may
  be a formula of Ch. III near No. 29 (ch3-eq-12 is a homology, so it probably isn't that one)
  or of Ch. IV.
- PDF 402, No. 25: "we have the following basic." (no noun after "basic", followed by THEOREM).
- PDF 404, Example II: "cuts out on 𝔙^2" with a superscript 2 (𝔙_2 is meant).
- PDF 404, Example II: the display ends "= μG^1 + λG^2". λ is printed although λ appears
  nowhere else in the example.
- PDF 407, No. 29 II: "as indicated at the end of No. 27". The remark about ideal points
  and the cone is at the end of No. 26. The xref goes to No. 27, as printed.
- PDF 389, No. 13: "representations such as (2)". (2) is the Jacobian matrix, and the
  parametric representations are (3). The xref goes to (2), as printed.
- PDF 397, No. 18: "Chosing" (for "Choosing"). PDF 393: "There exist, however some" (no comma).
- PDF 391: the display "ϱ = ±(V^{0i} … V^{i−1,i} · V^{i+1,i} … V^n)" ends in V^n, not V^{ni}.

## Faint or broken marks (read at their sensible reading, with a comment in the file)

- PDF 379: "irreducible, the more general type": a faint mark read as a comma.
- PDF 382: "a K^1_n covering ℜ̄^1_n": the bar over ℜ is short and faint. Read as the closure,
  like ℜ̄^i_n and ℜ̄^{i+1}_n in the same sentence.
- PDF 392: "a V_{n−1}, F_0(x) = 0, for its boundary": comma or full stop. Read as a comma.
- PDF 401: "𝔙_1 − O· is an M_2": a raised speck after O. Taken as a stray mark (𝔚 = O just
  before).
- PDF 404: a stray dot after the full stop of the display 𝔙^μ_{n−1} = μ𝔖_{n−1}.
- PDF 380: the bars on ε̄_p ("such that ε̄_p is also on V_p", "boundary ε̄_p − ε_p") are thin
  but present.

## Judgments for the reviewer

1. **PDF 387, No. 12: "We may assume that Ē^i does not meet the boundary of V^i."** Only
   a short stroke at the upper left of the E survives. I read it as a broken overbar
   (closure), which fits the sense. It could also be a speck, which would make it a plain
   E^i. This changes the meaning slightly, so it needs a decision.
2. **PDF 408: the β in "trace α^{−1} g β f'"** is printed lighter than the bold α, g, f
   beside it. I set it bold, because it is the matrix β defined two lines above as bold.
3. **PDF 407: μ_1 = f^2, μ'_1 = f^0; μ_2 = g^2, μ'_2 = g^0**: f and g look like ordinary
   italic there, not the bold matrix letters of PDF 408, so I kept them italic. (In Ch. VI they
   are the 1×1 matrices f^p, g^p.)
4. **Unheaded statements set as blocks.** The standing rule is that a statement printed as
   a theorem or the like without a heading still becomes that block. So Kronecker's italic
   "following problem" (PDF 390) is a `problem` (PreTeXt prints "Problem"). The italic
   "following proposition" of No. 21 (PDF 399) is a `proposition` (PreTeXt prints
   "Proposition"). For the problem the italics are kept with `em`, because PreTeXt does not
   set problem statements in italics. The introducing words ("Kronecker was interested in the
   following problem:", "The proof rests upon the following proposition:") stay as a paragraph
   before each block.
5. The Roman-numbered paragraphs of No. 15 (I. *Theorem of Poincaré-Bohl.*, II., III.) and of
   No. 29 (I.–IV., enumerative questions) are plain paragraphs with italic run-in words, not
   blocks. Their statements are not italic and they are not set as enunciations.
6. PDF 393: "V_{n−2}, V_{n−3}". The second subscript digit looks like a bold 8 or 3 in
   this face. I read it as 3, which the sequence requires.
7. PDF 408: "The number v such that f = −v1": a rounded Latin v. On PDF 404 the Greek ν of
   "say ν times" has a different, pointed shape.
8. The crossed homology sign of Nos. 23 and 27 (PDF 400, 401, 403) has two waves with a
   vertical stroke, so it is `\not\approx` (not `\not\sim`). The crossed ⊂ (PDF 395, 398)
   is `\not\subset`.
9. Display (2)'s reference "(2)" and the "(12)" are discussed above.
10. References into other chapters are `xref`s, because all their targets exist in the book:
    ch1-sec-6, ch2-sec-5, ch2-art-26, ch3-sec-4, ch3-art-29, ch4-sec-1 … ch4-sec-6, ch4-art-42,
    ch4-art-46, ch4-art-51, ch4-art-60, ch4-eq-20, ch6-art-31, ch6-art-32, ch6-sec-5, ch6-eq-22,
    ch6-eq-28, and the chapters ch4, ch6.
11. Book titles in the prose are `pubtitle`: *Cours d'Analyse*, *Vorlesungen über algebraische
    Geometrie* (PDF 402, printed roman), *Kalkül der abzählenden Geometrie* (PDF 406, italic).

## Renumbered divisions

Sections § 1–§ 4 are PreTeXt sections 8.1–8.4 (same digits). Articles 1–29 are subsections
`ch8-art-1` … `ch8-art-29` under their sections, as in ch7. PreTeXt numbers them within the
section (No. 9 prints as 8.2.1, for example). Every reference to an article is an `xref` with
`text="custom"` and the printed "No. N", so the printed label is what the reader sees.

## Conventions to add

- Analytical complex ϰ (Ch. VIII): `\varkappa`. Kronecker characteristic and Picard number ϱ:
  `\varrho`. This follows the majority use in other entries.
- Fraktur letters of Ch. VIII § 3–4: 𝔙 `\mathfrak{V}` (complex variety), 𝔚 `\mathfrak{W}`
  (singular locus), 𝔈 `\mathfrak{E}` (complex cell), 𝔖 `\mathfrak{S}` (complex projective
  space), 𝔊 `\mathfrak{G}` (hyperplane section), 𝔄 `\mathfrak{A}` (algebraic modulus).
- Crossed ≈ (two waves with a vertical stroke): `\not\approx`. Crossed ⊂: `\not\subset`.
