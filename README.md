# VideoULA V01 — BBC Micro Video ULA Replacement
## 44-pin Xilinx XC9572XL CPLD Version

This repository contains the hardware design and firmware for the VideoULA V01, a drop-in replacement for the VC2069 Video ULA (IC6) in the Acorn BBC Micro Model B.

---

## Project Overview

The original BBC Micro Video ULA (IC6) is a custom ASIC that is no longer manufactured. Failed or missing ULAs result in a non-functional machine. This project provides a modern replacement using a CPLD and a small external SRAM for palette storage.

There are three hardware versions of this replacement, each in a separate repository:

| Version | CPLD | Macrocells | Tool | Repository |
|---|---|---|---|---|
| **V01** | Xilinx XC9572XL-10-VQ44 | 72 | ISE 14.7 | This repo |
| V02 | Xilinx XC9572XL-10-VQ64 | 72 | ISE 14.7 | [VideoULA_V02](https://github.com/kgl2001/VideoULA_V02) |
| V03 | Atmel ATF1504AS-10AU44 | 64 | Quartus 13.0 SP1 | [VideoULA_V03](https://github.com/kgl2001/VideoULA_V03) |

All three versions share the same 28-pin DIP footprint as the original ULA and are pin-compatible with the BBC Micro motherboard.

---

## V01 Hardware

- **CPLD**: Xilinx XC9572XL-10-VQ44 (72 macrocells, 3.3V core, 5V tolerant I/O)
- **SRAM**: ISSI IS62C256AL-45TLI (32K×8, 5V, TSOP-28, 45ns) — only locations 0-15 and bits 0-3 used
- **Oscillator**: 48MHz SMD oscillator (3225 package, 5V) — for 48MHz operating mode only
- **LDO**: XC6206P332MR (SOT-23, 3.3V) — powers CPLD core

### Hardware Revisions

| Revision | Status | Changes |
|---|---|---|
| Rev01 | Built and tested | Initial release |
| Rev02 | PCB designed, not yet built | Added 47Ω series resistor and 74LVC1G17 Schmitt trigger buffer on CLK_IN; CPLD pin assignments updated |
| Rev03 | PCB designed, not yet built | Added 74LV6T17 to buffer all clock outputs (8/4/2/1MHz, CRTC) for Master 128 compatibility |
| Rev04 | PCB designed, not yet built | Repositioned JTAG header |

Note: Only Rev01 has been built and tested. Rev02 onwards incorporate improvements identified during Rev01 testing. The latest revision supersedes the earlier ones, which are kept for the historical record. Rev01 has no buffer on the 16MHz clock input; Rev02 onwards do.

### CLK_IN Reliability Daughterboard (historical)

**This daughterboard is no longer needed and is kept in the repository for historical purposes only.** All boards after V01 Rev01 (including all V02 and V03 boards) have a built-in buffer on the 16MHz clock input. Even V01 Rev01, which has no buffer, has been reliable on the machine described below once its 74S00 (IC40) was replaced.

During testing of Rev01 on a Model B with the original 16MHz clock circuit, one machine would not boot reliably in 16MHz mode: the 8/4/2/1MHz clocks had spurious and missed edges. This was traced to a weak 74S00 (IC40) in the motherboard's 16MHz clock circuit, whose high output level had dropped. Buffers with Schmitt trigger inputs and a CMOS-level threshold (74LVC1G17, then an AHC part) did not cope with it, while a buffer with TTL-compatible input thresholds did. The original ULA also began to lock up with the same 74S00, until the 74S00 was replaced.

Before the true root cause (a faulty 74S00) was established, a small standalone buffer board was developed to work around this on Rev01. This daughterboard:

- Plugs into the BBC Micro motherboard in place of the VideoULA V01
- The VideoULA V01 then plugs into the daughterboard
- Intercepts the 16MHz clock signal from the BBC motherboard
- Passes it through a 47Ω series resistor and 74HCT14E Schmitt trigger buffer (TTL-compatible input thresholds) before it reaches the CPLD
- Passes all other signals through unchanged

It appeared to fix the problem at the time, but the 74S00 then weakened further. The buffer board wasn't retested at that point, but would probably have failed too. The V03 Rev02 board uses a 74AHCT1G32 as its clock buffer for the same reason ([V03 Rev02](https://github.com/kgl2001/VideoULA_V03/tree/main/KiCAD%20Files/Rev02)). The V01 Rev02 to Rev04 boards have not been built, and their clock buffers have not been tested with a weak 74S00.

The daughterboard design files are included in this repository.

---

## Firmware

The firmware is written in Verilog and built using Xilinx ISE 14.7.

### Operating Modes

Two firmware builds are required — one per operating mode. To switch modes, reprogram the CPLD with the appropriate `.jed` file. A solder bridge on the PCB selects whether the 48MHz oscillator or the BBC's 16MHz clock is connected to the CPLD clock input.

#### 48MHz Mode (recommended)
- Uses the onboard 48MHz oscillator as the master clock
- Generates all BBC clock outputs (8/4/2/1MHz, CRTC, 6MHz) internally
- Provides clean, phase-locked 6MHz output for the SAA5050 teletext chip (tD ≈ 20ns ✓)
- Works reliably on all machines from cold power-up, including those with noisy clock circuits
- Build: uncomment `` `define CLK_48MHZ `` in `VideoULA.v`

#### 16MHz Mode
- Uses the BBC motherboard's 16MHz clock as the master clock
- No onboard oscillator required
- Depends on the motherboard's 16MHz signal. A weak 74S00 (IC40) in the motherboard's 16MHz circuit can cause boot problems or lock-ups, which a replacement 74S00 resolves (see the CLK_IN section above)
- The CPLD generates a phase-locked 6MHz from the 16MHz clock (its pulses are slightly uneven, about 94, 94 and 62ns); the motherboard's own 6MHz can be used instead
- Build: uncomment `` `define CLK_16MHZ `` in `VideoULA.v`

#### CLK_AUTO (experimental)
- A third option, for the unified Rev02 to Rev04 boards, where the mode is read at power-up from the `SRAM_nWE` pin (JP2). One build covers both clocks
- Only tested on Rev01 hardware. It fits with no headroom (70 to 72 of 72 macrocells), and because the strap is read at power-up it may occasionally pick the wrong mode; power-cycle to recover
- The fixed 48MHz and 16MHz builds are smaller and have had more testing
- Build: uncomment `` `define CLK_AUTO `` (and comment out `CLK_48MHZ`) in `VideoULA.v`

### ISE Fitter Settings (critical)

| Setting | Value | Notes |
|---|---|---|
| Implementation Template | **Optimise Speed** | Density causes timing failures at temperature |
| Macrocell Power | **Std** | Low Power prevents BBC from booting |
| Output Slew Rate | Fast | |
| Default Powerup Value | Low | |
| Pterms | **14** (16MHz build only) | Default 25 causes silent fit failure in 16MHz build |

### Build Instructions

1. Open Xilinx ISE 14.7
2. Create a new project targeting `XC9572XL-10-VQ44`
3. Add `src/VideoULA.v` and `src/VideoULA.ucf` to the project
4. Select the operating mode by uncommenting the appropriate `define` in `VideoULA.v`
5. Set fitter options as above
6. Run `Implement Design` to generate the `.jed` file
7. Program the CPLD using iMPACT or a compatible JTAG programmer

---

## SRAM Wiring

The external SRAM stores the 16-entry colour palette (4 bits per entry):

| SRAM Pin | Connection |
|---|---|
| A0-A3 | CPLD SRAM_ADDR[0:3] |
| A4-A14 | GND (tie low) |
| D0-D3 | CPLD SRAM_DATA[0:3] (bidirectional) |
| D4-D7 | Leave unconnected |
| /WE | CPLD SRAM_nWE |
| /OE | GND (always output enabled) |
| /CS | GND (always selected) |

---

## 6MHz Clock for Mode 7 (Teletext)

The SAA5050 teletext chip requires a 6MHz clock with a specific phase relationship to the 1MHz system clock (tD = 6-60ns from 6MHz rising edge to 1MHz falling edge).

- **48MHz mode**: The CPLD generates a clean, phase-locked 6MHz output on the CLK_6M pin (tD ≈ 20ns ✓). This can be connected to the SAA5050 using a small replacement board for IC37 (Model B) or IC25 (Master) - see the [6MHz Interface Boards](https://github.com/kgl2001/VideoULA_V01/tree/main/KiCAD%20Files/6MHz%20Interface%20Boards).
- **16MHz mode**: The CPLD also generates a 6MHz output on CLK_6M, derived from the 16MHz clock and phase-locked to the 1MHz (tD ≈ 31ns ✓). It has a small fixed jitter (about 10ns), so M7CALIB can show slightly more noise. If CLK_6M is not connected, the BBC motherboard's existing 6MHz circuit is used as normal.

The CPLD's CLK_6M output is brought out on a single-pin header on the V01 board, marked **6MHz Clk** on the silkscreen (J2 in the schematic). To use the CPLD's 6MHz in either the 48MHz or the 16MHz build, connect it to the pin marked **6MHz** on the IC37 / IC25 interface board (J1 pin 1 in the schematic; the other pin, marked HSyn, is not used), or to the teletext IC's 6MHz input with a clip lead as described above. If it is left unconnected, the motherboard's own 6MHz is used as normal.

With the motherboard's own 6MHz circuit, the mode 7 cursor on a Master 128 is half a pixel (one column) to the left. The full Master 128 results are in the [CPLD README](CPLD%20Files/README.md#master-128-results-v01-rev01).

---

## PCB Design Notes

The PCB has been designed using KiCAD V10 as a 2-layer board. It can easily be changed to a 4-layer board with GND/Power planes on the inner layers if signal integrity is a concern.

### JLCPCB Fabrication

The board design includes a 5×5mm silkscreen box on the underside of the PCB. This is used by JLCPCB to position a QR code serial number. When ordering from JLCPCB:

- Select **Specify position** in the QR code / 2D barcode options during the ordering process
- If this option is not selected, JLCPCB will print the 5×5mm silkscreen box as-is and attempt to place the QR code at a different location of their choosing

If not using JLCPCB, the chosen fabricator will likely print the 5×5mm box as a plain white square on the PCB. To avoid this, remove the silkscreen box from the PCB design and regenerate the Gerber files before submitting.

### Assembly

A combined CPL (Component Placement List) and BOM (Bill of Materials) Excel file is included in the Gerbers folder. This can be used directly with the JLCPCB PCBA (PCB Assembly) service.

Note that the JLCPCB Economy PCBA process only assembles components on one side of the PCB. Select the **top side** for assembly — this leaves only the SRAM and its associated decoupling capacitor to be hand soldered to the underside of the board.

---

## Known Limitations

- **Weak 16MHz clock on some machines (16MHz mode)**: a weak 74S00 (IC40) in the motherboard's 16MHz clock circuit can cause unreliable booting or lock-ups, and the original ULA can show lock-ups with it too. Replacing the 74S00 resolves it. The 48MHz operating mode is not affected.
- **Master 128 compatibility**: Rev01 has been tested on a Master 128 in both builds (see the [CPLD README](CPLD%20Files/README.md#master-128-results-v01-rev01)). Clock output buffering (added in Rev03) may still be required for full Master 128 compatibility on some machines.

---

## Compatibility

Tested on BBC Micro Model B with original clock circuit and with clock fixer modification, and on a BBC Master 128 (Rev01).

**Displays**: most testing, on a Model B and a Master 128, has been with RGBtoHDMI, and a CRT monitor has also been tested. A generic SCART to HDMI box (unbranded, AliExpress/Amazon) has also been tested, with the fixed 48MHz and 16MHz builds on a Model B (CPLD 6MHz), and with the experimental CLK_AUTO build on a Model B and a Master 128 (CPLD or motherboard 6MHz), with no problems. These boxes vary between suppliers, so other models may behave differently.

---

## Credits

- **Ken Lowe** — PCB design, Verilog development and testing
- **hoglet (Stardot forums)** — Clock architecture analysis, DRAM timing analysis, SRAM write address setup analysis and proposed fix, community testing
- **radiofan (Stardot forums)** — SRAM write fix, 16MHz-derived 6MHz clock approach
- **Stardot community** — Testing, feedback and suggestions

---

## Licence

Hardware: [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Firmware: [MIT Licence](https://opensource.org/licenses/MIT)
