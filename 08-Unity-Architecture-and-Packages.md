# 08 — Unity Architecture and Packages

## Suggested folder structure

```text
Assets/
  _Vayron/
    Art/
      Characters/
      Environment/
      Materials/
      Textures/
      Vehicles/
    Audio/
    Prefabs/
      Characters/
      Environment/
      Vehicles/
      UI/
    Scenes/
      Bootstrap/
      Test/
      Downtown/
    Scripts/
      Core/
      Player/
      Camera/
      Vehicles/
      AI/
      Missions/
      Dialogue/
      Save/
      UI/
    Settings/
    UI/
  ThirdParty/
```

## Core packages

| Package | Purpose | Add when |
|---|---|---|
| Input System | Keyboard, controller, touch input | At project start |
| Cinemachine | Follow, orbit and virtual cameras | When player camera is prototyped |
| ProBuilder | Greybox level geometry | During blockout |
| AI Navigation | NavMesh and agent navigation | When first NPC test begins |
| Test Framework | EditMode/PlayMode tests | Early foundation |
| Addressables | Managed asset loading | When content size requires it |
| Terrain Tools | Terrain editing | When countryside/terrain is built |
| Shader Graph | Custom shaders in supported render pipeline | Only for specific visual needs |

Official Unity manual: https://docs.unity.com/en-us/engine

## Architecture rules

- Keep systems separated by responsibility.
- Avoid one giant `GameManager` script.
- Use interfaces/events where they reduce coupling.
- Use ScriptableObjects for reusable configuration when appropriate.
- Keep save data separate from scene object references.
- Validate required Inspector references.
- Avoid magic numbers; use named settings.
- Do not suppress compiler errors to force a build.
- Use namespaces and consistent naming.

## Scene strategy

Start with:
- `Bootstrap`
- `Test_Player`
- `Test_Vehicle`
- `Test_NPC`
- `Test_Mission`
- `Downtown_Blockout`

Do not put all systems into the main city scene while they are still unstable.

## Render pipeline choice

URP is the recommended starting point for this project because it offers a flexible path for PC and possible mobile adaptation. HDRP is an alternative for high-end PC visuals, but switching pipelines later can require substantial material, lighting and performance rework. Decide early and test a representative scene.
