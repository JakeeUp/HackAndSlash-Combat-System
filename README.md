# HackAndSlash Combat System

> An Unreal Engine 5.7 third-person action combat prototype inspired by the fluid, cancelable combo flow of **Devil May Cry** and **Final Fantasy XVI**

---

## Showcase

### Combat Combos
![Combat Combo](docs/combat_combo.webp)

### Heavy Attacks
![Heavy Attacks](docs/heavy_attacks.webp)

### Air Combos
![Air Combo](docs/air_combo.webp)

### Lock-On System
![Lock-On](docs/lockon.webp)

### Homing Projectile
![Projectile](docs/projectile.webp)

### Enemy Pull
![Pull](docs/pull.webp)

### Style Rank System
![Style Rank](docs/style_rank.webp)

### Dodge System
![Dodge](docs/dodge.webp)

---

## Concept

Most third-person action games either go for grounded, weighty swings or fully stylized air-juggle combos. **This project** is me building out the second half from scratch, a responsive hack/slash sandbox where every attack feels like it can be canceled into the next one, movement never fights the animation, and the camera stays glued to the action.

The goal is a combat loop that feels **reactive, not scripted**. If you press attack a little early, the press is saved and plays when the combo window opens, attacks chain into each other without snapping back to idle, and movement locks out only while a strike is actually connecting, not for the whole montage.

---

## Systems

### Combat Component
`UHSCombatComponent` drives a combo state machine with light, heavy, and air attack arrays, a buffered-input system, and animation-notify callbacks for combo windows and damage frames. Each swing has a notify that runs one `SphereTraceMulti` in front of the character against `ECC_Pawn` and route damage through a `BlueprintNativeEvent` interface. Camera shake triggers on hit with separate intensity for light, heavy, and air attacks.

### Style Rank System
`UHSStyleComponent` tracks a DMC-style meter (D → C → B → A → S → SS → SSS) that builds as you keep landing hits. Dodges award bonus points, and taking damage deducts heavily. Higher ranks decay faster, pushing the player to stay aggressive. A combo counter tracks hit chains with a timeout reset.

### Lock-On System
DMC3/FF16-style lock-on with dynamic camera management. Camera focus uses a weighted midpoint between player and enemy with a fixed height (DMC3 pattern, so it never chases the enemy's height). Separate arm lengths for ground and air combat. Pitch clamping prevents the camera from going under the action during air combos. Lock-on reticle widget attaches to the target.

### Homing Projectile
FF16-style fire bolt bound to Q. Spawns from the left hand bone with a cast animation on the UpperBody slot. Homes toward locked target, auto-targets nearest enemy if not locked on, or fires straight forward if no enemy in range. Feeds the style meter on hit.

### Enemy Pull
DMC4 Nero Snatch-style pull ability that yanks enemies toward the player. Cancels active attacks on activation. Uses Mixamo grab animation on the UpperBody layer so legs keep moving.

### Air Combat
DMC-style air combos with progressive gravity per hit. First air hit nearly freezes gravity, each subsequent hit adds weight. Vertical velocity snaps to zero on each air attack for consistent hang time. Jump cancel allows extending air combos indefinitely.

### Hit Reactions
Enemies feature knockback physics (light/heavy/projectile with different forces), hitstop freeze frames, multiple randomized hit react montages for variety, and directional facing toward the attacker. Heavy hits get orange damage numbers, light hits get white.

### Damage Interface
`IHSDamageable` is a lightweight interface any hittable actor implements with both basic and extended damage calls (hit direction + attack weight for knockback/VFX).

### Animation Layering
`Layered Blend per Bone` in the ABP allows upper body montages (projectile cast, enemy pull) to play on the right arm while the lower body continues locomotion seamlessly.

---

## Controls

| Action | Key |
|--------|-----|
| Move | WASD |
| Look | Mouse |
| Sprint | Left Shift |
| Jump / Jump Cancel | Space |
| Light Attack | Left Mouse Button |
| Heavy Attack | Right Mouse Button |
| Dodge | Middle Mouse |
| Lock-On | Tab |
| Projectile | Q |
| Pull Enemy | E |

---

## Tech Stack

| Tool | Version |
|------|---------|
| Unreal Engine | 5.7 |
| Language | C++ (gameplay) + Blueprint (wiring) |
| Input | Enhanced Input System |
| Animation | Animation Blueprint + Blendspaces + Montages + Layered Blend per Bone |
| Damage | BlueprintNativeEvent Interface |
| VFX | Niagara (hit effects) |
| UI | UMG Widgets (Style HUD, Damage Numbers, Lock-On Reticle) |

---

## Run it

You need Unreal Engine 5.7, Visual Studio 2022 with the C++ game tools, and Git LFS.

1. Clone the repo.
2. Right-click `HackSlashMovement.uproject` and pick "Generate Visual Studio project files".
3. Open the solution and build it.
4. Open the project in the editor and press Play.

---

## Project Structure

I started from Unreal's Third Person template. The `Variant_` folders are Unreal's sample content, not mine.

```
Source/HackSlashMovement/
├── Character/   Player, anim instances, dummy enemy, enemy AI, XP orbs
├── Combat/
│   ├── HSCombatComponent          Combo state, input buffer, hit checks
│   ├── HSStyleComponent           Style rank and hit counter
│   ├── HSAttackMagnetComponent    Slides the player toward a target
│   ├── HSHitFeedbackComponent     Hit reactions
│   ├── HSDynamicCameraComponent   Combat camera
│   ├── HSHomingProjectile         Fire bolt
│   ├── HSDamageable               Damage interface
│   └── ANS_ and AN_ classes       Combo windows, hit checks and other animation notifies
└── UI/          Style meter, damage numbers, lock-on reticle, XP ring
```

---

## Roadmap

### Core Framework
- [x] Enhanced Input, movement, sprint, jump
- [x] Combo state machine with buffered input and sword trace
- [x] Damageable interface with extended hit info (direction + weight)
- [x] Dummy enemy with health, hit react, death cleanup

### Combat
- [x] Light combo chain (4-hit)
- [x] Heavy combo chain (4-hit)
- [x] Air combo system with progressive gravity
- [x] Attack rotation toward input direction
- [x] Jump cancel for infinite air combo tech
- [x] Camera shake on melee hit and projectile fire/impact
- [x] Hit reactions with knockback, hitstop, and randomized montages
- [x] Enemy pull ability (DMC4 Snatch style)
- [x] Homing projectile with left-hand spawn and cast animation
- [ ] Sprint attack
- [ ] Mixed combos (light into heavy launcher)
- [ ] Block / parry system

### Movement + Dodge
- [x] DMC/FF16 movement tuning
- [x] Phoenix Shift dodge system
- [x] Air dodge with configurable limit
- [x] Dodge cancels active attacks
- [x] Movement input cancels dodge recovery

### Lock-On + Camera
- [x] Lock-on targeting with dot product scoring
- [x] FF16-style camera offset and framing
- [x] DMC3-style fixed height camera (no vertical chase)
- [x] Dynamic arm length (ground vs air)
- [x] Pitch clamping to prevent under-action camera
- [x] Lock-on reticle widget on target

### Style System + HUD
- [x] Style rank meter (D → SSS) with decay
- [x] Combo counter with timeout
- [x] Style HUD widget
- [x] Floating damage numbers (FF16 style, color-coded)
- [x] Lock-on reticle HUD

### Animation
- [x] Locomotion state machine with blendspaces
- [x] Upper body animation layering (Layered Blend per Bone)
- [x] Mixamo retargeted animations for pull and projectile cast
- [x] Velocity-based jump/fall transition

### Environment
- [x] PCG vegetation system
- [x] Rendering optimization (ray tracing disabled, cull distance volumes)

---

## Author

**Jacob Fernandez**, [@JakeeUp](https://github.com/JakeeUp)
M.F.A. Game Programming, University of the Incarnate Word
