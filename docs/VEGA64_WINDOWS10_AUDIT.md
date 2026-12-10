# Vega 64 / Windows 10 22H2 compatibility audit

Status: initial source audit only. No Vega 64 hardware validation has been performed.

## Target

- GPU: AMD Radeon RX Vega 64 (GCN 5 / Vega, not RDNA)
- OS: Windows 10 22H2, x64
- Expected VRAM: 8 GB (verify the actual card variant)
- Baseline runtime: this repository's Simo/VIctory-derived source

## Guardrails

1. Do not enable LarpCity's RDNA 2/3/4-specific pixel-shader `WaveReadLaneFirst` heap-index scalarization on Vega 64. Vega is GCN 5; that optimization is not a Vega compatibility fix.
2. Keep the existing emulated mesh capacity, scheduling and unsupported-ray-tracing skip mechanisms as baseline candidates. They are documented as RX 580-tested, not Vega-tested.
3. Treat all game executable byte patches as build/version-specific. Verify expected bytes against the exact supplied game executable before applying any patch; never broaden a patch to bypass the expected-byte check.
4. Keep memory watchdog protection enabled for initial testing. The existing notes report 20–23 GB host RAM use and system freezes on the RX 580 test machine.
5. Do not import LarpCity's complete source tree wholesale. Its workspace uses `larp-*` crates and has diverged from this repository's `victory-*` workspace. Port individual, reviewable changes only.

## Candidate LarpCity ports to evaluate

- CPU scheduling / worker-count and priority fixes that do not assume RDNA hardware.
- Bounded parallel shader compilation and RAM-aware worker sizing.
- Host-memory leak and periodic-stutter fixes.
- Hot drawn-pipeline residency, but only after checking Windows 10 APIs, cache format, commit-headroom behavior and memory footprint.
- AMD-specific crash guards only where the triggering compiler/runtime behavior is demonstrated on Vega / the installed Windows driver.

## Exclude unless separately proven on Vega

- RDNA 2/3/4 shader heap-index scalarization.
- Anti-Lag 2 integration and other driver features whose support on Vega 64 / Windows 10 is not verified.
- RDNA 4-only live-quad workarounds.

## Validation checklist

- [ ] Record exact Vega 64 board model, VRAM, CPU, system RAM, driver version and game build.
- [ ] Build the existing `victory` workspace with the pinned Rust toolchain on Windows 10 22H2.
- [ ] Run existing unit/integration tests before changing runtime behavior.
- [ ] Establish a repeatable baseline: same scene, resolution, render scale, settings and capture duration.
- [ ] Test one change at a time; compare median FPS, p95/p99 frame time, shader compile time, host RAM, VRAM and driver-reset events.
- [ ] Verify shader/pipeline caches survive restart and are invalidated safely on driver/runtime changes.
- [ ] Keep a known-good baseline branch and document rollback switches for every experimental feature.

## Current conclusion

The first safe deliverable is a compatibility-focused port, not a wholesale merge. The repository's current RX 580 launcher profile and byte patches must be audited separately from architecture-neutral runtime improvements. No performance gain on Vega 64 should be claimed until measured on physical Vega 64 hardware.
