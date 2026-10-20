# How to time a method the profiler skips

Use this guide to time constructors, lambdas, iterators and small methods that the vanilla profiler does not time.

## Before you start

- Turn on **Extended method coverage** in the mod settings, then restart the game.
- Open the Frame Profiler and select the **Coverage** tab.

## Steps

1. Write one target on each line in the editor. For example, to time every method of one class:

   ```
   MyMod!MyMod.PawnHelper
   ```

   The format is `[-][Assembly!][Type][::Method]`. See [Coverage targets](Reference-Coverage-targets).
2. Press **Preview**. The status line shows how many methods match.
3. If the number is too high, make the target narrower.
4. Press **Apply**. The methods appear under **Timed**.
5. Let the game run for about 30 seconds.
6. Press **Check seen**. Each method now shows a state.

![The Coverage tab after Check seen](images/coverage-tab.png)

## Add a target from the call tree

1. Select the **CPU** tab and right-click a row.
2. Choose **Time this method, its lambdas and iterators**, or **Time the N methods this calls**.
3. Go to the Coverage tab and press **Apply**.

## Check the result

A method that reads **seen** has run while you captured. Its `X:` row now appears in the call tree.

If a method reads **never seen: inlined, or not called**, read [Why a timed method can go unseen](Explanation-Inlining-and-unseen-methods).

## Stop timing

Press **Clear**. The methods stay detoured until you restart the game. See [Limits](Reference-Limits).
