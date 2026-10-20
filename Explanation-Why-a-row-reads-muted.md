# Why a row reads muted

Some rows in the Patches and Coverage tabs read 0 and show the word "muted". This page explains why.

## What the vanilla profiler does

A scope costs a little time to record. A patch that is very cheap and runs very often can cost more to time than to run. The vanilla profiler guards against this. It watches each label that can be discarded. When most of that label's zones are tiny leaf zones, it mutes the label. A muted label records nothing.

The vanilla thresholds, as read from the game code, are about 2,000 samples with nearly all zones under 5 microseconds. These numbers come from reading the code, not from a test.

## What this means for you

- A muted row reads 0. That does not mean the patch is free. It means the patch is cheap enough to be left out.
- The total of a mod is too low by the time of its muted patches. The Patches tab shows "has muted" on that mod's row.
- A scope with a real cost is not muted. In testing, a transpiler call that looped 1,500 times was muted. The same call with 60,000 loops was not, and its row showed about 34 microseconds per frame.

![Cheap patches read muted; the transpiler call with a real cost does not](images/patches-tab.png)

## Coverage rows

`X:` rows from Extended coverage are never muted. You asked to time those methods, so they would otherwise vanish while the tab says "patched". If the vanilla profiler muted the label of a method anyway, the Coverage tab shows "muted by vanilla".

## See also

- [Limits](Reference-Limits)
- [How attribution works](Explanation-How-attribution-works)
