# Notes: Bibliography (printed pp. 393-407, PDF 409-423)

## What was done
- Read the OCR (`./scan pagetext 409 423`) and checked every entry against zooms of each
  page in two halves (about 286 dpi), with 600-dpi zooms where a letter or digit was in doubt.
- Wrote `source/entries/bibliography.ptx`: the appendix keeps its id and title; each author
  is a `p` (`xml:id="bibliography-AUTHOR"`) with the name as printed, followed by an `ol` whose
  items are the numbered works (`xml:id="bibliography-AUTHOR-N"`). Page comments
  `<!-- page N (PDF M) -->` at each printed page; where a page begins inside an entry
  (Brouwer 2, PDF 412) the comment is inside the item.
- The "(See X n.)" cross-references are `xref`s with `text="custom"` to the item named.
- `./scan validate`: clean, every reference has its target.

## For other entries (citations)
The text cites "Author [n]"; the target is `bibliography-AUTHOR-N`, e.g. Fréchet [1] →
`bibliography-frechet-1`, Chittenden [1, 2] → `bibliography-chittenden-1 bibliography-chittenden-2`,
Hausdorff [1] → `bibliography-hausdorff-1`, Alexandroff [10] → `bibliography-alexandroff-10`.
Author keys drop particles and accents: van Danzig `danzig`, v. Dyck `dyck`, van Kampen
`kampen`, v. Kerékjártó `kerekjarto`, Nagy `nagy`, van der Waerden `waerden`, Carathéodory
`caratheodory`, Fréchet `frechet`, König `konig`, Künneth `kunneth`, Löbell `lobell`,
Lüroth `luroth`, Poincaré `poincare`, Radó `rado`. The introduction's `<!-- XREF: Bibliography, ... -->`
comments can now become real `xref`s.

## Renumbered divisions
None.

## Conventions to add
- Bibliography structure: author paragraph + `ol`, ids `bibliography-AUTHOR-N` (above).
- Journal and book titles in the bibliography are `<pubtitle>` (the original prints all in
  roman); article titles are plain text. Page and year ranges use `<ndash/>`.
- The bold volume numbers of the original are typography and are not kept.
- Line-end hyphens joined (topolo-gique, Mannig-faltigkeiten, transform-ations, Primenden-theorie,
  Unga-rischen, ein-seitigen, ca-ratteristiche, Amster-dam, Theo-rems, appli-cation, Cal-culus,
  Fix-punktsatzes, Flächen-abbildungen, ...).

## Unreadable / supplied (PDF 417)
A library stamp "DEPARTMENT OF MATHEMATICS" runs diagonally across the Künneth entries.
- Künneth 1: "Untersuch…g" — "Untersuchung" supplied (forced by the visible letters).
  Pages "213-?20": the first digit of the end page is under the stamp; **"220" supplied**,
  marked UNREADABLE. Reviewer: please check against another copy if possible.
- Künneth 2: "Fundamentalgru…einer" → "Fundamentalgruppe einer"; the sign between "54" and
  "55" is covered, an en dash supplied (UNREADABLE comment).
- Künneth 3, 4: single letters covered in "Produktmannigfaltigkeit(en)", forced by the word.

## Looks wrong in the original (kept as printed)
- Smith 1 (PDF 421): "(See Birkhoff 5.)" — the joint paper with Smith is Birkhoff 6. The
  xref goes to Birkhoff 5, as printed.
- Urysohn 4 (PDF 422): "(See Alexandroff 11.)" — the joint memoir is Alexandroff 12. The
  xref goes to Alexandroff 11, as printed.
- Hurewicz 2 (PDF 415): "Annals of Math. 21 (2) (1930)" (order and volume as printed).
- Brouwer 12 (PDF 412): pages 37-54, and Brouwer 11 55-56 — as printed.
- Tietze 8 III (PDF 422) repeats the reference of Tietze 7, "33 (1923), 15-17" — as printed.
- Tietze 3 (PDF 422): "réprésentations" — as printed.
- Kneser 2 (PDF 416): "Mat. Ann." — as printed.
- "van Danzig" (PDF 413), "Kronekerschen" (Landsberg, PDF 417), "Gauthiers-Villars"
  (passim), "indépendentes" (Picard), "Sui fundamenti" (Severi 4), "Dimensionsbegriff"
  (Brouwer 30), "Schaarbegriffs" — as printed.
- Nielsen 2 (PDF 420): no full stop after "Flächen" — as printed.
- A full stop where the pattern has a comma before the pages (all clearly printed dots):
  Alexander 20 (PDF 410), Alexandroff 5 (410), Baer 2 (411), Birkhoff 1 (411),
  Brouwer 2 "13 (1911)." (411), Brouwer 26 (412), van Danzig 1 (413), Dehn 2 (413),
  Knaster 1 (416), Lefschetz 14, 18 (418), Newman 4 (420), Osgood 1 "Leipzig." (420).
  Kept as printed; most are at a line end, where a comma's tail may have been lost.
- No comma before the pages in Lusternik 1 (418), Schnirelmann 1 (421), Vietoris 5 (423),
  "(1930) 125-130" etc. — as printed.

## OCR errors corrected from the image (not misprints)
Antoine 2 284-285 (OCR 288); Brouwer 15 113-122 (OCR 118; 600-dpi zoom); van Kampen 1
899-905 (OCR 908); Löbell 1 114-125 (OCR 128); Poincaré 1 "(3) 8 (1882)" (OCR "(8) 8");
Schoenflies 2 "des Herrn" (OCR "Herr"); Veblen 2 "n-space" (OCR m); Kerékjártó 10
"Vorlesungen"; Hopf 9 "Nachr." (the c is damaged and looks like t; comment in the file);
Lefschetz 8 ends "1-29." (OCR dropped the stop); all Ü/ü/ä/ö restored from the image.

## Judgments for the reviewer
- Structure: `p` + `ol` rather than `references`/`biblio`, to keep the printed per-author
  numbers that the text cites.
- `<pubtitle>` choices for book entries and series: Birkhoff 4 (book and the Colloquium
  series), Veblen 5 (book and "The Cambridge Colloquium"), Lefschetz 16 (book and
  "Mémorial des Sc. Math."), Kerékjártó 10 ("Vorlesungen über Topologie. I. Flächentopologie"
  as one title), Heegaard 1 (the Danish dissertation title), Kronecker 1 ("Werke").
- Lwowski 1 (PDF 419): "Matematičeski" is printed with a bar under the first "e" and a bar
  over the "c"; transcribed with combining characters "Mate̱matic̄eski". Check that the PDF
  build shows both marks; else fall back to "Matematic̄eski" and record.
- "III 1¹ AB 3" (Dehn 5, PDF 414) and "III 1¹, AB 5a" (Steinitz 1, PDF 422): the superscript
  1 is written `<m>1^1</m>`.
- Reader's pencil marks beside Alexander 20 and 23 (PDF 410) and specks are not transcribed.
- "Phragmén - Brouwer" (PDF 410) and "two - dimensional" are set with spaced hyphens;
  written as ordinary hyphens.
