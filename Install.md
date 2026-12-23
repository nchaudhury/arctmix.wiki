You need 64-bit Windows 10 version 2004 or later, and an Arctis Nova Pro Wireless base station (USB ID `1038:12E0` or `1038:12E5`).

1. Download `arctmix.exe` from [Releases](https://github.com/nchaudhury/arctmix/releases/latest) and put it in a folder where it can stay, and where you can save files, so that it can update itself.
2. Close SteelSeries GG if it is running, then start `arctmix.exe`.
3. Open **Settings** and press **Install plug-in**. Windows asks for admin rights ([[why|Audio-plug-in-and-latency]]), and all sound stops for a moment.
4. In programs with their own output setting, such as Discord, choose **Default**.
5. Turn on **Start with Windows** if you like.

![Settings page with the Install plug-in button](images/install.png)

Game and Media start with a tuning for this headset. For untouched sound, press **Flat** on the Equalizer page for each of them.

## The SmartScreen warning

The exe is not code-signed, so Windows may warn you. To check your download first, get `arctmix.exe.sha256` from the same release and run this in PowerShell, in the folder with both files:

```powershell
(Get-FileHash .\arctmix.exe).Hash -eq (Get-Content .\arctmix.exe.sha256).Split(' ')[0]
```

If it says `True`, choose **More info**, then **Run anyway**.

## Updates

*From version 0.5.0.*

The app looks for a new release on GitHub when it starts and once a day. If that fails, it tries again after an hour. This is the app's only internet access.

A new version is checked against its SHA-256 checksum and takes the place of the exe. It runs from the next start, or at once with **Restart now** in **Settings**. The previous version stays next to it as `arctmix.old.exe`.

The exe is not code-signed. The checksum guards against a damaged download, not against someone taking over the GitHub account.

- **Turn it off:** switch off **Update automatically** in **Settings**. It is on by default.
- **Go back:** turn that switch off, and **Microphone EQ** too if the older version is from before 0.6.0, quit from the tray, delete the new `arctmix.exe` and rename `arctmix.old.exe` to `arctmix.exe`.
- **Read-only folder:** the app cannot replace itself there, and **Settings** says so. Download the new version yourself, or move the app.
- **By hand** (needed from versions before 0.5.0): quit from the tray, replace the exe and start it.

An update asks for **Update plug-in** only if the plug-in itself has to change. Press it then.

## Remove

1. Press **Remove plug-in** in **Settings**. Deleting the exe does not remove it. This also puts the microphone back, if [[Microphone EQ|Microphone-EQ]] was on.
2. Turn off **Start with Windows**, then right-click the tray icon and choose **Quit**.
3. Delete the exe, `arctmix.old.exe` if there is one, and the folder `%APPDATA%\arctmix`.
