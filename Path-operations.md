The operations described on this page relate specifically to path objects.  See also [[Live Path Effects|Other operations#Live path effects]].

Converting shapes to paths
==========================

The following method on all [[shape objects|Shape construction]] is the Simple Inkscape Scripting equivalent of Inkscape's *Path* → *Object to Path* menu option:

**Method**: `to_path(all_curves)`

`all_curves` is an optional Boolean that defaults to `False`.  When `True`, the generated path will comprise exclusively cubic Bézier curves as opposed to lines, arcs, and quadratic Bézier curves.  Move and closepath commands will still be present.

*Example*:
```Python
circle((100, 100), 25, stroke='brown', stroke_width=5)
```
![to-path](https://user-images.githubusercontent.com/650041/148496860-0195d0d9-c68a-4136-bbe1-5b922b87985c.png)

The above is an ordinary circle.  The generated SVG code represents it with a `<circle>`:
```SVG
<circle
  cx="100" cy="100" r="25"
  style="stroke:brown;fill:none;stroke-width:5" />
```
We can convert the circle to a path with the `to_path` method:

*Example*:
```Python
circle((100, 100), 25, stroke='brown', stroke_width=5).to_path()
```
![to-path](https://user-images.githubusercontent.com/650041/148496860-0195d0d9-c68a-4136-bbe1-5b922b87985c.png)

Now, the circle is represented with an SVG `<path>` instead of an SVG `<circle>`:
```SVG
<path
  d="M 100.0 75.0 a 25.0 25.0 0 1 0 25.0 25.0 a 25.0 25.0 0 0 0 -25.0 -25.0 z"
  style="stroke:brown;fill:none;stroke-width:5" id="simp-ink-scr-173264-2" />
```

Note the use of the `a` (relative-movement elliptical arc curve) path command in the preceding SVG.  Finally, we pass `to_path` its optional `all_curves` argument:

*Example*:
```Python
circle((100, 100), 25, stroke='brown', stroke_width=5).to_path(all_curves=True)
```
![to-path](https://user-images.githubusercontent.com/650041/148496860-0195d0d9-c68a-4136-bbe1-5b922b87985c.png)

This time, the generated SVG `<path>` comprises primarily `C` (cubic Bézier curve) path commands:
```SVG
<path
  d="M 100 75 C 89.8884 75 80.7725 81.0911 76.903 90.4329 C 73.0335 99.7748 75.1724 110.528 82.3223 117.678 C 89.4723 124.828 100.225 126.967 109.567 123.097 C 118.909 119.227 125 110.112 125 100 C 125 93.3696 122.366 87.0107 117.678 82.3223 C 112.989 77.6339 106.63 75 100 75 Z"
  style="stroke:brown;fill:none;stroke-width:5" />
```

Unfortunately, at the time of this writing (Inkscape 1.1.1 and inkex 1.1.0), text objects cannot be converted to paths.  Attempts to do so will produce an `A path must contain at least one path element` error message.

Combining paths
===============

Paths can be combined by invoking a path's `append` method:

**Method**: `append(obj)`

In that call, `obj` is either another path object or a list of path objects.  Once a path object is appended it is removed from the list of objects to render in the image.  `append` returns the modified path object.

`append` is most commonly used with the even-odd fill rule to cut holes in objects.

*Example*:
```Python
c1 = circle((50, 50), 50, fill='#005500', fill_rule='evenodd').to_path()
c2 = circle((100, 50), 50).to_path()
c1.append(c2)
```
![path-append-1](https://user-images.githubusercontent.com/650041/149651177-cdc1f585-ec12-4cd7-ac20-e2f4b8aa54f6.png)

An alternative to using the even-odd fill rule is to draw outer paths in one direction (e.g., clockwise) and inner paths (holes) in the opposite direction (e.g., counterclockwise).  If a path was drawn the wrong direction it can be reversed with

**Method**: `reverse()`

which reverses the path represented by a path object.  `reverse` returns the modified path object.

*Example*:
```Python
box = rect((0, 0), (200, 100), fill='#d4aa00').to_path()
hole1 = rect((25, 25), (75, 75)).to_path()
hole2 = rect((125, 25), (175, 75)).to_path()
box.append([hole1.reverse(), hole2.reverse()])
```
![path-append-2](https://user-images.githubusercontent.com/650041/149648684-ca9c47fe-10ae-44d7-9064-fc6fec1b1299.png)
