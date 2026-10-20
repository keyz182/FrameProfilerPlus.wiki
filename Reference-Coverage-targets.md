# Reference: coverage targets

A target is one line in the Coverage tab editor. The format matches the vanilla profiler's targets.

```
[-][Assembly!][Type][::Method]
```

## Rules

- A missing part means `*`.
- `*` and `?` are the only wildcards. Matching ignores case.
- A leading `-` excludes the match.
- A blank line, and a line that starts with `#`, is skipped.
- `.ctor` in the method part selects instance constructors. `*` never selects constructors.
- `.cctor` is not accepted. A static constructor runs once.
- The type and method are matched against the source names. A match also covers the compiler-generated lambdas, local functions and iterator or async state machines that belong to the method.
- A line that does not parse is reported on the status line. The other lines still apply.

## Examples

| Target | Selects |
|---|---|
| `MyMod!MyMod.PawnHelper` | Every method of one type. |
| `MyMod!MyMod.PawnHelper::Score` | One method, with its lambdas and iterators. |
| `MyMod!MyMod.PawnHelper::.ctor` | The instance constructors of one type. |
| `MyMod!*` | Every method of one assembly. |
| `-MyMod!MyMod.PawnHelper::Log*` | Excludes the methods that start with `Log`. |

## Assemblies that are refused

The names `System`, `System.*`, `mscorlib`, `netstandard`, `Microsoft.*`, `Waylith*`, `0Harmony`, `MonoMod.*`, `Mono.Cecil*` and `FrameProfilerPlus` are refused. The scope runtime uses them, so timing them would loop.

## Methods that are skipped

| Reason | Meaning |
|---|---|
| no body | Abstract or native method. |
| open generic | Open generic method, or a method of an open generic type. |
| already timed | The method already has an `X:` scope. |
| vanilla already times it | The vanilla profiler times it. |
| another mod patches it | It has a `P:` scope. Only methods that are not yet timed are skipped for this. |

A method that is already timed stays in the selection, so pressing Apply again changes nothing.

## Limits

- Apply times at most **Most methods timed at once** methods. If more match, nothing is applied and the status line shows the count.
- Apply recompiles the callers of each new target, to catch inlined copies. It follows callers up to 3 levels and patches at most 64 callers for each target. It leaves alone callers that another mod patches or that vanilla times.

## See also

- [How to time a method the profiler skips](How-to-time-a-method-the-profiler-skips)
- [Why a timed method can go unseen](Explanation-Inlining-and-unseen-methods)
