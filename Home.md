# Fin It To Win It: An FPGA Fishing Game

Lily Phillips ([@phill260](https://github.com/phill260)) and Alison Hanshaw ([@hanshaam-crypto](https://github.com/hanshaam-crypto))<br>
ECE 287 - Digital Systems Design, Fall 2026, Miami University, Dr. Peter Jamieson

**Demo video:** $\color{red}{\text{TODO: YouTube link}}$

<p align="center">
  <img width="600" alt="gameplay" src="https://github.com/user-attachments/assets/dfed07de-c31d-4c0b-a60c-b37538b971ef" />
</p>



## Contents
1. [What is Fin It To Win It?](#1-what-is-fin-it-to-win-it?)
2. [Background](#2-background)
3. [How to Play](#3-how-to-play)
4. [Features](#4-features)
5. [Design](#5-design)
    - [5.1 Overview](#51-overview)
    - [5.2 Timing](#52-timing)
    - [5.3 Game flow](#53-game-flow)
    - [5.4 The game brain](#54-the-game-brain)
    - [5.5 Items and respawning](#55-items-and-respawning)
    - [5.6 Drawing](#56-drawing)
    - [5.7 File guide](#57-file-guide)
    - [5.8 How to extend the project](#58-how-to-extend-the-project)
6. [Results](#6-results)
7. [Conclusion](#7-conclusion)
8. [Pictures and Video](#8-pictures-and-video)
9. [Citations](#9-citations)

---

## 1. What is Fin It To Win It?

The goal of this project was to build a complete, playable video game entirely in hardware. It was written in Verilog and ran on the DE1-SoC FPGA board. Displayed on a VGA monitor and controlled with the board's push buttons. No processor or software is involved. Every pixel on the screen is calculated by digital logic as the monitor draws it.

*Fin It To Win It* is a 30-second fishing game. The player steers a boat along the surface, lowers a hook into the ocean, and reels up whatever it catches. Fish of different sizes are worth different points, a treasure chest is worth the most, and the shark and floating trash take points away. The player picks Easy or Hard, and wins by reaching the goal score for that mode before time runs out.

*Made By:* Alison Hanshaw and Lily Phillips

## 2. Background

### What is an FPGA?

An FPGA is a chip that can be turned into almost any digital circuit. You describe the circuit you want in code. The chip then rewires itself to become that circuit. This is different from a normal computer. A computer runs a program one step at a time. An FPGA builds real hardware that does many things at once.

We used the **DE1-SoC** board. It has an FPGA chip, four push buttons and a VGA port for a monitor. You can learn more about the board on the [Terasic DE1-SoC page](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836).

### What is Verilog?

Verilog is the language we used to describe our circuits. It looks a bit like regular code. But each line describes a piece of hardware instead of a step in a program. We used Intel's **Quartus** software to turn our Verilog into a circuit on the board.

### How a monitor draws a picture

A monitor does not show the whole picture at once. It draws one pixel at a time. It starts at the top left and moves across each row. Then it moves down to the next row. Our screen has 640 pixels across and 480 rows down. The monitor redraws the whole screen 60 times every second.

The board sends the monitor a color for every pixel. It has to send the right color at the exact moment that pixel is drawn. This system is called **VGA**. You can read more about it in [Project F's beginner guide to FPGA graphics](https://projectf.io/posts/fpga-graphics/).

### The Game Logic

Everything that moves in the game has a position. This includes the boat, the hook, the fish, the shark, the chest, the trash and the clouds. Each position is saved in a small piece of memory called a **register**.

A **state machine** updates these positions about 60 times every second. A state machine is a circuit that is always in one "state," such as "the hook is going down." It follows simple rules to decide what happens next and which state comes after.

### How the game makes random choices

Some things in the game are random. One example is where the chest shows up after you catch it. The game uses circuits called **LFSRs** to make these choices. LFSR stands for linear-feedback shift register. An LFSR makes a long list of numbers that looks random. The game picks a number from this list whenever it needs a random choice.

### Project History
We first prototyped the game in Python (the `Game/` folder) to work out the gameplay and pixel art, then rebuilt it in Verilog for the FPGA (the `Quartus/` folder).

## 3. How to Play

The game is played with the four buttons on the DE1-SoC board.

### Controls

| Button | During the game | On the menu | On the end screen |
|---|---|---|---|
| KEY1 | Move the boat right | Choose Hard | - |
| KEY2 | Move the boat left | Choose Easy | - |
| KEY3 | Hold to lower the hook. Let go to raise it. | Start the game | Play again |
| KEY0 | Reset to the menu | - | Reset to the menu |

### Points

| Item | Points |
|---|---|
| Small fish | +15 |
| Medium fish | +30 |
| Large fish | +50 |
| Treasure chest | +100 |
| Shark | −50 |
| Trash (Hard mode only) | −15 |

### Playing a round

1. Choose Easy or Hard on the menu. Then press KEY3 to start.
2. Move the boat over a fish. Hold KEY3 to drop the hook.
3. When the hook touches something, it grabs it and reels it up on its own.
4. You get the points when the hook reaches the top.
5. Keep fishing until the 30-second timer runs out.

### Winning

Each mode has a goal score. The goal is 200 points on Easy and 300 points on Hard. If you reach the goal, the end screen says **YOU WIN**. If not, it says **TIMES UP**. Press KEY3 to play again.

## 4. Features

### Game Modes

The game has two modes: Easy and Hard. Easy has a goal of 200 points. Hard has a goal of 300 points. Hard mode also adds trash to the water, which takes points away if you catch it.<br>
https://github.com/user-attachments/assets/69846f2c-6ce5-4a02-a0f9-53e5b6090c91

### The Timer

Each round lasts 30 seconds. The timer hangs on a wooden sign next to the score. Its numbers turn red during the last 10 seconds as a warning. When time runs out, the game shows your score next to the goal. If you get at least the goal or more, the game displays "You Win" otherwise "Times Up"<br>
https://github.com/user-attachments/assets/ff3d0bf9-67f4-4c22-8309-cb749f6db4d8

### The Boat and Hook

The boat moves left and right across the top of the water. Holding KEY3 lowers the hook, and letting go brings it back up. The boat cannot move while the hook is moving. This keeps the fishing line straight and makes catching things harder. If you lose a fish to a shark, the hook has to come all the way back to the top before you cast your line again. See the demo video for movements

### Fish

There are small, medium and large fish. Small fish are worth 15 points, medium fish are worth 30 and large fish are worth 50. The bigger fish swim deeper and faster, so they are harder to catch. After you catch a fish, it comes back after a short random wait. See the demo video for point distribution and fish speed.

### The Treasure Chest

The treasure chest sits on the sand and is worth 100 points. It is heavy, so the hook reels it up at half speed. After you catch it, the chest falls back in at a new spot. It slowly fades in as it falls.<br>
https://github.com/user-attachments/assets/b10a075c-704f-4788-b213-727c249443f2

### The Shark
The shark swims across the screen at a random depth. Catching it costs you 50 points, and it also reels up at half speed. If the shark touches a fish on your hook, it eats the fish and you get no points. The word EATEN pops up next to score board. If it touches the chest on your hook, it knocks the chest back down to the sand.<br>
https://github.com/user-attachments/assets/5ce4b109-4841-4ee8-942d-ca6ca5a012ff<br>
https://github.com/user-attachments/assets/d7176820-8b87-4bf9-abfd-54af8e79dc48

### Trash (Hard mode only)

In Hard mode, bottles and pop tabs float in the water. They slowly bob up and down. Catching trash costs you 15 points. After you catch a piece, it fades back in at the same spot.<br>
https://github.com/user-attachments/assets/ae902c64-ddfe-4e5d-9700-acc9d08262e5

### On-screen help

The point values are listed in the top right corner of the screen. The controls are listed in the top left corner of the screen. Both lists fade away after 7 seconds so they don't get in the way. They come back when you return to the menu.<br>
<p align="center">
  <img width="200" alt="points" src="https://github.com/user-attachments/assets/8f3d1efc-821d-4c32-8d9d-707240283ca6" />
  <img width="200" alt="controls" src="https://github.com/user-attachments/assets/e74861b6-83d6-499e-863b-3c44830a9cc7" />
</p>

### Point pop-ups

When you score, the points pop up next to the scoreboard and then fade away. Points you gain show in white. Points you lose show in red.<br>
https://github.com/user-attachments/assets/3d8785ac-5467-4fbc-80bc-8a5e11e92b34<br>
https://github.com/user-attachments/assets/f1834c10-8935-46eb-b540-f04bb618f5e8

### The scenery

Clouds drift slowly across the sky. Coral grows on the sea floor in different colors and heights. The title, score and timer hang
on matching wooden signs at the top of the screen. See the demo video for details

## 5. Design

### 5.1 Overview

![Menu screen](images/menu_screen.png)

The design is split into three kinds of modules:
- **Control** modules (`*_Control.v`) are clocked state machines that decide *where things are* and *what is happening*.
- **Sprite / overlay** modules (`*_Sprite.v`, `*_Overlay.v`, `Text_Line.v` ...) are purely combinational. Given the current pixel `(x, y)`, they answer "is my object here, and what color is it?"
- **The top level** (`fin_it_to_win_it.v`) connects everything and layers the sprites to produce the final color.

```mermaid
flowchart LR
    KEYS[KEY0-3 buttons] --> MENU[Menu_Control]
    KEYS --> GAME[Game_Control]
    KEYS --> BOAT[Boat_Control]
    MENU --> TIMER[Timer_Control]
    TIMER --> RESTART[Restart_Control]
    KEYS --> RESTART
    RESTART -- reset --> GAME
    GAME <--> ITEMS[Fish / Shark / Chest / Trash Control]
    VGA[vga_driver] -- pixel x,y --> SPRITES[Sprite and overlay modules]
    BOAT --> SPRITES
    GAME --> SPRITES
    ITEMS --> SPRITES
    SPRITES --> MIX[Layering and fades in top level]
    MIX --> REG[Output registers] --> OUT[VGA pins]
```

### 5.2 Timing

- `CLOCK_50` (50 MHz) drives everything.
- `vga_driver.v` divides it to the 25 MHz VGA pixel clock and counts the pixel position (`xPixel`, `yPixel`) along with the sync signals.
- Each moving object has a counter that produces a **frame tick** every 833,333 clock cycles (about 60 times per second). Movement, animation and fades all step on this tick, so speeds are measured in *pixels per frame*.

### 5.3 Game flow

```mermaid
stateDiagram-v2
    [*] --> Menu
    Menu --> Playing: KEY3 released
    Playing --> TimesUp: timer reaches 0
    TimesUp --> Menu: KEY3 pressed and released (Play Again)
    Playing --> Menu: KEY0
    TimesUp --> Menu: KEY0
```

- **`Menu_Control.v`** shows the Easy/Hard menu. It waits for `KEY3` to be *released* before starting, so the hook doesn't drop immediately.
- **`Timer_Control.v`** counts down 30 seconds, but only while playing.
- **`Restart_Control.v`** handles Play Again. `KEY3` is also the fishing button, so it is very likely held down at the moment time runs out. The module ignores `KEY3` for half a second and until it is let go, then waits for a fresh press *and release* before resetting the game. Without this, the end screen could disappear instantly.

### 5.4 The game brain

This part is `Game_Control.v`. A three-state machine runs the hook:

| State | What happens |
|---|---|
| `S_FISH` | Hook is free. `KEY3` held = hook goes down 2 px/frame, released = goes up. If the hook's hit box overlaps an item, grab it and go to `S_REEL`. |
| `S_REEL` | Hook rises on its own, carrying the item (1 px/frame for shark and chest). If the shark touches a carried fish, the fish is eaten. If it touches the carried chest, the chest drops. |
| `S_SCORE` | Hook is back at the top: add the points (clamped to −999…9999), tell the item to respawn, show the "+points" pop-up. |

- **Collision detection** uses rectangle overlap tests between the hook's hit box and each item, in parallel.
- **Item IDs** are stored in `caught`: 1–6 = fish, 7 = shark, 8 = chest, 9–12 = trash.
- After time runs out, nothing new can be caught and the score is frozen.
- The score is converted to decimal digits for display with constant division (`/1000`, `/100`, `%10`).

### 5.5 Items and respawning

| Module | Behavior |
|---|---|
| `Fish_Control.v` (×6) | Swims back and forth, randomly turning. When caught: hides off-screen for 1.5–6 s, then swims in from a random edge. Speed and size are set per instance (small/medium/large). |
| `Shark_Control.v` | Crosses the screen at 3 px/frame. After leaving the screen, or being caught, it waits a random time and comes back from a random side at a random depth. |
| `Chest_Control.v` | Sits on the sand. The sand is split into left/middle/right zones. When delivered, the chest hides for 0.75–1.5 s, then **falls in and fades in** at a random spot in a *different* zone. Starts each round at a random spot. |
| `Trash_Control.v` (×4, Hard only) | **Bobs** ±2 px on a 3-second cycle. When delivered, hides 1–3 s, then sinks back into its spot while fading in. |

Every random choice comes from a 16- or 32-bit LFSR. Because players press buttons at unpredictable moments, the LFSR is in a different state each time, so the game plays differently every round.

### 5.6 Drawing

**Sprites.** Pixel art is stored directly in Verilog as constant tables, one row per line, one hex digit per art pixel giving a color index. For example, from `Chest_Sprite.v`:

```verilog
// 0 = empty, 1 = dark edge, 2 = wood, 3 = gold
4'd0:  row = 64'h0011111111111100;
4'd1:  row = 64'h0122322222232210;
```

- Each art pixel is drawn as a 3×3 block of screen pixels, giving the chunky, consistent pixel-art look.
- `Coral_Sprite.v` stores five coral shapes, four color palettes and a mirror option, all chosen per instance with parameters.

**Text.** `Text_Line.v` draws one line of text from a built-in 5×7 pixel font. Position, scale and the text itself are module parameters, for example:

```verilog
Text_Line #(.X0(200), .Y0(156), .SCALE(5), .LEN(8), .TEXT("TIMES UP")) T_UP(pixel_x, pixel_y, t_up);
```

Numbers that change, like the score, timer and pop-up, are drawn by similar digit-drawing code inside their modules.

**Layering.** The top level builds each pixel's color in priority order, with later layers drawn on top:

> sky / ocean gradient / sand → coral → clouds → side text → title banner → boat → fish → trash → shark → chest → hook → score sign → timer → points pop-up → menu → end screen

**Fading.** Things fade in and out by blending with what's behind them:
`color = (background × (16 − α) + foreground × α) / 16`, with α from 0 (invisible) to 16 (solid). This is used for:
- the controls and points lists, which stay up 7 s into a round, then fade (`Fade_Control.v`)
- respawning chests and trash
- the "+15" / "EATEN" pop-up (`Score_Popup.v`), which turns red for anything bad

**Output registers.** The final color and the sync/blank signals pass through two register stages before reaching the VGA pins, so the video DAC always samples values that have stopped changing (see [Results](#5-results)).

### 5.7 File guide

| File | Purpose |
|---|---|
| `fin_it_to_win_it.v` | Top level: wiring, goal and win check, layering, fades, output registers |
| `vga_driver.v` | VGA timing and pixel counter (provided by instructor, see [Citations](#8-citations)) |
| `Menu_Control.v`, `Menu_Overlay.v` | Easy/Hard menu logic and drawing |
| `Timer_Control.v`, `Timer_Sign.v` | 30-second countdown and its sign |
| `Restart_Control.v`, `GameOver_Overlay.v` | Play Again logic and the end screen |
| `Game_Control.v` | Hook, catching, reeling, scoring, shark interactions |
| `Boat_Control.v`, `Boat_Sprite.v`, `Hook_Sprite.v` | Boat movement and drawing, hook drawing |
| `Fish_*.v`, `Shark_*.v`, `Chest_*.v`, `Trash_*.v` | Item movement/respawn and drawing |
| `Scoreboard.v`, `Title_Banner.v`, `Cloud.v`, `Coral_Sprite.v` | Scenery and signs |
| `Text_Line.v`, `Fade_Control.v`, `Score_Popup.v` | Text, fading, points pop-up |

### 5.8 How to extend the project

| To change... | Edit |
|---|---|
| Round length | `START` in `Timer_Control.v` |
| Goal scores | `goal` in `fin_it_to_win_it.v` and the `GOAL 200/300` text in `Menu_Overlay.v`/`GameOver_Overlay.v` |
| Point values | the `pts` case statement in `Game_Control.v` (and the POINTS list in the top level) |
| Hook speed | `DOWN`, `UP`, `SLOW` in `Game_Control.v` |
| Fish speed / size | the `Fish_Control` instances in the top level |
| How long the side text stays up | `HOLD_FRAMES` in `Fade_Control.v` |
| Coral placement | the `Coral_Sprite` parameters (`X0`, `SHAPE`, `COLOR`, `FLIP`, `BOTTOM`) in the top level |

**Adding a new item:**
1. Write a `*_Control.v` (position, and respawn on a `respawn` pulse) and a `*_Sprite.v` (draw at a position).
2. Give it a new ID in `Game_Control.v`: add a hit test, add it to `hit_any`/`hit_id`, give it a points value, and widen `respawn`.
3. In the top level, draw it on the hook when `caught` equals its ID, and add it to the layering list.

**New text** only needs a new `Text_Line` instance. If it uses a letter the font doesn't have yet, add a 5×7 pattern to `Text_Line.v`.

**Testing without the board.** We checked most features by simulating modules in [Icarus Verilog](https://steveicarus.github.io/iverilog/) and rendering screen images straight from the Verilog before compiling in Quartus.

## 6. Results

![End screen](images/end_screen.png)

**FPGA resources.**

> $\color{red}{\text{TODO: update this table from your final compile (Quartus, Compilation Report, Flow Summary). These numbers are from an earlier compile.}}$

| Resource | Used |
|---|---|
| Logic (ALMs) | 9,298 / 32,070 (29%) |
| Registers | 924 |
| Pins | 34 / 457 (7%) |
| Block memory | 0 (all graphics are generated by logic) |
| DSP blocks | 2 / 87 |

**Display glitches and how we fixed them.** As the scene got more detailed, the monitor started showing static, then a permanent black line on one side.
- We rendered full frames from the top module in simulation and confirmed every pixel was correct, so the problem was timing, not drawing logic.
- The VGA driver changes the pixel position at the same instant the DAC samples the color, and the long drawing logic could not settle in time. The Timing Analyzer also reported negative setup slack.
- The fix was to register the color and sync signals in two stages: capture them just before the position changes, then copy them half a pixel later. Everything is delayed equally, so the picture stays aligned, and the black line disappeared.
- We also replaced an early random-coral design, whose divide-by-91 and wide variable lookups were expensive, with fixed coral instances.

**Bugs found by testing.**

| Problem | Cause | Fix |
|---|---|---|
| End screen didn't appear in round 2 | Holding `KEY3` (fishing) when time ran out immediately triggered Play Again | Ignore `KEY3` until released, then require press + release |
| Chest kept respawning in the same area | Out-of-range random values were halved, sending about 2/3 of respawns to x 256–511 | Zone-based respawn: 600 simulated respawns split 194 / 214 / 192 (left / middle / right), never the same zone twice |
| Score changed after time ran out | An item being reeled in at 0 s still scored | Freeze scoring and catching once time is up |

**Score analysis.** From the hook speed, item depths and respawn delays, the theoretical maximum score in 30 seconds is about 790 points. That would need perfect timing and every fish reappearing right under the hook. We set the goals at 200 (Easy) and 300 (Hard) as reachable but challenging.

**Playtest results.** $\color{red}{\text{TODO: average scores from classmates, and whether you changed the goals}}$

## 7. Conclusion

We built a complete, polished arcade-style fishing game in Verilog that runs on the DE1-SoC with no processor and no frame buffer. It includes:
- a difficulty menu, a 30-second timed round, win/lose conditions, and a Play Again loop
- six fish, a shark that can steal your catch, a treasure chest, and floating trash on Hard mode
- animation and polish: drifting clouds, bobbing trash, fade-in respawns, fading help text, and point pop-ups

The most important lessons were:
- **Organize the design as small state machines.** Control logic is kept separate from drawing logic.
- **Mind the timing.** In a "racing the beam" design, every feature added to the screen makes the per-pixel logic longer. Registering the outputs and keeping sprite logic simple were essential for a clean image.
- **Simulate before compiling.** Rendering frames and testing modules in simulation caught several bugs much faster than compiling and testing on the board.

**Future work.** $\color{red}{\text{TODO (optional): ideas such as sound, score on the HEX displays, a high-score table}}$

## 8. Pictures and Video

**Full demo video:** $\color{red}{\text{TODO: YouTube link}}$

**Videos of each part of the game:**

| What you see | Video |
|---|---|
| Boat moving, hook going down and up | $\color{red}{\text{TODO: link}}$ |
| Catching small, medium and large fish | $\color{red}{\text{TODO: link}}$ |
| Shark eating a fish on the hook | $\color{red}{\text{TODO: link}}$ |
| Catching the chest | $\color{red}{\text{TODO: link}}$ |
| Shark knocking the chest off the hook | $\color{red}{\text{TODO: link}}$ |
| Hard level with trash | $\color{red}{\text{TODO: link}}$ |
| Level menu | $\color{red}{\text{TODO: link}}$ |
| Timer running out and the Play Again screen | $\color{red}{\text{TODO: link}}$ |

**Screenshots:**

| Menu | Gameplay (Hard) | End screen |
|---|---|---|
| ![Menu](images/menu_screen.png) | ![Gameplay](images/gameplay.png) | ![End](images/end_screen.png) |

*These screenshots were rendered from the Verilog design in simulation.*

**Photos of the board and monitor:** $\color{red}{\text{TODO: add photos}}$

## 9. Citations

**VGA driver (`vga_driver.v`).** Provided by our instructor, Peter Jamieson, adapted for the DE1 board from [Project F's 640×480 VGA example](https://projectf.io/posts/fpga-graphics/), with ideas from [Alejandro and Will's Verilog Game Engine](https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki). Video timings are from [Project F: Video Timings](https://projectf.io/posts/video-timings-vga-720p-1080p/). We used it unchanged, except that the top level now routes its sync/blank outputs through output registers. From the file's header:

```verilog
// Adaption by Peter Jamieson for DE2-115 from:
// 640x480 from https://projectf.io/posts/fpga-graphics/
// and ideas from Alejandro and Wills project: https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki
```

**Pin assignments.** From the course-provided `DE1_SoC_sets_up_pins.qsf`.

**Artwork.** $\color{red}{\text{TODO: where the pixel art in Game/Images came from, and any sources}}$

**AI assistance.** We used Claude (an AI assistant made by Anthropic) throughout this project. We decided how the game works and how it should look and move. 