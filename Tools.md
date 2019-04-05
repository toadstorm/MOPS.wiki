The Tools nodes are a combination of miscellaneous utilities and low-level API nodes that are commonly used inside other MOPs nodes. You can use these low-level nodes to potentially create new MOPs nodes of your own.

## MOPs Apply Attributes
![apply attributes](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/tools/apply_attributes.gif)

Apply Attributes is the guts of most operations in MOPs. It takes packed primitives in the first input, and applies template point attributes (like those used by the Copy SOP) from the second input to the transforms of the first. The template point attributes can be applied as an additive, multiplicative, or overwrite operation to the transforms of the input packed primitives. 

Apply Attributes, by default, uses the `f@mops_falloff` point attribute of the first input to influence how much each packed primitive is affected by this transformation. A value of zero means that the primitive isn't transformed at all, and a value of 1 means it's fully affected.

Orientations are blended using spherical linear interpolation, or "slerp". This method automatically finds the shortest path between two orientations in order to smoothly blend from one to the next. This is great for avoiding common problems like gimbal lock, but it means that if you're trying to spin an object past 180 degrees, you may experience the object rotating backwards to take the shorter path. To combat this, Apply Attributes will look for a vector attribute `v@euler` on the template points, which correspond to common "XYZ" rotation values. If this attribute is provided, you must also pay attention to the Rotate Order setting in order to avoid potential gimbal lock.

You can enable "Local Space" to make the transformations happen in each primitive's own local space; that is, any transformations will be done relative to any existing rotations.

You can try to speed up operations with lots of primitives by enabling "Ignore Zero Falloff Primitives", though this can sometimes cause unexpected results.

If Copy Attributes is enabled, you can also copy any point attributes from the second input points to the packed primitives.  