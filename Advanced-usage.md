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

Arbitrary SVG objects
=====================

Objects created directly using Inkscape's core API can be made available to Simple Inkscape Scripting by passing them to the `inkex_object` function:

**Function**: `inkex_object(iobj)`

*Example*:
```Python
c = inkex.Circle(cx="200", cy="200", r="50")
inkex_object(c)
```
![inkex_object](https://user-images.githubusercontent.com/650041/146660180-175ac7bb-2c8e-4df2-bd6a-144fe97ba5e5.png)
