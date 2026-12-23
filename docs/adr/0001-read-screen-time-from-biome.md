# Read Screen Time from macOS Biome, not from our own tracker

Usage comes from the data macOS already records for its own Screen Time, in the Biome streams under `~/Library/Biome/streams/restricted/` (SEGB files), read with Full Disk Access. We chose it so the app has history from day one and its figures match System Settings > Screen Time, which is the goal. macOS offers no public API for app usage (DeviceActivity and FamilyControls are not available to a macOS app outside the App Store, and the ScreenTime framework only covers web usage).

## Considered Options

- **Our own tracker** (frontmost app via NSWorkspace, idle time, lock and sleep notifications): public APIs, no permission, but it starts empty, must run all the time, and would drift from the Settings figures.
- **knowledgeC.db** (`/app/usage`): older store, about four weeks of history, reported to miss whole days on recent macOS.

## Consequences

SEGB and the Biome streams are private and undocumented, so a macOS update can break reading them; the reading stays in the core crate, isolated from the GPUI app. The app needs Full Disk Access, inherited from the terminal that launches it while the app is for personal use.
