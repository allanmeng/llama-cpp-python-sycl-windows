[English](README_EN.md) | [中文](README.md)

# llama-cpp-python-sycl-windows

Pre-built [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) wheels with **Intel Arc GPU (SYCL)** acceleration for Windows.

Compiled from [JamePeng's fork](https://github.com/JamePeng/llama-cpp-python) which adds SYCL support for Intel Arc GPUs.

---

## Latest Release Notes (v0.4.11+sycl · 2026-12-20)

**Key highlights: default image token cap is now 2116 (same image 4032 → 2080 tokens, faster but half the visual detail) + both upstream 0.4.10-Milestone and 0.4.11 in one release (Qwen4, Muse Glimmer 1.5, Wuffs, SystemOne decision API) + plugin needs zero changes**

- Upgraded to llama-cpp-python **0.4.11** (based on JamePeng `6c8a126`; **66 commits** since 0.4.9's `eee0c2e`, covering **0.4.10-Milestone + 0.4.11**; llama.cpp `779b413a6` → **`e922afc6`** = **b13496** with `1.1.0 → 1.2.0` and GGML `1.1.1 → 1.3.0`, **615 submodule commits** and **34 SYCL-side changes**; zero local patches)
- **⚠️ The change to know first: default image cap is 2116 tokens (`#33377 mtmd: enforce no_realloc`)** — for the same 1792×2304 image, 0.4.9 uses **4032 tokens** (`nx=1792, ny=2304`) while 0.4.11 defaults to **2080 tokens** (`nx=1280, ny=1664`): faster, but visual detail drops. The log prints `image max tokens is capped to 2116 by default ... use --image-max-tokens to raise it`. **To restore 0.4.9-level detail, set the plugin's `vision_image_max_tokens` from `-1` to `4096` (tested in this release)**
- **🚀 Measured performance (Intel Arc B580, strict same-input comparison against 0.4.9)**: generation **97.33 → 96.00 t/s (−1.4%)**, `prompt eval` **1351.06 → 1304.65 t/s (−3.4%)**, image encode **1099 → 1213 ms (+10.4%, +114 ms absolute)**. **The 34 SYCL commits are mostly new capabilities and correctness fixes — there is no targeted optimization like 0.4.9's `#32109`, so do not expect a throughput gain**; overall it is roughly flat on identical input. Under the new default cap (2080 tokens), total time is **20.51 s** (21.40 s in 0.4.9, −4.2%, with half the vision tokens)
- **⚠️ Breaking migration (upstream 0.4.10; this plugin is unaffected)**: `LlamaBatchExt` drops `decision_order` / `decision_group`, the `llama_decision_order` enum and the `llama_batch_ext_set_decision_order` / `..._decision_group` bindings in favour of explicit `pool_span` / `attn_scope`; RPC protocol **10 → 12**. **Every symbol was grepped against the plugin source — zero references**
- **MTMD media ABI alignment**: Python video metadata and media-init layouts now match llama.cpp `e43fe3ba5` (**self-builders must rebuild from the matching vendor revision**; this wheel was rebuilt at `e922afc6`); Wuffs replaces `stb_image` for image metadata/RGB decoding (JPEG / PNG / GIF / BMP / TGA / PPM / PGM; convert PSD / HDR to PNG or JPEG first; default chat still uses Pillow), 16 MiB video buffer chunks on Windows, and per-request `video_no_pixel_aspect` / `audio_resample_sinc` overrides
- **Upstream features outside this plugin's path**: Qwen4-35B-A3B day-one support, Muse Glimmer 1.5 image/video, SystemOne `Llama.create_decision()` (17 heads), `n_layer_swa()` / `n_swa()` / `state_seq_compat_id()` / `uses_kv_rows()` / `n_spans_max()` / `n_embd_nextn()`, `PTQ1_0` ternary quantization, CJK single-token detokenization **−28.8% to −30.4%**
- **Packaging unchanged (Option A slim), still 6 exclusions**: `dnnl.dll`, `mkl_core.3.dll`, `mkl_sycl_blas.6.dll`, `mkl_tbb_thread.3.dll`, `tbb12.dll`, `mkl_intel_thread.3.dll` (only 5 of them are produced in `lib/` this time, all excluded, zero leakage); **`call setvars.bat` must stay in the launcher**. `ggml-sycl.dll`'s import set is identical to 0.4.9 — no new third-party DLLs
- **Wheel 47.54 → 54.04 MiB (56,667,461 B, md5 `c523eaf8c41af17411bc0951c4706a98`)**, driven mainly by `ggml-sycl.dll` (82.38 → 95.44 MB, +12.46 MiB); layout is **51 entries / 28 `.py` / 15 DLL paths** (new `llama_decision.py`, `_decision_runtime.py`)
- **Plugin compatibility: zero changes needed**: `Llama.__init__` **76 params**, `create_chat_completion` **55 params**, `GenericMTMDChatHandler.__init__` **6 params** — identical to 0.4.7 / 0.4.9; all seven handlers present; **three real image runs (cold / warm default / warm 4096) all completed normally**. [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) needs no changes
- **Memory footprint (changed)**: `SYCL0 compute buffer` **490.0000 MiB**, `SYCL_Host` **33.0254 MiB** (0.4.9: 513.0216 / 28.0254 — compute −23.02 MiB, host +5.00 MiB, **net −18.02 MiB**); all three runs reported `matches expectation`
- **SYCL environment variables +7, none removed (source-literal count 48 → 55)**: new `GGML_SYCL_ENABLE_COMMU_FAST` (`0`), `GGML_SYCL_GRAPH_RECORD_THRESHOLD` (`8`), `GGML_SYCL_LIGHTNING_INDEXER` (`0`), `GGML_SYCL_LIGHTNING_INDEXER_XMX_TYPES` (`7`), `GGML_SYCL_LIGHTNING_INDEXER_XMX_SHAPES` (`255`), `GGML_SYCL_XMX_EMULATED_HW` (`0`); `GGML_SYCL_BMG_VRAM_CHECK` is renamed `GGML_SYCL_VRAM_CHECK` (`1`, old name still read as fallback). `GGML_SYCL_ENABLE_GRAPH` still defaults to `0`
- **⚠️ Cold run 191.44 s (0.4.9: 181.94 s, +5.2%) is a larger one-off JIT**: `load time` 96.2 s, cold `prompt eval` 149.4 s (with only half the input tokens this time); `ggml-sycl.dll` 82.38 → 95.44 MB. Once cached, `load time` drops back to ~131 ms — **ignore the first run after an upgrade or driver change**
- **Build note**: clean single pass (**11 min 42 s**); macros `XMX: yes` / `GRAPH: yes` / `LEVEL_ZERO: yes` / `VMM: yes` / `DNNL: yes` / `F16: no`; device `[level_zero:gpu:0]` / 160 CU / 12526 MB / `Reorder=Y`
- **⚠️ Known integration note (since 0.3.48): hybrid vision model + `ctx_checkpoints=0` first-decode crash** — keep the default `-1`; the official plugin defaults to `-1` since `1f0fc15`. **All three runs here used `-1`; still not re-tested specifically**

**🚀 Measured performance (Qwen3.5-4B vision model + image, 0.4.11, Intel Arc B580):**

> Same machine as 0.4.9 (B580 / oneAPI 2026.2 / driver `1.17.39894+6`). ⚠️ **Three real runs in this release**: ③ warm with `vision_image_max_tokens=4096` (same input as 0.4.9), ② warm default, ① cold default.
>
> ⚠️ **Since 0.4.11, `#33377` caps the default image size at 2116 tokens**: for the same 1792×2304 image, 0.4.9 uses **4032 tokens** and 0.4.11 defaults to **2080 tokens**. **② is not the same input as 0.4.9 and cannot be compared directly**; only **③ is a strict same-input comparison**.


| Metric | Warm (max=4096) | Warm (default cap) | Cold (default cap) |
|--------|------------------|--------------------|--------------------|
| Image input | 1792×2304 | 1280×1664 | 1280×1664 |
| Vision / prompt tokens | 4032 / 4059 | 2080 / 2107 | 2080 / 2107 |
| Image encode | **1213 ms** | 460 ms | 7831 ms |
| Image decode | 1146 + 1475 ms | 1108 + 353 ms | 1393 + 354 ms |
| `prompt eval` | **1304.65 t/s** | 1215.44 t/s | 14.10 t/s |
| Generation | **96.00 t/s** | 101.93 t/s | 46.89 t/s |
| Total (image timing) | 24.26 s | 20.51 s | 191.44 s |
| Prompt executed | 25.93 s | 22.13 s | 201.27 s |
| `load time` | 135.65 ms | 131.13 ms | 96215.74 ms |
| Compute buffers | 490.00 / 33.03 MiB | same | same |

**Same-input comparison against 0.4.9 (all warm, 1792×2304 / 4032 / 4059):**

| Item | 0.4.9 | 0.4.11 (max=4096) | Delta |
|------|-------|---------------------|-------|
| Image encode | 1099 ms | 1213 ms | +10.4% |
| `prompt eval` | 1351.06 t/s | 1304.65 t/s | -3.4% |
| Generation | 97.33 t/s | 96.00 t/s | -1.4% |
| Output tokens | 1144 | 1213 | longer output; total time not directly comparable |
| Compute buffers | 513.02 / 28.03 MiB | 490.00 / 33.03 MiB | -18.02 MiB combined |

> **On identical input this release is essentially flat**: generation -1.4%, `prompt eval` -3.4% (same order as the +/-1% run-to-run spread seen across 0.4.7->0.4.9), image encode +10.4% (+114 ms absolute; still 89% faster than 0.4.6's 11158 ms). **The 34 SYCL commits are mostly new capabilities and correctness fixes; there is no targeted optimization like 0.4.9's `#32109`, so no throughput gain is expected.**
>
> **Under the new default cap it is faster overall**: run 2 (2080 tokens) totals **20.51 s**, 4.2% faster than 0.4.9's 21.40 s, with image encode 1099 -> 460 ms; the trade-off is reduced visual detail. For 0.4.9-level detail set `vision_image_max_tokens=4096` (run 3); context and time return to the 4032-token level.
>
> **Why run 2 generates 101.93 t/s versus 96.00 t/s on the 4032-token run**: the context is 2107 instead of 4059 tokens, so attention does less work - expected. Only run 3 shares the context length.
>
> **Cold run 191.44 s vs 0.4.9's 181.94 s (+5%) is a larger one-off JIT cost** (`load time` 89.5 -> 96.2 s), not a steady-state regression; once cached it falls back to ~131 ms.

**Wheel**: `llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl` (**54.04 MiB / 56,667,461 B**, md5 `c523eaf8c41af17411bc0951c4706a98`, slim build, **requires oneAPI 2026.2** and `setvars.bat` in the launcher)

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
pip install llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl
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

Starting from 0.3.45, the published wheels use **Option A (slim)**: oneAPI runtime DLLs are **NOT bundled** (`dnnl.dll`, `mkl_core.3.dll`, `mkl_sycl_blas.6.dll`, `mkl_tbb_thread.3.dll`, `tbb12.dll`, `mkl_intel_thread.3.dll` are all removed), keeping the wheel at ~36–43 MB for 0.3.45–0.4.7, ~47.5 MB for 0.4.9 and **~54 MB from 0.4.11** (0.4.9's growth came from the ESIMD fused GEMM and GDN kernels; 0.4.11's comes mainly from the XMX compat layer and device images inside `ggml-sycl.dll`).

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
pip install llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl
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
