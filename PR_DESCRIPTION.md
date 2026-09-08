# Interceptor fixes and host-library seams

`042cb02` → `48c4c54` (3 commits: `8fe2ce7` Fix signing issues, `f2c6938` Cleaned code, `48c4c54` Modified to support Net4x.NSubstitute.Extensions)

## Summary

This branch makes `NSubstitute.Concrete` usable as the *engine* underneath another mocking library
(`Net4x.NSubstitute.Extensions`) rather than only as an end-user API driven through `Setup`.

Getting there surfaced a set of real defects in the interceptors — miscounted verifications,
overloads sharing one configuration bucket, double-recorded calls, registries that collided on
value equality — which are fixed here as general behaviour, not as special cases. On top of that
the branch adds the seams a host library needs: whole-surface patching, a fallback hook, per-type
static teardown, and a call ordinal.

It also finishes the packaging work started in `8fe2ce7`: strong-name signing and a version/feed
layout shared with the sibling repositories.

**18 files changed, +1167 / −299.** 22 new regression tests; the suite is 79 tests, all passing.

---

## 1. Defects fixed

### `Verify` counted calls to the wrong method

`HarmonyMethodInterceptor.GetCallCount` was declared `new`, not `override`. `ConcreteExtensions.Verify`
reaches the interceptor through the base type, so it ran the **base** implementation — which ignored
the method entirely and counted every recorded call whose *arguments* matched:

```csharp
// before — ConcreteMethodInterceptor.cs
public int GetCallCount(MethodInfo method, object[] arguments)
    => _receivedCalls.Count(c => ArgumentsMatch(arguments, c.Arguments));
```

`service.B(1)` therefore satisfied `Verify(x => x.A(1))`. `GetCallCount` and `GetReceivedCalls` are
now `virtual`/`override` on the base and both compare the method as well as the arguments
(`NSubstitute.Concrete/Core/ConcreteMethodInterceptor.cs:344`,
`NSubstitute.Concrete/Core/HarmonyMethodInterceptor.cs:250`). The name-only overload
`GetCallCount(string)` likewise now filters on `c.Method.Name` instead of `c.Arguments != null`.

### Configuration was keyed on the method name, so overloads shared a bucket

`ConfigureReturn` filed everything under `method.Name`, so `Describe(int)` and `Describe(string)`
wrote into the same entry and the first setup answered both. Both interceptors now key on the full
signature via a new shared helper, `NSubstitute.Concrete/Utilities/MethodKeys.cs` — the logic the
static side already had, lifted out of `StaticMethodInterceptor.GetMethodKey` and reused.

Name-only configuration is still supported, filed under a distinct `"name:"` prefix and consulted
*after* the signature key, so a name-based setup acts as a fallback for every overload instead of
shadowing the precise one (`ConcreteMethodInterceptor.Keys`).

### Recorded calls carried no usable ordering

`MethodCall.CalledAt` is a `DateTime.UtcNow` stamp; consecutive calls routinely share one. `MethodCall`
gains `Ordinal`, stamped from a process-wide `Interlocked` counter (`Interception.NextOrdinal()`), and
`CalledAt` is now actually set on the instance side too. `StaticMethodInterceptor.GetAllCalls()` orders
on it.

### Two substitutes of the same type intercepted a single call twice

Each `HarmonyMethodInterceptor` owned a private `Harmony` instance keyed by a fresh `Guid`, so two
substitutes of the same type installed the prefix on the same method twice — the prefix ran twice and
recorded the call twice. Patches are now reference-counted behind one shared `Harmony` instance
(`SharedHarmony` / `PatchCounts` / `PatchGate`,
`NSubstitute.Concrete/Core/HarmonyMethodInterceptor.cs:20`); the last interceptor out is the one that
unpatches. `Unpatch` also drops `ProxyInstance`, which was the only strong reference keeping the
substitute alive from the registry.

### The registries used the substituted type's own equality

`ConcreteExtensions._interceptors`, `NSubstituteExtensions._interceptors` and
`HarmonyMethodInterceptor._instanceInterceptors` are keyed on the substitute. Using the default
comparer means a mocked class that overrides `Equals`/`GetHashCode` by value makes two distinct
substitutes collide — and a mutable one moves between buckets when a setter runs. All three now use
the new `NSubstitute.Concrete/Utilities/ReferenceComparer.cs`.

### The "nothing matched" path called the wrong method

When no configuration matched, `ConcreteMethodInterceptor` fell through to `CallBaseMethod`, which
reflects onto `_proxy.GetType().BaseType`. That is correct for a generated proxy and wrong for the
real instance the Harmony path patches. The prefix now returns `Interception.RunOriginal`, and the
Harmony prefix returns `true` so the original method simply runs. The legacy
`InterceptCall(string, …)` overload keeps the old `CallBaseMethod` behaviour for callers that never
had a `MethodBase`.

### Smaller corrections

- A property **setter** for a property that was never configured no longer silently swallows the
  write into `_propertyValues`; it only intercepts when the property is actually configured.
- `PatchProperty` now uses `GetGetMethod(nonPublic: true)` / `GetSetMethod(nonPublic: true)`, so
  protected accessors are reachable.
- `Cleanup()` clears the fallback along with everything else.

## 2. New seams for host libraries

| Seam | Purpose |
| --- | --- |
| `NSubstituteExtensions.GetHarmonyInterceptor(substitute)` | Reach the interceptor behind a substitute. Was `internal`, now public, with a non-generic `object` overload. |
| `HarmonyMethodInterceptor.PatchAll()` | Patch the type's whole instance surface — public and protected methods and property accessors, walking base types, skipping `object`'s own members. |
| `StaticMethodInterceptor.PatchAll(Type)` | The same for a type's statics. |
| `SetFallback(InterceptionFallback)` on both | Answer a call nothing else configured. Return `Interception.RunOriginal` to defer to the real method; anything else, `null` included, becomes the result. |
| `MethodCall.Ordinal` | Order calls across every interceptor in the process. |
| `StaticMethodInterceptor.ClearFor(Type)` / `ClearFor(MethodInfo)` / `ClearCallsFor` / `ClearSetupsFor` | Tear down one type's statics without tearing down every scope — previously only the global `ClearAll` existed. |
| `MethodKeys.For(method)` | The signature key configuration and call records are filed under. |
| `PatchedMethods`, `PatchedMethodCount`, `ConfiguredMethodCount`, `TotalPatchedMethodCount`, `HasFallback`, `TargetType` | Read-only views, replacing the reach-into-`internal`-fields that `Static.GetDiagnostics` was doing. |

Why `PatchAll` is needed: patching a method only when a setup names it answers that setup, but leaves
every other call invisible. Anything reasoning about *unconfigured* calls — strict behaviour, a
default-value provider, a "no other calls were made" assertion — needs the surface patched up front.

`InterceptableMethods` (exposed as a static on both interceptors) is the filter: instance/static,
public or protected, non-abstract, non-generic-definition, has a body, no `InternalCall`, no
by-ref/pointer parameters, and never `ToString` / `GetHashCode` / `Equals(object)` / `Finalize` —
patching those would put the interceptor in the middle of equality and hashing, including the
library's own diagnostics.

Several members went from `internal` to `public` for this: `RegisterInterceptor`,
`UnregisterInterceptor`, `ClearAllInterceptors`, `GetInterceptorCount` on both extension classes.

## 3. Packaging and build

- **Strong-name signing** (`8fe2ce7`): `SignKey.snk` added; `SignAssembly` / `AssemblyOriginatorKeyFile` /
  `DelaySign=false` set on the library project. Note Harmony itself is unsigned, so `CS8002` is
  emitted at build.
- **Versioning** moved to the shared `Directory.Nuget.props` convention used by the sibling
  repositories (`NSubstituteConcreteVersion`, `NSubstituteVersion`, `VersionBuildSuffix`), imported
  conditionally so the file can live outside the repository.
- `GeneratePackageOnBuild` is now `True`; project URLs repointed to `github.com/pieroviano/NSubstituteConcrete`.
- `LangVersion` `12` → `latest`.
- Solution file bumped to the VS 18 format and given a Solution Items folder.
- Two nullable-reference warnings silenced in the existing tests (`SampleConcreteClass.Name`,
  `Setup_NullArguments_Works`).

⚠️ **Known issue, pre-existing on this branch:** `f2c6938` deleted `Directory.Build.Props`, which was
what supplied `NSubstituteConcreteVersion` and `NSubstituteVersion`. A bare `dotnet build` therefore
fails with `error : '.' is not a valid version string` unless those properties are supplied — from an
external `Directory.Nuget.props` or on the command line. Also note `NSubstitute.Concrete.csproj` now
declares `<Version>` **twice** (lines 5 and 8); the second wins. Worth resolving before merge.

## 4. Tests

`NSubstitute.Concrete.Test/InterceptorFixTests.cs` — 22 tests, one or more per defect above, in the
`Static Tests` collection with `ClearAll()` teardown. Highlights:

- `Verify_does_not_count_a_different_method_with_the_same_arguments`
- `Overloads_are_configured_independently` / `Static_overloads_are_configured_independently`
- `Recorded_calls_carry_a_strictly_increasing_ordinal`
- `ClearFor_a_type_leaves_other_patched_statics_alone`
- `Two_substitutes_that_compare_equal_keep_separate_configurations`
- `A_single_call_is_recorded_once_even_when_two_substitutes_patch_the_same_method`
- `An_unconfigured_call_runs_the_real_method_on_a_fully_patched_substitute`
- `The_fallback_answers_calls_nothing_else_configured` / `The_static_fallback_can_defer_to_the_real_method`

New fixtures in `NSubstitute.Concrete.Test/Fixtures/OverloadedService.cs`: `OverloadedService`
(overloads plus a protected method), `ValueEqualService` (value equality), `OverloadedStatics`,
`ScopedStaticsOne` / `ScopedStaticsTwo`.

**Result:** `Failed: 0, Passed: 79, Skipped: 0` on `net10.0`.

## 5. Documentation

`README.MD` gains a *Hosting this library* section tabulating the seams above, an *Unreleased*
release-notes section describing each defect, and one added limitation: patches are process-wide, so
test collections touching the same static type must be serialised.

## Compatibility

Source- and binary-compatible for existing consumers of the `Setup`/`Verify` API. The behavioural
changes are all in the direction of correctness — a `Verify` that previously passed by counting the
wrong method's calls will now fail, which is the point.

Widening `internal` → `public` is additive. The assembly is now strong-named, which *is* a breaking
change for anyone binding to the unsigned identity.

## Review checklist

- [ ] `Directory.Build.Props` / version properties — restore the file or inline the properties
- [ ] Duplicate `<Version>` element in `NSubstitute.Concrete.csproj`
- [ ] Are the newly-public registry members (`RegisterInterceptor`, `ClearAllInterceptors`, …) the
      surface we want to commit to, or should they be `[EditorBrowsable(Never)]`?
- [ ] Strong-naming: confirm the key and the unsigned-Harmony `CS8002` warning are acceptable
