# Mattel Aquarius for MiST, SiDi, SiDi128 and Poseidon

[Versión en español](README_es.md)

The Mattel Aquarius of 1983 and the Aquarius II, with the RAM expansions, the tape, the
Quick Disk drives and a CP/M cartridge with 80 columns and two disk drives, for the boards
of the MiST family.

It is the Calypso core by Manuel Teira
([teiram/calypso-ports](https://github.com/teiram/calypso-ports/tree/master/aquarius),
version 0.8), from the [MiSTer core](https://github.com/MiSTer-devel/Aquarius_MISTer). The
MiST and the SiDi already had an Aquarius core, the one of Sebastien Delestaing (2016); this
one adds the Aquarius II, the Quick Disk and CP/M.

| | Poseidon | SiDi128 | MiST | SiDi |
|---|---|---|---|---|
| FPGA | EP4CGX150 | 10CL120 | EP3C25 | EP4CE22 |
| Video | VGA 6 bits | VGA 8 bits | VGA 6 bits | VGA 6 bits |
| Audio | I2S | I2S | sigma-delta | sigma-delta |
| HDMI | – | yes, with sound | – | – |

## HDMI (SiDi128)

The SiDi128 build also drives the HDMI connector (ITE IT6613 transmitter), with the sound,
always at 31 kHz (scandoubled), whatever the 15/31 kHz setting of the VGA output.

- The ARM of the board configures the transmitter over I2C 1 to 2 s after loading the core.
  The core waits in reset 2.5 s at power-on (not after the OSD reset), so that its first
  screen shows up on the TV.
- The HDMI output has a video pipeline of its own (`rtl/hdmi_sidi128.sv`) and the video
  timing of the computer has no reset, so the TV does not lose sync when the computer is
  reset, the model changes or a file is loaded.

## Status

Compiles and meets timing on the four boards (MiST with Quartus 13.1, the others with 17.0):

| | MiST | SiDi | SiDi128 | Poseidon |
|---|---|---|---|---|
| Logic elements | 7,950 (32 %) | 7,987 (36 %) | 9,307 (8 %) | 8,028 (5 %) |
| M9K memory blocks | 33 of 66 | 33 of 66 | 52 of 432 | 33 of 720 |
| Worst setup / hold | 1.64 / 0.12 ns | 1.03 / 0.14 ns | 0.95 / 0.14 ns | 1.86 / 0.09 ns |

Not tested on the boards yet: reports are welcome. The `.rbf` files are in `releases/`.

## How to run

`AQUARIUS.ROM` must be in the root folder of the SD card or in the core's folder. The one in
`releases/` has 12 KB: the BASIC of the Aquarius (S2) and the 4 KB of the Extended BASIC of
the Aquarius II. With an old file of 8 KB both models are the first one.

| File | |
|---|---|
| Cartridges | *Load Cartridge* (`.BIN`) |
| Tapes | *Load Tape* (`.CAQ`), then `CLOAD` |

### Aquarius II

*Model* changes to the Aquarius II, which Radofin sold in small numbers in 1984: the same
computer with a better keyboard and Extended BASIC, with `EDIT`, `LOCATE`, `MENU`, `CLS`,
`LINE`, `CIRCLE`, `GET`, `PUT` and `DRAW`. Changing the option resets the computer. The
commands are in the
[manual of the Extended BASIC cartridge](https://archive.org/details/aquariusextendedbasicinstructions).

### Quick Disk

Radofin made a disk drive for the Aquarius, the Quick Disk, with disks of 2.8 inches and a
single spiral track. The core has two. Load `QUICKDSK.BIN` with *Load Cartridge*: it is the
DOS of the drive, with Extended BASIC too. Then mount a disk in *Quick Disk 1* or
*Quick Disk 2*. The disks are QD files of 80 KB, one for each side, with 50 KB for programs.
`BLANK.QD` is an empty one, and `DEMO1.QD` and `DEMO2.QD` have 20 games: `LOAD "mazan",1`
and then `RUN`.

| Command | |
|---|---|
| `DIR,1` | directory |
| `SAVE "NAME",1` | saves the BASIC program |
| `LOAD "NAME",1` | loads a file |
| `KILL "NAME",1` | deletes a file |
| `WRITE "NAME",1,3900,39A0,3900` | saves memory: start, end and execution addresses, in hexadecimal |
| `DISKCOPY` | copies a file to the other drive |
| `INIT,1` | formats the disk |

The number is the drive. Names have 6 characters, and capital and small letters are
different. The drive has the speed of the real one: up to 8 seconds to go through the disk.
`quickdisk/mkqd.py` makes disks, adds or extracts files, and imports CAQ tapes.

### CP/M

The Aquarius was designed to run CP/M, and Mattel announced a disk drive for it, but as far
as is known it was never sold. The cartridge of this core is Manuel Teira's idea of what it
could have been: *CP/M Cartridge* adds memory, an 80 column screen and a WD1793 controller
with two drives. Changing the option resets the computer.

- *CP/M Disk A* and *CP/M Disk B* take DSK images of 400 KB (40 tracks, two sides, 10
  sectors of 512 bytes). A system disk has to be in drive A to start.
- In `releases/`, all of them start the system: `CPM.DSK` (CP/M tools, MBASIC and Zork),
  `WORDSTAR.DSK`, `SCALC2.DSK` (SuperCalc 2), `ZORKS.DSK` (Zork I, II and III) and
  `BLANK.DSK`.
- Press Ctrl+C at the CP/M prompt after changing a disk.
- The terminal is a Heathkit H19 (or Zenith Z19) for programs that ask.
- In CP/M the keyboard is a PC one with US layout; the arrows give the WordStar codes.
- *Screen*: the 40 column screen of the computer or the 80 column one; in Auto it changes
  when CP/M starts.

The sources of the system are in `cpm/`, with `mkdisk.py` to make disks and add or extract
files.

## OSD

| Option | Notes |
|---|---|
| Load Cartridge | `.BIN` |
| Load Tape | `.CAQ` |
| CP/M Disk A, B | `.DSK` |
| Quick Disk 1, 2 | `.QD` |
| Tape Sound | hears the tape |
| Scanlines | |
| Model | Aquarius or Aquarius II (resets the computer) |
| RAM expansion | 16 KB, 32 KB, none or 4 KB |
| CP/M Cartridge | resets the computer |
| Screen | Auto, 40 or 80 columns |
| Reset | |

The LED lights while a file loads or when the computer turns on its own LED.

## Changes from the Calypso core

- Safe writes to the SD card (`rtl/user_io_sd.v`): no write goes to a drive without an image, and one that was waiting when
  you change the disk is not done in the new one.
- Board top (`rtl/aquarius_mist_top.sv`) for the four boards, chosen with a macro in each
  `.qsf`: 27 or 50 MHz clock, 6 or 8 bit VGA, sigma-delta or I2S audio, HDMI.
- The clock of 57.27 MHz is exact from both 27 MHz (70/33) and 50 MHz (63/55).
- SDRAM (`rtl/sdram.sv`, the same controller as in the MZ-700): `SDRAM_CLK` is the clock
  inverted in the DDIO register of the pin (on Calypso it is a PLL output 2 ns earlier). The
  data is taken on the falling edge and used on the next rising one, where the Calypso core
  took the pins. The refresh is set for 57.27 MHz (the Calypso one had the value for
  100 MHz, a row each 13.6 µs).
- Without *Tape Input*: these boards have no audio input, the tape comes from the file.
- The sample rate of the I2S output is set for 57.27 MHz (it had 42.66 MHz).

## Building

```
git clone --recursive https://github.com/rwmist-devel/Aquarius_MiST.git
```

Each board has its project in `boards/<board>/` (`aquarius_<board>.qpf`): Quartus II 13.1 for
the MiST (the last one with Cyclone III) and Quartus Prime Lite 17.0 for the others. The PLLs
and the `.qsf` files are generated by `tools/mkboards.py`:

```
python3 tools/mkboards.py . aquarius aquarius_mist_top aquarius.sdc "63/55|70/33"
```

The timing constraints are common to every board (`boards/aquarius.sdc`). GitHub Actions
(`.github/workflows/build.yml`) compiles the four boards and keeps the `.rbf` files as an
artifact; a `v*` tag also creates a release.

## Credits

- **Manuel Teira (teiram)**: the Calypso core, the Aquarius II, the Quick Disk and the CP/M
  cartridge.
- The authors of the MiSTer core (Aquarius_MISTer) and of the original MiST core.
- **Daniel Wallner and others**: the T80.
- **mist-devel**: mist-modules and the MiST firmware.

## Thanks

- To the **[Retro-Wiki](https://www.retrowiki.es) FPGA-dev Team**.
- To **Ron (RetroCripta)**, for his ideas and for testing the builds.

## AI assistance and resources

Parts of this port were developed with the assistance of Claude (Anthropic): code,
simulation and documentation. Access was provided by
[Advanced Computer Trading, S.L.](https://www.actsl.com), which authorised its publication.
Design decisions, integration, hardware testing and the final review were done by the author.

## License

This program is free software: you can redistribute it and/or modify it under the terms of
the GNU General Public License as published by the Free Software Foundation, either version
3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Version 3 is needed because the mist-modules files are GPL v3 or later. The top of the Calypso
core is GPL v2 or later; its other files have no notice (calypso-ports has no LICENSE
file), and third-party files keep their own notices. The ROM, the disks and the programs in
`releases/` belong to their owners.

## Disclaimer

This project is provided "as is", without warranty of any kind. In no event shall the
authors be liable for any damage arising from its use; use it at your own risk.

---

Port by Shaeon (Carlos Palmero).
