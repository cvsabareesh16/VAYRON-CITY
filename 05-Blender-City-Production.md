# 05 — Blender City Production Pipeline

## Stage A: Reference and blockout

1. Draw a top-down plan of Downtown.
2. Define district boundary and a consistent world scale.
3. Mark primary roads, secondary roads, intersections, sidewalks and pedestrian routes.
4. Mark landmarks and building footprints.
5. Use simple boxes first. Do not detail buildings before the street layout is proven.
6. Test a small export in Unity.

## Stage B: Road construction

- Use curves or modular mesh segments for straight roads and bends.
- Define lane widths and sidewalk dimensions in a project standard.
- Build intersections as separate modules or carefully joined meshes.
- Create curb, gutter, crossing and pavement modules.
- Keep road collision simple.
- Verify vehicle turning radius and pedestrian crossing continuity in Unity.

## Stage C: Building kit

Create reusable pieces:
- Ground-floor retail frontage.
- Office/residential wall modules.
- Window, door and balcony modules.
- Roof and parapet modules.
- Corner and transition modules.
- Fire escape and service access modules.

Use a grid so modules fit together. Keep hero buildings unique and background buildings modular.

## Stage D: Procedural variation

Use Geometry Nodes for:
- Repeating windows and facade panels.
- Scattering street furniture along curves.
- Placing vegetation on suitable surfaces.
- Generating variations from approved modules.
- Creating cables, fences and barriers.

Always inspect generated geometry, apply or bake procedural results for export when appropriate, and create optimized game meshes.

## Stage E: Roads and city data

Blender GIS/OpenStreetMap data can be useful as a reference or starting blockout. Check the source data license and attribution requirements. Imported map data is not automatically a finished game-ready city: buildings may be missing, footprints may be incomplete, elevations may be wrong, and interiors/UVs/materials/collisions will still need work.

## Stage F: Optimization

- Use separate render and collision meshes.
- Remove hidden geometry where safe.
- Create LOD variants for distant objects.
- Use sensible texture sizes.
- Reuse materials and trim sheets.
- Set origins/pivots intentionally.
- Avoid excessive modifiers on final export meshes.

## Stage G: Export to Unity

1. Select only the objects for the export batch.
2. Apply transforms where appropriate.
3. Check object origins and names.
4. Export FBX or glTF/GLB based on the asset and tested importer.
5. Import into a clean Unity test scene.
6. Check scale, axes, normals, UVs, materials, textures, animations and colliders.
7. Save a working export preset and document it.

## Asset naming

Examples:
- `BLD_Downtown_Office_A_01`
- `RD_MainAvenue_Straight_01`
- `RD_Intersection_Cross_01`
- `PROP_StreetLamp_A_01`
- `VEG_PlaneTree_A_01`

## Completion test

A city block is not finished until the player and vehicle can navigate it, collision works, assets do not float or z-fight, and performance is measured in a standalone build.
