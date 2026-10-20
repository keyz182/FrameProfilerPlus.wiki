# Reference: settings

Open Options, then Mod settings, then Frame Profiler Plus. Every setting is off by default, except Time job drivers, Time comps, Most methods timed at once and Label ceiling, which have the values shown. A setting marked "yes" in the Restart column takes effect after a game restart.

![The settings window](images/settings.png)

| Setting | Default | Restart | Shown when | What it does |
|---|---|---|---|---|
| Harmony attribution | off | yes | always | Times each Harmony prefix, postfix and finalizer (`H:` rows) and each patched method as a whole (`P:` rows). |
| Time calls added by transpilers | off | yes | Harmony attribution is on | Times calls that a foreign transpiler added or retargeted (`T:` rows). Needs Harmony attribution. |
| Extended method coverage | off | yes | always | Turns on the Coverage tab, its row-menu actions and the `X:` rows. |
| Apply coverage targets at startup | off | acts at each start | Extended coverage is on | Times the saved targets when the game has loaded. |
| Most methods timed at once | 2000 | no | Extended coverage is on | Upper limit for one Apply. The slider runs from 100 to 5000. |
| Per-tick grouping | off | yes | always | Times each thing's tick while the profiler captures. Turns on the Groups tab. |
| Time job drivers | on | yes | Per-tick grouping is on | Adds job driver groups to the Groups tab. |
| Time comps | on | yes | Per-tick grouping is on | Adds comp groups to the Groups tab. |
| Label ceiling | 60000 | no | always | Stops new profiler labels at this count. The slider runs from 1000 to 60000. |

## Costs

These figures were measured in this project. A cost that is not listed was not measured.

| Setting | Measured cost |
|---|---|
| Harmony attribution | About 2 % of idle frame time on a 94-mod list, within measurement noise. |
| Time calls added by transpilers | Not measured on its own. A 449-mod list booted in 95 seconds with both attribution settings on. |
| Apply coverage targets at startup | About 0.66 ms per method. 500 methods took 329 ms. |
| Per-tick grouping | About 51 ns for each timed call, in a microbenchmark. It is not a full-game figure. |

Costs apply only while the profiler captures, except for the startup and boot costs.

## Saved data

The settings file is `Mod_FrameProfilerPlus_FrameProfilerPlusMod.xml` in the game's `Config` folder. The coverage targets are saved there too.

## See also

- [Coverage targets](Reference-Coverage-targets)
- [Limits](Reference-Limits)
