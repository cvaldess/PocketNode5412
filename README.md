# PocketNode5412

Pocket [Meshtastic](https://meshtastic.org/) node designed at chip level, with no radio, GNSS or
Bluetooth modules: Nordic **nRF54LM20B** MCU, Semtech **LR2021** LoRa transceiver for 868/915 MHz and
**2.4 GHz**, **AT6558R** GNSS receiver with an on-board patch antenna, and Nordic **nPM1300** PMIC for a
single-cell LiPo battery. Everything fits on a 34 × 70 mm, 4-layer board.

| Component side (F) | Display side (B) |
|--------------------|------------------|
| ![3D view, component side](images/pcb-front-3d.jpg) | ![3D view, display side](images/pcb-back-3d.jpg) |

**What's inside, chip by chip** (5 min video): [English](https://youtu.be/Do5pKzQEhnw) ·
[Español](https://youtu.be/B6R79LNdtas). It was recorded with the first version of the board, which had an
LR2012 and no 2.4 GHz band; the rest is the same. That version is still in the history of this
repository, at commit [6d55472](https://github.com/cvaldess/PocketNode5412/tree/6d55472).

> **Status:** first revision, **not yet manufactured or tested**. The schematic and the layout are
> complete (ERC clean, no unrouted nets), but nothing has been measured on real hardware and there
> is no firmware for this board yet. Read [Before you build one](#before-you-build-one) first.

It is the module-free successor of [LM20MeshNode](https://github.com/cvaldess/LM20MeshNodeV2), which
uses the same power supply and user interface with ready-made radio modules.

## Features

- **MCU:** nRF54LM20B (QFN52) with Bluetooth LE and a chip antenna (Walsin RFANT3216120A5T), USB-C,
  10-pin 1.27 mm Cortex Debug (SWD) header (J201) and debug UART test pads. The B variant includes
  the Axon NPU, intended for keyword spotting and motion classification.
- **LoRa:** LR2021 with two bands, each with its own U.FL antenna connector: 868/915 MHz, up to
  +22 dBm (J301, marked `LORA`), and 2.4 GHz, up to +12 dBm (J302, marked `2.4G`). It uses one band at
  a time. The RF section follows Semtech's e776v01a and e788v01a evaluation modules: no RF switch,
  32 MHz crystal with NTC compensation instead of a TCXO.
- **GNSS:** AT6558R (GPS + BeiDou) with a 25 × 25 mm patch antenna on the board, LNA (AT2659S), SAW
  filter and TCXO. Its supply is switched by firmware; the backup domain stays on 3.3 V to keep the
  RTC and ephemeris data.
- **NFC:** tag antenna connector (J202) for a Molex 1462362102 flexible antenna.
- **Power:** nPM1300 with USB-C input and ESD protection, 1S LiPo charger (JST PH 2.0, J102),
  on-board 10 kΩ NTC, 3.3 V main rail (BUCK2), power button, charge and error LEDs, and a battery
  voltage divider to an ADC input.
- **User interface:** 0.91" 128×32 OLED (SSD1306), three side buttons (UP, OK, DOWN), power button,
  magnetic buzzer and a side-view status LED.
- **Sensors:** SHT41 temperature/humidity sensor, QMA6100P accelerometer and SPH0641LU4H-1 PDM
  microphone. The microphone is unpowered until firmware turns on its supply.
- **Expansion:** 4-pin 1 mm I²C connector (J501, Qwiic pinout: GND, 3.3 V, SDA, SCL).
- **Board:** 4 layers, 34 × 70 mm, 1.0 mm, three M2 mounting holes. All SMD parts are on one side;
  the OLED and the GNSS patch are on the other.

## nRF54LM20B pin map

| Function | Pin | Notes |
|----------|-----|-------|
| LoRa SPI: SCK, MOSI, MISO, NSS | P1.18, P1.16, P1.15, P1.19 | |
| LoRa BUSY, IRQ, NRESET | P1.24, P0.09, P2.03 | IRQ comes from **DIO8** of the LR2021 |
| I²C: SDA, SCL | P0.03, P0.04 | 4.7 kΩ pull-ups |
| GNSS UART: MCU TX, MCU RX | P1.29, P1.03 | 10 kΩ series resistors |
| GNSS PPS, reset | P1.04, P2.04 | |
| GNSS power enable | P1.05 | To nPM1300 GPIO0 |
| PMIC interrupt | P1.06 | From nPM1300 GPIO1 |
| Battery voltage (divider 2 × 1 MΩ) | P1.30 (AIN2) | |
| Buttons UP, OK, DOWN | P0.06, P0.07, P0.08 | Active low, use the internal pull-ups |
| Buzzer (PWM) | P1.09 | |
| Status LED | P2.05 | |
| Microphone PDM: CLK, DIN | P1.07, P1.08 | |
| Accelerometer INT1, INT2 | P1.31, P1.00 | |
| NFC1, NFC2 | P1.01, P1.02 | |
| Debug UART: TX, RX | P2.02, P2.00 | Test pads TP201, TP202 (GND on TP203) |

P2.01 is free. P2 has no pin interrupts, so P2.03 and P2.04 are used only as outputs.

I²C devices: nPM1300 `0x6B`, SHT41 `0x44`, OLED `0x3C`, QMA6100P `0x12`.

## Firmware

There is no Meshtastic variant for this board yet. The closest starting point is the variant for the
first LM20MeshNode, under review in
[meshtastic/firmware#12354](https://github.com/meshtastic/firmware/pull/12354). What a variant for
this board has to take into account:

- **LoRa:** Meshtastic already has a driver for the LR20xx family. Define `LR2021_IRQ_DIO_NUM 8` and
  do not define `LR2021_DIO3_TCXO_VOLTAGE` (the board has a crystal, not a TCXO). The region setting
  chooses the band: `LORA_24` is the 2.4 GHz one, and Meshtastic limits it to 10 dBm.
- **PMIC:** the nPM1300 starts with the **battery charger, the GNSS rail (BUCK1) and the microphone
  supply (LDSW1) off**. Firmware sets them up over I²C; BUCK1 must be set to 3.3 V.
- **GNSS:** the AT6558R sends NMEA by default. Meshtastic's probe for this chip family expects the
  names of the ATGM336H and ATGM332D modules, so the bare chip may have to be added.
- While the GNSS is off, keep its RX and reset lines low or in high impedance.
- **nRF54LM20B erratum 104:** several P1 pins are shorted for about 10 µs at power-up. Do not hold
  the chip in reset while it powers up.

## Before you build one

- **Check the battery polarity.** Pin 1 of J102 is positive and the board has **no reverse-polarity
  protection**. LiPo cables with the same connector are sold with both polarities.
- **The antennas are not tuned.** The matching parts for the Bluetooth antenna (L205, C213, C214) and
  the GNSS patch (R431, C431, C432) need to be adjusted with a VNA, on the board and in its case.
- **The 2.4 GHz LoRa network has not been measured either.** Its values are Semtech's, on a different
  board. C317 and L313 are empty footprints to adjust it, and D302 is one for an ESD diode.
- **LoRa at 2.4 GHz shares the band with Bluetooth.** How much they disturb each other on this board has
  not been measured.
- **3.3 V budget:** BUCK2 supplies 200 mA. With LoRa transmitting at +22 dBm, an estimated 60 mA are
  left for the Qwiic connector.
- **Assembly is demanding:** 58 parts in 0201, 47 in 0402 and two QFN packages with 0.4 mm pitch.
  There are no fiducials.
- **Use nylon screws** in H1 and H3, which are close to the RF sections.
- **Never transmit LoRa without the antenna of the band in use:** J301 for 868/915 MHz, J302 for
  2.4 GHz.

## Case

A 3D-printed case with a belt clip, room for a 51 × 35 × 6 mm LiPo battery, an SMA connector for the
868/915 MHz antenna and a seat for the NFC antenna. The 2.4 GHz antenna is an adhesive one that goes
inside, on the floor of the SMA compartment. The case is printed in PETG and closed with M2 screws and
brass inserts.

![The nine printed parts of the case on the print bed](images/case-print-bed.jpg)

- [case/covers-spacer.stl](case/covers-spacer.stl): front cover, back cover and battery spacer.
- [case/clip-buttons-plug.stl](case/clip-buttons-plug.stl): clip, four buttons and plug for the
  Qwiic port.
- **[Assembly tutorial](case/tutorial.md)**: parts list and 20 steps, plus one for the 2.4 GHz
  antenna.
- **Assembly video** (10 min): [English](https://youtu.be/BbEmEg66zdU) ·
  [Español](https://youtu.be/tNSQ1BRdLyc). It doesn't show the 2.4 GHz antenna.

The case has been printed and test-fitted with a 3D-printed mock-up of the board. The 2.4 GHz antenna
has only been placed in the 3D model.

## Manufacturing

Files for JLCPCB, in `fab/jlcpcb/`:

- [PocketNode5412-gerbers-JLCPCB.zip](fab/jlcpcb/PocketNode5412-gerbers-JLCPCB.zip): Gerber and drill
  files, ready to upload. The same files are in `fab/jlcpcb/gerber/`.
- [PocketNode5412-BOM-JLCPCB.csv](fab/jlcpcb/PocketNode5412-BOM-JLCPCB.csv): bill of materials with
  LCSC codes.

The placement file (CPL) for assembly is not published yet. Remember that this revision has not been
manufactured or tested. The board was designed for this process:

- 4 layers, 1.0 mm, JLCPCB stackup JLC04101H-3313, ENIG finish.
- Minimum track 0.12 mm; smallest via 0.45 mm with a 0.2 mm hole.
- KiCad's DRC reports four hole clearance errors, all inside the USB-C connector footprint (0.215 mm
  at the tightest point, 0.25 mm set in the board rules). They are known and accepted.

There are 157 parts to fit. The schematic carries the manufacturer part number of each one, and its
LCSC code except for two parts of the LoRa section: Y301 (NDK EXS00A-CS10665) and L307 (Murata
LQP03HQ24NH02D). C213, C214, C217, C218, C301, C317, C431, C432, D301, D302 and L313 are not fitted.

## Design files

- [KiCad 10](https://www.kicad.org/) project: `hardware/PocketNode5412.kicad_pro`. The root
  schematic has five sheets: power, MCU, LoRa, GNSS and interface. The design notes on the sheets
  are in Spanish.
- `hardware/libs/`: project symbols, footprints and 3D models.
- `hardware/PocketNode5412.step`: 3D model of the assembled board, to design your own case
  around it. The origin is the centre of the board.
- `fab/jlcpcb/`: Gerber and drill files and BOM.
- `case/`: STL files of the case and its [assembly tutorial](case/tutorial.md).
- `hardware/placement/PocketNode5412.rules.json`: placement rules for
  [kicad-placement-mcp](https://github.com/cvaldess/kicad-placement-mcp).
- 2D views of the layout: [component side](images/pcb-front-2d.jpg) and
  [display side](images/pcb-back-2d.jpg).

Some symbols and footprints come from [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py).
They are stored in the project files, so the project opens without that library, although KiCad may
warn that it is missing. The 3D models are in `hardware/libs/` or in KiCad's own libraries.

Datasheets are not included: get them from each manufacturer.

## Credits

- **Designed by:** solutions@cvaldess.com
- **Made with:** [Claude Code](https://claude.com/claude-code), [KiCad](https://www.kicad.org/),
  [Konnect-EDA](https://github.com/Orchis-ai-LLC/Konnect-EDA) and
  [kicad-placement-mcp](https://github.com/cvaldess/kicad-placement-mcp)
- **Reference designs:** Semtech e776v01a (LR2012) and e788v01a (LR2021), and Nordic's nRF54LM20B
  QFN52 reference layout

Meshtastic® is a registered trademark of Meshtastic LLC. This is an independent project, not
affiliated with or endorsed by Meshtastic.

## License

Copyright © 2026 CValdesS.

This source describes Open Hardware and is licensed under the CERN-OHL-S v2
([LICENSE](LICENSE)). You may redistribute and modify this source and make products using it
under the terms of the CERN-OHL-S v2. This source is distributed WITHOUT ANY EXPRESS OR IMPLIED
WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR
PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Symbols, footprints and 3D models from the KiCad libraries, and symbols and footprints from the
EasyEDA library, remain under their own terms.

Source location: https://github.com/cvaldess/PocketNode5412
