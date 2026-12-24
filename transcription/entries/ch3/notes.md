# Notes: Chapter III, Manifolds and their duality theorems (printed pp. 115–160, PDF 131–176)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`,
  `survey.yml`, and the Chapter I/II entries and notes as models.
- Pass 1: structure from the OCR text (`./scan pagetext 131 177`); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch3.ptx` a few pages at a time. Prose from the OCR, checked
  against each page image; every formula, italic phrase and doubtful glyph read from 300-dpi
  zooms, 600 dpi where needed (`zoom/`). A page comment `<!-- page N (PDF M) -->` at the start of
  each of the 46 pages (inside the word where the page turns mid-word: "com|posed" PDF 164,
  "sub|chain" PDF 170).
- Figure: one crop with `./scan crop` (`assets/ch3-figure-13`, PDF and SVG), checked by reading
  the cropped PDF.
- Pass 3: `./scan validate` is clean and every reference has its target.
- No macros added to `main.ptx`.

## Counts

4 sections, 53 articles (subsections), 62 `md` displays (checked page by page against the scan:
PDF 141: 1, 142: 1, 147: 1, 153: 3, 154: 1, 155: 7, 157: 1, 158: 2, 159: 4, 160: 4, 161: 1,
162: 3, 163: 1, 164: 2, 165: 2, 166: 6, 167: 4, 168: 6, 169: 1, 170: 2, 171: 3, 172: 1, 173: 2,
174: 3), 35 printed equation labels (34 auto-numbered (1)–(34), (17') hand-tagged) plus the
hand labels I., II. of No. 45; 1 table, 1 figure, 0 footnotes; 4 definitions, 18 theorems,
3 corollaries, 8 propositions, 7 remarks, 2 examples, 4 titled `paragraphs`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Chapter III | Chapter 4 (the Introduction is chapter 1 of the main matter) | ch3 |
| § 1 … § 4 (Ch. III) | Section 4.1 … 4.4 | ch3-sec-1 … ch3-sec-4 |
| No. 1 … No. 53 (Ch. III) | Subsections 4.s.k (numbered within their section, e.g. No. 5 = 4.2.1) | ch3-art-1 … ch3-art-53 |

Other entries citing "Ch. III, No. n" should point to `ch3-art-n`, "Ch. III § s" to
`ch3-sec-s`, "Ch. III (k)" to `ch3-eq-k` ((17') is `ch3-eq-17-prime`), Fig. 13 to `ch3-fig-13`.
Named results others may cite: Duality theorem for an absolute M_n `ch3-thm-duality-absolute`,
Fundamental duality theorem `ch3-thm-fundamental-duality`, No. 35 Corollary `ch3-cor-35`,
van Kampen's theorem (No. 46) `ch3-thm-46`, definitions of No. 5 `ch3-def-5-1` … `-4`.

## Conventions to add

- Φ and Ψ (bold italic capitals: the boundary of the neighbourhood N, and St − N) are `\Phi`,
  `\Psi`; Γ (cycles) is `\Gamma`.
- Fraktur 𝔈 (closed semi-regular dual, PDF 144), 𝔉 and 𝔎 (No. 30, PDF 157), 𝔐, 𝔐⁰ (No. 36,
  PDF 162) are `\mathfrak{E}`, `\mathfrak{F}`, `\mathfrak{K}`, `\mathfrak{M}`.
- ⊃ (reversed ⊂) is `\supset`; ⊃ with a vertical stroke ("D ⊅ Q", "boundary ⊅ Q", PDF 173,
  175) is `\not\supset`, after Ch. II's `\not\subset`.
- Two alternatives set one above the other in braces inside a sentence (No. 8 I, No. 14 Th. I
  and II): `\left\{\begin{array}{l}\text{…}\\ \text{…}\end{array}\right\}` (`\right.` where the
  print has only the left brace).
- Upright words inside formulas ("trace D", "Char M") are `\mathit{trace}`, `\mathit{Char}`.
- Bold block letters of a schematic matrix (a, b, c, a′, b′, c′, PDF 163–164) follow the
  bold-matrix rule (`\boldsymbol`), the bold zero block `\mathbf{0}`.
- Labels "I.", "II." printed at the left of two displayed relations (No. 45) are `\tag{I}`,
  `\tag{II}` on two separate displays; references to them are xrefs with the printed numeral.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 136: "(c) ist equivalent to" ("ist" for "is"). Comment in source.
- PDF 141: "Let K_{n−p−1} be that sum" — the sum is of (n−q−1)-simplexes; subscript p as printed.
- PDF 144: "the mutually incident cells E_p, E_q ⋯, E_s" (no comma after E_q).
- PDF 154: "β_o = β_n β_{n−o}" — the subscripts are an italic letter o, not the digit 0
  (600-dpi zoom). Kept as `\beta_o`, `\beta_{n-o}`, with a comment.
- PDF 155: (4) "θ_i^p(M) = θ_i^{n−p−1}(M)" (no star on the second θ, as printed).
- PDF 157: "If follows as in Ch. II, § 4" ("If" for "It"). Comment in source.
- PDF 157: "the reasoning of No. 29" (the matrix argument is in No. 28); the xref goes to No. 29
  as printed.
- PDF 162: "Σ λ_i Γ_p^i ∼ on Ā to an absolute cycle on Ā − A" (no 0 after ∼); "every point of A
  is ∼ 0 mod 𝔐 on A" (𝔐, not 𝔐⁰).
- PDF 166: "the Γ_p^3's", "the Γ_p^1's" (no i in the superscript, unlike Γ_p^{3i} just before).
- PDF 171: (a) "Since B is an absolute M_{2n+1}" (B is an (n−1)-manifold with n even).
- PDF 142: "Lk is either unchanged, or if it is, the new Lk …" (as printed).

## Faint or broken marks (kept at their sensible reading, not raised as questions)

- PDF 133: a short rule under "the complex K" is a printing artifact (comment in source).
- PDF 135: a stray rule over "solely" repeats the overline of K − L below; a speck over the minus
  of the first "K − L" is dirt.
- PDF 142: the first A of "(A′, Lk) + (A″, Lk)" is set upright; written as the italic A′ of the
  text (comment in source).
- PDF 147: the bar over the left-hand E of "Ē*_{n−p} = E*_{n−p} + K*_{n−p−1}" is broken but
  visible at 600 dpi; written `\overline{E}^*_{n-p}` (comment in source).
- PDF 148: "Since E*_{n p}": the minus in the subscript is too faint to see; read n − p.
- PDF 154: the plus signs in the subscript of row 4 and the exponent of row 5 of the table are
  broken; read p + 1 (row 2 and the text after the table print (−1)^{p+1}).
- PDF 164: a speck after the first ϱ_p is dirt.
- PDF 172, 173: short rules over "from", under "of K − L" and "n-cells" repeat neighbouring
  overlines; not transcribed.
- PDF 173: "r ≧ 1" — the second sign has a single faint bar; written `\geq`. "enough" — the o is
  damaged and looks like a q (comment in source).
- PDF 174–175: the bars over St are faint and broken in several places; written as closures
  where a bar is visible (`\overline{St}`), plain St where none is (e.g. "R_n(St; Φ)", "cycles of
  St mod Φ" on PDF 174).

## Judgments for the reviewer

1. Equation numbering (book rule): (1)–(34) are auto-numbered and run in step with the printed
   labels (4.1 … 4.34); (17') is `\tag{17'}` on a display of its own (it shares a display with
   (17) in print). (13), two lines joined by braces with one label, is one numbered display
   with `aligned` and a right brace only (the print has braces on both sides; comment). (5)/(6),
   (7)/(8), (9)/(10), (11)/(12), (23)/(24), (31)/(32) are numbered `mrow`s of one display.
2. Statement blocks: Definitions I–IV of No. 5 are `definition`s titled with the numeral
   (conditions (a), (b), (c) as paragraphs inside them; (b′), (c′) as paragraphs after). The
   italic properties I–VII of No. 8 are `proposition`s titled I–VII (Ch. II convention). The
   italic sentence of No. 12 ("If M_n is orientable and its boundary L is regular …"), set as a
   paragraph of its own, is an untitled `proposition`. "Theorem II. Invariance under the inverse
   of subdivision (cell annexion): …" keeps the italic name as the first words of the statement;
   the title is the bare numeral.
3. Italic statements run into paragraphs kept as `em` (not blocks): No. 1, No. 3 (closure of the
   transverse complex), No. 4 (two), No. 5 (mod 2), No. 13, No. 16 (a)–(d), No. 17, No. 20,
   No. 22, No. 25, No. 29, No. 31, No. 32, No. 34 (I and the "Formula (17), mod 2" sentence),
   No. 37, No. 38 (b), (c), No. 40 (the separation statement — candidate for a theorem block,
   since the next paragraph calls it "the statement"), No. 41, No. 42, No. 47, No. 48, No. 49,
   No. 50 (a), (b), No. 51, No. 53.
4. "Theorem I", "Theorem II", "Corollary" are numbered afresh in Nos. 14/15, 35, 44, 45; ids
   carry the article (`ch3-thm-14-1`, `ch3-thm-35-2`, …). References "Th. I/II" are xrefs to the
   block of the same article; "Th. III" in No. 47 ("No. 15, Th. III") to `ch3-thm-15-3`;
   "No. 8, I" to `ch3-prop-8-1`; "II of No. 5" to Definition II; "No. 14, Th. II" to
   `ch3-thm-14-2`; "the theorem of No. 9" to `ch3-thm-subdivision`.
5. The "(a) … (b) … (c)" groups (intro, No. 16, No. 38, No. 45, No. 53) and "I. … II. … III."
   of No. 34 (roman, not italic) are paragraphs, as in Ch. II.
6. Run-in italic headings "An alternative definition of manifolds." (No. 15), "Application."
   (No. 34), "Calculation of r_p(K − L)." and "Calculation of r_{n−p}(K − L)." (No. 37) are
   titled `paragraphs`. No. 34 III's italic "Alexander's duality relation." stays `em` inside
   its paragraph.
7. The table of indicatrices (PDF 154) is a bare `tabular` (no caption in print). The schematic
   incidence matrices (PDF 163, 164) are `array`s with `||` outer rules and solid inner rules;
   the original's inner rules are dotted (comment in source).
8. PDF 173: "if \overline{St − N} = Ψ" — the overline is one rule over the whole difference.
9. No. 34 I (PDF 158): in "(L a subcomplex of K, K − L a manifold)" the words "of K," are roman
   in print; the italic is marked only on the other words.
10. Fig. 13 placed after the paragraph (c) of No. 16, where it stands in print; empty caption
    (print has "Fig. 13." only); PreTeXt numbers it 4.1. The reference "Fig. 13 illustrates" is
    an xref with the printed text.
11. Citations: "[2, 3, 4]" etc. split into one xref per number, brackets in the link text, as in
    Ch. II. "Veblen-Alexander [22]" → Alexander 22 (the paper "with Veblen").
12. References to other entries: Ch. I, Nos. 27, 28, 35, 41, 58, 61 and Ch. II, Nos. 21, 26, 32,
    37, 47, 48, 49, 50 and Ch. II §§ 4, 5 are xrefs into the transcribed chapters. Chapter VII,
    Ch. VII § 3, Ch. VII §§ 3, 4, Ch. IV, Ch. IV § 5, Ch. IV § 6 are printed text with XREF
    comments (entries ch4, ch7 not yet transcribed). No page references in the chapter.
13. Line-end hyphens joined: generali-zations, com-plexes, Poin-caré-chain (kept hyphenated as
    "Poincaré-chain", printed so mid-line on PDF 152), homeo-morphism, trans-verse, sub-complex,
    sub-division, in-dependent, combina-torial, etc.; "semi-regular", "non-orientable",
    "zero-modulus", "Euler-Poincaré", "Urysohn-Menger" kept hyphenated as printed mid-line.
14. "a priori", "ad libitum", "vice versa" are italic in print: `em`.
15. "loc. cit." (PDF 158) is roman in print; kept plain.

## Unreadable

Nothing.
