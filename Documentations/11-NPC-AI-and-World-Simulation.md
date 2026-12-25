# 11 — NPC AI and World Simulation

## Start with one NPC

Build a small NPC prototype with:
- NavMesh movement.
- Idle and walk.
- Destination selection.
- Basic obstacle/path failure response.
- Player detection.
- One interaction or reaction.

## NPC state model

Possible states:
- Idle.
- WalkToDestination.
- Work/Activity.
- Talk.
- React.
- Flee.
- SeekHelp.
- ReturnToRoutine.

Make transitions explicit and testable. Avoid deeply nested if-statements that are difficult to debug.

## Daily life simulation

A practical staged system:
1. Fixed route and schedule.
2. Time-window-based activity.
3. District-based destinations.
4. Reaction to nearby events.
5. Save important persistent state only where necessary.

Do not simulate every NPC at full detail all the time. Use distance/visibility tiers:
- Near: full animation and decision updates.
- Medium: simplified movement/decision updates.
- Far: abstract schedule or despawn/respawn state.

## Police system

Prototype:
1. Detect a gameplay event.
2. Update wanted/alert state.
3. Dispatch response.
4. Search or pursue.
5. Lose-search conditions.
6. Decay or resolve alert state.

Keep it original and game-appropriate. Build one reliable scenario before adding complexity.

## Crowd and performance

Limit active agents, avoid excessive path recalculation, stagger AI updates where appropriate and profile CPU time. Test crowded areas on target hardware.
