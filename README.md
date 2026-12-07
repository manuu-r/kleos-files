# Kleos: three devices, from one sentence each

Each of these devices began as one sentence typed into Kleos. An AI design team (product designer,
mechanical engineer, electronics engineer) generated everything in this repo live: the enclosure CAD,
the KiCad schematic, a placed and fully routed PCB, and the fabrication outputs.

These are the exact fab packages of the versions that went through review and ordering in the
recorded run. All three pass KiCad's checks with **0 ERC errors, 0 DRC errors, 0 unconnected nets
and schematic/board parity**.

| | Device | Shape | Enclosure (mm) | Board | Parts placed |
|---|---|---|---|---|---|
| 01 | [Fridge door alarm](#01--fridge-door-alarm) | bar | 104 × 46 × 14 | 99.6 × 41.6 mm, 2 layers | 18 |
| 02 | [Bedside pill reminder](#02--bedside-pill-reminder) | hexagon | 154 × 134 × 38 | 139.8 × 120.6 mm, 2 layers | 42 |
| 03 | [Brake-sensing rear bike light](#03--brake-sensing-rear-bike-light) | capsule | 38 × 100 × 16 | 30.3 × 90.4 mm, 2 layers | 41 |

![The Kleos studio with the fridge door alarm open](screenshots/studio.jpg)

---

## 01 · Fridge door alarm

> *"A thin bar that sticks on the fridge door frame and beeps if the door is left open for more than
> a minute. A magnet on the door tells it whether the door is shut, and a small LED blinks while it is
> counting. Runs a year on a coin cell."*

| Assembled | Exploded |
|---|---|
| ![Fridge door alarm, assembled](screenshots/fridge-door-alarm-assembled.jpg) | ![Fridge door alarm, exploded](screenshots/fridge-door-alarm-exploded.jpg) |
| **Board, 3D** | **Board, copper** |
| ![Fridge door alarm board in 3D](screenshots/fridge-door-alarm-board-3d.jpg) | ![Fridge door alarm board copper layers](screenshots/fridge-door-alarm-board-copper.jpg) |

**Key parts:** STM32G031K8T6 MCU · TPS63900 buck-boost (3.3 V from the coin cell) · MK17 reed switch ·
AST1109 buzzer · green LED · CR2032 holder (BS-07-A1BJ001)

**Files:**
[KiCad PCB](fridge-door-alarm/board/kleos.kicad_pcb) ·
[KiCad schematic](fridge-door-alarm/board/kleos.kicad_sch) ·
[Gerbers + drill](fridge-door-alarm/board/gerbers) ·
[BOM](fridge-door-alarm/board/bom.csv) ·
[Pick and place](fridge-door-alarm/board/cpl.csv) ·
[Board STEP](fridge-door-alarm/board/board.step) ·
[Board spec](fridge-door-alarm/board/board-spec.json)
<br>Enclosure: base [STL](fridge-door-alarm/enclosure/base.stl) / [STEP](fridge-door-alarm/enclosure/base.step) ·
lid [STL](fridge-door-alarm/enclosure/lid.stl) / [STEP](fridge-door-alarm/enclosure/lid.step)

---

## 02 · Bedside pill reminder

> *"A hexagonal bedside pill reminder: a ring of soft LEDs around the top glows and a buzzer beeps at
> my morning and evening dose times, and I tap one big button on top to say I took it. A small screen
> shows when the next dose is due. Runs for months on two AA batteries."*

| Assembled | Exploded |
|---|---|
| ![Pill reminder, assembled](screenshots/pill-reminder-assembled.jpg) | ![Pill reminder, exploded](screenshots/pill-reminder-exploded.jpg) |
| **Board, 3D** | **Board, copper** |
| ![Pill reminder board in 3D](screenshots/pill-reminder-board-3d.jpg) | ![Pill reminder board copper layers](screenshots/pill-reminder-board-copper.jpg) |

**Key parts:** STM32G031K8T6 MCU · 2 × TLC59108 LED drivers for the ring · TPS61099 boost from 2 × AA ·
1.3" OLED header · PTS645 button · buzzer

**Files:**
[KiCad PCB](pill-reminder/board/kleos.kicad_pcb) ·
[KiCad schematic](pill-reminder/board/kleos.kicad_sch) ·
[Gerbers + drill](pill-reminder/board/gerbers) ·
[BOM](pill-reminder/board/bom.csv) ·
[Pick and place](pill-reminder/board/cpl.csv) ·
[Board STEP](pill-reminder/board/board.step) ·
[Board spec](pill-reminder/board/board-spec.json)
<br>Enclosure: base [STL](pill-reminder/enclosure/base.stl) / [STEP](pill-reminder/enclosure/base.step) ·
lid [STL](pill-reminder/enclosure/lid.stl) / [STEP](pill-reminder/enclosure/lid.step) ·
button cap [STL](pill-reminder/enclosure/cap_button.stl) / [STEP](pill-reminder/enclosure/cap_button.step)

---

## 03 · Brake-sensing rear bike light

> *"A slim capsule-shaped rear bike light that clips to the seat post: very bright red LEDs, a motion
> sensor that makes it flash brighter when I brake, and it turns off by itself when the bike stops
> moving. Charges over USB-C and is splash-proof."*

| Assembled | Exploded |
|---|---|
| ![Bike light, assembled](screenshots/bike-light-assembled.jpg) | ![Bike light, exploded](screenshots/bike-light-exploded.jpg) |
| **Board, 3D** | **Board, copper** |
| ![Bike light board in 3D](screenshots/bike-light-board-3d.jpg) | ![Bike light board copper layers](screenshots/bike-light-board-copper.jpg) |

**Key parts:** STM32G031K8T6 MCU · LIS2DW12 accelerometer for brake detection · MCP73831 Li-Po charger ·
MCP1700 3.3 V regulator · USB-C (GCT USB4105) · 4 red LEDs on a MOSFET switch (AO3400A) · PTS645 button

**Files:**
[KiCad PCB](bike-light/board/kleos.kicad_pcb) ·
[KiCad schematic](bike-light/board/kleos.kicad_sch) ·
[Gerbers + drill](bike-light/board/gerbers) ·
[BOM](bike-light/board/bom.csv) ·
[Pick and place](bike-light/board/cpl.csv) ·
[Board STEP](bike-light/board/board.step) ·
[Board spec](bike-light/board/board-spec.json)
<br>Enclosure: base [STL](bike-light/enclosure/base.stl) / [STEP](bike-light/enclosure/base.step) ·
lid [STL](bike-light/enclosure/lid.stl) / [STEP](bike-light/enclosure/lid.step) ·
button cap [STL](bike-light/enclosure/cap_button.stl) / [STEP](bike-light/enclosure/cap_button.step)

---

## What's in each folder

```
<device>/
  board/
    kleos.kicad_pcb, kleos.kicad_sch   KiCad project (KiCad 10)
    gerbers/                           copper, mask, paste, silkscreen, edge cuts, drill + job file
    board.step                         the populated board in 3D
    bom.csv, cpl.csv                   bill of materials and pick-and-place
    board-spec.json                    2-layer 1.6 mm FR-4, 1 oz copper, HASL lead-free, stackup
  enclosure/
    *.step, *.stl                      enclosure parts (GitHub shows .stl files in a 3D viewer)
```

## Built with

[KiCad](https://www.kicad.org/) for the schematic, board, checks and fab outputs ·
[Freerouting](https://github.com/freerouting/freerouting) for routing ·
[build123d](https://github.com/gumyr/build123d) for the enclosure CAD
