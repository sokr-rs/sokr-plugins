# Plans.md — sokr-plugins Phase 1: sokr-cpu Implementation

## Active Sprint — sokr-cpu Phase 1 (DONE, v0.2.0)

> Completion (2026-06-09): the stub identified in the 2026-06-04 review has been
> replaced with a real, contract-faithful implementation. All Phase 1 DoD items
> are met and the SOKR loop is proven end to end (`cargo run --example
> cpu_end_to_end`). Released as `sokr-cpu` v0.2.0 (minor bump: capability moved
> from claim-all to `sokr-noop` disclaim semantics).

| Task | Content | DoD | Depends | Status |
|------|---------|-----|---------|--------|
| 1.1 | Implement `dispatch_fn` + `completion_fn` + `destroy_fn` (consolidated) | (a) dispatch_fn generates unique tokens, stores state (b) completion_fn polls token status correctly (c) destroy_fn clears slots (d) No panics in FFI (e) cargo build --release passes | — | cc:done |
| 1.2 | Verify dispatch/completion round-trip with tests | test_1_2_dispatch_completion_roundtrip, test_1_2_multiple_concurrent_dispatches (5 dispatches) | 1.1 | cc:done |
| 1.3 | Verify destroy_fn invalidates plugin state with tests | test_1_3_destroy_invalidates_tokens, test_1_3_destroy_clears_all_slots (10 dispatches) | 1.1 | cc:done |
| 1.4 | Full integration test with sokr core | test_1_4_full_lifecycle (capability→dispatch→completion→destroy), test_1_4_multiple_computations (20 computations, interleaved polling) | 1.1, 1.2, 1.3 | cc:done |

### Resolution (2026-06-09)

- **1.1 dispatch_fn**: now issues a unique non-zero token per call from a
  monotonic allocator and stores a `Complete` entry in a fixed-capacity static
  table. DoD (a) met.
- **1.1 completion_fn**: looks the token up, reports its status, and **consumes**
  the slot; a second poll disclaims with `NotFound` (the core surfaces
  `Failed`). DoD (b) met.
- **1.1 destroy_fn**: clears every outstanding slot and resets the allocator, so
  post-destroy queries are no longer recognized. DoD (c) met.
- **1.2 / 1.3 / 1.4 tests**: the named tests now exist in
  `crates/sokr-cpu/tests/plugin_contract.rs` and drive the plugin through the
  real `sokr` core (serialized to honor the single-threaded invariant).
- **Capability**: claims only `ir_format == "sokr-noop"`, disclaiming everything
  else with `CapabilityDenied` (no capability lie).
- **CI**: `sokr-cpu` tests re-enabled (no longer `--exclude`d) and clippy now
  lints `--all-targets`.

## Active Sprint — Phase 2: First Real GPU Substrate (SPIR-V + Vulkan)

> Target release: `sokr-spirv` v0.1.0 + `sokr-vulkan` v0.1.0 (minor version bump from v0.2.0)
> Goal: Prove SOKR runs real GPU workloads. Async completion model. Multi-device support.

| Task | Content | DoD | Depends | Status |
|------|---------|-----|---------|--------|
| 2.1 | Scaffold `sokr-spirv`: crate, Cargo.toml, lib.rs stubs | `cargo build -p sokr-spirv` passes, no warnings | — | cc:TODO |
| 2.2 | Implement SPIR-V magic number validation | Accept `0x07230203`, reject invalid; unit tests for valid/invalid cases | 2.1 | cc:TODO |
| 2.3 | Implement SPIR-V validation via `spirv-val` | Valid shader passes, invalid shader returns `InvalidIR`; unit tests | 2.1, 2.2 | cc:TODO |
| 2.4 | Implement SPIR-V reflection (LocalSize, descriptors, entry points) | Extract metadata from valid SPIR-V; unit test matches known shader | 2.2, 2.3 | cc:TODO |
| 2.5 | Integration test: sokr-spirv with sokr core | `SokrCapabilityFn` → `Ok`, `ir_format == "sokr-spirv"` (repr 0x53505256); register/deregister cycle works | 2.2, 2.3, 2.4 | cc:TODO |
| 2.6 | Scaffold `sokr-vulkan`: crate, Cargo.toml, device/pipeline/memory stubs | `cargo build -p sokr-vulkan` passes; feature-gate GPU dependencies (ash, gpu-allocator) | — | cc:TODO |
| 2.7 | Implement `capability_fn`: Vulkan device enumeration & compute queue check | Enumerate via `vkEnumeratePhysicalDevices`, detect compute queue; unit tests for capable/denied cases | 2.6 | cc:TODO |
| 2.8 | Implement `dispatch_fn`: SPIR-V → VkShaderModule → VkComputePipeline → dispatch | Accept SPIR-V payload, create module/pipeline, `vkCmdDispatch` + fence submit; unit test with real SPIR-V | 2.6, 2.7 | cc:TODO |
| 2.9 | Implement `completion_fn`: async fence polling with timeout_ns | `vkGetFenceStatus` / `vkWaitForFences` → Pending/Complete/Failed; unit tests for each state | 2.6, 2.8 | cc:TODO |
| 2.10 | Multi-device support: register each physical device as separate substrate | Each GPU → unique `substrate_id`; unit test: 2 devices → 2 distinct substrate IDs | 2.7 | cc:TODO |
| 2.11 | Memory management: staging → device-local → readback path via `gpu-allocator` | Data round-trip: upload → compute → readback; unit test with 1M element array | 2.8, 2.9 | cc:TODO |
| 2.12 | Integration test: sokr-vulkan full lifecycle with sokr core | Register → capability → dispatch → completion → destroy; test on real GPU if available | 2.7, 2.8, 2.9, 2.10, 2.11 | cc:TODO |
| 2.13 | Benchmark: CPU vs Vulkan baseline (1M array add, 512×512 matrix mult) | Record results in `benches/RESULTS.md`; latency comparison sokr-cpu vs sokr-vulkan | 2.12 | cc:TODO |
| 2.14 | Measure SOKR dispatch overhead vs raw `ash` | Target: < 5% overhead; document results in `benches/OVERHEAD.md` | 2.13 | cc:TODO |

### Notes for Phase 2

**TDD approach**: 2.2–2.5 (spirv) and 2.7–2.12 (vulkan) are all `[tdd:required]`
(real FFI, GPU state machine, contract validation).

**Spec contract**: Phase 2 introduces async completion for the first time.
See `docs/specs/phase-2-completion-model.md` (to be written before 2.7).

**GPU CI**: Benchmarks (2.13–2.14) may skip in CI if no GPU available.
Local validation required before merge.

**Pipeline caching deferred**: VkPipelineCache optimization (reuse on SPIR-V hash, cache hit/miss
benchmark) deferred to Phase 2.1 (stretch goal). Phase 2 critical path focuses on proving async
completion model works correctly; caching is performance polish, not correctness blocker.

## Backlog

- Propose an additive `context: *mut c_void` vtable field to sokr core so the
  plugin can drop the static completion table and learn its own `substrate_id`
  (see `crates/sokr-cpu/ARCHITECTURE.md` §5). Upstream change on `sokr-rs/sokr`.

See TODO.md for Phase 3+ (CUDA, Metal, Python, WebGPU, etc.).

## Archive

### sokr-cpu Phase 1 — v0.2.0 (2026-06-09)

Tasks 1.1–1.4 complete (see the Active Sprint table and Resolution above). The
two former Backlog items both shipped in v0.2.0:

- **Benchmark** — `crates/sokr-cpu/benches/cpu_roundtrip.rs` is now a declared
  `[[bench]]` (`harness = false`) driving the real `dispatch → completion` path
  through sokr core (median ~60 ns). The repo-root `benches/` orphan was removed.
- **`no_std`** — `sokr-cpu` builds with `--no-default-features` (CI-enforced);
  the std-based tests/example/benchmark keep the default `std` feature.

---

**Harness Integration**: Use `/harness-work all` to execute all tasks in order
(4 tasks → Breezing mode auto-selected).
