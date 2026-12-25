# 12 — Missions, Dialogue and Cinematics

## Mission data

Every mission should document:
- Title and narrative purpose.
- Start condition.
- Briefing.
- Objectives.
- Objective completion trigger.
- Failure conditions.
- Checkpoints.
- Rewards/unlocks.
- Required characters, vehicles and locations.
- Dialogue/audio requirements.
- QA test cases.

## Mission state machine

Use clear states:
- Locked.
- Available.
- Active.
- ObjectiveComplete.
- Failed.
- Completed.

Mission transitions must be repeatable and testable after loading a save.

## Dialogue

Store dialogue data separately from UI presentation:
- Speaker ID.
- Dialogue line.
- Subtitle text.
- Audio reference.
- Timing.
- Optional player choice.
- Next dialogue node.

Provide subtitle settings and audio volume controls.

## Cutscenes

Possible workflow:
1. Write beat sheet and shot list.
2. Block camera and character positions.
3. Record temporary dialogue.
4. Animate character actions.
5. Use Unity Timeline and Cinemachine where suitable.
6. Add final audio, subtitles and transitions.
7. Test skipping, replay, interruption and save behavior.

Do not lock the player in a long unskippable sequence without a design reason.

## Originality

Do not copy GTA mission scripts, cutscenes, dialogue, characters, map layouts, soundtrack or UI. Build new stories and gameplay.
