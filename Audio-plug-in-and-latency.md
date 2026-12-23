## How it works

Windows lets an output have a small audio plug-in, called an *audio processing object* (APO). Windows' own audio engine runs it.

ArctMix installs one on the headset's output. Windows runs a copy for each program that plays, and that copy applies the program's EQ and volume before Windows mixes everything together:

```mermaid
flowchart LR
  G[Game] --> P1[Plug-in: Game EQ and volume]
  D[Discord] --> P2[Plug-in: Chat EQ and volume]
  S[Spotify] --> P3[Plug-in: Media EQ and volume]
  P1 --> M[Windows mixes]
  P2 --> M
  P3 --> M
  M --> H[Headset]
```

If you turn on [[Microphone EQ|Microphone-EQ]], ArctMix also puts the plug-in on the headset's microphone.

The app only sends settings to the plug-in. When the app is closed, sound passes through unchanged. After a crash that takes up to five seconds.

The plug-in runs in Windows' audio engine and puts nothing into your games. It has not been tested with anti-cheat software.

## Why it needs admin rights

The app itself runs without them. Only **Install**, **Update**, **Remove plug-in** and turning **Microphone EQ** on or off ask, because they do things Windows keeps for administrators:

| What it does | Why |
|---|---|
| Puts the plug-in in `%ProgramFiles%\ArctMix` | Windows' audio engine loads this file, so ordinary programs must not be able to swap it |
| Registers it in the registry, for the whole PC | The audio engine finds plug-ins there |
| Sets it as the headset's sound effect and turns on *Audio enhancements* for the headset | Windows runs no plug-in without this |
| Restarts Windows' sound services | They only pick up a new plug-in when they start. This is why sound stops for a moment |

The headset's old values are saved first, and **Remove plug-in** puts them back and deletes the rest. If an install fails, the app undoes it.

The table is about the headset's output. [[What Microphone EQ changes|Microphone-EQ]] is listed on its own page.

It is not a kernel driver, and Secure Boot, memory integrity and Windows' other protection settings stay as they are. The plug-in is not code-signed; the code is in [`apo/`](https://github.com/nchaudhury/arctmix/tree/main/apo) and the installer in [`src/setup.rs`](https://github.com/nchaudhury/arctmix/blob/main/src/setup.rs).

## What it costs in latency

For the sound you hear, nothing that could be measured. These figures do not cover the microphone. This is the median time from a program handing over sound until it is in Windows' mix, with 20 streams per row, on one PC:

| | Delay |
|---|---|
| Without the plug-in | 31.33 ms |
| Plug-in installed, app closed | 31.33 ms |
| Plug-in with the EQ running | 31.31 ms |

The differences are smaller than the spread between streams, which was up to 0.15 ms. About 20 ms of each figure is the test's own buffer. USB, the wireless link and the headset come on top, and are the same either way.

**Why so little?** Windows handles sound in blocks, here 10 ms long. The plug-in changes each block in place while Windows is handling it anyway, and never waits for the next one. An app that records sound from a virtual device and plays it again needs extra buffers. An early version of ArctMix worked that way and added about 23 ms by its own estimate.

The real cost is a little processor time for each program that plays.

## What skips the plug-in

Programs that use the headset exclusively, or ask Windows for unprocessed sound, play without the mixer and EQ. Programs that ask for unprocessed microphone sound skip [[Microphone EQ|Microphone-EQ]].
