# Reference: tabs, columns and row prefixes

## Tabs

| Tab | Added by | Shows |
|---|---|---|
| CPU | vanilla | The call tree. Frame Profiler Plus adds a Detail column. |
| Patches | Frame Profiler Plus | Harmony patch time by mod, with each mod's patches below it. Always present. |
| Coverage | Frame Profiler Plus | The Coverage editor and the timed methods. Shown when Extended method coverage is on. |
| Groups | Frame Profiler Plus | Tick time by group. Shown when Per-tick grouping is on. |

The vanilla Alloc, VRAM and RAM tabs are unchanged. The number of vanilla tabs differs between game builds, and the new tabs follow them.

## Row prefixes

| Prefix | Meaning | Setting |
|---|---|---|
| `H:` | One Harmony prefix, postfix or finalizer. The label ends with the kind in brackets. | Harmony attribution |
| `P:` | One patched method, timed as a whole. `H:` and `T:` rows nest inside it. | Harmony attribution |
| `T:` | One call that a foreign transpiler added or retargeted. | Time calls added by transpilers |
| `X:` | One method timed by Extended method coverage. | Extended method coverage |
| `Auto:` | A method that vanilla times. Not added by this mod. | none |

Hover a row in any tab to show a tooltip that explains its prefix. The tooltip was added in version 1.1.0.

A `H:`, `P:`, `T:` or `X:` label shows the owner mod. An `H:` label reads `H:<mod> <type>.<method> [kind]`. A `T:` label reads `T:<mod> <transpiler>: <type>.<call>`.

## CPU tab: Detail column

![The CPU tab. The Detail column is on the right.](images/cpu-call-tree.png)

The header reads **mod · per tick (sim only)**. Each cell shows the owner mod of our scopes, then the time and the calls per game tick for the selected frames. The per-tick figures are meaningful only for simulation code.

## Coverage tab

| Part | Content |
|---|---|
| Timed | The methods being timed, with total, calls and a state. |
| Failed | Methods that Harmony could not patch, with the reason. |
| Untimed but detoured until restart | Methods you cleared. They stay detoured. |
| Vanilla rows that now read zero | Methods that vanilla also times. The detour makes the vanilla row read zero. |
| Skipped | Counts by reason, from the last Apply. |

Buttons: **Preview**, **Apply**, **Clear**, **Check seen**. A status line is next to them.

States after **Check seen**: `seen`, `muted by vanilla`, `never seen: inlined, or not called`, `no frames yet`. Before you press the button the state reads `not checked`.

Right-click a timed method for **Recompile callers**.

## Groups tab

| Column | Meaning |
|---|---|
| µs/tick | Self time of the group in one game tick, averaged over the selected frames. |
| calls/tick | Calls of the group in one game tick. |
| Detail | Owner mod, 95th percentile (p95), worst value, worst frame and calls per tick. |

Each probe has a root row: **Things**, **Job drivers**, **Comps**. A grey note row under each root says what the root overlaps with. A root shows at most 500 groups.

## Row menus

| Where | Item | Action |
|---|---|---|
| Groups, group row | Jump to worst frame | Selects the group's worst frame in the profiler. |
| Groups, group row | Show the slowest calls in that frame | Lists the slowest calls of that group in that frame. |
| CPU, `P:`, `H:`, `X:` row | Show Harmony patches | Lists the patches of the method, with owners. |
| CPU, row of a method | Time this method, its lambdas and iterators | Adds a coverage target. |
| CPU, row of a method | Time the N methods this calls | Adds up to 32 coverage targets. |
| Coverage, timed method | Recompile callers | Re-patches the methods that call it. |

## See also

- [Coverage targets](Reference-Coverage-targets)
- [Self time, per-tick figures and overlapping groups](Explanation-Self-time-and-groups)
