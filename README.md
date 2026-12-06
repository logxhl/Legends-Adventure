# Legends Adventure

<div align="center">
  <img src="https://img.shields.io/badge/Unity-2022.3.44f1%20LTS-000000?style=for-the-badge&logo=unity&logoColor=white" alt="Unity 2022.3 LTS" />
  <img src="https://img.shields.io/badge/Language-C%23%20(34%20Scripts)-512BD4?style=for-the-badge&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Genre-2D%20Roguelike%20Dungeon-EF4444?style=for-the-badge" alt="2D Roguelike" />
  <a href="https://github.com/logxhl/Legends-Adventure/tree/master"><img src="https://img.shields.io/badge/Source%20Code-master%20branch-10B981?style=for-the-badge&logo=git&logoColor=white" alt="Source Code on master" /></a>
</div>

<br />

> [!NOTE]
> The complete Unity project and all **34 C# scripts** are hosted on the **[`master` branch](https://github.com/logxhl/Legends-Adventure/tree/master)** (`Assets/Scripts/`). Clone with `git clone -b master` to inspect or run the project locally.

**Legends Adventure** is a 2D top-down roguelike dungeon crawler built in **Unity 2022.3 LTS**. Explore procedurally generated dungeon rooms, choose playable heroes, collect weapons and upgrades from dungeon shops, battle diverse enemies, and defeat the dungeon boss to reach victory.

---

## Key Features

- **Procedural Dungeon Generation:** Dynamically constructs multi-room layouts with doors, room transitions, and level exits (`LevelGenerator`, `RoomCenter`, `RoomTransfer`, `Door`, `LevelExit`, `LevelManager`).
- **Playable Character & Weapon Systems:** Supports character selection and persistent hero tracking (`CharacterSelect`, `CharacterTracker`), player combat & projectile firing (`PlayerController`, `weaponController`, `PlayerBullet`), and health/damage states (`PlayerHealthController`, `PlayerHit`).
- **Enemy Variety & Boss Encounter:** Multiple enemy types (`Spider`, `snake`, `enemy`, `bullet`) culminating in a multi-pattern boss battle (`BossController`, `BossBullet`, `BossWake`).
- **Dungeon Shop, Loot & Interactive Environment:** In-run shop upgrades (`ShopItem`), pickups (`CoinPickUp`, `HealthPick`, `ManaPick`), hazards (`Trap`), and breakable crates (`Break`, `box`).
- **Live Minimap & Full Game Loop:** Real-time dungeon minimap rendered via `Map Render Texture`, complete with `Menu`, `UIController`, `AudioManager`, and `Victory` flow.

---

## Script Architecture (`master` branch · 34 C# Files)

```text
Assets/Scripts/
├── Procedural Dungeon/   LevelGenerator, RoomCenter, RoomTransfer, Door, LevelExit, LevelManager
├── Player & Combat/      Player, PlayerController, PlayerHealthController, PlayerHit, PlayerBullet,
│                         CharacterSelect, CharacterTracker, weaponController
├── Enemies & Boss/       BossController, BossBullet, BossWake, enemy, Spider, snake, bullet
├── Loot & Interactables/ ShopItem, CoinPickUp, HealthPick, ManaPick, Trap, Break, box
└── Core UI & Audio/      UIController, Menu, Victory, AudioManager (+ Map Render Texture minimap)
```

---

## Tech Stack

| Component | Details |
| :--- | :--- |
| **Unity Version** | `2022.3.44f1` (LTS) |
| **Packages** | Unity 2D Feature (`2.0.1`), AI Navigation (`1.1.5`), New Input System (`1.7.0`), TextMeshPro (`3.0.6`), Timeline (`1.7.6`) |
| **Codebase** | 34 custom C# scripts ([browse `Assets/Scripts` on `master`](https://github.com/logxhl/Legends-Adventure/tree/master/Assets/Scripts)) |

---

## Getting Started

1. Clone the **`master`** branch containing the Unity project:
   ```bash
   git clone -b master https://github.com/logxhl/Legends-Adventure.git
   ```
2. Open the folder in **Unity Hub** with **Unity `2022.3.44f1`**.
3. Load the main menu scene and press **Play**.
