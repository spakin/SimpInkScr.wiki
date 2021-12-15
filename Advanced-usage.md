Most users will not need the features described here, but they provide additional power to scripts.

Filter effects
--------------

Simple Inkscape Scripting provides a simplified means of applying SVG filters to objects.  Even so, their usage requires understanding of a number of concepts.  These are described in detail in the W3C working draft, "[Filter Effects Module Level 1](https://www.w3.org/TR/filter-effects-1/#FilterElement)".  In essence, a *filter element* comprises a number of *filter primitives* organized in a directed acyclic graph (DAG).  The input to a filter primitive defaults to the previously added primitive but can be specified explicitly or can be a special string such as `SourceGraphic` to refer to the source object.

In Simple Inkscape Scripting, a filter is created with the `filter_effect` function:

**Function**: `filter_effect(name, pt1, pt2, filter_units, primitive_units)`

All arguments are optional.  `name` is a human-readable name for the effect that is displayed in Inkscape's filter editor.  `pt1` and `pt2` are tuples indicating the upper-left and lower-right corners of a rectangle to which the filter applies.  `filter_units` alters the coordinate system used by `pt1` and `pt2` and must be either `objectBoundingBox` (the default) or `userSpaceOnUse`.  With `objectBoundingBox` coordinates, `(0, 0)` represents the upper-left corner of the shape, and `(1, 1)` represents the lower-right corner of the target shape.  `primitive_units` alters the coordinate system used by filter primitives.  It must also be either `objectBoundingBox` or `userSpaceOnUse` (the default).

Trailing *key=value* arguments are treated as style parameters.  Use `_` instead of `-` in *key*.  For example, write `color_interpolation_filters='sRGB'` to represent the SVG style `color-interpolation-filters:sRGB`.  Default styles specified using the `style` function (see [Styles](#styles)) are ignored.

The function returns a filter object that provides the following method:

**Method**: `add(ftype, key=val, …)`

The `add` method adds a filter primitive to the filter and returns a primitive object.  `ftype` is one of the predefined SVG filter primitives minus the `fe` prefix: `Composite`, `GaussianBlur`, `Flood`, etc.  Primitives that require sub-primitives (e.g., `Merge`, which requires `MergeNode`s) are not yet supported.

The remaining arguments specify the parameters as defined in the Filter Effects specification with a few small changes:

1. `src1` should be used instead of `in`, and `src2` should be used instead of `in2`.  This is for two reasons: `in` is a Python keyword and can't be used conveniently; and `src1`/`src2` are smart about accepting either strings (e.g., `SourceGraphic`) or objects returned from previous calls to `add`.

2. Because of the preceding change, `result` is not needed.  It is cleaner to pass an object directly to `src1`/`src2` instead of assigning a `result` name and using that name as an input string.

3. All occurrences of `_` in a key are replaced by `-`.  For example, `flood_color='black'` produces an attribute of `flood-color='black'`.

4. Unlike raw SVG, the value does not have to be a string.  Numbers and sequences of strings/numbers are also acceptable.

*Example*:
```Python
blur = filter_effect('Make Blurry')
blur.add('GaussianBlur', stdDeviation=10, edgeMode='duplicate')
circle((width/2, height/2), 100, fill='yellow', stroke='black',
       stroke_width=5, filter=blur)
```
The preceding example defines `blur` as a filter that applies an SVG Gaussian-blur primitive then applies this to a yellow circle.

*Example*:
```Python
in_out = filter_effect('In and Out')
in_out.add('GaussianBlur', src1='SourceAlpha', stdDeviation=4)
ofs = in_out.add('Offset', dx=5, dy=5)
in_out.add('Composite', src1='SourceGraphic', src2=ofs, operator='xor')

edge = 300
rect(((width - edge)/2, (height - edge)/2),
     ((width + edge)/2, (height + edge)/2),
     fill='#a02c2c', stroke='black', stroke_width=5,
     filter=in_out)
```
The preceding example mimics Inkscape's *Filters* → *Shadows and Glows* → *In and Out* filter.  Note that the third line does not specify a source so it applies its primitive, `Offset`, to the result of the previous primitive.  It also assigns a name, `ofs`, to the returned object, and this is used as a source to the `Composite` primitive in the subsequent line.

Arbitrary SVG objects
---------------------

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

Objects created directly using Inkscape's core API can be made available to Simple Inkscape Scripting by passing them to the `inkex_object` function:

**Function**: `inkex_object(iobj)`

*Example*:
```Python
c = inkex.Circle(cx="200", cy="200", r="50")
inkex_object(c)
```
