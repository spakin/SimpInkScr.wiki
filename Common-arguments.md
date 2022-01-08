Transformations
===============

All of the functions presented under [[Shape construction]] and [[Copying objects]] accept an additional `transform` parameter.  `transform` takes either a string representing an [SVG transform](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) (`rotate`, `scale`, etc.) or a [`Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.Transform) object and applies that transform to the object.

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
![transform-command](https://user-images.githubusercontent.com/650041/146659206-08237854-dd88-420a-b974-ba3b8b489093.png)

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

*Example* (assigning inkex.Transforms to the `transform` property):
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
![style](https://user-images.githubusercontent.com/650041/146659366-a78f70a8-16da-441e-96fa-9222fd21f0cf.png)

In the above, the stroke style is set once and inherited by all of the rectangles, which specify only a fill color.
