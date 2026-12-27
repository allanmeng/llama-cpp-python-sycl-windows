[English](README_EN.md) | [中文](README.md)

# llama-cpp-python-sycl-windows

Pre-built [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) wheels with **Intel Arc GPU (SYCL)** acceleration for Windows.

Compiled from [JamePeng's fork](https://github.com/JamePeng/llama-cpp-python) which adds SYCL support for Intel Arc GPUs.

---

## Latest Release Notes (v0.4.12+sycl · 2026-12-27)

**Key highlights: warm runs are flat to slightly better (generation +3–5%, image encode −3–5%, prefill flat) + upstream 0.4.12 (native sampler sampling, streaming detokenization fixes, MTMD batch transfer) + plugin needs zero changes**

- Upgraded to llama-cpp-python **0.4.12** (based on JamePeng `f6549f0`; version bump `39cddf2`; **49 commits** since 0.4.11's `6c8a126`; llama.cpp `e922afc6` → **`9835ebd03`**, **225 commits** past b13496 with **9 SYCL-side changes**; llama.cpp 1.2.0 / GGML 1.3.0 / RPC 12 unchanged; zero local patches)
- **⚠️ This release is an API-breaking one (this plugin is unaffected)**: `llama_context_params` adds `kv_offload_dir` (**ABI change; self-builders must rebuild**); `Llama()` raises `TypeError` for `use_mmap` / `use_mlock` / `use_direct_io` / `last_n_tokens_size` / `mul_mat_q` / `draft_model` (use `load_mode` / `penalty_last_n` / `speculative=SpecConfig(...)`); `LlamaGrammar.from_*` drops `verbose`; server drops `--last_n_tokens_size` / `--mul_mat_q`, and `--draft_model prompt-lookup-decoding` becomes `ngram-map-k`
- **✅ Plugin: zero changes**: `comfyui-sg-llama-cpp` filters kwargs with `inspect.signature`, so removed legacy keys are ignored automatically; static comparison shows `Llama.__init__` **76 → 72 params**, `create_chat_completion` **55**, `GenericMTMDChatHandler.__init__` **6** (last two unchanged); all seven handlers present; **three real image runs (cold / warm default / warm 4096) all completed normally**
- **🚀 Measured performance (Intel Arc B580, same-input comparison against 0.4.11 warm runs)**: generation **101.93 → 105.29 t/s (+3.3%, default 2080 tokens)** / **96.00 → 101.03 t/s (+5.2%, 4032 tokens at max=4096)**; image encode **460 → 448 ms (−2.6%)** / **1213 → 1154 ms (−4.9%)**; prefill (image decode batch wall time) 1461 → 1495 ms / 2621 → 2574 ms (within ±2%). **The 9 SYCL commits contain no targeted optimization for this model; `#32750` dense ESIMD/XMX showed no prefill gain here**
- **⚠️ The `prompt eval` line is mis-attributed in this release — do not compare it across versions**: warm run ② reports 315 ms (shorter than the 1495 ms its own image batches took), warm run ③ reports 17.89 s (image batches took 2.57 s); 0.4.11 reported 1733.53 ms / 3111.19 ms, which did match. Cause: the new MTMD direct path goes through `llama_process(LLAMA_PROCESS_TYPE_DECODE)`, and the `llama_batch_ext` decode entry calls `synchronize()` before queueing, sweeping wall-clock between queue operations into the prompt bucket. **This page uses "image decode batch wall time" for prefill**
- **Main upstream features**: `generate()` now uses native `llama_sampler_sample()` (RTX 5090: +21.46% peak, mostly 1–6%); streaming detokenization decodes only new tokens (fixes missing spaces in Nanbeige4.3 and others; upstream streaming time −96.9% to −97.5%); XTC candidate index fix; chat forwards `penalty_last_n` / `dynatemp_range` / `dynatemp_exponent` / `min_keep` / `grammar_lazy`; MTMD `assistant_prefill`; `active_loras` / `control_vector` applied during prefill and image evaluation; Phonon / Pocket TTS sentence splitting; `n_layer_offload()`, `LLAMA_MAX_POOL_SPANS` = 64, `llama_batch_ext_add_embd_tensor()`; MTMD batch transfer (`mtmd_batch_clear` / `mtmd_batch_transfer_output` / `mtmd_helper_decode_batch_chunk`; logs show the new mixed-input tensors `inp_mixed_embd` / `inp_mixed_tokens` / `inp_mixed_slots`)
- **Memory footprint (+15 MiB)**: `SYCL0 compute buffer` **505.0000 MiB**, `SYCL_Host` **33.0254 MiB** (0.4.11: 490.0000 / 33.0254 — compute **+15.00 MiB**, host unchanged); all three runs reported `matches expectation`. **Text-only smoke is still 490.0000 MiB**, so the 15 MiB appears only on the multimodal mixed-input graph
- **Packaging unchanged (Option A slim), still 6 exclusions**: `dnnl.dll`, `mkl_core.3.dll`, `mkl_sycl_blas.6.dll`, `mkl_tbb_thread.3.dll`, `tbb12.dll`, `mkl_intel_thread.3.dll` (only 5 produced in `lib/` this time, `mkl_tbb_thread.3.dll` absent, all excluded, zero leakage); **`call setvars.bat` must stay in the launcher**. `ggml-sycl.dll`'s import set is identical to 0.4.11 — no new third-party DLLs
- **Wheel 54.04 → 68.40 MiB (71,721,039 B, md5 `ea86f4b18a656267e059d9df88e0bcf4`)**: the growth is almost entirely `ggml-sycl.dll` (95.44 → 128.20 MB, +31.24 MiB raw, +14.4 MiB compressed); layout is still **51 entries / 28 `.py` / 15 DLL paths** (no `.py` added or removed)
- **SYCL environment variables +6, none removed, none renamed**: new `GGML_SYCL_FA_DPAS_F16_KV` (0), `GGML_SYCL_FA_DPAS_Q8_0_RETILE` (0), `GGML_SYCL_DENSE_ESIMD_MAX_COLS` (per weight type by default), `GGML_SYCL_DENSE_ESIMD_MIN_WEIGHTS` (16 MiB), `GGML_SYCL_DENSE_ESIMD_GM` (8), `GGML_SYCL_DENSE_ESIMD_KRANGES` (-1); existing defaults unchanged (`VRAM_CHECK` = 1, `ENABLE_GRAPH` = 0)
- **⚠️ Build note**: the first build compiled all 278 targets (about 12.5 min) but failed in the wheel step — scikit-build-core 0.10.7 raised `FileNotFoundError: ...\wheel\scripts` (the empty `scripts` dir vanished, cause unknown, likely transient); **the retry succeeded in 11 min 56 s**; macros `XMX: yes` / `GRAPH: yes` / `LEVEL_ZERO: yes` / `VMM: yes` / `DNNL: yes` / `F16: no`; device `[level_zero:gpu:0]` / 160 CU / 12526 MB / `Reorder=Y`
- **⚠️ Known integration note (since 0.3.48): hybrid vision model + `ctx_checkpoints=0` first-decode crash** — keep the default `-1`; the official plugin defaults to `-1` since `1f0fc15`. **All three runs here used `-1`; still not re-tested specifically**

**🚀 Measured performance (Qwen3.5-4B vision model + image, 0.4.12, Intel Arc B580):**

> Same machine as 0.4.11 (B580 / oneAPI 2026.2 / driver `1.17.39894+6`). **Three real runs in this release**: ① cold default, ② warm default, ③ warm `vision_image_max_tokens=4096` (run only once).
>
> ⚠️ Since 0.4.11, `#33377` caps the default image size at 2116 tokens: the same 1792×2304 image still defaults to 2080 tokens (`1280×1664`).

| Metric | Warm 4096 | Warm default | Cold default |
|--------|-----------|--------------|--------------|
| Image input | 1792×2304 | 1280×1664 | 1280×1664 |
| Vision / prompt tokens | 4032 / 4059 | 2080 / 2107 | 2080 / 2107 |
| Image encode | **1154 ms** | **448 ms** | 7961 ms |
| Image decode batches | 1116 + 1458 ms | 1139 + 356 ms | 1403 + 353 ms |
| Generation | **101.03 t/s** | **105.29 t/s** | 46.12 t/s |
| Total (image timing) | 39.39 s | 16.80 s | 98.64 s |
| Prompt executed | 41.06 s | 18.45 s | 108.40 s |
| `load time` | 130.76 ms | 130.16 ms | 51824.66 ms |
| Compute buffers | 505.00 / 33.03 MiB | same | same |

**Comparison against 0.4.11 warm runs (same input):**

| Item | Default 2080 tokens | max=4096 (4032 tokens) |
|------|---------------------|------------------------|
| Image encode | 460 → 448 ms (−2.6%) | 1213 → 1154 ms (−4.9%) |
| Image decode (prefill batch time) | 1461 → 1495 ms (−2.2%) | 2621 → 2574 ms (+1.8%) |
| Generation | 101.93 → **105.29 t/s** (+3.3%) | 96.00 → **101.03 t/s** (+5.2%) |
| Total time | 20.51 → 16.80 s | 24.26 → 39.39 s (single run, includes the mis-timed bucket) |
| Compute buffers | 490.00 / 33.03 → 505.00 / 33.03 MiB | same |

> **Warm-run verdict: flat to slightly better.** Generation +3.3% / +5.2%, image encode −2.6% / −4.9%, prefill batch time within ±2%; the 9 SYCL commits contain no targeted optimization for this model, and `#32750` dense ESIMD/XMX showed no gain here.
>
> **Do not compare `prompt eval` across versions**: ② reports 315 ms (less than its own 1495 ms of image batches) and ③ reports 17890 ms (image batches took 2574 ms) — both come from timing attribution in the new MTMD direct path (`llama_process` → `decode(batch_ext)` starts with `synchronize()`). 0.4.11's 1733.53 / 3111.19 ms did match reality.
>
> **Run ③'s 39.39 s (vs 0.4.11's 24.26 s) was run only once**, and the extra ~15 s sits entirely in the mis-timed prompt bucket, so it cannot be attributed — no conclusion is drawn and it was not re-tested; encode / prefill / generation did not regress.
>
> **Cold run 108.40 s (0.4.11: 201.27 s) is disk read plus first-time JIT** (`load time` 51.8 s vs 96.2 s, cold prompt 52.3 s vs 149.4 s) — not a speed-up; judge steady state from warm runs only.

**Wheel**: `llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl` (**68.40 MiB / 71,721,039 B**, md5 `ea86f4b18a656267e059d9df88e0bcf4`, slim build, **requires oneAPI 2026.2** and `setvars.bat` in the launcher)

> 📥 **Download oneAPI 2026.2**
>
> - Official: https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html
> - Mirror (Quark): https://pan.quark.cn/s/be61433cc224
>
> The official page is a generic entry point — **pick 2026.2 manually** in the downloader (don't accidentally install a newer or older release); the mirror is a fixed build. Close ComfyUI and any other consumer before installing, **reboot** afterwards, and make sure `call setvars.bat` is still in your launcher — the log must show `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes` and `[level_zero:gpu:0]`, otherwise the backend has **silently fallen back to CPU**.

---

## Important Changes in 0.3.39+

### 1. What Changed in llama-cpp-python-sycl-windows After 0.3.39

Starting from version 0.3.39, llama-cpp-python introduced a major **MTMD (Multi-Modal Token Decomposition) rewrite**, restructuring how vision models are supported:

| Change | 0.3.38 and Earlier | 0.3.39+ |
|--------|-------------------|---------|
| Vision model loading | Manual `clip_model_path` handler injected into `Llama()` | `mmproj_path` passed directly to `Llama()`, handler created internally |
| Vision handler class | Model-specific handlers (e.g. `Qwen3VLChatHandler`) | `GenericMTMDChatHandler` handles all vision models |
| Handler parameter passing | Direct to handler constructor | Via `chat_handler_kwargs` dict |
| Hybrid architecture models | No special handling | Use default `ctx_checkpoints=-1` (e.g. Qwen3.5); **do not pass `0`** — 0.3.48+ triggers hybrid fast-path first-decode crash |

### 2. Manual Cleanup Required for Users Upgrading from Pre-0.3.39

> **Important**: Do NOT use `pip install --upgrade` directly. Stale files from the old version may conflict with the new one. Follow these steps instead:

#### Step 1: Completely Uninstall the Old Version

```bat
pip uninstall llama-cpp-python -y
```

#### Step 2: Install the New Wheel

```bat
pip install llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl
```

#### Step 3: Update Your ComfyUI Plugin

If you use this whl in ComfyUI, you must use a plugin version adapted for 0.3.39+ (see section 3 below).

### 3. Adapted ComfyUI Plugin

The original `comfyui-sg-llama-cpp` plugin does not support the 0.3.39+ MTMD rewrite. The following fork has been adapted:

**https://github.com/allanmeng/comfyui-sg-llama-cpp**

Adaptation details:
- **`clip_model_path` → `mmproj_path`**: Passed directly to `Llama()`, no manual handler creation
- **`GenericMTMDChatHandler` parameter filtering**: Takes the union of `GenericMTMDChatHandler` ∪ `MTMDChatHandler` parameters, filtering out `force_reasoning`, `enable_thinking`, and other params not accepted in 0.3.39+
- **Added `ctx_checkpoints` option** (default `-1`): hybrid architecture models (Qwen3.5 etc. Transformer+Mamba) use the default; **do not set `0`** — 0.3.48+ triggers hybrid fast-path first-decode crash
- **`vision_image_min_tokens` default** changed from `-1` to `1024` (Qwen-VL minimum requirement)
- **Removed invalid UI params**: `vision_enable_thinking`, `vision_force_reasoning`, `vision_add_vision_id`

Installation:
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/allanmeng/comfyui-sg-llama-cpp
```

---

## 0.3.43+ Build & Deployment Notes (oneAPI 2026 / Python XPU ≥ 2.13)

### 1. Why 0.3.43 builds with oneAPI 2026

Starting from 0.3.43, the build environment was upgraded to **Intel oneAPI Base Toolkit 2026** (corresponding to Intel Deep Learning Essentials 2026.0). Reasons:

- Intel officially recommends installing the latest oneAPI / GPU driver to ensure performance and compatibility on Intel Arc B580 / B70 (Battlemage).
- 0.3.43 must be paired with a **Python XPU runtime (`intel-xpu-backend-for-pytorch` / PyTorch XPU) ≥ 2.13** (i.e. the PyTorch 2.13 stack). oneAPI 2026 matches it at the ABI and runtime level; mixing an older Python XPU backend (e.g. 2.12 + oneAPI 2025) may cause runtime mismatch.

> **Important**: If your ComfyUI / inference environment uses the PyTorch XPU stack, make sure `intel-xpu-backend-for-pytorch` is **≥ 2.13** to stay consistent with the 0.3.43 oneAPI 2026 build.

### 2. Wheel packaging: Option A (slim build, no oneAPI runtime bundled)

Starting from 0.3.45, the published wheels use **Option A (slim)**: oneAPI runtime DLLs are **NOT bundled** (`dnnl.dll`, `mkl_core.3.dll`, `mkl_sycl_blas.6.dll`, `mkl_tbb_thread.3.dll`, `tbb12.dll`, `mkl_intel_thread.3.dll` are all removed), keeping the wheel at ~36–43 MB for 0.3.45–0.4.7, ~47.5 MB for 0.4.9, ~54 MB for 0.4.11 and **~68.4 MB from 0.4.12** (0.4.9's growth came from the ESIMD fused GEMM and GDN kernels; 0.4.11's comes mainly from the XMX compat layer and device images inside `ggml-sycl.dll`; 0.4.12's comes from the `#32750` dense ESIMD/XMX device code).

> **🆕 Since 0.4.7 the exclusion list has 6 entries**: **`mkl_intel_thread.3.dll`** (38.95 MiB) is now excluded as well — the `ggml-sycl.dll` built with oneAPI 2026.2 imports it. Without the exclusion the wheel would grow from 43 MB to about 84 MB. **Like every other excluded item, this DLL is supplied by the target machine's oneAPI**, so `setvars.bat` in your launcher is not optional.

The target machine therefore **MUST have Intel oneAPI pre-installed** (the SYCL core runtime `sycl9.dll` / `OpenCL.dll` and the numeric libraries above are provided by oneAPI).

> **⚠️ Note**: `libomp140.x86_64.dll` **IS kept** in the wheel (the OpenMP preload fix depends on it) — do not delete it.

If oneAPI is not installed on the target machine, the SYCL runtime cannot load and inference will fail. Install the oneAPI Base Toolkit as described in the Prerequisites section below.

### 3. For machines that already have the oneAPI Toolkit (no manual slimming needed)

The Option A wheel contains no redundant oneAPI DLLs by design; once oneAPI is installed on the target machine, those runtimes are provided by oneAPI via `setvars.bat` or the system PATH. The wheel keeps only `libomp140.x86_64.dll` (required).

> If you are upgrading from an older version (0.3.43/0.3.44 self-contained wheels), stale oneAPI DLLs may remain in site-packages — run `pip uninstall` first, then install the new version.

### 4. PR #25880 Patch: Fix SYCL onednn fattn Long-Context Corruption

Version 0.3.43 applies a local patch from [PR #25880](https://github.com/ggml-org/llama.cpp/pull/25880) (ggml-org/llama.cpp), fixing a **use-after-return** bug in the SYCL onednn flash-attention path.

**Symptoms**: Under long contexts (n_kv ≥ ~26k, e.g. the second turn of a multi-turn conversation), the oneDNN fattn output collapses to a repeated token ("GGGGG…" pattern).

**Root cause**: The SDPA scale value is uploaded via async memcpy from a stack-local variable to a GPU device buffer. When the K/V staging kernels complete on the in-order queue before the memcpy runs, the stack frame has been recycled, and the memcpy reads garbage → the subsequent SDPA uses a wrong scale → garbled output.

**Fix**:
- Upload the scale via **synchronous memcpy** (`.wait()`), ensuring the copy completes before returning the buffer pointer
- Use a **per-device device scalar cache** (`static std::unordered_map`), uploading the scale synchronously only once and reusing the cached value on subsequent calls
- New env var `GGML_SYCL_FA_ONEDNN_MAX_KV` (default 0 = unlimited) provides an escape hatch for extremely long sequences — past the ceiling the FA falls back to the native kernel

**Difference from PR #25741**: The earlier #25741 used an unconditional `wait_and_throw()` to mask the symptom (keeping the stack frame alive long enough for the async memcpy to finish), but at the cost of ~6% PP performance per call. `#25880` fixes the root cause and has zero performance penalty on single-device setups.

---

## Prerequisites

Before installing, you must have the following:

### 1. Intel Arc GPU Driver

Download and install the latest Intel Arc GPU driver from:
https://www.intel.com/content/www/us/en/download/785597/intel-arc-iris-xe-graphics-windows.html

### 2. Intel oneAPI Base Toolkit (Required)

The SYCL runtime depends on Intel oneAPI. You do **not** need to install the full toolkit — only the following components are required:

| Component | Why needed |
|-----------|-----------|
| Intel oneAPI DPC++/C++ Compiler | Provides the SYCL compiler (icx) and `OpenCL.dll` |
| Intel oneAPI DPC++ Library | Provides `sycl9.dll` runtime (oneAPI 2026.2) |
| Intel oneAPI Math Kernel Library (oneMKL) | Provides `mkl_core.3.dll`, `mkl_sycl_blas.6.dll`, `mkl_tbb_thread.3.dll`, **`mkl_intel_thread.3.dll` (new dependency as of 0.4.7)**, and **`libimalloc.dll` (new dependency as of 0.4.9, lives in `oneAPI/mkl/2026.2/bin`)** |
| Intel oneAPI Deep Neural Network Library (oneDNN) | Provides `dnnl.dll` |
| Intel oneAPI Threading Building Blocks (oneTBB) | Provides `tbb12.dll` |

Download Intel oneAPI Base Toolkit (select individual components during install):
https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html

> **Tip:** During installation, choose "Custom Installation" and select only the components listed above to save disk space. In oneAPI 2025+, **DPC++ Library** is a component separate from the Compiler and must be ticked individually.

---

## Requirements

| Item | Requirement |
|------|-------------|
| OS | Windows 10/11 x64 |
| GPU | Intel Arc (Alchemist / Battlemage) |
| Driver | Intel Arc GPU driver (latest) |
| oneAPI | Required — DPC++ Compiler, oneMKL, oneDNN, oneTBB |

---

## Available Wheels

| Version | File | Size |
|---------|------|------|
| 0.4.12 | `llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl` | ~68.4 MB |
| 0.4.11 | `llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl` | ~54 MB |
| 0.4.9 | `llama_cpp_python-0.4.9+sycl-cp313-cp313-win_amd64.whl` | ~47.5 MB |
| 0.4.7 | `llama_cpp_python-0.4.7+sycl-cp313-cp313-win_amd64.whl` | ~43 MB |
| 0.4.6 | `llama_cpp_python-0.4.6+sycl-cp313-cp313-win_amd64.whl` | ~43 MB |
| 0.4.5 | `llama_cpp_python-0.4.5+sycl-cp313-cp313-win_amd64.whl` | ~42 MB |
| 0.4.3 | `llama_cpp_python-0.4.3+sycl-cp313-cp313-win_amd64.whl` | ~39 MB |
| 0.4.2 | `llama_cpp_python-0.4.2+sycl-cp313-cp313-win_amd64.whl` | ~37 MB |
| 0.4.1 | `llama_cpp_python-0.4.1+sycl-cp313-cp313-win_amd64.whl` | ~37 MB |
| 0.4.0 | `llama_cpp_python-0.4.0+sycl-cp313-cp313-win_amd64.whl` | ~36 MB |
| 0.3.49 | `llama_cpp_python-0.3.49+sycl-cp313-cp313-win_amd64.whl` | ~36 MB |
| 0.3.48 | `llama_cpp_python-0.3.48+sycl-cp313-cp313-win_amd64.whl` | ~36 MB |
| 0.3.47 | `llama_cpp_python-0.3.47+sycl-cp313-cp313-win_amd64.whl` | ~36 MB |
| 0.3.46 | `llama_cpp_python-0.3.46+sycl-cp313-cp313-win_amd64.whl` | ~35 MB |
| 0.3.45 | `llama_cpp_python-0.3.45+sycl-cp313-cp313-win_amd64.whl` | ~36 MB |
| 0.3.44 | `llama_cpp_python-0.3.44+sycl+pr25880-cp313-cp313-win_amd64.whl` | ~36 MB |
| 0.3.43 | `llama_cpp_python-0.3.43+sycl+pr25880+oneapi2610-cp313-cp313-win_amd64.whl` | ~109 MB |
| 0.3.41 | `llama_cpp_python-0.3.41+sycl-cp313-cp313-win_amd64.whl` | ~27 MB |
| 0.3.38 | `llama_cpp_python-0.3.38+sycl-cp313-cp313-win_amd64.whl` | ~22 MB |
| 0.3.36 | `llama_cpp_python-0.3.36+sycl-cp313-cp313-win_amd64.whl` | ~20 MB |
| 0.3.35 | `llama_cpp_python-0.3.35+sycl-cp313-cp313-win_amd64.whl` | ~19 MB |
| 0.3.34 | `llama_cpp_python-0.3.34+sycl-cp313-cp313-win_amd64.whl` | ~19 MB |
| 0.3.33 | `llama_cpp_python-0.3.33+sycl-cp313-cp313-win_amd64.whl` | ~18 MB |
| 0.3.32 | `llama_cpp_python-0.3.32+sycl-cp313-cp313-win_amd64.whl` | ~18 MB |
| 0.3.31 | `llama_cpp_python-0.3.31+sycl-cp313-cp313-win_amd64.whl` | ~174 MB |
| 0.3.30 | `llama_cpp_python-0.3.30+sycl-cp313-cp313-win_amd64.whl` | ~180 MB |

Download from [Releases](https://github.com/allanmeng/llama-cpp-python-sycl-windows/releases).

---

## Installation

### Method 1: pip install (recommended)

```bat
pip uninstall llama-cpp-python -y
pip install llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl
```

Uninstalling first ensures a clean state.

### Method 2: Manual (for embedded Python environments like ComfyUI)

1. Extract the whl file (rename to `.zip` then extract)
2. Copy the `llama_cpp` folder to your `site-packages` directory:

```
your_python\Lib\site-packages\llama_cpp\
```

---

## Usage with ComfyUI

### Add oneAPI to your startup script

After installing oneAPI, add the following line to your ComfyUI launch `.bat` file **before** starting Python:

```bat
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat" --force
```

Example `start_comfyui.bat`:

```bat
@echo off
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat" --force
......
......
"C:\python\python.exe" main.py --listen 0.0.0.0
```

---

### Create a dedicated preloader plugin

> **Note (since 0.3.45)**: The wheel uses Option A (slim) and **no longer bundles** the oneAPI runtime DLLs; it still automatically registers its own `lib/` directory, and the target machine must have oneAPI pre-installed (see "Wheel packaging" above).

To enable SYCL GPU acceleration for all llama-cpp-python based nodes in ComfyUI, create a dedicated preloader plugin.

#### Step 1: Create plugin directory

```bat
mkdir "your_comfyui\custom_nodes\sycl-preloader"
```

#### Step 2: Create `__init__.py` (empty)

```bat
echo. > "your_comfyui\custom_nodes\sycl-preloader\__init__.py"
```

#### Step 3: Create `prestartup_script.py`

```python
import os
import importlib.util
from pathlib import Path

def sycl_preloader():
    if os.name != "nt":
        return
    try:
        _spec = importlib.util.find_spec('llama_cpp')
        if not _spec:
            print("[SYCL] llama_cpp package not found")
            return
        _pkg_dir = Path(_spec.origin).parent
        for _sub in ['', 'lib', 'bin']:
            _d = _pkg_dir / _sub if _sub else _pkg_dir
            if _d.exists():
                os.add_dll_directory(str(_d))
        for _p in os.environ.get("PATH", "").split(os.pathsep):
            if "Intel" in _p and os.path.exists(_p):
                os.add_dll_directory(_p)
        print("[SYCL] DLL search paths registered")
    except Exception as e:
        print(f"[SYCL] Error: {e}")

sycl_preloader()
```

#### Why prestartup_script.py?

##### The Problem

After compiling and installing the SYCL-enabled llama-cpp-python, the GPU works correctly when called directly from a Python script. However, llama-cpp-python based plugins inside ComfyUI (such as image captioning / prompt generation plugins) fail to activate SYCL and fall back to CPU.

The root cause is a **DLL loading restriction introduced in Python 3.8+** on Windows:

> For security reasons, Python 3.8+ completely ignores the `PATH` environment variable when loading DLLs. Even if `setvars.bat` has correctly set up the oneAPI paths in `PATH`, Python will not find the SYCL DLLs through that mechanism. The only reliable way is to call `os.add_dll_directory()` explicitly within Python code before the DLLs are needed.

##### Why not bat or main.py?

- **Launch `.bat` file**: Can set `PATH` and environment variables, but cannot call Python's `os.add_dll_directory()`. The DLL restriction still applies.
- **ComfyUI `main.py`**: Appears to be an option, but `main.py` begins importing ComfyUI core modules (`import comfy.options`, etc.) at the very first line. These imports can indirectly trigger plugin loading chains, meaning `llama_cpp` may already be imported before any preload code in `main.py` has a chance to run. The timing is too late and unreliable.

##### The Solution: ComfyUI's prestartup mechanism

ComfyUI has a built-in hook called `execute_prestartup_script()`. At startup, ComfyUI scans every subfolder under `custom_nodes\` and executes any file named `prestartup_script.py` it finds there. This happens **before any plugin nodes are imported**, making it the earliest reliable point to run Python code in the ComfyUI process.

The startup order is:

```
main.py basic init
    ↓
execute_prestartup_script()  ← prestartup_script.py files run here
    ↓
Load each plugin's __init__.py / nodes.py
    ↓
Start server
```

Once the SYCL DLLs are loaded via `os.add_dll_directory()` and `ctypes.CDLL()`, the effect is **process-wide**. All subsequent llama-cpp-python based plugins (ComfyUI-QwenVL, comfyui-sg-llama-cpp, etc.) will automatically find the DLLs already in memory — no per-plugin configuration needed.

##### Why a dedicated plugin folder?

Placing `prestartup_script.py` inside an existing plugin folder (e.g. comfyui-sg-llama-cpp) is fragile — if that plugin is deleted or updated, the file disappears. The safest approach is to create a minimal dedicated plugin folder containing only two files:

```
custom_nodes\sycl-preloader\
    __init__.py          (empty)
    prestartup_script.py (SYCL DLL preloader)
```

This folder has no nodes, no dependencies, and will never be touched by ComfyUI Manager's update mechanism. It serves one purpose only: ensuring the SYCL DLLs are loaded at the right moment for the entire ComfyUI process.

---

## Recommended Parameters (ComfyUI)

| Parameter | Value |
|-----------|-------|
| `n_gpu_layers` | `-1` (all layers on GPU) |
| `n_ctx` | `4096` |
| `n_threads` | `4` |
| `n_threads_batch` | `4` |
| `ctx_checkpoints` | `-1` (default; hybrid models like Qwen3.5 use default, **do not set `0`** — 0.3.48+ triggers hybrid fast-path first-decode crash) |
| `vision_image_min_tokens` | `1024` (Qwen-VL minimum requirement) |
| `vision_image_max_tokens` | `-1` (use default) |

---

## Known Limitations

- Flash Attention on SYCL0 (Intel Arc) is implemented via the **oneDNN path** (`GGML_SYCL_DNNL`, enabled by default): on B-series (B580/B70, etc.) `GGML_SYCL_ENABLE_FLASH_ATTN` / `GGML_SYCL_FA_ONEDNN` / `GGML_SYCL_ENABLE_MKL_FA` are all enabled in practice; upstream gates oneDNN features off on **A-series (Alchemist)**, where this path is unavailable. Either way, memory usage is higher than with CUDA
- Some CLIP graph operators fall back to CPU, vision encoding performance is suboptimal
- Qwen3.5-2B (Hybrid/Recurrent architecture) may cause instability, use Qwen3-2B instead

---

## Tested Environment

| Item | Version |
|------|---------|
| GPU | Intel Arc B580 Graphics (160 CUs / 12526 MB / `Reorder=Y`) |
| Driver | SYCL 20.1 / driver `1.17.39894+6` |
| OS | Windows 11 x64 |
| Python | 3.13.11 |
| oneAPI | **2026.2.0 Build 20261001** (icx, clang 23) |
| ComfyUI | 0.33.2 |

---

## Credits

- [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) by abetlen
- [JamePeng's SYCL fork](https://github.com/JamePeng/llama-cpp-python)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) by ggml-org
