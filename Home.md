# MOPS WIKI DOCS #

MOPs (Motion OPerators for Houdini) is a set of tools for SideFX Houdini that are intended to simplify and automate common motion graphics processes in Houdini. 

## MINIMUM REQUIREMENTS ##

Houdini 16.5 or higher (any license type)

MOPs Plus requires Houdini 18.0 or higher (any license type)

# INSTALLATION

## Step 1: Downloading MOPs

**Option 1 (users who are familiar with Git)**: Navigate to the folder you want to contain MOPs, and from BASH / Git BASH type: git clone https://github.com/toadstorm/MOPS.git

**Option 2 (what's Git?)**: Download the desired release directly from the releases page and extract it to your hard drive or network share.

## Step 2: Configuring Your Environment

**Option 1: Plugin (17.5+ only)** For those of you running Houdini 17.5 or later, you have an option for a much easier install. Simply create a folder inside your Houdini preferences directory (where the houdini.env typically is) called "packages", and place the MOPS.json file from the MOPs download into that folder. Then edit MOPS.json and change the "MOPS" variable to match the install path (the directory that contains "otls", "scripts", etc.).

**Option 2: Edit Houdini.env** You need to add the MOPS root directory to your Houdini environment file. For more information about the Houdini environment file, see this help link. Edit your houdini.env file and create a variable called MOPS that points to the new folder you just extracted MOPs to. The folder you point to should be the one that contains "otls", "scripts", and "toolbar": MOPS="/path/to/MOPS"

Finally, add $MOPS to your HOUDINI_PATH: HOUDINI_PATH=$HOUDINI_PATH;$MOPS;&

If you already have a HOUDINI_PATH defined, you can simply append $MOPS to that existing HOUDINI_PATH. For example, if you're using both MOPs and QLib:

MOPS="/path/to/MOPS"
QLIB="/path/to/qlib"
HOUDINI_PATH=$HOUDINI_PATH;$QLIB;$MOPS;&
Note: On Linux and OSX, use : instead of ; to separate your paths.

It's important that your HOUDINI_PATH always ends in ;&. You can append any other paths you like, but the last path should be &. This will ensure that Houdini's built-in operators work normally.

**Note**: Don't install MOPs inside an existing Houdini scanned directory (such as /documents/houdinixx.x). This may cause problems with shelves and other tools.

## BASICS ##
See [Basics](Basics) for an overview of what MOPs does and how it works.

## TUTORIALS ##
* See [MOPs Tutorial](MOPs-Tutorial) for an in-depth tutorial series on the MOPs system. 
* The [Houdini Hive Worldwide](https://www.youtube.com/watch?v=irAK6bw_Vnc) presentation has a good overview of what MOPs does, and a number of detailed use cases showcasing various parts of the MOPs system.

## NODE LIST ##
The following is a list of all MOPs nodes you can use. For detailed help per-parameter, consult the internal Help page for each node. These links are just for a general usage overview.

**IMPORTANT:** Nodes flagged as "(Plus)" are part of [MOPs Plus](https://motionoperators.com/info/mopsplus/), the commercial add-on package to MOPs.

### [Generators](https://github.com/toadstorm/MOPS/wiki/Generators) ###
Generators create geometry, either polygons or packed primitives ("instances").

[MOPs Convert](https://github.com/toadstorm/MOPS/wiki/Generators#mops-convert) - Converts geometry or standard packed primitives into MOPs-compatible packed primitives, with all the necessary point attributes.

[MOPs Explode](https://github.com/toadstorm/MOPS/wiki/Generators#mops-explode) - Breaks the individual faces of a polygon into MOPs packed primitives.

[MOPs Greeble **(Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-greeble-plus) - Recursively subdivides and extrudes polygons to make rectilinear details.

[MOPs Instancer](https://github.com/toadstorm/MOPS/wiki/Generators#mops-instancer) - Creates and arranges copies of things.

[MOPs Subdivider](https://github.com/toadstorm/MOPS/wiki/Generators#mops-subdivider) - Divides and rotates polygon faces.

[MOPs Sweep Spline](https://github.com/toadstorm/MOPS/wiki/Generators#mops-sweep-spline) - Turns curves (splines) into polygons, with many output options.

[MOPs Trails](https://github.com/toadstorm/MOPS/wiki/Generators#mops-trails) - Generates stable polyline trails from input points or packed primitives, with lots of customization options.

[MOPs Typography **(Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-typography) - Generates letterforms or processes vector art with easy controls for bevels, chisels, alignment, kerning, and more.

### [Falloffs](https://github.com/toadstorm/MOPS/wiki/Falloffs) ###
Falloffs create or modify the `f@mops_falloff` point attribute, which modulate the effects of Modifiers (and some Generators) downstream.

[MOPs Audio Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-audio-falloff) - Uses defined frequency bands of an audio file to create falloff from sound.

[MOPs Combine Falloffs](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-combine-falloffs) - Composites the falloff attributes of two nodes together.

[MOPs Falloff From Attribute](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-falloff-from-attribute) - Remaps an existing attribute (such as `i@id`) into falloff.

[MOPs Noise Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-noise-falloff) - Uses various noise patterns to generate falloff.

[MOPs Object Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-object-falloff) - Uses a source SOP (points, geometry, or a volume) to create falloff.

[MOPs Plain Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-plain-falloff) - Generates a single falloff amount to apply evenly.

[MOPs Remap Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-remap-falloff) - Remaps an existing falloff value using range and ramp controls.

[MOPs Shape Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-shape-falloff) - Uses a primitive shape to generate falloff.

[MOPs Spline Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-spline-falloff) - Uses a source spline to create falloff, similar to Object Falloff.

[MOPs Spread Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-spread-falloff) - Generates an animatable "spreading" falloff effect from source points or attributes.

[MOPs Texture Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-texture-falloff) - Remaps a projected texture map into falloff.

[MOPs Transform Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-transform-falloff) - A transform handle that can be used to modify the transform of most other Falloff nodes.

[MOPs Trigger Falloff **(Plus)**](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-trigger-falloff-plus) - Records when an existing attribute crosses a value threshold, then generates a falloff that can fade in or out after the trigger event.

### [Modifiers](https://github.com/toadstorm/MOPS/wiki/Modifiers) ###
Modifiers change transformations or other properties of MOPs packed primitives.

[MOPs Aim](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-aim) - Aims packed primitives towards goal positions.

[MOPs Align](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-align) - Moves the pivots of packed primitives relative to their bounding boxes.

[MOPs Color Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-color) - Applies a color ramp based on falloff.

[MOPs Curl Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-curl-modifier) - Applies curl noise to the position and/or orientation of objects.

[MOPs Curve Toys **(Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-curve-toys-plus) - Applies various deformations to polyline curves.

[MOPs Deintersect **(Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-deintersect) - Fixes overlaps between packed primitives, while optionally constraining position or orientation (or constraining to a surface geometry or SDF).

[MOPs Delay](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-delay) - Applies a delay (time-shift) effect to various transform or timing properties of objects.

[MOPs Move Along Mesh](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-move-along-mesh) - Pushes objects along a polygon surface.

[MOPs Move Along Spline](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-move-along-spline) - Pushes objects along one or more splines (curves).

[MOPs Noise Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-noise-modifier) - Applies several kinds of noise to the position and/or orientation of input objects.

[MOPs Orient Mesh](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-orient-mesh) - Generates useful orientation frames on a polygon mesh for use with MOPs Move Along Mesh.

[MOPs Pivot](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-align) - AKA MOPs Align.

[MOPs Randomize](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-randomize) - Randomizes transforms and other properties of MOPs packed primitives.

[MOPs Relax Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-relax) - Pushes objects apart to try to resolve overlaps.

[MOPs Spring Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-spring-modifier) - Applies simple spring forces (Hooke's Law) to transforms of MOPs packed primitives.

[MOPs Transform Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-transform-modifier) - Transforms MOPs packed primitives, similar to the Transform SOP.

### [Tools](https://github.com/toadstorm/MOPS/wiki/Tools) ###
These are miscellaneous tools, some of which are low-level nodes intended for use by TDs to create their own new MOPs operators. 

[MOPs Apply Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-apply-attributes) - The core API node of MOPs transformations. Applies template point attributes to packed primitives.

[MOPs Extract Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-extract-attributes) - Converts packed primitive intrinsics into template point attributes, usable by the Copy SOP.

[MOPs Index From Attribute](https://github.com/toadstorm/MOPS/wiki/Tools#mops-index-from-attribute) - Converts any point attribute (such as `f@mops_falloff`) into `i@mops_index`, suitable for use as the Template Points for a MOPs Instancer.

[MOPs Neighbors](https://github.com/toadstorm/MOPS/wiki/Tools#mops-neighbors) - Computes an array attribute consisting of neighboring point numbers, and optionally connects them with polylines.

[MOPs Noise Patterns](https://github.com/toadstorm/MOPS/wiki/Tools#mops-noise-patterns) - Create vector or scalar noise from a variety of noise functions.

[MOPs Orient Curve](https://github.com/toadstorm/MOPS/wiki/Tools#mops-orient-curve) - Creates an orientation frame for the points along a curve using MOPs Parallel Transport, with additional twisting controls.

[MOPs Parallel Transport](https://github.com/toadstorm/MOPS/wiki/Tools#mops-orient-curve) - Uses the Parallel Transport algorithm to generate normal, tangent and binormal vectors from an input spline.

[MOPs Preview Falloff](https://github.com/toadstorm/MOPS/wiki/Tools#mops-preview-falloff) - Previews the `f@mops_falloff` attribute using colored sprites.

[MOPs Reorient](https://github.com/toadstorm/MOPS/wiki/Tools#mops-reorient) - Allows the local rotation axes of MOPs packed primitives to be changed without unpacking or changing the visible orientation.

[MOPs Set Sequence Time](https://github.com/toadstorm/MOPS/wiki/Tools#mops-set-sequence-time) - Changes the frame index of Packed Disk Sequences or Packed Alembics that were generated via the MOPs Instancer.

[MOPs Visualize Frame](https://github.com/toadstorm/MOPS/wiki/Tools#mops-visualize-frame) - Visualizes the "up", "normal", and "side" axes of any points with an "orient" attribute.