# MOPS WIKI DOCS #

MOPs (Motion OPerators for Houdini) is a set of tools for SideFX Houdini that are intended to simplify and automate common motion graphics processes in Houdini. 

## MINIMUM REQUIREMENTS ##

Houdini 18.0 or higher (any license type)

MOPs Plus requires Houdini 19.5 or higher (any license type).

## INSTALLATION ##

See [Installation](Installation) for install instructions.

## BASICS ##
See [Basics](Basics) for an overview of what MOPs does and how it works.

## TUTORIALS ##
### TEXT ###
* See [MOPs Tutorial](MOPs-Tutorial) for an in-depth tutorial series on the MOPs system. 
* For information on the new MOPsDOPs system in MOPs Plus, see [MOPsDOPs Tutorial](https://github.com/toadstorm/MOPS/wiki/MOPs-DOPs-Tutorial).

### VIDEO ###
* The [Houdini Hive Worldwide](https://www.youtube.com/watch?v=irAK6bw_Vnc) presentation has a good overview of what MOPs does, and a number of detailed use cases showcasing various parts of the MOPs system.
* For a complete introductory course on MOPs, see Houdini School's free tutorial series here:
    * [Part 1: MOPs Basics](https://www.youtube.com/watch?v=g9eSle9IVjU)
    * [Part 2: Advanced Setups](https://www.youtube.com/watch?v=J2g0v1k6MBs)
    * [Part 3: MOPs Math](https://www.youtube.com/watch?v=q_aD6sza6gA)
* For tutorial videos about MOPs Plus tools, see this [YouTube playlist](https://www.youtube.com/playlist?list=PLuKtZuNOak59-fyRmarQ-F_oZQWq1JqFM).

## NODE LIST ##
The following is a list of all MOPs nodes you can use. For detailed help per-parameter, consult the internal Help page for each node. These links are just for a general usage overview.

**IMPORTANT:** Nodes flagged as "(Plus)" are part of [MOPs Plus](https://motionoperators.com/info/mopsplus/), the commercial add-on package to MOPs. To view the new MOPs+ DOP context nodes, see [MOPsDOPs](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs).

### [Objects](https://github.com/toadstorm/MOPs/wiki/Objects) ###
These are Object-level nodes that don't fit in with the rest of the SOP-focused toolset.

[**MOPs Camera Blender (Plus)**](https://github.com/toadstorm/MOPS/wiki/Objects#mops-camera-blender-plus) - Blends the transforms of multiple cameras together smoothly, and optionally adds camera shake, physics, and composition guides.

[**MOPsCam (Plus)**](https://github.com/toadstorm/MOPS/wiki/Objects#mopscam-plus) - A cinematic camera rig based on KineFX.

### [Generators](https://github.com/toadstorm/MOPS/wiki/Generators) ###
Generators create geometry, either polygons or packed primitives ("instances").

[MOPs Convert](https://github.com/toadstorm/MOPS/wiki/Generators#mops-convert) - Converts geometry or standard packed primitives into MOPs-compatible packed primitives, with all the necessary point attributes.

[MOPs Explode](https://github.com/toadstorm/MOPS/wiki/Generators#mops-explode) - Breaks the individual faces of a polygon into MOPs packed primitives.

[**MOPs Greeble (Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-greeble-plus) - Recursively subdivides and extrudes polygons to make rectilinear details.

[MOPs Instancer](https://github.com/toadstorm/MOPS/wiki/Generators#mops-instancer) - Creates and arranges copies of things.

[**MOPs to KineFX (Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-to-kinefx-plus) - Creates a KineFX skeleton for packed primitives and binds the primitives to the skeleton.

[**MOPs Sequencer (Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-sequencer-plus) - Generates attributes rhythmically using a tracker-like interface.

[MOPs Subdivider](https://github.com/toadstorm/MOPS/wiki/Generators#mops-subdivider) - Divides and rotates polygon faces.

[MOPs Sweep Spline](https://github.com/toadstorm/MOPS/wiki/Generators#mops-sweep-spline) - Turns curves (splines) into polygons, with many output options.

[MOPs Trails](https://github.com/toadstorm/MOPS/wiki/Generators#mops-trails) - Generates stable polyline trails from input points or packed primitives, with lots of customization options.

[**MOPs Typography (Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-typography-plus) - Generates letterforms or processes vector art with easy controls for bevels, chisels, alignment, kerning, and more.

[**MOPs Velocity Field (Plus)**](https://github.com/toadstorm/MOPS/wiki/Generators#mops-velocity-field-plus) - Generate velocity fields based on Falloffs or any float attribute.

### [Falloffs](https://github.com/toadstorm/MOPS/wiki/Falloffs) ###
Falloffs create or modify the `f@mops_falloff` point attribute, which modulate the effects of Modifiers (and some Generators) downstream.

[MOPs Audio Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-audio-falloff) - Uses defined frequency bands of an audio file to create falloff from sound.

[MOPs Combine Falloffs](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-combine-falloffs) - Composites the falloff attributes of two nodes together.

[MOPs Falloff From Attribute](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-falloff-from-attribute) - Remaps an existing attribute (such as `i@id`) into falloff.

[**MOPs Infection Falloff (Plus)**](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-infection-falloff-plus) - An "infection" solver that spreads a falloff attribute over neighboring points. Similar to MOPs Spread Falloff, but works on time-dependent geometry with changing point counts.

[MOPs Noise Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-noise-falloff) - Uses various noise patterns to generate falloff.

[MOPs Object Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-object-falloff) - Uses a source SOP (points, geometry, or a volume) to create falloff.

[**MOPs Object Falloff Volume (Plus)**](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-object-falloff-volume-plus) - Like MOPs Object Falloff, but for volumes (including fog, vector, and heightfields).

[MOPs Plain Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-plain-falloff) - Generates a single falloff amount to apply evenly.

[MOPs Remap Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-remap-falloff) - Remaps an existing falloff value using range and ramp controls.

[**MOPs Rig Falloff (Plus)**](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-rig-falloff-plus) - Creates a falloff from start joint(s) to end joint(s) with optional ramp controls.

[MOPs Shape Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-shape-falloff) - Uses a primitive shape to generate falloff.

[**MOPs Shape Falloff Volume (Plus)**](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-shape-falloff-volume-plus) - Like MOPs Shape Falloff, but for volumes (including fog, vector, and heightfields).


[MOPs Spline Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-spline-falloff) - Uses a source spline to create falloff, similar to Object Falloff.

[MOPs Spread Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-spread-falloff) - Generates an animatable "spreading" falloff effect from source points or attributes.

[MOPs Texture Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-texture-falloff) - Remaps a projected texture map into falloff.

[MOPs Transform Falloff](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-transform-falloff) - A transform handle that can be used to modify the transform of most other Falloff nodes.

[**MOPs Trigger Falloff (Plus)**](https://github.com/toadstorm/MOPS/wiki/Falloffs#mops-trigger-falloff-plus) - Records when an existing attribute crosses a value threshold, then generates a falloff that can fade in or out after the trigger event.

### [Modifiers](https://github.com/toadstorm/MOPS/wiki/Modifiers) ###
Modifiers change transformations or other properties of MOPs packed primitives.

[MOPs Aim](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-aim) - Aims packed primitives towards goal positions.

[MOPs Align](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-align) - Moves the pivots of packed primitives relative to their bounding boxes.

[MOPs Clip by Attribute](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-clip-by-attribute) - Smoothly clips geometry at attribute thresholds. Useful for growing or eroding effects.

[MOPs Color Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-color) - Applies a color ramp based on falloff.

[MOPs Curl Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-curl-modifier) - Applies curl noise to the position and/or orientation of objects.

[**MOPs Curve Toys (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-curve-toys-plus) - Applies various deformations to polyline curves.

[MOPs Deintersect **(Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-deintersect-plus) - Fixes overlaps between packed primitives, while optionally constraining position or orientation (or constraining to a surface geometry or SDF).

[MOPs Delay](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-delay) - Applies a delay (time-shift) effect to various transform or timing properties of objects.

[**MOPs Edit (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-edit-plus) - Operates like a standard Edit SOP, but in local space for packed primitives (or points with an orient attribute). Can also duplicate geometry interactively.

[**MOPs Filter (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-filter-plus) - A temporal filter on point transforms or other attributes. Smooths out jittery movement or attribute changes.

[**MOPs Magnetize (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-magnetize-plus) - Pushes or pulls objects based on influence points.

[MOPs Move Along Mesh](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-move-along-mesh) - Pushes objects along a polygon surface.

[MOPs Move Along Spline](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-move-along-spline) - Pushes objects along one or more splines (curves).

[MOPs Noise Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-noise-modifier) - Applies several kinds of noise to the position and/or orientation of input objects.

[MOPs Orient Mesh](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-orient-mesh) - Generates useful orientation frames on a polygon mesh for use with MOPs Move Along Mesh.

[**MOPs Physics Edit (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-physics-edit-plus) - Transform objects with a manipulator handle while colliding with other objects in real-time.

[**MOPs Pre/Post-Roll (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-prepost-roll-plus) - Automatically create pre-roll or post-roll animation from existing animation.

[MOPs Pivot](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-align) - AKA MOPs Align.

[MOPs Randomize](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-randomize) - Randomizes transforms and other properties of MOPs packed primitives.

[MOPs Relax Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-relax) - Pushes objects apart to try to resolve overlaps.

[**MOPs Rig Aim (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-rig-aim-plus) - Aim KineFX joints and their children at a target or targets.

[**MOPs Rig Delay (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-rig-delay-plus) - Like [MOPs Delay](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-delay), but for KineFX.

[**MOPs Rig Noise (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-rig-noise-plus) - Like [MOPs Noise Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-noise-modifier), but for KineFX.

[**MOPs Rig Resample (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-rig-resample-plus) - Resamples KineFX joints like the Resample SOP, and distributes the skin weights to the new joints.

[**MOPs Rig Spring (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-rig-spring-plus) - Like [MOPs Spring Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-spring-modifier), but for KineFX.

[**MOPs Rig Transform (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-rig-transform-plus) - Procedurally transforms KineFX joints in local or world space, modulated by a falloff.

[MOPs Spring Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-spring-modifier) - Applies simple spring forces (Hooke's Law) to transforms of MOPs packed primitives.

[**MOPs Stepper (Plus)**](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-stepper-plus) - Quantizes input transforms and attributes into discrete "steps".

[MOPs Transform Modifier](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-transform-modifier) - Transforms MOPs packed primitives, similar to the Transform SOP.

### [Tools](https://github.com/toadstorm/MOPS/wiki/Tools) ###
These are miscellaneous tools, some of which are low-level nodes intended for use by TDs to create their own new MOPs operators. 

[**MOPs Alembic Skeleton (Plus)**](https://github.com/toadstorm/MOPS/wiki/Tools#mops-alembic-skeleton-plus) - Creates a KineFX-compatible skeleton from an Alembic SOP.

[MOPs Apply Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-apply-attributes) - The core API node of MOPs transformations. Applies template point attributes to packed primitives.

[**MOPs Attribute Mapper (Plus)**](https://github.com/toadstorm/MOPS/wiki/Tools#mops-attribute-mapper-plus) - Allows you to create custom rules to quickly match simple attribute values to complex string attributes like texture paths or instance file paths.

[**MOPs Collision Geo (Plus)**](https://github.com/toadstorm/MOPS/wiki/Tools#mops-collision-geo-plus) - Quickly and efficiently creates consistent collision geometry from lots of instances at once, including animated sequences.

[MOPs Extract Attributes](https://github.com/toadstorm/MOPS/wiki/Tools#mops-extract-attributes) - Converts packed primitive intrinsics into template point attributes, usable by the Copy SOP.

[MOPs Index From Attribute](https://github.com/toadstorm/MOPS/wiki/Tools#mops-index-from-attribute) - Converts any point attribute (such as `f@mops_falloff`) into `i@mops_index`, suitable for use as the Template Points for a MOPs Instancer.

[MOPs Neighbors](https://github.com/toadstorm/MOPS/wiki/Tools#mops-neighbors) - Computes an array attribute consisting of neighboring point numbers, and optionally connects them with polylines.

[MOPs Noise Patterns](https://github.com/toadstorm/MOPS/wiki/Tools#mops-noise-patterns) - Create vector or scalar noise from a variety of noise functions.

[MOPs Orient Curve](https://github.com/toadstorm/MOPS/wiki/Tools#mops-orient-curve) - Creates an orientation frame for points along a curve, with additional twisting controls.

[MOPs Preview Falloff](https://github.com/toadstorm/MOPS/wiki/Tools#mops-preview-falloff) - Previews the `f@mops_falloff` attribute using colored sprites.

[MOPs Reorient](https://github.com/toadstorm/MOPS/wiki/Tools#mops-reorient) - Allows the local rotation axes of MOPs packed primitives to be changed without unpacking or changing the visible orientation.

[**MOPs Rig Resample (Plus)**](https://github.com/toadstorm/MOPS/wiki/Tools#mops-rig-resample-plus) - Seamlessly inserts new joints between existing joints and preserves incoming animation.

[MOPs Set Sequence Time](https://github.com/toadstorm/MOPS/wiki/Tools#mops-set-sequence-time) - Changes the frame index of Packed Disk Sequences or Packed Alembics that were generated via the MOPs Instancer.

[MOPs Visualize Frame](https://github.com/toadstorm/MOPS/wiki/Tools#mops-visualize-frame) - Visualizes the "up", "normal", and "side" axes of any points with an "orient" attribute.

[**MOPs Waveforms (Plus)**](https://github.com/toadstorm/MOPS/wiki/Tools#mops-waveforms-plus) - Generates or modifies attributes based on periodic waveforms.

### [MOPs DOPs](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs) ###

MOPs DOPs are DOP (dynamics) nodes that operate within simulations. These allow you to direct MOPs-like animations and still get collisions and other dynamic interactions.

[**MOPs Aim DOP (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-aim-dop-plus) - Orients packed primitives or points towards goal objects, blended by a falloff attribute.

[**MOPs Apply Attributes DOP (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-apply-attributes-dop-plus) - Computes forces that translate, rotate, and scale packed primitives or points to match goal transforms.

[**MOPs Fetch Attribute DOP (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-fetch-attributes-dop-plus) - Quickly and easily updates attributes in a simulation with values from SOPs.

[**MOPs Move Along Spline DOP (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-move-along-spline-dop-plus) - Like [MOPs Move Along Spline](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-move-along-spline), but in a simulation so you get collisions!

[**MOPs Noise Modifier DOP (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-noise-modifier-dop-plus) - Applies one of many loopable noise functions to translation, orientation, and/or scale.

[**MOPs Runtime RBD Constraints (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-rbd-runtime-constraints-plus) - Generates new Bullet constraints upon collisions between objects. Can create all kinds of interesting compounding effects.

[**MOPs Roll DOP (Plus)**](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-roll-dop-plus) - Computes orientation for spherical particles so that they roll or spin like wheels as they move, based on their diameters.

There are also Falloff nodes in DOPs that are otherwise functionally equivalent to their SOP counterparts, except they operate during the simulation instead of in the SOP timeline. This means you can apply Shape falloffs based on the positions of objects *during* the simulation, for example. These Falloffs include: 

* **MOPs Combine Falloffs** - apply a compositing operation to combine two falloff attributes.
* **MOPs Noise Falloff** - create falloff based on one of several loopable noise functions.
* **MOPs Object Falloff** - create falloff based on the proximity to an object.
* **MOPs Plain Falloff** - create a simple one-value falloff on all objects.
* **MOPs Shape Falloff** - create falloff based on one of several simple position-based functions (linear, spherical, radial, cylindrical, etc).
