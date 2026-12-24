# Notes: Preface (printed pp. iii–vi, PDF 9–12)

## What was done
- Pass 1: looked at all four page images with the OCR text beside them and wrote `manifest.md`.
- Pass 2: wrote `source/entries/preface.ptx`. The prose comes from the OCR, checked line by line against the page images, with zooms of the doubtful words. I put a page comment where each printed page begins: iii (PDF 9), iv (PDF 10), v (PDF 11), vi (PDF 12).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## OCR errors corrected (the page is right)
- PDF 10: "vicw" → "view". Zoomed: the page prints "view".
- PDF 10: "Encyklopädie". The OCR's line break mangled it. Zoomed: the page has "En-" / "cyklopädie".
- PDF 11: "nanifolds" → "manifolds"; "Kerékjart6" → "Kerékjártó" (both accents checked at 600 dpi); "rdle" → "rôle"; "relative”?" → "relative" in quotation marks.

## Kept as printed
- PDF 10: "Howewer". Zoomed at 600 dpi: a real misprint, with a comment in the source.
- PDF 10: "practise". This is the spelling of the time, not a misprint.

## Faint marks, not transcribed
- PDF 9: the dot after the second "Poincaré" in the margin, and the dot right of "PREFACE". Specks.
- PDF 12: specks in the margins.
- Library marks on PDF 9 (pencilled call number, stamp, accession number): not the book's, noted in a source comment.

## Line-end hyphens joined
Lec-tures, con-cerned, con-tinuous (twice), uni-fication, con-siderably, appli-cations, inter-sections, awk-ward, com-binatorial (twice), combi-natorial, En-cyklopädie, how-ever. Hyphens printed mid-line are kept: Veblen-Weyl, Dehn-Heegaard, so-called, one-circuit. "two dimensional" is printed with no hyphen and kept that way. "1927–1930" is an `ndash`.

## Judgments for the reviewer
- The roman journal names "Transactions of the American Mathematical Society" and "Annals of Mathematics" (PDF 10) are `pubtitle`, following the reviewers' rule. The italic "Cambridge Colloquium Lectures: Analysis Situs" (PDF 9) is `pubtitle` as well.
- "Encyklopädie article" (PDF 10–11) is printed in roman and is part of the sentence, so it is left plain, not `pubtitle`.
- Cross-references: "seventh chapter" (PDF 11) → `ch7`; "bibliography" (PDF 11) → `bibliography`; "Ch. VII § 4" (PDF 12) → `ch7-sec-4`. The printed words are the link text each time. "the first two chapters" and "the first three chapters" are left as prose.
- The author's references in the prose ("(van Kampen)", "Alexandroff", ...) carry no bracketed numbers here, so they are not linked.
- The signature "Princeton, N. J." / "April 1930." (PDF 12) is two plain paragraphs. The small capitals of "Princeton" are typography and are written in ordinary case. The preface has no byline, as a source comment says.
- Displays: none on any of the four pages, and none in the file.

## Renumbered divisions
- None.

## Conventions to add
- None.
