# Schedules and packs

Everything here lives in `scenes.json`. After changing it, run
`bin/aerial-install` again to rebuild and set the wallpaper.

## Sun schedules

Each pack has two schedules, written in the order the frames appear, with
the sun altitude (in degrees above the horizon) at which one frame hands
over to the next:

```json
{
  "name": "Golden Gate",
  "clips": {
    "day": "GG_A_DAY",
    "sunset": "GG_A_SUNSET",
    "evening": "GG_A_EVENING",
    "night": "GG_A_NIGHT"
  },
  "rising": ["night", -3, "day"],
  "setting": ["day", 10, "sunset", -1, "evening", -9, "night"],
  "light": "day",
  "dark": "night"
}
```

`rising` covers the first half of the solar day, while the sun climbs: here
Night stays until the sun is 3° below the horizon, then Day takes over.
`setting` covers the second half: Day until the sun has dropped to 10°,
Sunset until it is 1° below the horizon, Evening until 9° below, then Night.
`light` and `dark` name the frames stored as the light and dark appearance
variants.

Useful altitudes:

| Altitude | What it looks like |
|---|---|
| 0° | Sunrise and sunset |
| -6° | End of civil twilight, streetlights on |
| -12° | End of nautical twilight, properly dark |

Because the schedule is written in sun altitudes, it does not depend on
latitude or hemisphere: a switch at 10° happens whenever the sun is at 10°
where you are. [solar-selection.md](solar-selection.md) records how macOS
picks a frame and how that was measured. The measurements were made with
the sun above the horizon, so the twilight switches rest on the same rule
without having been observed.

The `--images` mode uses a fixed four-frame schedule defined near the top of
`bin/aerial-build-dynamic`.

## Fixed clock times

`--mode time` writes a clock table (`apple_desktop:h24`) instead of a solar
one, and macOS switches frames at fixed local times. The times come from the
pack's `clock` schedule:

```json
"clock": ["night", "06:00", "day", "17:00", "sunset", "19:00", "evening", "21:00", "night"]
```

It reads like the sun schedules: frames in order, with the time each one
hands over to the next. The list starts and ends with the frame shown across
midnight. With `--images`, the times are 06:00 morning, 11:00 day, 17:00
evening and 21:00 night.

## Checking a schedule

`aerial-inspect` prints what a HEIC contains, and with `--timeline` it shows
when each frame will be on screen for a place (latitude, longitude in
degrees) and an optional date:

```sh
bin/aerial-inspect ~/Pictures/AerialWallpapers/GoldenGate-Dynamic.heic \
    --timeline 41.01,28.98 --date 2026-12-21
```

```
timeline: 2026-12-21 at 41.01, 28.98  (times in Europe/Istanbul)
        00:00  frame 1   (sun -68.2°)
        08:13  frame 0   (sun  -2.9°)
        16:27  frame 2   (sun  10.0°)
        17:40  frame 3   (sun  -1.0°)
        18:28  frame 1   (sun  -9.1°)
```

It works on any solar HEIC, including ones made with other tools, so it is
also a way to find out why a dynamic wallpaper switches when it does. Times
are within a few minutes; the simulation ignores atmospheric refraction.

## Adding a pack

A pack is a list of frames, each tied to an Apple aerial by its `shotID` in
the manifest, plus the schedules above. To add one, copy an entry in
`scenes.json` and change the shot IDs; `bin/aerial-list --all` prints every
aerial on your Mac with its shot ID. A pack does not have to stay within one
place, and it can have any number of frames.
