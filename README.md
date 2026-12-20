# Dynmap test builds

Unofficial builds from this fork, not an official release. Both run on Minecraft 26.1–26.4.1 (Fabric) and are built from Dynmap's `fabric-26.1` module, which covers all of 26.x. Needs Fabric Loader >= 0.18.3, Fabric API and Java 25.

## Dynmap-CE-3.10.1-dev.2-fabric-26.4.1.jar (recommended)

Faster tile rendering. Source: CPolarBear/dynmap branch `render-skip-air-sections` @ `cac5937` = the dev.1 build below + one commit.

Rays now skip whole 16-block sections of air (the sky above terrain, the End void) instead of stepping through them one block at a time. Tested on a Fabric 26.4.1 server with the default hi-res maps; render time per tile, before -> after:

| Map | Before | After |
|---|---|---|
| Overworld surface | 163 ms | 20 ms |
| Overworld cave | 124 ms | 43 ms |
| Overworld flat | 74 ms | 37 ms |
| Nether | 43 ms | 9 ms |
| End | 126 ms | 7 ms |

Every rendered tile is byte-identical to the dev.1 build (overworld, Nether and End).

- MD5: `461ef0c28d4d21199748f5df74e300f4`

## Dynmap-CE-3.10.1-dev.1-fabric-26.4.1.jar (previous)

Source: CPolarBear/dynmap `v3.0-community-edition` @ `089ff22` = upstream `ce-3.10.0` + one commit allowing Minecraft 26.4.1. Kept as a fallback.

- MD5: `05fd7f8a13240359950f357adabb3fcc`

Earlier test builds (3.x-Dev for 26.1–26.3, 3.10.0 for 26.1–26.4) are in this branch's history.
