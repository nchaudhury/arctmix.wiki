Everything here works on the channel that is open on the Equalizer page. Ctrl+Z takes a loaded EQ back. Smart volume is not part of a preset.

## Presets

Press **Presets** on the Equalizer page.

- **Save as…** stores the EQ under a name.
- Pick a name to load it. A tick marks the one in use.
- **Open presets folder** shows the files, to rename, delete or share them.

The menu also has four [AutoEq](https://github.com/jaakkopasanen/AutoEq) curves for this headset, but not on the **Mic** tab. They play quieter, because their negative **Preamp** makes room for the boosts.

## Your own default

*From version 0.7.0.*

Hold **Default tuning** until the button is full. The channel's EQ is now its default, and a click on the button loads it. Each channel has its own, except the microphone.

**Presets** > **Reset default tuning** brings the app's own tuning back.

## Copy and paste

**Ctrl+C** on the Equalizer page copies the EQ as text. **Ctrl+V** pastes one from another channel, a friend, or an AutoEq `ParametricEQ.txt` file.

The text uses the Equalizer APO format:

```
Preamp: -5.8 dB
Filter 1: ON LSC Fc 105 Hz Gain 0.2 dB Q 0.70
Filter 2: ON PK Fc 4875 Hz Gain 6.6 dB Q 1.76
```

| Allowed | |
|---|---|
| Filters | Up to 10: `PK`, `LSC`, `HSC`, `LPQ`, `HPQ` or `NO` |
| Gain and preamp | −12 to +12 dB |
| Q | 0.1 to 10 |
| Frequency | 20 Hz to 20 kHz |

Anything else is refused as a whole, such as graphic EQs, filters with a bandwidth instead of a Q, or separate left and right channels.
