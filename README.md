# Spectre: audio spectrum analyzer

Plug in an audio source and watch the spectrum on a 7×5 LED matrix. It runs from a lithium cell, charges over USB-C, and measures 60 × 40 mm.

<!-- PHOTO: a picture of the real, assembled hardware belongs here, above the render. -->
![Spectre, front and back](images/boards.png)
<sub>Unpopulated board layouts, rendered from the Altium files in this repo.</sub>

## How it works

1. **Input:** an op amp biases the audio to mid-supply, with a button for 1× or 1.5× gain.
2. **Analysis:** an MSGEQ7 splits the signal into seven bands and reports the peak of each. Doing this in analog means the microcontroller never runs an FFT.
3. **Digitizing:** a 10-bit SPI ADC (MCP3001) reads the bands one at a time.
4. **Display:** an STM32G031 drives the LEDs through a 36-channel I²C driver (IS31FL3236A).

The board also handles charging, battery protection, low-battery warning, and switching between USB and battery power.

## How the design evolved

| Revision | Controller | Display |
|---|---|---|
| [A](Rev%20A/Spectre-SCH_%28A%29.PDF), [B](Rev%20B/Spectre-SCH_%28B%29.PDF) | SAMD21 | LEDs, 24-channel driver (TLC5947) |
| [C](Rev%20C/Spectre-Analyzer-SCH_%28C%29.pdf) | STM32G031 | OLED |
| [C-2](Rev%20C%20-%202/Spectre-Analyzer-SCH_%28C%29.pdf) (shown above) | STM32G031 | LEDs, 36-channel driver (IS31FL3236A) |

Each link opens that revision's schematic. The Altium source is in the same folders.
