Groups
======

Objects can be grouped together with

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
![group](https://user-images.githubusercontent.com/650041/153736228-0df8b3ef-a690-462b-b2b6-0d016967045b.png)

The preceding code draws regular polygons of an increasing number of sides.  All polygons with an even number of sides are grouped together, and all polygons with an odd number of sides are grouped together.

An existing group can be completely or partially ungrouped by invoking its `ungroup` method:

**Method**: `ungroup()` or `ungroup(obj)` or `ungroup([obj, …])`

This method on a [[group|Object collections#groups]] releases an object or a list of objects from the group and returns it/them to the document's top level.  The first form releases all objects from the group and is analogous to Inkscape's *Object* → *Ungroup* operation.  The second and third forms release a subset of objects from the group and are analogous to Inkscape's *Object* → *Pop Selected Objects out of Group* operation.  In any case in which the group is empty after an `ungroup` invocation, the group itself is deleted.

All forms of `ungroup` return a list of the objects that were released from the group.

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
![layer](https://user-images.githubusercontent.com/650041/153736232-283b195b-df25-47b2-86c2-ab6c756b4900.png)

The preceding code draws a red circle on the default layer then creates a new layer called "My new layer" and adds a blue circle to it.
