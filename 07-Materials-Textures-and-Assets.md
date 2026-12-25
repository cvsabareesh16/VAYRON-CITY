# 07 — Materials, Textures and Asset Library

## PBR material basics

A typical physically based material may use:
- Base Color/Albedo.
- Normal map.
- Metallic map or scalar.
- Roughness or Smoothness (workflow-dependent).
- Ambient occlusion where appropriate.
- Emission for lights/screens.

Understand how the source tool and Unity shader interpret channels. Do not assume Blender Principled BSDF settings transfer identically to Unity materials.

## Free texture tools

- Krita: hand-painted textures and masks.
- GIMP: image cleanup and channel editing.
- Blender: procedural materials and baking.
- Material Maker: node-based material authoring; verify current build and license.
- AmbientCG and Poly Haven: free asset libraries, but verify each asset's current license and attribution rules before use.

## Paid tools

- Substance 3D Painter: professional 3D texture painting.
- Marmoset Toolbag: baking and asset look-dev.
- Adobe Photoshop: image editing.
- Quixel/Fab assets: check the listing's current license and format support.

## Material palette standard

Record exact HEX values in the art bible. Initial palette examples:
- Asphalt `#292D32`
- Concrete `#8B9095`
- Warm stone `#B7A58D`
- Glass blue `#416A82`
- Foliage `#3F6848`
- Warm street light `#F2C078`

These are starter values, not final art direction. Check appearance under the project's lighting and color space.

## Asset register

For every third-party asset record:
- Asset name.
- Creator/publisher.
- Source URL.
- Download date.
- License name and version.
- Attribution requirement.
- Whether modification is allowed.
- Whether commercial game distribution is allowed.
- Any redistribution restrictions.

Do not assume a free download means unrestricted commercial use.
