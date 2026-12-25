# 16 — Performance and Platform Targets

## PC first

Define a real baseline:
- CPU/GPU/RAM.
- OS.
- Resolution.
- Graphics settings.
- Target frame rate.
- Representative test scene.

Profile standalone builds. The Unity Editor itself adds overhead.

## Optimization techniques

- LODs for buildings, props and characters.
- Occlusion/frustum/distance culling.
- Instancing for repeated assets where appropriate.
- Texture compression and sensible resolutions.
- Material/shader count reduction.
- Simplified collision.
- Baked lighting where appropriate.
- Limit active NPC and traffic simulation.
- Pool frequently spawned objects.
- Stream scenes and release unused assets.
- Avoid expensive transparent effects and overdraw.

Profile before and after each optimization. Do not optimize by guesswork.

## Android is a separate milestone

- Build a small representative scene first.
- Confirm current Unity Android requirements.
- Use mobile-friendly shaders and URP settings.
- Reduce shadow distance and post-processing.
- Use compressed textures and LODs.
- Reduce active crowds and traffic.
- Profile memory, CPU/GPU, heat and battery.
- Test on actual devices.

The Motorola Edge 60 Fusion is a useful test device but cannot be assumed to run a dense PC-scale city at a guaranteed frame rate.

## Known PC constraint

The HP 15s with Core i3, 8 GB RAM and Intel UHD is a constrained development machine. Keep scenes small, use modest settings and expect slow imports. It is not a reliable benchmark for a high-end final build.
