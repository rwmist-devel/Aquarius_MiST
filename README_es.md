# Mattel Aquarius para MiST, SiDi, SiDi128 y Poseidon

[English version](README.md)

El Mattel Aquarius de 1983 y el Aquarius II, con las ampliaciones de RAM, la cinta, las
unidades Quick Disk y un cartucho CP/M con 80 columnas y dos disqueteras, para las placas de
la familia MiST.

Es el core para Calypso de Manuel Teira
([teiram/calypso-ports](https://github.com/teiram/calypso-ports/tree/master/aquarius),
versión 0.8), a partir del [core de MiSTer](https://github.com/MiSTer-devel/Aquarius_MISTer).
La MiST y la SiDi ya tenían un core del Aquarius, el de Sebastien Delestaing (2016); este
añade el Aquarius II, el Quick Disk y CP/M.

| | Poseidon | SiDi128 | MiST | SiDi |
|---|---|---|---|---|
| FPGA | EP4CGX150 | 10CL120 | EP3C25 | EP4CE22 |
| Vídeo | VGA 6 bits | VGA 8 bits | VGA 6 bits | VGA 6 bits |
| Audio | I2S | I2S | sigma-delta | sigma-delta |
| HDMI | – | sí, con sonido | – | – |

## HDMI (SiDi128)

En la SiDi128 el core también saca la imagen por el conector HDMI (transmisor ITE IT6613),
con sonido, siempre a 31 kHz (con el doblador de líneas), sea cual sea el ajuste de 15/31
kHz de la salida VGA.

- El ARM de la placa configura el transmisor por I2C 1-2 s después de cargar el core. El core
  espera en reset 2,5 s al encender (no tras el reset del OSD), para que su primera pantalla
  salga en la tele.
- La salida HDMI tiene su propia cadena de vídeo (`rtl/hdmi_sidi128.sv`) y la temporización
  de vídeo del ordenador no tiene reset, así que la tele no pierde el sincronismo al hacer
  reset, al cambiar de modelo ni al cargar un fichero.

## Estado

Compila y cumple tiempos en las cuatro placas (MiST con Quartus 13.1, las demás con 17.0):

| | MiST | SiDi | SiDi128 | Poseidon |
|---|---|---|---|---|
| Elementos lógicos | 7.950 (32 %) | 7.987 (36 %) | 9.307 (8 %) | 8.028 (5 %) |
| Bloques de memoria M9K | 33 de 66 | 33 de 66 | 52 de 432 | 33 de 720 |
| Peor setup / hold | 1,64 / 0,12 ns | 1,03 / 0,14 ns | 0,95 / 0,14 ns | 1,86 / 0,09 ns |

Aún sin probar en las placas: se agradecen los informes. Los `.rbf` están en `releases/`.

## Uso

`AQUARIUS.ROM` tiene que estar en la carpeta raíz de la SD o en la carpeta del core. La de
`releases/` tiene 12 KB: el BASIC del Aquarius (S2) y los 4 KB del Extended BASIC del
Aquarius II. Con un fichero antiguo de 8 KB los dos modelos son el primero.

| Fichero | |
|---|---|
| Cartuchos | *Load Cartridge* (`.BIN`) |
| Cintas | *Load Tape* (`.CAQ`) y después `CLOAD` |

### Aquarius II

*Model* cambia al Aquarius II, que Radofin vendió en pocas unidades en 1984: el mismo
ordenador con mejor teclado y Extended BASIC, con `EDIT`, `LOCATE`, `MENU`, `CLS`, `LINE`,
`CIRCLE`, `GET`, `PUT` y `DRAW`. Al cambiar la opción se reinicia el ordenador. Los comandos
están en el
[manual del cartucho Extended BASIC](https://archive.org/details/aquariusextendedbasicinstructions).

### Quick Disk

Radofin hizo una unidad de disco para el Aquarius, el Quick Disk, con discos de 2,8 pulgadas
y una sola pista en espiral. El core tiene dos. Se carga `QUICKDSK.BIN` con *Load
Cartridge*: es el DOS de la unidad, que también trae Extended BASIC. Después se monta un
disco en *Quick Disk 1* o *Quick Disk 2*. Los discos son ficheros QD de 80 KB, uno por cara,
con 50 KB para programas. `BLANK.QD` está vacío, y `DEMO1.QD` y `DEMO2.QD` tienen 20 juegos:
`LOAD "mazan",1` y después `RUN`.

| Comando | |
|---|---|
| `DIR,1` | directorio |
| `SAVE "NOMBRE",1` | guarda el programa BASIC |
| `LOAD "NOMBRE",1` | carga un fichero |
| `KILL "NOMBRE",1` | borra un fichero |
| `WRITE "NOMBRE",1,3900,39A0,3900` | guarda memoria: direcciones de inicio, fin y ejecución, en hexadecimal |
| `DISKCOPY` | copia un fichero a la otra unidad |
| `INIT,1` | formatea el disco |

El número es la unidad. Los nombres tienen 6 caracteres, y las mayúsculas y minúsculas son
distintas. La unidad va a la velocidad de la real: hasta 8 segundos para recorrer el disco.
`quickdisk/mkqd.py` crea discos, añade o extrae ficheros e importa cintas CAQ.

### CP/M

El Aquarius se diseñó para usar CP/M, y Mattel anunció una disquetera para él, pero que se
sepa nunca se vendió. El cartucho de este core es la idea de Manuel Teira de cómo podría
haber sido: *CP/M Cartridge* añade memoria, una pantalla de 80 columnas y un controlador
WD1793 con dos unidades. Al cambiar la opción se reinicia el ordenador.

- *CP/M Disk A* y *CP/M Disk B* usan imágenes DSK de 400 KB (40 pistas, dos caras, 10
  sectores de 512 bytes). Para arrancar hace falta un disco de sistema en la unidad A.
- En `releases/`, todos arrancan el sistema: `CPM.DSK` (utilidades de CP/M, MBASIC y Zork),
  `WORDSTAR.DSK`, `SCALC2.DSK` (SuperCalc 2), `ZORKS.DSK` (Zork I, II y III) y `BLANK.DSK`.
- Tras cambiar un disco, Ctrl+C en el indicador de CP/M.
- El terminal es un Heathkit H19 (o Zenith Z19) para los programas que lo pregunten.
- En CP/M el teclado es de PC con distribución US; las flechas dan los códigos de WordStar.
- *Screen*: la pantalla de 40 columnas del ordenador o la de 80; en Auto cambia al arrancar
  CP/M.

Los fuentes del sistema están en `cpm/`, con `mkdisk.py` para crear discos y añadir o extraer
ficheros.

## OSD

| Opción | Notas |
|---|---|
| Load Cartridge | `.BIN` |
| Load Tape | `.CAQ` |
| CP/M Disk A, B | `.DSK` |
| Quick Disk 1, 2 | `.QD` |
| Tape Sound | se oye la cinta |
| Scanlines | |
| Model | Aquarius o Aquarius II (reinicia el ordenador) |
| RAM expansion | 16 KB, 32 KB, ninguna o 4 KB |
| CP/M Cartridge | reinicia el ordenador |
| Screen | Auto, 40 u 80 columnas |
| Reset | |

El LED se enciende mientras se carga un fichero o cuando el ordenador enciende su propio LED.

## Cambios respecto al core de Calypso

- Escritura segura en la SD (`rtl/user_io_sd.v`): ninguna escritura va a una unidad sin imagen, y la que esté esperando al
  cambiar de disco no se hace en el nuevo.
- Top de placa (`rtl/aquarius_mist_top.sv`) para las cuatro placas, elegida con una macro en
  cada `.qsf`: reloj de 27 o 50 MHz, VGA de 6 u 8 bits, audio sigma-delta o I2S, HDMI.
- El reloj de 57,27 MHz sale exacto tanto de 27 MHz (70/33) como de 50 MHz (63/55).
- SDRAM (`rtl/sdram.sv`, el mismo controlador que en el MZ-700): `SDRAM_CLK` es el reloj
  invertido en el registro DDIO del pin (en Calypso es una salida del PLL 2 ns adelantada). El
  dato se toma en el flanco de bajada y se usa en el siguiente de subida, donde el core de
  Calypso leía los pines. El refresco está ajustado a 57,27 MHz (el de Calypso tenía el valor
  de 100 MHz, una fila cada 13,6 µs).
- Sin *Tape Input*: estas placas no tienen entrada de audio, la cinta viene del fichero.
- La frecuencia de muestreo de la salida I2S está ajustada a 57,27 MHz (tenía 42,66 MHz).

## Compilar

```
git clone --recursive https://github.com/rwmist-devel/Aquarius_MiST.git
```

Cada placa tiene su proyecto en `boards/<placa>/` (`aquarius_<placa>.qpf`): Quartus II 13.1
para la MiST (la última versión con Cyclone III) y Quartus Prime Lite 17.0 para las demás. Los
PLL y los `.qsf` los genera `tools/mkboards.py`:

```
python3 tools/mkboards.py . aquarius aquarius_mist_top aquarius.sdc "63/55|70/33"
```

Las restricciones de tiempos son comunes a todas las placas (`boards/aquarius.sdc`). GitHub
Actions (`.github/workflows/build.yml`) compila las cuatro placas y guarda los `.rbf` como
artefacto; una etiqueta `v*` crea además una release.

## Créditos

- **Manuel Teira (teiram)**: el core de Calypso, el Aquarius II, el Quick Disk y el cartucho
  CP/M.
- Los autores del core de MiSTer (Aquarius_MISTer) y del core original de MiST.
- **Daniel Wallner y otros**: el T80.
- **mist-devel**: mist-modules y el firmware de MiST.

## Agradecimientos

- Al **[Retro-Wiki](https://www.retrowiki.es) FPGA-dev Team**.
- A **Ron (RetroCripta)**, por sus ideas y por probar las versiones.

## Ayuda de IA y recursos

Partes de este port se han desarrollado con la ayuda de Claude (Anthropic): código,
simulación y documentación. El acceso lo ha proporcionado
[Advanced Computer Trading, S.L.](https://www.actsl.com), que ha autorizado su publicación.
Las decisiones de diseño, la integración, las pruebas en hardware y la revisión final son
del autor.

## Licencia

Este programa es software libre: puedes redistribuirlo y/o modificarlo bajo los términos de
la Licencia Pública General GNU publicada por la Free Software Foundation, en su versión 3 o
(a tu elección) cualquier versión posterior. Ver [LICENSE](LICENSE).

Hace falta la versión 3 porque los ficheros de mist-modules son GPL v3 o posterior. El top del
core de Calypso es GPL v2 o posterior; sus demás ficheros no llevan aviso (calypso-ports no
tiene fichero LICENSE), y los de terceros mantienen sus propios avisos. La ROM, los discos y
los programas de `releases/` pertenecen a sus dueños.

## Exención de responsabilidad

Este proyecto se ofrece "tal cual", sin garantía de ningún tipo. Los autores no serán
responsables de ningún daño derivado de su uso; úsalo bajo tu propia responsabilidad.

---

Port de Shaeon (Carlos Palmero).
