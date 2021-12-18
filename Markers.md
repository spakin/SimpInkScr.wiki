Markers decorate the ends and interior points of strokes.  Think of arrowheads as an example.  A Simple Inkscape Scripting object can be converted to a marker using the following function:

**Function**: `marker(obj, (x, y), orient, marker_units, view_box)`

`obj` is the only required argument and represents the shape object, produced by any of the functions described in [[Shape construction]], to convert to a marker.  It should be drawn assuming it will be attached to a horizontal line of unit thickness and pointing from left to right.  The marker's reference point—the coordinates at which it connects to the line—are given as an `(x, y)` tuple.  `orient` controls the orientation of the marker with respect to the line or curve to which it is attached.  If `orient` is `auto` (the default), the marker rotates with its line or curve.  If `orient` is `auto-start-reverse`, then it behaves just like `auto` when the marker is placed at the end or middle of a line or curve but 180° rotated from that when the marker is placed at the beginning of a line or curve.  `orient="auto-start-reverse"` can be used, for example, to define double-ended arrows with a single marker ("🡘" with `auto-start-reverse` versus "↣" with `auto`).

The remaining options control the coordinate system used for the marker.  If `marker_units` is `strokeWidth` (the default), then the marker is drawn in terms of units of the line or curve's stroke width.  If a user changes the stroke width in the Inkscape GUI, the marker size changes accordingly.  In contrast, if `marker_units` is `userSpaceOnUse`, the marker is drawn in terms of absolute units, independent of the line or curve's stroke width.  The view box, defined with the `view_box` parameter, is rarely needed but can be used to control the marker's scaling.  It is expressed as a tuple of tuples `((x0, y0), (x1, y1))` that defines a rectangle to scale to unit size.  `view_box` can also be the string `auto` to instruct Simple Inkscape Scripting to set the view box to the marker shape's bounding box.

`marker` also accepts *key*=*value* style parameters as described in [[Common arguments#Styles]].

*Example*:
```Python
arrowhead = path([Move(0, 0),
                  Line(4, 2),
                  Line(0, 4),
                  Curve(0, 4, 1, 3, 1, 2),
                  Curve(1, 1, 0, 0, 0, 0),
                  ZoneClose()],
                 fill=None, stroke=None)

orange_arrowhead = marker(arrowhead, (1, 2), fill='orange')
line((20, 20), (120, 20), stroke='orange', stroke_width=4, stroke_linecap='round', marker_end=orange_arrowhead)

blue_arrowhead = marker(arrowhead, (1, 2), fill='blue')
line((120, 40), (20, 40), stroke='blue', stroke_width=4, stroke_linecap='round', marker_end=blue_arrowhead)
```

The preceding example first defines a right-facing arrowhead shape with its upper-left corner at (0, 0), its point at (4, 2), its lower-left corner at (0, 4), and the center of its bowl at (1, 2).  It is drawn with the "best practice" of setting its fill and stroke colors to `None` to enable multiple markers of different colors to reuse the same basic shape.  (In SVG,

The second stanza constructs a marker from the arrowhead shape, colors it orange, and indicates that a line or curve should connect to the arrowhead at (1, 2), the center of its bowl.  It then draws an orange line using that marker as its end marker.

The third stanza constructs a second marker from the same arrowhead shape but colors it blue and draws a right-to-left blue line using that marker as its end marker.
