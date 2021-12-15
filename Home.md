Although any valid Python code can be entered into Simple Inkscape Scripting's *Python code* field or included in the file named by *Python file*, the intention is that such code largely will comprise calls to the object-creation functions described below.  A terser, [quick-reference guide](https://github.com/spakin/SimpInkScr/wiki/Quick-reference) is also available.

Shapes
======

All of the following functions return a Simple Inkscape Scripting object, which can be passed to the `connector` and `group` functions.

## Circles and ellipses

**Function**: `circle((cx, cy), radius)`

Draw a circle with center `(cx, cy)` and radius `radius`.  *Example*:
```Python
circle((width/2, height/2), 50)
```

**Function**: `ellipse((cx. cy), (rx, ry))`

Draw an ellipse with center `(cx, cy)` and radii `rx` and `ry`.  *Example*:
```Python
ellipse((width/2, height/2), (75, 50))
```

## Rectangles

**Function**: `rect((x1, y1), (x2, y2), round)`

Draw a rectangle from `(x1, y1)` to `(x2, y2)`.  If `round` is provided, produce a rounded rectangle.  `round` can be either a tuple, specifying separate *x* and *y* radii, or a number, specifying a single radius to use in both the *x* and *y* directions.  *Example*:
```Python
rect((width/2 - 50, height/2 - 30), (width/2 + 50, height/2 + 30))
```

## Lines

**Function:**: `line((x1, y1), (x2, y2))`

Draw a line from `(x1, y1)` to `(x2, y2)`.  *Example*:
```Python
line((width, 0), (0, height))
```

**Function**: `polyline([(x1, y1), (x2, y2), …, (xn, yn)])`

Draw a polyline (open polygon) from the given coordinates.  *Example*:
```Python
polyline([(0, 300), (150, 0), (300, 300), (150, 200)])
```

## Polygons

**Function**: `polygon([(x1, y1), (x2, y2), …, (xn, yn)])`

Draw an arbitrary polygon from the given coordinates.  *Example*:
```Python
polygon([(0, 300), (150, 0), (300, 300), (150, 200)])
```

**Function**: `regular_polygon(sides, (cx, cy), radius, angle, round, random)`

Draw a `sides`-sided regular polygon centered at `(cx, cy)` with radius `radius`.  All of the remaining arguments are optional.  `angle` is the initial angle in radians and default to −𝜋/2 (upwards).  `round` specifies how much to round the corners and defaults to `0.0` (sharp).  `random` adds an amount of randomness to all vertex coordinates (default `0.0`).  *Example*:
```Python
regular_polygon(5, (100, 100), 80)
```

**Function**: `star(sides, (cx, cy), (rt, rb), (angt, angb), round, random)`

Draw a `sides`-sided star centered at `(cx, cy)` with tip radius `rt` and base radius `rb`.  All of the remaining arguments are optional.  `angt` and `angb` are the tip and base angles in radians and default to angles that do not skew the star and that point it upwards.  `round` specifies how much to round the corners and defaults to `0.0` (sharp).  `random` adds an amount of randomness to all vertex coordinates (default `0.0`).  *Example*:
```Python
star(5, (100, 100), (80, 30))
```

## Arcs

**Function**: `arc((cx. cy), (rx, ry), (ang1, ang2), arc_type)`

Draw an arc as a segment of an ellipse with center `(cx, cy)` and radii `rx` and `ry`, ranging clockwise from angle `ang1` to angle `ang2`.  A scalar can be provided instead of `(rx, ry)`, in which case the same value is used for both the *x* and *y* directions.  If the optional `arc_type` argument is `arc` (the default), draw an ordinary arc; if `slice`, draw a pie slice; if `chord`, draw an arc with the endpoints connected with a straight line.  *Example*:
```Python
arc((width/2, height/2), 100, (pi/5, 9*pi/5), 'slice', fill='yellow', stroke_width=2)
```

## Paths

**Function**: `path([elt, …])`

Draw a path from a list of path commands (strings) and arguments (floats) or a list of `PathCommand`s from [`inkex.paths`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.paths.html).  *Example*:
```Python
path(['M', 226, 34, 'V', 237, 'L', 32, 185, 'C', 32, 185, 45, -9, 226, 34, 'Z'])
```
or equivalently,

*Example*:
```Python
path([Move(226, 34),
      Vert(237),
      Line(32, 185),
      Curve(32, 185, 45, -9, 226, 34),
      ZoneClose()])
```

## Connectors

**Function**: `connector(obj1, obj2, ctype, curve)`

Draw a path that routes automatically between two Simple Inkscape Scripting objects.  (All functions in the shape API return such an object.)  `ctype` specifies the connector type and must be either `polyline` (any angle, the default) or `orthogonal` (only 90° bends).  `curve` specifies the curvature amount (default `0`).  *Example*:
```Python
r = rect((50, 50), (100, 100))
c = circle((200, 200), 25)
connector(r, c, ctype='orthogonal', curve=15)
```

## Text

**Function**: `text(msg, (x, y), obj)`

Draw a piece of text starting at coordinates `(x, y)`.  The text can be aligned to a path by passing in a path object as the optional `obj` argument.  *Example*:
```Python
text('Simple Inkscape Scripting', (0, height), font_size='36pt')
```

**Function**: `more_text(msg, (x, y))`

Append to a previous piece of text (created with `text` or `more_text`), possibly changing the style.  The starting coordinates `(x, y)` are optional and can be used, e.g., to begin a new line.  *Example*:
```Python
text('Hello, ', (width/2, height/2), font_size='24pt', text_anchor='middle')
more_text('Inkscape', font_weight='bold', fill='#800000')
more_text('!!!')
```

## Images

**Function**: `image(fname, (x, y), embed)`

Include an image.  `fname` is the name of the file to include.  A variety of image formats are supported, but only PNG, JPEG, and SVG are guaranteed to be supported by all SVG viewers.  The upper-left corner of the image will lie at coordinates `(x, y)`.  If `embed` is `True` (the default), the image data will be embedded in the SVG file.  This results in a larger SVG file, but it can be viewed without access to the original image file.  If `embed` is `False`, the SVG file will merely reference the named file.  This results in a smaller SVG file, but it requires access to the image file.  If the image file is moved or deleted, it will no longer appear in the SVG file.  `fname` can be a URL.  In this case, `embed` must be set to `False`.  *Example*:
```Python
image('https://media.inkscape.org/static/images/inkscape-logo.png', (0, 0), embed=False)
```

Clones
======

It is possible to clone a shape just like Inkscape's *Edit* → *Clone* → *Create Clone* feature.

**Function**: `clone(obj)`

Return a linked clone of an object.  Modifications made in the Inkscape GUI to the original object propagate to all clones.  (This applies only to certain modifications such as rotations, style properties, and path control-point locations.)  *Example*:
```Python
r1 = rect((100, 100), (200, 200), fill='#668000')
r2 = clone(r1, transform='translate(200, 0)')
```

The following method is defined on all shape objects.  It converts the object to an object definition, essentially a template that can be cloned and transformed:

**Method** `to_def()`

After `to_def` is invoked on a shape, the shape is no longer rendered in the image.  However, clones *are* rendered.  Typical usage is to define a base shape at the origin, unrotated, and drawn in a "natural" size then to transform clones of the object.

*Example*:
```Python
tmpl = rect((-50, -50), (50, 50), fill='#0088aa').to_def()
rot = 0.0
for y in range(5):
    for x in range(5):
        tr = inkex.Transform()
        tr.add_translate(x*200 + 100, y*200 + 100)
        tr.add_rotate(rot)
        clone(tmpl, transform=tr)
        rot -= 360/25
```

The first line of the above defines a template rectangle.  Note that `to_def` returns the object, which enables an object to be defined, converted to a definition, and assigned to a variable in a single line.  The rest of the code draws a 5×5 grid of rectangles, each with a different rotation.

Transformations
===============

All of the functions presented under [Shape API](#shape-api) accept an additional `transform` parameter.  `transform` takes either a string representing an [SVG transform](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) (`rotate`, `scale`, etc.) or a [`Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.Transform) object and applies that transform to the object.

A shortcut for applying the same transformation to multiple objects is to invoke

**Function**: `transform(t)`

This sets the default transformation to the string `t`.  Objects specifying a `transform` parameter will prepend their transformations to the default (i.e., apply them afterwards).

*Example*:
```Python
transform('translate(100, 200) skewX(-15)')
for i in range(5):
    rect((i*100 + 10, 10), (i*100 + 40, 40))
    circle((i*100 + 75, 25), 15)
```
The above first specifies that all future shapes be skewed to the right by 15° and moved 100 units to the right and 200 units down.  It then draws a number of shapes, which will have those transformations applied to them.  The following is an equivalent formulation using `Transform` objects:

*Example*:
```Python
tr = Transform()
tr.add_skewx(-15)
tr.add_translate(100, 200)
transform(tr)
for i in range(5):
    rect((i*100 + 10, 10), (i*100 + 40, 40))
    circle((i*100 + 75, 25), 15)
```

Once an object is created, its transformation can be read and modified via the object's `transform` property:

**Property**: `transform` (type [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html))

One limitation is that modifications to `transform` have no effect on an object once it is made into a clipping path (see [Clipping paths](#clipping-paths)).

For convenience, a string assigned to `transform` will be converted automatically to an [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html).  The following examples present equivalent means for drawing a rectangle around the origin then rotating it by 30° and translating it to the center of the page:

*Example* (providing a string for the `transform` argument):
```Python
rect((-200, -200), (200, 200), fill='#d7f4ee',
     transform='translate(%g, %g) rotate(30)' % (width/2, height/2))
```

*Example* (assigning a string to the `transform` property):
```Python
r = rect((-200, -200), (200, 200), fill='#d7f4ee')
r.transform = 'translate(%g, %g) rotate(30)' % (width/2, height/2)
```

*Example* (invoking methods on the `transform` property):
```Python
r = rect((-200, -200), (200, 200), fill='#d7f4ee')
r.transform.add_translate(width/2, height/2)
r.transform.add_rotate(30)
```
Note that transformations are applied left-to-right.  Therefore, even though the above invokes `add_translate` before `add_rotate`, the effect is first to rotate the rectangle then translate it.

*Example* (assigning inkex.Transforms to the `transform` property):
```Python
r = rect((-200, -200), (200, 200), fill='#d7f4ee')
r.transform = inkex.Transform('rotate(30)') * r.transform
r.transform = inkex.Transform('translate(%g, %g)' % (width/2, height/2)) * r.transform
```
With explicit use of the `*` operator, transformations can be specified in the order they will be applied, as in the above.


Connector avoidance
===================

All of the functions presented under [Shape API](#shape-api) accept an additional `conn_avoid` parameter.  `conn_avoid` takes a Boolean argument.  If `True`, connectors created with `connector` will route around the shape.  If `False` (the default), connectors will ignore the shape and route through it.

*Example*:
```Python
r1 = rect((100, 0), (150, 50), fill='#fff6d5')
r2 = rect((200, 400), (250, 450), fill='#fff6d5')
connector(r1, r2, ctype='orthogonal', curve=100)
circle((225, 225), 25, fill='red', conn_avoid=True)
```

Clipping paths
==============

All of the functions presented under [Shape API](#shape-api) accept an
additional `clip_path` parameter, which specifies an object to use as
a clipping path.  This object is normally created using the
following function, also called `clip_path`:

**Function**: `clip_path(obj, clip_units)`

`obj` is an object created using any of the [Shape API](#shape-api) functions and that defines the shape of the clipping path.  `obj` ceases being visible once passed to `clip_path`.  The optional `clip_units` parameter must be either `userSpaceOnUse` (the default) or `objectBoundingBox` and specifies whether the coordinates used in `obj` should represent absolute coordinates or coordinates relative to the target object's bounding box, scaled to (0, 0)–(1, 1).

*Example*:
```Python
c = circle((200, 200), 225)
cp = clip_path(c)
rect((0, 0), (400, 400), clip_path=cp, stroke_width=20, fill='#ffcc00')
```
The preceding example clips a rectangle to a circular clipping path.  The first line defines a circle, `c`.  The second line converts `c` to a clipping path, `cp`.  The third line draws a rectangle, specifying `cp` as its clipping path.  As a result, only the parts of the rectangle that lie within `c` are visible.

For convenience, a shape function's `clip_path` parameter can accept a shape object that was *not* constructed using the `clip_path` function.  In this case, the `clip_path` function will be invoked implicitly and with default arguments.

Styles
======

Trailing *key=value* arguments passed to any of the functions presented under [Shape API](#shape-api) are treated as style parameters.  Use `_` instead of `-` in *key*.  For example, write `stroke_width=2` to represent the SVG style `stroke-width:2`.

A shortcut for applying the same style to multiple objects is to invoke

**Function**: `style(key=value, …)`

This augments the default style with the given parameters.  Use a value of `None` to remove the default value for *key*.  Objects specifying *key=value* style parameters override any default value for the corresponding key.  Here, too, a value of `None` cancels the effect of a previously assigned key.

The default style for most shapes is `stroke='black', fill='none'`.  Text has an empty default, which SVG interprets as `stroke='none', fill='black'`.

*Example*:
```Python
style(stroke='red', stroke_width=2, stroke_dasharray='5,5')
cx, cy = width/2, height/2
for d in range(200, 20, -20):
    gray = 255 - int(d*255/200)
    shade = '#%02x%02x%02x' % (gray, gray, gray)
    rect((cx - d, cy - d), (cx + d, cy + d), fill=shade)
```
In the above, the stroke style is set once and inherited by all of the rectangles, which specify only a fill color.

Groups
======

Due to how "generate extensions" work, Inkscape always places the output of Simple Inkscape Scripting within a group.  It is possible to specify additional levels of grouping using

**Function**: `group([obj, …])`

where `[obj, …]` is a list of initial objects in the group and is allowed to be omitted/empty.  Like all of the objects in the [shape API](#shape-api), `group` accepts optional `transform`, `conn_avoid`, and *key=value* style parameters.

Additional objects can later be added to a group by invoking the `add` method on the object returned by a call to `group` and passing it either a single object or a list of objects to add:

**Method**: `add(obj)` or `add([obj, …])`

Groups are themselves objects and can be added to other groups.

*Example*:
```Python
rad = 25
evens = group()
odds = group()
fills = ['cyan', 'yellow']
for i in range(8):
    sides = i + 3
    p = regular_polygon(sides, (i*rad*3 + rad*2, 3*rad), rad, fill=fills[i%2])
    if sides%2 == 0:
        evens.add(p)
    else:
        odds.add(p)
```
The preceding code draws regular polygons of an increasing number of sides.  All polygons with an even number of sides are grouped together, and all polygons with an odd number of sides are grouped together.  (Because all Simple Inkscape Scripting output is put in a single top-level group, you will need to ungroup once to access the separate even/odd-side groups.)

Layers
======

An Inkscape layer is really just a specially designated group.  Simple Inkscape Scripting provides the following function for creating layers:

**Function**: `layer(name, [obj, …])`

where `name` is the name of the new layer and `[obj, …]` is a list of initial objects to move to the layer and can be omitted/empty.

Additional objects can be added to a layer by invoking the `add` method on an object returned by a call to `layer` and passing it one or more objects to add:

**Method**: `add(obj)` or `add([obj, …])`

*Example*:
```Python
c1 = circle((width/2, height*3/4), 100, fill='red')
l2 = layer('My new layer')
c2 = circle((width/2, height/4), 100, fill='blue')
l2.add(c2)
```

The preceding code draws a red circle on the default layer then creates a new layer called "My new layer" and adds a blue circle to it.

A current limitation of Simple Inkscape Scripting's implementation of layers is that no groups can be added to a layer.  This limitation may be lifted in a future release of Simple Inkscape Scripting.

Gradients
=========

One can define a gradient pattern in Simple Inkscape Scripting with the following two functions:

**Function**: `linear_gradient(pt1, pt2, repeat, gradient_units, template)`

**Function**: `radial_gradient(center, radius, focus, fr, repeat, gradient_units, template)`

All arguments are optional.  For a linear gradient, `pt1` and `pt2` specify the starting and ending points, each an (*x*, *y*) tuple.  For a radial gradient, `center` specifies the center of the final circle as an (*x*, *y*) coordinate, and `radius` specifies its radius.  Less commonly used are `focus` and `fr`, which specify the center and radius of the initial circle.

`repeat` specifies how the pattern should repeat if the starting and ending points/radii don't cover an entire shape.  It should be one of the values defined in Inkscape's GUI: `none` (the default) pads the remaining space with the final color; `direct` repeats the pattern until the remaining space is filled; and `reflected` repeats the pattern forward and backward until the remaining space is filled.

`gradient_units` is one of `objectBoundingBox` or `userSpaceOnUse`.  `objectBoundingBox` (the default) indicates that coordinates (0, 0) and (1, 1) correspond to the upper-left and lower-right corners of the target shape.  `userSpaceOnUse` uses the underlying document coordinates, independent of the target shape.

`template` points to another gradient from which to inherit gradient properties.  It is common to define a color pattern in one gradient and apply it to different coordinates from an object-specific second gradient that inherits from the first gradient.

Once a gradient object is created, a color pattern is assigned with the following method:

**Method**: `add_stop(ofs, color, opacity)`

`ofs` is an offset, specified either as a fraction from 0 to 1 or as a (string) percentage from 0% to 100%.  `color` is a color.  `opacity` is an optional opacity from 0 to 1 and defaults to 1 (fully opaque).

*Example*:
```Python
grad = linear_gradient((0, 0), (0, 1))
for i in range(5):
    r, g, b = randint(0, 255), randint(0, 255), randint(0, 255)
    grad.add_stop(i/4.0, '#%02X%02X%02X' % (r, g, b))
ellipse((200, 150), 200, 150, fill=grad)
```
The preceding code defines a gradient that transitions among five random colors from top to bottom.  It then creates an ellipse filled with that gradient.

Additional convenience features
===============================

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
The preceding code draws a random polyline with 100 segments in green.  It then computes the polyline's bounding box and renders it as a red rectangle.

Advanced usage
==============

Most users will not need the features described here, but they provide additional power to scripts.

Filter effects
--------------

Simple Inkscape Scripting provides a simplified means of applying SVG filters to objects.  Even so, their usage requires understanding of a number of concepts.  These are described in detail in the W3C working draft, "[Filter Effects Module Level 1](https://www.w3.org/TR/filter-effects-1/#FilterElement)".  In essence, a *filter element* comprises a number of *filter primitives* organized in a directed acyclic graph (DAG).  The input to a filter primitive defaults to the previously added primitive but can be specified explicitly or can be a special string such as `SourceGraphic` to refer to the source object.

In Simple Inkscape Scripting, a filter is created with the `filter_effect` function:

**Function**: `filter_effect(name, pt1, pt2, filter_units, primitive_units)`

All arguments are optional.  `name` is a human-readable name for the effect that is displayed in Inkscape's filter editor.  `pt1` and `pt2` are tuples indicating the upper-left and lower-right corners of a rectangle to which the filter applies.  `filter_units` alters the coordinate system used by `pt1` and `pt2` and must be either `objectBoundingBox` (the default) or `userSpaceOnUse`.  With `objectBoundingBox` coordinates, `(0, 0)` represents the upper-left corner of the shape, and `(1, 1)` represents the lower-right corner of the target shape.  `primitive_units` alters the coordinate system used by filter primitives.  It must also be either `objectBoundingBox` or `userSpaceOnUse` (the default).

Trailing *key=value* arguments are treated as style parameters.  Use `_` instead of `-` in *key*.  For example, write `color_interpolation_filters='sRGB'` to represent the SVG style `color-interpolation-filters:sRGB`.  Default styles specified using the `style` function (see [Styles](#styles)) are ignored.

The function returns a filter object that provides the following method:

**Method**: `add(ftype, key=val, …)`

The `add` method adds a filter primitive to the filter and returns a primitive object.  `ftype` is one of the predefined SVG filter primitives minus the `fe` prefix: `Composite`, `GaussianBlur`, `Flood`, etc.  Primitives that require sub-primitives (e.g., `Merge`, which requires `MergeNode`s) are not yet supported.

The remaining arguments specify the parameters as defined in the Filter Effects specification with a few small changes:

1. `src1` should be used instead of `in`, and `src2` should be used instead of `in2`.  This is for two reasons: `in` is a Python keyword and can't be used conveniently; and `src1`/`src2` are smart about accepting either strings (e.g., `SourceGraphic`) or objects returned from previous calls to `add`.

2. Because of the preceding change, `result` is not needed.  It is cleaner to pass an object directly to `src1`/`src2` instead of assigning a `result` name and using that name as an input string.

3. All occurrences of `_` in a key are replaced by `-`.  For example, `flood_color='black'` produces an attribute of `flood-color='black'`.

4. Unlike raw SVG, the value does not have to be a string.  Numbers and sequences of strings/numbers are also acceptable.

*Example*:
```Python
blur = filter_effect('Make Blurry')
blur.add('GaussianBlur', stdDeviation=10, edgeMode='duplicate')
circle((width/2, height/2), 100, fill='yellow', stroke='black',
       stroke_width=5, filter=blur)
```
The preceding example defines `blur` as a filter that applies an SVG Gaussian-blur primitive then applies this to a yellow circle.

*Example*:
```Python
in_out = filter_effect('In and Out')
in_out.add('GaussianBlur', src1='SourceAlpha', stdDeviation=4)
ofs = in_out.add('Offset', dx=5, dy=5)
in_out.add('Composite', src1='SourceGraphic', src2=ofs, operator='xor')

edge = 300
rect(((width - edge)/2, (height - edge)/2),
     ((width + edge)/2, (height + edge)/2),
     fill='#a02c2c', stroke='black', stroke_width=5,
     filter=in_out)
```
The preceding example mimics Inkscape's *Filters* → *Shadows and Glows* → *In and Out* filter.  Note that the third line does not specify a source so it applies its primitive, `Offset`, to the result of the previous primitive.  It also assigns a name, `ofs`, to the returned object, and this is used as a source to the `Composite` primitive in the subsequent line.

Arbitrary SVG objects
---------------------

Because the Python code is invoked from within an Inkscape [`GenerateExtension`](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-modules.html#inkex.extensions.GenerateExtension) object's `generate` method, it is possible to invoke functions from Inkscape's [core API](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-core.html).  For example, the document as a whole can be read and modified via `svg_root`, which corresponds to `self.svg` in a conventionally developed generate extension.

**Variable**: `svg_root` (type [`inkex.SvgDocumentElement`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.elements._svg.html))

From this, it is possible to perform a variety of queries of or transformations on the document as a whole.  The following is a simple example:

*Example*:
```Python
svg_root.set('width', '148mm')
svg_root.set('height', '210mm')
width, height = svg_root.width, svg_root.height
svg_root.set('viewBox', '0 0 %.0f %.0f' % (width, height))
svg_root.namedview.set('showgrid', 'false')
```
This sets the page size to A5 paper and hides the grid.  As a more advanced example, consider the following:

*Example*:
```Python
t = svg_root.metadata.xpath('rdf:RDF/cc:Work/dc:title')
if len(t) > 0:
    t[0].text = 'Demonstration of advanced Simple Inkscape Scripting usage'
else:
    print('No existing title element')
```

The preceding example performs an [XPath](https://en.wikipedia.org/wiki/XPath) search for the XML fragment
```XML
<rdf:RDF>
  <cc:Work>
    <dc:title></dc:title>
  </cc:Work>
</rdf:RDF>
```
within a `<metadata>`…`</metadata>` block.  If found, it inserts the text "Demonstration of advanced Simple Inkscape Scripting usage" between `<dc:title>` and `</dc:title>`.  This should be visible in the Inkscape GUI via *File* → *Document Properties…* → *Metadata*, in the Title field.  (I've found you may need to save and reload the file for Title to update in the GUI.)

Objects created directly using Inkscape's core API can be made available to Simple Inkscape Scripting by passing them to the `inkex_object` function:

**Function**: `inkex_object(iobj)`

*Example*:
```Python
c = inkex.Circle(cx="200", cy="200", r="50")
inkex_object(c)
```
