# Falloffs and Transform Tweaks

The [MOPs Transform Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-transform-modifier) and [MOPs Apply Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-apply-attributes) alone are already very capable of doing plenty of complex transformations by themselves, but there's a few other nodes in MOPs that you'll want to cozy up to in order to make your basic transform operations a bit easier.

## Falloffs

[Falloffs](https://github.com/toadstorm/MOPS/wiki/Falloffs) are a whole category of nodes in MOPs that are designed to scale the effect of other nodes in MOPs. Apply Attributes and many of MOPs' [Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers) nodes rely on Falloffs for creating visually interesting effects. They're very versatile little nodes that can have broad applications throughout Houdini, not just in MOPs.

At their core, all MOPs Falloff nodes are doing is setting a single float-type point attribute: by default, `@mops_falloff`. The attribute value is typically from 0 to 1, and is defined by various patterns and functions depending on the type of Falloff node: noise functions, signed distance fields, projected textures, audio signals, and more. That 0 to 1 value is understood by MOPs to mean "how much do I blend in this effect?" If you think of MOPs Apply Attributes like a blend shape, the Falloff value is the weight of the blend, per-primitive.

![falloff basic](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/falloff_basic.gif)

*A [MOPs Shape Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-shape-falloff) animated across some instances. The Falloff scales a MOPs Transform downstream. Example file: [falloff_basic.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/falloff_basic.hip)*

Falloffs allow you to create complex animations with simple gestures. Some of the built-in Falloff nodes are very simple, like [MOPs Plain Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-plain-falloff), and others are a bit more complex, like [MOPs Object Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-object-falloff), which uses objects or volumes to determine falloff values, or [MOPs Spread Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-spread-falloff), which is a sneaky way of getting a typical "infection solver" effect without having to actually run a simulation. The animation below is fully procedural!

![falloff spread](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/falloff_spread.gif)

*"I don't feel so good..." Example file [falloff_spread.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/falloff_spread.hip)*

There's two **very important** things to note about about MOPs Falloff nodes. One: you can easily make your own Falloffs in VEX or VOPs just by binding any floating point value you like to `@mops_falloff`. Two: you can use MOPs Falloff nodes to output any point attribute you like. The "Falloff Attribute" parameter defaults to "mops_falloff", but you can modify this to leverage all the convenient falloff functions in MOPs to mess with any other function in Houdini that uses attributes (i.e., most of them). For example, the PolyExtrude SOP is perfectly happy to accept attributes to modify the output.

![falloff extrude](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/falloff_extrude.gif)

*Animating a MOPs Shape Falloff that drives the `zscale` parameter of a PolyExtrude SOP. Example file: [falloff_extrude.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/falloff_extrude.hip)*

The only other Falloff node that's a little different from the rest is [MOPs Transform Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-transform-falloff). You might have noticed that many (but not all) Falloff nodes have a second optional input... if that second input is labeled to accept a Falloff Transform, you can use a MOPs Transform Falloff to act as an additional transformation on top of the existing transform controls in the Falloff node. This makes it easy to offset the "pivot" of a Falloff's transformations, or to link several Falloff animations together with a single node instead of keying them all individually.

![falloff transform](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/falloff_transform.gif)

*Using a Falloff Transform to offset the pivot point of a rotating MOPs Shape Falloff. Example file: [falloff_transform.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/falloff_transform.hip)*

## MOPs Align

[MOPs Align](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-align) (also called MOPs Pivot) modifies the pivot points of your packed primitives. There's presets to align the pivots to different ends of the bounding box (like -Y, +Z, etc) so you generally don't have to worry about dialing in any numbers.

![pivots align](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/pivots_align.gif)

*Aligning various pivots to their bounding boxes' Y-minimum. Example file: [pivots.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/pivots.hip)*

MOPs Align also allows you to arbitrarily set any pivot point you like, and it can do it without actually moving the primitives themselves. This is great for setting up more complex transformation behaviors. You can define the pivot either as an offset relative to the existing pivot, or even as an absolute pivot point in world or local space. Mixing up pivots in between transformations is a great way to get complex-looking behavior for cheap!

![pivots custom](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/pivots_custom.gif)

*Messing around with pivots to create interesting behavior. You can see the pivots sliding out and then back to the centroids. Example file: [pivots.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/pivots.hip)*

## MOPs Reorient

Another handy tool for handling some trickier transformation problems is [MOPs Reorient](https://github.com/toadstorm/MOPS/wiki/Tools#mops-reorient). When objects in Houdini are initially packed, their orientation is the default "identity" transform. Normally this isn't a problem, but if you want your objects to have a sense of "forward" or "up" that isn't the default, you're stuck trying to figure out pre-transforms or unpacking and modifying the underlying geometry. 

MOPs Reorient solves this by creating a special point attribute, `p@mops_orient`, that [MOPs Apply Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-apply-attributes) recognizes and uses as an offset to the transform intrinsic. You can either use existing point attributes to define the new orientation, or transfer the orientation from other geometry. In the example below, the pig head geometry has been shattered and converted to packed primitives. On the left is a transformation along the local Z-axis, modulated by a noise function. They're all moving in the same direction. If we wanted them to move "outward", meaning in the direction of the original pig head's surface normals before the shatter, we can use MOPs Reorient to sample the normals of the source geometry and use them to create a new orientation for the packed primitives, without visibly moving them. The image on the right shows the exact same movement along Z, but now reoriented to the source.

Default Orient | MOPs Reorient
-------------- | -------------
![reorient off](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/reorient_off.gif) | ![reorient on](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/reorient_on.gif)

*Translating in Z with the default orientation, and with an orientation transferred from the pre-shattered geometry. Example file: [reorient.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_3/hip/reorient.hip)*

In the [next tutorial section](https://github.com/toadstorm/MOPS/wiki/MOPs-Tutorial-4:-Creating-Instances), we'll go over the many ways in which you can create instances (packed primitives) in MOPs. 
