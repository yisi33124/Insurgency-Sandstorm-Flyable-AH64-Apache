# Flyable AH-64 Apache (`v1.6.0`)

Flyable two-seat AH-64 Apache attack helicopter mod for *Insurgency: Sandstorm* ([mod.io](https://mod.io/g/insurgencysandstorm/m/yisi)).

This mod adds a flyable two-seat **AH-64 Apache** attack helicopter to *Insurgency: Sandstorm*, featuring dedicated Pilot and Gunner roles, a **Virtual AI Pilot (`F7` / `F8` / `F9`)** for solo gunning, an **always-on highlight-purple aiming laser**, Hydra 70 rocket salvos, a full-traverse M230 30mm chain gun turret, TADS 1x/2x/4x optical zoom, white-hot FLIR thermal imaging, in-flight seat switching, and a custom 2D/3D dual-seat HUD.

> **Repository Scope (v1.6.0+):** Starting with `v1.6.0`, this public repository hosts the **mod documentation, release notes, and the open-source mathematical model & control architecture** of the Virtual AI Pilot ([`docs/AI_PILOT_MATH.md`](docs/AI_PILOT_MATH.md)). Binary UE4 `.uasset` Blueprints (`Content/`) are no longer published on the latest branch (earlier `v1.5.0` assets remain accessible in git history).

To take off, power up the engine by holding **W**, and then thrust upward by holding **Left Shift**. Press **Left Alt** to toggle Auto Hover, or press **F7** to summon the Virtual AI Pilot and jump straight into the Gunner seat.

> **Tip:** It is strongly recommended to **take off manually and climb to a safe altitude before engaging the F7 Virtual AI Pilot** (activating it on the ground or at low altitude carries a crash risk). Once airborne, aim at your target area and press **F9** (or hold **F7**) to lock and update the patrol orbit center.

## Screenshots

| Pilot Cockpit HUD & Hydra 70 | Gunner TADS White-Hot FLIR (2.0x) |
|---|---|
| ![Pilot Cockpit HUD](docs/screenshots/01_pilot_cockpit_hud.jpg) | ![Gunner TADS White-Hot FLIR 2.0x](docs/screenshots/02_gunner_flir_white_hot_1.jpg) |

| Gunner TADS White-Hot FLIR (Courtyard) | Gunner TADS Day Mode (2.0x) | Gunner TADS Day Mode (4.0x) |
|---|---|---|
| ![Gunner TADS White-Hot FLIR Courtyard](docs/screenshots/03_gunner_flir_white_hot_2.jpg) | ![Gunner TADS Day Mode 2.0x](docs/screenshots/04_gunner_tads_day_2x.jpg) | ![Gunner TADS Day Mode 4.0x](docs/screenshots/05_gunner_tads_day_4x.jpg) |

## What's New in v1.6.0
- **Virtual AI Pilot (`F7` / `F8` / `F9`)**: Solo players can summon a server-authoritative AI pilot (`F7`) to fly the helicopter while operating the Gunner TADS & M230 chain gun. Pressing `F7` from the Pilot seat atomically swaps you into the Gunner seat and locks an orbit anchor wherever your crosshair is aimed (up to `2000 m`).
- **Two Combat Flight Modes (`F8`)**:
  - **ORBIT CW**: Tight nose-in clockwise strafing orbit (`85 m` radius, `65 m` AGL) with aggressive `-18° to -40°` nose-down pitch lock and exact 3D rotor thrust/lift compensation so the turret always has a clear downward firing arc.
  - **EVASIVE**: Randomized lateral tangent / figure-8 gunship maneuvers (`70 m` AGL) to disrupt RPG lead while keeping the nose constrained toward the target zone.
- **Live Target Anchor Refresh (`F9` or Hold `F7`)**: Re-lock the AI orbit center onto a new target spot at any time without disengaging the AI pilot.
- **3D Obstacle Avoidance & Safety Envelopes**: `6.67 Hz` terrain-AGL probe + `6 m` radius forward sphere sweep with automatic climb/slide and adaptive radius expansion, anti-flip leveling (`58° / 55°`), smooth braking handoff back to Auto Hover, and instant human takeover when a player enters the Pilot seat.
- **Always-On Highlight-Purple Aiming Laser**: Visible to both Pilot and Gunner from the M230 muzzle to the exact `2000 m` camera trace point, providing zero-parallax confirmation of where `F7` / `F9` will lock the AI anchor.
- **Open Flight-Control Math**: Complete equations for outer-loop guidance, centripetal feedforward, exact 3D force/lift decoupling at `-40°` nose-down pitch, inner-loop attitude PD, and 3D sphere-sweep obstacle avoidance are documented in **[`docs/AI_PILOT_MATH.md`](docs/AI_PILOT_MATH.md)**.

## Features
- **Pilot Seat**: Full helicopter flight controls + **Hydra 70 Rockets** (38 rockets total, 19 twin-rocket salvos, 25s auto-reload) + **3D Windshield Pilot HUD** (live heading compass, pitch ladder, roll bar, calibrated speed/altitude tapes, and rocket ammo/reload warning).
- **Gunner Seat (TADS)**: **M230 30mm Chain Gun** (625 RPM, full turret traverse with parallax convergence) + **1.0x / 2.0x / 4.0x** optical zoom + **White-Hot FLIR Thermal Imaging** (enemy & vehicle heat signatures, movement-based heat tiers, 25s corpse cooling, dim friendly IFF silhouettes, depth-based occlusion, and clean CustomDepth restoration for theater mod compatibility).
- **In-Flight Seat Switching**: Press **F5** (Pilot) or **F6** (Gunner) to switch seats while flying. When both seats are occupied, the Pilot and Gunner can safely swap seats mid-air by pressing **F6** and **F5**, respectively, within 3 seconds of each other.

## Controls

### Flight Controls (Pilot)
- **W / S**: Engine Power Up / Down
- **Left Shift / Z**: Thrust Up / Down
- **A / D**: Yaw Left / Right
- **Up Arrow / Down Arrow**: Pitch Down / Up
- **Left Arrow / Right Arrow**: Roll Left / Right
- **Left Alt**: Auto Hover

### Virtual AI Pilot (Pilot or Gunner)
- **F7** *(Tap)*: Summon Virtual AI Pilot (auto-swaps Pilot to Gunner if Gunner seat is empty) / Dismiss AI Pilot (smoothly brakes & hands off to Auto Hover)
- **F8**: Toggle AI Flight Style (`ORBIT CW` ↔ `EVASIVE`)
- **F9** *(or Hold **F7** for `0.45 s`)*: Refresh AI orbit anchor to current purple laser aim point

> **Tip:** Take off manually and climb to a safe altitude before engaging **F7** (low-altitude/ground activation carries a crash risk), then press **F9** to lock your patrol orbit center.

### Weapons, Seats & TADS
- **Spacebar** *(Pilot)*: Fire Hydra 70 Rockets (2-rocket salvo)
- **Left Mouse Button** *(Gunner)*: Fire M230 30mm Chain Gun
- **Right Mouse Button** *(Gunner)*: Cycle TADS Optical Zoom (`1.0x` / `2.0x` / `4.0x`)
- **; (Semicolon)** *(Gunner)*: Toggle FLIR Thermal Imaging (`DAY` / `WHITE HOT`)
- **F5 / F6**: Switch to Pilot / Gunner Seat

### How to Customize Flight Controls (`Game.ini`)
Go to:
`%localappdata%\Insurgency\Saved\Config\WindowsClient\`

Create or edit `Game.ini` and paste the following section (all 11 flight & auto-hover keys below support standard UE4 key names):

```ini
[/yisi/ah64/BP_AH64_Player.BP_AH64_Player_C]
KeyEngineUp=W
KeyEngineDown=S
KeyYawLeft=A
KeyYawRight=D
KeyRollLeft=Left
KeyRollRight=Right
KeyPitchUp=Down
KeyPitchDown=Up
KeyThrustUp=LeftShift
KeyThrustDown=Z
KeyAutoHover=LeftAlt
```

Save the file and set `Game.ini` to **Read-Only** so the game does not reset your bindings.
*(Note: AI Pilot `F7`/`F8`/`F9`, weapon firing, seat switching, TADS zoom, and FLIR toggling use the default keys listed above.)*

## Mutators & Server Configuration
Add the mutators to your map travel or server startup command line. For example:

```text
-mutators=EverywherePlayableHeli
```
or to spawn players directly in a flying Apache at round start:
```text
-mutators=SpawnInHelicopter,EverywherePlayableHeli
```

- **EverywherePlayableHeli**: Removes restricted areas and expands the playable airspace so you will not hit the "You will die in 10 seconds" out-of-bounds timer when flying high. You can configure the extra height and width in `Game.ini`.
- **SpawnInHelicopter**: Spawns a player in a flying AH-64 at the start of the round. It should be used together with `EverywherePlayableHeli`. To spawn the helicopter parked on the ground on standard maps, use the **CustomObjects** mod with the asset path below.

### Server `Game.ini` Configuration
```ini
[/yisi/Mutators/BP_EverywherePlayableHeli.BP_EverywherePlayableHeli_C]
fPAExtraHeight=100.000000
fPAExtraWidth=100.000000

[/yisi/Mutators/BP_SpawnInHelicopter.BP_SpawnInHelicopter_C]
fSpawnHeight=8000.000000
bRestrictToTeam=False
iHelicopterTeam=0
tPilotClassName=Commander
```
- `fPAExtraHeight` / `fPAExtraWidth`: Extra playable height and width for helicopter airspace.
- `fSpawnHeight`: Spawn altitude above the spawn zone (keep it high since the helicopter spawns airborne).
- `bRestrictToTeam`: Set to `True` to restrict spawning to one team (`iHelicopterTeam=0` for Security, `1` for Insurgents).
- `tPilotClassName`: Restricts airborne spawning to a specific class (remove this line to allow any class).

## Other Notes
- **Singleplayer / Local Admin Console Spawn**:
  `Summon BP_AH64_Player_C`
- **CustomObjects Mod Asset Path**:
  `Assets=BlueprintGeneratedClass'/yisi/ah64/BP_AH64_Player.BP_AH64_Player_C'`

## Download (mod.io)
- [Flyable AH-64 Apache on mod.io](https://mod.io/g/insurgencysandstorm/m/yisi)

## Credits & Special Thanks
- Huge thanks to **[Moot1n](https://github.com/Moot1n)** for the open-source [Controllable Helicopter](https://github.com/Moot1n/Insurgency-Sandstorm-Controllable-Helicopter) (Blackhawk) project, which provided the core concepts, helicopter flight controls, and mutator framework that made this AH-64 Apache mod possible.
- Special thanks to **[Pyr4mus](https://mod.io/u/pyr4mus)** for the [ThermalScope](https://mod.io/g/insurgencysandstorm/m/thermalscope) mod, which provided valuable inspiration and technical insights for dynamic thermal imaging and cooling behavior.
