Vertex Lightmapper does not make permanent changes to your meshes! Reimporting your meshes will discard any changes that Vertex Lightmapper has made. The tool holds baked data separately and will reapply it if present.

# Preferences
`Edit -> Preferences -> Vertex Lightmapper`

The Vertex Lightmapper preferences provide options to preview the retro effects built into the provided shaders. These settings will be overidden in play mode / the built game. See the Shader API section below for more information.

# Vertex Lightmapper
### To vertex stream or to not vertex stream
Vertex Lightmapper supports Unity's Additional Vertex Stream feature, which allows additional mesh data to be stored in Mesh Renderer components to override the mesh on a per Mesh Renderer level.

This allows objects referencing the same mesh to have per-object (instanced) lighting. When disabled, the mesh as it sits in Unity's asset database will be baked into, which applies the baked lighting to all object instances using the mesh.

The use of Vertex Lightmapper in the context of BallisticNG is to bake information into unique objects that are prepared ahead of time in Blender, so the use of Additonal Vertex Streams is not enabled by default. If you'd like to enable this feature, you can do it per-object with the Bake Options script, or globally for the scene in the Vertex Lighting window. More details on this are documented below.

### Your First Bake
* **In your mesh import settings, tick `Read/Write Enabled`** and apply.
* Make sure all of your materials are using a shader that use vertex colors or vertex tangents (see the shaders section below).
* Open the Vertex Lighting window by navigating to `Window -> Rendering -> Vertex Lighting`.
* Select any objects you'd like to bake lighting for (or the root object of a heiarchy if you'd like to bake for all child objects) and click **Expose Selection**. If you have selected a root object, click **yes** on the Affect Children dialog.
* Click **Bake Lighting**.

_Note: You can use the Bake Options script to have the lightmapper ignore objects that are marked to be baked using the steps above. This can be useful if you'd like a more subtractive approach to flagging out objects._


***

### Bake Options
`Add Component -> Vlm -> [Vlm] Bake Options`
Bake Options allows you to control what the lightmapper does on a per-object level.

* **Ignore Lightmapper**: The object will be ignored if it's exposed. This includes not casting shadows.
* **Cast Shadows**: Whether the object can cast shadows.
* **Recieve Shadows**: Whether the object will recieve shadows.
* **World Up Shadows**: Whether shadows baked for the object will be cast from world up, instead of the directional of a light.
* **Encode In Tangents**: Whether light information will be baked into vertex tangents instead of vertex colors, freeing up the vertex colors to be used by soimething else. _You'll need a shader that reads the vertex tangents for this!_
* **Use Vertex Stream**: Whether the mesh data will be stored in an Additional Vertex Stream, allowing instanced lighting across objects that share meshes.

### Light Settings
Vertex Lightmapper supports Unity's native Directional, Point and Spot lights. The following properties are used:
* Range
* Color
* Intensity
* Shadow Type

_Hard / Soft shadows do not matter. As long as Shadow Type is set to anything other then No Shadows, shadows will be baked._

### Light Sponges
`GameObject -> Light -> [Vlm] Light Sponge` or `Add Component -> Vlm -> [Vlm] Light Sponge`

Vertex Lightmapper is effectively just baking realtime lighting, so natural dark areas will not be created by the tool. To work around this you can use Light Sponges, which absorb ambient and indirect light from GI areas in a spherical or cuboid configuration.


### Gi Areas
`GameObject -> Light -> [Vlm] Gi Area` or `Add Component -> Vlm -> [Vlm] Gi Area`

Gi Areas allow you to bake a directional light bouncing once from surfaces inside of a defined voxel area. The surface color is not sampled, the directional lights color is carried through the bounce.

It's reccomended that you create several GI areas instead of a single large one, as this is a voxel based approach and can be quite memory intensive. Bounces will leak out of the area, so having multiple areas allows you to separate GI bounces into smaller and less memory intensive tasks.

***


### Vertex Lighting Window
The vertex lighting window has a few settings that you can tweak before you bake.

* **Bounce Light**: Whether directional lights will be bounced (requires Gi Areas)
* **Bounce Distance**: The distance light travels once it has bounce.
* **Bounce Intensity**: The intensity of the bounced light
* **Bounce Cone Angle**: The spread of the light bounce in degrees.
* **Bounce Cone Minimum Distance**: The minimum distance between each calculated bounce.

* **Shadow Bias**: How far away from each vertex along it's normal to raycast for shadows. Adjusting this can help reduce errors near overlapping geometry.
* **Backface Shadows**: Whether backfaces can be hit for determining if something is shadowed.

* **Ambient Source**: The ambient source from the Unity scene to use when baking. This is a mirror of the settings available in Unity's Lighting window.

* **Load / Save**: Manually load settings from / save settings to to the scene. Loading is done automatically on scene load and saving when baking lights, this is just here as a backup.

* **Auto Apply On Load**: Automatically load baked vertex color information on scene start. Disabling this allows you to manually trigger the loading on a per-object basis via your own code.

* **Always Use Vertex Streams**: Regardless of Bake Options script settings, always use Additional Vertex Streams instead of directly baking data into meshes.

### Manually Apply Lighting
If you've disabled `Auto Apply On Load` then you can manually trigger the light loading by calling `Apply` in the [VlmData](https://github.com/bigsnake09/Vertex-Lightmapper-2/blob/master/Assets/Vertex%20Lightmapper/Vlm/VlmData.cs) script.

_Note: The VlmData script is removed when starting a new bake, even if an object is not included in the bake. It is better to store a reference to the object and use GetComponent to grab the VlmData script._

# Shaders
If you're not interested in the shaders portion of this tool then you can remove the `Assets -> Vertex Lightmapper -> Shaders` folder. Just note you'll need shaders that work with a meshes vertex colors / tangents to use this tool!

### The Shaders
Vertex Lightmapper comes with three shaders from BallisticNG:
* Standard (VLM) and Standard (VLM - No Batching). Two uber shaders with a suite of retro effects and loads of controls for different rendering modes to create a variety of effects.
* VLM Terrain. Tri-planar mapped terrain shader with RGBA vertex color blending (controlled via vertex tangents - use **Encode In Tangents**), retro effects, distance UV scaling and perlin noise color tinting.

These two shaders are documented on BallisticNGs modding site:
* [Standard Shader](https://ballisticng-documentation.readthedocs.io/en/latest/unity_tools/shaders/shader_standard.html)
* [VLM Terrain](https://ballisticng-documentation.readthedocs.io/en/latest/unity_tools/shaders/shader_terrain_advanced_plus.html)

These

### Shader Settings API
The shader settings API provides a simple class ([Shaders.ShaderSettings](https://github.com/bigsnake09/Vertex-Lightmapper-2/blob/master/Assets/Vertex%20Lightmapper/Shaders/ShaderSettings.cs)) to set the retro effects shader uniforms. You can use this to configure the effects how you like, or to provide options for players to configure them.

These shader uniforms need to be set ahead of time, so the default settings are auto set as Unity intializes.

* **ClippingDistance** : The maximum render distance for retro shaders which have distance clipping enabled in the material. When VertexSnap is true, the distance of each vertex is quantized to a grid. Set to zero to disable clipping.
* **VertexSnap**: Whether vertices should be snapped to screen space units. Only applies to materials which have the option enable.
* **VertexSnapAmt**: The strength of vertex snapping.
* **VertexSnapClipGridSize**: The grid size to use when clipping distance is also enabled.
* **AffineTextureMapping**: Whether texture affine mapping is enabled on materials which have it enabled. Regular UV <> Affine Uv blend can be controlled per material.
