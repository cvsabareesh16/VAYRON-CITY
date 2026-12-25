# 09 — Player, Camera and Interaction

## Player controller milestones

1. Input actions: move, look, jump, sprint, interact.
2. Ground detection and collision.
3. Walk movement.
4. Camera-relative direction.
5. Rotation smoothing.
6. Jump/fall/landing.
7. Animation integration.
8. Interaction raycast or trigger system.
9. Vehicle enter/exit.
10. Save/restore player state.

## Camera

- Separate camera input from character movement.
- Clamp pitch and tune sensitivity.
- Smooth follow without excessive delay.
- Prevent camera clipping through walls.
- Support camera collision.
- Test indoors, in narrow alleys, on stairs and in vehicles.
- Add settings for sensitivity and inversion.

Cinemachine can help with camera rigs, but the correct setup depends on the installed package version.

## Interaction system

Create a reusable interaction contract:
- Is the target in range?
- Is it visible and usable?
- What action is available?
- What prompt should appear?
- Can the action be cancelled?
- What happens if the target disappears?

Examples: open door, talk to NPC, enter vehicle, use mission marker.

## Acceptance tests

- Character cannot pass through walls.
- Character does not slide uncontrollably on slopes.
- Camera does not invert or clip through common geometry.
- Input works after pause/unpause.
- Interaction prompt disappears when out of range.
- Vehicle entry/exit works at different speeds and positions.
