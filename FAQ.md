# FAQ

### Is it safe to run with everything ticked?

With **Safe set** or **Standard set**, yes. With **Deep set**, read the confirmation dialog: it
names every 🔴 Risk row, and those cost you rebuilds, downloads, or a reboot. See
**[[Risk Levels]]**.

### Will it log me out of websites?

No. Browser rows clear cache, code cache, GPU cache, media cache and service worker storage.
Cookies, history, passwords, bookmarks and extensions are never touched.

### Does it phone home?

No. There is no network code in any of the three builds, no telemetry, no update check.

### Does it run in the background?

No. No service, no scheduled task, no startup entry. It does nothing when it is not open, and
it does not even read the disk until you press **Measure sizes**.

### Why is the WinUI download 230 MB for a cleaner?

Because it carries its own .NET runtime and Windows App SDK, so it runs on a clean machine
with nothing installed. If that trade is wrong for you, the Win32 build is 230 KB and does the
same job with a plainer interface.

### What is the difference between the three builds?

Same catalogue, same safety model, different shells. WinUI is the daily driver. Win32 is for
old or locked-down machines. The console build is for servers, Safe Mode and remote sessions.

### Can I run it on a schedule?

Not from inside the app, by design — unattended deletion is how cleaners earn their bad
reputation. If you want it anyway, the console build is scriptable, and you can drive a saved
selection from Task Scheduler.

### Where does it store my selection?

`%APPDATA%\TempCleanerPro\`. Delete that folder to reset to defaults.

### Does it defragment or "optimize" my registry?

No. There is no registry cleaning here and there never will be. The Maintenance tab can run
TRIM through the built-in `defrag /O`, which is Windows' own tool.

### Why does a row show "tool" instead of a size?

That row runs something instead of deleting a folder — emptying the Recycle Bin, flushing DNS,
running Disk Cleanup, restarting Explorer. There is nothing to measure beforehand.

### Can I add my own cleanup targets?

Yes, and it is one function per build. See **[[Building from Source]]**.

### Does it work on Windows 7 or 8?

The Win32 and console builds do. The WinUI build needs Windows 10 1809 or newer.

### Is there an ARM64 build?

Not published yet. The WinUI project targets `x86;x64;ARM64`, so
`dotnet build src\winui -c Release -r win-arm64` produces one.

### How do I verify a download?

Every release includes `SHA256SUMS.txt`:

```powershell
Get-FileHash .\WinSweep-WinUI-v2.0.0-win-x64.zip -Algorithm SHA256
```

### Who made this?

infusiblecoder. The catalogue started from
[TempCleaner v1.5.0](https://github.com/prashant64bit/Temp-Cleaner) by Prashant Thakur and grew
from there. MIT licensed.
