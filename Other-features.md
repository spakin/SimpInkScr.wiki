This page presents a set of miscellaneous Simple Inkscape Scripting features that don't fit into any of the other sections of the documentation.

Document dimensions
===================

The document's width and height are provided in pre-defined variables:

**Variable**: `width` (type `float`)

**Variable**: `height` (type `float`)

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
