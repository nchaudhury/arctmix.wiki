| Problem | Try this |
|---|---|
| The mixer and EQ do nothing | Look at **Audio plug-in** in **Settings**. It says what is wrong, and its button installs, updates or turns on the plug-in |
| "Another headset program is running" | Press **Close it**. This ends SteelSeries GG at once |
| "Waiting for the headset's base station" | Check the USB cable, and that the headset's output is enabled in Windows' sound settings |
| One program ignores its channel | Set that program's own output to **Default**, and turn off exclusive mode if it has one |
| One program is silent | Look for a muted channel, a fader at 0, or ChatMix at one end |
| Volume keys do nothing | Turn off **Lock volume at 100%** |
| Others cannot hear a change from [Microphone EQ](Microphone-EQ) | Check that the program uses the headset microphone and not raw or unprocessed mode, and that ArctMix is running |
| A program sounds wrong with your microphone | Turn **Microphone EQ** off |
| No new version arrives | Look under **Update automatically** in **Settings**. It says if the last try failed or the folder does not allow changes. See [updates](Install#updates) |
| "Blocked by Windows" under Mic | Let desktop apps use the microphone in Windows' privacy settings |
| Loud songs crackle, or strong boosts sound harsh | Lower **Preamp** or the gains. Boosts can push loud music past full scale |
| An AutoEq curve sounds quiet | Its negative **Preamp** makes room for its boosts. Turn the headset up |
| "Nothing changed: that EQ…" | The text has something the app cannot reproduce. See [what it reads](Presets-and-sharing-an-EQ#copy-and-paste) |

**Start fresh:** quit the app and delete `%APPDATA%\arctmix\config.txt`.

**Still stuck?** [Report it](https://github.com/nchaudhury/arctmix/issues/new/choose) with your Windows version and the app version from the bottom of **Settings**.
