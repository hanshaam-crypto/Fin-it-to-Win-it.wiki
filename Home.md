# Fin It To Win It: An FPGA Fishing Game

Lily Phillips ([@phill260](https://github.com/phill260)) and Alison Hanshaw ([@hanshaam-crypto](https://github.com/hanshaam-crypto))<br>
ECE 287 - Digital Systems Design, Fall 2026, Miami University, Dr. Peter Jamieson

**Demo video:** [Youtube Video](https://youtu.be/vK-JNqZ7n-4)

<p align="center">
  <img width="600" alt="gameplay" src="https://github.com/user-attachments/assets/dfed07de-c31d-4c0b-a60c-b37538b971ef" />
</p>



## Contents
1. [What is Fin It To Win It?](#1-what-is-fin-it-to-win-it)
2. [Background](#2-background)
3. [How to Play](#3-how-to-play)
4. [Features](#4-features)
5. [Design](#5-design)
    - [5.1 Overview](#51-overview)
    - [5.2 Timing](#52-timing)
    - [5.3 Game Flow](#53-game-flow)
    - [5.4 Hook and Score](#54-hook-and-score)
    - [5.5 Items and Respawning](#55-items-and-respawning)
    - [5.6 Drawing](#56-drawing)
    - [5.7 The Font](#57-the-font)
    - [5.8 File Guide](#58-file-guide)
    - [5.9 How to Extend The Project](#59-how-to-extend-the-project)
6. [Results](#6-results)
7. [Conclusion](#7-conclusion)
8. [Pictures and Video](#8-pictures-and-video)
9. [AI Usage](#9-ai-usage)
10. [Citations](#10-citations)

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

### On-Screen Help

The point values are listed in the top right corner of the screen. The controls are listed in the top left corner of the screen. Both lists fade away after 7 seconds so they don't get in the way. They come back when you return to the menu.<br>
<p align="center">
  <img width="200" alt="points" src="https://github.com/user-attachments/assets/8f3d1efc-821d-4c32-8d9d-707240283ca6" />
  <img width="200" alt="controls" src="https://github.com/user-attachments/assets/e74861b6-83d6-499e-863b-3c44830a9cc7" />
</p>

### Point Pop-Ups

When you score, the points pop up next to the scoreboard and then fade away. Points you gain show in white. Points you lose show in red.<br>
https://github.com/user-attachments/assets/3d8785ac-5467-4fbc-80bc-8a5e11e92b34<br>
https://github.com/user-attachments/assets/f1834c10-8935-46eb-b540-f04bb618f5e8

### The Scenery

Clouds drift slowly across the sky. Coral grows on the sea floor in different colors and heights. The title, score and timer hang
on matching wooden signs at the top of the screen. See the demo video for details

## 5. Design

### 5.1 Overview

The game is built from many small pieces of Verilog called **modules**. Each module has one job. There are three kinds of modules.

- **Control modules** keep track of where things are and what is happening. Their names end in `_Control`. For example, `Boat_Control` moves the boat.
- **Drawing modules** decide what each object looks like. Their names end in `_Sprite` or `_Overlay`. For example, `Boat_Sprite` draws the boat.
- **The top module** is called `fin_it_to_win_it`. It connects all the other modules. It also decides which object shows on top when two of them overlap.

<p align="center">
<img width="300" alt="5 1Overview" src="https://github.com/user-attachments/assets/31d1f1e2-cc44-44f3-909b-957185b6f9f9" />
</p>

### 5.2 Timing

The board has a clock that ticks 50 million times every second. Everything in the game runs on this clock.

The monitor needs a slower clock. The VGA driver splits the main clock in half to make it. The VGA driver also keeps track of which pixel the monitor is drawing right now.

The game moves things about 60 times every second. Each control module counts clock ticks. When it reaches 833,333 ticks, it moves its object one step. Then it starts counting again. This gives about 60 steps every second.

### 5.3 Game Flow

The game is always in one of four stages.

1. **Menu.** The player picks Easy or Hard.
2. **Wait.** The game waits for the player to let go of KEY3. This stops the hook from dropping right when the game starts.
3. **Play.** The 30-second timer counts down.
4. **Times up.** The end screen shows the score and the goal.

Pressing KEY3 on the end screen goes back to the menu. Pressing KEY0 goes back to the menu from any stage.

<p align="center">
<img width="300" alt="5 3GameFlow" src="https://github.com/user-attachments/assets/de08f2ab-bfa3-402d-8e88-de0e11004718" />
</p>

The Play Again button needed special care. KEY3 is also the fishing button. Players are often holding it when time runs out. So the game ignores KEY3 for half a second after time runs out. Then it waits for the player to let go. Only a new press counts as Play Again.

### 5.4 Hook and Score

The module `Game_Control` runs the hook and the score. The hook is always in one of three states.

1. **Fish.** The player controls the hook with KEY3. If the hook touches an item, the game remembers which item it was. Then it moves to the next state.
2. **Reel.** The hook rises on its own and carries the item. The shark and the chest rise at half speed because they are heavy.
3. **Score.** The hook is back at the top. The game adds the points and sends the item back into the water. Then the hook goes back to the Fish state.

<p align="center">
<img width="300" alt="5 4HookandScore" src="https://github.com/user-attachments/assets/d61e3ac3-4c55-4cd8-bc06-0c3a24e2dbd5" />
</p>

**How the game knows the hook touched something.** Every object has an invisible rectangle around it. This rectangle is called a **hitbox**. The game checks if the hook's hitbox overlaps each item's hitbox. It checks all the items at the same time. This takes only four comparisons for each item.

**Shark Hitbox.** While the hook is reeling up, the game also checks the shark's hitbox. If the shark touches a fish on the hook, the fish is eaten. The player gets no points. If the shark touches the chest on the hook, the chest falls back to the sand.

### 5.5 Items and Respawning

Each item has its own control module.

- **Fish** swim back and forth. They sometimes turn around at random. After a fish is caught, it hides for a random time. Then it swims back in from one side of the screen.
- **The shark** swims across the screen at a random depth. After it leaves the screen, it waits a random time and comes back.
- **The chest** sits on the sand. The sand is split into a left, middle and right zone. After the chest is caught, it comes back in a different zone. It falls into place and fades in.
- **Trash** bobs slowly up and down. After a piece is caught, it fades back in at the same spot.

The random choices come from LFSRs. These are circuits that make a list of random-looking numbers. The player presses buttons at unpredictable times. So the game gets a different number each time it needs one.

### 5.6 Drawing

The game does not store the picture anywhere. Instead, it works out the color of each pixel at the moment the monitor draws it.

For each pixel, every drawing module checks where the object is, and depending on the placement, it displays a certain color.

**Sprites.** Each picture in the game is called a **sprite**. Sprites are stored in the code as rows of numbers. Each number picks a color. A 0 means "see-through." For example, here are the first two rows of the treasure chest:

```verilog
// 0 = empty, 1 = dark edge, 2 = wood, 3 = gold
4'd0:  row = 64'h0011111111111100;
4'd1:  row = 64'h0122322222232210;
```

Each number in a row becomes a 3 by 3 square of pixels on the screen. This gives the game its chunky pixel-art look.

**Layers.** When two objects overlap, the top module picks which one it shows. It draws the background first. Then it draws each object on top in order. So, the Verilog that was written last in the module is what will be displayed on top. The order goes from back to front:

> sky, ocean and sand → coral → clouds → text → title sign → boat → fish → trash → shark → chest → hook → score and timer signs → pop-ups → menu → end screen

**Fading.** Some things fade in and out. The game does this by mixing the object's color with the color behind it. At the start of a fade it uses only the background color. Then it slowly adds more of the object's color until the object is fully shown.

### 5.7 The Font

All the text in the game uses a pixel font that we built vibe-coding with Claude. Each letter is a small grid that is 5 dots wide and 7 dots tall. A 1 means "color this dot." A 0 means "leave it empty." Here is the letter A.

```
01110
10001
10001
11111
10001
10001
10001
```

The module `Text_Line` draws one line of text. You tell it where the text goes, how big it is and what it says. Here is the line that draws TIMES UP on the end screen.

```verilog
Text_Line #(.X0(200), .Y0(156), .SCALE(5), .LEN(8), .TEXT("TIMES UP")) T_UP(pixel_x, pixel_y, t_up);
```

`X0` and `Y0` set where the text starts. `SCALE` sets the size. At a scale of 5, each dot becomes a 5 by 5 square. `LEN` is the number of letters, and `TEXT` is what it says.

We only added letters when we needed them. For example, we added the letter B when we wrote "BOAT" in the controls.

### 5.8 File Guide

| File | What it does |
|---|---|
| `fin_it_to_win_it.v` | The top module. Connects everything and picks the color on top. |
| `vga_driver.v` | Talks to the monitor. Given to us by our professor. |
| `Menu_Control.v`, `Menu_Overlay.v` | The Easy and Hard menu |
| `Timer_Control.v`, `Timer_Sign.v` | The 30-second timer and its sign |
| `Restart_Control.v`, `GameOver_Overlay.v` | The Play Again button and the end screen |
| `Game_Control.v` | The hook, catching items and the score |
| `Boat_Control.v`, `Boat_Sprite.v`, `Hook_Sprite.v` | The boat and the hook |
| `Fish_`, `Shark_`, `Chest_` and `Trash_` files | How each item moves and what it looks like |
| `Scoreboard.v`, `Title_Banner.v`, `Cloud.v`, `Coral_Sprite.v` | The signs and the scenery |
| `Text_Line.v` | The font and drawing text |
| `Fade_Control.v`, `Score_Popup.v` | Fading text and the points pop-ups |

### 5.9 How to Extend The Project

Here is where to make common changes.

| To change this | Edit this |
|---|---|
| How long a round lasts | `START` in `Timer_Control.v` |
| The goal scores | `goal` in `fin_it_to_win_it.v` and the goal text in `Menu_Overlay.v` |
| How many points each item is worth | The `pts` list in `Game_Control.v` |
| How fast the boat moves | `SPEED` in `Boat_Control.v` |
| How fast the hook moves | `DOWN`, `UP` and `SLOW` in `Game_Control.v` |
| How long the help text stays up | `HOLD_FRAMES` in `Fade_Control.v` |
| Where the coral sits | The `Coral_Sprite` lines in `fin_it_to_win_it.v` |

**To add a new item:**

1. Make a control module to move it and a sprite module to draw it.
2. In `Game_Control.v`, give it a hitbox, an ID number and a point value.
3. In the top module, add it to the drawing order.

**To add new text,** add a new `Text_Line` line. If a letter is missing, add its 5 by 7 grid to `Text_Line.v`.

## 6. Results

**FPGA resources.**

| Resource | Used |
|---|---|
| Logic (ALMs) | 14,038 / 32,070 (44%) |
| Registers | 1245 |
| Pins | 34 / 457 (7%) |
| Block memory | 0 (all graphics are generated by logic) |
| DSP blocks | 27 / 87 (31%) |

The game uses no memory blocks at all. Every picture is drawn by logic as the screen is drawn.

### Problems we fixed

**The screen had static and a black line.**
As we added more to the screen, the picture started to glitch. A black line also showed up on one side. The game's logic was correct, but it was too slow. The monitor was reading each color before the game finished working it out. We fixed this by holding each color for a moment before sending it to the monitor. After that, the black line and static went away.

**The end screen disappeared too fast.**
KEY3 is both the fishing button and the Play Again button. Players were often still holding KEY3 when time ran out. The game took this as a Play Again press and skipped the end screen. We fixed this by making the game wait for the player to let go of KEY3 first.

**The chest kept showing up in the same area.**
The chest was supposed to appear in a random spot. But it landed in the middle of the screen most of the time. We split the sand into three zones. Now the chest always moves to a different zone. We tested it 600 times, and the chest landed in each zone about the same number of times.

**The score changed after time ran out.**
If a fish was still being reeled in at 0 seconds, it still added points. We fixed this by stopping all scoring when the timer hits 0.

## 7. Conclusion

We built a full fishing game in Verilog on the DE1-SoC board. The game has a menu, two levels, a 30-second timer and a win screen. Players catch fish and avoid the shark and trash. Every picture is drawn by the board itself as the screen is drawn.

### What we learned

- **Small pieces are easier.** We split the game into many small modules. Each one had one job. This made it easier to find and fix problems.
- **Hardware has to be fast.** Every pixel has to be ready on time. When we added too much at once, the picture glitched. We learned to keep the drawing simple and fast.
- **Test early and often.** Testing on the computer helped us find bugs before loading the game onto the board.
- **AI is a helpful tool.** Claude helped us add features faster. But we still had to test everything and decide what the game should do.

### What we would add next

- Sound effects when you catch something
- The score shown on the board's number displays
- A high score that is saved between games

## 8. Pictures and Video

**Full demo video:** [Youtube Video](https://youtu.be/vK-JNqZ7n-4)

**Videos of each part of the game:**

| What you see | Video |
|---|---|
| Boat moving, hook going down and up | [Watch Video](https://youtu.be/5HArnfDsBmQ) |
| Catching small, medium and large fish | [Watch Video](https://youtu.be/0H93pcKyNVE) |
| Shark eating a fish on the hook | [Watch Video](https://youtu.be/cNweTzZLrv4) |
| Catching the chest | [Watch Video](https://youtu.be/xcxsN4C2N5I) |
| Shark knocking the chest off the hook | [Watch Video](https://youtu.be/xcxsN4C2N5I) |
| Hard level with trash | [Watch Video](https://youtu.be/HQLwlf2qmBE) |
| Level menu Hard| [See Image](https://github.com/user-attachments/assets/c653b887-de61-419d-ae69-40c112edf6a8) |
| Level menu Easy| [See Image](https://github.com/user-attachments/assets/572c654e-eccd-4894-b801-f35a93b22b92) |
| Timer running out and the Play Again screen | [See Image](https://github.com/user-attachments/assets/ebcbbfe1-3eee-4f52-851a-5a1c1d62bbde) |
| Timer running out and the Win screen | [See Image](https://github.com/user-attachments/assets/013ea5ce-71ad-4ba9-91bc-89c7da692a0f) |



**Image of the Board.**
<img width="600" alt="Screenshot 2026-12-10 171123" src="https://github.com/user-attachments/assets/ce782a3c-e1a2-48b6-a828-843d56f74b24" />

## 9. AI Usage

We used Claude, an AI assistant, during this project. We built the base game on our own. Then we used Claude to vibe-code our ideas for extra features and display additions. This means we described what we wanted, and Claude wrote the code. We ensured that we understood any additions before moving on or adding it to the project. We want to be clear about which parts it helped with.

**What we did ourselves:**
- We came up with the game idea and the gameplay.
- We decided what every feature should do and how it should look.
- We tested every change on the board and asked for fixes when something looked wrong.
- We made it so the shark would eat the fish or knock the chest off the line.
- We created the sections for where the fish would appear. Small fish higher and large fish lower.
- We lined up the background and fixed the placement of all objects.
- Added the score at the top and incremented it.
- Added controls and points at the top of the screen.

**What Claude helped with:**
- **Font:** Wrote the font in Text_Line.v.
- **End screen:** Showed the final score and the goal. Added YOU WIN and TIMES UP.
- **Menu and goals:** Made Play Again go back to the menu.
- **Sprites and Images:** Wrote the images drawing code from the pictures we gave it.
- **Chest and trash:** Made them fall and fade back in. Made the trash bob. Made the chest use the whole sand row.
- **Fading and pop-ups:** Wrote the fading help text and the points pop-ups.

## 10. Citations

### Code from others

**VGA driver (`vga_driver.v`)**
Our professor, Dr. Peter Jamieson, gave us this file. It controls the timing for the monitor. He based it on [Project F's FPGA graphics guide](https://projectf.io/posts/fpga-graphics/). He also used ideas from [Alejandro and Will's Verilog Game Engine](https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki). We did not change this file. Here is the top of the file, which credits these sources:

```verilog
// Adaption by Peter Jamieson for DE2-115 from:
// 640x480 from https://projectf.io/posts/fpga-graphics/
// and ideas from Alejandro and Wills project: https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki
```

**Pin assignments:**
The file that connects our code to the board's buttons and VGA port came from our class. It is called `DE1_SoC_sets_up_pins.qsf`.

### AI

We used the AI Claude, to help with parts of this project. See [Section 9: AI Usage](#9-ai-usage) for the full list.

### Pictures

- **Image Inspiration:** The original images for the fish, shark, chest, coral, hook, and fisherman were images that we found online by searching "cute clipart of ...". Here is the original doc where all the images were held, [InspirationImages](https://github.com/user-attachments/assets/aafd555a-637f-48d3-9bb2-053e22d88db2)
- **Execution:** Originally, the game was fully implemented on Visual Studio Code (VS Code) as it was most familiar to us. After we realized we could not use full images and instead had to use pixel art, we used Claude to generate and teach us how to make pixels. The pixels were based off of the orignal images. 


### Tools

- [Intel Quartus Prime Lite](https://www.intel.com/content/www/us/en/products/details/fpga/development-tools/quartus-prime.html), to build the game for the board
- [GitHub](https://github.com/hanshaam-crypto/Fin-it-to-Win-it), to share our code