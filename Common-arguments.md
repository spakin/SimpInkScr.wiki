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

Once a shape object is created, its transformation can be modified using the following methods:

**Method**: `translate((x, y), first)`

**Method**: `rotate(angle, anchor, first)`

**Method**: `scale(factor, anchor, first)`

**Method**: `skew((sx, sy), anchor, first)`

We demonstrate usage of these methods using the following base shapes:

*Example*:
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
```
![xform-base](https://user-images.githubusercontent.com/650041/149634565-e6c28d6c-646b-475f-9606-48bcb85c140b.png)

Dashed lines were added to the above to serve as a visual reference point for the transformations.

`rotate`, `scale`, and `skew` each take an optional `anchor` argument that specifies the point around which the object rotates, scales, or skews.  `anchor` can be either an (*x*, *y*) coordinate or one of the following strings:

* `c` or `center`.  Transform around the shape's center.
* `ul`.  Transform around the shape's upper-left corner.
* `ur`.  Transform around the shape's upper-right corner.
* `ll`.  Transform around the shape's lower-left corner.
* `lr`.  Transform around the shape's lower-right corner.

All such positions are computed using the shape's bounding box.  Note that at the time of this writing, Inkscape does not compute proper bounding boxes for text objects.

`anchor` defaults to `(0, 0)`.

All four transformation methods take an optional `first` parameter that, if `True`, causes the transformation to be applied *before* all existing transformations.  In the default, `False`, case, the transformation is applied *after* all existing transformations.

The `translate` method moves the shape `x` units to the right and `y` units down.

*Example*:
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.translate((50, 30))
```
![xform-xlate](https://user-images.githubusercontent.com/650041/149634644-118a9773-7556-480a-ae57-7344c06fcdc5.png)

The `rotate` method rotates the shape clockwise by a given number of degrees.

*Example* (rotation around the origin):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.rotate(30)
```
![xform-rot-o](https://user-images.githubusercontent.com/650041/149634692-f5c1f89a-cdd1-4208-afad-4f11d39d17db.png)

*Example* (rotation around an arbitrary point):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.rotate(30, (85, 25))
```
![xform-rot-pt](https://user-images.githubusercontent.com/650041/149634820-3c1751dd-105f-4f74-9f4c-d6ef7dfdf654.png)

A dot was added to the above to label the center of rotation.

*Example* (rotation around the shape's lower-left corner):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.rotate(30, 'll')
```
![xform-rot-ll](https://user-images.githubusercontent.com/650041/149634984-36683b2b-213c-494a-84c8-36cecd06b873.png)

The `scale` method multiplies the shape's size by a given factor, `factor`.  If `factor` is a 2-tuple, it scales horizontally and vertically by different factors.

*Example* (uniform scaling):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.scale(1.5)
```
![xform-scale-unif](https://user-images.githubusercontent.com/650041/149635174-eb97816d-c8d4-460b-be68-c9d4a357a77d.png)

*Example* (nonuniform scaling):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.scale((0.75, 1.5))
```
![xform-scale-xy](https://user-images.githubusercontent.com/650041/149635226-e46f5b36-bbbd-411c-8ce1-fdd09240d47e.png)

*Example* (uniform scaling relative to the shape's upper-right corner):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.scale(1.5, 'ur')
```
![xform-scale-unif-ur](https://user-images.githubusercontent.com/650041/149847445-1aa4a3ac-07c1-4abe-972a-1cef71a7a34f.png)

The `skew` method skews the shape by a given number of degrees along the *x* axis and a given number of degrees along the *y* axis.

*Example* (skew *x* only):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.skew((10, 0))
```
![xform-skew-x](https://user-images.githubusercontent.com/650041/149635344-64029612-cb3d-4584-9f35-e58754e06d67.png)

*Example* (skew *y* only):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.skew((0, 10))
```
![xform-skew-y](https://user-images.githubusercontent.com/650041/149635380-a1ae880f-b231-4c13-a5d8-51ef62a173a6.png)

*Example* (skew *y* only, with the skewing anchored at the shape's lower-right corner):
```Python
blue = rect((90, 0), (170, 50), fill='#55ddff')
red = rect((0, 0), (80, 50), fill='#ff5555')
red.skew((0, 10), 'lr')
```
![xform-skew-y-lr](https://user-images.githubusercontent.com/650041/149849219-febadf7f-0aa6-44ec-be8e-3cc0f102197f.png)

An alternative to the `translate`, `rotate`, `scale`, and `skew` method is the following property, which can be both read and assigned:

**Property**: `transform` (type [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html))

For convenience, a string assigned to `transform` will be converted automatically to an `inkex.Transform`.  The following examples present equivalent means for drawing a rectangle around the origin then rotating it by 30° and translating it to the center of the page:

*Example* (providing a string for the `transform` argument):
```Python
rect((-200, -200), (200, 200), fill='#d7f4ee',
     transform='translate(%g, %g) rotate(30)' % (width/2, height/2))
```
![transform-property](https://user-images.githubusercontent.com/650041/146659262-f4add0f1-5c4c-44d2-a45c-9cde43cfac3e.png)

*Example* (assigning a string to the `transform` property):
```Python
r = rect((-200, -200), (200, 200), fill='#d7f4ee')
r.transform = 'translate(%g, %g) rotate(30)' % (width/2, height/2)
```

*Example* (invoking methods on the `transform` property):
```Python
r = rect((-200, -200), (200, 200), fill='#d7f4ee')
r.transform = r.transform.add_translate(width/2, height/2)
r.transform = r.transform.add_rotate(30)
```

Note that transformations are applied left-to-right.  Therefore, even though the above invokes `add_translate` before `add_rotate`, the effect is first to rotate the rectangle then translate it.

*Example* (applying `inkex.Transform`s to the existing `transform` property):
```Python
r = rect((-200, -200), (200, 200), fill='#d7f4ee')
r.transform = inkex.Transform('rotate(30)') * r.transform
r.transform = inkex.Transform('translate(%g, %g)' % (width/2, height/2)) * r.transform
```
With explicit use of the `*` operator, transformations can be specified in the order they will be applied, as in the above.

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

Once a shape object is created, its style can be read and modified via the following method:

**Method**: `style(key=value, …)`

The *key=value* arguments are as one would pass to a shape-creation function.  `style` returns the shape's current style as a Python `dict`.  Passing no arguments to `style` is also allowed and is useful for reading a shape's style without modifying it.

The following examples present equivalent means of applying a style to a shape object:

*Example* (specifying the complete style when creating the object):
```Python
polygon([(16, 16), (16, 112), (64, 80), (112, 112), (112, 16), (64, 48)],
        fill='#c8377a', stroke_width=3)
```
![style-method](https://user-images.githubusercontent.com/650041/148693372-797246cc-de4c-4d65-8252-7c67c7c7e557.png)

*Example* (specifying the complete style after creating the object):
```Python
p = polygon([(16, 16), (16, 112), (64, 80), (112, 112), (112, 16), (64, 48)])
p.style(fill='#c8377a', stroke_width=3)
```

*Example* (specifying the style in multiple steps after creating the object):
```Python
p = polygon([(16, 16), (16, 112), (64, 80), (112, 112), (112, 16), (64, 48)])
p.style(fill='#c8377a')
p.style(stroke_width=3)
```

The `style` method can be used to copy a style from one object to another:

*Example* (copying a style):
```Python
# First object
down = -3*pi/2
a = arc((75, 75), 50, (down + pi/5, down - pi/5), arc_type='chord',
        stroke='#677821', fill='#abc837', stroke_width=3)

# Second object, which copies the first object's style
path([Move(224, 112),
      Curve(176,64, 192,32, 256,32),
      Curve(320,32, 336,64, 288,112),
      ZoneClose()],
     **a.style())
```
![style-copy](https://user-images.githubusercontent.com/650041/148694339-0f687d9d-0d1d-4d83-8247-344fc9c9d048.png)

Because the `style` method returns a `dict`, it is easy to alter the style before applying it:

*Example* (copying and modifying a style):
```Python
# First object
down = -3*pi/2
a = arc((75, 75), 50, (down + pi/5, down - pi/5), arc_type='chord',
        stroke='#677821', fill='#abc837', stroke_width=3)

# Second object, which copies the first object's style but triples the
# stroke width
sty = a.style()
sty['stroke_width'] *= 3
path([Move(224, 112),
      Curve(176,64, 192,32, 256,32),
      Curve(320,32, 336,64, 288,112),
      ZoneClose()],
     **sty)
```
![style-modify](https://user-images.githubusercontent.com/650041/148694459-34165384-d0bb-465d-80fd-65fa8a1719e6.png)
