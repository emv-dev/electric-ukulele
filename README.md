# electric-ukulele

Firmware for my electric ukulele project (2019). An Adafruit Feather with a Prop-Maker
FeatherWing reads a pickup microphone, filters the signal on the microcontroller, and plays
it through the wing's amplifier via the DAC, with a 15-LED NeoPixel strip for effects.

![Signal chain: pickup mic into the ADC, a low-pass near 3.2 kHz, two high-pass stages that block DC, then the DAC, the Prop-Maker amplifier and the speaker. An optional 256-point FFT of the filtered signal drives 15 NeoPixels](docs/signal_chain.png)

## What the firmware does

- **Signal chain:** a first-order low-pass followed by two first-order high-pass stages,
  computed per sample with the real elapsed time from `micros()`, so the filter corners stay
  put even though the loop rate varies. The result is written straight to the DAC.
- **Spectrum (work in progress):** samples are buffered at 5 kHz for a 256-point FFT
  (`arduinoFFT`) to drive the 15 NeoPixels. It is compiled out by default
  (`#define ENABLE_FFT` to try it) because the transform stalls the audio while it runs.
- **`generateFrequencyShift_h.py`** writes a precomputed cosine table as a C header, for a
  planned frequency-shift ("parrot") effect without calling `cos()` in the audio loop.

## Build

Open `electric_Ukulele.ino` in the Arduino IDE (or `arduino-cli`) with the Adafruit SAMD
board package and the `Adafruit NeoPixel` and `arduinoFFT` (v1 API) libraries.

```bash
python generateFrequencyShift_h.py --samples 256 --shift 150 --rate 2200   # writes freqShift256.h
```
