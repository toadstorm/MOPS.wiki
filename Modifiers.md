## MOPs Aim
![mops aim](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/modifiers/aim.gif)

The MOPs Aim Modifier orients copies towards a particular point in space, towards an object's centroid, or towards an individual point per-primitive (matched by the id attribute). The instances will have their "forward" or "aim" vector aligned to point directly to the target position, but you'll need to define an up vector yourself. You can either use the Up Vector parameter on the MOPs Aim Modifier, or define a `v@up` attribute on your primitives ahead of time (or use MOPs Extract Attributes to get it).

## MOPs Color
![mops color](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/modifiers/color.gif)

The MOPs Color Modifier simply assigns colors from a ramp based on the value of each copy's `@mops_falloff` attribute.

## MOPs Curl Modifier
![curl noise](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/modifiers/curl.gif)

MOPs Curl Modifier pushes instances around based on a curl noise field. Curl noise is great for approximating liquid-like or gaseous-like effects because it's inherently non-divergent; meaning, the noise field itself doesn't self-intersect. In Simple mode, instances are just procedurally moved around by adding the value of the curl noise to `@P`. In Advect mode, instances are pushed along the noise field over time, like a solver. You can generate trails from the motion of your objects only in Advect mode.

The Aim Weight determines how quickly your objects rotate to match their direction of motion. The default value of 0.1 is a good starting point so that objects have a little momentum. Higher values will quickly snap your objects to the direction of motion.

If you're using Advect mode and you want the attributes of your copies to update over time, add those attributes to the "Update Attributes" parameter under Solver Settings. By default this will update `@mops_falloff` so that you can animate it before applying the curl noise.

## MOPs Delay
![delay](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/modifiers/delay.gif)

MOPs Delay offsets existing animation of instances in time, based on the `@mops_falloff` attribute. Higher falloff values mean a longer delay, with a falloff of 1 equivalent to a delay (in seconds) of the Delay Amount parameter. You can delay both the transforms of instances, or the timing of Packed Disk Sequences / Packed Alembics created via a MOPs Instancer if Do Sequence Delay is checked.

MOPs Delay is technically a solver, so if you see unexpected results, try hitting the "Reset Simulation" button to force the simulation to reload.

## MOPs Move Along Mesh
![move along mesh](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/modifiers/move_along_mesh.gif)

MOPs Move Along Mesh works in two phases: first, it attaches instances to the mesh based on proximity or random scattering; second, it pushes instances along the mesh based on the orientation of the mesh. The "up" vector of the chosen mesh acts as the "forward" vector for movement. This node works best in conjunction with the MOPs Orient Mesh node, which can easily generate these orientations for you along with options for swirling around the mesh, adding curl noise, and blurring the generated vectors for smoother motion.

The Aim Weight is similar to the same parameter in MOPs Curl Modifier; it determines how quickly an instance orients itself to the direction of motion. A value of 1.0 means each instance will immediately snap to its direction of motion on each timestep.

If your instances start crowding each other you can try to enable Relaxation, but this can be tricky on surfaces with very high curvature. In these situations you may need to implement some other kind of filtering, or consider using POPs or POP Grains with a self-repulsive force and then using MOPs Apply Attributes to snap your instances to the particle sim.