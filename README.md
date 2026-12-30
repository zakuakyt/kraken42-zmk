# Kraken42 · ZMK

[![Build Kraken42](https://github.com/zakuakyt/kraken42-zmk/actions/workflows/build.yml/badge.svg)](https://github.com/zakuakyt/kraken42-zmk/actions/workflows/build.yml)

Firmware for the [Kraken42](https://github.com/zakuakyt/Kraken42), a 42-key wireless split keyboard with two SuperMini nRF52840 controllers. Displays are disabled. The left half handles USB and Bluetooth in normal use.

## Firmware

Download the firmware artifact from a [successful build](https://github.com/zakuakyt/kraken42-zmk/actions/workflows/build.yml) and extract it. Double-tap reset on the target controller and copy one UF2 to the bootloader drive.

| Image | Purpose |
| --- | --- |
| right_usb_test.uf2 | Temporary standalone USB test for the right half |
| kraken42_right.uf2 | Right half for wireless split use |
| kraken42_left.uf2 | Left half for wireless split use |

For the first test, leave the batteries disconnected and use a USB data cable. Flash the test image on the right. In a text editor, check Y U I O P, H J K L, and N M. Hold the middle thumb and press Y for a caret on a US layout. Then replace the test image with the normal right image, flash the left, and power both halves. Connect the left to the computer. If needed, tap both reset buttons once together.

## Layout

~~~text
Tab   Q W E R T       Y U I O P Backspace
Ctrl  A S D F G       H J K L ; '
Shift Z X C V B       N M , . / Esc
      GUI Num Space   Enter Sym AltGr
~~~

Tap Tab for a normal Tab or hold it for the Num layer. The middle left thumb also activates Num. Hold either for numbers on Q through P, arrows on H J K L, USB on F, Bluetooth on G, and Bluetooth profiles 1–3 on A S D. Hold Sym for symbols. Edit [the keymap](config/kraken42.keymap) and push to rebuild.

## PCB notes

The right PCB reverses the column nets, so both controllers scan the same GPIO sequence. The first two rows use NFC pins configured as GPIO. Diodes run from column to row.

| Scan order | GPIO |
| --- | --- |
| Rows | P0.10, P0.09, P1.04, P1.06 |
| Columns | P0.31, P0.29, P0.02, P1.15, P1.13, P1.11 |

Leave unused OLED header pins isolated. Verify battery polarity and charge current before connecting a cell. J3 pin 1 is positive and pin 2 is ground.
