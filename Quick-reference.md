Simple Inkscape Scripting makes available the following Python functions for creating Inkscape objects:

* `circle(center, radius)`
* `ellipse(center, radii)`
* `rect(ul, lr. [round])`
* `line(pt1, pt2)`
* `polyline(pts)`
* `polygon(pts)`
* `regular_polygon(sides, center, radius, [ang], [round], [random])`
* `star(sides, center, (rt, rb), [(angt, angb)], [round], [random])`
* `arc(center, radii, (ang1, ang2), [arc_type])`
* `path(elts)`
* `connector(obj1, obj2, [ctype], [curve])`
* `text(msg, base, [obj])`
* `more_text(msg, [base])`
* `image(fname, ul, [embed])`
* `clone(obj)`
* `group([obj, …])`
* `layer(name, [obj, …])`
* `inkex_object(iobj)`

Each of the above functions returns a Simple Inkscape Scripting object.

The extension further makes available the following functions:

* `style(key=val, …)`
* `transform(tr)`
* `filter_effect([name], [pt1], [pt2], [f_units], [p_units])`
* `linear_gradient([pt1], [pt2], [repeat], [gradient_units], [template])`
* `radial_gradient([center], [radius], [focus], [fr], [repeat], [gradient_units], [template])`
* `path_effect(name, key=val, …)`
* `hyperlink([obj, …], href, [title], [target], [mime_type])`

**Notation**: Parentheses indicate a tuple.  Square brackets indicate an optional parameter.  Ellipses indicate optional repetition.

**Argument types**: `center`, `ul`, `lr`, `pt1`, `pt2`, `base`, and `focus` are (*x*, *y*) coordinates, expressed as 2-tuples.  `pts` is a list of (*x*, *y*) coordinates.  `radius`, `rt`, `rb`, `ang`, `angt`, `angb`, `ang1`, `ang2`, `round`, `random`, `curve`, and `fr` are floating-point numbers, although `round` can also be a tuple of two floating-point numbers as an argument to `rect`.  `radii` is either a 2-tuple of floating-point numbers or a single floating-point number, in which case the same value is used for both the *x* and *y* directions.  `sides` is an integer.  `val` is either a string or a floating-point number.  `elts` is a list of strings, floating-point numbers, or `inkex` path constructors.  `key`, `msg`, `name`, `fname`, `arc_type`, `ctype`, `f_units`, `p_units`, `repeat`, `title`, `target`, and `mime_type` are strings, but `arc_type` must be either `arc`, `slice`, or `chord`; `ctype` must be either `polyline` or `orthogonal`; `f_units`, `p_units`, and `gradient_units` must be either `objectBoundingBox` or `userSpaceOnUse`; `repeat` must be either `none`, `reflected`, or `direct`; target is typically one of `_self`, `_parent`, `_top`, or `_blank`; and `mime_type` should be a recognized MIME media type.  `tr` can be either a string or an `inkex` `Transform` object.  `embed` is a Boolean.  `obj`, `obj1`, and `obj2` are objects returned from any of the functions listed above.  `objs` is a list of such objects.  `template` is an object returned by either `linear_gradient` or `radial_gradient`.  `iobj` is an arbitrary object created using Inkscape's core API.

**Common arguments**: Each function also accepts a `transform` argument, which takes either a string or an `inkex` `Transform` object; a `conn_avoid` Boolean argument; and a `clip_path` object argument.  Any trailing *key=value* arguments update the object's style.  Underscores in *key* are converted to dashes.

See the [main wiki page](https://github.com/spakin/SimpInkScr/wiki) for more detailed documentation.
