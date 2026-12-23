| Problem | Try this |
|---|---|
| The mixer and EQ do nothing | Look at **Audio plug-in** in **Settings**. It says what is wrong, and its button fixes it |
| "Another headset program is running" | Press **Close it**. This ends SteelSeries GG at once |
| "Waiting for the headset's base station" | Check the USB cable, and that the headset's output is enabled in Windows' sound settings |
| One program ignores its channel | Set its output to **Default**, and turn off exclusive mode if it has one |
| One program is silent | Look for a muted channel, a fader at 0, or ChatMix at one end |
| Volume keys do nothing | Turn off **Lock volume at 100%** |
| Loud songs crackle or sound harsh | Lower **Preamp** or the gains |
| An AutoEq curve sounds quiet | Turn the headset up. The curve's negative **Preamp** makes room for its boosts |
| "Nothing changed: that EQ…" | The text has something the app cannot use. See [what is allowed](Presets-and-sharing-an-EQ#copy-and-paste) |
| "Blocked by Windows" under Mic | Let desktop apps use the microphone in Windows' privacy settings |
| Others hear no change from [Microphone EQ](Microphone-EQ) | Check that ArctMix is running, and that the program uses the headset microphone and not raw mode |
| Your microphone sounds wrong in a program | Turn **Microphone EQ** off |
| No new version arrives | Look under **Update automatically** in **Settings**. If the folder is read-only, move the app |

**Start fresh:** quit the app and delete `%APPDATA%\arctmix\config.txt`.

**Still stuck?** [Report it](https://github.com/nchaudhury/arctmix/issues/new/choose) with your Windows version and the app version from the bottom of **Settings**.
