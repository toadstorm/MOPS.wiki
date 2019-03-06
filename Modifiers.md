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