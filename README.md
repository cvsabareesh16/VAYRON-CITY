# VAYRON CITY — Professional Game Development Handbook

**A practical, staged production guide for an original open-world action-adventure game.**

Primary pipeline: **Unity 6 + Blender 4.5 LTS + GitHub**  
Initial platform: **Windows PC**  
Later platform: **Android, only after a representative mobile prototype passes performance tests**  
Visual direction: **balanced realistic, cinematic, performance-aware**

> This repository is a production handbook and project plan. It is not a finished game, a guaranteed GTA-quality result, or a promise of zero bugs. Every feature must be implemented, tested and verified on named hardware.

## Creative references, not content to copy

Use broad genre-level lessons from:
- **GTA IV:** grounded urban atmosphere, vehicle weight, pedestrian life and systemic city interactions.
- **GTA V:** mission variety, driving, character switching concepts and open-world activities.
- **GTA VI:** high environmental detail, animation quality, dense world presentation and immersion.

VAYRON CITY must use original maps, characters, dialogue, missions, models, code, audio, UI, names and branding. Do not extract or redistribute Rockstar game files, assets, music, maps, scripts or other protected content.

## Read in this order

1. [Project vision and scope](Documentation/01-Vision-and-Scope.md)
2. [Software and tool directory](Documentation/02-Software-and-Tool-Directory.md)
3. [Recommended tool stack and budget](Documentation/03-Recommended-Stacks-and-Budget.md)
4. [PC setup and project installation](Documentation/04-Installation-and-Project-Setup.md)
5. [Blender environment workflow](Documentation/05-Blender-City-Production.md)
6. [Characters, rigging and animation](Documentation/06-Characters-Rigging-Animation.md)
7. [Materials, textures and asset creation](Documentation/07-Materials-Textures-and-Assets.md)
8. [Unity architecture and packages](Documentation/08-Unity-Architecture-and-Packages.md)
9. [Player, camera and interaction](Documentation/09-Player-Camera-and-Interaction.md)
10. [Vehicles and traffic](Documentation/10-Vehicles-and-Traffic.md)
11. [NPC AI, police and simulation](Documentation/11-NPC-AI-and-World-Simulation.md)
12. [Missions, dialogue and cutscenes](Documentation/12-Missions-Dialogue-and-Cinematics.md)
13. [Open-world layout and streaming](Documentation/13-World-Design-and-Streaming.md)
14. [Audio pipeline](Documentation/14-Audio-Pipeline.md)
15. [Testing, debugging and QA](Documentation/15-Testing-and-Debugging.md)
16. [PC and Android optimization](Documentation/16-Performance-and-Platform-Targets.md)
17. [GitHub, backups and asset licensing](Documentation/17-Version-Control-and-Licensing.md)
18. [Learning plan and milestones](Documentation/18-Learning-Plan-and-Milestones.md)
19. [Troubleshooting guide](Documentation/19-Troubleshooting.md)
20. [Release checklist](Documentation/20-Release-Checklist.md)

## Project principles

- Build one polished Downtown district before expanding to all five districts.
- Use a small prototype to prove every major system.
- Prefer free tools first; buy paid tools only when a tested bottleneck justifies the cost.
- Never install multiple overlapping Unity packages without a reason.
- Keep the Unity editor version and package versions fixed during each milestone.
- Commit small, known-good changes and maintain independent backups.
- Record licenses for every third-party model, texture, font, sound and plugin.
- Profile real builds; do not guess performance from the Editor.

## Current development constraints

The known PC baseline is an HP 15s with Intel Core i3, 8 GB RAM and Intel UHD integrated graphics. This is suitable for learning, documentation, small scenes, greyboxing and modest prototypes. It is not a realistic workstation for building and profiling a huge high-fidelity open world. Work in small scenes, use Eevee previews, close background applications and expect to upgrade hardware if production grows.

The Motorola Edge 60 Fusion is a useful Android test device, but a large PC open world cannot be assumed to run at a fixed frame rate on it. Android needs its own reduced content and performance profile.

## Project status vocabulary

- **Planned:** documented but not implemented.
- **In progress:** being built.
- **Implemented:** exists in the project.
- **Tested:** passed the documented test cases.
- **Verified:** tested on a named hardware/software configuration.

Never mark a feature finished just because a model or script exists.
