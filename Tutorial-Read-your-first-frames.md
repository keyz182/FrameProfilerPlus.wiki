# Tutorial: read your first frames

In this tutorial you turn on Frame Profiler Plus, capture some frames, and read the Groups tab. It takes about ten minutes. You need RimWorld 1.7 with Harmony and Frame Profiler Plus installed.

## 1. Turn on the features

1. Start the game and open Options, then Mod settings, then Frame Profiler Plus.
2. Tick **Harmony attribution (restart required)**.
3. Tick **Per-tick grouping (restart required)**.
4. Close the window and restart the game.

The settings window looks like this when every feature is on.

![The Frame Profiler Plus settings window](images/settings.png)

## 2. Start a colony and open the profiler

1. Load a save, or start a new colony.
2. Turn on Dev mode in the options.
3. Open Debug actions, then General, then Frame profiler.
4. Let the game run at normal speed or faster. Do not pause it.

The profiler window starts to capture frames when it opens. It stops when you close it. Wait about 30 seconds.

## 3. Open the Groups tab

1. Under the timeline, select the **Groups** tab.
2. Look at the first row. It reads **Things** with a number in brackets. That number is how many ThingDefs ticked in the frames you selected.
3. Look at the rows below it. Each row is one ThingDef, for example `Human`. The slowest groups are at the top.

![The Groups tab, with one row per ThingDef](images/groups-tab.png)

Read one row from left to right:

- **µs/tick** is the time that group used in one game tick.
- **calls/tick** is how many times it ran in one tick.
- The detail on the right shows the owner mod, the 95th percentile (p95) and the worst frame.

## 4. Jump to a slow frame

1. Right-click the first group row.
2. Choose **Jump to worst frame**.

The profiler selects that frame. The Groups tab now shows only that frame. The group is much slower there than its average.

![The profiler after the jump: one frame is selected](images/groups-jump-to-frame.png)

## 5. Look at the patches

1. Select the **Patches** tab.
2. Look at the rows. Each mod with Harmony patches has a row. Its patches are below it.

![The Patches tab](images/patches-tab.png)

## What you did

You turned on two features, captured frames, and read tick time per ThingDef. You also found the frame where one group was slowest.

## Next steps

- Solve a task: [How to find which mod's patch is slow](How-to-find-which-mods-patch-is-slow).
- Learn how the numbers work: [Self time, per-tick figures and overlapping groups](Explanation-Self-time-and-groups).
