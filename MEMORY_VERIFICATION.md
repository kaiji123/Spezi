# Spezi module memory verification

Reviewed 18 December 2026 · [Core package at `609e2b0`](https://github.com/StanfordSpezi/Spezi/commit/609e2b0e3f58b89396c9a08077901ce201db9e86) · [Fork](https://github.com/kaiji123/Spezi)

## Summary

Upstream documents a passing package suite and a Thread Sanitizer run. Four other checks lack published results in the records reviewed. This is a request for verification evidence. No memory leak was confirmed, and the available evidence cannot establish that Spezi is leak-free.

## What the public record shows

| Check | Evidence and limits |
| --- | --- |
| Swift package tests | [PR #152](https://github.com/StanfordSpezi/Spezi/pull/152) reports all 56 tests passing on the fixed branch. All 24 jobs in the [PR CI run](https://github.com/StanfordSpezi/Spezi/actions/runs/44123144473) succeeded. The job list does not identify individual test cases. |
| Thread Sanitizer | The same PR reports a storage access race before the fix and all 56 tests passing with Thread Sanitizer after it. The merge commit matches the reviewed SHA. This checks concurrent access, not retained memory. |
| Instruments Leaks | No published leak trace or summary located for module unloading. |
| Instruments Allocations | No published measurements of live objects across repeated load and unload cycles located. |
| Xcode Memory Graph | No published analysis of references keeping unloaded modules alive located. |
| Address Sanitizer | No explicit run result located for the package tests. A clean run alone would not establish the absence of leaks. |

[PR #106](https://github.com/StanfordSpezi/Spezi/pull/106) added tests for externally owned modules. [PR #147](https://github.com/StanfordSpezi/Spezi/pull/147) consolidated CI. [Issue #125](https://github.com/StanfordSpezi/Spezi/issues/125) concerns unloading dependent modules together and does not provide profiling results.

## Review method and scope

Reviewed open and closed GitHub records for the upstream project and checked the fork for existing issues and PRs. Search terms included memory, deallocation, unload, leaks, Instruments, allocations, memory graph, profiling, sanitizer, ASan and TSan. Inspected the [CI configuration](https://github.com/StanfordSpezi/Spezi/blob/609e2b0e3f58b89396c9a08077901ce201db9e86/.github/workflows/ci.yml) and job results for PR head `85952e3`. No workflow runs were returned for the exact merge SHA in either repository. The PR author's local results were not independently rerun. Private runs, expired logs and differently described work may exist.

The [unload path](https://github.com/StanfordSpezi/Spezi/blob/609e2b0e3f58b89396c9a08077901ce201db9e86/Sources/Spezi/Spezi/Spezi.swift#L327-L368) checks dependencies, cancels services and clears module resources. [DependencyTests](https://github.com/StanfordSpezi/Spezi/blob/609e2b0e3f58b89396c9a08077901ce201db9e86/Tests/SpeziTests/DependenciesTests/DependencyTests.swift#L279-L375) uses deinitialization expectations in `unloadingDependencies()` and `selfManagedModules()`. The latter distinguishes an externally owned module that should be released from a dependency another module still needs. That distinction matters when interpreting retained objects.

## Proposed follow-up

Link existing results first. If unavailable, use a test app with synthetic data and record the revision, Xcode and Swift versions, OS, destination and build configuration.

1. Keep the Spezi instance alive. Exercise explicit unloading and external ownership separately. Release test-owned references, allow main-actor cleanup to finish and check the existing deinitialization expectations.
2. After warm-up, repeat identical batches of load and unload cycles. Record the batch size and live instance counts after each batch in Allocations. Check Leaks for reported allocations. Investigate persistent growth before drawing conclusions.
3. Use Memory Graph to trace any unexpected surviving module to its owner. Document intentional dependencies separately.
4. Run the package tests with Address Sanitizer separately from Thread Sanitizer on a supported target. Record test counts, skips and diagnostics.

Publish a short sanitized summary for each check, including any unsupported configurations. Avoid uploading raw memory dumps or patient data.
