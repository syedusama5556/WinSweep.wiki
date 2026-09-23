# Project Sweeps

Generated folders are where a developer's disk actually goes: `node_modules`, `build`, `obj`,
`target`. They are also the easiest thing for a cleaner to get catastrophically wrong, because
their names are ordinary English words.

WinSweep only deletes one when a **real project marker sits beside it**.

## The rules

| Folder | Required neighbour |
|---|---|
| `node_modules` | `package.json` |
| `build` | `pubspec.yaml`, `build.gradle`, `build.gradle.kts` or `CMakeLists.txt` |
| `.dart_tool` | `pubspec.yaml` |
| `.gradle` | `settings.gradle`, `settings.gradle.kts`, `build.gradle` or `build.gradle.kts` |
| `target` | `Cargo.toml` |
| `bin`, `obj` | a `.csproj`, `.fsproj` or `.vbproj` file |
| `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache` | none — these names are unambiguous |

So `D:\Photos\build\` survives, because there is no `build.gradle` next to it.
`D:\code\my-app\build\` does not, because there is.

## The sweep root

Set it on the **Developer** page or in **Settings**. It defaults to your user profile.

Point it at your code folder — `D:\code`, `E:\projects` — and sweeps get both faster and
safer, because the walk never leaves that tree.

Changing the root clears the measured sizes of every sweep row, since they no longer describe
the same thing.

## What is never entered

These directories are skipped outright during a sweep, at any depth:

```
Windows          WinSxS          Program Files     Program Files (x86)
ProgramData      $Recycle.Bin    System Volume Information
Recovery         .git            .svn
```

Reparse points — junctions and symlinks — are skipped too, so a link cannot redirect the sweep
into `C:\Windows` or loop it forever.

A folder that matches is **not descended into**: WinSweep records it and moves on. There is no
point walking into a tree that is about to be deleted, and it keeps a 200,000-file
`node_modules` from costing anything to enumerate.

## Where the work happens

Finding candidates is native. `tc_find_dirs` in
[`src/native/tcscan.cpp`](https://github.com/syedusama5556/WinSweep/blob/main/src/native/tcscan.cpp)
walks the tree with `FindFirstFileEx` and returns matches by name; the marker check then runs
in managed code, on the handful of folders that actually matched. Cheap check, small input.

See **[[Architecture]]** for why the split is that way round.

## Reading the result

Sweep rows measure like any other row. `Project node_modules folders — 12.4 GB` means the sum
of every qualifying `node_modules` under your sweep root.

If a sweep reports `0 B` after measuring, nothing under the root qualified. The usual reason
is that the root points somewhere other than your code.
