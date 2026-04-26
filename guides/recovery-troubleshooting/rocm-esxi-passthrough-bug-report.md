# ROCm 6.4 + ESXi PCI Passthrough — gfx1100 Bug Report
## llama.cpp crashes during Host→Device tensor transfer

> **Bug observed during production operation in 2025–2026.
> Documented for the community after our migration to Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0-green.svg)](https://www.vmware.com/products/esxi-and-esx.html)
[![ROCm](https://img.shields.io/badge/ROCm-6.4.0-orange.svg)](https://rocm.docs.amd.com/)
[![GPU](https://img.shields.io/badge/GPU-W7800%20gfx1100-red.svg)](https://www.amd.com/)

---

## Status

**Bug is active as of ROCm 6.4.0 / kernel 6.8.0.** All workarounds attempted
in our environment failed to resolve it. We migrated affected workloads to
**baremetal Ubuntu** (no hypervisor) where ROCm functions correctly with the
same hardware.

ROCm 6.5 (not yet available at time of writing) may resolve the underlying
SMU firmware mismatch and possibly the passthrough crash.

---

## Summary

LLM inference using llama.cpp on AMD Radeon Pro W7800 GPU (gfx1100, RDNA3)
in VMware ESXi PCI passthrough crashes consistently during Host→Device tensor
transfer. The crash originates inside `libhsa-runtime64.so.1` (closed-source
AMD library) and is not interceptable from llama.cpp.

**The same hardware works correctly on baremetal Ubuntu** with identical
ROCm version, kernel and llama.cpp build.

---

## Environment

| Component | Value |
|---|---|
| Hypervisor | VMware ESXi 8.0 |
| GPU | AMD Radeon PRO W7800 48GB · gfx1100 (RDNA3) |
| Guest OS | Ubuntu 24.04 LTS (Noble) |
| Kernel | 6.8.0-106-generic |
| `amdgpu` driver | 6.12.12 (DKMS) |
| ROCm version | 6.4.0 |
| llama.cpp | b8472 (master) with patches (see below) |
| VM RAM | 72GB |
| VM disk | 180GB |
| Test model | Mistral Small 3.2 24B Q8_0 (~24GB) |

---

## Symptoms

llama.cpp loads the model up to ~50% of VRAM and crashes with `SIGABRT`:

```
#32 ggml_backend_cuda_buffer_set_tensor(...)
#33 llama_model_loader::load_all_data(...)
...
#10–#31 ?? () from libhsa-runtime64.so.1
        ?? () from libamdhip64.so.6
```

The frames `#10–#31` show no symbol names because `libhsa-runtime64` is
closed-source — there is no way to identify which specific HSA function fails.

### Aggravating factor: SMU firmware mismatch

Kernel logs show:

```
amdgpu: smu driver if version = 0x0000003d
amdgpu: smu fw if version = 0x00000040
amdgpu: SMU driver if version not matched
```

The GPU firmware (78.127.0) is newer than what ROCm 6.4 supports. The GPU
resets periodically as a result. This may or may not be related to the
Host→Device transfer crash — we could not isolate the two issues
definitively.

---

## What Works

- `rocm-smi` detects the GPU correctly ✅
- `rocminfo` shows `gfx1100` with `KERNEL_DISPATCH` active ✅
- `llama-cli --list-devices` detects `ROCm0: W7800 46GB` ✅
- CPU inference (`-ngl 0`) works perfectly ✅
- llama.cpp compilation with HIP succeeds ✅

---

## What Fails

- Any operation that transfers memory to VRAM crashes inside `libhsa-runtime64`
- `-ngl 1` through `-ngl 99` all fail at the same point
- Tested workarounds (see below) had no effect

---

## Patches Applied to llama.cpp (ineffective for this bug)

These patches were applied during debugging. **None resolved the crash**
because the failing code is in the closed-source `libhsa-runtime64`, not in
llama.cpp. They are documented here for completeness.

### 1. `src/llama.cpp` — Early return in `llama_params_fit`

```cpp
// early return if n_gpu_layers already set by user
if (mparams->n_gpu_layers != llama_model_default_params().n_gpu_layers) {
    return;
}
```

Avoids unnecessary GPU sync at startup.

### 2. `ggml/src/ggml-backend.cpp` — try/catch in synchronize

Lines 1744 and 1755: calls to `ggml_backend_sched_synchronize` disabled.

### 3. `ggml/src/ggml-cuda/ggml-cuda.cu` — sync disabled in buffer ops

```cpp
// Line 648: set_tensor — synchronous cudaMemcpy instead of async + sync
CUDA_CHECK(cudaMemcpy((char *)tensor->data + offset, data, size,
                      cudaMemcpyHostToDevice));

// Lines 656, 672, 685: sync disabled in get_tensor, cpy_tensor, buffer_clear
// disabled: crashes under ESXi passthrough ROCm/gfx1100
```

### 4. `ggml/src/ggml-cuda/ggml-cuda.cu` — backend synchronize disabled

```cpp
static void ggml_backend_cuda_synchronize(ggml_backend_t backend) {
    // disabled: crashes under ESXi passthrough ROCm/gfx1100
    GGML_UNUSED(backend);
}
```

---

## Environment Variables Tested (none resolved the crash)

| Variable | Result |
|---|---|
| `HSA_ENABLE_SDMA=0` | No effect |
| `AMDGPU_ENABLE_SDMA=0` | No effect |
| `GPU_MAX_HW_QUEUES=1` | No effect |
| `HSA_OVERRIDE_GFX_VERSION=11.0.0` | No effect |
| `GPU_SINGLE_ALLOC_PERCENT=100` | No effect |
| `HSA_IGNORE_SRAMECC_MISREPORT=1` | No effect |
| `AMDGPU_IGNORE_SMU_VERSION_MISMATCH=1` | No effect |

---

## ESXi Configuration (verified correct)

Relevant VM `.vmx` parameters:

```
pciPassthru0.id              = "<bus>:<device>.<function>"
pciPassthru0.deviceId        = "0x7449"
pciPassthru0.vendorId        = "0x1002"
pciPassthru.64bitMMIOSizeGB  = "256"
pciPassthru.use64bitMMIO     = "TRUE"
pciPassthru.RelaxACSforP2P   = "TRUE"
```

BAR0 inside the VM:

```
Memory at <addr> (64-bit, prefetchable) [size=64G]   ← correct, full BAR mapped
```

Kernel command line (`/etc/default/grub`):

```
GRUB_CMDLINE_LINUX_DEFAULT="iommu=pt"
```

The PCI passthrough configuration is **correct** — the GPU is fully exposed to
the VM with the entire BAR space mapped. The crash is not a passthrough
configuration issue; it is a runtime issue inside HSA when running under the
hypervisor.

---

## Solutions

### Option A — Move to baremetal (RECOMMENDED)

Install Ubuntu 24.04 directly on a host disk, no hypervisor. ROCm works
correctly with this exact GPU on baremetal. This is what we ultimately did
for our production AI workloads.

**Trade-off:** lose the operational benefits of virtualization (snapshots,
live migration, multi-tenant isolation) for that specific host.

### Option B — Wait for ROCm 6.5

ROCm 6.5 (release pending) should resolve the SMU firmware version mismatch
and may fix the passthrough crash. We have not yet validated this.

### Option C — LD_PRELOAD wrapper around libhsa-runtime64 (NOT IMPLEMENTED)

In theory, a `.so` wrapper that intercepts the failing HSA calls before they
reach `libhsa-runtime64` could work around the bug. In practice this is hard
because:

1. `libhsa-runtime64` is closed source
2. Failing functions appear as `?? ()` in the backtrace with no symbols
3. AMD does not publish debug symbols
4. Reverse engineering to identify the problematic functions and implementing
   alternatives via direct BAR access is days of work with uncertain outcome

We documented the approach but did not implement it.

### Option D — GPU firmware downgrade

In principle one could downgrade the GPU firmware to a version that matches
ROCm 6.4 expectations. We did **not** attempt this — it is risky, may brick
the GPU, and is not officially supported.

---

## How to Reproduce

If you have access to similar hardware and can confirm/refute our finding,
the minimal reproduction is:

1. Install ESXi 8.0 with the AMD W7800 in PCI passthrough
2. Create Ubuntu 24.04 VM with the GPU passed through
3. Install ROCm 6.4 following the standard procedure
4. Build llama.cpp with HIP support
5. Attempt to load any model larger than ~10GB with `-ngl 99`
6. Observe SIGABRT inside `libhsa-runtime64`

If you reproduce — or fail to reproduce — please open an issue with your full
environment details.

---

## Related upstream issues

- AMD ROCm GitHub: search for "ESXi passthrough W7800" or "gfx1100 hypervisor"
- llama.cpp GitHub: search for "HIP crash buffer_set_tensor"

At the time of writing, no upstream issue had a definitive resolution for
this specific combination.

---

## Conclusion

W7800 GPU passthrough to a VMware ESXi guest **works correctly for detection
and basic ROCm operation** but **fails for actual GPU compute workloads
involving Host→Device tensor transfer** as of ROCm 6.4.

For production AI/ML workloads on this hardware, **baremetal is currently the
only reliable option**. We hope ROCm 6.5 or later releases resolve this,
restoring the option of virtualized deployment.

This document is published in the spirit of helping other operators avoid the
weeks of debugging we invested. If you find a working solution, please open
an issue or pull request.

---

## Disclaimer

This bug report describes our specific environment and findings. Behavior may
differ with different ESXi releases, ROCm versions, kernel versions, GPU
firmware revisions or motherboard BIOS settings.

We do not claim this is a bug in any specific component — it is an
incompatibility we observed and could not resolve. The root cause may lie in
ESXi PCI passthrough handling, in `libhsa-runtime64`, in the SMU firmware
mismatch, or in some interaction between them.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
