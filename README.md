<p align="center">
  <img src="assets/logo.png" alt="Tape Board logo" width="160">
</p>

# Tape Board

**A copper-tape circuit designer for 3D printed boards.**

Tape Board lets you design a circuit board, then 3D print it. You print the plate, press copper tape onto the raised lines, and solder component legs through the holes. No etching, no chemicals, and no PCB fab order.

Works on **Windows** and **Android**.

Created by R. Heller · [☕ Support on Buy Me a Coffee](https://buymeacoffee.com/Rheller82)

---

## New in 1.0.3: big boards, edge wraps and split printing

- **Easy mode:** a simpler layout for your first boards, with just the essentials, a "Start here" panel and a one-click example. **Full layout** brings everything back at any time.
- **Light and dark colours:** the app now opens in a light theme; the ☾ / ☀ button at the top right switches to the original dark colours, and the choice is remembered.
- **Double-sided (inlay strips):** a fourth double-sided design. One board with a channel on each face for every tape run, and taped strips that press in from outside. Tape can cross, and there are only two files to print.
- **Big boards just work:** no 200 mm size limit, no crash when exporting large double-sided covers, STL files many times smaller, and every exported part is a clean, closed mesh that slicers don't need to repair.
- **SMD parts on the bottom face:** flip an SMD part to put it on the bottom of a double-sided board.
- **Edge wraps:** on a double-sided board one piece of tape can run off the top, round the board edge and onto the bottom. The board gets a groove and rounded corners there, so the copper sits just inside the edge and bends instead of creasing.
- **Split for printing:** a board too big for your printer is cut into pieces that fit, with dovetail tabs that lock them together, and every Export saves a zip of numbered pieces.

See the [changelog](#103) for details.

---

## New in 1.0.2: cover designs

The big one for this release: boards can now be printed with a **cover**, so the copper tape sits *below* the surface instead of on top of it. The tape is protected, the cover acts like solder mask, part names are engraved right into it, and the finished board looks far more like a real PCB. You still get the easy part of a raised board: the tape goes onto raised lines (or separate strips) on the bench, where it's simple to press down and trim.

There are three new cover designs, all picked from the **Traces** setting:

| Design | What you print | What you get |
| --- | --- | --- |
| **Raised + cover piece** | A base with raised lines, and a cover with openings shaped like the traces | Tape on one side, recessed below a clean top face |
| **Double-sided (two pieces)** | Two pieces that are each other's cover | Tape on **both** sides of the board, copper showing on each face |
| **Double-sided (strips, traces can cross)** | A bottom cover, a top cover, and one flat strip per tape run | Tape on both sides, and top and bottom tape can **cross**, just like a factory double-sided board |

Covers snap on with **round pegs** (plus **clips on the edge** on the single-cover design), so no glue is needed, and the strips have their own small pegs that hold them in place while you put the board together. See the [changelog](#102) for everything else in this release.

---

## Download

Open the **Releases** page and grab the file for your device:

| Device | File |
| --- | --- |
| Windows (installer) | `Tape-Board-Setup-<version>-x64.exe` |
| Windows (portable, no install) | `Tape-Board-Portable-<version>-x64.exe` |
| Android | `Tape-Board.apk` |

**Windows:** the app is not code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

**Android:** when you open the APK, allow "install unknown apps" for your browser or file manager.

---

## How it works

1. Lay out parts and copper-tape runs on a grid-snapped board — by hand, from a schematic you draw, or automatically from a text list.
2. Check the design and preview the plate in 3D.
3. Export an **STL** file.
4. Print the plate. The STL has raised lines where the tape goes (or grooves, if you prefer), through-holes for pins, and any engraved text. With one of the cover designs you get a cover too (see [New in 1.0.2](#new-in-102-cover-designs)): print the pieces, tape them, then snap the cover on.
5. Press copper tape onto the lines and solder the parts in.

---

## Features

**Board styles**

- **Raised** lines or **Lowered** grooves for the tape, printed as one plate.
- **Raised + cover piece**: a base plus a cover that leaves the copper recessed below the surface.
- **Double-sided (two pieces)**: tape on both faces, each piece the other's cover.
- **Double-sided (strips)**: tape on both faces that can cross, with each run printed as its own strip between two covers.
- **Double-sided (inlay strips)**: one board with channels on both faces; the taped strips press in from outside, and tape can cross.
- **Edge wraps** on all three double-sided designs: tape that goes from one face round the board edge to the other, in a groove with rounded corners.
- **Split for printing**: seams with dovetail tabs (or straight edges) so a big board prints in pieces, placed automatically for your printer.
- Covers snap on with round pegs (and edge clips on the single cover), no glue. Part names and your own text are engraved into the cover.

**Drawing the board**

- Place parts and draw tape runs on a grid, with undo and redo throughout.
- Confirm mode lets every change wait for approval so you can nudge it into position first — drag the whole piece, or drag a corner dot to reshape a tape run.
- Extend carries a tape run on from where it ended, keeping it as one piece with mitered corners.
- Rotate and flip parts. Tape that ends on a pad follows the part when you move it.
- Pin 1 of every multi-pin part gets a square pad so chips line up, and the square grows to match the tape running onto it.
- Grid presets from 5.08 mm down to 0.1 mm, or any custom size.
- Tape widths with 90°-only or 45° runs.

**Schematic editor**

- Draw the circuit with proper symbols, wire the pins, and let the app build the board from it.
- Give parts values (10k, 100nF, 1N4148) and pick the exact footprint for each one.
- Built-in parts list you can copy into a shopping list.
- A check before building flags name clashes, ground wired to power, unwired parts, open pins and missing values.
- **Generate PCB** builds a fresh board; **Update PCB** keeps your existing layout and only adds, removes and re-links what changed.

**Auto-generate**

- Describe the circuit as a short text list and the app places the parts and routes the tape.
- Tries up to 40 arrangements and keeps the one with the least tape on the smallest board.
- Adds jumper wires automatically where tape would have to cross.

**Checking and previewing**

- Unrouted connections show as dashed yellow lines, like a ratsnest, and disappear as you lay tape.
- **Check design** finds short circuits, copper too close together, tape that is too thin or stops short of a pad, overlapping parts, copper off the board or in a cutout, and holes cutting into copper. Tap an item to zoom to it.
- **3D preview** shows exactly what the STL will be.
- **Tape cut list** gives every run's length, width and number of bends, plus jumper wire lengths, so you can cut tape before you start.

**Finishing**

- Engraved text, plus automatic part names and LED + marks that find their own clear spot.
- Custom board outlines and cutouts, or a plain rectangle with a corner radius.
- Per-part hole and pad sizes.
- Import KiCad footprints (`.kicad_mod` and the older `.mod`).

---

## Quick start

1. Choose a part such as **Resistor** from the Parts list, then tap or click the board to place it. Parts that come in several sizes ask which one you need. Press **Confirm** (or Enter) to keep it.
2. Pick the **Tape** tool. Click where the tape starts, then where it ends. **Confirm** keeps that piece. **Extend** keeps it and carries on from where it ended. **Esc** ends the run.
3. Press **Check design** to catch mistakes.
4. Press **Export STL** and print the file.

---

## Tools

| Tool | Shortcut | What it does |
| --- | --- | --- |
| Tape | T | Draw copper tape runs |
| Part | P | Place the selected part |
| Move | V | Drag a part, a tape run or a hole |
| Select | S | Pick a part to rename it or give it its own hole and pad size |
| Rotate | — | Click a part to turn it 90° around its first pin |
| Hole | H | Add a mounting screw hole |
| Text | L | Engrave a label into the plate |
| Outline | O | Draw a custom board shape or a cutout |
| Erase | X | Remove anything on the board |

**R** rotates the part under the cursor or the one being placed. Undo and redo are **Ctrl+Z** and **Ctrl+Y**. Scroll to zoom, hold the middle mouse button to pan, and use **Fit** to reset the view. On a phone, pinch to zoom.

### Which side do parts go on?

Footprints are drawn as seen from the tape side. If you push a part's legs in from the plain side and solder on the tape side, chips, modules and connectors come out mirrored — press **⇋ Flip** (or F) for those. Flipped parts show a dashed outline and a ⇋ after their name. Two-leg parts such as resistors don't need it.

---

## Schematic editor

Click **⚡ Draw schematic** in the Auto-generate section. A full-screen drawing area opens.

| Tool | What it does |
| --- | --- |
| Place | Pick a part from the list, tap the grid to put it down. Names like R1 and D1 are assigned for you. |
| Wire | Tap one pin, then another, to join them. |
| Edit | Tap a part to select it, then set its **Value**, **Footprint**, **Rotate**, **Flip** or **Delete**. Drag to move, drag empty space to pan. |
| Delete | Tap a part (its wires go too) or a single wire. |

Every **Ground** symbol is joined to every other, and the same goes for **Power**, so you can drop them wherever you need instead of drawing long wires.

Available symbols: resistor, capacitor (plain and electrolytic), inductor, LED, diode, battery, switch, push button, buzzer, potentiometer, NPN and PNP transistors, N-MOSFET, ground and power, jumper wire, 2 to 8-pin connectors, DIP chips, ESP32, rotary encoder, TP4056 module, and a single pad or test point. Imported KiCad parts appear at the end.

Your drawing is kept on the device, so it is still there next time.

---

## Auto-generate

Describe the circuit as a text list of two kinds of line, then press **Generate layout**.

**Part lines** — a name you choose, a space, then a type:

```
J1 h2
R1 res
D1 led
```

**Connection lines** — a label, a colon, then the pins that join together:

```
VCC: J1.1 R1.1
N1:  R1.2 D1.1
GND: D1.2 J1.2
```

That's a battery, a resistor and an LED in a loop. Lines starting with `#` are notes and are ignored.

Each pin may appear on only one connection line; to join more things to the same point, add them to that line. Pins you leave out stay unconnected, and tape keeps clear of them.

### Part types

| Type | What it is | Pins |
| --- | --- | --- |
| `pad` | A single solder pad or wire point | 1 |
| `res` | Two legs 10.16 mm apart — resistor, diode | 2 |
| `led` | LED, 2.54 mm legs (pin 1 is +, pin 2 is −) | 2 |
| `leg254` `leg508` `leg762` | Two legs 2.54, 5.08 or 7.62 mm apart, such as capacitors | 2 |
| `smd1206` `smd0805` | Surface-mount resistor or capacitor pads, no holes (1206 is easy, 0805 is fiddly; see [SMD parts](#smd-parts-what-size-works)) | 2 |
| `sot23` `soic8` | Surface-mount transistor and 8-pin chip (**too small to tape reliably**; see [SMD parts](#smd-parts-what-size-works)) | 3 or 8 |
| `h2` `h3` `h4` `h6` `h8` | A single row of 2.54 mm pins — battery connectors, switches, buttons, sensors | 2–8 |
| `dip8` `dip14` `dip16` | DIP chips, rows 7.62 mm apart | 8, 14 or 16 |
| `jmp508` … `jmp2540` | Jumper wire, 5.08 to 25.4 mm (both ends count as joined) | 2 |
| `esp32` `enc` `tp4056` | ESP32 board, rotary encoder, TP4056 charger module | — |

Parts that don't match one of these can still be used: pick the type with the same pin count and spacing, use several `pad` parts, or import a KiCad footprint.

### SMD parts: what size works

A surface-mount part has no holes: its pads are just squares of copper tape that you solder the part onto, and the printer only makes the raised pad (or the slot) under each square. That is fine for big pads and gets hard quickly as they shrink, because both the plastic between pads and the strips of tape you cut have to be that small.

| Size | Examples | On a Tape Board |
| --- | --- | --- |
| About 2 mm pads and up | Kailh hot-swap sockets (`mxhs`), the flat 1N4148 diode (`dioflat`) | **Works well.** This is what SMD support is mainly for. |
| 1206 (about 1.6 × 1.8 mm pads, about 1 mm gap) | `smd1206` resistors and capacitors | **Easy** with 1 mm tape and a 0.4 mm nozzle. |
| 0805 (about 1.2 mm pads, smaller gap) | `smd0805` | **Possible but fiddly:** it prints, but the tape has to be cut and laid with care. |
| 0.95 to 1.27 mm pin spacing | `sot23` transistors, `soic8` chips, most fine-pitch KiCad footprints | **Too small to rely on.** The plastic between pads is one or two nozzle widths and the tape strips would be about 0.5 mm wide. You can try it with a lot of patience, but don't build a board around it: use the through-hole version of the part (TO-92, DIP-8) or a breakout board instead. |

The same goes for imported KiCad footprints, which are often surface-mount: check the pad size and spacing before you use one.

The **Load an example** menu has ready-made boards to read through.

---

## Print settings

| Setting | What it controls |
| --- | --- |
| Plate thickness | Thickness of the printed base |
| Traces | **Raised** lines for tape to sit on, **Lowered** grooves, **Double-sided (two pieces)** (two pieces that are each other's cover, with tape on both faces; tape cannot cross), **Double-sided (strips)** (tape on both faces and it can cross: each tape run is a printed strip held between a bottom cover and a top cover), **Double-sided (inlay strips)** (one board with channels on both faces that the taped strips press into from outside; tape can cross; in both, draw each side with the Top/Bottom switch while the other side shows as a ghost), or **Raised + cover piece** (a base with raised lines plus a cover that drops over the taped traces so they sit below the surface) |
| Cover recess / Cover clearance / Min cover strip | Cover designs (Raised + cover piece and both Double-sided modes): how far the copper sits below the cover top, the gap left around traces and pads so it fits, and the thinnest strip of cover allowed between openings (narrower strips are cut away so nothing is too thin to print) |
| Snap pegs / Snap clips on the edge | Hold the cover (or the other double-sided piece) on without glue. **Round pegs** printed on the base push into round holes through the cover and hold it by a snug fit (**Peg fit**; place them yourself with the **Peg** tool or let the app choose); clips on straight stretches of edge click over the cover (**Clip catch**, cover piece only). Placed automatically in clear spots |
| Pegs for the strips | Double-sided (strips) only: small ears on each strip with a hole that a peg rising from the strip's own cover goes through, so the strips stay put during assembly. Untick for plain strips |
| Pegs under the strips | Double-sided (inlay strips) only: small pegs on the back of each strip that push into holes in its channel. Untick for plain strips |
| Trace height | How far the lines rise or sink |
| Pin hole ⌀ | Size of the through-holes for component legs |
| Larger solder pads | Optional bigger pads, with their own diameter |
| Hole compensation | Added to every hole in the STL, because printers make holes slightly small. 0.2 mm suits most printers. |
| Text size | Size of engraved labels |
| Corner radius | Rounding on a rectangular board |
| Printer bed | Optional: the largest board your printer can print. Check design warns when the board or the strips file is bigger; it never blocks exporting |

**Export shape** controls the outline of the plate: the whole board, a rectangle around the design, or **Cut away unused** to save plastic. A custom outline always exports as drawn.

Very thin tape lines are hard to print. Use at least 0.8 mm for a 0.4 mm nozzle.

---

## Files

- **Export STL** — the printable plate (Raised and Lowered).
- **Export base STL / Export cover STL** — the two parts of **Raised + cover piece**.
- **Export top piece STL / Export bottom piece STL** — the two parts of **Double-sided (two pieces)**; the bottom piece is mirrored so it prints traces up.
- **Export board STL / Export strips STL** — the parts of **Double-sided (inlay strips)**; strips print copper side down.
- **Export bottom cover STL / Export middle plate STL / Export top cover STL / Export strips STL** — the parts of **Double-sided (strips)**; all strips are in one file, top strips on the left and bottom strips (turned over) on the right, so every strip prints copper side up.
- **Download SVG template (1:1)** — a full-size drawing to print on paper and check fit, or cut tape against.
- **Save design / Open design** — a `.json` file holding the board, its connections, imported footprints, your schematic drawing and your settings (Traces mode, Plate thickness, Trace height, cover, peg and hole settings, tape width, grid and the rest), so a design opens ready to export the same way. The printer bed size is kept in your browser instead, since it belongs to your printer.

---

## Building it

1. Print the plate. A small test board first is a good idea.
2. Press copper tape along the raised lines, running it onto each pad. Trim neatly.
3. Push component legs through the holes and solder them to the tape at each pad.

---

## Changelog

### 1.0.3

This release is about **big boards and clean files**, plus a fourth double-sided design. It came out of building a 243 × 115 mm double-sided keyboard board: large boards now export without crashing, the files are a fraction of the size, every exported part is a clean, closed mesh, SMD parts can go on the bottom face, a board too big for the printer can be split into pieces, and tape can wrap round the board edge from one side to the other.

**Added**

- **Easy mode** (by R. Heller). An **Easy mode** button in the top bar switches to a simpler layout for new users: only the Tape, Part, Move, Rotate and Erase tools, a **Start here** panel with **Draw schematic** and **Try an example (LED + resistor)**, the board size and thickness, and Check design, 3D preview and Export. A new empty board shows a starter card, and on a phone the side panels become two tabs under the board (**Parts & board** and **Check & export**). Every other setting keeps its value while hidden, **Full layout** brings everything back, and the app remembers which layout you use.
- **Light theme** (by R. Heller). The app now opens in light colours, including the board view, schematic editor and 3D preview. The ☾ / ☀ button at the top right switches to the original dark colours, remembered in this browser.
- **Edge wraps.** On any double-sided board, a top run and a bottom run that end at the same point on the board edge are joined by one piece of tape that goes round the edge. The board is cut back 0.5 mm in a groove as wide as the tape, so the copper sits just inside the edge, and the corners the tape folds over are rounded (up to 1 mm). In **Double-sided (strips)** and **(inlay strips)** both strips stop at the groove with a rounded outer corner, and the covers, middle plate or board are cut back to it. In **Double-sided (two pieces)** the lower piece is solid through the board where the tape goes round, rounded top and bottom, with the upper piece open over it. Tape snaps onto the right and bottom board edges while you draw, a small half-copper, half-blue tab marks each wrap, a wrap counts as a connection in Check design, and Check design flags a wrap that does not meet the edge square on or is too close to a corner. Fitting the board to the used area never moves an edge that has a wrap on it.
- **Split for printing** (by R. Heller). A board bigger than the printer is cut into pieces: **Auto-split to fit printer** places the fewest seams for the chosen printer, weaving between parts and crossing tape straight over, or add seams by hand. **Dovetail tabs** lock the pieces together (or **Straight edge** for a split keyboard), with **Joint gap** and **Seam clearance** settings. Every Export saves a zip of numbered pieces, including the strips, and Check design flags parts split across a seam and pieces still too big for the bed.
- **Settings are saved with the design.** Save design now stores the Traces mode, Plate thickness, Trace height, cover recess and clearance, pegs and clips, holes and pads, labels, tape width, grid, margin, corner radius, Export shape and design-check limits, and Open design puts them all back. Older design files still open and keep your current settings.
- **Finished size in the Design summary**: X × Y × Z in mm, matching what will be exported. X and Y follow the Export shape (or a drawn outline), and Z is the height of the assembled board for the chosen Traces mode, with a short breakdown (for example, covers 1.5 each + middle plate 1; strips 1.2).
- **Double-sided (inlay strips).** The strips design turned inside out: one board in the middle with a channel on each face for every tape run, and the taped strips press into the channels from outside, so the copper sits **Cover recess** below the board's faces. Top and bottom tape can cross, and there are only two files: **Export board STL** and **Export strips STL**. Strips print copper side down so the tape goes on their smooth face, and small pegs on their backs push into holes in the channel floors to hold them until the parts are soldered (**Pegs under the strips** turns them off). Needs a plate about 3 mm thick, which the mode sets for you; the design check flags a plate that is too thin and runs too close for a wall between their channels.

**Changed**

- **About half the triangles on every board.** A wall is now only split at heights where another wall meets it, instead of at every height used anywhere on the board. On the 243 × 115 mm keyboard board the files are 15 to 50% smaller again in every mode (the strips top cover from 414 to 249 thousand triangles), and still clean closed meshes.
- **Double-sided (strips) has a middle plate, and Trace height sets the strip thickness**, like Raised + cover. The board is now three printed pieces plus the strips: a bottom cover, a solid middle plate (**Plate thickness**) and a top cover, each cover being one strip (**Trace height**) plus **Cover recess** thick. Before, the strips were always Plate thickness minus Cover recess and the covers met in the middle, so a 1 mm plate with 1.2 mm strips was impossible; now it gives a 4 mm board. When all the tape is on one side, that side's cover is the only cover and the plate is the other face of the board, so it is just two pieces (2.5 mm with the same settings), like Raised + cover. Where top and bottom tape cross, the middle plate sits between the strips. Each strip's ear pegs now rise from its own cover, so you can drop the strips into both covers before putting the board together. New **Export middle plate STL** button (**Export plate STL** when the tape is all on one side; the cover buttons only appear for sides that have tape).
- **No maximum board size.** Width and Height were limited to 200 mm; now only the 15 mm minimum is kept. An optional **Printer bed** size (in the Board section, remembered in this browser) makes Check design warn when the board, or the strips file in strips mode, is bigger than your printer. It never stops you exporting.
- **Much smaller STL files on large boards.** Flat faces and walls are now joined into large pieces instead of being cut wherever any other feature lines up, and small holes, pads and text use fewer sides on their round parts (still well under 0.05 mm from a true circle). On a 243 × 115 mm keyboard test board in strips mode, the top cover went from 6.7 million triangles (318 MB) to 249 thousand (12 MB), the bottom cover from 1.75 million (83 MB) to 82 thousand (4.1 MB) and the strips from 1.1 million (55 MB) to 94 thousand (4.7 MB).

**Fixed**

- **Exporting a cover crashed the app on large double-sided boards** with **Min cover strip** on, and **Check design** crashed the same way with Snap pegs on. Each filled gap between two openings was built from a tiny piece every 0.2 mm, so long runs close together made millions of pieces. Each stretch is now one shape.
- **Exported STLs are now clean manifold meshes.** Points are snapped to one 0.001 mm grid before anything is built, faces are triangulated so that every corner along their edges is used, and a triangle with a repeated corner is dropped. Welded at 0.001 mm, every edge is shared by exactly two triangles, with no zero-area triangles or near-duplicate points; before, slicers had to repair small seams (T-junctions patched with zero-area triangles) and a few edges shared by three or four triangles where engraved letters touched at a single corner. Each export now checks itself the same way, logs the result, and shows a message if anything is wrong.
- **SMD pads counted as being on both faces** in the double-sided modes, so top tape passing near a bottom SMD pad (a hot-swap socket, say) was reported as a short and the pad blocked that face. An SMD part now sits on the top face, or on the bottom face when it is flipped (**F**); its pads only connect to tape on their own face.

### 1.0.2

The headline of this release is **cover designs**: three new ways to print a board so the copper tape sits below the surface, including two double-sided designs, one of them with tape that can cross. Covers snap on without glue.

**New cover designs**

- **Raised + cover piece.** A new Traces setting that exports two parts: a base with raised lines, so the tape is easy to press on and trim, and a cover with openings shaped like the traces and pads that drops over the taped base, so the copper sits below the surface like a lowered board. **Cover recess** sets how far below, **Cover clearance** sets the gap around the tape, and part names, the LED + and your own text are engraved into the cover. **Export base STL** and **Export cover STL** replace Export STL in this mode.
- **Min cover strip.** Where two openings would leave a strip of cover too thin to print (under 1 mm by default), the strip is cut away and the openings are joined. The base is not changed.
- **Double-sided (two pieces).** Tape on both sides of the board from two printed pieces that are each other's cover: each piece has raised lines for its own side and openings for the other side's tape. Flip the bottom piece onto the top piece and copper shows on both faces. Includes a **Top / Bottom** switch (or press **B**) with the other side shown as a faint ghost so you can line them up; the bottom side is shown turned over (mirrored), as it will really look, a **Swap side** tool, bottom tape drawn in blue, pads split in half when tape reaches them from both sides, a design check for top and bottom tape that overlap, the side of each run in the tape cut list, and **Export top piece STL** / **Export bottom piece STL**. The bottom piece is exported mirrored so it prints with its traces facing up.
- **Double-sided (strips, traces can cross).** Tape on both sides of the board, and top and bottom tape can cross. Each tape run is printed as its own flat strip, held between a bottom cover and a top cover; each cover has windows that show the copper set **Cover recess** below the surface and slots behind them with a lip that holds the strips in. Pads reached from both sides get a full pad on each strip, one above the other, so a leg through them is soldered on both faces. Each strip has one or two small ears beside the tape with a hole in each; a peg on the other cover comes up through it, so the strips cannot slide while the board is put together. The ears are placed automatically and shown on the board, and can be turned off with **Pegs for the strips**. The covers are held together by round pegs. Uses the same Top / Bottom drawing tools as the two-piece mode, plus design checks for runs on the same side too close for their strips and for strips with no room for an ear, the side of each run in the tape cut list, and **Export bottom cover STL**, **Export top cover STL** and **Export strips STL** (bottom strips exported turned over so every strip prints copper side up).

**Added**

- **Snap fit for the cover, no glue needed.**
  - **Round pegs**: solid 3.6 mm posts printed as part of the base (or the lower double-sided piece) that push into round holes through the cover, level with its top, and hold it by a snug fit. **Peg fit** sets the gap around each peg. Push them back out from the top to take the cover off.
  - **Snap clips on the edge**: springy clips cut into straight stretches of the base edge that click over the cover, with **Clip catch** setting how far they reach over.
  - Pegs and clips are placed automatically in clear spots, away from tape, text and holes, and Check design says if they do not fit.
- **Peg tool (G)** to place snap pegs yourself. Move and Erase work on them, they are saved with the design, and Check design warns if one is too close to tape, a hole or text.
- **Pinch to zoom and two-finger panning** on touch screens, in the board view and the 3D preview. One finger still uses the current tool, and starting a pinch never places or draws anything. The 3D preview can also be moved with right-drag or Shift-drag, and resets its view each time it opens.
- The 3D preview shows the base and cover (or the double-sided pieces and strips) either fitted together or laid out as printed, with a **Show apart / Show assembled** button.

**Changed**

- **Trace height** now goes up to 3 mm (was 1 mm).

**Fixed**

- The **Text tool** did nothing in the desktop app (and in embedded previews), because it asked for the words with a browser pop-up those don't support. It now opens its own text box.
- Text could be cut off with the **Fit to used area** and **Cut away unused** export shapes. Automatic part names and the LED + were not counted when sizing the board, Cut away unused ignored text when tracing the outline, and labels that moved after trimming could break the outline into pieces. All text now stays on the plate.
- The toolbar ran off the right edge of the window at 1500 px wide and narrower, hiding Redo and Clear. Keyboard hints now hide below 1640 px and the app name below 1440 px, so it fits down to about 1280 px.

### 1.0.1

**Added**

- **Schematic editor.** Draw the circuit with proper symbols, wire the pins, and build the board from it. Includes part values, a footprint picker, a parts list you can copy, undo and redo, rotate and flip, pinch-to-zoom, and a check that runs before building.
- **Update PCB** keeps your existing layout and only adds, removes and re-links what changed, instead of replacing the board.
- **Check design.** Finds short circuits, copper too close together, tape that is too thin or stops short of a pad, unrouted connections, overlapping parts, copper off the board or in a cutout, and holes cutting into copper. Tap an item to zoom to it. Comes with **Min spacing** and **Min tape width** settings.
- **3D preview** of exactly what the STL will be.
- **Tape cut list** with every run's connection, width, length and bends, plus jumper wire lengths. Copies to the clipboard.
- **Text tool (L)** engraves labels into the plate, with a **Text size** setting. **Engrave part names and LED +** adds them automatically and keeps them clear of tape and pads.
- **Outline tool (O)** draws a custom board shape or a cutout. **Corner radius** rounds a plain rectangle.
- **Flip (F)** mirrors parts whose legs go in from the plain side, so chips, modules and connectors line up. Flipped parts show a dashed outline and a ⇋ after their name.
- **Jumper wires**, both as a part you place and automatically wherever auto-generate needs tape to cross.
- **Redo**, alongside Undo.
- **Dashed connection lines** show which pins still need tape, like a ratsnest, and disappear as you lay it. Hovering a pad names its part, pin and connection, and the design summary counts what is left.
- **Rename parts** from the Select tool.
- **Hole compensation** adds a little to every hole in the STL, because printers make holes slightly small.
- **New part types:** `leg254`, `leg508` and `leg762` two-leg spacings, surface-mount pads `smd1206`, `smd0805`, `sot23` and `soic8`, and jumper wires from `jmp508` to `jmp2540`.
- Parts that come in several sizes are now listed once and ask which size you need.
- Pin 1 of every multi-pin part gets a square pad, which grows to match the tape running onto it.
- A proper app icon and logo.

**Fixed**

- Cancelling a tape run left a ghost of it on the board on phones.
- **Extend** started a new run each time, so corners met as two butted ends instead of a single mitered joint. An extended run is now one piece you can move and reshape as a whole.
- The confirm bar covered the board on phones. It is now a compact row of buttons, and the board is fitted into the space above it.
- The Android app drew underneath the status and navigation bars, hiding the clock and the bottom of the screen.
- The layout ran off the side of the screen on phones.
- Exports (STL, SVG and design files) failed silently in the Android app. They now open the share sheet.
- **Copy** on the tape cut list did nothing where the clipboard was refused.
- The Windows installer and the portable build were written to the same file name, so only one of them survived. They are now `Tape-Board-Setup-…` and `Tape-Board-Portable-…`.

### 1.0.0

First release. Board editor with tape, parts, holes and erase; grid snapping; auto-generate from a text list; KiCad footprint import; per-part hole and pad sizes; STL and SVG export; save and open designs.

---

## Credits

Tape Board was created by **R. Heller**.

If the app is useful to you, you can [buy me a coffee ☕](https://buymeacoffee.com/Rheller82).
