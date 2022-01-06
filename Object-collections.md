Groups
======

Due to how "generate extensions" work, Inkscape always places the output of Simple Inkscape Scripting within a group.  It is possible to specify additional levels of grouping using

**Function**: `group([obj, …])`

where `[obj, …]` is a list of initial objects in the group and is allowed to be omitted/empty.  Like all of the objects in the [[shape API|Shape construction]], `group` accepts optional `transform`, `conn_avoid`, and *key=value* style parameters.

Additional objects can later be added to a group by invoking the `add` method on the object returned by a call to `group` and passing it either a single object or a list of objects to add:

**Method**: `add(obj)` or `add([obj, …])`

Groups are themselves objects and can be added to other groups.

*Example*:
```Python
rad = 25
evens = group()
odds = group()
fills = ['cyan', 'yellow']
for i in range(8):
    sides = i + 3
    p = regular_polygon(sides, (i*rad*3 + rad*2, 3*rad), rad, fill=fills[i%2])
    if sides%2 == 0:
        evens.add(p)
    else:
        odds.add(p)
```
![group](https://user-images.githubusercontent.com/650041/146659432-15e9c3aa-b179-418c-be65-e2e5fc75b440.png)

The preceding code draws regular polygons of an increasing number of sides.  All polygons with an even number of sides are grouped together, and all polygons with an odd number of sides are grouped together.  (Because all Simple Inkscape Scripting output is put in a single top-level group, you will need to ungroup once to access the separate even/odd-side groups.)

Layers
======

An Inkscape layer is really just a specially designated group.  Simple Inkscape Scripting provides the following function for creating layers:

**Function**: `layer(name, [obj, …])`

where `name` is the name of the new layer and `[obj, …]` is a list of initial objects to move to the layer and can be omitted/empty.

Additional objects can be added to a layer by invoking the `add` method on an object returned by a call to `layer` and passing it one or more objects to add:

**Method**: `add(obj)` or `add([obj, …])`

*Example*:
```Python
c1 = circle((width/2, height*3/4), 100, fill='red')
l2 = layer('My new layer')
c2 = circle((width/2, height/4), 100, fill='blue')
l2.add(c2)
```
![layer](https://user-images.githubusercontent.com/650041/146659433-7bfbba88-70f7-4ff3-b9e1-c16d77929542.png)

The preceding code draws a red circle on the default layer then creates a new layer called "My new layer" and adds a blue circle to it.
