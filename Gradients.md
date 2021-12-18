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
