The document's width and height are provided in pre-defined variables:

**Variable**: `width` (type `float`)

**Variable**: `height` (type `float`)

`print` is redefined to invoke `inkex.utils.debug`, which presents its output within a dialog box after the script completes.  It does not accept any optional arguments (e.g., `sep` and `end`) but otherwise mimics Python's `print` function.

**Function**: `print(s, …)`

Because they are likely to be used quite frequently for drawing repetitive objects, Simple Inkscape Scripting imports Python's [`math`](https://docs.python.org/3/library/math.html) and [`random`](https://docs.python.org/3/library/random.html) packages and `inkex`'s [`paths`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.paths.html) package and [`transforms.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html) object into the program's namespace with
```Python
from math import *
from random import *
from inkex.paths import *
from inkex.transforms import Transform
```
Hence, programs can invoke functions such as `cos(rad)` and `uniform(a, b)`, constants such as `pi`, and path-element constructors such as `Move` and `Line` without having to import any packages or prefix those names with their package name.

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
