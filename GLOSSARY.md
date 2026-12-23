# Screen Time

A personal macOS desktop app that shows how long this Mac was used each **Day** and which **Apps** took that time, read from the data macOS already records for its own Screen Time.

## Language

**Screen Time**:
The total **Usage** of this Mac in one **Day**, meant to match the figure in System Settings > Screen Time within a few minutes.
_Avoid_: uptime, active time, tiempo activo

**Usage**:
The time an **App** was in use on this Mac, counted the way macOS Screen Time counts it, so time with the screen locked or asleep does not count.
_Avoid_: focus time, runtime, open time

**App**:
A macOS application, identified by its **Bundle ID** and shown by its name and icon.
_Avoid_: program, process, application window

**Bundle ID**:
The reverse-DNS identifier of an **App**, such as `com.apple.Safari`; the only name macOS records for it, and what is shown when the **App** is no longer installed.
_Avoid_: app id, package name

**Day**:
A calendar day from local midnight to local midnight; **Usage** that crosses midnight is split between both **Days**.
_Avoid_: date, 24h period

**Selected Day**:
The **Day** whose **Screen Time** and per-**App** **Usage** the app is showing; today when the app opens, changed by picking a **Day** in the last-seven-days chart.
_Avoid_: current day, active day

**This Mac**:
The computer the app runs on; **Usage** from iPhones, iPads or other Macs synced through iCloud is out of scope.
_Avoid_: device, local device
