<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Fin It To Win It — An FPGA Fishing Game</h1>
<blockquote>
<p>⚠️ <strong>TODO:</strong> Team member names, course number and semester
(GitHub: <a href="https://github.com/phill260">@phill260</a>, <a href="https://github.com/hanshaam-crypto">@hanshaam-crypto</a>)</p>
</blockquote>
<p><strong>🎥 Demo video:</strong> ⚠️ <strong>TODO:</strong> paste YouTube link here</p>
<p><a href="https://claude.ai/chat/images/gameplay.png">Gameplay</a></p>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#1-problem-description">Problem Description</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#2-background">Background</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#3-how-to-play">How to Play</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#4-design">Design</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#5-results">Results</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#6-conclusion">Conclusion</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#7-pictures-and-video">Pictures and Video</a></li>
<li><a href="https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#8-citations">Citations</a></li>
</ol>
<hr>
<h2>1. Problem Description</h2>
<p>The goal of this project was to build a complete, playable video game entirely in hardware: written in Verilog, running on the DE1-SoC FPGA board, displayed on a VGA monitor and controlled with the board's push buttons. No processor or software is involved. Every pixel on the screen is calculated by digital logic as the monitor draws it.</p>
<p><em>Fin It To Win It</em> is a 30-second fishing game. The player steers a boat along the surface, lowers a hook into the ocean, and reels up whatever it catches. Fish of different sizes are worth different points, a treasure chest is worth the most, and the shark and floating trash take points away. The player picks Easy or Hard, and wins by reaching the goal score for that mode before time runs out.</p>
<p>The main challenges were:</p>
<ul>
<li>drawing a detailed, animated scene with no frame buffer (no memory holding the image),</li>
<li>building the game logic (movement, collisions, scoring, timing, menus) as state machines,</li>
<li>keeping the design fast enough to produce a clean 640×480 VGA image.</li>
</ul>
<h2>2. Background</h2>
<p><strong>DE1-SoC board.</strong> The <a href="https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&amp;No=836">Terasic DE1-SoC</a> has an Intel Cyclone V FPGA (5CSEMA5F31C6), a 50 MHz clock, four push buttons (<code>KEY0</code>–<code>KEY3</code>) and a VGA output driven by a video DAC. We used Quartus Prime 23.1 Lite to build the design.</p>
<p><strong>How VGA works.</strong> A VGA monitor draws the screen one pixel at a time, left to right and top to bottom, about 60 times per second. For 640×480 at 60 Hz, the pixel clock is 25 MHz, and each line is 800 pixel-times long: 640 visible pixels plus a blanking period with a horizontal sync pulse. Each frame is 525 lines: 480 visible plus a blanking period with a vertical sync pulse. The design must supply the right red, green and blue values for each pixel at the moment the monitor draws it.
More detail: <a href="https://projectf.io/posts/fpga-graphics/">Project F — Beginning FPGA Graphics</a> and <a href="https://projectf.io/posts/video-timings-vga-720p-1080p/">Video Timings: VGA, SVGA, 720p, 1080p</a>.</p>
<p><strong>"Racing the beam."</strong> There is no stored image. For every pixel, the logic checks what should be at that <code>(x, y)</code> position (sky, a fish, a letter of text...) and outputs that color immediately. This is how early arcade machines and consoles worked. It saves memory, but all of the drawing logic must finish within one pixel's time.</p>
<p><strong>Game logic in hardware.</strong> Everything that moves (boat, hook, fish, shark, chest, trash, clouds) is a register updated by a <strong>finite state machine</strong> about 60 times per second. Randomness, such as where items respawn, comes from <strong>LFSRs</strong> (linear-feedback shift registers): simple circuits that produce a sequence of numbers that looks random.</p>
<p><strong>Project history.</strong> We first prototyped the game in Python (the <code>Game/</code> folder) to work out the gameplay and pixel art, then rebuilt it in Verilog for the FPGA (the <code>Quartus/</code> folder).</p>
<h2>3. How to Play</h2>

Button | Action
-- | --
KEY1 | Move the boat right (on the menu: choose Hard)
KEY2 | Move the boat left (on the menu: choose Easy)
KEY3 | Hold to lower the hook, release to raise it (on the menu: Start; at the end: Play Again)
KEY0 | Reset to the menu


<p><em>These screenshots were rendered from the Verilog design in simulation.</em></p>
<blockquote>
<p>⚠️ <strong>TODO:</strong> add photos of the board and monitor running the game.</p>
</blockquote>
<h2>8. Citations</h2>
<p><strong>VGA driver (<code>vga_driver.v</code>).</strong> Provided by our instructor, Peter Jamieson, adapted for the DE1 board from <a href="https://projectf.io/posts/fpga-graphics/">Project F's 640×480 VGA example</a>, with ideas from <a href="https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki">Alejandro and Will's Verilog Game Engine</a>. Video timings are from <a href="https://projectf.io/posts/video-timings-vga-720p-1080p/">Project F — Video Timings</a>. We used it unchanged, except that the top level now routes its sync/blank outputs through output registers. From the file's header:</p>
<pre><code class="language-verilog">// Adaption by Peter Jamieson for DE2-115 from:
// 640x480 from https://projectf.io/posts/fpga-graphics/
// and ideas from Alejandro and Wills project: https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki
</code></pre>
<p><strong>Pin assignments.</strong> From the course-provided <code>DE1_SoC_sets_up_pins.qsf</code>.</p>
<p><strong>Artwork.</strong></p>
<blockquote>
<p>⚠️ <strong>TODO:</strong> say where the pixel art in <code>Game/Images</code> came from (drawn by us? based on a reference?) and link any sources.</p>
</blockquote>
<p><strong>AI assistance.</strong></p>
<blockquote>
<p>⚠️ <strong>TODO:</strong> if your course requires it, describe any AI tools you used and for what.</p>
</blockquote>
<p><strong>Everything else</strong> (game logic, sprites, text rendering, menus, effects) was written by our team.</p></body></html><!--EndFragment-->
</body>
</html># Fin It To Win It — An FPGA Fishing Game

> ⚠️ **TODO:** Team member names, course number and semester
> (GitHub: [[@phill260](https://github.com/phill260)](https://github.com/phill260), [[@hanshaam-crypto](https://github.com/hanshaam-crypto)](https://github.com/hanshaam-crypto))

**🎥 Demo video:** ⚠️ **TODO:** paste YouTube link here

![[Gameplay](https://claude.ai/chat/images/gameplay.png)](images/gameplay.png)

## Contents
1. [[Problem Description](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#1-problem-description)](#1-problem-description)
2. [[Background](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#2-background)](#2-background)
3. [[How to Play](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#3-how-to-play)](#3-how-to-play)
4. [[Design](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#4-design)](#4-design)
5. [[Results](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#5-results)](#5-results)
6. [[Conclusion](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#6-conclusion)](#6-conclusion)
7. [[Pictures and Video](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#7-pictures-and-video)](#7-pictures-and-video)
8. [[Citations](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#8-citations)](#8-citations)

---

## 1. Problem Description

The goal of this project was to build a complete, playable video game entirely in hardware: written in Verilog, running on the DE1-SoC FPGA board, displayed on a VGA monitor and controlled with the board's push buttons. No processor or software is involved. Every pixel on the screen is calculated by digital logic as the monitor draws it.

*Fin It To Win It* is a 30-second fishing game. The player steers a boat along the surface, lowers a hook into the ocean, and reels up whatever it catches. Fish of different sizes are worth different points, a treasure chest is worth the most, and the shark and floating trash take points away. The player picks Easy or Hard, and wins by reaching the goal score for that mode before time runs out.

The main challenges were:
- drawing a detailed, animated scene with no frame buffer (no memory holding the image),
- building the game logic (movement, collisions, scoring, timing, menus) as state machines,
- keeping the design fast enough to produce a clean 640×480 VGA image.

## 2. Background

**DE1-SoC board.** The [[Terasic DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836)](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836) has an Intel Cyclone V FPGA (5CSEMA5F31C6), a 50 MHz clock, four push buttons (`KEY0`–`KEY3`) and a VGA output driven by a video DAC. We used Quartus Prime 23.1 Lite to build the design.

**How VGA works.** A VGA monitor draws the screen one pixel at a time, left to right and top to bottom, about 60 times per second. For 640×480 at 60 Hz, the pixel clock is 25 MHz, and each line is 800 pixel-times long: 640 visible pixels plus a blanking period with a horizontal sync pulse. Each frame is 525 lines: 480 visible plus a blanking period with a vertical sync pulse. The design must supply the right red, green and blue values for each pixel at the moment the monitor draws it.
More detail: [[Project F — Beginning FPGA Graphics](https://projectf.io/posts/fpga-graphics/)](https://projectf.io/posts/fpga-graphics/) and [[Video Timings: VGA, SVGA, 720p, 1080p](https://projectf.io/posts/video-timings-vga-720p-1080p/)](https://projectf.io/posts/video-timings-vga-720p-1080p/).

**"Racing the beam."** There is no stored image. For every pixel, the logic checks what should be at that `(x, y)` position (sky, a fish, a letter of text...) and outputs that color immediately. This is how early arcade machines and consoles worked. It saves memory, but all of the drawing logic must finish within one pixel's time.

**Game logic in hardware.** Everything that moves (boat, hook, fish, shark, chest, trash, clouds) is a register updated by a **finite state machine** about 60 times per second. Randomness, such as where items respawn, comes from **LFSRs** (linear-feedback shift registers): simple circuits that produce a sequence of numbers that looks random.

**Project history.** We first prototyped the game in Python (the `Game/` folder) to work out the gameplay and pixel art, then rebuilt it in Verilog for the FPGA (the `Quartus/` folder).

## 3. How to Play

| Button | Action |
|---|---|
| `KEY1` | Move the boat right (on the menu: choose **Hard**) |
| `KEY2` | Move the boat left (on the menu: choose **Easy**) |
| `KEY3` | Hold to lower the hook, release to raise it (on the menu: **Start**; at the end: **Play Again**) |
| `KEY0` | Reset to the menu |

| Item | Points |
|---|---|
| Small fish | +15 |
| Medium fish | +30 |
| Large fish | +50 |
| Treasure chest | +100 |
| Shark | −50 |
| Trash (Hard only) | −15 |

- **Goal:** 200 points on Easy, 300 on Hard, within 30 seconds. Reach it and the end screen says **YOU WIN**; otherwise it says **TIMES UP**.
- The boat can't move while the hook is in the water.
- If the shark touches a fish you're reeling in, it **eats** it: the fish disappears and you get 0 points, but the empty hook still has to reel all the way up. If the shark touches the chest, it knocks it back onto the sand.
- Deeper items are worth more but take longer to reel in. The shark and chest reel in at half speed.

## 4. Design

### 4.1 Overview

![[Menu screen](https://claude.ai/chat/images/menu_screen.png)](images/menu_screen.png)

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

### 4.2 Timing

- `CLOCK_50` (50 MHz) drives everything.
- `vga_driver.v` divides it to the 25 MHz VGA pixel clock and counts the pixel position (`xPixel`, `yPixel`) along with the sync signals.
- Each moving object has a counter that produces a **frame tick** every 833,333 clock cycles (about 60 times per second). Movement, animation and fades all step on this tick, so speeds are measured in *pixels per frame*.

### 4.3 Game flow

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

### 4.4 The game brain: `Game_Control.v`

A three-state machine runs the hook:

| State | What happens |
|---|---|
| `S_FISH` | Hook is free. `KEY3` held = hook goes down 2 px/frame, released = goes up. If the hook's hit box overlaps an item, grab it and go to `S_REEL`. |
| `S_REEL` | Hook rises on its own, carrying the item (1 px/frame for shark and chest). If the shark touches a carried fish, the fish is eaten. If it touches the carried chest, the chest drops. |
| `S_SCORE` | Hook is back at the top: add the points (clamped to −999…9999), tell the item to respawn, show the "+points" pop-up. |

- **Collision detection** uses rectangle overlap tests between the hook's hit box and each item, in parallel.
- **Item IDs** are stored in `caught`: 1–6 = fish, 7 = shark, 8 = chest, 9–12 = trash.
- After time runs out, nothing new can be caught and the score is frozen.
- The score is converted to decimal digits for display with constant division (`/1000`, `/100`, `%10`).

### 4.5 Items and respawning

| Module | Behavior |
|---|---|
| `Fish_Control.v` (×6) | Swims back and forth, randomly turning. When caught: hides off-screen for 1.5–6 s, then swims in from a random edge. Speed and size are set per instance (small/medium/large). |
| `Shark_Control.v` | Crosses the screen at 3 px/frame. After leaving the screen, or being caught, it waits a random time and comes back from a random side at a random depth. |
| `Chest_Control.v` | Sits on the sand. The sand is split into left/middle/right zones. When delivered, the chest hides for 0.75–1.5 s, then **falls in and fades in** at a random spot in a *different* zone. Starts each round at a random spot. |
| `Trash_Control.v` (×4, Hard only) | **Bobs** ±2 px on a 3-second cycle. When delivered, hides 1–3 s, then sinks back into its spot while fading in. |

Every random choice comes from a 16- or 32-bit LFSR. Because players press buttons at unpredictable moments, the LFSR is in a different state each time, so the game plays differently every round.

### 4.6 Drawing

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

**Output registers.** The final color and the sync/blank signals pass through two register stages before reaching the VGA pins, so the video DAC always samples values that have stopped changing (see [[Results](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#5-results)](#5-results)).

### 4.7 File guide

| File | Purpose |
|---|---|
| `fin_it_to_win_it.v` | Top level: wiring, goal and win check, layering, fades, output registers |
| `vga_driver.v` | VGA timing and pixel counter (provided by instructor, see [[Citations](https://claude.ai/chat/635dd628-d343-4ddb-88cf-4e4d9f1fb5e1#8-citations)](#8-citations)) |
| `Menu_Control.v`, `Menu_Overlay.v` | Easy/Hard menu logic and drawing |
| `Timer_Control.v`, `Timer_Sign.v` | 30-second countdown and its sign |
| `Restart_Control.v`, `GameOver_Overlay.v` | Play Again logic and the end screen |
| `Game_Control.v` | Hook, catching, reeling, scoring, shark interactions |
| `Boat_Control.v`, `Boat_Sprite.v`, `Hook_Sprite.v` | Boat movement and drawing, hook drawing |
| `Fish_*.v`, `Shark_*.v`, `Chest_*.v`, `Trash_*.v` | Item movement/respawn and drawing |
| `Scoreboard.v`, `Title_Banner.v`, `Cloud.v`, `Coral_Sprite.v` | Scenery and signs |
| `Text_Line.v`, `Fade_Control.v`, `Score_Popup.v` | Text, fading, points pop-up |

### 4.8 How to extend the project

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

**Testing without the board.** We checked most features by simulating modules in [[Icarus Verilog](https://steveicarus.github.io/iverilog/)](https://steveicarus.github.io/iverilog/) and rendering screen images straight from the Verilog before compiling in Quartus.

## 5. Results

![[End screen](https://claude.ai/chat/images/end_screen.png)](images/end_screen.png)

**FPGA resources.**

> ⚠️ **TODO:** update the table from your final compile (Quartus → Compilation Report → Fitter → Summary). The numbers below are from a compile earlier in development.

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
> ⚠️ **TODO:** add playtest results, e.g. average scores from classmates, and whether you adjusted the goals.

## 6. Conclusion

We built a complete, polished arcade-style fishing game in Verilog that runs on the DE1-SoC with no processor and no frame buffer. It includes:
- a difficulty menu, a 30-second timed round, win/lose conditions, and a Play Again loop
- six fish, a shark that can steal your catch, a treasure chest, and floating trash on Hard mode
- animation and polish: drifting clouds, bobbing trash, fade-in respawns, fading help text, and point pop-ups

The most important lessons were:
- **Organize the design as small state machines.** Control logic is kept separate from drawing logic.
- **Mind the timing.** In a "racing the beam" design, every feature added to the screen makes the per-pixel logic longer. Registering the outputs and keeping sprite logic simple were essential for a clean image.
- **Simulate before compiling.** Rendering frames and testing modules in simulation caught several bugs much faster than compiling and testing on the board.

> ⚠️ **TODO (optional):** future work ideas, e.g. sound through the audio codec, showing the score on the HEX displays, a high-score table.

## 7. Pictures and Video

**🎥 Demo video:** ⚠️ **TODO:** YouTube link

| [Menu](https://claude.ai/chat/images/menu_screen.png) | [Gameplay](https://claude.ai/chat/images/gameplay.png) (Hard) | [End](https://claude.ai/chat/images/end_screen.png) screen |
|---|---|---|
| ![Menu](images/menu_screen.png) | ![Gameplay](images/gameplay.png) | ![End](images/end_screen.png) |

*These screenshots were rendered from the Verilog design in simulation.*

> ⚠️ **TODO:** add photos of the board and monitor running the game.

## 8. Citations

**VGA driver (`vga_driver.v`).** Provided by our instructor, Peter Jamieson, adapted for the DE1 board from [[Project F's 640×480 VGA example](https://projectf.io/posts/fpga-graphics/)](https://projectf.io/posts/fpga-graphics/), with ideas from [[Alejandro and Will's Verilog Game Engine](https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki)](https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki). Video timings are from [[Project F — Video Timings](https://projectf.io/posts/video-timings-vga-720p-1080p/)](https://projectf.io/posts/video-timings-vga-720p-1080p/). We used it unchanged, except that the top level now routes its sync/blank outputs through output registers. From the file's header:

```verilog
// Adaption by Peter Jamieson for DE2-115 from:
// 640x480 from https://projectf.io/posts/fpga-graphics/
// and ideas from Alejandro and Wills project: https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki
```

**Pin assignments.** From the course-provided `DE1_SoC_sets_up_pins.qsf`.

**Artwork.**
> ⚠️ **TODO:** say where the pixel art in `Game/Images` came from (drawn by us? based on a reference?) and link any sources.

**AI assistance.**
> ⚠️ **TODO:** if your course requires it, describe any AI tools you used and for what.

**Everything else** (game logic, sprites, text rendering, menus, effects) was written by our team.
