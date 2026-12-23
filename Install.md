You need 64-bit Windows 10 (version 2004) or later, and an Arctis Nova Pro Wireless base station (USB ID `1038:12E0` or `1038:12E5`).

1. Download `arctmix.exe` from [Releases](https://github.com/nchaudhury/arctmix/releases/latest) and put it in a folder where it can stay, such as one in Documents.
2. Close SteelSeries GG if it is running, then start `arctmix.exe`.
3. In **Settings**, press **Install plug-in**. Windows asks for [admin rights](Audio-plug-in-and-latency#why-it-needs-admin-rights), and sound stops for a moment.
4. In programs with their own output setting, such as Discord, choose **Default**.
5. Turn on **Start with Windows** if you like.

![Settings page with the Install plug-in button](images/install.png)

Game and Media start with a tuning for this headset. Press **Flat** on the Equalizer page to remove it.

## The SmartScreen warning

Windows may warn you because the exe is not code-signed. To check your download, get `arctmix.exe.sha256` from the same release and run this in the folder with both files:

```powershell
(Get-FileHash .\arctmix.exe).Hash -eq (Get-Content .\arctmix.exe.sha256).Split(' ')[0]
```

If it says `True`, choose **More info**, then **Run anyway**.

## Updates

The app checks GitHub at startup and once a day, and updates itself. This is its only internet access. The new version runs from the next start, or at once with **Restart now** in **Settings**.

Each download is checked against its SHA-256 checksum. That catches a damaged file, but not someone taking over the GitHub account.

- **Turn it off:** switch off **Update automatically** in **Settings**.
- **Update by hand:** quit from the tray, replace the exe and start it. Versions before 0.5.0 need this.
- **Update plug-in:** press this if **Settings** asks for it.
- **Go back:** turn off **Update automatically**, and also **Microphone EQ** if the old version is from before 0.6.0. Quit from the tray, delete `arctmix.exe` and rename `arctmix.old.exe` to `arctmix.exe`.

## Remove

1. Press **Remove plug-in** in **Settings**. Deleting the exe does not do this.
2. Turn off **Start with Windows**, then right-click the tray icon and choose **Quit**.
3. Delete `arctmix.exe`, `arctmix.old.exe` and the folder `%APPDATA%\arctmix`.
