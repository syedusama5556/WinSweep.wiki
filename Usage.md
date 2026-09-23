# Usage

## The loop

1. **Pick a category** in the left pane. The badge shows how many rows are ticked there.
2. **Tick rows**, or apply a preset.
3. **Measure sizes** — everything, or *Measure this category* for just the page you are on.
4. **Clean selected.** Confirm, watch the progress, read the summary.

Nothing reads the disk until step 3. Nothing deletes until step 4 is confirmed.

![Developer category](https://raw.githubusercontent.com/syedusama5556/WinSweep/main/docs/screenshots/03-winui-developer.png)

## Presets

| Preset | Ticks | Use when |
|---|---|---|
| **Safe set** | Every 🟢 Safe row outside Maintenance | You want space back and no surprises |
| **Standard set** | Safe plus 🟡 Care | Monthly clean-out, you can live with a slow first launch |
| **Deep set** | Everything except Maintenance, including 🔴 Risk | You are reclaiming a full disk and accept rebuilds |
| **Untick all** | Nothing | Starting from scratch |

Maintenance rows are never ticked by a preset. They are one-shot tools (restore point, Disk
Cleanup, DISM, TRIM, Explorer restart), so you pick them deliberately.

**Tick all here** ticks every visible row on the current page *except* Risk rows. Risk stays a
deliberate, individual choice.

## Measuring

| Button | Scope | Typical time |
|---|---|---|
| **Measure sizes** | Every row in every category, including project sweeps | Seconds to a few minutes, depending on the sweep root |
| **Measure this category** | Only the page you are on | Usually under a second, browsers a few seconds |

Rows that run a tool rather than delete a folder show `tool` instead of a size: Empty Recycle
Bin, DNS flush, Disk Cleanup, DISM, Explorer restart, event logs.

**Stop** cancels mid-scan or mid-clean. It finishes the item in flight and then stops; nothing
is left half-deleted beyond that one entry.

## Filtering

The filter box searches both the row name and its description, on the current page. Typing
`gradle` on the Developer page narrows it to the Gradle rows; typing `download` finds rows
whose consequence mentions re-downloading.

## Cleaning

The confirmation dialog tells you three things before anything happens:

- how many rows are selected and how much has been measured so far,
- whether deletions go to the Recycle Bin or are permanent,
- every 🔴 Risk row by name, if any are ticked.

While it runs, the status line shows `[3 of 12] Chrome cache` and the path currently being
removed. When it finishes you get a summary listing what each row actually freed — not what
it promised.

> A row that freed nothing is reported as freeing nothing. Files held open by a running app
> are skipped rather than forced.

## Recycle Bin vs permanent

The toggle in the action bar switches between the two.

| Mode | Behaviour |
|---|---|
| **Delete permanently** (default) | Files are gone. Space is free immediately. |
| **Send to Recycle Bin** | Files are recoverable, but the space is not free until you empty the bin. |

Some locations refuse the Recycle Bin — system folders, and anything on a volume without a
bin. Those fall back to a direct delete, which is why the dialog states the mode rather than
promising an undo.

## Saved selections

Your ticks and the sweep root are written to:

```
%APPDATA%\TempCleanerPro\selection-winui.cfg   (WinUI app)
%APPDATA%\TempCleanerPro\selection.cfg         (Win32 app)
TempCleaner.cfg beside the script              (console)
```

The WinUI app saves on exit; **Settings → Save selection now** writes immediately. The Win32
app has a **Save selection** button, and the console build uses `c`.

## Console keys

| Key | Does |
|---|---|
| `1`–`73` | Toggle that row |
| `t1`–`t7` | Switch tab |
| `a` / `n` | Tick all in tab (except Risk) / untick all in tab |
| `p1` `p2` `p3` `p0` | Safe / Standard / Deep / clear |
| `s` | Scan sizes |
| `d` | Set the project sweep root |
| `c` | Save the selection |
| `r` | Run the cleanup |
| `q` | Quit |

![Console version](https://raw.githubusercontent.com/syedusama5556/WinSweep/main/docs/screenshots/07-batch-console.png)
