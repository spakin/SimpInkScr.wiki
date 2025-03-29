Simple Inkscape Scripting provides a few features, described here, for querying and controlling Inkscape's graphical user interface (GUI).  Changes affect _only_ the GUI and are not considered by SVG viewers—although they are saved to the SVG file.

Guides
======

Inkscape lets users include guide lines in a document.  Guides facilitate precise alignment of objects by enabling points on objects to snap to guide lines.  Simple Inkscape Scripting provides the following features for adding, removing, and modifying guides:

**Variable**: `guides` (type `list`)

`guides` is a list of all guides in the document.  It is pre-populated with all guides present in the document at the time the invoking script was run.  Guides can be added to or removed from the document—or even altered in place—by assigning to `guides`.  Each element of `guides` is an object produced by the following function:

**Function**: `guide((x, y), angle, color, label)`

`guide` creates a new guide at position `(x, y)` and oriented `angle` degrees clockwise.  If the optional `color` argument is provided, the guide is colored with the corresponding color instead of with Inkscape's default guide color.  If the optional `label` argument is provided, the guide is labeled on-screen with that string.  Guides are not automatically added to the document; they must be added explicitly by appending them to the `guides` list.

*Example*:
```Python
g1 = guide((0, 0), 10)
g2 = guide((canvas.width, canvas.height), 10, color='#00ff00', label='Bottom')
guides.extend([g1, g2])
```
![guides](https://github.com/spakin/SimpInkScr/assets/650041/8deef802-c1f5-4253-b62d-6ff7368c8693)

The preceding example defines a guide `g1` that intersects the upper-right corner of the document and is oriented 10° clockwise.  It then defines a guide `g2` that intersects the lower-right corner of the document and is also oriented 10° clockwise.  While `g1` is drawn in the default color and with no label, `g2` specifies a pure-green color and a label of "Bottom".  The final line of the example adds both `g1` and `g2` to the list of guides appearing in the document.

Once a guide is created (including those already appearing in the `guides` list), it can be read and modified using the following properties:

**Property**: `position` (type `tuple`)

`position` is an (*x*, *y*) tuple representing an arbitrary point on the guide line.

**Property**: `angle` (type `float`)

`angle` is the clockwise rotation in degrees of the guide line around its `position` coordinates.

**Property**: `color` (type `str`)

`color` is the guide line's color or `None` to indicate the default color.

**Property**: `label` (type `str`)

`label` is the guide line's textual label or `None` if no label was specified.


Window attributes
=================

**Variable**: `gui` (type `SimpleUserInterface`)

Inkscape-generated SVG files contain a `<sodipodi:namedview>` element that stores a variety of attributes related to the GUI window's color scheme and positioning.  A Simple Inkscape Scripting script can access these attributes through the `gui` object, which provides a convenient `dict`-like interface.

While all attributes can be read, not all modifications to attribute values are honored by Inkscape.  Furthermore, at least at the time of this writing, attempts to delete attributes are silently ignored.

*Example*:
```Python
for key, val in gui.items():
    print(f'{key}: {val}')
```
which outputs key-value pairs similar to these:
```
inkscape:deskcolor: #d1d1d1
inkscape:pagecheckerboard: 0
inkscape:showpageshadow: 2
inkscape:document-rotation: 0
inkscape:window-maximized: 1
inkscape:window-y: 0
inkscape:window-x: 0
inkscape:window-height: 1029
inkscape:window-width: 1920
showgrid: False
inkscape:current-layer: layer1
inkscape:document-units: px
inkscape:cy: 384
inkscape:cx: 512
inkscape:zoom: 1
inkscape:pageshadow: 2
inkscape:pageopacity: 0.0
borderopacity: 1.0
bordercolor: #666666
pagecolor: #ffffff
id: base
```

*Example*:
```Python
gui['inkscape:pagecheckerboard'] = 1
gui['inkscape:deskcolor'] = '#ffd0d0'
gui['pagecolor'] = 'yellow'
gui['bordercolor'] = 'green'
```
![Image](https://github.com/user-attachments/assets/efac72a6-0bf9-43fb-b1dc-927a147a8fff)
