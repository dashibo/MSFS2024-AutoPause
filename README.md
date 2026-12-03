TOD PAUSE  -  BETA 0.7.1  (Microsoft Flight Simulator 2024)
By kobiwaldi

WHAT IT DOES
Pauses the sim automatically before your top of descent (or a set distance
before an airport / waypoint), once per flight, so you can leave a long
flight running (overnight, at work) and come back in time for the descent
and landing. Unpause and carry on.

THIS IS A BETA
It has not yet paused a full real flight from start to finish. Please tell
kobiwaldi how it went.

INSTALL
1. Close the sim.
2. Unzip this file. Inside is a folder called  kobiwaldi-tod
3. Copy that whole folder into your Community folder.
   Store / Game Pass version, usually:
   C:\Users\<you>\AppData\Local\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\Packages\Community
   Steam version, usually:
   C:\Users\<you>\AppData\Roaming\Microsoft Flight Simulator 2024\Packages\Community
   (If you use an add-on manager, add the folder there instead.)
4. Start the sim. TOD Pause is an app on the aircraft's EFB tablet (open
   the tablet, then the app list). The pausing itself runs in the background,
   with or without the tablet open.

USE
1. Choose the flight plan source in the TOD Pause window:
   - In-game (EFB): a plan loaded in the World Map or the EFB flight planner.
     A plan typed only into a cockpit GPS/FMS is not seen.
   - SimBrief: enter your SimBrief Pilot ID (or username) and press Load.
     The latest OFP is fetched and kept until you press Unload or restart
     the sim (each sim start begins without a SimBrief plan; your Pilot ID is
     remembered). Press Load again after you generate a new OFP.
2. Top of descent (SimBrief plans only):
   - SimBrief TOD: the TOD point from your OFP's navlog (wind and aircraft
     performance included).
   - 3-degree calc: 300 ft per nm from cruise altitude down to the airport.
   In-game plans always use the 3-degree calculation.
3. Choose when it pauses: at TOD, a number of minutes before, a number of
   miles before, or "Before fix" - a number of miles before an airport (ICAO)
   or waypoint. Along the route if the fix is on it, else in a straight line.
   Waypoint names are not unique worldwide: for a waypoint that is not on
   your route, the window lists the 5 nearest matches (waypoints, VORs, NDBs)
   and you pick the right one. A single match is taken directly.
   Your choice is remembered.
   No Navigraph needed - the sim's own navigation data is used (or
   Navigraph's, if you have it installed).
4. Press ARM. From then on it pauses as soon as the pause point is reached -
   in flight or on the ground. If the point is already reached (or passed)
   when you press ARM, it pauses right away. DISARM switches it off.
5. Fly. You do NOT need to keep the tablet open - it works with it closed.
6. When it pauses, the aircraft and the rest of the sim stop. Unpause with
   your normal unpause control or the UNPAUSE button in the window.
   Unpausing disarms TOD Pause: one ARM = one pause. Press ARM again for the
   next one.

MORE REASONS TO PAUSE (all optional, only while armed)
- Also pause when ... (in flight only):
  - Autopilot disconnects (it was on for at least 10 s, then off for 3 s).
  - Altitude off by more than 500 ft: the aircraft held a level for a
    minute and then leaves it by more than 500 ft for 20 s, while the
    altitude set on the autopilot is still that level. Setting a new
    altitude on the autopilot (step climb, descent) does not trigger it.
  - Fuel below a set percentage of the tank capacity (default 10 %).
  - Stall or overspeed warning for 3 s.
- Pause at a time: "At" a clock time of your computer (e.g. 07:30) or
  "After" a duration (e.g. 4:00 h from now). Used once, then it switches
  itself off.
- Whichever comes first - pause point, a safety reason or the time - pauses.
- Add-on aircraft with their own systems (PMDG, Fenix, ...) may not report
  autopilot, autopilot altitude or fuel through the sim's standard values;
  test the safety pauses with your aircraft before relying on them.

PHONE NOTIFICATION (optional, free)
- TOD Pause can send a message to your phone (or PC browser) when it pauses
  the sim - and an urgent one if the sim did not pause. It uses ntfy.sh, a
  free push service; no account needed. Works with the tablet closed.
- Setup: in the window switch on "Message to my phone ...". A random topic
  (e.g. tod-k7x9q2m4p8w1z5r3) is created. Install the free "ntfy" app
  (Android / iPhone), tap +, enter exactly that topic, server ntfy.sh.
  Press Test in the window - the message should arrive within seconds.
- Android: in the ntfy app turn on "Instant delivery" for the topic and
  allow the app to run without battery optimisation, or messages may come
  late. iPhone: test once before relying on it.
- Privacy: ntfy.sh topics are public - anyone who knows the topic name can
  read the messages (route, distances, reason). Keep the random topic and
  do not share it. "New topic" creates a fresh one. Messages are kept on
  ntfy.sh for 12 hours. PAUSE NOW sends no message.

OPTIONS
- "Sim rate back to 1x shortly before the pause point" (on by default):
  if you fly with a raised sim rate, it is stepped back to 1x about
  5 sim minutes before the pause point.
- The window shows when the pause will happen on your computer's clock
  ("~06:40 your time"), with the sim rate taken into account.

GOOD TO KNOW
- If your aircraft has its own "pause at TOD" option (PMDG, iniBuilds and
  others do), switch that off, or it will pause first.
- While you change the pause point (typing an ident, stepping the distance)
  it waits about 3 seconds before pausing, so it does not stop on a value
  you are still typing. ARM always decides at once.
- If the aircraft starts its descent on its own before the pause point (for
  example VNAV a little earlier than the estimate), it pauses straight away.
- The sim clock keeps running while MSFS is paused. "Keep time of day"
  (switch in the window, OFF by default) sets the clock back to the moment
  TOD Pause paused when you unpause (to the minute), so your DEP/ARR times
  stay right. Note: setting the clock back makes MSFS leave "Live" mode -
  time and, as they share one setting, most likely weather are no longer
  live afterwards. If you fly with live weather, leave it off.
  Only pauses made by TOD Pause are set back, not your own (Esc, menu).
- "PAUSE NOW" pauses straight away, to check it works on your setup. It
  disarms on unpause as well.

LICENCE
Freeware - No Redistribution. Free to use; please do not re-upload it
anywhere. Share the original link instead.
