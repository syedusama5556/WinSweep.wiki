# Testing and CI

## The test suite

Two PowerShell scripts, no framework, runnable on any machine with the repo checked out.

```powershell
.\tests\Test-NativeScanner.ps1
.\tests\Test-Catalog.ps1
```

Each prints PASS/FAIL per check and exits non-zero if anything failed.

### `Test-NativeScanner.ps1`

Builds a temporary tree with known byte counts, then checks `tcscan.dll` against it:

- folder size matches the managed sum exactly,
- a `*.log` glob matches the managed sum exactly, recursively,
- missing paths return `0` instead of throwing,
- `tc_find_dirs` finds both a real `build` (next to `CMakeLists.txt`) and a decoy one, proving
  the native layer reports candidates and leaves the marker decision to the caller,
- a too-small buffer returns the required size as a negative count rather than overflowing.

The fixture is deleted afterwards, whatever happens.

### `Test-Catalog.ps1`

Parses all three catalogues and checks the shape of what they declare:

- at least 60 rows each,
- no duplicate row names inside a build,
- every risk label is one of the known three,
- every row lands in one of the six categories,
- every row has a real consequence string, not a stub,
- every path-based row actually has a target,
- the console build's `--validate` count matches the rows it prints,
- WinUI and Win32 stay within five rows of each other and share most row names.

That last pair is the one that catches real drift: add a target to one build, forget the
others, and CI says so.

## Workflows

### `ci.yml`

Runs on pushes to `main`, on pull requests, and on demand. Two jobs on `windows-latest`:

**build-and-test**
1. Locate Visual Studio with `vswhere`, call `vcvars64.bat`, build `tcscan.dll` and the Win32 app.
2. Build the WinUI app with .NET 9.
3. Assert the WinUI output contains `TempCleanerWinUI.exe`, `TempCleanerWinUI.pri`,
   `MainWindow.xbf`, `Pages\CategoryPage.xbf`, `Microsoft.UI.Xaml.dll` and `native\tcscan.dll`
   — the publish trap described in **[[Building from Source]]**, caught automatically.
4. Run both test scripts.
5. Upload the WinUI and Win32 builds as artifacts, kept 14 days.

**mingw**
Builds the native scanner and the Win32 app with g++ from MSYS2 and runs the native tests
again, so the MinGW path cannot quietly rot.

Documentation-only changes skip CI.

### `release.yml`

**The version comes from the app, not from a tag.** Bump `<Version>` in
`src/winui/TempCleanerWinUI.csproj`, match it in the Win32 and console builds (the version test
tells you if you missed one), and push to `main`.

A small `check` job reads that number, turns it into `v<version>`, and asks GitHub whether a
release already exists for it:

- no release yet → build and publish it,
- release exists → stop, nothing to do.

So ordinary pushes cost one quick job, and a version bump publishes a release on its own. The
manual trigger takes a `force` flag to rebuild and replace the current version's release.

It builds all three, runs the test suite, then packages:

| Asset | Contents |
|---|---|
| `WinSweep-WinUI-<version>-win-x64.zip` | The whole self-contained folder, plus README and LICENSE |
| `WinSweep-Win32-<version>.zip` | `TempCleanerPro.exe`, README, LICENSE |
| `WinSweep-Console-<version>.zip` | `TempCleaner.bat`, its icon, `Create-Shortcut.ps1`, README, LICENSE |
| `SHA256SUMS.txt` | Hashes for all three |

The workflow tags the commit itself, generates release notes with a download table,
verification command and the usual safety reminders, then publishes with `gh release create`
using `contents: write` and the built-in token. No third-party publishing action, no secrets to
configure.

## Running CI checks locally

```powershell
.\build\build-native.bat
.\build\build-win32-mingw.bat
.\build\build-winui.bat
.\tests\Test-NativeScanner.ps1
.\tests\Test-Catalog.ps1
```

## What is not tested

There are no UI tests and no end-to-end deletion test. Deleting real caches on a CI runner
proves nothing about your machine, and mocking the filesystem would only test the mock. The
deletion path is kept honest by measuring before and after and reporting the difference, which
is visible every time you use the app.
