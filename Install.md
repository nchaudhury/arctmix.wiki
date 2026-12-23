You need 64-bit Windows 10 version 2004 or later, and an Arctis Nova Pro Wireless base station (USB ID `1038:12E0` or `1038:12E5`).

1. Download `arctmix.exe` from [Releases](https://github.com/nchaudhury/arctmix/releases/latest) and put it in a folder where it can stay.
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

## Update

Quit the app from the tray, replace the exe and start it. If **Settings** then shows **Update plug-in**, press it.

## Remove

1. Press **Remove plug-in** in **Settings**. Deleting the exe does not remove it.
2. Turn off **Start with Windows**, then right-click the tray icon and choose **Quit**.
3. Delete the exe and the folder `%APPDATA%\arctmix`.
