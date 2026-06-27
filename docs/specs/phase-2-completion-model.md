# Phase 2: Async Completion Model Spec

> **Status**: Spec contract for sokr-spirv v0.1.0 + sokr-vulkan v0.1.0
> **Date**: 2026-06-27

---

## Overview

Phase 1 (sokr-cpu) proved the SOKR contract with synchronous dispatch/completion:
- `dispatch_fn` executes immediately on the calling thread
- `completion_fn` returns `Complete` instantly

Phase 2 introduces **async completion** for the first time:
- `dispatch_fn` submits work to GPU and returns a completion token
- `completion_fn` polls token status: `Pending` → `Complete` or `Failed`
- Multiple poll cycles allowed; token consumed only on final state

This spec defines the behavior contract that both IR plugins (sokr-spirv) and substrate plugins (sokr-vulkan) must honor.

---

## SPIR-V IR Plugin Contract (sokr-spirv)

### Capability

**Claim**: `ir_format == 0x53505256` (ASCII "SPIRV")

**Responsibility**: Validate that binary is valid SPIR-V before dispatch.

### Validation Rules

1. **Magic number**: First 4 bytes must be `0x07230203` (little-endian)
   - Reject if absent or different
   - Return `SokrError::InvalidIR`

2. **Binary size**: Non-zero length required
   - Reject if zero-length
   - Return `SokrError::InvalidIR`

3. **Structured validation**: Run via `spirv-val` tool or equivalent
   - Reject if validation fails
   - Return `SokrError::InvalidIR`
   - Error message must include spirv-val stderr

4. **Reflection** (informational, non-blocking):
   - Extract workgroup size (LocalSize decoration)
   - Extract descriptor bindings (Uniform, StorageBuffer, Image, Sampler)
   - Extract entry point names
   - If reflection fails, log warning but do not fail dispatch

### Acceptance

If all validation passes, return `SokrCapabilityOk { estimated_latency_ns: 0 }`.
(SPIR-V validation is synchronous; actual GPU dispatch is delegated to substrate.)

---

## Vulkan Substrate Plugin Contract (sokr-vulkan)

### Capability

**Claim**: `substrate_type == "gpu"` (or equivalent hardware identifier)

**Enumeration**: 
- Query all physical devices via `vkEnumeratePhysicalDevices`
- Each device with `VK_QUEUE_COMPUTE_BIT` support is capable
- Register each device as a separate substrate instance (distinct `substrate_id`)

### Dispatch

**Input**: SPIR-V binary (from sokr-spirv IR plugin)

**Steps**:
1. Create `VkShaderModule` from SPIR-V binary
2. Create `VkComputePipeline` with shader module
3. Allocate GPU memory for input/output buffers (if needed)
4. Create `VkCommandBuffer` with `vkCmdDispatch`
5. Submit to compute queue with `VkFence` for synchronization
6. Return unique `completion_token` (64-bit opaque value)

**Error handling**:
- Invalid SPIR-V → `SokrError::InvalidIR` (should not reach dispatch if IR plugin validated correctly)
- Out-of-GPU-memory → `SokrError::ResourceExhausted`
- Device error → `SokrError::HardwareError`
- Submission failed → `SokrError::DispatchFailed`

### Completion

**Input**: `completion_token` from dispatch

**States**:
1. **Pending**: GPU work still in flight
   - Call `vkGetFenceStatus` on internal fence
   - If still pending after `timeout_ns`, return `Pending`

2. **Complete**: GPU work finished successfully
   - Fence signaled with `VkResult::VK_SUCCESS`
   - Read back results from GPU memory
   - Free fence and command buffer resources
   - Return `Complete`

3. **Failed**: GPU work failed or timeout exceeded
   - Fence signaled with error (e.g., device lost)
   - Or `timeout_ns` exceeded without completion
   - Free resources
   - Return `Failed` with optional error context

**Polling invariant**: Multiple polls allowed for same token in `Pending` state.
Once `Complete` or `Failed` returned, token is invalidated.
Polling with same token again returns `NotFound` (core surfaces `Failed`).

### Destroy

**Behavior**: On deregistration, clean up all:
- Pending fences
- Command buffers
- Shader modules
- Pipelines
- GPU memory allocations

Once `destroy_fn` is called, all outstanding tokens are invalidated.

---

## Memory Model

### Staging Pattern

For data transfer between host and GPU:

```
Host memory (input)
    ↓ [stage]
Staging buffer (host-visible, pinned)
    ↓ [dma]
Device-local GPU memory
    ↓ [compute]
Device-local GPU memory (output)
    ↓ [dma]
Staging buffer (host-visible)
    ↓ [readback]
Host memory (result)
```

### Allocation Strategy

- Use `gpu-allocator` crate for sub-allocation
- Pool staging buffers to avoid repeated allocation
- Mark GPU memory as `VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT` for compute
- Align to device limits (e.g., `minMemoryMapAlignment`)

---

## Device Registration

Each physical device becomes a separate substrate instance:

```
Device 0 (NVIDIA RTX 3090)  → substrate_id = N
Device 1 (Intel Arc A770)   → substrate_id = N+1
Device 2 (AMD RX 6900 XT)   → substrate_id = N+2
```

Capability is evaluated **per-device**:
- Device 0 claims `SokrCapabilityOk` if compute-capable
- Device 1 claims independently (not affected by Device 0 state)

---

## Testing & Validation

### Unit Tests

**sokr-spirv**:
- Valid SPIR-V binary accepted
- Invalid magic number rejected
- Zero-length binary rejected
- Structured validation error propagated
- Reflection metadata extracted correctly

**sokr-vulkan**:
- Device enumeration returns count ≥ 0
- Compute capability detected on mock/real device
- Dispatch returns valid token
- Completion returns Pending then Complete
- Token consumed after terminal state
- Reuse of consumed token returns NotFound
- Timeout enforced in completion polling
- Multi-device: 2+ devices register as distinct substrates

### Integration Test

Full lifecycle with sokr core:
```
Register sokr-vulkan (N devices)
For each device:
  Capability(ir_format="spirv") → Ok
  Dispatch(spirv_binary) → token
  Completion(token) → Pending (may loop)
  Completion(token) → Complete
  Reuse token → NotFound
Deregister sokr-vulkan
```

### CI Considerations

- Vulkan tests can skip on CI runners without GPU (return `CapabilityDenied` gracefully)
- CPU plugin (Phase 1) always runs to prove contract stability
- Benchmarks (2.13–2.14) require local GPU validation before merge

---

## References

- SOKR Core Contract: `sokr-rs/sokr` — `SokrSubstratePlugin`
- SPIR-V Spec: Khronos SPIR-V Registry
- Vulkan Spec: Khronos Vulkan Registry
- Phase 1 Spec: `sokr-plugins/crates/sokr-cpu/ARCHITECTURE.md`
