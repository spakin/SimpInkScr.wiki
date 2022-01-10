This page presents a set of miscellaneous Simple Inkscape Scripting features that don't fit into any of the other sections of the documentation.

Document dimensions
===================

The document's width and height are provided in pre-defined variables:

**Variable**: `width` (type `float`)

**Variable**: `height` (type `float`)

Unit conversions
================

SVG works in nominal "pixel" units.  Because it is sometimes more convenient to work in absolute units, Simple Inkscape Scripting predefines the following conversion constants:

| Unit   | Value    |
| :----- | -------: |
| `px`   |  1.00000 |
| `mm`   |  3.77953 |
| `cm`   | 37.79528 |
| `pt`   |  1.33333 |
| `inch` | 96.00000 |

(`inch` is used instead of `in` because `in` is a Python keyword.)

Using those constants, one can write `17*mm` to represent 17 millimeters or `3.5*inch` to represent 3½ inches.  The following example extensively uses constants to draw a metric ruler that spans the width of the page:

*Example*:
```Python
# Define various parameters for rendering a ruler.
ruler_ht = 2.5*cm
short_ht = 4*mm
tall_ht = 7*mm
margin = 5*mm
font_size = 10*pt
n_ticks = (width - 2*margin)/mm
n_ticks = int(n_ticks/10)*10 + 1

# Draw a ruler with labeled tick marks.
rect((0, 0), (width, ruler_ht), stroke_width=2, fill='#fff6d5')
for i in range(0, n_ticks):
    pos = i*mm + margin
    if i%5 == 0:
        line((pos, 0), (pos, tall_ht))
    else:
        line((pos, 0), (pos, short_ht))
    if i%10 == 0:
        text(str(i//10), (pos, tall_ht + font_size),
             font_family='DejaVu Sans, Calibri, sans-serif',
             font_height=font_size, text_anchor='middle')
```
![ruler](https://user-images.githubusercontent.com/650041/146691313-b34c4516-dfe2-4aeb-9d9d-6856eb0c141d.png)

GitHub may have resized the image shown above.  Run the code in Inkscape to view it at its unscaled size.  Right-clicking on the image and selecting *Open image in new tab* may also work.

Debug output
============

`print` is redefined to invoke `inkex.utils.debug`, which presents its output within a dialog box after the script completes.  It does not accept any optional arguments (e.g., `sep` and `end`) but otherwise mimics [Python's `print` function](https://docs.python.org/3/library/functions.html#print).

**Function**: `print(s, …)`

Preloaded Python packages
=========================

Because they are likely to be used quite frequently for drawing repetitive objects, Simple Inkscape Scripting imports Python's [`math`](https://docs.python.org/3/library/math.html) and [`random`](https://docs.python.org/3/library/random.html) packages and `inkex`'s [`paths`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.paths.html) package and [`transforms.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html) object into the program's namespace with
```Python
from math import *
from random import *
from inkex.paths import *
from inkex.transforms import Transform
```
Hence, programs can invoke functions such as `cos(rad)` and `uniform(a, b)`, constants such as `pi`, and path-element constructors such as `Move` and `Line` without having to import any packages or prefix those names with their package name.

Object bounding boxes
=====================

All of the shapes created by functions described in the [Shapes](#shapes) section support the following method:

**Method**: `bounding_box()`

This returns an [`inkex.transforms.BoundingBox`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.BoundingBox) object, which provides a number of useful properties, including `width`, `height`, `top`, `left`, `bottom`, `right`, `center_x`, and `center_y`, all with their expected interpretation.  Unfortunately, `bounding_box()` considers text to have a zero-sized bounding box.

*Example*:
```Python
pts = []
for i in range(100):
    pts.append((uniform(width/4, width*3/4), uniform(height/4, height*3/4)))
scribble = polyline(pts, stroke='#008000', stroke_width=2)
bb = scribble.bounding_box()
rect(bb.minimum, bb.maximum, stroke='#ff4040', stroke_width=4)
```
![bounding_box](https://user-images.githubusercontent.com/650041/146660134-41be913d-3cad-404d-b96c-e80f7e1e1d45.png)

The preceding code draws a random polyline with 100 segments in green.  It then computes the polyline's bounding box and renders it as a red rectangle.

Hyperlinks
==========

Shape objects created by the functions in [[Shape construction]] can be converted to hyperlinks, which will be active when the SVG file is viewed in a Web browser.  (They can also be viewed in Inkscape by right-clicking on an object and selecting *Link Properties…*.)  The following function wraps a hyperlink around one or more existing objects:

**Function**: `hyperlink(objs, href, title, target, mime_type)`

The first two arguments are required.  `objs` is either a single shape object or a list of shape objects.  `href` is the URL to which the hyperlink points.  The remaining arguments are optional.  `title` is a title for the hyperlink and is typically shown when the user mouses over the object.  Its use is highly recommended.  `target` indicates where the link target should open.  If it is `_self` (the default), the link will open in the current browsing context; if it is `_parent`, the target replaces the SVG file's parent context; if it is `_top`, the target replaces the entire contents of the current browser tab; if it is `_blank`, a new browser tab or window will be opened to show the link target; if it is any other string, it names an existing browsing context (tab, inline frame, object, etc.) to replace with the link target.  `mime_type` informs the Web browser of the [MIME media type](https://en.wikipedia.org/wiki/Media_type) that the link target is expected to return.

*Example*:
```Python
house = rect((32, 64), (96, 112), fill='#ff0000', stroke_width=2)
roof = polygon([(16, 64), (64, 16), (112, 64)], fill='#008000', stroke_width=2)
hyperlink([house, roof], 'https://www.pakin.org/', title='My home page')
```
[![hyperlink](https://user-images.githubusercontent.com/650041/146669090-7f31d293-e50d-4f52-b478-e89af761d9b6.png)](https://www.pakin.org/)

The preceding example creates a hyperlink that wraps a picture of a house.

Converting shapes to paths
==========================

The following method on all [[shape objects|Shape construction]] is the Simple Inkscape Scripting equivalent of Inkscape's *Path* → *Object to Path* menu option:

**Method**: `to_path(all_curves)`

`all_curves` is an optional Boolean that defaults to `False`.  When `True`, the generated path will comprise exclusively cubic Bézier curves as opposed to lines, arcs, and quadratic Bézier curves.  Move and closepath commands will still be present.

*Example*:
```Python
circle((100, 100), 25, stroke='brown', stroke_width=5)
```
![to-path](https://user-images.githubusercontent.com/650041/148496860-0195d0d9-c68a-4136-bbe1-5b922b87985c.png)

The above is an ordinary circle.  The generated SVG code represents it with a `<circle>`:
```SVG
<circle cx="100" cy="100" r="25" style="stroke:brown;fill:none;stroke-width:5" id="simp-ink-scr-747526-1" />
```
We can convert the circle to a path with the `to_path` method:

*Example*:
```Python
circle((100, 100), 25, stroke='brown', stroke_width=5).to_path()
```
![to-path](https://user-images.githubusercontent.com/650041/148496860-0195d0d9-c68a-4136-bbe1-5b922b87985c.png)

Now, the circle is represented with an SVG `<path>` instead of an SVG `<circle>`:
```SVG
<path d="M 100.0 75.0 a 25.0 25.0 0 1 0 25.0 25.0 a 25.0 25.0 0 0 0 -25.0 -25.0 z" style="stroke:brown;fill:none;stroke-width:5" id="simp-ink-scr-173264-2" />
```

Note the use of the `a` (relative-movement elliptical arc curve) path command in the preceding SVG.  Finally, we pass `to_path` its optional `all_curves` argument:

*Example*:
```Python
circle((100, 100), 25, stroke='brown', stroke_width=5).to_path(all_curves=True)
```
![to-path](https://user-images.githubusercontent.com/650041/148496860-0195d0d9-c68a-4136-bbe1-5b922b87985c.png)

This time, the generated SVG `<path>` comprises primarily `C` (cubic Bézier curve) path commands:
```SVG
<path d="M 100 75 C 89.8884 75 80.7725 81.0911 76.903 90.4329 C 73.0335 99.7748 75.1724 110.528 82.3223 117.678 C 89.4723 124.828 100.225 126.967 109.567 123.097 C 118.909 119.227 125 110.112 125 100 C 125 93.3696 122.366 87.0107 117.678 82.3223 C 112.989 77.6339 106.63 75 100 75 C 100 75 100 75 100 75" style="stroke:brown;fill:none;stroke-width:5" id="simp-ink-scr-150094-3" />
```

Unfortunately, at the time of this writing (Inkscape 1.1.1 and inkex 1.1.0), text objects cannot be converted to paths.  Attempts to do so will produce an `A path must contain at least one path element` error message.

Undoing prior operations
========================

The following features are unlikely to be of general use but are documented here just in case some user finds them handy.  (They are used internally by Simple Inkscape Scripting, which is why they exist.)

**Method**: `ungroup()` or `ungroup(obj)` or `ungroup([obj, …])`

This method on a [[group|Object collections#groups]] releases an object or a list of objects from the group and returns it/them to the document's top level.  The first form releases all objects from the group and is analogous to Inkscape's *Object* → *Ungroup* operation.  The second and third forms release a subset of objects from the group and are analogous to Inkscape's *Object* → *Pop Selected Objects out of Group* operation.  In any case in which the group is empty after an `ungroup` invocation, the group itself is deleted.

**Method**: `remove()`

Invoking `remove` on any [[shape object|Shape construction]] removes the object from the set of objects to be displayed in the document.
