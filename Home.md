# Frame Profiler Plus

Frame Profiler Plus extends the RimWorld 1.7 Frame Profiler with Harmony patch timing, wider method coverage and per-tick groups. It works inside the vanilla profiler window.

Every feature is off by default. Each one needs a game restart after you change it.

All screenshots on this wiki come from a small test colony with a test mod. Your numbers will differ.

## Where to start

| You want to | Read |
|---|---|
| Try the mod for the first time | [Tutorial: read your first frames](Tutorial-Read-your-first-frames) |
| Solve a specific problem | The how-to guides below |
| Look up a setting, a row prefix or a target | The reference pages below |
| Understand why the numbers look the way they do | The explanation pages below |

## How-to guides

- [How to find which mod's patch is slow](How-to-find-which-mods-patch-is-slow)
- [How to time a method the profiler skips](How-to-time-a-method-the-profiler-skips)
- [How to find the worst frame of a ThingDef](How-to-find-the-worst-frame-of-a-ThingDef)
- [How to see what a transpiler added](How-to-see-what-a-transpiler-added)

## Reference

- [Settings](Reference-Settings)
- [Tabs, columns and row prefixes](Reference-Tabs-and-rows)
- [Coverage targets](Reference-Coverage-targets)
- [Limits](Reference-Limits)

## Explanation

- [How attribution works](Explanation-How-attribution-works)
- [Why a row reads muted](Explanation-Why-a-row-reads-muted)
- [Self time, per-tick figures and overlapping groups](Explanation-Self-time-and-groups)
- [Why a timed method can go unseen](Explanation-Inlining-and-unseen-methods)

## Requirements

- RimWorld 1.7, build 5005 or later.
- The Harmony mod (`brrainz.harmony`). Load Frame Profiler Plus directly after it.
