Changes how others hear you. It is off until you turn it on, and needs version 0.6.0 or later.

## Turn it on

1. [[Install]] the audio plug-in first.
2. Turn on **Microphone EQ** in **Settings**. Windows asks for admin rights, and sound stops for a moment.
3. Set it up on the **Mic** tab of the Equalizer page.

## Good to know

- It works only while ArctMix runs. Otherwise your microphone sounds as it did before.
- Programs that ask Windows for raw (unprocessed) microphone sound skip it.
- Windows' own noise suppression, echo cancellation and gain control stay on. The EQ runs after them.
- Windows shows the microphone as in use while the **Mic** tab is open, because the tab shows its live spectrum.

## What it changes in Windows

It registers one more plug-in class and changes the microphone's effect values in the registry, under `MMDevices\Audio\Capture`. The old values are saved in `HKLM\SOFTWARE\ArctMixMic`. Turning it off, or pressing **Remove plug-in**, puts them back.
