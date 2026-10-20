# How to find which mod's patch is slow

Use this guide when the frame is slow and you suspect a Harmony patch.

## Before you start

- Turn on **Harmony attribution** in the mod settings, then restart the game. See [Settings](Reference-Settings).
- Load the colony and open the Frame Profiler. It captures while the window is open.

## Steps

1. Let the game run unpaused for about 30 seconds.
2. Select the **Patches** tab.
3. Find the mod with the highest total at the top. Each mod row adds up the time of its patches.
4. Read the rows below the mod. Each row is one patch call. The label shows the kind: prefix, postfix or finalizer.

![The Patches tab, with one mod and its patches](images/patches-tab.png)

5. To see the patches on one method, select the **CPU** tab. Find the `P:` row for that method. The `H:` rows inside it are the patch calls.

![The CPU tab with the Detail column on the right](images/cpu-tab.png)
6. To see which mods patch a method, right-click a `P:`, `H:` or `X:` row. Choose **Show Harmony patches**.

## Check the result

The mod at the top of the Patches tab is the one that uses the most patch time in the frames you selected.

A row that reads **muted** records nothing. The mod total is then too low. See [Why a row reads muted](Explanation-Why-a-row-reads-muted).

## See also

- [Tabs, columns and row prefixes](Reference-Tabs-and-rows)
- [How attribution works](Explanation-How-attribution-works)
