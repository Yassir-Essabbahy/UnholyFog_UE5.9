# UNHOLY FOG

A **PSX-era third-person psychological horror survival prototype** built in **Unreal Engine 5.9**, inspired by *Silent Hill (1999)*.

Trapped on a fog-choked forest highway under falling ash, you must hold your ground against relentless silhouettes emerging from the mist—armed with a pistol, a dim weapon-mounted flashlight, and your nerves—as waves escalate into towering giant entities.

---

## Features

- **PSX / Silent Hill Visual Pipeline**
  - Custom post-process shader (`M_PP_PSX`) with retro pixelation and color quantization
  - **Cold Moss** atmospheric color grading, dense fog wall, and twisted forest road framing (`L_FogRoad`)
  - Niagara VFX for drifting ash (`NS_FallingAsh`) and combat blood impacts (`NS_HitBlood`)
  - Weapon-mounted dim flashlight (`F` toggle with click audio) and pistol muzzle flash + camera shake (`CS_PistolFire`)
- **Combat & Escalating Waves**
  - Enhanced Input pistol combat (fire, reload, sprint, flashlight) with retargeted locomotion & weapon animations (`ABP_Cop_Pistol`)
  - NavMesh-driven wave spawner (`BP_FogSpawner`) that spawns enemies hidden inside the fog wall and scales pressure every wave
  - **Milestone Boss — The Fog Giant (`BP_FogGiant`)**: Spawns every 5th wave (Wave 5, 10, 15…) at 4× scale with 375 HP (15 hits), slow stalking movement, and synchronized heavy footsteps (`GiantFootstep`)
- **Clean UE5 Blueprint Architecture**
  - **Decoupled Health & Damage:** Reusable `BPC_Health` Actor Component + `BPI_Damageable` Blueprint Interface shared across player and enemies
  - **AI Pipeline:** `AIC_FogEnemy`, Behavior Tree (`BT_FogEnemy`), Blackboard (`BB_FogEnemy`), and custom `BTT_EnemyAttack` task with hit-react and death montages
  - **Child-Class Inheritance:** `BP_FogGiant` extends `BP_FogEnemy` cleanly without duplicating core AI or damage logic
  - **Event-Driven UI:** `WBP_HUD` (wave top-left, kills top-right, health/ammo) and `WBP_GameOver` driven by Event Dispatchers instead of Tick polling

---

## Controls

| Input | Action |
|---|---|
| `W A S D` | Move |
| `Mouse` | Look / Aim |
| `Left Click` | Shoot |
| `R` | Reload |
| `Left Shift` | Sprint |
| `F` | Toggle Flashlight |

---

## Project Structure

```text
Content/UnholyFog/
├── Assets/        Meshes, animations, materials, and core SFX
├── Audio/         Flashlight and giant footstep audio
├── Core/          BPC_Health, BPI_Damageable, BP_FogSpawner
├── Enemy/         BP_FogEnemy, BP_FogGiant, AIC/BT/BB/BTT, enemy montages
├── Maps/          L_FogRoad (playable level)
├── Player/        BP_PlayerCharacter, BP_GameMode, ABP_Cop_Pistol, Enhanced Input actions
├── Shaders/       M_PP_PSX, M_MuzzleFlash, environment & particle materials
├── UI/            WBP_HUD, WBP_GameOver
└── VFX/           NS_FallingAsh, NS_HitBlood, CS_PistolFire
```

---

## Running & Packaging

- **Engine:** Unreal Engine 5.9 (Blueprints-only, no C++ compiler required)
- **Open in Editor:** Double-click `UnholyFog.uproject` and press **Play** (default map is `L_FogRoad`).
- **Package for Windows:**
  - In the Editor: **Platforms → Windows → Package Project**
  - Or via CLI (`RunUAT.bat`):
    ```powershell
    & "C:\Program Files\Epic Games\UE_5.9\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun `
      -project="<path-to-repo>\UnholyFog.uproject" `
      -noP4 -platform=Win64 -clientconfig=Shipping `
      -map=L_FogRoad -cook -stage -pak -archive `
      -archivedirectory="<path-to-repo>\Builds" -utf8output
    ```

---

## Notes for Git / Git LFS

Unreal binary assets (`.uasset`, `.umap`) can grow large quickly. If pushing to GitHub, enabling **Git LFS** for `*.uasset` and `*.umap` is recommended.
"# UnholyFog_UE5.9" 
