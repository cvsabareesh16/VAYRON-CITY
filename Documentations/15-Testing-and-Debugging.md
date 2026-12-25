# 15 — Testing, Debugging and Quality Assurance

## No-zero-bug promise

No complex game can honestly be guaranteed to have zero errors on all systems. The professional goal is to catch errors early, reproduce them, fix root causes and prevent regressions.

## Work-session checklist

1. Confirm the correct Unity editor version.
2. Check Git status and pull changes.
3. Read existing Console errors before editing.
4. Make a backup or commit before risky work.
5. Change one system at a time.
6. Save and wait for compilation.
7. Fix the first compiler error before later cascading errors.
8. Test in an isolated scene.
9. Test integration.
10. Commit only known-good changes.

## Bug report template

- Title:
- Unity version:
- Operating system/device:
- Scene:
- Object/system:
- Exact error and stack trace:
- Steps to reproduce:
- Expected result:
- Actual result:
- Recent changes:
- Screenshot/log:

## Test layers

- Unit tests: pure logic and data.
- Integration tests: player-camera, vehicle-input, mission-trigger, save-load.
- Playtests: real gameplay paths.
- Build tests: Development Player and Release build outside Editor.

## Common bug classes

- Missing serialized references.
- Incorrect object tags/layers.
- Input action not enabled or wrong binding.
- Physics update timing errors.
- Null references.
- Incorrect scene/build profile.
- Wrong import axes/scale.
- Unsupported shader/material.
- Missing texture/audio references.
- Asset/package version conflicts.
- Save format mismatch.

## Performance QA

Measure frame time, CPU/GPU time, memory, loading, draw calls/batches where relevant, and thermal behavior on real target hardware. Test representative busy scenes, not only empty scenes.
