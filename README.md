# TOD Pause (Beta) for Microsoft Flight Simulator 2024

**Pauses the sim automatically before your top of descent** - or a set distance before an airport or waypoint - so you can leave a long flight running (overnight, at work) and come back in time for the descent and landing. Unpause and carry on.

TOD Pause is an app on the aircraft's **EFB tablet**. The pausing itself runs in a background module, with or without the tablet open.

**[Download the latest release](https://github.com/dashibo/MSFS2024-AutoPause/releases/latest)** - current version: **0.7.1 beta**

> **Beta:** it has not yet paused every kind of flight from start to finish. Please report how it went (GitHub issue).

## Features

- **Flight plan** from the sim (World Map / EFB flight planner) or from **SimBrief** (Pilot ID or username).
- **Top of descent** from your SimBrief OFP (wind and performance included) or a 3-degree calculation (300 ft per nm).
- **Pause point:** at TOD, X minutes before TOD, X nm before TOD, or X nm **before a fix** (airport or waypoint). Ambiguous waypoint names: pick from the 5 nearest matches.
- **ARM / DISARM:** one ARM = one pause. If the point is already reached when you press ARM, it pauses right away - in flight or on the ground.
- **Extra pauses** (optional, while armed): autopilot disconnects, altitude off by more than 500 ft, fuel below X %, stall / overspeed warning.
- **Pause at a time:** at a clock time (e.g. 07:30) or after a duration (e.g. 4:00 h).
- **Sim rate** is set back to 1x shortly before the pause point.
- **Phone notification** via [ntfy.sh](https://ntfy.sh) (free, no account) when the sim is paused - and an urgent one if the pause failed.
- Shows when the pause will happen on your own clock ("~06:40 your time").

## Install

1. Close the sim.
2. Download the ZIP from the [latest release](https://github.com/dashibo/MSFS2024-AutoPause/releases/latest) and unzip it. Inside is a folder called `kobiwaldi-tod`.
3. Copy that whole folder into your **Community** folder:
   - Store / Game Pass: `C:\Users\<you>\AppData\Local\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\Packages\Community`
   - Steam: `C:\Users\<you>\AppData\Roaming\Microsoft Flight Simulator 2024\Packages\Community`
   - Or add it with your add-on manager.
4. Start the sim. Open the EFB tablet in the cockpit, then **TOD Pause** in the app list.

Updating from an older version: delete the old folder first. Version 0.2.0 used the folder `wilem35-tod-pause` - remove it.

## Use

1. **Flight plan:** choose *In-game (EFB)* or *SimBrief*. For SimBrief enter your Pilot ID and press **Load** (press Load again after a new OFP). A plan typed only into a cockpit GPS/FMS is not seen. SimBrief plans are kept for the current sim session only; your Pilot ID is remembered.
2. **Top of descent** (SimBrief only): *SimBrief TOD* or *3-degree calc*. In-game plans always use the 3-degree calculation.
3. **Pause:** *At TOD*, *Min before*, *NM before* or *Before fix*.
4. Press **ARM**. You do not need to keep the tablet open.
5. When it pauses, unpause with your normal control or the **UNPAUSE** button. Unpausing disarms TOD Pause - press ARM again for the next pause.

## Phone notification (optional)

1. In the TOD Pause window switch on **"Message to my phone ..."**. A random topic like `tod-k7x9q2m4p8w1z5r3` is created.
2. Install the free **ntfy** app ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iPhone](https://apps.apple.com/app/ntfy/id1625396347)), tap **+** and subscribe to exactly that topic (server ntfy.sh).
3. Press **Test** in the window - the message should arrive within seconds.

Tips:
- Android: turn on *Instant delivery* for the topic and switch off battery optimisation for the ntfy app.
- Night flights: allow ntfy in *Do not disturb*.
- **Privacy:** ntfy.sh topics are public - anyone who knows the topic can read the messages (reason, route, distances). Keep the random topic private. *New topic* creates a fresh one. ntfy.sh keeps messages for 12 hours. *PAUSE NOW* sends no message.

## Good to know

- If your aircraft has its own "pause at TOD" option (PMDG, iniBuilds, ...), switch it off, or it will pause first.
- Add-on aircraft with their own systems (PMDG, Fenix, ...) may not report autopilot or fuel through the sim's standard values - test the extra pauses with your aircraft first.
- If the aircraft starts its descent before the pause point (e.g. VNAV a little earlier than the estimate), it pauses straight away.
- While you change the pause point it waits about 3 seconds, so it does not pause on a value you are still typing. ARM always decides at once.
- **Keep time of day** (off by default): the sim clock keeps running while paused. This option sets the clock back to the pause moment when you unpause. Doing so makes MSFS leave *Live* time - and most likely live weather too. If you fly with live weather, leave it off.
- **PAUSE NOW** pauses at once, to check it works on your setup.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Licence

Freeware - no redistribution. Free to use; please do not re-upload it anywhere. Share the link to this page instead.

By kobiwaldi.
