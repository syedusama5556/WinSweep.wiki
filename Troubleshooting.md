# Troubleshooting

## A row measured 0 B but I know that folder is huge

Either the folder does not exist on this machine (the catalogue covers apps you may not have
installed), or it lives somewhere that needs elevation. Restart as administrator and measure
again.

## A row freed far less than it measured

Files that are open cannot be deleted. Chrome holds its own cache, Explorer holds thumbnails,
Gradle daemons hold their caches. WinSweep skips locked files rather than forcing them, so the
summary reports what actually went.

Close the app in question and run the row again. For Explorer thumbnails specifically, use the
Maintenance row **Restart Explorer and rebuild icon cache**, which stops Explorer first.

## "Running without administrator rights"

Expected when you launch normally. Click **Restart as administrator** in the banner, or right
click the exe and choose Run as administrator. Without elevation these are skipped:
`C:\Windows\Temp`, the Windows Update download cache, `C:\ProgramData\...\WER`,
`C:\Windows\Logs` and `C:\Windows\Prefetch`.

## The status line says the native scanner is missing

`tcscan.dll` was not found next to the app, in `native\`. The app still works — it falls back
to the managed walk, just slower. Rebuild it with `build\build-native.bat`, or copy `native\`
from a release ZIP.

## The app crashes immediately after I published it myself

You ran `dotnet publish`. An unpackaged publish drops `resources.pri` and the `.xbf` files,
and the app dies in `Microsoft.UI.Xaml.dll` with `0xc000027b`. Use `build\build-winui.bat`,
which runs `dotnet build`. See **[[Building from Source]]**.

## "Developer Mode is not enabled on this machine"

That message comes from `dotnet run`, which tries a packaged launch. Run the built exe directly
instead — the shipped configuration is unpackaged and needs no Developer Mode.

## SmartScreen warns about the download

The binaries are unsigned. Check the hash against `SHA256SUMS.txt` in the release, then choose
**More info → Run anyway**, or build from source yourself.

## A sweep found nothing

The sweep root probably is not your code folder. Set it on the Developer page or in Settings.
Remember sweeps need a marker beside the folder: `build` only counts next to `build.gradle`,
`pubspec.yaml` or `CMakeLists.txt`. See **[[Project Sweeps]]**.

## Measuring takes a long time

Measuring everything includes project sweeps, which walk your sweep root. Narrow the root, or
use **Measure this category** for the page you care about. Press **Stop** at any time; it
finishes the current item and stops.

## The Recycle Bin option did not undo anything

Some locations refuse the Recycle Bin — system folders, and volumes without a bin. Those fall
back to a direct delete. That is why the confirmation dialog states the mode rather than
promising an undo.

## Windows Update broke after I cleared its cache

Clearing `SoftwareDistribution\Download` is a supported repair step; Windows re-downloads what
it needs. If updates still misbehave, stop the services, clear the folder again and reboot:

```bat
net stop wuauserv && net stop bits
rd /s /q %WINDIR%\SoftwareDistribution\Download
net start wuauserv && net start bits
```

## The console build closes instantly

It relaunches itself elevated, so the first window closing is normal — accept the UAC prompt.
To run it without elevation for a look around:

```bat
src\batch\TempCleaner.bat --noelevate
```

## I want to see the catalogue without running anything

```bat
src\batch\TempCleaner.bat --validate
```

Prints every row with its category, action, risk and targets, then exits. Nothing is scanned
and nothing is deleted.
