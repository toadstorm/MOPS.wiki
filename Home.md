# MOPS WIKI DOCS #

MOPs (Motion OPerators for Houdini) is a set of tools for SideFX Houdini that are intended to simplify and automate common motion graphics processes in Houdini. 

## MINIMUM REQUIREMENTS ##

Houdini 16.5 or higher (any license type)

## INSTALLATION ##

1. Download the desired release from the [Releases](https://github.com/toadstorm/MOPS/releases) page and extract it to the desired location, or `git clone https://github.com/toadstorm/MOPS.git`.
2. Add to your houdini.env file as follows:
* `MOPS = /path/to/your/MOPS/folder`
* `HOUDINI_PATH = $MOPS;&`
If you already have a HOUDINI_PATH defined, you just need to append $MOPS to it, but make sure that `&` is the last item.
On Windows, the separator to use between paths is `;`. On OSX and Linux, use `:`, for example:
`HOUDINI_PATH = $MOPS:&`
3. Start Houdini and hit the "+" button on the right of your shelf tabs. From the Shelves menu, you should see a shelf named "MOPs". Enable it. That's it! You're ready to go. If you don't see any MOPs nodes, try jumping into a Geometry network.

## NODE LIST ##
The following is a list of all MOPs nodes you can use. For detailed help per-parameter, consult the internal Help page for each node. These links are just for a general usage overview.

### Generators ###
[MOPs Explode](https://github.com/toadstorm/MOPS/wiki/Generators#mops-explode) - Breaks the individual faces of a polygon into MOPs packed primitives.

[MOPs Instancer](https://github.com/toadstorm/MOPS/wiki/Generators#mops-instancer) - Creates and arranges copies of things.

[MOPs Subdivider](https://github.com/toadstorm/MOPS/wiki/Generators#mops-subdivider) - Divides and rotates polygon faces.

[MOPs Sweep Spline](https://github.com/toadstorm/MOPS/wiki/Generators#mops-sweep-spline) - Turns curves (splines) into polygons, with many output options.

### Falloffs ###

### Modifiers ###

### Tools ###
