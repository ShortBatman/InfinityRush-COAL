<div align="center">

# 🧤 INFINITY RUSH

### Catch the stones. Dodge the Avengers. Beat the clock.

A falling-object catching game written entirely in **x86 assembly**: VGA graphics, custom interrupt handlers and hand-drawn pixel art, all in a few kilobytes.

![Language](https://img.shields.io/badge/language-NASM%20x86%20Assembly-blue?style=for-the-badge)
![Mode](https://img.shields.io/badge/video-VGA%20Mode%2013h-orange?style=for-the-badge)
![Runs on](https://img.shields.io/badge/runs%20on-DOSBox%200.74-informational?style=for-the-badge)
![Output](https://img.shields.io/badge/output-.COM-lightgrey?style=for-the-badge)

![Phase I](https://img.shields.io/badge/Phase%20I-complete-success?style=flat-square)
![Phase II](https://img.shields.io/badge/Phase%20II-complete-success?style=flat-square)
![Course](https://img.shields.io/badge/course-COAL-purple?style=flat-square)
![Round](https://img.shields.io/badge/round-2%20minutes-red?style=flat-square)

[Overview](#-overview) •
[Gameplay](#-gameplay) •
[Run it](#-build--run) •
[Project structure](#-project-structure) •
[Under the hood](#-under-the-hood) •
[Roadmap](#-roadmap) •
[Team](#-team)

</div>

---

## ✨ Overview

**Infinity Rush** is a Marvel-themed catching game built for the *Computer Organization and Assembly Language* (COAL) course at FAST-NUCES.

You control the **Infinity Gauntlet** at the bottom of the screen. Infinity Stones rain from the sky and every one you catch adds to your score. But the Avengers are fighting back: catch the **Arc Reactor**, the **Shield** or **Mjolnir** and it's game over.

You have **two minutes**. How many stones can you collect?

No libraries, no engine. Every pixel, every colour, every keystroke and every tick of the clock is handled by our own assembly code running on the 8088 instruction set.

> This is a student project. It is not affiliated with, endorsed by, or sponsored by Marvel or FAST-NUCES.

---

## 🎮 Gameplay

### 💎 Collect these

| Stone | Points |
|:---|:---:|
| 🔵 **Space** and 🟡 **Mind** | **+5** |
| 🔴 **Reality** and 🟣 **Power** | **+10** |
| 🟢 **Time** and 🟠 **Soul** | **+15** |

### ☠️ Avoid these

| Weapon | Result |
|:---|:---|
| ⚡ **Arc Reactor** | **The Avengers win. Game over.** |
| 🛡️ **Shield** | **The Avengers win. Game over.** |
| 🔨 **Mjolnir** | **The Avengers win. Game over.** |

About **3 in every 4** falling objects are stones and **1 in 4** is a weapon, so stay sharp.

### ⌨️ Controls

| Key | Action |
|:---:|:---|
| <kbd>Enter</kbd> | Start the game / play again |
| <kbd>←</kbd> <kbd>→</kbd> | Move the Gauntlet left and right |
| <kbd>Esc</kbd> | Quit to DOS |

### 🖥️ Screens

- **Start menu**: title banner, controls, which stones to catch and which weapons to avoid
- **Play screen**: night sky with clouds and stars, a lava floor, a live timer (`TIME 02:00`) and a live score (`SCORE: n`) at the top right
- **End menu**: **TIME'S UP!** when the clock runs out, or **AVENGERS WIN!** (with the name of the weapon you hit) when you catch a weapon, plus your final score

<!--
Add screenshots here once you have them (press Ctrl+F5 inside DOSBox to capture one),
save them in a docs/ folder, then uncomment:

<p align="center">
  <img src="docs/start.png"  width="31%" alt="Start menu">
  <img src="docs/play.png"   width="31%" alt="Play screen">
  <img src="docs/end.png"    width="31%" alt="End menu">
</p>
-->

---

## 🚀 Build & Run

### What you need

- [**NASM**](https://www.nasm.us/): the assembler
- [**DOSBox 0.74**](https://www.dosbox.com/): to run the `.COM` file

### Quick start (prebuilt)

The repository includes a ready-made `INFINITY.COM`. Just run it in DOSBox:

```text
mount c C:\path\to\InfinityRush-COAL
c:
INFINITY.COM
```

### Build from source

```bash
nasm -f bin infinity.asm -o infinity.com
```

Then run it in DOSBox as shown above.

> **Keep all the `.asm` files in the same folder.** `infinity.asm` pulls in the others with `%include`, and the file names are kept to DOS-friendly 8.3 length on purpose.

---

## 🗂️ Project structure

| File | What it does |
|:---|:---|
| `infinity.asm` | **Main program**: setup, main loop and game states, timer and keyboard interrupt handlers, palette, drawing routines, gauntlet movement, falling objects, random spawning, catch detection, scoring and the clock |
| `gear.asm` | Pixel-art sprites: the Gauntlet and the Avengers weapons (Arc Reactor, Shield, Mjolnir) |
| `stones.asm` | The six Infinity Stone sprites |
| `font.asm` | Our own text renderer: draws letters pixel by pixel from the BIOS 8×8 font, with no black box behind them |
| `text.asm` | Text helpers: print a string, print a number, print centred text |
| `screens.asm` | Live score display for the HUD |
| `menus.asm` | The start menu and end menu |
| `banners.asm` | Large pixel-font title banners (`INFINITY RUSH`, `AVENGERS WIN!`, `TIME'S UP!`) |
| `INFINITY.COM` | Prebuilt game |

---

## 🔧 Under the hood

<details>
<summary><b>🔄 Game flow</b></summary>

```mermaid
flowchart LR
    S([Start menu]) -- Enter --> P([Playing])
    P -- "timer reaches 0:00" --> E([End menu])
    P -- "Avengers weapon caught" --> E
    E -- Enter --> P
    S -- Esc --> Q([DOS])
    P -- Esc --> Q
    E -- Esc --> Q
```

The main loop is a small **state machine**: each pass waits for one timer tick, then does the work for the current state (start, play or ended). Starting or restarting a round always goes through one routine, `reset_game`, so every round begins from a clean slate: score 0, a full clock, an empty sky and the Gauntlet back in the middle.

</details>

<details>
<summary><b>🎞️ What happens in every frame of play</b></summary>

```mermaid
flowchart TD
    A[Wait for the next timer tick] --> B[Update the clock]
    B --> C{Time up?}
    C -- yes --> X([End menu])
    C -- no --> D[Move the Gauntlet]
    D --> E[Maybe spawn a new object]
    E --> F[Move every object down and redraw it]
    F --> G[Check for catches]
    G --> H{Weapon caught?}
    H -- yes --> X
    H -- no --> I[Redraw the Gauntlet on top]
    I --> A
```

</details>

<details>
<summary><b>🎯 Falling objects, spawning and catching</b></summary>

- **Object table**: up to 6 objects fall at once. Each one is a slot of 4 words: `x`, `y`, `type` and `active` (0 means the slot is free).
- **Types**: 0 to 5 are the six stones (Space, Mind, Reality, Power, Time, Soul). 6 to 8 are the Arc Reactor, Shield and Mjolnir.
- **Falling**: every frame each active object is erased, moved down 2 pixels and redrawn. Just above the lava it is removed and its slot is freed.
- **Random spawning**: a small 16-bit linear congruential generator (`seed = seed × 25173 + 13849`) seeded from the timer when the round starts. Every 20 frames (about 1.1 seconds) a free slot gets a random x position and a random type: 75% stones, 25% weapons.
- **Catching**: an object counts as caught when it is less than 20 pixels from the Gauntlet both horizontally and vertically. The sprites have transparent edges, so near misses on an empty corner do not count.
- **Scoring**: a stone adds 5, 10 or 15 points from a small lookup table and the score is redrawn immediately. A weapon ends the round on the spot.

</details>

<details>
<summary><b>🖼️ Graphics</b></summary>

- **VGA mode 13h**: 320×200 pixels, 256 colours, one byte per pixel at segment `A000h`.
- **Custom palette**: 48 hand-picked colours loaded through VGA ports `3C8h`/`3C9h` (sky gradient, lava, gold, stone colours…).
- **24×24 sprites**: each object fills one 3×3 space of 8×8 cells; colour `0` is transparent.
- **Hidden background buffer**: the whole background is drawn once into a spare 64 KB segment, so a moving sprite can be erased by copying a small square back instead of redrawing the scene.
- **No black boxes**: BIOS text in mode 13h draws a black rectangle behind every letter, so `font.asm` reads the BIOS 8×8 font and plots only the pixels that belong to each letter.

</details>

<details>
<summary><b>⏱️ Timing & input</b></summary>

- **Timer (INT 8)**: our handler counts ticks and then chains to the original BIOS handler with a far jump. The hardware ticks about **18.2 times per second**, so each tick counts as 10 and **182 = one second**, keeping everything in whole numbers. The game is locked to this tick, so it runs at the same speed on every machine.
- **Keyboard (INT 9)**: our handler reads scancodes from port `60h` and sets a flag for each key (pressed = 1, released = 0). Because the Gauntlet reads the held flags every frame, movement stays smooth while a key is held and stops the moment it is released. The handler then acknowledges the keyboard and the interrupt controller.
- **Clean exit**: the original interrupt vectors are restored before the program ends.

</details>

<details>
<summary><b>🧱 8088 constraints we worked within</b></summary>

- No `pusha` / `popa`, no `push` of an immediate, and shifts only by 1 or by `CL`.
- Screen offset `y × 320 + x` is computed as `(y << 8) + (y << 6) + x`.
- Segment registers are never loaded from constants. Values go through a general register.
- Conditional jumps only reach about 128 bytes, so longer jumps are written as a short jump over a `jmp`.
- Every routine saves and restores the registers it changes.

</details>

---

## 🗺️ Roadmap

### Phase I: Interface & objects &nbsp;✅ *(due 8 Nov 2026)*

- [x] Start screen
- [x] Play screen with Gauntlet and collectible objects
- [x] Infinity Stones
- [x] Two-minute countdown timer
- [x] Live score display
- [x] End screen with final score

### Phase II: Full gameplay &nbsp;✅ *(due 29 Nov 2026)*

- [x] Move the Gauntlet with the arrow keys
- [x] Falling objects
- [x] Random spawning (75% stones, 25% weapons)
- [x] Catch detection (collisions)
- [x] Real scoring: +5 / +10 / +15
- [x] Game over when an Avengers weapon is caught
- [x] Restart without quitting
- [x] Polish and final testing

---

## 👥 Team

| | Name | GitHub | Worked on |
|:---:|:---|:---|:---|
| 🧑‍💻 | **Umer Hameed** | [@ShortBatman](https://github.com/ShortBatman) | Program skeleton, graphics core, sprites, timer, keyboard input, Gauntlet movement, falling objects, catch detection, game loop and restart |
| 👩‍💻 | **Maria Tariq** | [@mariiii-03](https://github.com/mariiii-03) | Text routines, start & end screens, live score, menu design, random spawning, scoring, game-over screen |

---

<div align="center">

*Built with NASM, DOSBox and a lot of `mov`.*

**FAST-NUCES · Computer Organization and Assembly Language**

</div>
