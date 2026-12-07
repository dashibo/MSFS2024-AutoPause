# TOD Pause

An EFB tablet app for Microsoft Flight Simulator 2024 that pauses the sim before your top of descent - so you can leave a long flight running and be back for the descent and landing.

![TOD Pause](docs/images/TODPause-00-cover.png)

## Features
- Pauses at the top of descent, X minutes or X nm before it, or X nm before any airport or waypoint.
- Flight plan from the in-game EFB / World Map or from SimBrief (SimBrief TOD or a 3-degree calculation).
- Waypoint not on your route? Pick it from the 5 nearest matches worldwide.
- Extra pauses while armed: autopilot off, altitude off by more than 500 ft, low fuel, stall / overspeed warning.
- Pause at a clock time (07:30) or after a duration (4:00 h).
- A message to your phone when it pauses - free via ntfy, no account.
- Sim rate back to 1x shortly before the pause point.
- Runs in the background: the tablet can stay closed. One ARM = one pause.
- Arm and watch it from your phone, tablet or a browser too.

| | |
|---|---|
| ![Pause point](docs/images/TODPause-01-pause.png) | ![Before any fix](docs/images/TODPause-02-target.png) |
| ![Sim paused](docs/images/TODPause-03-paused.png) | ![Settings](docs/images/TODPause-04-settings.png) |

## Requirements
- Microsoft Flight Simulator 2024 (Microsoft Store or Steam)
- Windows 10 or 11 (for phone, tablet and browser: BusTie-Link, installed by the setup)
- Optional: a SimBrief account; the free ntfy app for phone messages

## Installation
1. Download `TODPause-Setup.exe` from [Releases](../../releases/latest).
2. Run it and pick your Community folder. It also installs BusTie-Link if needed.
3. Start the sim: open the EFB tablet in the cockpit - TOD Pause is in the app list.

Windows may warn about an unknown publisher (the setup is not signed): "More info" - "Run anyway".

## Phone, tablet and browser
BusTie-Link, a small Windows program that comes with the setup, shows TOD Pause on your phone, tablet or in a browser on your home network: scan the QR code in its window. More: [BusTie-Link](https://github.com/dashibo/BusTie-Link-releases).

## Updates
BusTie-Link checks for updates (you decide when to install). Changes: [CHANGELOG](CHANGELOG.md).

## Good to know
- If your aircraft has its own "pause at TOD" option, switch it off, or it will pause first.
- Add-on aircraft with their own systems may not report autopilot or fuel the standard way - test the extra pauses with your aircraft first.
- ntfy topics are public: anyone who knows your topic can read the messages. Keep the random topic private.

## Feedback
Please report how your flights went, and any problem: [GitHub Issues](../../issues).

## Support
Freeware by kobiwaldi. If you like it: [ko-fi.com/devnull53891](https://ko-fi.com/devnull53891)

## Disclaimer
Not affiliated with Microsoft, Asobo, Navigraph / SimBrief or ntfy. Use at your own risk; for flight simulation only.
