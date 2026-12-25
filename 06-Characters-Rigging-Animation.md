# 06 — Characters, Rigging and Animation

## Character pipeline

1. Write a character brief and reference board.
2. Model a clean base mesh in Blender.
3. Create clothing and accessories as separate manageable components.
4. Retopologize or optimize the mesh for real-time use.
5. UV unwrap and create PBR materials.
6. Rig using Rigify or a suitable custom humanoid rig.
7. Weight-paint and test deformation.
8. Create or obtain licensed animations.
9. Export a test character to Unity.
10. Configure the rig and Animator.
11. Test in the actual player controller.

## Free/low-cost options

- Blender Rigify: built-in rigging workflow.
- Mixamo: free humanoid auto-rigging/animation service subject to Adobe terms; save local copies and check current commercial-use conditions.
- AccuRIG: auto-rigging alternative; confirm current license and output compatibility.
- Rokoko Studio: optional motion-capture workflow; plan limits and license may change.

Mixamo FAQ: https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html

## Paid options

- Character Creator: character generation and clothing pipeline.
- iClone: animation and cinematic workflow.
- Marmoset Toolbag: baking and presentation.
- MotionBuilder: specialist mocap workflows.

Reallusion store: https://www.reallusion.com/store/

## First animation list

- Idle, walk, jog, sprint.
- Start/stop and turn transitions.
- Jump, fall and land if required.
- Interact, talk and gestures.
- Enter/exit vehicle.
- Sit and drive.
- Hit reaction and recovery if the game design requires it.

## Unity import checklist

- Correct scale and orientation.
- Correct rig type and bone mapping.
- Root bone and root motion settings understood.
- Animation loop settings checked.
- Materials and textures assigned.
- Animator transitions and blend parameters tested.
- No foot sliding or severe joint deformation.

Do not use ripped GTA characters, skeletons, animations, voices or other extracted assets.
