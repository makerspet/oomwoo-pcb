# OOMWOO cable tester

A test board for wire-to-board and breakout cables: plug the cable's two ends in, and it reports open, shorted, swapped and intermittent wires. No more beeping out each lead with a meter. Rev 1, 2026-12-09; tooling, not part of the robot.

It covers the connectors OOMWOO's cables use and the cables sold in the makerspet.com store (LiDAR breakout and board cables, N20 encoder cables).

## How it works

- Every connector exists twice: an **A** row and a **B** row. Pin k of every A connector is one net, **Ak**; pin k of every B connector is **Bk** (k = 1-12). Plug one end of the cable into the A connector of its type and the other end into the B connector of its type. The types can differ, so mixed cables (JST GH to Dupont, PicoBlade to Dupont) work too.
- Only one cable at a time: the connectors of each row are in parallel.
- U8001 (CH32L103C8T6) drives one of the 24 channels high at a time and reads the other 23 with their internal pull-downs. That gives the full pin map of the cable, both ends, including shorts between wires of the same end.
- **TEACH:** hold SW8001 for 2 s with a known-good cable plugged in, and the tester stores its pin map in flash. Later cables are compared with it, so any pinout works, including breakout cables whose order isn't 1-1 or 1-N. With nothing taught, it accepts a straight (pin 1 to pin 1) or a reversed (pin 1 to pin N) cable.
- **Results:** PASS (green) or FAIL (red) plus a beep. CH1-12 LEDs: on = that wire is good, blinking = that wire is open, shorted or in the wrong place. TEACH LED: a taught cable is stored.
- **Intermittent wires:** it keeps scanning (hundreds of times a second) while the cable is plugged in, and latches a fault seen even once. Wiggle the cable and bend it at the crimps.
- **USB-C (J8026):** 5 V power from a charger or a PC, and a USB serial log with the pin map of each cable tested.

What it doesn't catch: a high-resistance crimp that still conducts (it checks continuity, not ohms), and a wire that only breaks under load current.

## Connectors (each fitted twice, A and B)

| A | B | Part | LCSC | Cables |
| --- | --- | --- | --- | --- |
| J8001 | J8013 | JST SH 1.0 2P vertical (ZX-SH1.0-2PLT) | C7430451 | OOMWOO wake-up sensor |
| J8002 | J8014 | JST SH 1.0 3P vertical (ZX-SH1.0-3PLT) | C7430452 | OOMWOO Hall sensors |
| J8003 | J8015 | JST SH 1.0 4P vertical (ZX-SH1.0-4PLT) | C7430453 | OOMWOO cliff and rear IR |
| J8004 | J8016 | JST SH 1.0 7P right angle (ZX-SH1.0-7PWT) | C7430449 | OOMWOO side sensor |
| J8005 | J8017 | JST GH 1.25 4P | C3029379 | LDROBOT LD14P cables |
| J8006 | J8018 | PicoBlade 1.25 4P vertical, through hole (CJT A1251WV-4P) | C2973942 | YDLIDAR X2/X3 breakout |
| J8007 | J8019 | JST ZH 1.5 2P right angle | C19272405 | OOMWOO brush motors |
| J8008 | J8020 | JST ZH 1.5 6P right angle | C19272409 | N20 encoder motor cables |
| J8009 | J8021 | JST ZH 1.5 7P right angle | C19272410 | OOMWOO drive wheels |
| J8010 | J8022 | JST PH 2.0 4P | C3029442 | 3irobotix Delta-2 breakout, OOMWOO charging contacts |
| J8011 | J8023 | Micro-Fit 3.0 compatible 1x4 vertical (CJT C3030WV-4P) | C239441 | OOMWOO fan and battery adapter cables |
| J8012 | J8024 | 0.1" 1x12 pin header (PZ254V-11-12P) | C2840012 | Dupont female leads: plug lead k onto pin k |

Adding a connector type later is one more pair of footprints on the Ak/Bk nets, up to 12 pins.

## Circuit

- U8001 CH32L103C8T6 (the companion MCU of the OOMWOO main board). A1-A12: PA0-PA10, PA15; B1-B12: PB0, PB1, PB3-PB12. Each channel has a 1k series resistor (R8001-R8024) for ESD and against a cable plugged into something powered.
- USB: PA11 (D-) / PA12 (D+) straight to J8026; R8040/R8041 (4.7k) are the USB-C Rd, so a USB-C charger or PC turns VBUS on. X8001 (8 MHz, C8009/C8010 18 pF) clocks USB full speed.
- 3.3 V: U8002 HT7533-1 from VBUS (100 mA; the board draws ~40 mA with every LED on).
- LEDs: two 74HC595 (U8003, U8004, chained, on PC13 SER / PC14 SCK / PC15 RCK, the MCU's weak pins) drive the 15 LEDs through 1k each.
- Beeper: BZ8001, a 5 V passive buzzer from VBUS, switched by Q8001 (AO3400) from PB2 (PWM ~2 kHz), D8001 across it. R8042 (100k) keeps it off in reset and also holds BOOT1 low.
- SW8001 TEACH on PB13 (internal pull-up).
- J8025, 0.1" 1x6: 1 BOOT0, 2 3.3 V, 3 SWDIO, 4 SWCLK, 5 NRST, 6 GND. A WCH-LinkE flashes and debugs it on 2-6; a jumper on 1-2 at power-up starts the built-in USB bootloader. R8043 (10k) holds BOOT0 low.
- H8001-H8004: M3 holes, pads to GND, not in the BOM.
- PB14, PB15 spare.

Reference designators are in the 8000s (main board 1-999, dock 1000s ... wake-up sensor 7000s).

## Layout notes

- Board edge: the right-angle connectors (SH 7P, ZH, and the GH and PH wafers) face out of the edges; the vertical ones (SH 2-4P, PicoBlade, Micro-Fit, the pin header) sit inside. Put each A connector opposite its B twin and silkscreen the type and pin 1 next to every connector.
- Put the CH1-12 LEDs in a row, labelled 1-12, near the connectors; PASS, FAIL and TEACH apart from them.
- Keep the A and B rows apart so a short cable's ends reach without strain.

## Open items

- Firmware (scan, TEACH, LEDs, USB log), in [oomwoo-firmware](https://github.com/makerspet/oomwoo-firmware).
- No ESD part on the USB data lines; add a USBLC6-2SC6 if the board gets plugged in and out a lot.
