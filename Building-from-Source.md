# Building from Source

## Toolchains

| Build | Needs |
|---|---|
| WinUI 3 app | .NET SDK 9, plus a C++ compiler for the optional native scanner |
| Win32 app | MSVC (Developer Command Prompt) **or** MinGW-w64 |
| Native scanner | MSVC **or** MinGW-w64 |
| Console | nothing |

```bat
winget install Microsoft.DotNet.SDK.9
winget install BrechtSanders.WinLibs.POSIX.UCRT     :: MinGW-w64
```

## Scripts

Every script resolves its own paths, so it works from any working directory.

| Script | Produces |
|---|---|
| `build\build-winui.bat` | `src\winui\bin\Release\net9.0-windows10.0.26100.0\win-x64\TempCleanerWinUI.exe` (builds the native scanner first) |
| `build\build-native.bat` | `src\winui\native\tcscan.dll` |
| `build\build-win32-msvc.bat` | `dist\TempCleanerPro.exe` |
| `build\build-win32-mingw.bat` | `dist\TempCleanerPro.exe` |

`build-native.bat` prefers `cl.exe`, but only when `INCLUDE` is set — that is how it tells a
Developer Command Prompt from a bare `cl.exe` on `PATH`. Otherwise it falls back to `g++`.

## The publish trap

> Use `dotnet build`, **not** `dotnet publish`, for the WinUI app.

An unpackaged publish drops the app's own `resources.pri` and its compiled XAML (`.xbf`) files.
The exe then starts and immediately dies in `Microsoft.UI.Xaml.dll` with `0xc000027b`, which
looks like a WinUI bug and is not one.

`build\build-winui.bat` uses `dotnet build -c Release -r win-x64` for exactly this reason, and
`ci.yml` asserts that `TempCleanerWinUI.pri`, `MainWindow.xbf` and `Pages\CategoryPage.xbf`
exist in the output.

## Shipping the WinUI build

Ship the entire `win-x64` folder. It is self contained: around 230 MB, 500-odd files, runs on
a clean Windows 10 1809+ machine with nothing installed.

## Packaged builds and Developer Mode

The template supports `dotnet run` with a registered debug identity, but that path needs
Developer Mode enabled. The unpackaged configuration in `TempCleanerWinUI.csproj` avoids it:

```xml
<WindowsPackageType>None</WindowsPackageType>
<WindowsAppSDKSelfContained>true</WindowsAppSDKSelfContained>
<SelfContained>true</SelfContained>
<EnableMsixTooling>false</EnableMsixTooling>
```

## Adding a cleanup target

1. Add the row to `Catalog.Build()` in `src/winui/Services/Catalog.cs`.
2. Mirror it in `buildCatalogue()` in `src/win32/TempCleanerPro.cpp`.
3. Mirror it in `:define_items` in `src/batch/TempCleaner.bat`.
4. Run `tests\Test-Catalog.ps1`.

Write the consequence the way the rest of the catalogue does: what the user will notice, in
their words. *"Packages are downloaded again on the next install"*, not *"Clears package
cache"*.

Pick the risk level by what it costs to undo:

- regenerates itself → 🟢 Safe
- visible side effect, nothing lost → 🟡 Care
- long rebuild, lost history, or a reboot → 🔴 Risk

## Version numbers

`TempCleanerWinUI.csproj` carries `Version`, `Authors`, `Company` and `Copyright`, so the exe
reports them in its file properties. The release workflow passes `-p:Version=` from the tag.

The Win32 and console builds carry their version in `APP_VERSION` and the `title` line.
