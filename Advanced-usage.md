Most users will not need the features described here, but they provide additional power to scripts.

Direct SVG access
=================

Because the Python code is invoked from within an [`inkex.EffectExtension`](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-modules.html#inkex.extensions.EffectExtension) object's `effect` method, it is possible to invoke functions from Inkscape's [core API](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-core.html).  For example, the document as a whole can be read and modified via `svg_root`, which corresponds to `self.svg` in a conventionally developed extension.

**Variable**: `svg_root` (type [`inkex.SvgDocumentElement`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.elements._svg.html))

From this, it is possible to perform a variety of queries of or transformations on the document as a whole.  The following is a simple example:

*Example*:
```Python
svg_root.title = 'My beautiful drawing'
```

That sets the document title in both a top-level [`<title>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/title) element and as a tag within the document's [`<metadata>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/metadata) block.

As a slightly more sophisticated example, the following code sets the page size to A5 paper and hides the grid:

*Example*:
```Python
svg_root.set('width', '148mm')
svg_root.set('height', '210mm')
width, height = svg_root.width, svg_root.height
svg_root.set('viewBox', '0 0 %.0f %.0f' % (width, height))
svg_root.namedview.set('showgrid', 'false')
```

Simple Inkscape Scripting additionally makes available to scripts its own extension object:

**Variable**: `extension` (type [`inkex.EffectExtension`](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-modules.html#inkex.extensions.EffectExtension))

That is, `extension` corresponds to what would be `self` in a conventionally developed extension.

*Example*:
```Python
dir = extension.svg_path()
if dir == "":
    print('The current image is not backed by a file.')
else:
    print(f'The current image can be found in {dir}.')
```

Arbitrary SVG objects
=====================

Objects created directly using Inkscape's [`inkex` API](https://inkscape.gitlab.io/extensions/documentation/) can be made available to Simple Inkscape Scripting by passing them to the `inkex_object` function:

**Function**: `inkex_object(iobj)`

*Example*:
```Python
c = inkex.Circle(cx="200", cy="200", r="50")
inkex_object(c)
```
![inkex_object](https://user-images.githubusercontent.com/650041/153736231-3530f99b-ce85-4894-b789-7ed177fc4ad4.png)

Simple Inkscape Scripting supports the complementary operation as well: retrieving the `inkex` object that underlies any of the objects created using Simple Inkscape Scripting's [[shape API|Shape construction]]:

**Method**: `get_inkex_object()`

*Example*:
```Python
p1 = path('M 61 196 C 125 132 128 263 192 196 253 132 263 263 320 200 384 128 384 256 448 195 515 131 512 256 576 192',
          stroke='purple', stroke_width=4)
p2 = duplicate(p1, stroke='magenta')
obj = p2.get_inkex_object()
obj.set('d', obj.path.rotate(15, inkex.Vector2d(61, 196)))
```
![get_inkex_object](https://user-images.githubusercontent.com/650041/153736227-49f9279a-94fc-4d26-b471-a99b3beacc04.png)

The preceding example draws two identical wavy paths, one purple and one magenta.  It extracts the [`inkex.PathElement`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.elements._polygons.html#inkex.elements._polygons.PathElement) from the latter and invokes [`rotate`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.paths.html#inkex.paths.Path.rotate) on its `path` member.  Doing so modifies all of the path commands—in contrast to attaching a rotation transform to an unmodified path.
