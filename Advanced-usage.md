Most users will not need the features described here, but they provide additional power to scripts.

Direct SVG access
=================

Because the Python code is invoked from within an Inkscape [`GenerateExtension`](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-modules.html#inkex.extensions.GenerateExtension) object's `generate` method, it is possible to invoke functions from Inkscape's [core API](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-core.html).  For example, the document as a whole can be read and modified via `svg_root`, which corresponds to `self.svg` in a conventionally developed generate extension.

**Variable**: `svg_root` (type [`inkex.SvgDocumentElement`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.elements._svg.html))

From this, it is possible to perform a variety of queries of or transformations on the document as a whole.  The following is a simple example:

*Example*:
```Python
svg_root.set('width', '148mm')
svg_root.set('height', '210mm')
width, height = svg_root.width, svg_root.height
svg_root.set('viewBox', '0 0 %.0f %.0f' % (width, height))
svg_root.namedview.set('showgrid', 'false')
```
This sets the page size to A5 paper and hides the grid.  As a more advanced example, consider the following:

*Example*:
```Python
t = svg_root.metadata.xpath('rdf:RDF/cc:Work/dc:title')
if len(t) > 0:
    t[0].text = 'Demonstration of advanced Simple Inkscape Scripting usage'
else:
    print('No existing title element')
```

The preceding example performs an [XPath](https://en.wikipedia.org/wiki/XPath) search for the XML fragment
```XML
<rdf:RDF>
  <cc:Work>
    <dc:title></dc:title>
  </cc:Work>
</rdf:RDF>
```
within a `<metadata>`…`</metadata>` block.  If found, it inserts the text "Demonstration of advanced Simple Inkscape Scripting usage" between `<dc:title>` and `</dc:title>`.  This should be visible in the Inkscape GUI via *File* → *Document Properties…* → *Metadata*, in the Title field.  (I've found you may need to save and reload the file for Title to update in the GUI.)

A common application of `svg_root` is to iterate over all shapes the user has selected in the Inkscape GUI and perform some operation on them:

*Example*:
```Python
for iobj in svg_root.selected:
    obj = inkex_object(iobj)
    obj.rotate(uniform(-45, 45), 'center')
```

The preceding example uses `inkex_object`, described below, to convert each selected shape to a Simple Inkscape Scripting object then invokes the object's `rotate` method to rotate the shape by a random angle from −45° to +45°.

Arbitrary SVG objects
=====================

Objects created directly using Inkscape's [`inkex` API](https://inkscape.gitlab.io/extensions/documentation/) can be made available to Simple Inkscape Scripting by passing them to the `inkex_object` function:

**Function**: `inkex_object(iobj)`

*Example*:
```Python
c = inkex.Circle(cx="200", cy="200", r="50")
inkex_object(c)
```
![inkex_object](https://user-images.githubusercontent.com/650041/146660180-175ac7bb-2c8e-4df2-bd6a-144fe97ba5e5.png)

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
![get_inkex_object](https://user-images.githubusercontent.com/650041/148629510-016a6486-1671-47a8-9c63-c267cc61fa80.png)

The preceding example draws two identical wavy paths, one purple and one magenta.  It extracts the [`inkex.PathElement`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.elements._polygons.html#inkex.elements._polygons.PathElement) from the latter and invokes [`rotate`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.paths.html#inkex.paths.Path.rotate) on its `path` member.  Doing so modifies all of the path commands—in contrast to attaching a rotation transform to an unmodified path.
