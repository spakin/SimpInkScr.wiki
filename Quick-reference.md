This page serves as a quick reference for all of Simple Inkscape Scripting's functions, object methods, variables, and properties.  Each is shown with its arguments or data type and is formatted as a hyperlink to a page providing details and examples.

Functions
=========

* [`align`](Modifying-existing-objects#aligning-shapes)`([obj, …], alignment, anchor, transform)`
* [`all_layers`](Object-collections#layers)`()`
* [`all_pages`](Document-layout#page-creation-and-examination)`()`
* [`all_shapes`](Modifying-existing-objects#acquiring-lists-of-shapes)`()`
* [`apply_action`](Other-features#inkscape-actions)`(action, [obj])`
* [`apply_path_operation`](Path-operations#applying-path-operations)`(op, [obj, …])`
* [`arc`](Shape-construction#arcs)`((cx, cy), (rx, ry), (ang1, ang2), arc_type)`
* [`circle`](Shape-construction#circles-and-ellipses)`((cx, cy), radius)`
* [`clip_path`](Common-arguments#clipping-paths)`(obj, clip_units)`
* [`clone`](Copying-objects#clones)`(obj)`
* [`connector`](Shape-construction#connectors)`(obj1, obj2, ctype, curve)`
* [`duplicate`](Copying-objects#duplicates)`(obj)`
* [`ellipse`](Shape-construction#circles-and-ellipses)`((cx. cy), (rx, ry))`
* [`filter_effect`](Effects#filters)`(name, pt1, pt2, filter_units, primitive_units, auto_region)`
* [`foreign`](Advanced-usage#foreign-xml)`((x1, y1), (x2, y2), xml)`
* [`grid`](User-interface#grids)`(param=value, …)`
* [`group`](Object-collections#groups)`([obj, …])`
* [`guide`](User-interface#guides)`((x, y), angle, color, label)`
* [`hyperlink`](Other-features#hyperlinks)`(objs, href, title, target, mime_type)`
* [`image`](Shape-construction#images)`(fname, (x, y), embed)`
* [`inkex_object`](Advanced-usage#arbitrary-svg-objects)`(iobj)`
* [`layer`](Object-collections#layers)`(name, [obj, …])`
* [`line`](Shape-construction#lines)`((x1, y1), (x2, y2))`
* [`linear_gradient`](Effects#gradients)`(pt1, pt2, repeat, gradient_units, template)`
* [`marker`](Effects#markers)`(obj, (x, y), orient, marker_units, view_box)`
* [`mask`](Common-arguments#masks)`(obj, mask_units)`
* [`objects_from_svg_file`](Other-features#importing-external-svg-objects)`(file, keep_layers)`
* [`page`](Document-layout#page-creation-and-examination)`(name, pos, size)`
* [`path`](Shape-construction#paths)`([elt, …])`
* [`path_effect`](Effects#live-path-effects)`(name, key=value, …)`
* [`polygon`](Shape-construction#polygons)`([(x1, y1), (x2, y2), …, (xn, yn)])`
* [`polyline`](Shape-construction#lines)`([(x1, y1), (x2, y2), …, (xn, yn)])`
* [`pop_defaults`](Changing-defaults#saving-and-restoring)`()`
* [`print`](Other-features#debug-output)`(s, …)`
* [`push_defaults`](Changing-defaults#saving-and-restoring)`()`
* [`radial_gradient`](Effects#gradients)`(center, radius, focus, fr, repeat, gradient_units, template)`
* [`randcolor`](Other-features#random-color-generation)`([values, …], [space])`
* [`rect`](Shape-construction#rectangles)`((x1, y1), (x2, y2), round)`
* [`regular_polygon`](Shape-construction#polygons)`(sides, (cx, cy), radius, angle, round, random)`
* [`save_file`](Other-features#saving-the-current-document-to-a-file)`(file)`
* [`selected_shapes`](Modifying-existing-objects#acquiring-lists-of-shapes)`()`
* [`star`](Shape-construction#polygons)`(sides, (cx, cy), (rt, rb), (angt, angb), round, random)`
* [`style`](Changing-defaults#styles)`(key=value, …)`
* [`text`](Shape-construction#text)`(msg, (x, y), obj)`
* [`transform`](Changing-defaults#transformations)`(t)`
* [`z_sort`](Modifying-existing-objects#changing-stacking-order)`([obj, …])`

While not listed in the above, all shape-creation functions also accept a `transform` argument, which takes either a string or an `inkex` `Transform` object; a `conn_avoid` Boolean argument; and a `clip_path` object argument.  Any trailing *key=value* arguments update the object's style.  Underscores in *key* are converted to dashes.  See [[Common arguments]] for details.

Methods
=======

* [`add`](Effects#filters)`(ftype, key=value, …)`
* [`add_stop`](Effects#gradients)`(ofs, color, opacity)`
* [`add_text`](Shape-construction#text)`(msg, (x, y))`
* [`align_to_page`](User-interface#grids)`(anchor)`
* [`all_shapes`](Document-layout#page-creation-and-examination)`([strict])`
* [`animate`](Animation)`(objs, duration, begin_time, key_times, repeat_count, repeat_time, keep, interpolation, path, path_rotate, at_end, attr_filter)`
* [`append`](Path-operations#combining-paths)`(obj)`
* [`apply_path_effect`](Effects#live-path-effects)`(lpe)`
* [`bounding_box`](Document-layout#viewbox-access)`()`
* [`bounding_box`](Document-layout#page-creation-and-examination)`()`
* [`bounding_box`](Other-features#object-bounding-boxes)`()`
* [`get_id`](Advanced-usage#arbitrary-svg-objects)`()`
* [`get_inkex_object`](Advanced-usage#arbitrary-svg-objects)`()`
* [`get_parent`](Object-collections#groups)`()`
* [`get_size_by_name`](Document-layout#viewport-access)`(name, landscape)`
* [`remove`](Modifying-existing-objects#removing-an-existing-object)`()`
* [`resize_by_name`](Document-layout#resizing-both-the-viewport-and-viewbox)`(name, landscape)`
* [`resize_to_content`](Document-layout#resizing-both-the-viewport-and-viewbox)`([obj, …])`
* [`reverse`](Path-operations#combining-paths)`()`
* [`rotate`](Modifying-existing-objects#applying-individual-transformations)`(angle, anchor, first)`
* [`rotate_path`](Modifying-existing-objects#transforming-a-path)`(angle, anchor)`
* [`scale`](Modifying-existing-objects#applying-individual-transformations)`(factor, anchor, first)`
* [`scale_path`](Modifying-existing-objects#transforming-a-path)`(factor, anchor)`
* [`skew`](Modifying-existing-objects#applying-individual-transformations)`((sx, sy), anchor, first)`
* [`skew_path`](Modifying-existing-objects#transforming-a-path)`((sx, sy), anchor)`
* [`style`](Modifying-existing-objects#altering-a-shapes-style)`(key=value, …)`
* [`svg`](Other-features#debug-output)`(xmlns, pretty_print)`
* [`svg_get`](Modifying-existing-objects#svg-level-attribute-modifications)`(attr, as_str)`
* [`svg_set`](Modifying-existing-objects#svg-level-attribute-modifications)`(attr, val)`
* [`to_def`](Copying-objects#clones)`()`
* [`to_path`](Path-operations#converting-shapes-to-paths)`(all_curves)`
* [`translate`](Modifying-existing-objects#applying-individual-transformations)`((x, y), first, relocate)`
* [`translate_path`](Modifying-existing-objects#transforming-a-path)`((x, y))`
* [`ungroup`](Object-collections#groups)`()` or `ungroup(obj)` or `ungroup([obj, …])`
* [`unremove`](Modifying-existing-objects#removing-an-existing-object)`()`
* [`z_order`](Modifying-existing-objects#changing-stacking-order)`(target, n)`

Variables
=========

* [`canvas`](Document-layout#canvas-dimensions) (type `SimpleCanvas`)
* [`extension`](Advanced-usage#direct-svg-access) (type [`inkex.EffectExtension`](https://inkscape-extensions-guide.readthedocs.io/en/latest/inkex-modules.html#inkex.extensions.EffectExtension))
* [`grids`](User-interface#grids) (type `list`)
* [`gui`](User-interface#window-attributes) (type `SimpleUserInterface`)
* [`guides`](User-interface#guides) (type `list`)
* [`metadata`](Metadata) (type `SimpleMetadata`)
* [`script_filename`](Other-features#source-filename) (type `str`)
* [`svg_root`](Advanced-usage#direct-svg-access) (type [`inkex.SvgDocumentElement`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.elements._svg.html))
* [`user_args`](Running#command-line-execution) (type `[string]`)

Properties
==========

* [`angle`](User-interface#guides) (type `float`)
* [`color`](User-interface#guides) (type `str`)
* [`contributors`](Metadata) (type `str`)
* [`coverage`](Metadata) (type `str`)
* [`creator`](Metadata) (type `str`)
* [`date`](Metadata) (type [`datetime.datetime`](https://docs.python.org/3/library/datetime.html#datetime-objects))
* [`description`](Metadata) (type `str`)
* [`draw_with`](User-interface#grids) (type `str`)
* [`enabled`](User-interface#grids) (type `bool`)
* [`height`](Document-layout#viewbox-access) (type `float`)
* [`height`](Document-layout#page-creation-and-examination) (type `float`)
* [`identifier`](Metadata) (type `str`)
* [`keywords`](Metadata) (type `[str]`)
* [`label`](User-interface#guides) (type `str`)
* [`language`](Metadata) (type `str`)
* [`license`](Metadata) (type `str` or `dict`)
* [`major_color`](User-interface#grids) (type [`inkex.Color`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.colors.color.html#inkex.colors.color.Color))
* [`major_freq`](User-interface#grids) (type `int`)
* [`minor_color`](User-interface#grids) (type [`inkex.Color`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.colors.color.html#inkex.colors.color.Color))
* [`origin`](User-interface#grids) (type `tuple`)
* [`position`](User-interface#guides) (type `tuple`)
* [`publisher`](Metadata) (type `str`)
* [`raw_date`](Metadata) (type `str`)
* [`relation`](Metadata) (type `str`)
* [`rights`](Metadata) (type `str`)
* [`snap`](User-interface#grids) (type `str`)
* [`source`](Metadata) (type `str`)
* [`spacing`](User-interface#grids) (type `tuple`)
* [`tag`](Modifying-existing-objects#acquiring-lists-of-shapes) (type `str`)
* [`title`](Metadata) (type `str`)
* [`transform`](Modifying-existing-objects#replacing-the-entire-transformation) (type [`inkex.Transform`](https://inkscape.gitlab.io/extensions/documentation/source/inkex.transforms.html#inkex.transforms.Transform))
* [`true_height`](Document-layout#viewport-access) (type `float` or `str`)
* [`true_width`](Document-layout#viewport-access) (type `float` or `str`)
* [`type`](User-interface#grids) (type `str`)
* [`units`](User-interface#grids) (type `str`)
* [`viewbox`](Document-layout#viewbox-access) (type `[float]`)
* [`viewbox`](Document-layout#page-creation-and-examination) (type `[float]`)
* [`visible`](User-interface#grids) (type `bool`)
* [`width`](Document-layout#viewbox-access) (type `float`)
* [`width`](Document-layout#page-creation-and-examination) (type `float`)
