**Note:** this page is still in-progress. More documentation will be added soon.

For a quick tutorial on the MOPsDOPs system, see [MOPsDOPs Tutorial](https://github.com/toadstorm/MOPS/wiki/MOPs-DOPs-Tutorial).

# MOPs Aim DOP (Plus)

![aim](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/aim.gif)
*(examples/aim_dops.hip)*

MOPs Aim DOP works very similarly to the [MOPs Aim](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-aim) SOP. By default, the "aim" axis is +Z and the "up" axis is +Y, relative to each instance. You can aim all targets to a fixed location in space, aim them towards a given vector attribute (usually `v`), or aim each object towards a point in some other SOP data with a matching `id` or `name` attribute. The "Aim Weight" is a sort of scale on the entire effect, per-timestep. You can use this in addition to Falloff and Force Update controls to customize the strength of the aiming effect.

# MOPs Apply Attributes DOP (Plus)

![apply attrs](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/apply_attributes.gif)
*(examples/mopsdops_examples_2.hip)*

The MOPs Apply Attributes DOP is the most fundamental node of the MOPs DOPs system. You can think of it like a "goal" for your points, particles or RBD objects.

Given a set of goal transforms (defined by any SOP or DOP data with matching `name` or `id` attributes), Apply Attributes will compute the forces necessary to reach those goals and write them to the appropriate point attributes that will then be read by whatever solver you're using (Bullet, Vellum, etc.). These forces are optionally scaled by a falloff attribute, and can be interpreted in a number of ways: you can directly set the transform without forces, update the velocity and angular velocity directly, apply the forces as wind, or use traditional (and bouncy) `force` and `torque` attributes. Apply Attributes also supports "snapping", which will temporarily bypass collisions and force the objects to meet their goal transforms that they might not otherwise be able to meet due to collisions or other impeding forces.

The first thing you'll want to set up when using Apply Attributes is the Inputs tab. This works just like the Inputs tab of a POP Wrangle. Just specify a context geometry (an input to the DOP network) or a SOP path (or a DOP data path if you're feeling fancy). The goal geometry needs to have an `id` or `name` attribute to match your simulation geometry. Once that's done, **Force Update** is your next stop. This is where you define what kind of forces you want to generate to meet your goal transforms. The default, **Velocity/Spin** with "Treat As Wind" enabled, is generally the most stable and produces the least "twitchy" results while still allowing for collisions. **Position/Rotation** mode will simply bypass other forces to reach the goals by directly updating the transforms. This is a brute force method, and won't mix well with other forces, but it always gets to the goal. Note that if you want collisions to be solved in Position/Rotation mode, you'll need to connect Apply Attributes to the "Pre-Solve" input of the solver instead of the typical "Post-Solve" input. Speed limit options exist to prevent Position/Rotation from accelerating too quickly at the beginning of a move; if you need speed limits for other Update Modes, use Houdini's POP Speed Limit DOP.

**Snapping** options ensure that objects will always reach their goals, regardless of collisions or other forces in the scene. **Snap by Attribute** is the most common method to use here. By default, if this is enabled, once the falloff attribute reaches 1.0 the object will disable collisions and internally switch to the "Position/Rotation" update mode, blending from its current transform to the goal transform over the length of the Snap Time parameter. If you have other strong forces in your scene, you might notice a "hiccup" as the object transitions between these modes. You can try reducing the Snap Time, reducing the strength of these other forces, or adjusting the Snap Ease curve to minimize any visible artifacts.

# MOPs Fetch Attributes DOP (Plus)

![fetch attrs](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/fetch_attrs.gif)
*(examples/fetch_attr.hip)*

MOPs Fetch Attribute is a convenience node to grab point or primitive attributes from other networks, including SOP networks, and apply them to DOP geometry. Use the Inputs tab to select a SOP node or context geometry, then set the Source and Destination attributes. You can optionally remap the incoming attribute or even use VEXpressions to modify how it's interpreted or assigned. 

This node can be really handy for setting RBD or Vellum constraint properties based on Falloffs or other attributes you've animated in SOPs. If you're trying to modify constraints in Vellum or RBD, remember to set the "Destination Geometry" parameter to `ConstraintGeometry` and run over primitives instead of points.

# MOPs Move Along Spline DOP (Plus)

![move along spline](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/move_along_spline.gif)

MOPs Move Along Spline DOP has a very similar function to the [MOPs Move Along Spline SOP](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-move-along-spline). There are two "steps" to the effect: an "attach" step and then an "animate" step. Objects can attach to the curve under a few different conditions: you can attach based on attributes (a primitive number and a goal U-coordinate), you can attach based on a distance threshold, or you can automatically attach each point to the nearest available point on the curve. Once attached, objects will follow along the spline as if being pulled along a conveyor, twisting around the path to follow the path's orientation. Attached objects will animate along the curve until the Detach condition is met: this can either be if a point reaches a certain maximum distance from the curve, or if a point reaches the end of the curve (under the "Wrapping" tab), or if an attribute threshold is met. If the Wrap Type is instead set to "Wrap", as in this example, objects that reach the end of the curve will be teleported back to the beginning of the curve, maintaining their existing momentum (transformed to the starting orientation of the curve).

# MOPs Noise Modifier DOP (Plus)

![noise modifier](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/noise_modifier.gif)

MOPs Noise Modifier DOP is the DOP analogue to the [MOPs Noise Modifier SOP](https://github.com/toadstorm/MOPS/wiki/Modifiers#mops-noise-modifier). It generates one of several different types of noises and applies them to the position or orientation of objects. If "Affect Rotation" is enabled, the aim direction is based on the direction of movement. You can control how quickly objects adjust to their new orientations via the Aim Weight parameter. For more precise control over the aiming, consider using the [MOPs Aim DOP](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-aim-dop-plus).

# MOPs RBD Runtime Constraints (Plus)

![rbd runtime constraints](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/rbd_runtime_constraints.gif)

MOPs RBD Runtime Constraints generates constraint primitives on the fly during a Packed RBD simulation. It can work with both the RBD Solver SOP and a typical DOP network setup... just set the RBD Solver Type parameter depending on which setup you're using. It can only create constraints where a *relationship* already exists. The RBD Solver SOP creates these relationships for you, but if you're using a DOP network, you'll need to define these yourself using a Constraint Network DOP with an attached Constraint Relationship DOP such as the Bullet Soft Constraint Relationship DOP. If you've never built RBD constraint relationships by hand before, there's an excellent guide on [CGWiki](https://www.tokeru.com/cgwiki/index.php?title=ConstraintNetworks).

It's possible to vary the attributes of any of the constraints per-primitive using VEXpressions. All attributes of the two points involved in the collision are accessible via `point` VEX functions, and can be used to influence the various constraint properties such as `strength` or `restlength`. See the provided code comments in the VEXpression for details.

# MOPs Roll DOP (Plus)

![roll](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/dops/nodes/roll.gif)

MOPs Roll DOP is a quick and easy way of generating "rolling" behavior for particles. You can use this on POPs, POP Grains, and Vellum Grains interchangeably. MOPs Roll will compute the distance travelled for each particle and calculate the amount of rotation based on the `pscale` attribute, then update the `orient` attribute. You can use this to get quick and cheap behavior for particles and debris simulations where RBDs might otherwise be too slow to deal with.

Particles won't roll until they collide with something, unless you uncheck "Wait for Collision". This can be handy if you're doing a more abstract effect where you just need objects to be rolling along their direction of motion, such as with the [MOPs Move Along Spline DOP](https://github.com/toadstorm/MOPS/wiki/MOPsDOPs#mops-move-along-spline-dop-plus).