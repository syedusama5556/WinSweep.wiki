# Architecture

Three apps, one idea, deliberately duplicated rather than abstracted into a shared runtime —
because the whole point of the Win32 and console builds is that they carry no dependencies.

```
build/                       build scripts, path independent
src/
  winui/                     WinUI 3, C# 13, .NET 9, Windows App SDK 2.5
    Models/CleanItem.cs        one row: risk, action, targets, measured size
    Services/Catalog.cs        every row declared, in one file
    Services/Cleaner.cs        measuring and deleting, off the UI thread
    Services/NativeScanner.cs  P/Invoke wrapper, managed fallback
    Services/AppState.cs       selection, presets, saved config
    Pages/                     category, settings, help
    MainWindow.xaml(.cs)       nav, action bar, progress, dialogs
  win32/TempCleanerPro.cpp   single file, owner-drawn dark theme
  native/tcscan.cpp          FindFirstFileEx walker, built to tcscan.dll
  batch/TempCleaner.bat      console build, cmd plus one embedded PowerShell scanner
tests/                       PowerShell test suite
docs/screenshots/            images used by the README and this wiki
legacy/                      the earlier cleaners this catalogue grew out of
```

## One row, everywhere

A row is `(category, risk, action, name, consequence, targets)`. Adding a target means editing
exactly one function per build:

| Build | Function |
|---|---|
| WinUI | `Catalog.Build()` in `Services/Catalog.cs` |
| Win32 | `buildCatalogue()` in `TempCleanerPro.cpp` |
| Console | `:define_items` in `TempCleaner.bat` |

`tests/Test-Catalog.ps1` parses all three and fails the build if they drift apart in size, or
if any of them grows a duplicate row or an unknown risk label.

## Actions

`Contents`, `Folder`, `Glob`, `Sweep`, `Command`, `RecycleBin`, `WinUpdate`, `Explorer`,
`EventLogs`. The action decides both how a row is measured and how it is cleaned, which is why
tool rows show `tool` instead of a size — there is nothing to measure before running `cleanmgr`.

## The native scanner

Measuring dominates the runtime, and managed directory enumeration spends most of its time
allocating. `tcscan.dll` walks trees with `FindFirstFileEx`, `FindExInfoBasic` and
`FIND_FIRST_EX_LARGE_FETCH`, iteratively — a recursive walk blows the stack on deep
`node_modules` trees.

| Measurement | Native | Managed |
|---|---|---|
| 430 MB browser cache, warm | **41 ms** | 74 ms |
| `C:\Windows\Logs\*.log` | identical bytes | identical bytes |

Three exports:

```c
long long tc_folder_size(const wchar_t* path, const volatile long* cancel);
long long tc_glob_size  (const wchar_t* dir, const wchar_t* mask, const volatile long* cancel);
int       tc_find_dirs  (const wchar_t* root, const wchar_t* names,
                         wchar_t* out, int capacity, const volatile long* cancel);
```

`cancel` is a pointer to an int the walker polls between entries; the C# side pins one and
writes `1` when you press Stop, so cancellation reaches native code mid-walk.

`tc_find_dirs` returns candidates by name and leaves the marker check to the caller. That keeps
project-specific policy in one readable place instead of duplicating it in C++.

**The DLL is optional.** `NativeScanner.IsAvailable` probes it once; if it is missing, every
call falls back to the managed walk and the status line says so.

## Threading

Work never runs on the UI thread. Measuring uses `Parallel.ForEach` with 2–6 workers — enough
to overlap directory latency, few enough to avoid thrashing a spinning disk. Results are
marshalled back with `DispatcherQueue.TryEnqueue`, so sizes and the footer total update as
they land rather than in one jump at the end.

The Win32 build does the same with a `std::thread` and `PostMessage`.

## Deleting

- `Contents` enumerates children and removes them one at a time, reporting progress per entry,
  so a locked file costs you that file rather than the whole row.
- Permanent deletes use `Directory.Delete`/`DeleteFile`, falling back to `SHFileOperation`
  when a tree has something awkward in it.
- Recycle Bin mode always goes through `SHFileOperation` with `FOF_ALLOWUNDO`.
- Sizes are captured as entries are removed, so the reported total is what actually went.

## Why the WinUI build is unpackaged

`WindowsPackageType=None` plus `WindowsAppSDKSelfContained` and `SelfContained` produce a
folder that runs on a clean machine: no .NET install, no Windows App SDK runtime, no MSIX, no
Developer Mode. It costs about 230 MB on disk and buys "unzip and run".

See **[[Building from Source]]** for the publish trap that comes with it.
