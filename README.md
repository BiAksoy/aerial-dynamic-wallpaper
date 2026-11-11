# Aerial Dynamic Wallpaper

[![Tests](https://github.com/BiAksoy/aerial-dynamic-wallpaper/actions/workflows/tests.yml/badge.svg)](https://github.com/BiAksoy/aerial-dynamic-wallpaper/actions/workflows/tests.yml)

![Tahoe aerial wallpapers at morning, day, evening and night](docs/hero.jpg)

Turns Apple's aerial wallpapers of one place at different times of day into
a single wallpaper that follows the sun on macOS 26 and 27. macOS switches
the frames itself, so nothing runs in the background, and because it works
from the sun's position where you are, the timing follows you when you
travel.

## Quick start

```sh
git clone https://github.com/BiAksoy/aerial-dynamic-wallpaper.git
cd aerial-dynamic-wallpaper
bin/aerial-install
```

This builds a dynamic HEIC in `~/Pictures/AerialWallpapers/` from the newest
pack your Mac has (Golden Gate on macOS 27, Tahoe on macOS 26) and sets it
on every display, for the Space each one is showing; other Spaces keep their
wallpaper unless "Show on all Spaces" is on in System Settings → Wallpaper.
Add `--no-set` to build it without changing your
wallpaper. Every command explains its options with `--help`.

## Requirements

- macOS 26 (Tahoe) or newer. The aerial videos do not need to be downloaded.
- Xcode Command Line Tools, for `swift`: `xcode-select --install` (about
  1 GB if you don't have them).
- Location Services on for "Setting Time Zone" or "System Customization"
  (System Settings → Privacy & Security → Location Services → System
  Services). Without a location, macOS places
  the sun as seen from the equator at your time zone's meridian, so sunrise
  and sunset land near 06:00 and 18:00 all year.

## Packs

| Pack | Frames |
|---|---|
| Golden Gate (macOS 27) | Day, Sunset, Evening, Night |
| Tahoe | Morning, Day, Evening, Night |
| Sequoia | Sunrise, Morning, Night |

```sh
bin/aerial-list                      # which packs this Mac has
bin/aerial-install --pack Tahoe
bin/aerial-install --pack "Golden Gate"
```

Sequoia has no evening clip, so its Morning frame stays up until sunset.
Packs are defined in `scenes.json`, and adding one takes a few lines; see
[docs/tuning.md](docs/tuning.md#adding-a-pack).

## Commands

| Command | What it does |
|---|---|
| `aerial-install` | Extracts the frames, builds the HEIC and sets it as the wallpaper |
| `aerial-list` | Lists the packs and whether this Mac has them; `--all` lists every aerial with its shot ID |
| `aerial-extract-frames` | Saves one poster frame per clip; a clip that is not downloaded costs a few MB, not the whole video |
| `aerial-build-dynamic` | Packs frames into a HEIC that switches with the sun or at set times; also takes your own images |
| `aerial-inspect` | Prints a HEIC's frames and schedule; `--timeline` shows when each frame will be on screen |
| `aerial-set-wallpaper` | Sets an image on every display |
| `aerial-live` | Keeps the moving aerial and makes it follow the sun (macOS 27, experimental) |

All of them live in `bin/`. `aerial-extract-frames` and `aerial-build-dynamic`
used to end in `.swift`; the old names still work.

## Your own images

```sh
bin/aerial-build-dynamic --images morning.png day.png evening.png night.png --out my-wallpaper.heic
bin/aerial-set-wallpaper my-wallpaper.heic
```

Use four photos of the same scene at sunrise, midday, sunset and night, all
the same size.

## Fixed clock times

```sh
bin/aerial-install --mode time
```

The frames then switch at fixed local times instead of with the sun, still
without a background process. The times come from the pack's `clock`
schedule; see [docs/tuning.md](docs/tuning.md#fixed-clock-times).

## Live video mode (macOS 27, experimental)

```sh
bin/aerial-live enable        # or: enable --pack Tahoe
bin/aerial-live status
bin/aerial-live disable       # removes everything enable wrote
```

This keeps the moving aerial, with the slow-motion video on the lock screen,
and has it follow the sun. It relies on two undocumented settings of macOS's
aerial extension and can stop working with any macOS update; last checked on
macOS 27.2. Read [docs/live-mode.md](docs/live-mode.md) before turning it on.

## Changing when frames switch

Each pack's schedule in `scenes.json` gives the sun altitude at which one
frame hands over to the next: Golden Gate's Day gives way to Sunset when the
sun drops to 10°, for example. Change a number and run `aerial-install`
again. [docs/tuning.md](docs/tuning.md) explains the format, useful
altitudes, and how to check a schedule before using it.

## How it works

1. `aerial-extract-frames` finds the pack's clips in the aerial manifest by
   their shot IDs and saves a poster frame of each. A downloaded clip is read
   from disk; any other is read from Apple's server, one frame at a time.
2. `aerial-build-dynamic` packs the frames into a HEIC with an
   `apple_desktop:solar` table that maps sun positions to frames. It is the
   format Apple introduced with Mojave's Dynamic Desktop.
3. macOS picks the frame for the sun's current position. Apple does not
   document how; [docs/solar-selection.md](docs/solar-selection.md) records
   the rule as measured.

## Uninstall

```sh
bin/aerial-live disable              # only if live mode is on
rm -rf ~/Pictures/AerialWallpapers
```

Then pick an Apple wallpaper in System Settings → Wallpaper and delete the
clone.

## Tests

```sh
tests/run
```

Checks everything that does not need Apple's videos: the generated solar and
clock tables, the timeline simulation, every pack in `scenes.json`, rejected
schedules and argument handling. It writes only to a temporary directory and
never sets the wallpaper. `tests/format` formats the Swift scripts with
swift-format, and `tests/format --check` only reports. CI runs `tests/run`,
`tests/format --check` and a typecheck in the Swift 6 language mode on every
push and pull request.

## Credits

- The clock mode and the Sequoia pack come from
  [rainhuang0220's fork](https://github.com/rainhuang0220/aerial-dynamic-wallpaper).
- The live mode's scheduler and settings were worked out by
  [pdfux](https://gist.github.com/pdfux/5659724021e584313c00b843312e909d).
- [`wallpapper`](https://github.com/mczachurski/wallpapper) and
  [`Equinox`](https://github.com/rlxone/Equinox) document the solar HEIC
  format in more detail.

## License

[MIT](LICENSE)
