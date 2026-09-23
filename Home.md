<img src="https://raw.githubusercontent.com/syedusama5556/WinSweep/main/docs/icons/winsweep-256.png" width="120" align="right" alt="WinSweep">

# WinSweep

**Pick what goes. Watch it go.**

A Windows cleaner that measures every cache before it touches it, says in plain English what
each row actually does, and never scans or deletes without a click.

| | |
|---|---|
| **Repository** | https://github.com/syedusama5556/WinSweep |
| **Developer** | infusiblecoder |
| **License** | MIT |
| **Builds** | WinUI 3 app · single-file Win32 app · console script |

![WinSweep](https://raw.githubusercontent.com/syedusama5556/WinSweep/main/docs/screenshots/01-winui-windows.png)

## Start here

- **[[Installation]]** — download or build, and what each build needs
- **[[Usage]]** — the four-step loop, presets, filters, saved selections
- **[[Catalogue]]** — every one of the ~72 rows, with its risk level and consequence
- **[[Risk Levels]]** — what Safe, Care and Risk actually promise
- **[[Project Sweeps]]** — how generated project folders are found without eating your data
- **[[Architecture]]** — how the three builds share one catalogue, and where the native scanner fits
- **[[Building from Source]]** — toolchains, scripts, and the publish trap to avoid
- **[[Testing and CI]]** — the test suite and what the workflows check
- **[[Troubleshooting]]** — elevation, locked files, missing DLL, zero-byte rows
- **[[FAQ]]**

## The short version

Most cleaners give you a checkbox named "Temporary files" and a progress bar you have to trust.
WinSweep inverts that:

1. **Sizes before commitment.** Each row is measured first, so `1.98 GB ready to reclaim` is
   a measurement. It measures again after cleaning and reports the real total freed.
2. **Consequences in plain English.** *"Indexes rebuild on the next IDE start, which takes a
   while"* — not *"Optimizes IDE storage"*.
3. **Three honest risk levels.** Risk rows are never ticked by a preset other than Deep, and
   the confirmation dialog names every one of them.
4. **Idle until asked.** No scan on launch, no telemetry, no network calls.
5. **Marker-aware sweeps.** `build` is deleted next to a `build.gradle`, never next to your
   holiday photos.

## What it will not do

- It will not run in the background, install a service, or add a startup entry.
- It will not phone home. There is no network code in any of the three builds.
- It will not delete anything you have not ticked, and it names every Risk row before it starts.
- It will not pretend. If a row is locked or empty, the summary says it freed nothing.
