# 10-inch 1U rack case

A closed 1U case for a 10-inch rack. The 1.47" LCD sits in the middle of the front panel, and the Raspberry Pi 5, the Zigbee USB dongle and the RTC battery are all inside. The network port is an RJ45 keystone on the front, right of the screen, the way switches do it. Power (USB-C) is a panel-mount connector at the back, and the Zigbee dongle's own SMA connector comes straight through the rear wall for the antenna. None of the Pi's own ports are exposed.

This is the case I print and run in my rack; the files include the fit fixes from my first test print.

![Front](https://binarypanda.me/assets/images/haos_pi_lcd/case_front.png)
![Inside](https://binarypanda.me/assets/images/haos_pi_lcd/case_inside.png)
![Rear](https://binarypanda.me/assets/images/haos_pi_lcd/case_rear.png)

## Parts to print

| File | Size (mm) | Orientation | Notes |
|---|---|---|---|
| `stl/front_panel.stl` | 254 × 43.6 × 5 | face down | fits a 256 mm bed |
| `stl/body.stl` | 216 × 190 × 41 | upright, floor on the bed | no supports |
| `stl/lid.stl` | 216 × 190 × 4.5 | top face down | |
| `stl/lcd_retainer.stl` | 55 × 27 × 3.4 | flat, pins up | |
| `stl/test_front.stl` | 130 × 38 × 5 | face down | print first: LCD window and RJ45 keystone fit |
| `stl/test_rear_ports.stl` | 208 × 41 × 8.5 | upright | print first: USB-C panel mount and SMA hole |

Use **PETG or ASA**, not PLA: a Pi 5 warms a closed box enough to soften PLA. 0.2 mm layers, 4 walls, 20 % infill.

## Hardware

| Qty | Part | For |
|---|---|---|
| 10 | M3 heat-set inserts (4.0 mm hole) | 6 lid, 4 front panel |
| 6 | M3 × 8 countersunk screws | lid |
| 4 | M3 × 10 countersunk screws | front panel to body |
| 6 | M2.5 × 3 heat-set inserts (3.6 mm hole) | 4 Pi standoffs, 2 LCD retainer |
| 4 | M2.5 × 5 screws | Pi 5 |
| 2 | M2.5 × 4 screws | LCD retainer (no longer, or they push on the panel's front skin) |
| 4 | M6 cage nuts and screws | rack ears |
| 1 | RJ45 keystone coupler (black) + 30 cm patch cable | network |
| 1 | USB-C panel-mount extension, 30 cm, 5 A / PD rated | power (Pi 5 needs 5 V 5 A) |
| 1 | USB 2.0 extension, 15–20 cm | dongle, away from the Pi's USB 3 ports |
| 1 | Raspberry Pi 5 RTC battery | clock |
| 1 | Raspberry Pi 5 Active Cooler | cooling; its fan pulls air through the lid vents |
| — | 3 mm zip ties | LCD cable |

## Check before printing

These depend on the parts you buy. The two test prints check them in under an hour:

- **LCD:** the pocket is made for a module 3.6 mm thick (glass + board).
- **Keystone:** 14.9 × 16.3 mm opening, with the panel thinned to 2 mm around it.
- **USB-C panel mount:** 12.5 × 6.5 mm cut-out, two M3 holes 28 mm apart. These vary a lot between sellers.
- **SMA:** 6.6 mm hole, placed for a Sonoff ZBDongle-E (25.5 × 65 × 11.5 mm) lying flat, SMA centred on its height.
- **Inserts:** 4.0 mm (M3) and 3.6 mm (M2.5) holes.
- **Rack:** the body is 216 mm wide and must pass between the rails (about 222 mm on most 10-inch racks).

## Assembly

1. Press the inserts in: M3 into the body (6 lid bosses from the top, 4 front bosses from the front), M2.5 into the 4 Pi standoffs and the 2 holes beside the screen pocket on the back of the front panel. Those two sit 1.7 mm behind the front face, so press gently and stop when flush.
2. Mount the Pi 5 (with Active Cooler) on the standoffs, SD-card end towards the front, USB-C towards the left wall.
3. Put the RTC battery in its clip and plug it into the Pi's `BAT` connector.
4. Fit the USB-C panel mount in the rear wall and connect it to the Pi. Run the patch cable from the Pi's Ethernet port forward along the right side.
5. Take the antenna off the dongle, push its SMA connector through the rear wall from inside, and tighten the nut from outside; the dongle rests on the floor between the rails. Connect it to one of the Pi's USB 2.0 ports (black) with the extension and refit the antenna.
6. Put the LCD face down in the front panel's pocket, plug in its cable, and screw the retainer over it (its pins go into the module's holes).
7. Clip the keystone into the front panel, plug in the patch cable, route the LCD cable to the GPIO header along the floor anchors, and screw the front panel to the body.
8. Screw on the lid.

The SD card is inside the case: take the lid off to reach it. The case hangs from the rack ears; for the full 190 mm depth, a rear support or a 1U shelf takes the load off the front panel.

## Remixing

The `step/` folder has the four printed parts as STEP files for Fusion, FreeCAD, Onshape or any other CAD tool.

Licence: MIT, like the rest of this repository.
