# UNHOLY FOG — Game Story & AI Development Context

> **Purpose of this file:** Single-source-of-truth design, story, atmosphere, and technical brief so any AI assistant (or collaborator) immediately understands the exact vision, scope, and Unreal Engine 5 architecture for this project.
> **Target Engine:** Unreal Engine 5 (Blueprints-first, Third Person Template)
> **Development Scope:** 2–3 day playable portfolio prototype (strictly scoped — do NOT over-engineer).

---

## 1. Elevator Pitch
**UNHOLY FOG** is a **PSX-era (PlayStation 1) third-person psychological horror combat survival prototype** inspired by *Silent Hill (1999)*. Trapped on an endless, ash-choked highway swallowed by suffocating gray-violet fog, the player must listen to unsettling static and distant industrial noise to survive relentless entities emerging from the mist—armed with only a single weapon, limited health, and failing nerves.

---

## 2. Story & Setting
### Premise
After a sudden blackout on an isolated rural road at dusk, **the protagonist** wakes beside an empty stretch of cracked asphalt under a dead, colorless sky. Fine white ash drifts down like snow. Visibility cuts off just a few meters ahead into a thick, pale gray-lavender fog.

There is no rescue and no clear exit—only a broken pocket receiver clipped to their jacket that spits harsh, distorted static whenever something steps out of the mist. Twisted, humanoid silhouettes begin manifesting from the fog, drawn to the sound of footsteps and breathing. To survive, the protagonist must hold their ground, fight back with the weapon in hand, and endure as the fog grows more hostile.

### Atmosphere & Emotional Tone
- **Isolation & Dread:** Heavy fog hides everything beyond ~12–16 meters. Threats appear suddenly as silhouettes before their details resolve.
- **Unsettling / Disturbing Soundscape:** Oppressive low-frequency hums, distant metallic scrapes, warped ambient drones, and rising radio static when enemies approach—creating constant tension even between fights.
- **Bleak Retro Authenticity:** Raw, grainy, low-resolution PS1 presentation where limitations make the horror feel uncanny rather than clean.

---

## 3. Visual Direction (PSX / Silent Hill 1 Style in UE5)
Reference aesthetic: *Silent Hill (PS1)* misty road with falling ash.

| Element | Implementation in UE5 |
|---|---|
| **Fog Wall** | Dense `ExponentialHeightFog` tinted pale gray-purple/ash (`Fog Density` high, short start distance ~3–5m, full cut-off around 14–18m). |
| **Falling Ash / Snow** | Lightweight `Niagara` particle system attached around the player (`NS_FallingAsh`) spawning small flat white/gray square sprites drifting slowly downward. |
| **PSX Post-Process** | Unbound `PostProcessVolume` with custom Post-Process Material `M_PP_PSX`: screen pixelation (`320x240` or `480x270`) + color quantization (`16–24` steps per channel). |
| **Crisp Retro Rendering** | `Project Settings → Rendering → Anti-Aliasing Method = None` (disable TSR/TAA so pixels stay sharp); disable Motion Blur; set imported textures to `Filter = Nearest`. |
| **Optional Bonus** | Simple `Material Function` (`MF_PSX_VertexSnap`) on World Position Offset for subtle PS1 polygon jitter. |
| **Environment** | Compact playable road/intersection arena (e.g., ~40m × 40m enclosed naturally by fog/guardrails/trees) with cracked asphalt, bare tree silhouettes, and flickering streetlamp(s). |

---

## 4. Audio Design (Disturbing / Unsettling Audio)
Audio is a **core gameplay & horror pillar**:
1. **Ambient Bed:** Looping oppressive sub-bass drone + eerie wind + occasional distant metallic clangs/screams (spatialized randomly outside the fog).
2. **Proximity Radio Static (Core Horror Mechanic):**
   - An `AudioComponent` on the player loops harsh radio static.
   - A lightweight timer (`0.1s` interval, NOT Tick) checks distance to the nearest living enemy inside the fog:
     - `> 18m`: Silent (volume `0.0`).
     - `18m → 3m`: Volume smoothly ramps from `0.05` up to `0.85` (and slight pitch shift).
   - Gives the player both dread and fair audio warning before an enemy steps out of the mist.
3. **Combat Feedback:** Heavy blunt/gunshot weapon impact, enemy distorted shrieks on spawn/hit/death, muffled footsteps on asphalt, heartbeat audio when player HP `< 30%`.

---

## 5. Core Gameplay Loop
1. **Start:** Player spawns on the foggy ash road with **100 HP** and **1 Weapon** `[ASSUMPTION: Melee Steel Pipe/Blade OR Pistol — pick ONE for the prototype; Pistol (Line Trace hitscan + limited recoil/reload) or Melee (2-hit Montage + Sphere Trace) both fit cleanly]`.
2. **Spawn from Fog:** `BP_FogSpawner` spawns enemies on valid `NavMesh` points **16–22m away** (hidden inside the fog wall) at timed intervals / waves.
3. **Sense & Fight:** Radio static crackles as an enemy closes in. Silhouettes step out of the fog. Player aims/faces them and attacks to kill them while avoiding enemy hits.
4. **Escalation:** Every wave/kill milestone slightly increases pressure (e.g., Wave 1: 2 enemies → Wave 2: 3 enemies → Wave 3: 4 enemies, capped at max 5 alive simultaneously for performance and readability).
5. **Death & Instant Retry:** If player HP reaches `0`, screen cuts to a retro PSX **YOU DIED / SIGNAL LOST** overlay showing Kills & Wave reached, with an instant **Restart** button (`Open Level`).

---

## 6. Technical Architecture (Unreal Engine 5 Best Practices)
This prototype must showcase **clean, idiomatic UE5 systems**—no spaghetti `Cast To` chains and no `Event Tick` polling for UI/damage.

### Folder Structure
```text
Content/UnholyFog/
├── Core/        BP_GameMode, BPI_Damageable, BPC_Health, BP_FogSpawner
├── Player/      BP_PlayerCharacter, Input/ (IA_Move, IA_Look, IA_Attack, IA_Sprint, IMC_Default)
├── Enemy/       BP_FogEnemy, AIC_FogEnemy, BB_FogEnemy, BT_FogEnemy, BTT_EnemyAttack
├── Shaders/     M_PP_PSX, MF_PSX_VertexSnap
├── VFX/         NS_FallingAsh, NS_HitBlood
├── Audio/       SC_AmbientDrone, SC_RadioStatic, SC_WeaponHit, SC_EnemyGroan
├── UI/          WBP_HUD, WBP_GameOver
└── Maps/        L_FogRoad
```

### Key Unreal Systems & Contracts
- **Input (`Enhanced Input`):**
  - `IA_Move` (`Axis2D`, `Triggered`), `IA_Look` (`Axis2D`, `Triggered`), `IA_Sprint` (`Digital`, `Started`/`Completed`), `IA_Attack` (`Digital`, **`Started`** — never `Triggered`).
- **Health & Damage (Decoupled):**
  - `BPI_Damageable` (Blueprint Interface): `ApplyDamage(DamageAmount: float, InstigatorActor: Actor, KnockbackDir: Vector)`.
  - `BPC_Health` (Actor Component attached to both `BP_PlayerCharacter` and `BP_FogEnemy`): holds `MaxHealth`, `CurrentHealth`, `bIsDead`; broadcasts Event Dispatchers `OnHealthChanged(Current, Max)` and `OnDeath()`.
- **Enemy AI (`Behavior Tree` + `NavMesh`):**
  - `NavMeshBoundsVolume` covers the playable foggy road.
  - `AIC_FogEnemy` calls `RunBehaviorTree(BT_FogEnemy)` on `OnPossess`; `BP_FogEnemy` sets `Auto Possess AI = Placed in World or Spawned`.
  - `BB_FogEnemy` keys: `TargetActor (Object)` (set to Player on spawn or via `AIPerception`), `AttackRange (float = 160)`.
  - `BT_FogEnemy`: Root `Selector` → Combat `Sequence` (`Blackboard Decorator: TargetActor Is Set`, **`Observer Aborts: Both`**) → `MoveTo (TargetActor)` → `BTT_EnemyAttack` (plays attack Montage + applies damage via `BPI_Damageable` + `FinishExecute`) → `Wait (1.0s)`.
- **Enemy Spawner (`BP_FogSpawner`):**
  - Uses `Set Timer by Event` (no Tick). Picks random reachable `NavMesh` points at distance `1600–2200 cm` from player, spawns `BP_FogEnemy`, binds to its `BPC_Health → OnDeath` dispatcher to track kills and trigger the next wave.
- **UI (`UMG` — Event-Driven):**
  - `WBP_HUD` binds in `Event Construct` to `BPC_Health → OnHealthChanged` and `BP_FogSpawner → OnKillCountChanged` (unbinds in `Event Destruct`).
  - Minimal PS1-style aesthetic: simple pixelated health indicator + kill/wave counter (no modern cluttered UI).
- **Combat Juice (High Impact, Low Effort):**
  - Subtle **Hit Stop** (`Global Time Dilation = 0.1` for `0.04s`) on hit.
  - **Camera Shake** on player hit and weapon impact.
  - Enemy **Hit Flash** + short **Knockback** (`LaunchCharacter`).

---

## 7. Strict Non-Goals (Out of Scope for Prototype)
To guarantee delivery in **2–3 days**, any AI helping build this project MUST NOT add:
- Complex inventory, crafting, shops, or skill trees.
- Dialogue systems, cutscenes, or multi-level open worlds.
- Save/load systems or multiplayer networking.
- Multiple enemy archetypes or weapon upgrade trees (1 solid weapon + 1 terrifying enemy done well beats 5 half-broken ones).

---

## 8. Open Decisions (Confirm Before Building)
1. **Weapon Choice:** `[ASSUMPTION: Melee weapon (e.g., rusted steel pipe / blade)]` vs. `[Pistol / Handgun with hitscan Line Trace + ammo/reload]`.
2. **Camera Feel:** Classic slightly trailing third-person follow camera (like the *Silent Hill 1* screenshot) vs. tighter over-the-shoulder aiming camera.
