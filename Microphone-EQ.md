*From version 0.6.0.*

Microphone EQ is an equalizer for your headset microphone, so it changes how others hear you. It is off until you turn it on.

## Turn it on

1. Install the audio plug-in first ([[Install]]).
2. Turn on **Microphone EQ** under **Settings**, or on the new **Mic** tab of the Equalizer page.
3. Windows asks for admin rights, and sound stops for a moment.

## What you can change

The **Mic** tab has the same controls as the other channels: 10 points, bass, voice and treble, preamp, smart volume, your own presets, and [copy and paste](Presets-and-sharing-an-EQ#copy-and-paste). The AutoEq curves and **Default tuning** are not offered there, because they are for headphones.

The live spectrum on this tab shows the microphone itself. So Windows shows the microphone as in use while the tab is open.

## Which programs get it

Every program that uses the headset microphone in Windows' normal or communications mode. Programs that ask for raw (unprocessed) sound skip it.

It works only while ArctMix runs. When the app is closed, the microphone passes through unchanged.

## Windows' voice effects

The EQ runs after Windows' own voice effects, such as Voice Clarity: noise suppression, echo cancellation and gain control. Windows drops its effects from a microphone that gets another effect, so the app registers them again next to its own.

## What it changes in Windows

While it is on:

- one more plug-in class is registered
- the microphone's effect values in the registry, under `MMDevices\Audio\Capture`, are changed
- the original values are saved under `HKLM\SOFTWARE\ArctMix\BeforeMic`

Turning it off puts the microphone's values back as they were. **Remove plug-in** does the same.

Something not working? See [[Troubleshooting]].
