# Vega 64 / Windows 10 22H2 compatibility audit

Status: two source-level performance ports and one Windows path-compatibility port committed on the audit branch; no Windows build, runtime test, or Vega 64 hardware validation has been performed.

## Target

- GPU: AMD Radeon RX Vega 64 (GCN 5 / Vega, not RDNA)
- OS: Windows 10 22H2, x64
- VRAM: 8 GB HBM2 (user-confirmed)
- Baseline runtime: this repository's Simo/VIctory-derived source

## Guardrails

1. Do not enable LarpCity's RDNA 2/3/4-specific pixel-shader `WaveReadLaneFirst` heap-index scalarization on Vega 64. Vega is GCN 5; that optimization is not a Vega compatibility fix.
2. Keep the existing emulated mesh capacity, scheduling and unsupported-ray-tracing skip mechanisms as baseline candidates. They are documented as RX 580-tested, not Vega-tested.
3. Treat all game executable byte patches as build/version-specific. Verify expected bytes against the exact supplied game executable before applying any patch; never broaden a patch to bypass the expected-byte check.
4. Keep memory watchdog protection enabled for initial testing. The existing notes report 20–23 GB host RAM use and system freezes on the RX 580 test machine.
5. Do not import LarpCity's complete source tree wholesale. Its workspace uses `larp-*` crates and has diverged from this repository's `victory-*` workspace. Port individual, reviewable changes only.

## Candidate LarpCity ports to evaluate

- CPU scheduling / worker-count and priority fixes that do not assume RDNA hardware.
- Bounded parallel shader compilation and RAM-aware worker sizing. The first two bounded-worker ports are now in the branch: build-time DXC uses up to four workers by default (`VICTORY_DXC_JOBS` overrides it), and runtime pipeline workers are sized from logical CPUs plus installed physical RAM.
- Host-memory leak and periodic-stutter fixes.
- Hot drawn-pipeline residency: source review found that this fork already records title-created pipeline keys (`known-pipelines.bin` / `known-shaders.bin`), maintains an early-pipeline list, and uses the native D3D12 pipeline library. LarpCity's additional in-memory retention of only draw-used graphics PSOs is not a direct missing feature; evaluate it only if measurements show a remaining first-use stutter problem and after reviewing the existing cache lifecycle. Do not duplicate or replace the current cache blindly.
- AMD-specific crash guards only where the triggering compiler/runtime behavior is demonstrated on Vega / the installed Windows driver.

## Exclude unless separately proven on Vega

- RDNA 2/3/4 shader heap-index scalarization.
- Anti-Lag 2 integration and other driver features whose support on Vega 64 / Windows 10 is not verified.
- RDNA 4-only live-quad workarounds.

## Validation checklist

- [x] Record GPU board, VRAM, CPU, system RAM, OS and reported driver version.
- [ ] Confirm the exact game executable version and BLAKE3 fingerprint; the user described it as the first build, but the precise version remains unverified.
- [ ] Obtain a successful Windows MSVC CI release build using the pinned Rust 1.98.1 toolchain.
- [ ] Compile workspace tests in CI and run the relevant tests on the target Windows 10 machine.
- [ ] Establish a repeatable baseline: same scene, resolution, render scale, settings and capture duration.
- [ ] Test one change at a time; compare median FPS, p95/p99 frame time, shader compile time, host RAM, VRAM and driver-reset events.
- [ ] Verify shader/pipeline caches survive restart and are invalidated safely on driver/runtime changes.
- [ ] Keep a known-good baseline branch and document rollback switches for every experimental feature.

## Current conclusion

The first safe deliverable is a compatibility-focused port, not a wholesale merge. The repository's current RX 580 launcher profile and byte patches must be audited separately from architecture-neutral runtime improvements. No performance gain on Vega 64 should be claimed until measured on physical Vega 64 hardware.


## Confirmed test-machine profile

- CPU: AMD Ryzen 5 5600X (6 cores / 12 threads)
- RAM: 32 GB
- OS: Windows 10 22H2
- GPU: Sapphire NITRO Radeon RX Vega 64 (GCN 5, 8 GB HBM2)
- AMD graphics driver: Adrenalin Edition 26.12.1 (user-reported; not independently verified)

### Implications for this machine

- The Ryzen 5 5600X has 12 logical processors. The RAM-aware port currently selects 8 pipeline workers on this 12-thread / 32-GB AMD machine. It keeps the LarpCity AMD test build's conservative eight-worker ceiling until Vega is validated; reduce with `VICTORY_PIPELINE_WORKERS` if memory pressure or frame pacing worsens.
- 32 GB is the minimum RAM class stated by the RX 580 fork's notes, which reported 20–23 GB game use on its test machine. Keep the Windows page file enabled and system-managed on an SSD; close memory-heavy applications during testing.
- Do **not** enable LarpCity's `LARP_KEEP_GRAPHICS_PIPELINES` equivalent that retains all warmed graphics PSOs: LarpCity documents that mode as 64 GB+ RAM only.
- VIctory already tracks draw-requested pipeline keys in its early-pipeline list and uses the native D3D12 pipeline library. LarpCity's additional in-memory retention of drawn PSOs, with a Windows commit-headroom guard, is a separate feature and remains a candidate for a careful port; do not retain every warmed PSO on this 32 GB machine.
- Use the existing memory watchdog during initial Vega testing. Do not raise its 27 GB process limit based on system RAM alone.

### Porting progress (not yet built or runtime-tested)

- `apps/victory/build.rs`: replacement HLSL files now compile through a bounded worker pool, largest sources first. Default ceiling: four DXC processes; `VICTORY_DXC_JOBS` can set 1–16.
- `crates/victory-gpu/src/pipeline/make.rs`: default D3D12 pipeline workers now use three quarters of logical processors, capped by installed RAM. On a 12-logical-processor / 32-GiB AMD machine this resolves to 8 workers (conservative AMD ceiling); on 16 GiB it caps at 4. The eight-worker ceiling follows LarpCity's AMD test policy, not a Vega 64 benchmark. If Windows cannot report physical RAM, it conservatively caps at 8. Explicit `VICTORY_PIPELINE_WORKERS` remains an override.
- `crates/victory-core/src/policy.rs`: missing-path canonicalization now walks Windows path components, correctly resolving non-existent tails containing `.` or `..`; regression tests cover outside-repo acceptance and paths that resolve back inside the repository.
- `crates/victory-gpu/src/resource.rs`: `PLACED_RAW` / `PLACED_TWINS` are now diagnostics-only, preventing release builds from accumulating an unused filler-tracking set over long sessions.
- `crates/victory-gpu/src/resource.rs`: placed-texture filler-duplicate diagnostics (`PLACED_RAW` / `PLACED_TWINS`) are now compiled and populated only with the `diagnostics` feature, avoiding an unbounded diagnostic `BTreeSet` in normal release builds. This is a source-level memory-growth fix; it has not been built or measured on Vega 64.
- These are source ports only. A Windows MSVC GitHub Actions workflow has been added to build the release runtime and compile workspace tests. Its first run is pending/in progress; no successful build, test run, game launch, or Vega 64 benchmark has yet been confirmed.

### Missing baseline details

Storage type is still needed before tuning or validating. The user described the game as the **first build**, but its exact version is not yet confirmed. LarpCity's source documents build-specific hooks for a binary with BLAKE3 `b99f876b74d4a77f03af5f878223b27bd647b5c35a79d5decd9f716504239e93`; this is a useful cross-check, not proof that the user's local executable matches. Before any version-specific hook or byte patch is enabled, run `target\\release\\victory.exe inspect <path-to-exe>` and require an exact match of the full printed BLAKE3 digest. AMD Adrenalin 26.12.1 is user-reported; record the full package/build string with the benchmark baseline.


### Game-build-specific source findings

- LarpCity's source documents the 1.0.2.1 executable fingerprint as BLAKE3 `b99f876b74d4a77f03af5f878223b27bd647b5c35a79d5decd9f716504239e93` and includes build-gated hook metadata for that fingerprint.
- Its `LARP_OPT_FENCE_WAIT` hook is documented at RVA `+0x4FB0AD0`; its `LARP_TITLE_WATCHDOG=0` option also applies only to 1.0.2.1. These are candidates for source review, not yet ported or enabled in this fork.
- The version label alone is insufficient to safely apply either hook. Verify the exact executable hash and inspect the target fork's hook installation, calling convention, and fallback behavior before porting. No executable patch has been applied.
- LarpCity's drawn-pipeline residency records only graphics PSOs actually used, then retains that subset from the second launch, with a 4 GiB Windows commit-headroom floor. It is not the same as retaining all warmed PSOs (which remains inappropriate for this 32 GB system). The feature requires coordinated changes to pipeline creation, persistence, startup preload and cache invalidation; it is not a one-line transplant and remains under source review.
