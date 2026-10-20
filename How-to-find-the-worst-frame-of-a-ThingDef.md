# How to find the worst frame of a ThingDef

Use this guide when a ThingDef causes a spike that the average hides.

## Before you start

- Turn on **Per-tick grouping** in the mod settings, then restart the game.
- Open the Frame Profiler, let the game run unpaused, and select the **Groups** tab.

## Steps

1. Find the ThingDef row. Compare the p95 and the worst value in the detail column with the µs/tick value. A large gap means the cost comes in short spikes.

![The Groups tab](images/groups-tab.png)

2. Right-click the row.
3. Choose **Jump to worst frame**. The profiler selects that frame.
4. To see which things were slowest in that frame, right-click the row again. Choose **Show the slowest calls in that frame**.
5. Read the list. Each line shows the thing, its ID number and its time. A thing that has left the map reads "gone or off the map".

![One frame selected after the jump](images/groups-jump-to-frame.png)

## Check the result

The Groups tab now shows only the selected frame. The group's time is its time in that frame.

If the message says the frame has left the profiler history, the frame is too old. The Groups tab keeps about 1,200 frames. Capture again and repeat the steps.

## See also

- [Self time, per-tick figures and overlapping groups](Explanation-Self-time-and-groups)
- [Tabs, columns and row prefixes](Reference-Tabs-and-rows)
