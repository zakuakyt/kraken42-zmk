# Kraken42 · ZMK

[![Build Kraken42](https://github.com/zakuakyt/kraken42-zmk/actions/workflows/build.yml/badge.svg)](https://github.com/zakuakyt/kraken42-zmk/actions/workflows/build.yml)

Firmware for the [Kraken42](https://github.com/zakuakyt/Kraken42), a 42-key wireless split keyboard with two SuperMini nRF52840 controllers. Displays are disabled. The left half handles USB and Bluetooth in normal use.

## Bluetooth and USB

Pair **Kraken42** from the left half. The right half sends its keys to the left over Bluetooth, so it needs power but no separate entry on the phone or computer.

Hold **Num** (the leftmost thumb key) and tap one of these keys.

| Key | Action |
| --- | --- |
| A | Select Bluetooth profile 1 |
| S | Select Bluetooth profile 2 |
| D | Select Bluetooth profile 3 |
| G | Send keystrokes over Bluetooth, even with USB plugged in |
| F | Send keystrokes over USB |

**First pairing** — Pick an unused profile, then press **Num + G**. Open Bluetooth settings on the device and select **Kraken42**. Repeat with a different profile for each new device.

**Switch devices** — In the tested setup, **Num + S** returns to the phone and **Num + D** returns to the PC. These are saved pairings. You can assign the profiles to other devices. If you were typing over USB, press **Num + G** after selecting the profile.

**Check both halves** — With both powered, type `qwertyuiop` in a text editor. If only `qwert` appears, make sure the right half has `kraken42_right.uf2` and tap reset once on both halves together.

## Firmware

Download the firmware artifact from a [successful build](https://github.com/zakuakyt/kraken42-zmk/actions/workflows/build.yml) and extract it. Double-tap reset on the target controller and copy one UF2 to the bootloader drive.

| Image | Purpose |
| --- | --- |
| right_usb_test.uf2 | Temporary standalone USB test for the right half |
| kraken42_right.uf2 | Right half for wireless split use |
| kraken42_left.uf2 | Left half for wireless split use |

For the first test, leave the batteries disconnected and use a USB data cable. Flash the test image on the right. In a text editor, check Y U I O P, H J K L, and N M. Hold the right middle thumb and press Y for a caret on a US layout. Then replace the test image with the normal right image, flash the left, and power both halves. Connect the left to the computer. If needed, tap both reset buttons once together.

## Layout

~~~text
Tab   Q W E R T       Y U I O P Backspace
Ctrl  A S D F G       H J K L ; '
Shift Z X C V B       N M , . / Esc
      Num GUI Space   Enter Sym AltGr
~~~

The left thumb keys are Num, Windows, and Space from left to right. Hold Num for numbers on Q through P and arrows on H J K L. Press Num + Q to test for 1. Hold Sym for symbols. Edit [the keymap](config/kraken42.keymap) and push to rebuild.

## PCB notes

The right PCB reverses the column nets, so both controllers scan the same GPIO sequence. The first two rows use NFC pins configured as GPIO. Diodes run from column to row.

| Scan order | GPIO |
| --- | --- |
| Rows | P0.10, P0.09, P1.04, P1.06 |
| Columns | P0.31, P0.29, P0.02, P1.15, P1.13, P1.11 |

Leave unused OLED header pins isolated. Verify battery polarity and charge current before connecting a cell. J3 pin 1 is positive and pin 2 is ground.
