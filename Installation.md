# Installation

Three builds, same catalogue. Pick whichever suits the machine you are on.

| Build | Size | Requirements | Best for |
|---|---|---|---|
| **WinUI 3 app** | ~230 MB unzipped | Windows 10 1809 or newer | Daily use. Fluent UI, per-category badges, live progress |
| **Win32 app** | ~230 KB | Windows 7 or newer | Old machines, USB sticks, locked-down boxes |
| **Console** | 32 KB | Any Windows with `cmd` | Servers, Safe Mode, remote sessions |

## From a release

Download the ZIP you want from the
[Releases page](https://github.com/syedusama5556/WinSweep/releases), unblock it, unzip it,
run it. Nothing is installed and nothing is written outside `%APPDATA%\TempCleanerPro\`.

```powershell
# Windows marks downloads from the internet; clear that first
Unblock-File .\WinSweep-WinUI-v2.0.0-win-x64.zip
Expand-Archive .\WinSweep-WinUI-v2.0.0-win-x64.zip -DestinationPath .\WinSweep
.\WinSweep\TempCleanerWinUI.exe
```

Every release ships `SHA256SUMS.txt`. Check a download against it:

```powershell
Get-FileHash .\WinSweep-WinUI-v2.0.0-win-x64.zip -Algorithm SHA256
```

The WinUI build is **self contained and unpackaged**: no .NET runtime install, no Windows App
SDK runtime, no MSIX, and no Developer Mode. Copy the whole folder anywhere, including a USB
stick, and it runs.

## From source

```bat
git clone https://github.com/syedusama5556/WinSweep.git
cd WinSweep

build\build-winui.bat        :: WinUI 3 app, needs .NET SDK 9 and a C++ compiler
build\build-win32-mingw.bat  :: single-file Win32 app, MinGW-w64
build\build-win32-msvc.bat   :: single-file Win32 app, Developer Command Prompt
build\build-native.bat       :: just tcscan.dll, the native scanner
```

Toolchains:

```bat
winget install Microsoft.DotNet.SDK.9
winget install BrechtSanders.WinLibs.POSIX.UCRT     :: MinGW-w64, or use MSVC Build Tools
```

See **[[Building from Source]]** for output paths and the one publish trap worth knowing about.

## The console build

No build step at all. Double-click `src\batch\TempCleaner.bat`, or run it from a terminal.
It re-launches itself elevated, then gives you the same catalogue with tabs, tick boxes, size
scanning and progress bars.

## Administrator rights

All three builds ask for elevation on start. Without it they still run, but system locations
are skipped:

- `C:\Windows\Temp`
- `C:\Windows\SoftwareDistribution\Download` (Windows Update cache)
- `C:\ProgramData\Microsoft\Windows\WER`
- `C:\Windows\Logs`, `C:\Windows\Prefetch`

The WinUI app says so in a banner with a **Restart as administrator** button, so you can start
unelevated, look around, and elevate only if you decide to clean those rows.

## Uninstall

Delete the folder. The only thing left behind is your saved selection:

```
%APPDATA%\TempCleanerPro\
```

Delete that folder too and nothing of WinSweep remains on the machine.
