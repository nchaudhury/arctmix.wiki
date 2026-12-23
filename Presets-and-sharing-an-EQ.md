*From version 0.4.0.*

Everything here works on the channel that is open on the Equalizer page, including the **Mic** tab of [[Microphone EQ|Microphone-EQ]], except the AutoEq curves and **Default tuning**. Smart volume is not part of a preset and stays as it is. Ctrl+Z takes a loaded EQ back.

## Presets

Press **Presets** on the Equalizer page.

- **Save as…** stores the channel's EQ under a name.
- Pick a name to load it. A tick marks the preset that matches the current EQ.
- **Open presets folder** shows the files, to rename, delete or share them. They are plain text in `%APPDATA%\arctmix\presets`.

## AutoEq curves

The menu includes the four curves that [AutoEq](https://github.com/jaakkopasanen/AutoEq) made for this headset, named by who measured it and how. They are for headphones, so the **Mic** tab does not offer them. None is labelled as measured over the 2.4 GHz link.

They play quieter, because each comes with a **Preamp** of about −5 dB that makes room for its boosts. **Flat** and **Default tuning** set a negative preamp back to 0.

## Copy and paste

Press **Ctrl+C** on the Equalizer page to copy the channel's EQ as text, and **Ctrl+V** to paste one: on another channel, from a friend, or from AutoEq's `ParametricEQ.txt` files.

The text is in the format of Equalizer APO:

```
Preamp: -5.8 dB
Filter 1: ON LSC Fc 105 Hz Gain 0.2 dB Q 0.70
Filter 2: ON PK Fc 4875 Hz Gain 6.6 dB Q 1.76
```

An EQ is loaded completely or not at all. It can have:

- up to 10 filters: `PK`, `LSC`, `HSC`, `LPQ`, `HPQ` or `NO`
- gain and preamp from −12 to +12 dB, Q from 0.1 to 10, and 20 Hz to 20 kHz

Graphic EQs, filters with a bandwidth instead of a Q, and separate left and right channels are refused.
