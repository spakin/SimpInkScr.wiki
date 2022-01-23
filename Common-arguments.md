Transformations
===============

All of the functions presented under [[Shape construction]] and [[Copying objects]] accept an additional `transform` parameter.  `transform` takes either a string representing an [SVG transform](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) (`rotate`, `scale`, etc.) or an [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.Transform) object and applies that transform to the object.

*Example* (original shape):
```Python
text('Transform', (width/2, height/2),
     font_family='URW Bookman, serif',
     font_weight='bold',
     font_size=24*pt,
     text_align='center',
     text_anchor='middle',
     fill='#003380')
```
![xform-text](https://user-images.githubusercontent.com/650041/149635834-0b42870e-a8df-487c-a96c-64957a8e7fd3.png)

*Example* (rotated then translated):
```Python
text('Transform', (width/2, height/2),
     transform='translate(%.5f, %.5f) rotate(-15, %.5f, %.5f)' % (30*pt, -12*pt, width/2, height/2),
     font_family='URW Bookman, serif',
     font_weight='bold',
     font_size=24*pt,
     text_align='center',
     text_anchor='middle',
     fill='#003380')
```
![xform-text-xl-rot](https://user-images.githubusercontent.com/650041/149635835-695f2600-df47-4d06-b745-a4c23c0f6e3c.png)

*Example* (same as above but using an `inkex.Transform` instead of a string):
```Python
tr = inkex.Transform()
tr.add_translate(30*pt, -12*pt)
tr.add_rotate(-15, width/2, height/2)
text('Transform', (width/2, height/2),
     transform=tr,
     font_family='URW Bookman, serif',
     font_weight='bold',
     font_size=24*pt,
     text_align='center',
     text_anchor='middle',
     fill='#003380')
```

Connector avoidance
===================

All of the functions presented under [[Shape construction]] and [[Copying objects]] accept an additional `conn_avoid` parameter.  `conn_avoid` takes a Boolean argument.  If `True`, connectors created with `connector` will route around the shape.  If `False` (the default), connectors will ignore the shape and route through it.

*Example*:
```Python
r1 = rect((100, 0), (150, 50), fill='#fff6d5')
r2 = rect((200, 400), (250, 450), fill='#fff6d5')
connector(r1, r2, ctype='orthogonal', curve=100)
circle((225, 225), 25, fill='red', conn_avoid=True)
```
![conn_avoid](https://user-images.githubusercontent.com/650041/146659297-7b059515-9294-4d53-9a5c-1a0e6768389a.png)

Clipping paths
==============

All of the functions presented under [[Shape construction]] and [[Copying objects]] accept an
additional `clip_path` parameter, which specifies an object to use as
a clipping path.  This object is normally created using the
following function, also called `clip_path`:

**Function**: `clip_path(obj, clip_units)`

`obj` is an object created using any of the [[Shape construction]] and [[Copying objects]] functions and that defines the shape of the clipping path.  `obj` ceases being visible once passed to `clip_path`.  The optional `clip_units` parameter must be either `userSpaceOnUse` (the default) or `objectBoundingBox` and specifies whether the coordinates used in `obj` should represent absolute coordinates or coordinates relative to the target object's bounding box, scaled to (0, 0)–(1, 1).

*Example*:
```Python
c = circle((200, 200), 225)
cp = clip_path(c)
rect((0, 0), (400, 400), clip_path=cp, stroke_width=20, fill='#ffcc00')
```
![clip_path](https://user-images.githubusercontent.com/650041/146659328-515f674b-1e80-4cfa-9750-2e02ed59adf2.png)

The preceding example clips a rectangle to a circular clipping path.  The first line defines a circle, `c`.  The second line converts `c` to a clipping path, `cp`.  The third line draws a rectangle, specifying `cp` as its clipping path.  As a result, only the parts of the rectangle that lie within `c` are visible.

For convenience, a shape function's `clip_path` parameter can accept a shape object that was *not* constructed using the `clip_path` function.  In this case, the `clip_path` function will be invoked implicitly and with default arguments.

Styles
======

Trailing *key=value* arguments passed to any of the functions presented under [[Shape construction]] and [[Copying objects]] are treated as style parameters.  Use `_` instead of `-` in *key*.  For example, write `stroke_width=2` to represent the SVG style `stroke-width:2`.

*Example*:
```Python
polyline([(64,128), (320,64), (384,128), (640, 64)],
         stroke='#005544',
         stroke_width=32,
         stroke_linecap='round',
         stroke_linejoin='round',
         stroke_dasharray=[32, 32, 64, 32])
```
![style-args](https://user-images.githubusercontent.com/650041/148668879-86a6cd05-bd34-43a2-9a69-e054b52f40fa.png)

Simple Inkscape Scripting is smart about converting Python data types to strings, which are the required type for SVG attributes.  For example, in the preceding code, the integer `32` is converted automatically to the SVG string `"32"`, and the list `[32, 32, 64, 32]` is converted automatically to the SVG string `"32 32 64 32"`.
