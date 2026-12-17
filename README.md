**English** · [Français](README.fr.md)

# ⚔️ Dungeon — 2D Survival Scroller

**2D survival and progression game built entirely from scratch (code, sprites & sounds)**

---

## 📖 Overview

**Dungeon** is special to me: it is my very first fully solo video game project, made before my higher education in computer science. It reflects my original passion for software development and game design.

In this survival scroller, the player faces hordes of randomly generated monsters to progress through 30 depths. The game has a complete gameplay loop: combat, an RPG progression system, an economy and boss fights.

I made the whole project on my own, from the Python game engine to the homemade sprites and sound effects.

---

## 🖼️ Previews

![Mid-fight](readme-data/action.png)
*Fighting monsters*

![Level up](readme-data/levelup.png)
*Choosing a stat upgrade on level up*

![Weapon upgrade](readme-data/forge.png)
*Spending gold to upgrade equipment between levels*

![Boss fight](readme-data/boss.png)
*Facing one of the bosses (every 5 levels)*

---

## ✨ Features & Gameplay Loop

### 🗡️ Combat & Progression
- **Procedural generation** — Depth (0 to 30) and enemy stats are generated dynamically.
- **RPG progression** — Killing enemies earns experience. At each level up (maximum level 30), the player chooses to upgrade Attack, Health or Speed.
- **Critical hits** — Critical damage for the player, as well as for enemies and bosses.
- **Clear to pass** — Every monster in a level must be defeated to unlock the next one.

### 💰 Economy & Equipment
- **Adaptive loot** — The gold and experience dropped by enemies scale with their stats.
- **Forge / Upgrades** — Between levels, the player can spend gold to upgrade their weapon (up to 20 upgrade levels).
- **New weapons** — Beating a boss gives a chance to get a brand new weapon, but permanently increases the difficulty of regular monsters.

### ⚙️ Architecture & Saving
- **Checkpoint system** — There is a boss every 5 levels. Dying costs one level, but the player cannot drop below the tier of the last defeated boss.
- **Persistence** — A complete save system keeps progress and equipment.

---

## 🎮 Installation & Launch

The game was developed in Python with the Pygame library.

### Requirements
- **Python 3**

### Commands (Linux / macOS)
```bash
# 1. Create a virtual environment
python3 -m venv venv

# 2. Activate it
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the game
python3 Dungeon.py
```

### Commands (Windows)
```bash
# 1. Create a virtual environment
python -m venv venv

# 2. Activate it
.\venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the game
python Dungeon.py
```

## 👥 Author

**Auguste Deroubaix** (agtdbx) 🔗 [GitHub](https://github.com/agtdbx)
