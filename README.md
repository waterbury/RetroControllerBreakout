# Retro Controller Breakout (Retro Controller to Xbox 360 adapter)

Use an unmodified **Sega Saturn, SNES or NES** controller on an Xbox 360.

A PIC16F747 reads the retro pads and gives every button its own output pin.
Those pins drive 4066 analog switches, which "press" the buttons on a real
wireless Xbox 360 controller board. Because the outputs are plain parallel
signals, the same firmware can drive other button-per-pin projects too.

Designed by Ted Wahrburg (Waterbury) in 2009-2010 and first shared on the
NFG/GameSX forum:
[Retro Controller to Xbox 360 Project](https://nfggames.com/forum2/index.php?topic=3848.0).

## How it works

```
Saturn pad --\
SNES pad  ----> PIC16F747 --> 4x 4066 --> button contacts on a wireless
NES pad   --/   (decode)      (switches)  Xbox 360 controller board
```

- **Why 4066 switches?** On the matrix-style wireless 360 controller used here,
  buttons do not share a common ground. Each one connects two signal lines, so
  the PIC cannot simply pull a pin low. A 4066 joins the two lines when its
  control pin goes high.
- **How many?** The firmware has 15 button outputs. Four 4066s give 16 switches.
- **Limits:** there is no analog support. The thumbsticks and the analog range
  of the triggers are not emulated.

## Firmware

| File | Purpose |
| --- | --- |
| `firmware/Sat-SNES-NES-2-Parallel_Production_PIC16LF747_V2_7.asm` | Source (MPASM) |
| `firmware/Sat-SNES-NES-2-Parallel_Production_PIC16LF747_V2_7.HEX` | Ready to program |

The PIC runs from its internal 4 MHz oscillator, so no crystal is needed.
Configuration bits are included in the HEX. To rebuild, assemble the `.asm`
with MPASM for the PIC16F747.

## Controller inputs

| PIC pin | Port | Connects to |
| --- | --- | --- |
| 2 | RA0 | Saturn D3 (pin 7) |
| 3 | RA1 | Saturn D2 (pin 8) |
| 4 | RA2 | Saturn D1 (pin 2) |
| 5 | RA3 | Saturn D0 (pin 3) |
| 7 | RA5 | Saturn S0 (pin 4), output from PIC |
| 14 | RA6 | Saturn S1 (pin 5), output from PIC |
| 19 | RD0 | SNES latch (pin 3) |
| 20 | RD1 | SNES clock (pin 2) |
| 22 | RD3 | SNES data (pin 4) |
| 27 | RD4 | NES latch (carries the same signal as RD0) |
| 28 | RD5 | NES clock |
| 21 | RD2 | NES data |

The firmware treats an SNES or NES pad as unplugged when its data line reads
low, so RD2 and RD3 must not float when no pad is connected.

## Button outputs

Outputs are low at rest and go high when pressed.

| PIC pin | Port | Output | Saturn | SNES | NES |
| --- | --- | --- | --- | --- | --- |
| 40 | RB7 | D-pad up | Up | Up | Up |
| 39 | RB6 | D-pad down | Down | Down | Down |
| 38 | RB5 | D-pad left | Left | Left | Left |
| 37 | RB4 | D-pad right | Right | Right | Right |
| 16 | RC1 | A | A | B | A |
| 18 | RC3 | B | B | A | - |
| 34 | RB1 | X | X | Y | B |
| 35 | RB2 | Y | Y | X | - |
| 36 | RB3 | Z / left bumper | Z | Mode B: Select+L | - |
| 17 | RC2 | C / right bumper | C | Mode B: Select+R | - |
| 23 | RC4 | L | L | L | - |
| 33 | RB0 | R | R | R | - |
| 15 | RC0 | Start | Start | Start | Start |
| 26 | RC7 | Select / Back | Mode B: Start+R | Select | Select |
| 24 | RC5 | Utility / Guide | Start+A+B+C | Select+Start+A+B | Select+Start+A+B |

SNES face buttons map by position, so the bottom button (SNES B) is A.
If opposite directions are pressed together, left beats right and down beats up.

### Mode B

Mode B reaches buttons the original pads lack.

| Pad | Toggle | While holding | Combos |
| --- | --- | --- | --- |
| SNES | Select + X | Select | L = left bumper, R = right bumper, Start = Select/Back |
| Saturn | Start + Z | Start | L = Start, R = Select/Back |

In Mode B the held button acts as a shift key and is not sent by itself.

### Status LEDs

| PIC pin | Port | LED |
| --- | --- | --- |
| 8 | RE0 | Saturn pad connected |
| 9 | RE1 | SNES pad connected |
| 10 | RE2 | NES pad connected |
| 25 | RC6 | Saturn Mode B |
| 30 | RD7 | SNES Mode B |

## Known issues in V2.7

Found by reading the source in 2026; not yet tested on hardware.

- **The RA7 logic-level select does nothing.** The source comments describe pin
  13 as choosing active-high or active-low outputs. V2.7 makes it an input but
  never acts on it, so outputs are always active high.
- **The NES LED stays lit after unplugging.** The code turns on RE2 but clears
  RD6. Changing `bcf PORTD,6` to `bcf PORTE,2` looks like the fix.

## Not in this repo yet

The schematic, box photos and the earlier PIC16F737 firmware are still only on
the forum. See [docs/forum-files](docs/forum-files/README.md).

## Credits

- **Twisted Symphony**: the idea of using 4066 switches to press the 360
  controller's buttons, from his Saturn to 360 adapter. The firmware here
  contains none of his code.
- Delay routines generated with the
  [PICList delay code generator](http://www.piclist.com/techref/piclist/codegen/delay.htm).

## Terms of use

(C) 2010 Ted Wahrburg. Free for all non-commercial use. Please give credit if
you use the code in another project. No warranty; use at your own risk.
