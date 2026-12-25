# 19 — Troubleshooting Guide

## Unity compile error

- Read the first error and full file/line.
- Check class and filename consistency for MonoBehaviours.
- Check namespaces and assembly definitions.
- Confirm required packages and references exist.
- Fix one error at a time and allow recompilation.

## NullReferenceException

- Identify which reference is null from the stack trace.
- Check Inspector assignments.
- Check object creation order and lifecycle.
- Add explicit validation and useful error messages.
- Do not hide the exception with broad empty catch blocks.

## Pink materials

- Check active render pipeline.
- Check shader compatibility.
- Reassign or upgrade materials with the appropriate tools.
- Check texture references and import settings.

## Blender-to-Unity scale/orientation issue

- Check metric units.
- Apply transforms when appropriate.
- Check origin/pivot.
- Verify export forward/up axis.
- Test one asset before batch export.

## Missing textures

- Keep predictable relative paths.
- Confirm textures are included and imported.
- Reimport after moving source files.
- Inspect material references.

## Android build failure

- Confirm Android Build Support for the exact Unity editor.
- Check SDK/NDK/JDK configuration.
- Check target/minimum API settings.
- Check plugin platform compatibility.
- Read the full Gradle/manifest error.
- Test a minimal scene before restoring all packages/assets.

## Low frame rate or crash

- Reproduce in a small scene.
- Inspect profiler and memory.
- Reduce active objects and texture sizes.
- Disable expensive effects one at a time.
- Test standalone build on the target device.
- Check thermal throttling and background load.

## Never do this

- Do not randomly delete Unity Library or project folders as a first fix.
- Do not overwrite a working script without a backup.
- Do not change multiple systems simultaneously during diagnosis.
- Do not disable safety checks just to hide a bug.
