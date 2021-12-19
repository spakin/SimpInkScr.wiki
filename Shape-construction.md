Shapes
======

All of the following functions return a Simple Inkscape Scripting object, which can be passed to the `connector` and `group` functions.

## Circles and ellipses

**Function**: `circle((cx, cy), radius)`

Draw a circle with center `(cx, cy)` and radius `radius`.

*Example*:
```Python
circle((width/2, height/2), 50)
```
![circle](https://user-images.githubusercontent.com/650041/146658773-9d514a3f-ce72-4b6a-b21e-0502d7e4c4e2.png)

**Function**: `ellipse((cx. cy), (rx, ry))`

Draw an ellipse with center `(cx, cy)` and radii `rx` and `ry`.

*Example*:
```Python
ellipse((width/2, height/2), (75, 50))
```
![ellipse](https://user-images.githubusercontent.com/650041/146658776-3b85aaaa-bca8-4620-b192-98f6a0a3278e.png)

## Rectangles

**Function**: `rect((x1, y1), (x2, y2), round)`

Draw a rectangle from `(x1, y1)` to `(x2, y2)`.  If `round` is provided, produce a rounded rectangle.  `round` can be either a tuple, specifying separate *x* and *y* radii, or a number, specifying a single radius to use in both the *x* and *y* directions.

*Example*:
```Python
rect((width/2 - 50, height/2 - 30), (width/2 + 50, height/2 + 30))
```
![rect](https://user-images.githubusercontent.com/650041/146658867-00b9f386-efec-43c2-b923-e788808941cd.png)

## Lines

**Function:**: `line((x1, y1), (x2, y2))`

Draw a line from `(x1, y1)` to `(x2, y2)`.

*Example*:
```Python
line((width, 0), (0, height))
```
![line](https://user-images.githubusercontent.com/650041/146658847-47606e04-92fb-4812-b1e0-0fb9f4f5c52e.png)

**Function**: `polyline([(x1, y1), (x2, y2), …, (xn, yn)])`

Draw a polyline (open polygon) from the given coordinates.

*Example*:
```Python
polyline([(0, 300), (150, 0), (300, 300), (150, 200)])
```
![polyline](https://user-images.githubusercontent.com/650041/146658781-d0baa015-3a6f-4635-927b-1b70b0143a8d.png)

## Polygons

**Function**: `polygon([(x1, y1), (x2, y2), …, (xn, yn)])`

Draw an arbitrary polygon from the given coordinates.

*Example*:
```Python
polygon([(0, 300), (150, 0), (300, 300), (150, 200)])
```
![polygon](https://user-images.githubusercontent.com/650041/146658780-9064f237-2448-4950-8bcb-6e3c9b379fad.png)

**Function**: `regular_polygon(sides, (cx, cy), radius, angle, round, random)`

Draw a `sides`-sided regular polygon centered at `(cx, cy)` with radius `radius`.  All of the remaining arguments are optional.  `angle` is the initial angle in radians and default to −𝜋/2 (upwards).  `round` specifies how much to round the corners and defaults to `0.0` (sharp).  `random` adds an amount of randomness to all vertex coordinates (default `0.0`).

*Example*:
```Python
regular_polygon(5, (100, 100), 80)
```
![regular_polygon](https://user-images.githubusercontent.com/650041/146658783-c9c11780-c172-41a0-93fb-fade691c896c.png)

**Function**: `star(sides, (cx, cy), (rt, rb), (angt, angb), round, random)`

Draw a `sides`-sided star centered at `(cx, cy)` with tip radius `rt` and base radius `rb`.  All of the remaining arguments are optional.  `angt` and `angb` are the tip and base angles in radians and default to angles that do not skew the star and that point it upwards.  `round` specifies how much to round the corners and defaults to `0.0` (sharp).  `random` adds an amount of randomness to all vertex coordinates (default `0.0`).

*Example*:
```Python
star(5, (100, 100), (80, 30))
```
![star](https://user-images.githubusercontent.com/650041/146658785-d4c15673-7970-4344-8fff-941a1905b0df.png)

## Arcs

**Function**: `arc((cx. cy), (rx, ry), (ang1, ang2), arc_type)`

Draw an arc as a segment of an ellipse with center `(cx, cy)` and radii `rx` and `ry`, ranging clockwise from angle `ang1` to angle `ang2`.  A scalar can be provided instead of `(rx, ry)`, in which case the same value is used for both the *x* and *y* directions.  If the optional `arc_type` argument is `arc` (the default), draw an ordinary arc; if `slice`, draw a pie slice; if `chord`, draw an arc with the endpoints connected with a straight line.

*Example*:
```Python
arc((width/2, height/2), 100, (pi/5, 9*pi/5), 'slice', fill='yellow', stroke_width=2)
```
![arc](https://user-images.githubusercontent.com/650041/146658772-e874b147-6657-41d0-af8a-e2f66708dc84.png)

## Paths

**Function**: `path([elt, …])`

Draw a path from a list of path commands (strings) and arguments (floats) or a list of `PathCommand`s from [`inkex.paths`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.paths.html).

*Example*:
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
![path](https://user-images.githubusercontent.com/650041/146658928-ba13f43b-40d1-4dac-949d-ab15c320148a.png)

## Connectors

**Function**: `connector(obj1, obj2, ctype, curve)`

Draw a path that routes automatically between two Simple Inkscape Scripting objects.  (All functions in the shape API return such an object.)  `ctype` specifies the connector type and must be either `polyline` (any angle, the default) or `orthogonal` (only 90° bends).  `curve` specifies the curvature amount (default `0`).

*Example*:
```Python
r = rect((50, 50), (100, 100))
c = circle((200, 200), 25)
connector(r, c, ctype='orthogonal', curve=15)
```
![connector](https://user-images.githubusercontent.com/650041/146658775-1a148c3e-e952-4d93-94d6-622776a6b023.png)

## Text

**Function**: `text(msg, (x, y), obj)`

Draw a piece of text starting at coordinates `(x, y)`.  The text can be aligned to a path by passing in a path object as the optional `obj` argument.

*Example*:
```Python
text('Simple Inkscape Scripting', (0, height), font_size='36pt')
```
![text](https://user-images.githubusercontent.com/650041/146658786-3a31f13c-d94f-4d60-932a-8d5fa399a2ae.png)

**Function**: `more_text(msg, (x, y))`

Append to a previous piece of text (created with `text` or `more_text`), possibly changing the style.  The starting coordinates `(x, y)` are optional and can be used, e.g., to begin a new line.

*Example*:
```Python
text('Hello, ', (width/2, height/2), font_size='24pt', text_anchor='middle')
more_text('Inkscape', font_weight='bold', fill='#800000')
more_text('!!!')
```
![more_text](https://user-images.githubusercontent.com/650041/146658778-a514eba1-5d15-44b1-a731-2fd5e47b3708.png)

## Images

**Function**: `image(fname, (x, y), embed)`

Include an image.  `fname` is the name of the file to include.  A variety of image formats are supported, but only PNG, JPEG, and SVG are guaranteed to be supported by all SVG viewers.  The upper-left corner of the image will lie at coordinates `(x, y)`.  If `embed` is `True` (the default), the image data will be embedded in the SVG file.  This results in a larger SVG file, but it can be viewed without access to the original image file.  If `embed` is `False`, the SVG file will merely reference the named file.  This results in a smaller SVG file, but it requires access to the image file.  If the image file is moved or deleted, it will no longer appear in the SVG file.  `fname` can be a URL.  In this case, `embed` must be set to `False`.

*Example*:
```Python
image('https://media.inkscape.org/static/images/inkscape-logo.png', (0, 0), embed=False)
```
![image](https://user-images.githubusercontent.com/650041/146658777-b33b9df5-a150-44a7-b26c-fc52bb04a914.png)

Clones
======

It is possible to clone a shape just like Inkscape's *Edit* → *Clone* → *Create Clone* feature.

**Function**: `clone(obj)`

Return a linked clone of an object.  Modifications made in the Inkscape GUI to the original object propagate to all clones.  (This applies only to certain modifications such as rotations, style properties, and path control-point locations.)

*Example*:
```Python
r1 = rect((100, 100), (200, 200), fill='#668000')
r2 = clone(r1, transform='translate(200, 0)')
```
![clone](https://user-images.githubusercontent.com/650041/146658774-ed2dd225-c1d2-48ee-a6ec-c911abbc284c.png)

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
![to_def](https://user-images.githubusercontent.com/650041/146658787-0294e12e-9bd4-4077-8d69-49a365af6ed3.png)

The first line of the above defines a template rectangle.  Note that `to_def` returns the object, which enables an object to be defined, converted to a definition, and assigned to a variable in a single line.  The rest of the code draws a 5×5 grid of rectangles, each with a different rotation.
