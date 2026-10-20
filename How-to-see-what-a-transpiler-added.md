# How to see what a transpiler added

Use this guide to find the time of calls that another mod's transpiler added or retargeted.

## Before you start

- Turn on **Harmony attribution**, then turn on **Time calls added by transpilers**. Restart the game. See [Settings](Reference-Settings).
- Open the Frame Profiler and let the game run unpaused for about 30 seconds.

## Steps

1. Select the **CPU** tab.
2. Find the `P:` row of the patched method. Expand it.
3. Look for rows that start with `T:`. The label shows the mod, the transpiler and the call it added.

![A call tree with P:, T:, H: and X: rows. The T: row is the transpiler's call.](images/cpu-call-tree.png)

4. To see the total per mod, select the **Patches** tab. The `T:` rows sit beside the `H:` rows.

![A T: row in the Patches tab](images/patches-tab.png)

## Check the result

A `T:` row has a time and a call count. The call is the one that the transpiler added or retargeted.

Inline IL that a transpiler adds is not timed. A row that reads **muted** records nothing. See [Limits](Reference-Limits) and [Why a row reads muted](Explanation-Why-a-row-reads-muted).

## See also

- [How attribution works](Explanation-How-attribution-works)
