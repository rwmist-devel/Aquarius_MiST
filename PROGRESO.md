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

## 31/12/2026: escrituras en la SD
- rtl/user_io_sd.v (el de SharpMZ800_MiST): fija la imagen y el bloque 3 relojes antes de dar la orden al ARM, convierte en
  lectura una escritura a una unidad sin fichero (el firmware escribiría en la propia tarjeta si es la 0) y anula la que
  esté esperando si cambia el disco.
- quickdisk.sv (el de SharpMZ800_MiST): lo mismo para el Quick Disk.
- El sd_mux de este core tenía la misma carrera que el del MZ-800 (0,3 ns en Poseidon y 0,5 en SiDi128).
- Sin simular aquí: el Quick Disk y user_io_sd.v están probados en el MZ-800 (sim/sd.sh de SharpMZ800_MiST).
- Compilación (31/12, Quartus 17.0.2; MiST con 13.1.4):

| | MiST | SiDi | SiDi128 | Poseidon |
|---|---|---|---|---|
| Elementos lógicos | 7.948 (32 %) | 7.968 (36 %) | 9.283 (8 %) | 8.014 (5 %) |
| Bloques de memoria M9K | 33 de 66 | 33 de 66 | 52 de 432 | 33 de 720 |
| Peor setup / hold | 1,32 / 0,12 ns | 1,16 / 0,11 ns | 1,08 / 0,14 ns | 2,17 / 0,12 ns |

## 2/1/2027: user_io_sd.v, montaje justo antes de la escritura
- `rtl/user_io_sd.v` pasa a ser el mismo que el de los demás cores (QX10_MiST, 1/1/2027): anula también una escritura pedida
  en los tres relojes que siguen al montaje de otro disco, antes de que el core pueda saberlo. Es un caso muy improbable.
- Sin prueba propia de la SD en este repositorio: el módulo está probado en los demás cores (`sim/sd/` de QX10_MiST).

- Compilación (2/1/2027, Quartus 17.0.2; MiST con 13.1.4):

| | MiST | SiDi | SiDi128 | Poseidon |
|---|---|---|---|---|
| Elementos lógicos | 7.950 (32 %) | 7.987 (36 %) | 9.307 (8 %) | 8.028 (5 %) |
| Bloques de memoria M9K | 33 de 66 | 33 de 66 | 52 de 432 | 33 de 720 |
| Peor setup / hold | 1,64 / 0,12 ns | 1,03 / 0,14 ns | 0,95 / 0,14 ns | 1,86 / 0,09 ns |
