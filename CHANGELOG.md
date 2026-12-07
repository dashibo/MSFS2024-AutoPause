# Changelog

All notable changes to TOD Pause.

## [0.9.0] - Unreleased
### Added
- Arm, watch and change TOD Pause from your phone, tablet or a browser (BusTie-Link, comes with the setup).
- Ko-fi card: in the EFB a QR code to scan with your phone.
### Changed
- The setup now installs BusTie-Link as well; BusTie-Link checks for updates and shows a quiet note on SETTINGS.
- SETTINGS is shorter: the version and update section is gone.

## [0.8.0] - 2026-12-06
### Added
- Setup: finds your Community folder (Store and Steam), knows new install / update / reinstall, keeps your settings, waits while the sim runs; uninstall in Windows "Installed apps".
- Update check in the app.
- Grey buttons tell you why they cannot act now.
### Changed
- New clean look on the full width of the tablet: tiles with the time to the pause, your clock time and the distances; tabs PAUSE and SETTINGS.
### Fixed
- A pause time that passed while disarmed no longer pauses on a later ARM.
- A descent far before the top of descent (a step down from ATC) no longer pauses.
- A route fix that is already passed counts as reached.
- An extra pause switched on later no longer fires from what happened while it was off.
- SimBrief selected without a loaded plan now says so instead of using another plan.
- Time to the pause includes the sim rate going back to 1x; clock times are right across a daylight saving change.
- "Pausing..." while the sim confirms a pause.

## [0.7.1] - 2026-12-03
First release of TOD Pause, the EFB app that replaces the MSFS Auto-Pause Tool.
### Added
- Pause at the top of descent, minutes or miles before it, or miles before an airport or waypoint.
- Flight plan from the in-game EFB / World Map or from SimBrief; SimBrief TOD or 3-degree calculation.
- Waypoints off the route: pick from the 5 nearest matches.
- Extra pauses: autopilot off, altitude off by more than 500 ft, low fuel, stall / overspeed warning.
- Pause at a time; sim rate back to 1x before the pause point.
- Phone message via ntfy when the sim pauses (and an urgent one if it did not).
- "Keep time of day" (off by default): the clock goes back to the pause moment on unpause.

## [2.1 beta] - 2026-04-17
The earlier MSFS Auto-Pause Tool, a separate Windows program - replaced by TOD Pause.
### Added
- Pause at a distance from an airport, VOR / NDB, fix, top of descent or coordinates, or after a timer.
- SimBrief Pilot ID for fixes and top of descent.
