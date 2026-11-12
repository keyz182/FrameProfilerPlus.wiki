# Reference: limits

| Limit | Detail |
|---|---|
| Restart | A method timed by Extended coverage stays detoured until the game restarts. Pressing Clear stops the timing but does not remove the detour. Vanilla timing on that method then records nothing. |
| Muted rows | The vanilla profiler mutes a cheap scope that runs often. A muted row reads 0 and the word "muted". Its mod total is too low. |
| Inline transpiler IL | Only calls that a transpiler added or retargeted get a `T:` row. IL that it adds inline is not timed. |
| Transpiler types | Only transpilers that take `IEnumerable<CodeInstruction>` are attributed. |
| Inlined methods | The JIT can inline small methods. A timed method can read "never seen: inlined, or not called". |
| Patched methods | A method that another mod patches gets a `P:` scope, not an `X:` scope. |
| Vanilla-timed methods | Methods that vanilla already times are skipped. |
| Vanilla-timed generic methods | Frame Profiler Plus cannot find methods of generic types that vanilla times. Coverage does not skip them. |
| Frame history | The Groups tab keeps about 1,200 frames. An older frame gives "That frame has left the profiler history". |
| Group rows | A Groups root shows at most 500 groups. |
| Group keys | One key table holds at most 4096 groups. More fold into `<other>`. |
| Labels | The profiler never frees a label. The Label ceiling setting stops new labels at the set count. |
| Overlap | Groups of different probes overlap. Do not add the roots together. |
| Per tick | Per-tick figures divide by the game ticks of the selected frames. Some tick work runs every few ticks, so the worst frame can be far above the mean. |
| Human calls | The calls per tick of `Human` can be higher than the colonist count. The cause is not confirmed. It is probably pawns that are not on the map. |
| Harmony version | The hooks use Harmony 3.0.0-rc.3 internals. If a later Harmony changes them, the feature turns itself off and writes a warning to the log. |

## What was not tested

- Menu items were checked by calling the code behind them, not with a mouse click.
- Whether any other mod's behaviour changes while attribution is on. On a 449-mod list the log showed no failed rebuilds and no invalid IL, but silent changes cannot be seen from the log.
- The startup cost of transpiler attribution on its own.

## See also

- [Settings](Reference-Settings)
- [Why a row reads muted](Explanation-Why-a-row-reads-muted)
