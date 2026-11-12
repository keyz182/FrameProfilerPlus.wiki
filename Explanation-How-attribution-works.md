# How attribution works

The vanilla profiler shows how long a method takes. It does not show which mod's patch inside that method used the time. Frame Profiler Plus adds that. This page explains how, and why it works the way it does.

## Where the hooks sit

When Harmony patches a method, it builds a replacement method. It emits the prefixes, the original body, the postfixes and the finalizers into that replacement. Frame Profiler Plus hooks into this build step, so it times the code as Harmony writes it.

- Each patch call gets its own scope. These are the `H:` rows.
- The whole replacement gets one scope. These are the `P:` rows. In testing, a method that Harmony patched lost its vanilla timing, whichever was applied first. The `P:` scope restores a whole-method time.
- If the extra code makes Harmony fail, the method is built again without timing. A warning goes to the log. The method keeps working.

The hooks sit in Harmony 3.0.0-rc.3 internals. If a later Harmony changes them, the feature turns itself off and says so in the log. This is the price of timing patches without asking other mods to change anything.

## Transpilers

A transpiler changes a method's code before Harmony builds it. Timing a transpiler directly is not useful, because it runs once at startup. What costs time later is the call that the transpiler added.

Harmony runs a method's transpilers one after another. Frame Profiler Plus watches each step. It records which calls the step added or retargeted. It does not change the code during this pass, because the next transpiler might match on exact instructions, and extra instructions could break its match.

After the last transpiler, the recorded calls that survive are wrapped in scopes, once. These are the `T:` rows. They sit inside the `P:` scope of the patched method. If an added call throws, the `P:` scope closes any scope the call left open.

A call counts as added if it is a new instruction, or if an existing instruction now calls a different method. A callee only counts while the number of call sites for it went up. A transpiler that only copies instructions is not blamed for the originals.

## Labels

Every scope needs a profiler label. The profiler never frees a label. Each label uses memory until the game restarts. So labels are created the first time a scope runs, not when a patch is installed. A patch that never runs costs no label. The **Label ceiling** setting stops new labels at the set count.

## Why it is off by default

The hooks touch every Harmony replacement in the game. The mod turns them on only when you ask, and only at startup, so the hooks are in place before other mods patch.

## See also

- [Why a row reads muted](Explanation-Why-a-row-reads-muted)
- [Tabs, columns and row prefixes](Reference-Tabs-and-rows)
