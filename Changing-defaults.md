Transformations
===============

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

Styles
======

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
