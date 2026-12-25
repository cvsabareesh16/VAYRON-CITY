# 04 — Installation and Project Setup

## Before installing

The known HP 15s baseline (Core i3, 8 GB RAM, Intel UHD) is limited. Start with a small project. Keep free disk space, close heavy applications and avoid rendering while Unity imports assets.

## Install Unity

1. Download Unity Hub from https://unity.com/download
2. Sign in and install one supported Unity 6 editor version.
3. Add Windows Build Support (IL2CPP) if you intend to create Windows release builds.
4. Add Android Build Support only when starting the Android milestone. Include the SDK/NDK tools and OpenJDK recommended by that Unity editor version.
5. Create a project using Universal 3D (URP).
6. Name it `VayronCity`.
7. Create and save a scene named `Bootstrap`.
8. Add the scene to the active Build Profile's scene list.
9. Build and run this empty scene before importing third-party assets.

Unity version-specific installation and build guidance: https://docs.unity.com/

## Install Blender

1. Download Blender 4.5 LTS from https://www.blender.org/download/
2. Install the official build.
3. Open Blender and set metric units.
4. Save a starter file.
5. Create collections: `00_Reference`, `01_Roads`, `02_Buildings`, `03_Props`, `04_Vegetation`, `05_Lighting`, `99_Export`.
6. Create a cube, export it, import it into Unity and verify scale and orientation.

Blender 4.5 manual: https://docs.blender.org/manual/en/4.5/

## Install Git

1. Install Git for Windows from https://git-scm.com/downloads
2. Install GitHub Desktop from https://desktop.github.com/ if a visual workflow is easier.
3. Sign into the GitHub account that owns `cvsabareesh16/VAYRON-CITY`.
4. Clone the repository to a project folder.
5. Keep the Unity project folder inside the cloned repository only if disk space permits and the repository ignore rules are correct.
6. Commit a small README change and push it as a test.

## Unity starter packages

Open Window > Package Manager. Add packages only when needed:
- Input System: input actions and device support.
- Cinemachine: camera rigs and camera behavior.
- ProBuilder: greyboxing and blockout geometry.
- AI Navigation: NavMesh-based navigation.
- Test Framework: automated tests.
- Addressables: asset organization/loading when project complexity requires it.

Package names, versions and setup steps can change. Use the Package Manager version compatible with the selected editor. Do not install every package on day one.

## Project version record

Create `Documentation/Project-Versions.md` and record:
- Unity editor version.
- Render pipeline and package versions.
- Blender version.
- Git version.
- Target operating system.
- Target graphics API.
- Plugins and asset versions.
- Date each version was last verified.
