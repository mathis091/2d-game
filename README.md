<div align="center">

<img src="docs/readme/logo.png" width="420" alt="Idle Smoothie">

**An idle tycoon game in Java and JavaFX: fruit creatures run a smoothie mine, you run the business.**

![Java 21](https://img.shields.io/badge/Java-21-E8323C?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX 21](https://img.shields.io/badge/JavaFX-21-4A5BD9?style=flat-square)
![Gradle 9.8](https://img.shields.io/badge/Gradle-9.8-6CC644?style=flat-square&logo=gradle&logoColor=white)
![JUnit 6](https://img.shields.io/badge/JUnit-6-25A162?style=flat-square&logo=junit5&logoColor=white)
![JaCoCo coverage 98%](https://img.shields.io/badge/coverage-98%25-FF8A1F?style=flat-square)
![CI: GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<img src="docs/readme/loading.png" width="260" alt="Loading screen">
&nbsp;
<img src="docs/readme/screenshot.png" width="260" alt="In-game screenshot">

</div>

---

## Table of contents

- [Overview](#overview)
- [Demo](#demo)
- [Features](#features)
- [Screenshots and art](#screenshots-and-art)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [How to play](#how-to-play)
- [Team](#team)
- [Context](#context)

## Overview

**Idle Smoothie** is a 2D idle / tycoon game. Little fruit creatures called **Pulpies** extract smoothie
on the floors of an underground mine. An elevator brings the smoothie up to the surface, and the
**Smoothie Bar** sells it for coins. Coins buy upgrades, new floors and managers that run a station on
their own, so the mine keeps producing while you watch.

The mine has **15 floors** split into **5 fruit zones** (3 floors each), from strawberry down to dragon fruit.

## Demo

https://github.com/user-attachments/assets/5948633a-cbe7-410e-8047-a69330458265

<sub>A run from the first floor: tapping the stations, upgrading, unlocking floors and hiring managers.</sub>

## Features

- **A full production chain:** floors extract smoothie, the elevator carries it up, the sell station turns it into coins.
- **Animated Pulpies** driven by a state machine: walking to the extractor, filling, carrying, depositing.
- **5 fruit zones** (strawberry, blueberry, kiwi, mango, dragon fruit), each with its own room, soil, crate and Pulpie sprites.
- **Upgrades** for every station, bought by x1, x10 or MAX, with a level milestone and a **bottleneck** badge that shows which station holds the chain back.
- **New floors** bought with a *Buy Floor* button, and a barrier to unlock at the start of each fruit zone.
- **Managers** with a random rarity (Common, Rare, Epic, Legendary, Mythic): they automate their station and the rarer ones add a bigger speed or capacity bonus.
- **Live HUD** with the coin balance and the income per second.
- **Save system:** the progress is written to `~/.idlesmoothie/save.json` when the window closes and restored on the next launch.
- **Settings** saved apart from the progress (`~/.idlesmoothie/settings.json`): background music on/off and volume, a rarity glow behind hired managers, suffix or scientific notation for large numbers, and a progress reset with confirmation.
- **Loading screen** with a smoothie progress bar while the images, fonts, sprites and save are loaded.
- **Small touches:** a white pulse where the player clicks, sale coins and a moving line of customers at the bar.

## Screenshots and art

### The mine

<details>
<summary>Open the cross-section, from the surface down to dragon fruit</summary>
<br>
<div align="center">
<img src="docs/readme/mine.png" width="320" alt="The mine as a cross-section: the surface, then one room per fruit zone">
</div>
</details>

### Fruit zones

<div align="center">

| Strawberry | Blueberry | Kiwi | Mango | Dragon fruit |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/readme/zone_strawberry_idle.gif" width="80" alt="Strawberry Pulpie"> | <img src="docs/readme/zone_blueberry_idle.gif" width="80" alt="Blueberry Pulpie"> | <img src="docs/readme/zone_kiwi_idle.gif" width="80" alt="Kiwi Pulpie"> | <img src="docs/readme/zone_mango_idle.gif" width="80" alt="Mango Pulpie"> | <img src="docs/readme/zone_dragon_fruit_idle.gif" width="80" alt="Dragon fruit Pulpie"> |
| <img src="docs/readme/zone_strawberry_crate.png" width="80" alt="Strawberry crate"> | <img src="docs/readme/zone_blueberry_crate.png" width="80" alt="Blueberry crate"> | <img src="docs/readme/zone_kiwi_crate.png" width="80" alt="Kiwi crate"> | <img src="docs/readme/zone_mango_crate.png" width="80" alt="Mango crate"> | <img src="docs/readme/zone_dragon_fruit_crate.png" width="80" alt="Dragon fruit crate"> |
| <img src="docs/readme/zone_strawberry_soil.png" width="80" alt="Strawberry soil"> | <img src="docs/readme/zone_blueberry_soil.png" width="80" alt="Blueberry soil"> | <img src="docs/readme/zone_kiwi_soil.png" width="80" alt="Kiwi soil"> | <img src="docs/readme/zone_mango_soil.png" width="80" alt="Mango soil"> | <img src="docs/readme/zone_dragon_fruit_soil.png" width="80" alt="Dragon fruit soil"> |

</div>

### Managers

<div align="center">

| <img src="docs/readme/manager_common.png" width="96" alt="Common manager"> | <img src="docs/readme/manager_rare.png" width="96" alt="Rare manager"> | <img src="docs/readme/manager_epic.png" width="96" alt="Epic manager"> | <img src="docs/readme/manager_legendary.png" width="96" alt="Legendary manager"> | <img src="docs/readme/manager_mythic.png" width="96" alt="Mythic manager"> |
| :---: | :---: | :---: | :---: | :---: |
| Common | Rare | Epic | Legendary | Mythic |
| no bonus | x1.5 | x2 | x2.75 | x4 |

</div>

### Stations and UI

<div align="center">

<img src="docs/readme/stations.png" width="576" alt="The headframe, the elevator cabin, the bridge and the Smoothie Bar">

<img src="docs/readme/icons.png" width="116" alt="The coin, speed, settings and smoothie icons">

<sub>Pulpies and managers were generated with ChatGPT, then cleaned and packed into sprite sheets by <code>tools/sprites.py</code>. The README images are built from the game's assets by <code>tools/readme_images.py</code>.</sub>

</div>

## Tech stack

| Area | Tools |
| --- | --- |
| Language | Java 21 |
| UI and rendering | JavaFX 21 (`javafx.controls`, `javafx.media`), CSS styling, Lilita One font |
| Persistence | Gson (JSON save and settings files) |
| Build | Gradle 9.8 (Kotlin DSL, wrapper included), `org.openjfx.javafxplugin`, Makefile shortcuts |
| Tests and coverage | JUnit Jupiter, JaCoCo |
| CI | GitHub Actions: tests, coverage and Javadoc on every push |
| Asset tooling | Python scripts in `tools/` |

## Architecture

- **Design first:** a game design document and UML diagrams before the code.
- **Model and view apart:** the `model` and `core` packages never import JavaFX; the `view` package draws the game and forwards the player's actions.
- **Design patterns:**

  | Pattern | Where |
  | --- | --- |
  | Facade | `Game` |
  | State | `PulpieState` (`GoingToExtractorState`, `FillingState`, `CarryingState`, `DepositingState`) |
  | Template Method | `Station` (`Floor`, `Elevator`, `SellStation`) |
  | Strategy | `ManagerAbility` (`SpeedBoostAbility`, `CapacityBoostAbility`) |
  | Factory | `ManagerFactory` |
  | Decorator | `PriceDecorator` (`BoostDecorator`, `RebirthDecorator`) |
  | Memento | `GameSnapshot` and `SaveManager` |

- **Tested class by class:** 360+ JUnit tests; JaCoCo reports about 98% coverage of the model and core (the view is excluded from the report).
- **Git flow:** one branch per feature, pull requests into `dev`, `dev` into `main`, Conventional Commits.
- **Build order:** a grey-box prototype of the floor, elevator and bar chain, then the Pulpies, upgrades, managers, the save, and the art last.

## Project structure

```text
.
├── app/
│   ├── build.gradle.kts            # JavaFX, Gson, JUnit and JaCoCo setup
│   └── src/
│       ├── main/java/com/idlesmoothie/
│       │   ├── Launcher.java       # entry point
│       │   ├── core/               # Game facade, balance, game loop timing, save and settings
│       │   ├── model/
│       │   │   ├── creature/       # Pulpie and its states
│       │   │   ├── economy/        # wallet, prices, decorators, upgrades
│       │   │   ├── manager/        # managers, rarities, abilities, factory
│       │   │   ├── resource/       # fruits, smoothie batches, storage
│       │   │   └── station/        # mine, floors, elevator, sell station
│       │   └── view/               # JavaFX app, mine view, HUD, shop, settings, loading screen
│       ├── main/resources/         # images, sprites, font, music, CSS
│       └── test/java/              # JUnit tests, one class per model/core class
├── docs/readme/                    # images used by this README
├── tools/                          # Python scripts for sprite sheets and README images
├── .github/workflows/ci.yml        # CI pipeline
├── gradlew, gradlew.bat            # Gradle wrapper
└── Makefile                        # run / test / clean shortcuts
```

## Getting started

### Prerequisites

- **JDK 21**
- **Git**
- Gradle is not needed: the wrapper is included and downloads it, along with JavaFX and the other dependencies.

### Install and run

```sh
git clone https://github.com/mathis091/2d-game.git
cd 2d-game
./gradlew run        # or: make run
```

On Windows:

```bat
gradlew.bat run
```

### Tests, coverage and docs

```sh
./gradlew test       # or: make test (also builds the JaCoCo report)
./gradlew javadoc
```

Reports are written to:

- `app/build/reports/tests/test/` (test results)
- `app/build/reports/jacoco/test/html/` (coverage)
- `app/build/docs/javadoc/` (Javadoc)

Other Makefile targets: `make clean` and `make re` (clean, then run).

## How to play

1. **Click a floor, the elevator or the Smoothie Bar** to make it work: Pulpies extract smoothie, the elevator brings it up, the bar sells it.
2. **Upgrade** a station from its panel (x1, x10 or MAX) to make it faster or carry more. Watch the *Bottleneck* badge to see which station slows the chain down.
3. **Buy the next floor** with *Buy Floor*, and unlock the barrier to reach the next fruit zone.
4. **Hire a manager** by clicking a station's manager slot: it runs the station for you, and its rarity sets its bonus.
5. **Open the settings** (wooden gear) to change the music, the number notation, the manager glow, or reset the progress.

The game saves automatically when the window is closed.

## Team

| Name | Git handle |
| --- | --- |
| Leo Bellard | `leobellard` |
| Mathis Monnin | [@mathis091](https://github.com/mathis091) |
| Pornraksa Suksawaeng | `PornraksaSuksawaeng` |

## Context

This is a school project made at **Epitech Montpellier** (Bachelor, promo 2028) for the third-year
object-oriented programming module (`B-OOP-301`). It was built by a team of three in October 2026.
