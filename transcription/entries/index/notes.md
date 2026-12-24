# Notes: Index (printed pp. 408-410, PDF 424-426)

## What was done
- Pass 1: read the three page images with the OCR beside them; manifest in `manifest.md`.
- Pass 2: transcribed every line of the index into `source/entries/index.ptx`, reading each
  column on a 300-dpi zoom (PDF 424: four zooms; PDF 425: six; PDF 426: two) and the one
  bit of dense type at 600 dpi (PDF 425, "symbols δ_ij 23"). Page comments for pp. 408, 409, 410.
- Pass 3: `./scan validate`: clean, every reference has its target.

## Markup (for the reviewer to check)
- The root keeps `xml:id="book-index"` from the placeholder. No other `xml:id`s were added.
- The index is one `p` holding a `ul marker=""` (no bullets). Each headword is an `li`;
  subentries are nested `ul marker=""`, and second-level subentries are nested again. The
  printed em dashes ("—", "— —") are kept as `<mdash/>` text at the start of each subentry,
  so every printed mark is present; the nesting gives the indentation. This shows a dash
  and an indent both, as the page does.
- Column order: left column, then right column, page by page; a comment marks each column.
- **Page numbers are not linked.** Every locator is a printed page of the book
  (PDF = page + 16). Rule 4's page references would make several hundred `XREF` comments
  into other entries that are not mine to give ids; I kept them as plain printed numbers with
  one comment at the head of the file saying what they are. A reviewer may prefer otherwise.
- Real PreTeXt indexing (`idx` + `index-list`) was not used: it would generate an index from
  markup in the chapters rather than transcribe this one.

## Readings
- PDF 424 right, PDF 425 left: the columns open with "chain singular 74" and "cycle relative 17",
  the headword repeated in full where a column continues a run of subentries. Kept as printed,
  as top-level items.
- PDF 425 left: "— Kronecker, see Kronecker in-" with "[dex" turned over to the next line,
  flush right with a bracket (a printer's turnover). Transcribed "Kronecker, see Kronecker
  index", with a comment. "see" is roman on the page, not italic.
- PDF 425 left: "indicatrix 49, 55" is lower case on the page (the OCR read "Indicatrix").
- Mathematics: `<m>j</m>-th dual` (PDF 424), `<m>\delta_{ij}</m>` (PDF 425; the old-style
  italic δ, subscript ij), `<m>K</m>- 91` under Neighborhood (PDF 425, italic K followed by a
  hyphen and a space, as printed).
- The weight of the type varies (many lines look bold, some lighter); this is the print and
  the scan, not markup, and is not kept.

## Faint marks (kept at their sensible reading, comment in the file)
- PDF 424 right: a speck after "complement" before "1": not a comma.
- PDF 425 right: a speck above the 2 of "23" ("symbols δ_ij 23"): not an accent.
- PDF 426 right: a speck before "253" ("— degree of 253"): no mark of the text.

## Looks wrong in the original
Nothing confirmed. (OCR errors not taken over: "reguiar", "Neighborhvod", "di;", "2?5",
".253", "celly".)

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- An index is transcribed as nested `ul marker=""` lists, with the printed subentry dashes kept
  as `<mdash/>` text and the locators (printed page numbers) as plain text.
