# ch7-figure-10 (Fig. 62)

Figure measured in 300-dpi units (1092 x 546). Axes are from the long dark rows and
columns: x-axis y ≈ 250.5–253.7 (slightly tilted as printed), y-axis x ≈ 558. The thick oval
(about 5 units wide) I traced as a closed spline from `sample` runs, taking the middle of
each run. The dotted boundaries are traced the same way: an upper chord at y ≈ 263 running
to a dotted vertical at x = 978, and a lower chord at y ≈ 241 from x = 97. The left and right
ordinates are at x ≈ 85.3 and 990, and the two shaded slivers are hatched inside them.

Corrections after review:
- Left end of the oval: `sample --rows` puts its middle line farthest left at about
  (88.3, 121), with a vertical tangent; the left ordinate (x ≈ 85.3) touches its outer edge.
  The spline no longer passes through the ordinate's end L2, where it had doubled back. I
  put new knots at (90.5,110), (88.3,121), (90,133), (93,145) and (94,100), and moved one
  bottom-right knot (620,134.8 → 620,133.5) to take out a slight kink.
- The dotted-region and shaded-region groups are now real `<group at="dotted">` and
  `<group at="shaded">` in the drawing.
- The annotations now say that each dotted region runs out past the oval at one end and
  takes in most of one shaded sliver. The upper one does this through the dotted vertical
  at x = 978, and the lower one through the dotted vertical at x = 97. That is why the text
  adds the dotted areas and then subtracts the shaded ones.

Not settled: the hatching's spacing and angle are approximate (I drew it with `repeat`
rather than tracing each stroke). Where the dotted verticals meet the oval, the scan is
blotchy, so those meeting points are only to within a couple of units.
