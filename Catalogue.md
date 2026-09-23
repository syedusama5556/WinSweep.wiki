# Catalogue

Every row WinSweep knows about, grouped the way the app groups them. Generated from
[`src/winui/Services/Catalog.cs`](https://github.com/syedusama5556/WinSweep/blob/main/src/winui/Services/Catalog.cs),
which is the single place a row is declared.

Risk levels are explained in **[[Risk Levels]]**. Sweep rows are explained in
**[[Project Sweeps]]**.

### Actions

| Action | Meaning |
|---|---|
| `Contents` | Empties the folder, keeps the folder itself |
| `Folder` | Deletes the folder |
| `Glob` | Deletes files matching a mask, recursively |
| `Sweep` | Finds generated project folders under the sweep root |
| `Command` | Runs a shell command |
| `RecycleBin` | Empties the Recycle Bin |
| `WinUpdate` | Stops the update services, clears downloads, starts them again |
| `Explorer` | Restarts Explorer and rebuilds the icon cache |
| `EventLogs` | Clears every Windows event log |

## Windows

| Row | Risk | Action | What happens |
|---|---|---|---|
| User TEMP files | 🟢 Safe | `Contents` | Everything your account dumped in TEMP. Files in use stay. |
| Windows TEMP files | 🟢 Safe | `Contents` | System scratch folder. Needs administrator rights. |
| Crash and memory dumps | 🟢 Safe | `Glob` | Kernel and app crash dumps. Only useful while debugging a crash. |
| Windows Error Reporting queue | 🟢 Safe | `Contents` | Queued and archived error reports waiting to be sent. |
| Explorer thumbnail and icon cache | 🟢 Safe | `Glob` | Rebuilt on demand. Explorer may hold some files open. |
| Windows internet cache | 🟢 Safe | `Contents` | INetCache. Close browsers and Store apps first. |
| GPU shader caches | 🟢 Safe | `Contents` | D3D, NVIDIA, AMD and Intel shader caches. Games rebuild them. |
| System icon and font caches | 🟢 Safe | `Contents` | Rebuilt at next sign-in. Icons may flicker once. |
| Empty Recycle Bin | 🟢 Safe | `RecycleBin` | Permanently removes everything currently in the bin. |
| Windows Update download cache | 🟡 Care | `WinUpdate` | Stops wuauserv and BITS, clears downloads, starts them again. |
| Delivery Optimization cache | 🟡 Care | `Contents` | Peer update cache. Windows refills it when it needs to. |
| Prefetch data | 🟡 Care | `Contents` | First launch of each app gets slower until Windows relearns. |
| Recent items and jump lists | 🟡 Care | `Contents` | Clears your recent file history in Explorer and the taskbar. |
| Windows.old previous install | 🔴 Risk | `Folder` | Removes the rollback copy of your previous Windows version. No going back. |

## Browsers

| Row | Risk | Action | What happens |
|---|---|---|---|
| Edge cache | 🟢 Safe | `Contents` | HTTP, code, GPU and media cache. Close the browser first. Logins stay. |
| Chrome cache | 🟢 Safe | `Contents` | HTTP, code, GPU and media cache. Close the browser first. Logins stay. |
| Brave cache | 🟢 Safe | `Contents` | HTTP, code, GPU and media cache. Close the browser first. Logins stay. |
| Vivaldi cache | 🟢 Safe | `Contents` | HTTP, code, GPU and media cache. Close the browser first. Logins stay. |
| Opera cache | 🟢 Safe | `Contents` | HTTP, code, GPU and media cache. Close the browser first. Logins stay. |
| Opera GX cache | 🟢 Safe | `Contents` | HTTP, code, GPU and media cache. Close the browser first. Logins stay. |
| Firefox profile caches | 🟢 Safe | `Glob` | Cache entries inside every Firefox profile. |
| Legacy WebCache logs | 🟡 Care | `Glob` | Old Internet Explorer and WinINet log files. |


> The six Chromium browsers are declared from one list in the source, so Edge, Chrome, Brave,
> Vivaldi, Opera and Opera GX all get the same treatment: HTTP cache, code cache, GPU cache,
> media cache and service worker storage. Cookies, history, passwords and extensions are never
> touched.

## Developer

| Row | Risk | Action | What happens |
|---|---|---|---|
| Gradle build cache and transforms | 🟢 Safe | `Contents` | Rebuilt on the next Gradle build. |
| Gradle daemon and native cache | 🟡 Care | `Contents` | Stop running Gradle daemons first. |
| Gradle whole caches folder | 🔴 Risk | `Contents` | Every dependency is downloaded again on the next build. |
| Android SDK and build cache | 🟢 Safe | `Contents` | SDK downloads and the legacy build cache. |
| JetBrains and Android Studio caches | 🟡 Care | `Contents` | Indexes rebuild on the next IDE start, which takes a while. |
| VS Code caches and workspace storage | 🟢 Safe | `Contents` | Close VS Code first. Settings and extensions are untouched. |
| Visual Studio local cache | 🟡 Care | `Contents` | Component model cache and telemetry spool. |
| npm cache | 🟢 Safe | `Contents` | npm refills this by itself. |
| Yarn cache | 🟢 Safe | `Contents` | Packages are downloaded again on the next install. |
| pnpm store | 🟢 Safe | `Contents` | Packages are downloaded again on the next install. |
| Python pip cache | 🟢 Safe | `Contents` | Same effect as pip cache purge. |
| NuGet http cache | 🟢 Safe | `Contents` | Package downloads are repeated, restore still works. |
| Go build cache | 🟢 Safe | `Contents` | Same effect as go clean -cache. |
| Cargo registry cache and sources | 🟢 Safe | `Contents` | Crates are downloaded again on the next build. |
| Dart and Flutter pub cache | 🟡 Care | `Contents` | Packages are downloaded again. Run flutter pub get afterwards. |
| Maven local repository | 🔴 Risk | `Contents` | Every dependency is downloaded again, which can take a long time. |
| Unity and Unreal derived caches | 🟢 Safe | `Contents` | Assets and shaders are regenerated on the next open. |
| Docker dangling build cache prune | 🟡 Care | `Command` | Runs docker builder prune -f. Docker must be running. |
| Project __pycache__ folders | 🟢 Safe | `Sweep` | Searches the sweep root. Python recreates these automatically. |
| Project pytest, mypy and ruff caches | 🟢 Safe | `Sweep` | Searches the sweep root. Tools recreate these automatically. |
| Project build output folders | 🟡 Care | `Sweep` | Only folders next to pubspec.yaml, build.gradle or CMakeLists.txt. |
| Project .NET bin and obj folders | 🟡 Care | `Sweep` | Only folders next to a .csproj, .fsproj or .vbproj file. |
| Project .gradle and .dart_tool folders | 🟡 Care | `Sweep` | Only folders inside a real Gradle or Flutter project. |
| Project node_modules folders | 🔴 Risk | `Sweep` | Only next to package.json. Reinstall with npm, yarn or pnpm afterwards. |
| Project Rust target folders | 🔴 Risk | `Sweep` | Only next to Cargo.toml. The next build is a full rebuild. |

## Apps and Games

| Row | Risk | Action | What happens |
|---|---|---|---|
| Discord cache | 🟢 Safe | `Contents` | Close Discord first. |
| Spotify cache | 🟢 Safe | `Contents` | Offline downloads are removed and can be re-synced. |
| Teams cache | 🟢 Safe | `Contents` | Classic and new Teams. You stay signed in. |
| Slack cache | 🟢 Safe | `Contents` | Close Slack first. |
| Zoom cache | 🟢 Safe | `Contents` | Close Zoom first. |
| Steam shader cache and part downloads | 🟢 Safe | `Contents` | Shaders rebuild. Unfinished downloads restart. |
| Epic Games web cache and logs | 🟢 Safe | `Contents` | Launcher rebuilds these at startup. |
| Battle.net and EA cache | 🟢 Safe | `Contents` | Launchers rebuild these at startup. |
| Adobe media cache | 🟢 Safe | `Contents` | Premiere and After Effects re-conform media as needed. |
| Office document cache | 🟡 Care | `Contents` | Unsynced Office edits can be lost. Close Office apps first. |
| Telegram and WhatsApp media cache | 🟡 Care | `Contents` | Downloaded chat media is fetched again when you open it. |

## Logs and Network

| Row | Risk | Action | What happens |
|---|---|---|---|
| Windows setup and CBS logs | 🟢 Safe | `Glob` | Servicing logs. Only useful when diagnosing a failed update. |
| Windows Defender logs | 🟢 Safe | `Glob` | Scan history log files. Detection history stays intact. |
| WebCache and INetCache logs | 🟢 Safe | `Glob` | Transaction logs left by WinINet. |
| DISM logs | 🟢 Safe | `Glob` | Component servicing logs. |
| Flush DNS resolver cache | 🟢 Safe | `Command` | Fixes stale DNS answers. No downside. |
| Flush ARP cache | 🟡 Care | `Command` | Briefly interrupts local network traffic. |
| Release and renew IP address | 🟡 Care | `Command` | Drops your connection for a few seconds. |
| Reset Winsock catalog | 🔴 Risk | `Command` | Requires a reboot and resets network layered providers. |
| Clear all Windows event logs | 🔴 Risk | `EventLogs` | Erases the audit trail on this machine. Cannot be undone. |

## Maintenance

| Row | Risk | Action | What happens |
|---|---|---|---|
| Create system restore point | 🟢 Safe | `Command` | Do this before a deep clean if System Protection is on. |
| Run Disk Cleanup preset 50 | 🟢 Safe | `Command` | Run cleanmgr /sageset:50 once to choose what this clears. |
| DISM component store cleanup | 🟡 Care | `Command` | Slow. Removes superseded component versions permanently. |
| Optimize and TRIM system drive | 🟡 Care | `Command` | Runs defrag /O on the system drive. |
| Restart Explorer and rebuild icon cache | 🟢 Safe | `Explorer` | Closes all Explorer windows and starts it again. |


