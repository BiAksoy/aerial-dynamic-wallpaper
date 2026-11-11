# Live video mode

`aerial-install` produces a still wallpaper. On macOS 27 a pack can also stay
a live aerial, with the slow-motion video on the lock screen, and still follow
the sun: the aerial extension contains a solar scheduler that no shipped
aerial is configured to use.

```sh
bin/aerial-live enable        # or: enable --pack Tahoe
bin/aerial-live status        # schedule, and the clip on screen now
bin/aerial-live disable       # removes everything enable wrote
```

After `enable`, choose the pack in System Settings → Wallpaper (it is now a
single entry) and pick Automatic from its menu. If Automatic is already
shown, pick another variant first and then Automatic again.

## What enable does

It writes a copy of the aerial manifest in which the pack's clips are grouped
and carry solar anchors, generated from the same `rising` and `setting`
schedules the still wallpaper uses, and points the aerial extension at that
copy. `disable` removes the copy and the settings.

## Before you turn it on

- It depends on two undocumented settings of the aerial extension,
  `AerialManifestLocalPathOverride` and `AerialManifestForceLocal`, and can
  stop working with any macOS update. Last checked on macOS 27.2.
- While it is on, macOS does not refresh its list of aerials, so aerials
  added in a macOS update only appear after `disable`.
- The pack's videos must be downloaded (System Settings → Wallpaper, the
  cloud-arrow icon), and the pack must be exactly one Settings group, so
  packs mixed from different places only work as stills.
- It will not touch a manifest override that was set up by hand.
- A clip that is needed at more than one point of the day appears more than
  once in the pack's variant menu. The extra entries are hard links, not
  second downloads.

The scheduler and the two settings were worked out by
[pdfux](https://gist.github.com/pdfux/5659724021e584313c00b843312e909d).
