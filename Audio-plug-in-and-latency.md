## How it works

ArctMix installs a small audio plug-in (an *audio processing object*, or APO) on the headset's output. Windows runs a copy for each program, which applies that program's EQ and volume before Windows mixes everything:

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

The app only sends it settings. When the app is closed, sound passes through unchanged. After a crash that takes up to five seconds.

Programs that use the headset exclusively, or ask Windows for unprocessed sound, skip the plug-in. It puts nothing into your games, but it has not been tested with anti-cheat software.

## Why it needs admin rights

Only installing, updating and removing the plug-in need them, and turning [[Microphone EQ|Microphone-EQ]] on or off. The app itself runs without.

| What the installer does | Why |
|---|---|
| Puts the plug-in in `%ProgramFiles%\ArctMix` | Ordinary programs cannot swap it there |
| Registers it for the whole PC | Windows' audio engine finds plug-ins that way |
| Sets it as the headset's sound effect and turns on *Audio enhancements* | Windows runs no plug-in without this |
| Restarts Windows' sound services | They load new plug-ins only when they start |

**Remove plug-in** puts the old values back and deletes the rest. A failed install is undone.

It is not a kernel driver, and it changes no Windows protection setting such as Secure Boot or memory integrity. It is not code-signed, but you can read the code: [the plug-in](https://github.com/nchaudhury/arctmix/tree/main/apo) and [the installer](https://github.com/nchaudhury/arctmix/blob/main/src/setup.rs).

## Latency

No added delay could be measured for the sound you hear. The microphone was not part of this test.

| | Delay |
|---|---|
| Without the plug-in | 31.33 ms |
| Plug-in installed, app closed | 31.33 ms |
| Plug-in with the EQ running | 31.31 ms |

This is the median of 20 streams on one PC, from the program to Windows' mix. About 20 ms of it is the test's own buffer. USB, the wireless link and the headset come on top, and are the same either way.

The plug-in adds no delay because it changes each block of sound in place, while Windows is handling it anyway.
