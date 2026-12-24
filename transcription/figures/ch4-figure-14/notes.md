# ch4-figure-14 (Fig. 14, p. 170)

- Measured with `sample 25` (columns) and `sample 3 --rows`. The region's boundary is a closed
  spline, about 6 units thick, through about 60 knots. The arc A–B is one spline, about 5.5
  thick, traced from A (46,40) to B (419,18). It crosses itself once, at about (437,73), below
  the region, where the last leg runs down to B over the lower swing.
- There are 21 hatching lines about 18.5 units apart, each running from boundary to boundary.
  Each line has its own end heights, because some tilt by a unit or two. There is a gap for the
  label 𝔑 at y≈301 and y≈320 (from x≈200 to x≈264), and the lines at y≈396 and y≈414 break at
  the dent in the top.
- After the first review, I trimmed every hatching line so that it ends at the boundary's
  centre line or just inside it. To find where that is, I used `sample 1 --rows` on the rows just
  above and below each hatching line, where the boundary's run is not merged with the hatching.
  I took the boundary's centre at each line's height and set the end about 2 units inside it.
  For the bottom line (y=134.5) that gives x 190 to 444. The reviewer read the scan's line as
  ending near 433 on the right, but there the line merges with the boundary and the arc crossing
  at (438,132), so I could not separate the two.
- There are six dots where the arc crosses the boundary: (110,177), (356,116), (438,132),
  (603,245), (461,458), (360,438). That is three entries and three exits, as the text says.
  There is no dot at the arc's own crossing, and none appears in the scan.
- The scan's arrowheads are tiny barbs on the arc at (81,118), (277,204), (400,256),
  (603,138) and (403,490). I drew them as short segments with `arrows="1"`, pointing from A
  towards B. Their direction comes from the order of the path, because the barbs are too small
  to read a direction from. After the review I made them smaller (thickness 3, `arrow-width`
  3.5), so each head is about 10 units across, a little wider than the arc's stroke, like the
  printed blobs. Any smaller and they disappear under the arc.
- Labels: italic A and B, and a Fraktur R (the text has `\mathfrak{R}`). The printed letters are
  larger and bolder than the type of the redraw.
- Left out: a speck at (562,510) in the upper right, which is dirt and not part of the drawing.
