# Notes: Introduction (printed pp. 1-6, PDF 17-22)

## What was done

- Pass 1: read the six pages with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/introduction.ptx`. Prose from the OCR checked line by line
  against the page images; every formula, and every italic phrase, read from 300-dpi zooms
  (zooms in `zoom/`). Page comments at the start of each printed page (pp. 4 and 6 begin
  mid-sentence; the comment goes between two words, and on p. 6 between two `em`s).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`. No figures.

## Counts

8 sections (articles 1-8), 4 axioms, 1 definition, 4 theorems, 1 corollary, 1 footnote,
1 display (PDF 21; it is the only display on the six pages). Cross-references inside the entry:
"No. 3" twice and "No. 6" once (to the articles), "Axiom I" three times and "Axiom III" once.

## Renumbered divisions

The Introduction's articles are printed "1." to "8." with no title. They are `section`s with
an empty `<title/>`, so PreTeXt numbers them with its chapter prefix (Introduction is the
first chapter of the main matter, so presumably 1.1 to 1.8):

| printed | PreTeXt | xml:id |
|---|---|---|
| No. 1 ... No. 8 (Introduction) | Section c.1 ... c.8 (c = the Introduction's chapter number) | introduction-art-1 ... introduction-art-8 |

References in the entry are `xref`s with `text="custom"` and the printed words ("No. 3").
Other entries that cite "Introduction, No. n" should point to `introduction-art-n`.
The axioms are `axiom` blocks titled with their bare numerals: `introduction-axiom-1` ...
`introduction-axiom-4` (Axioms I-IV, PDF 18, 20); Ch. I and later may cite them.

## Conventions to add

- ≧ (greater-or-equal with a double bar, PDF 21, property III) is `\geq`, matching the rule
  for ≦ = `\leq`.
- Curly rho ϱ (radius of a spheroid, PDF 21-22) is `\varrho`; Fraktur S for the spheroid
  𝔖(A; ϱ) is `\mathfrak{S}`.
- The dot of a transform T·x and of an intersection A·B, N·A is `\cdot`.
- Closure Ā is `\bar{A}` (also N̄^y, PDF 20).
- Numbered articles of a chapter with no sections (the Introduction) are `section`s with
  `<title/>`, ids `introduction-art-n`.
- Bibliography citations "Author [n]" are written as printed with
  `<!-- XREF: Bibliography, Author [n] -->` until the bibliography is transcribed.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 18: "F(A) ⊂ R − A" has an italic Latin R, where everywhere else the space is
  Fraktur ℜ. Kept as `R`, with a comment.
- PDF 18: "The closure Ā = A + all its limits points." ("limits points"). Kept.
- PDF 17, footnote: "the *sum* of A + B" (one might expect "of A and B"). Kept.

## Judgments for the reviewer

1. PDF 17, footnote: its three lines "in A or in B = A + B = the sum ..." are set on lines of
   their own in the original. A PreTeXt `fn` holds no display or list, so they run on inside
   the footnote with inline math, separated by their printed semicolons (comment in source).
2. PDF 18, 20: "Axiom I." ... "Axiom IV." (italic "Axiom", roman numeral) are `axiom`
   blocks with the bare numeral as title, per the standing rule for Roman-numbered blocks.
   PreTeXt sets their statements in its own style (the original's are upright).
3. PDF 19: "DEFINITION OF TOPOLOGY: *It is the study ...*" (small capitals, run-in after
   "We have now all the elements needed for a formal") is a `definition` titled
   "Definition of Topology"; the lead-in words stay a paragraph of their own. PreTeXt will
   print "Definition c.n (Definition of Topology)". The italics of the statement are not
   reproduced (enunciation style).
4. Italic statements with no heading made theorem blocks (standing rule): PDF 19 "The
   concepts introduced in No. 3 are topologically invariant:"; PDF 21 "The spheroids
   𝔖(x, ϱ) ... regular Hausdorff space."; PDF 22 "For a metric space separability is
   equivalent ... subset:"; PDF 22 Urysohn's theorem; PDF 22 the corollary after "As a rapid
   Corollary (Urysohn):" (a `corollary`). In each case the words that follow on the same
   printed line ("Thus when ...", "The verification is instantaneous. ...", "We have seen
   ...") are a paragraph after the block, not a `proof`, since no "Proof" is printed. The
   statements keep their final colons where printed.
5. PDF 21-22: the italic phrase "on a metric space the limit concept can be put in the same
   form as in the familiar ε, δ procedure of elementary analysis" is mid-sentence and stays
   `em` in the paragraph (split round the math), not a theorem.
6. PDF 21: properties I-IV of the distance are paragraphs beginning with the printed
   numeral, not blocks: they are interleaved with the derivations of III and IV, and the
   text refers to them by bare numeral ("in II", "account I").
7. PDF 17: specks before "spaces" (line 2 of art. 2) and before "the" ("endowed with .the")
   are dirt, not punctuation. PDF 21: a mark under "instantaneous" is dirt.
8. ε on PDF 22 written `\varepsilon` per the conventions.
9. "i. e." (PDF 21), "well known" (PDF 18), "metrisable", "imbedded", "point-set" kept as
   printed. Line-end hyphens joined: corre-spondence, neighbor-hood, inter-sections,
   trans-formation, homeo-morph, ag-gregate, in-troduced, Haus-dorff, sim-plexes,
   what-ever, suf-ficient, inde-finitely.

## Unreadable

Nothing.
