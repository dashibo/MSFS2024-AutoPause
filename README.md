# MSFS Auto-Pause Tool

A lightweight utility for Microsoft Flight Simulator (including MSFS 2024) that automatically pauses the simulation when your aircraft reaches a specified distance from a target, a defined waypoint, or when a countdown timer expires. Unlike the built-in "Active Pause", this tool performs a "Hard Pause" that completely halts the simulation's physics, fuel consumption, and sim-time.

## Key Features

- **Multiple Target Types**: Choose between Airport (ICAO), VOR/NDB, Fix/Intersection, Top of Descent (TOD), manual Lat/Long coordinates, or a countdown Timer.
- **SimBrief Integration**: Connect your SimBrief Pilot ID to resolve any fix, intersection, or TOD directly from your last filed flight plan.
- **Custom Distance**: Define exactly at how many nautical miles (NM) from the target the simulation should pause.
- **Countdown Timer**: Set a hours/minutes timer. The simulator pauses automatically when time runs out.
- **Hard Pause Technology**: Unlike the standard "Active Pause" in MSFS, this tool triggers a "Hard Pause" that completely halts physics and time progression.
- **Axes Freeze**: In addition to pausing, the tool freezes the aircraft's position, altitude, and attitude to prevent any data drift.
- **Real-Time Tracking**: Displays the current distance (NM) or remaining timer (HH:MM:SS) to the target.
- **Local Data Cache**: Airport and navaid databases are downloaded once and cached locally in the data folder next to the application.
- **Persistent Settings**: SimBrief Pilot ID and data source preference are saved in settings.json next to the application.
- **Manual Controls**: Quickly pause or resume the simulation with dedicated buttons.

## How to Use

1. **Launch the Simulator**: Ensure Microsoft Flight Simulator is running and you are in the cockpit.
2. **Start the Tool**: Run `MsfsAutoPauseTool.exe`. The status indicator will turn green once it connects to the sim.
3. **Configure the Target**:
   - Select a **Target Type** from the dropdown.
   - For Airport or VOR/NDB: enter the ICAO code or ident and choose a data source (SimBrief or OurAirports database).
   - For Fix/Intersection or TOD: enter your SimBrief Pilot ID in the SimBrief panel and click Load first.
   - For Timer: enter hours and minutes.
   - For Lat/Long: enter decimal coordinates directly.
   - Enter the **Pause Distance** in nautical miles (not required for Timer mode).
4. **Arm the Tool**: Click the **ARM** button.
5. **Auto-Pause**: Once the trigger condition is met, the simulation will automatically freeze and a notification will appear.
6. **Resume**: Use the unpause button in the tool or the simulator's own controls.

## Requirements

- Microsoft Flight Simulator (2020 or 2024)
- .NET 9.0 Runtime

## Logging

Logs and debug information are saved to `application.log` in the application directory.

## Changelog

v1.3.0
- Added Timer target type: set hours and minutes, simulator pauses when countdown reaches zero.
- Added Settings window (gear icon, top right) to change SimBrief Pilot ID, data source preference, and clear the local database cache.
- Fixed DataSourceDialog not showing the OurAirports option due to a layout clipping issue.

v1.2.0
- Added SimBrief integration via Pilot ID: load the last filed flight plan to resolve fixes, intersections, and Top of Descent.
- Added Fix/Intersection target type. Requires a SimBrief flight plan to be loaded (fixes are not in the OurAirports database).
- Added Top of Descent (TOD) target type. Coordinates are extracted automatically from the SimBrief navlog.
- Added data source selection dialog for Airport and VOR/NDB lookups: choose between SimBrief and OurAirports on a per-arm basis or save the preference permanently.
- Added AppSettings persistence (settings.json) stored next to the application executable.
- Added SimBriefService class for flight plan fetching and navlog parsing.

v1.1.0
- Added VOR/NDB target type using the OurAirports navaids.csv database.
- Added Lat/Long target type for manual decimal coordinate entry.
- Added Target Type selector to the main UI.
- Navigation databases (airports.csv, navaids.csv) are now cached in a data subfolder next to the application executable.
- Increased window height to accommodate new input fields.

v1.0.0
- Initial release.
- Airport lookup by ICAO code using the OurAirports airports.csv database.
- Hard pause via SimConnect (PAUSE_SET + FREEZE_LATITUDE_LONGITUDE_SET, FREEZE_ALTITUDE_SET, FREEZE_ATTITUDE_SET).
- Real-time distance display in nautical miles.
- Manual pause and unpause buttons.
- SimConnect status indicator.
