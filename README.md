# Step Sister — Open Hardware

The Step Sister is the pocket-sized sibling of the [Step Mother](https://github.com/AlexKokoschka/StepMother):
the same panel layout, the same firmware and the same sound, on a smaller board. It is a TR-style MIDI
drum sequencer (**StepBro**) and a 303-style synth (**Yummy Gummy**) in one, class-compliant over USB-C
(MIDI and 48 kHz audio, no drivers, powered by USB).

- **Firmware, manuals and the StepDaddy updater:** https://github.com/AlexKokoschka/StepDaddy
  (Step Sister support in StepDaddy is coming soon. Until then, Step Sisters ship with the firmware installed.)
- **Licence:** CERN-OHL-S-2.0 (see `LICENSE`). If you distribute or sell something based on this
  design, share your modified design files under the same licence.

---

## What is in here

```
pcb/
   StepSister_Project_2026-11-27.epro        EasyEDA Pro project (schematic + PCB) -> open this to modify the board
   StepSister_Schematic_2026-11-27.pdf       schematic, for reading
   StepSister_Gerber_2026-09-22.zip          Gerbers + drill files      \
   StepSister_BOM_2026-09-22.csv / .xlsx     bill of materials (LCSC)    > send these to JLCPCB
   StepSister_PickAndPlace_2026-09-22.csv / .xlsx   component positions /
   StepSister_PCB_3D.step                    3D model of the assembled board
enclosure/
   print/     STL + STEP of the two case parts (Shell, Tray)  -> send these to a print service
   source/    FreeCAD .FCStd                                  -> open this to modify the case
              (FitCheck_with_PCB also contains the board, for checking clearances)
```

---

## The board

| | |
|---|---|
| Size | 75 × 95 mm, 4 layers |
| Microcontroller | RP2040 + W25Q16JV 2 MB QSPI flash, 12 MHz crystal |
| Controls | 23 tactile switches (E-Switch TL3301AF160QG), one per key, with a 1N4148W diode each |
| Knob | Bourns PTV09A-4015F-B103, 10 kΩ linear |
| LEDs | 20 red 0402 LEDs driven by an IS31FL3731 (I²C, address 0x74) |
| USB | USB-C (TYPE-C-31-M-12), MIDI + audio, bus powered |
| Power | AMS1117-3.3 regulator |

There are no BOOTSEL or RUN buttons and no SWD header. To open the RPI-RP2 drive for a firmware update,
hold Shift + Clear (Glide + Function in Yummy Gummy) while plugging in USB. A blank board opens
RPI-RP2 by itself.

### Ordering the PCB (JLCPCB)

1. Upload `StepSister_Gerber_2026-09-22.zip`. 4 layers, 75 × 95 mm.
2. Turn on **PCB Assembly**, **Standard PCBA**, **top side**. Economic PCBA is not offered for
   4-layer boards with a through-hole part.
3. Upload the BOM and Pick & Place files. Every part, including the through-hole knob, is placed and
   soldered by JLCPCB: there is nothing to hand-solder.
4. Check the part placement preview, especially the rotation of the RP2040, the LED driver and the
   USB-C connector.

Then install the firmware with StepDaddy, once it supports the Step Sister.

---

## The enclosure

A two-part SLA resin case: a shell (top face and walls, with the key and knob openings) and a
flat tray underneath. Outside size about 82 × 102 mm.

* **Process:** black SLA resin.
* **STL** is accepted by every print service. **STEP** is the same geometry as exact surfaces and
  opens in any CAD package. The **.FCStd** files are the FreeCAD source.
* **Screws:** 4 × M2.6 × 6 mm, two on each long side. They go in sideways through
  2.9 mm clearance holes in the shell walls and cut their own thread in 2.0 mm pilot holes in
  the tray's side walls.

---

## Licence

Hardware design (PCB and enclosure): **CERN-OHL-S-2.0**. Firmware: GPL-3.0, in the StepDaddy repository.
Copyright Alex Kokoschka.
