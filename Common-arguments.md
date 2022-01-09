Transformations
===============

All of the functions presented under [[Shape construction]] and [[Copying objects]] accept an additional `transform` parameter.  `transform` takes either a string representing an [SVG transform](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) (`rotate`, `scale`, etc.) or a [`Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.Transform) object and applies that transform to the object.

Once a shape object is created, its transformation can be read and modified via the object's `transform` property:

**Property**: `transform` (type [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html))

One limitation is that modifications to `transform` have no effect on an object once it is made into a clipping path (see [Clipping paths](#clipping-paths)).

For convenience, a string assigned to `transform` will be converted automatically to an [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html).  The following examples present equivalent means for drawing a rectangle around the origin then rotating it by 30° and translating it to the center of the page:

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
r.transform.add_translate(width/2, height/2)
r.transform.add_rotate(30)
```
Note that transformations are applied left-to-right.  Therefore, even though the above invokes `add_translate` before `add_rotate`, the effect is first to rotate the rectangle then translate it.

*Example* (assigning `inkex.Transform`s to the `transform` property):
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
