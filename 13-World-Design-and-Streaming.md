# 13 — World Design and Streaming

## Five district identities

1. Downtown — commercial core and skyline.
2. Old Quarter — compact historic streets and local shops.
3. Waterfront — harbour and promenade.
4. Residential Heights — homes, apartments, parks and services.
5. Industrial Belt — warehouses, logistics and utility corridors.

## Downtown-first production

1. Draw top-down district plan.
2. Set scale and boundaries.
3. Place road centerlines and intersections.
4. Add sidewalks and pedestrian links.
5. Place building footprints and landmarks.
6. Build modular exterior assets.
7. Add lighting, signs, street furniture and vegetation.
8. Add collision and navigation.
9. Test player and vehicle traversal.
10. Polish one complete route and one mission.

## World streaming

When the world grows, decide on additive scene loading or another tested streaming approach. Define:
- Cell/district boundaries.
- Load/unload distance.
- Persistent player and mission state.
- Cross-boundary traffic/NPC rules.
- Shared asset management.
- Save behavior during transitions.

Test repeated transitions, rapid travel, missing references, duplicate objects, memory growth and save/load.

## Scale decisions

Do not assume 30 km² is feasible before profiling a representative block. Measure:
- Asset creation time.
- Memory usage.
- CPU/GPU time.
- Object counts and visibility.
- Traversal time.
- Scene loading.
- Number of simultaneous NPCs and vehicles.

## Interiors

Prioritize a small number of useful interiors. Test door transitions, lighting, navigation, occlusion, save state and return-to-world behavior.
