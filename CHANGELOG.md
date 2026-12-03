# Changelog

## 0.7.1 beta

- "Keep time of day" is now **off by default**: setting the clock back makes MSFS leave Live time (and most likely live weather). Older settings are switched off once.
- Clearer label and README text for this option.

## 0.7.0 beta

- **Phone notification** via ntfy.sh (free, no account): a message when the sim is paused, an urgent one if the pause failed. Works with the tablet closed.

## 0.6.x beta

- **Extra pauses** (optional, while armed): autopilot off, altitude off by more than 500 ft, low fuel, stall / overspeed warning.
- **Pause at a time** ("at 07:30" or "after 4:00 h").
- Sim rate is set back to 1x shortly before the pause point.
- Pause time shown in your local time (sim rate included).
- New dark look.
- SimBrief plans are kept for the current sim session only (Unload button).

## 0.5.x beta

- **Now an EFB tablet app** - the toolbar button is gone.
- ARM / DISARM: one ARM = one pause, unpausing disarms. Pauses even if the point is already passed when you press ARM, also on the ground.

## 0.4.x beta

- **SimBrief** support: load your latest OFP by Pilot ID; SimBrief TOD or 3-degree calculation.
- New pause mode **Before fix**: X nm before an airport or waypoint; pick from the 5 nearest matches when the name is ambiguous.
- Package folder renamed to `kobiwaldi-tod` (delete the old `wilem35-tod-pause`).

## 0.2.0 beta

- First public beta: toolbar panel, pause at / minutes / nm before TOD (3-degree estimate).
