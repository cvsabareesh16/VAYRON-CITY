# 14 — Audio Production Pipeline

## Starter workflow

Use Audacity for initial recording and editing. Record clean source audio in a quiet room, monitor levels and keep raw takes.

## Audio categories

- Dialogue.
- Footsteps and foley.
- Vehicles.
- Traffic ambience.
- Environment ambience.
- UI sounds.
- Music.
- Mission stingers.

## Production process

1. Write an audio asset list.
2. Record or create original audio.
3. Keep raw and processed files separately.
4. Edit noise, timing and unwanted silence.
5. Export a consistent game format.
6. Import and configure Unity audio.
7. Add spatial attenuation where appropriate.
8. Mix and test in a representative scene.
9. Add master/music/SFX/dialogue settings.
10. Check clipping, loops, missing files and device changes.

## Middleware options

FMOD and Wwise can support adaptive game audio, but they add integration and licensing considerations. Start with Unity audio. Adopt middleware only when the project needs its advanced event, mixing or profiling workflow.

FMOD license information: https://www.fmod.com/licensing  
Wwise licensing: https://www.audiokinetic.com/

## Voice generation and rights

If using synthetic voices, verify the provider's current commercial license, consent requirements, voice-cloning rules and distribution terms. Do not clone a real person's voice without explicit permission. Keep voice assets and scripts organized by character and line ID.
