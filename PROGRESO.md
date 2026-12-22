# Progreso: Mattel Aquarius para la familia MiST

Organización: rwmist-devel. Origen: teiram/calypso-ports (commit 6422a69, 21/12/2026),
aquarius v0.7; submódulos Aquarius_MISTer@414b34d (fork de teiram), T80@f7f776b (teiram),
mist-modules@d239442.

## Comprobado antes de portar (21/12/2026)
- mist-binaries y SiDi-FPGA solo tienen el Aquarius de Sebastien Delestaing (2016), sin
  Aquarius II, Quick Disk ni CP/M.

## Hecho (21/12/2026)
- Estructura como SharpMZ700_MiST. Top rtl/aquarius_mist_top.sv desde aquarius.sv: CLOCK_27/50,
  LED único (descarga o LED del Pla1), VGA 6/8 bits, sigma-delta o I2S, HDMI en SiDi128
  (segundo mist_video siempre doblado, clk_sys, ce_divider 3; hdmi_wait 2,5 s), SPI_SS4 a 1,
  CONF_STR sin Tape Input ni BUILD_VERSION.
- Un solo reloj de 57,27 MHz para todo: 63/55 desde 50, 70/33 desde 27 (exacto).
- SDRAM: rtl/sdram.sv del MZ-700 (Sorgelig, captura en bajada y registro en subida, ya
  simulado a 70,9 MHz); refresco 446 ciclos (57,27 MHz). El de Calypso tenía 780 (valor de
  100 MHz): una fila cada 13,6 µs, 111 ms por las 8192 filas.
- i2s clk_rate 57_272_727 (Calypso tenía 42_660_000).
- rtl/quickdisk.sv de common/quickdisk (824ecd9, arreglo del CRC). $readmemh de cpm/ con
  ../../ (proyecto en boards/<placa>).
- releases/: AQUARIUS.ROM (12 KB, la de teiram renombrada), discos DSK y QD, QUICKDSK.BIN,
  AQUARIUS.info.
- Compila y cumple en las 4 placas: MiST 7.915 LE, setup 1,12 / hold 0,14 ns; SiDi 7.896 LE,
  1,23 / 0,12; SiDi128 9.217 LE, 1,21 / 0,12; Poseidon 7.961 LE, 1,66 / 0,06. RBF 20261221.

## Pendiente
- Pruebas en placa (SDRAM, HDMI, Quick Disk y CP/M).

## 22/12/2026: versión 0.8 de Calypso (commit 44ba3b7)
- rtl/video.v: VSync de 3 líneas (224-226) en vez de 15 (225-239): algunos monitores no
  daban imagen; la imagen queda además mejor centrada. Afecta a VGA y HDMI.
- Compila y cumple en las 4 placas: MiST 7.856 LE, setup 1,61 / hold 0,15 ns; SiDi 7.906,
  1,21 / 0,14; SiDi128 9.227, 0,99 / 0,14; Poseidon 7.967, 1,59 / 0,04. RBF 20261222.
