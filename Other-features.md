This page presents a set of miscellaneous Simple Inkscape Scripting features that don't fit into any of the other sections of the documentation.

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
n_ticks = (canvas.width - 2*margin)/mm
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
             font_family=['DejaVu Sans', 'Calibri', 'sans-serif'],
             font_height=font_size, text_anchor='middle')
```
![ruler](https://user-images.githubusercontent.com/650041/153736248-f66e246d-caf5-4f47-b334-030fb4335c6b.png)

GitHub may have resized the image shown above.  Run the code in Inkscape to view it at its unscaled size.  Right-clicking on the image and selecting *Open image in new tab* may also work.

Debug output
============

`print` is redefined to invoke [`inkex.utils.debug`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.utils.html#inkex.utils.debug), which presents its output within a dialog box after the script completes.  It does not accept any optional arguments (e.g., `sep` and `end`) but otherwise mimics [Python's `print` function](https://docs.python.org/3/library/functions.html#print).

**Function**: `print(s, …)`

The following method is defined on all Simple Inkscape Scripting objects and can be useful in conjunction with `print`:

**Method**: `svg(xmlns, pretty_print)`

`svg` returns a string version of the SVG code underlying a Simple Inkscape Scripting object.  Both of `svg`'s arguments are optional Booleans that default to `False`.  If `xmlns` is `True` the string will include XML namespace attributes.  If `pretty_print` is `True`, the string will include line breaks and indentation for child elements.  In the current implementation, activating `pretty_print` implicitly activates `xmlns`.

As an example, the following code defines a filter based on Inkscape's *Filters* → *Distort* → *Rough and Dilate*:

*Example*:
```Python
rough_dilate = filter_effect(name='Rough and Dilate',
                             pt1=(-0.0029433708, -0.0049473915),
                             pt2=(1.0028276292, 1.0048986085),
                             color_interpolation_filters='sRGB')
morph = rough_dilate.add('Morphology',
                         src1='SourceGraphic',
                         radius=7,
                         operator='dilate')
comp1 = rough_dilate.add('Composite',
                         src1='SourceGraphic',
                         src2=morph,
                         operator='arithmetic',
                         k1=0.5,
                         k3=0.5)
turb = rough_dilate.add('Turbulence',
                        type='fractalNoise',
                        numOctaves=3,
                        baseFrequency=0.07)
disp_map = rough_dilate.add('DisplacementMap',
                            src1=comp1,
                            src2=turb,
                            xChannelSelector='R',
                            scale=10)
rough_dilate.add('Composite',
                 src1='SourceGraphic',
                 src2=disp_map,
                 operator='arithmetic',
                 k1=0.25,
                 k2=0.25,
                 k3=0.75)
```

Given that definition, `print(rough_dilate.svg())` outputs the following string:
```
<filter inkscape:label="Rough and Dilate" x="-0.0029433708" y="-0.0049473915" width="1.005771" height="1.009846" style="color-interpolation-filters:sRGB"><feMorphology result="morphology1" in="SourceGraphic" radius="7" operator="dilate"/><feComposite result="composite1" in="SourceGraphic" in2="morphology1" operator="arithmetic" k1="0.5" k3="0.5"/><feTurbulence result="turbulence1" type="fractalNoise" numOctaves="3" baseFrequency="0.07"/><feDisplacementMap result="displacementmap1" in="composite1" in2="turbulence1" xChannelSelector="R" scale="10"/><feComposite result="composite2" in="SourceGraphic" in2="displacementmap1" operator="arithmetic" k1="0.25" k2="0.25" k3="0.75"/></filter>
```

`print(rough_dilate.svg(xmlns=True))` includes the appropriate XML namespaces on the top-level `<filter>` element:
```
<filter xmlns="http://www.w3.org/2000/svg" xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape" xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd" xmlns:svg="http://www.w3.org/2000/svg" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:cc="http://creativecommons.org/ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" inkscape:label="Rough and Dilate" x="-0.0029433708" y="-0.0049473915" width="1.005771" height="1.009846" style="color-interpolation-filters:sRGB"><feMorphology result="morphology1" in="SourceGraphic" radius="7" operator="dilate"/><feComposite result="composite1" in="SourceGraphic" in2="morphology1" operator="arithmetic" k1="0.5" k3="0.5"/><feTurbulence result="turbulence1" type="fractalNoise" numOctaves="3" baseFrequency="0.07"/><feDisplacementMap result="displacementmap1" in="composite1" in2="turbulence1" xChannelSelector="R" scale="10"/><feComposite result="composite2" in="SourceGraphic" in2="displacementmap1" operator="arithmetic" k1="0.25" k2="0.25" k3="0.75"/></filter>
```

`print(rough_dilate.svg(pretty_print=True))` breaks lines before child elements and indents them:
```
<filter xmlns="http://www.w3.org/2000/svg" xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape" xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd" xmlns:svg="http://www.w3.org/2000/svg" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:cc="http://creativecommons.org/ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" inkscape:label="Rough and Dilate" x="-0.0029433708" y="-0.0049473915" width="1.005771" height="1.009846" style="color-interpolation-filters:sRGB">
  <feMorphology result="morphology1" in="SourceGraphic" radius="7" operator="dilate"/>
  <feComposite result="composite1" in="SourceGraphic" in2="morphology1" operator="arithmetic" k1="0.5" k3="0.5"/>
  <feTurbulence result="turbulence1" type="fractalNoise" numOctaves="3" baseFrequency="0.07"/>
  <feDisplacementMap result="displacementmap1" in="composite1" in2="turbulence1" xChannelSelector="R" scale="10"/>
  <feComposite result="composite2" in="SourceGraphic" in2="displacementmap1" operator="arithmetic" k1="0.25" k2="0.25" k3="0.75"/>
</filter>
```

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

All of the shapes created by functions described in the [[Shape construction]] section support the following method:

**Method**: `bounding_box()`

This returns an [`inkex.transforms.BoundingBox`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.BoundingBox) object, which provides a number of useful properties, including `width`, `height`, `top`, `left`, `bottom`, `right`, `center_x`, and `center_y`, all with their expected interpretation.

Computing the bounding box of a piece of text is challenging because the bounding box cannot be inferred solely from the contents of the SVG file.  Rather, a particular font needs to be loaded, and the text needs to be rendered using that font.  When asked to take the bounding box of a piece of text—or a group containing text—Simple Inkscape Scripting writes the object to a separate, temporary SVG file, runs `inkscape -X -Y -W -H` on that file, parses the output into a bounding box, and removes the temporary file.  This approach is not only slow but also fragile.  It requires Inkscape 1.2+ and does not appear to work from AppImage builds of Inkscape.  If anything goes wrong, a best-effort bounding box is returned, but this may indicate zero width and/or height.

*Example*:
```Python
pts = []
for i in range(100):
    pts.append((uniform(canvas.width/4, canvas.width*3/4), uniform(canvas.height/4, canvas.height*3/4)))
scribble = polyline(pts, stroke='#008000', stroke_width=2)
bb = scribble.bounding_box()
rect(bb.minimum, bb.maximum, stroke='#ff4040', stroke_width=4)
```
![bounding_box](https://user-images.githubusercontent.com/650041/153736209-93c46c25-2683-4402-8e9e-acfb41c0d8d2.png)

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
[![hyperlink](https://user-images.githubusercontent.com/650041/153736229-2ed70fca-fb31-44bc-9a3a-bc3d1759bafd.png)](https://www.pakin.org/)

The preceding example creates a hyperlink that wraps a picture of a house.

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

Stacking order
==============

Simple Inkscape Scripting stacks shape objects from back to front.  That is, more recently created objects within a layer or level of grouping are drawn on top of less recently created objects in the same layer/group.  If Simple Inkscape Scripting is used to modify an existing diagram (using, e.g., with `svg_root.selection`—see [[Direct SVG access|Advanced usage#Direct SVG access]]) or in the rare cases in which it is more convenient to draw objects in a different order from their target [Z-order](https://en.wikipedia.org/wiki/Z-order), the following shape-object method can be used:

**Method**: `z_order(target, n)`

`n` is an optional integer.  `target` must be one of the following strings:

* `top`.  Raise the object above all of its siblings.  Equivalent to Inkscape's *Object* → *Raise to Top*.

* `bottom`.  Lower the object below all of its siblings.  Equivalent to Inkscape's *Object* → *Lower to Bottom*.

* `raise`.  Raise the object above its next-higher sibling.  Equivalent to Inkscape's *Object* → *Raise*.  If `n` is specified, repeat this operation `n` times.

* `lower`.  Lower the object below its next-lower sibling.  Equivalent to Inkscape's *Object* → *Lower*.  If `n` is specified, repeat this operation `n` times.

* `to`.  Make the object the *n*th lowest of its siblings.  Specifying `n` is required in this case.  If `n` is negative, make the object the (−*n*)th highest of its siblings.

As examples of the above we start with the following base image of five stacked rectangles, with beige on the bottom, maroon, medium slate blue, and medium sea green in the middle, and tan on top:

*Example*:
```Python
boxes = []
ul = inkex.Vector2d()
for c in ['beige', 'maroon', 'mediumslateblue', 'mediumseagreen', 'tan']:
    boxes.append(rect(ul, ul + (100, 60), fill=c, opacity=0.9))
    ul += (10, 10)
```
![z-order-orig](https://user-images.githubusercontent.com/650041/153736289-67eec500-5bbe-48f0-abd2-f629b37b2c0d.png)

By invoking the `z_order` method we can hoist the bottom rectangle to the top:

*Example*:
```Python
boxes = []
ul = inkex.Vector2d()
for c in ['beige', 'maroon', 'mediumslateblue', 'mediumseagreen', 'tan']:
    boxes.append(rect(ul, ul + (100, 60), fill=c, opacity=0.9))
    ul += (10, 10)
boxes[0].z_order('top')
```
![z-order-0-top](https://user-images.githubusercontent.com/650041/153736282-ec295519-44fa-47e5-97db-b576464582ca.png)

We can lower the top rectangle to the bottom:

*Example*:
```Python
boxes = []
ul = inkex.Vector2d()
for c in ['beige', 'maroon', 'mediumslateblue', 'mediumseagreen', 'tan']:
    boxes.append(rect(ul, ul + (100, 60), fill=c, opacity=0.9))
    ul += (10, 10)
boxes[-1].z_order('bottom')
```
![z-order-4-bottom](https://user-images.githubusercontent.com/650041/153736288-4baaace0-d558-4d91-8067-87aab1864660.png)

We can raise the medium slate blue rectangle by one position:

*Example*:
```Python
boxes = []
ul = inkex.Vector2d()
for c in ['beige', 'maroon', 'mediumslateblue', 'mediumseagreen', 'tan']:
    boxes.append(rect(ul, ul + (100, 60), fill=c, opacity=0.9))
    ul += (10, 10)
boxes[2].z_order('raise')
```
![z-order-2-raise](https://user-images.githubusercontent.com/650041/153736286-0234df9e-bf30-4dc2-b082-732f92ee44bc.png)

We can lower the medium sea green rectangle by two positions:

*Example*:
```Python
boxes = []
ul = inkex.Vector2d()
for c in ['beige', 'maroon', 'mediumslateblue', 'mediumseagreen', 'tan']:
    boxes.append(rect(ul, ul + (100, 60), fill=c, opacity=0.9))
    ul += (10, 10)
boxes[3].z_order('lower', 2)
```
![z-order-3-lower-2](https://user-images.githubusercontent.com/650041/153736287-f823057a-94f5-40bf-a571-5bf87c70ca16.png)

We can put the maroon rectangle in position 3 so that three other rectangles are beneath it:

*Example*:
```Python
boxes = []
ul = inkex.Vector2d()
for c in ['beige', 'maroon', 'mediumslateblue', 'mediumseagreen', 'tan']:
    boxes.append(rect(ul, ul + (100, 60), fill=c, opacity=0.9))
    ul += (10, 10)
boxes[1].z_order('to', 3)
```
![z-order-1-to-3](https://user-images.githubusercontent.com/650041/153736284-a62b3d43-94a0-4af1-9aa5-20d5e02d9eeb.png)

Importing external SVG objects
==============================

**Function**: `objects_from_svg_file(file, keep_layers)`

Add all SVG objects read from a file to the current image and return a list of the top-level objects that were added as Simple Inkscape Scripting objects.  `file` specifies either the name of an SVG file name or an open file object.  At the time of this writing, only [[shapes|Shape construction]], [[groups|Object collections#groups]], and, if `keep_layers` is `True` (it defaults to `False`), [[layers|Object collections|layers]] are processed.  Like any other Simple Inkscape Scripting objects, the objects named in the list can be [[modified|Modifying existing objects]], [[removed|Modifying existing objects#removing-an-existing-object]], [[ungrouped|Object collections#groups]], etc.

Saving the current document to a file
=====================================

**Function**: `save_file(file)`

Save the current document to an SVG file.  If `file` is `None` (the default), use the document's current filename.  (If the document has not yet been given a filename, throw a `RuntimeError`.)  If `file` is a string, use that as the filename and write (or overwrite) that file.  Finally, if `file` is an open file object, write the current document to that file object.

Random color generation
=======================

Simple Inkscape Scripting provides a convenience function for selecting a random color and returning it as an [`inkex.colors.Color`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.colors.html#inkex.colors.Color).

**Function**: `randcolor([values, …], [space])`

`space` specifies the color space.  It must be one of `rgb` (the default) or `named`.  `rgb` represents colors expressed in terms of red, green, and blue color components; `named` represents colors by name.  The function accepts zero or more `values`, which are lists of values that can be assigned to each color channel.  The following table provides information about each color space:

| Space   | #Channels | Channel values | Default channel values                            |
| :------ | --------: | :------------- | :------------------------------------------------ |
| `rgb`   |         3 | [0, 255]       | `range(256)`, `range(256)`, `range(256)`          |
| `named` |         1 | [SVG named colors](https://www.w3.org/TR/2013/WD-SVG2-20130409/single-page.html#types-ColorKeywords) |`['aliceblue', 'antiquewhite', …, 'yellowgreen']` |

In the case of `rgb`, each channel defaults to the previous channel's range.  Hence, `randcolor(range(0, 256, 32))` is shorthand for `randcolor(range(0, 256, 32), range(0, 256, 32), range(0, 256, 32))`.

The following example draws a 10×10 grid of completely random RGB colors:

*Example*:
```Python
edge = 3*mm
for y in range(10):
    for x in range(10):
        rect((x*edge, y*edge), ((x + 1)*edge, (y + 1)*edge), stroke='none',
             fill=randcolor())
```
![randcolor](https://user-images.githubusercontent.com/650041/227416413-134d9d67-4a70-45a2-9b25-3c28a83945d6.png)

`randcolor` can be instructed as follows to select from a list of named colors:

*Example*:
```Python
edge = 3*mm
for y in range(10):
    for x in range(10):
        rect((x*edge, y*edge), ((x + 1)*edge, (y + 1)*edge), stroke='none',
             fill=randcolor(['blueviolet', 'moccasin', 'lightseagreen', 'skyblue', 'crimson'], space='named'))
```
![randcolor-named](https://user-images.githubusercontent.com/650041/227418380-1abd1872-12fa-4ad2-b68a-090bede38586.png)

Colors can be limited to ["web-safe" colors](https://en.wikipedia.org/wiki/Web_colors#Web-safe_colors) by restricting the three RGB channels to certain values:

*Example*:
```Python
edge = 3*mm
for y in range(10):
    for x in range(10):
        rect((x*edge, y*edge), ((x + 1)*edge, (y + 1)*edge), stroke='none',
             fill=randcolor(range(0, 256, 51)))
```
![randcolor-web-safe](https://user-images.githubusercontent.com/650041/227418606-5d15e9fe-983b-4d2b-bc1f-b1178a4ceb03.png)

Colors can be limited to pastels by requiring each color channel to have a value of at least 128:

*Example*:
```Python
edge = 3*mm
for y in range(10):
    for x in range(10):
        rect((x*edge, y*edge), ((x + 1)*edge, (y + 1)*edge), stroke='none',
             fill=randcolor(range(128, 256)))
```
![randcolor-pastels](https://user-images.githubusercontent.com/650041/227419598-72622b17-01c0-4f69-b6a8-78ea3f1ec5c8.png)

Separately specifying per-channel RGB values enables colors to be drawn from different palettes:

*Example*:
```Python
edge = 3*mm
for y in range(10):
    for x in range(10):
        rect((x*edge, y*edge), ((x + 1)*edge, (y + 1)*edge), stroke='none',
             fill=randcolor(range(256), range(128), [0]))
```
![randcolor-autumn](https://user-images.githubusercontent.com/650041/227420108-4a3d7ab0-607a-429e-811a-33d5634b5342.png)

Source filename
===============

Simple Inkscape Scripting makes available via the following variable the absolute filename of the script itself:

**Variable**: `script_filename` (type `str`)

If the script is entered into the GUI's _Python code_ box rather than read from a file, `script_filename` will be `None`.

Inkscape actions
================

The Inkscape command line can apply various "actions" to a document.  Run
```bash
inkscape --action-list
```
for a complete list.  Most of these correspond to operations in the Inkscape GUI.  Simple Inkscape Scripting provides the following function for invoking actions from a script:

**Function**: `apply_action(action, [obj])`

`action` is a string or list of strings represent the action(s) to apply, e.g., `"page-fit-to-selection"` to crop the current page to fit a set of objects.  The optional `[obj]` argument represents a Simple Inkscape Scripting object or list of objects to use as the current selection.  `apply_action` returns a list of Simple Inkscape Scripting objects that were created as a result of the actions.

There are a number of caveats regarding the use of `apply_action`:

1. `apply_action` is implemented by spawning a child copy of Inkscape that performs the requested action.  The function therefore can be rather slow to execute.

2. Objects that are deleted by an action can no longer be used.  To aid debugging, Simple Inkscape Scripting sets such objects' underlying [`inkex`](https://inkscape.gitlab.io/extensions/documentation/) object to `None`.  Consequently, a Python error involving `NoneType` may indicate an attempted access of a deleted object.

3. The set of available actions varies across versions of Inkscape.  As some actions correspond to particular extensions, the set of available actions also depends on which extensions are installed.  Hence, scripts that use `apply_action` may be less portable than scripts that do not.

The following example demonstrates the use of `apply_action`:

*Example*:
```Python
from pathlib import Path

# Draw a filled and a hollow rectangle.
r = rect((100, 100), (200, 200), stroke_width=16, stroke='#000080', fill='#add8e6')
new_objs = apply_action('object-stroke-to-path', r)
for obj in new_objs:
    try:
        if obj.style()['fill'] == '#000080':
            obj.translate_path((50, 50))
    except KeyError:
        pass

# Export the two rectangles to a PNG file.
png_name = Path.home().joinpath("rectangles.png")
apply_action([
    'export-area-drawing',
    'export-type:png',
    f'export-filename:{png_name}',
    'export-overwrite',
    'export-do'
])
```
![apply_action](https://github.com/spakin/SimpInkScr/assets/650041/33533dcb-8dbd-44ff-9f12-16198d5756fb)

The `r = rect(…)` line creates a rectangle `r` containing a thick, dark-blue stroke and filled with light blue.  The following line spawns another instance of Inkscape, instructing it to apply to `r` the `object-stroke-to-path` action (which corresponds to the *Path* → *Stroke to Path* function in the GUI).  `apply_action` returns _three_ objects from this call: the filled rectangle (as a path) with no stroke, a path representing the stroke, and a group containing those two paths.  `r` itself is invalidated by the call.

The **for** loop finds the path representing the dark-blue frame and shifts it 50 units to the right and 50 units down to demonstrate that the fill and the stroke indeed have been separated by `object-stroke-to-path`.

The final stanza invokes `apply_action` a second time.  This call is passed a list of actions and no object arguments.  The actions instruct Inkscape to export the drawing to a file called `rectangles.png` in the user's home directory.
