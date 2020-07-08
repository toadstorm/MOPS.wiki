# Apply, Extract, Transform

MOPs has three fundamental nodes that form the backbone of most transformations. Those nodes are [MOPs Apply Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-apply-attributes), [MOPs Extract Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-extract-attributes), and [MOPs Transform Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-transform-modifier). Apply and Extract in particular are used in almost every MOPs Modifier and many Generators. They work hand-in-hand to decode packed primitive transforms so that they can be used to affect the transforms of other objects downstream.

## Extract Attributes
In the [previous tutorial](https://github.com/toadstorm/MOPS/wiki/MOPs-Tutorial-1:-Welcome) I mentioned how Houdini stores the transformation data of packed primitives as “primitive intrinsic attributes.” These attributes are hard to get at without understanding VEX, and they’re written out in the form of transform matrices, which are like neat little stacks of vectors. However, these can be hard to make sense of in the spreadsheet. [MOPs Extract Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-extract-attributes) reads the “transform” intrinsic and converts that matrix into attributes you might be more familiar working with in Houdini: `N`, `up`, `orient`, `scale`, and `pscale`, and optionally pivot. Anyone who’s used the Copy SOP much in Houdini will recognize these attributes as being special: if the template points for a Copy operation have any of these attributes, they’ll be used to transform each copy accordingly. You can see here that I have a bunch of randomly transformed packed primitives. Once I apply an Extract Attributes, the Spreadsheet shows that all these template attributes have been generated. 

![extract spreadsheet](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/extract_spreadsheet.png)
*Extracting template point attributes from packed primitives.*

Remember that packed primitives are represented by points… I could pass these points, with these template point attributes, directly into another Copy SOP and their transforms would match.

![extract basic](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/extract_basic.gif)
*Using the extracted attributes to copy new geometry. Example file: [extract_basic.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/hip/extract_basic.hip)*

Extract Attributes is generally meant to work with packed primitives, but it will also decompose the `p@orient` point attribute for you into `v@N` and `v@up` from regular points, if provided.

## Apply Attributes

The counterpart to Extract Attributes is [MOPs Apply Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-apply-attributes). Apply Attributes is used **everywhere** in MOPs, in almost every Modifier and in some Generators as well. It takes these familiar template point attributes and uses them to modify the transform intrinsic attributes of packed primitives. It can be used to either match the transform attributes of the incoming points, or to combine the transforms, such as adding a translation or a rotation to the existing transform. It can do this either in world space, or in the local space of the packed primitive, which means you can do cumulative transforms just like you would at the Object level in Houdini.

Let’s say I have a handful of packed primitives here, and I want them to all rotate 90 degrees around their local “up” axis. Without making this too complicated, if you can imagine taking the typical origin gnomon and spinning it 90 degrees around its Y axis, you can see that Z is now pointing towards X. 

![gnomon rotate single](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/gnomon_rotate_single.gif)
*A 90 degree rotation around Y moves the Z-axis to face +X, and the X-axis to face -Z.*

Now to set these rotations using template point attributes. First, I'll randomize the rotations of all my packed primitives, to better illustrate this example. If I make a set of points to match these packed primitives, and manually set their `up` attribute to face Y (0,1,0), and their `N` attribute (N is the “forward” axis for the Copy SOP) to face X (1,0,0), you can see that if I run Apply Attributes in “Set” mode for rotation, all of the copies will now face in the same direction, pointing the forward (Z) axis towards X. 

![apply basic set](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/apply_basic_set.gif)
*Apply Attributes in "Set" mode: Rotating some random gnomons to face +Z to +X.*

If I change this to “Add” mode, though, things get more interesting. Apply Attributes is now considering these two vectors as describing a rotation rather than an absolute orientation. So now you can see that the 90-degree rotation we’ve defined is being added to the existing orientation, in its local space (meaning, around the local Y-axis).

![apply basic add](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/apply_basic_add.gif)
*Apply Attributes in Add mode: The same rotation as before, but combined with the existing random rotation.*

### Remember this node!

**Apply Attributes is a goal** for your transform attributes... it's very much like a blend shape (and in some cases can be used as one!), but it applies to packed primitives as well as points, and it can be applied additively.

Apply Attributes is great at setting and combining transform attributes in all sorts of ways, but it's pretty annoying to define rotations using vectors like this. Handling these transformations more intuitively is the job of the third fundamental MOPs node: the [MOPs Transform Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-transform-modifier).

## Transform Modifier

The MOPs Transform Modifier takes these somewhat unintuitive vectors used to position, orient, and scale things, and presents them in the way everyone who’s used any 3D software is familiar with: translate, rotate, scale. Internally, it’s starting with a default transform matrix, typically called the “identity” matrix, then transforming that matrix according to these familiar controls, and then using Apply Attributes afterwards to accumulate those changes. The Transform Modifier also does a little bit of extra magic to convert any translations into the local space of the packed primitives, by literally rotating the translate vector into the local space of each primitive before adding the result to the P attribute. Of course, just like with Apply Attributes, we can apply these transformations in world space as well.

![transform world](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/transform_world.gif)
*Translating each instance along world Z. Example file: [transform_basic.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/hip/transform_basic.hip)*

![transform world](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/transform_local.gif)
*Translating each instance along local Z. Example file: [transform_basic.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/hip/transform_basic.hip)*

Sometimes it can be a little tricky to really see how all these transforms are being applied, especially when debugging a complicated scene, so I’ve built the [MOPs Visualize Frame](https://github.com/toadstorm/MOPS/wiki/Tools#mops-visualize-frame) node to help you quickly see the local orientation “frame” of each packed primitive.  You can see the local frame of each object twisting around as we animate the rotation. If you get stuck trying to figure out why things aren’t rotating the way you’d expect, keep this node handy!

![visualize frame](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/visualize_frame.gif)
*Visualize Frame helps debug difficult-to-read transformations. Example file: [transform_basic.hip](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/masterclass/part_2/hip/transform_basic.hip)*

[Next up](https://github.com/toadstorm/MOPS/wiki/MOPs-Tutorial-3:-Transform-Tweaks-and-Falloffs), we'll take a look at a few other nodes we can use to modify these transforms and how they're applied to our objects. 