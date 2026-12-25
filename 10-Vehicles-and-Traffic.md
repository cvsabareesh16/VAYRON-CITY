# 10 — Vehicles and Traffic

## Build one vehicle first

Do not begin with a large car roster. Build one test vehicle and validate its handling.

## Vehicle prototype components

- Rigidbody or chosen physics body.
- Wheel/contact model.
- Steering.
- Throttle and braking.
- Reverse.
- Suspension.
- Speed-sensitive steering.
- Vehicle camera.
- Collision response.
- Enter/exit interaction.
- Reset/recovery logic.

Choose a physics approach deliberately. A custom Rigidbody vehicle requires careful tuning and testing. A third-party controller must be checked for Unity version, platform, source-code access and license.

## Test cases

- Stationary steering behavior.
- Acceleration and braking.
- Reverse.
- Tight turns and U-turns.
- Uphill/downhill behavior.
- Curbs and uneven surfaces.
- Collision with walls and other vehicles.
- Vehicle reset.
- Different frame rates.
- Keyboard/controller/touch controls if required.

## Traffic prototype

Begin with a few vehicles on a small road graph:
1. Lane/path following.
2. Safe following distance.
3. Intersection priority.
4. Stop/go behavior.
5. Obstacle response.
6. Spawn/despawn beyond player relevance.
7. Recovery from blocked paths.

Do not attempt a fully simulated city traffic system before a single intersection works reliably.

## Vehicle production

Create original vehicle designs or use properly licensed assets. Document performance, collision mesh, LODs, material count and texture use. Never import extracted GTA vehicle models or sounds.
