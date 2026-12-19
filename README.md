# 30 FPS Air Physics

**English** | [Español](README.es.md)

A mod for **CTR Nitro-Fueled** (PS4 USA, CUSA13795 v1.21) on the 0.9.9 PC port.

It makes your kart gain and lose speed in the air exactly as it does at 30 FPS on console, even if you play at 60, 120, 144 FPS or higher.

> **Test version (0.1.0).** It was tested outside the game, using the game's real speed function. It still needs to be confirmed in actual play. Use it in **local mode** only.

## The problem

While your kart is in the air, the game keeps updating its speed every frame. Those changes are very small, and the game rounds them.

- **At 30 FPS**, each change is big enough to count.
- **Above roughly 34 FPS**, the change is smaller than the rounding step and gets lost. Your speed nearly freezes in the air.
- **If you are far above your top speed without a boost**, rounding does the opposite: you lose the extra speed faster.

## How higher FPS affects you

Compared with 30 FPS, without the mod:

| In the air | Effect | What happens |
|---|---|---|
| Accelerating below your top speed | Disadvantage | You do not regain speed |
| Far above your top speed, no boost | Disadvantage | You lose the extra speed faster |
| Releasing the accelerator or braking | Advantage | You barely lose speed |
| At top speed or boosting, while accelerating | Same | No difference |

## What the mod does

In the air, it updates speed **30 times per second**, whatever your frame rate. The game still looks and moves at your full FPS.

It removes the disadvantages and the advantage alike. It also applies to computer-controlled karts.

## Results

Speed after 1 second in the air, with a Speed-class kart (top speed 2425):

| Case | Starting speed | 30 FPS | 60 FPS, no mod | 144 FPS, no mod | 60 and 144 FPS, with mod |
|---|---|---|---|---|---|
| Accelerating | 1940 | 2124 | 1940 | 1939 | **2124** |
| Releasing or braking | 1940 | 1510 | 1936 | 1939 | **1510** |
| Far above top speed, no boost | 3638 | 3133 | 2991 | 2625 | **3133** |
| +800 boost, accelerating | 3225 | 3225 | 3225 | 3225 | **3225** |

At other frame rates there may be a very small difference, equal to a single update.

**Most noticeable** on long jumps, especially if you take off slowly. **Barely noticeable** on short hops, or if you are already at top speed or boosting.

## What does not change

- Speed on the ground: acceleration, braking, drifting and boosts.
- Jump height and gravity.
- The game at 34 FPS or below.

## Limitations

- It does not fix the delay before takeoff, which can vary by one frame.
- It does not change how the kart takes off from ramps and crests.
- It does not cover some special jumps during the 2 seconds after an effect that slows you down.

## Installation

1. Download `Aire-Como-30FPS-0.1.0.zip`. Do not extract it.
2. Add it from the mods section of the port's launcher.
3. Enable it and start the game.

To remove it, disable it in the launcher. It does not modify the game's files.

## How to check that it works

In Time Trial, find a long jump and repeat it with and without the mod. It is easier if you can see your speed on screen.

- **Accelerate** through the whole jump, taking off slowly and without a boost: with the mod, your speed should **go up**.
- **Release the accelerator or brake** in mid-air: with the mod, your speed should **drop noticeably**.

## Online play

Untested and not recommended. The mod does not block online play, but it does change your kart's speed.

## Testing

Using the game's real function, run outside the game:

- 20,000 random flights from 60 to 240 FPS: all within one update of the 30 FPS result.
- 600,000 cases that should not change (on the ground, in reverse, and at 34 FPS or below): no changes.
