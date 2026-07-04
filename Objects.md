## MOPs Camera Blender (Plus)

![blend](https://github.com/toadstorm/MOPS_wiki_gifs/blob/master/obj/cam_blend.gif)

MOPs Camera Blender takes one or more input cameras and blends both the *transforms* (position, orientation, scale) and the *attributes* (focal length, aperture, focus distance) smoothly along an automatically generated path. 

If the generated path isn't exactly to your liking, you can use the "Edit Curve" button to quickly expose Bezier controls to fine-tune the interpolation. If it's still not perfect enough, you can use any SOP tools to resample and tweak it however you like. You can even use MOPs nodes to alter the path to your liking... MOPs Aim, MOPs Transform, and any other node that impacts position or orientation can be used to adjust the output camera. Just remember that the aim axis for cameras is -Z, not +Z!

You can also add procedurally-generated camera shake, or even a physical spring-like force to the camera as it moves. By default, camera shake is position-based, so the camera won't shake if it isn't moving. If you want more control, set the noise to be Time-Varying under the Noise Properties tab, and then you can keyframe the intensity however you like.

If you're using a third-party render engine with special camera attributes you need to blend, you can add those by name (glob matching is supported) via the Extra Camera Parameters parameter. Note that if you import a *ton* of parameters, the blending operation might slow down a bit.

## MOPsCam (Plus)


https://github.com/user-attachments/assets/5912cb5d-9ad1-4899-a2f9-1949731adaad

The MOPsCam is a KineFX-powered camera rig designed to create easy cinematic camera animation. It can operate in a "handheld" mode like a typical Houdini camera or with a crane rig including a dolly, column, boom, and gimbal. Both rigs have easy controls for aiming, depth of field, shake, physics, and more. Most controls can be directly operated from the tool state (hit Enter in the viewport).

Because the rig is KineFX-based, advanced users can export the rig to a separate SOP network to be further manipulated for better control. The finished rig then drives the output transform that the final camera is parented to.