# Why a timed method can go unseen

You time a method, and the Coverage tab says "never seen: inlined, or not called". This page explains the two causes and what the mod does about the first.

## Cause 1: the method was not called

The simplest cause. The method did not run while you captured frames. Play on, or trigger the code, then press **Check seen** again.

## Cause 2: the JIT inlined it

The JIT compiler copies the body of a small method into the methods that call it. This is called inlining. If a caller was compiled before the timing patch, its copy of the small method has no scope. Timing the method then records nothing.

The game's own code is inlined in this way too. In testing, a tiny method of the game was not seen until about 64 of its callers were re-patched.

## What Apply does about it

Apply patches the callers of each new target again, so that the JIT builds them without the old inlined copy. It follows the chain of callers up to three levels, as long as each caller is small enough to be inlined itself. It patches at most 64 callers for each target. It leaves alone callers that another mod patches, and callers that vanilla times.

In a test with a small chain of methods, all seven timed methods were seen after Apply, including the ones that had been inlined.

## What it cannot reach

- A method that code in the .NET libraries calls through a delegate. The callers are not in a mod or in the game.
- A caller that the rules above leave alone.

For a method that is still unseen, right-click it in the Coverage tab and choose **Recompile callers**. This repeats the step for that method.

![The Coverage tab after Check seen](images/coverage-tab.png)

## Side effect

A caller that is re-patched stays detoured until you restart the game. This is why **Clear** says the methods stay detoured until restart.

## See also

- [How to time a method the profiler skips](How-to-time-a-method-the-profiler-skips)
- [Limits](Reference-Limits)
