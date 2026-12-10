# Larp Vega64 — Windows 10 port

A hardware-targeted fork of the VIctory-based Xbox Series runtime, focused on adapting the project for an **AMD Radeon RX Vega 64 (8 GB HBM2)** on **Windows 10 22H2**.

This repository is a work in progress. It combines the existing Victory runtime with carefully selected, architecture-neutral optimizations from [LarpCity](https://github.com/larpcity/larp), while keeping the RX Vega 64's **GCN 5** architecture in mind.

> [!WARNING]
> **Experimental and not yet validated on the target GPU.** The current port has not been built and runtime-tested on the target Windows 10 / Vega 64 machine. Do not treat the changes in this branch as a tested performance release. GPU hangs, driver resets, missing textures, out-of-memory failures and system instability are possible with this class of workload. Save your work before testing.

> [!IMPORTANT]
> **No game files are included.** You must provide your own legally obtained game files. This project does not distribute game executables, game assets, shader caches or proprietary runtime components.

## Target machine

The current development profile is:

| Component | Target |
|---|---|
| GPU | Sapphire NITRO Radeon RX Vega 64, 8 GB HBM2 (GCN 5) |
| CPU | AMD Ryzen 5 5600X (6 cores / 12 threads) |
| RAM | 32 GB |
| OS | Windows 10 22H2, 64-bit |
| Graphics driver | AMD Adrenalin 26.12.1 (reported target-machine version) |
| Game executable | Original / first build — exact executable identity still to be confirmed |

The target GPU is **not** an RX 580 and is **not** an RDNA GPU. Optimizations written specifically for RDNA 2/3/4 are not assumed to work on Vega 64.

## Project status

The active development branch is `vega64/win10-compat-audit`. The `main` branch is kept separate while the port is being audited.

### Ported so far

- **Bounded parallel shader compilation:** DXC replacement shaders are compiled by a bounded worker pool instead of sequentially. The default is four workers; `VICTORY_DXC_JOBS` can override it.
- **RAM-aware pipeline worker sizing:** the runtime pipeline worker count considers logical processors and installed physical memory. The target profile currently resolves to eight workers, subject to runtime confirmation. `VICTORY_PIPELINE_WORKERS` remains an override.
- **Windows path canonicalization:** missing-path resolution now handles `.` and `..` components in non-existent path tails.
- **Release-build memory hygiene:** unbounded placed-texture filler diagnostics are now compiled only when the `diagnostics` feature is enabled.
- **Windows CI:** a pinned Rust 1.98.1 MSVC workflow builds the release runtime and compiles workspace tests on Windows Server 2022.
- **Hardware and compatibility audit:** records the target machine, donor changes considered, and changes deliberately excluded.

These are source-level ports, **not claims of measured FPS improvement**. A Windows build, runtime test and Vega 64 validation are still required.

### Not ported / deliberately excluded

- RDNA-specific shader scalarization and other RDNA 2/3/4-only workarounds: not applicable to Vega 64 without separate evidence.
- LarpCity's retain-all-graphics-pipelines mode: its documented 64 GB+ memory recommendation makes it unsuitable as a default on this 32 GB machine.
- Game-executable byte patches and version-specific hooks: deferred until the exact game executable build can be identified and its expected bytes verified.
- Any optimization whose compatibility with GCN 5 and the installed driver has not been established.

See [the Vega 64 / Windows 10 audit](docs/VEGA64_WINDOWS10_AUDIT.md) for the detailed porting rationale and current validation gaps.

## Building from source

This is a Rust workspace. Use the repository-pinned **Rust 1.98.1** toolchain (`rust-toolchain.toml`) and build on Windows for the MSVC target. The workspace declares Rust 1.88 as its minimum, but the pinned toolchain is the reproducible development baseline.

1. Install Rust using [rustup](https://rustup.rs/).
2. Install the Visual Studio C++ Build Tools and Windows SDK required by the Windows dependencies.
3. Clone this repository and check out the development branch:

   ```powershell
   git clone https://github.com/thetomika005/larp-vega64.git
   cd larp-vega64
   git checkout vega64/win10-compat-audit
   ```

4. Build the runtime:

   ```powershell
   cargo build --release -p victory
   ```

A successful build has **not** yet been established for this port. Build errors and missing platform prerequisites should be reported with the Rust toolchain version and full error output.

To identify the exact game executable before using any version-specific hook, run the built PE inspector:

```powershell
.\target\release\victory.exe inspect "C:\path\to\game_scarlett_master.exe"
```

The output includes the executable's BLAKE3 digest. Compare the full digest, not just the displayed game version, before enabling a build-specific hook.

## Testing and reporting issues

Until target-machine validation is complete, test cautiously:

- Keep important work saved and close memory-intensive applications.
- Leave the Windows page file enabled; system-managed sizing is a reasonable starting point.
- Monitor system RAM, committed memory, GPU memory and driver stability during testing.
- Do not enable undocumented or RDNA-specific tuning switches on Vega 64.
- Record the exact game executable version, driver package, settings and reproduction steps when reporting a problem.

When opening an issue, include:
- CPU, GPU and RAM;
- Windows version and exact AMD driver version;
- Rust toolchain version and build command;
- exact game executable build / hash, if known;
- logs and the steps that reproduce the problem.

## Credits and upstream projects

- [VIctory](https://github.com/Marvisak/VIctory) and its contributors — the Xbox Series runtime foundation.
- [bymsec/victory-rx580](https://github.com/bymsec/victory-rx580) — the RX 580-oriented base fork and its practical compatibility work.
- [LarpCity](https://github.com/larpcity/larp) — the source of selected optimization ideas evaluated for this port.
- The contributors to the original projects and their dependencies.

This repository is an adaptation, not an endorsement by or an official release of those upstream projects.

## License

This project is licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE). Retain the applicable notices and license terms when redistributing modified source or binaries.
