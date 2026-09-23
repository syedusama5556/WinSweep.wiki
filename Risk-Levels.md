# Risk Levels

Every row carries one of three labels. They are promises about consequence, not vague severity
scores.

## 🟢 Safe

Regenerated automatically. Nothing you own is lost, nothing you have to redo.

Examples: TEMP files, thumbnail cache, shader caches, browser HTTP cache, npm and pip caches,
`__pycache__` folders.

The worst case is a cold cache: the next launch or the next build repopulates it without
asking you anything.

## 🟡 Care

Harmless, but there is a visible side effect. The row's description always says which one.

| Row | The side effect |
|---|---|
| Prefetch data | First launch of each app is slower until Windows relearns |
| Recent items and jump lists | Your recent file history in Explorer and the taskbar is gone |
| JetBrains and Android Studio caches | Indexes rebuild on the next IDE start, which takes a while |
| Office document cache | Unsynced Office edits can be lost, so close Office first |
| Dart and Flutter pub cache | Packages download again, run `flutter pub get` afterwards |
| Release and renew IP address | Your connection drops for a few seconds |
| Telegram and WhatsApp media cache | Chat media is fetched again when you open it |

Included in the **Standard set** preset. Nothing here loses data you cannot get back, but you
will notice it happened.

## 🔴 Risk

Forces long rebuilds or downloads, erases an audit trail, or needs a reboot.

| Row | Why it is Risk |
|---|---|
| Windows.old previous install | Removes the rollback copy of your previous Windows version. No going back |
| Gradle whole caches folder | Every dependency is downloaded again on the next build |
| Maven local repository | Same, and `.m2` is usually the biggest and slowest to rebuild |
| Project `node_modules` folders | Reinstall with npm, yarn or pnpm before those projects build |
| Project Rust `target` folders | The next `cargo build` is a full rebuild |
| Reset Winsock catalog | Resets network layered providers and needs a reboot |
| Clear all Windows event logs | Erases the machine's audit trail permanently |

Risk rows are treated differently everywhere in the app:

- No preset ticks them except **Deep set**.
- **Tick all here** skips them, always.
- The confirmation dialog lists every ticked Risk row by name before anything starts.

## What the labels do not cover

The labels describe consequence, not permission. A row can be Safe and still fail because a
file is open — Chrome holds its own cache, Explorer holds thumbnails. WinSweep skips what is
locked rather than forcing it, and the summary reports what was actually freed.

## Choosing a preset

| You want | Use |
|---|---|
| Space back, zero surprises | Safe set |
| A monthly clean-out | Standard set |
| Maximum space on a full disk, rebuilds accepted | Deep set, then review each Risk row |
