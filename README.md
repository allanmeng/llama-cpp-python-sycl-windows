[中文](README.md) | [English](README_EN.md)

# llama-cpp-python-sycl-windows

为 Windows 平台预编译的 [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) 安装包，支持 **Intel Arc GPU (SYCL)** 加速。

基于 [JamePeng 的分支](https://github.com/JamePeng/llama-cpp-python) 编译，为 Intel Arc GPU 提供 SYCL 加速支持。

手工安装/升级whl的步骤扫盲包 [https://www.yuque.com/allan-gmwqz/xq0z39/ckgeuiklqkazz75k?singleDoc#](https://www.yuque.com/allan-gmwqz/xq0z39/ckgeuiklqkazz75k?singleDoc)

---

## 最新版本说明（v0.4.12+sycl · 2026-12-27）

**核心亮点：热跑持平略优（生成 +3~5%、图像编码 −3~5%、prefill 持平）+ 上游 0.4.12（原生 sampler 采样、流式反分词修复、MTMD 批量直传）+ 插件零改动**

- 升级至 llama-cpp-python **0.4.12**（基于 JamePeng `f6549f0`，版本提交 `39cddf2`；距 0.4.11 的 `6c8a126` 共 **49 个提交**；同步 llama.cpp `e922afc6` → **`9835ebd03`**，b13496 之后 **225 个提交**、其中 SYCL 侧 **9 项**；llama.cpp 1.2.0 / GGML 1.3.0 / RPC 12 均未变；零本地补丁）
- **⚠️ 本版是「破坏性 API 版」（本插件不受影响）**：`llama_context_params` 新增 `kv_offload_dir`（**ABI 变了，自建者必须重建**）；`Llama()` 对 `use_mmap` / `use_mlock` / `use_direct_io` / `last_n_tokens_size` / `mul_mat_q` / `draft_model` 一律抛 `TypeError`（改用 `load_mode` / `penalty_last_n` / `speculative=SpecConfig(...)`）；`LlamaGrammar.from_*` 去掉 `verbose`；server 去掉 `--last_n_tokens_size` / `--mul_mat_q`，`--draft_model prompt-lookup-decoding` → `ngram-map-k`
- **✅ 插件零改动**：`comfyui-sg-llama-cpp` 用 `inspect.signature` 过滤参数，被移除的旧键自动忽略；静态比对 `Llama.__init__` **76 → 72** 参数、`create_chat_completion` **55**、`GenericMTMDChatHandler.__init__` **6**（后两项不变）；handler 七件套齐全；**3 次真机跑图（冷 / 热默认 / 热 4096）全部正常**
- **🚀 实测性能（Intel Arc B580，同输入对比 0.4.11 热跑）**：生成 **101.93 → 105.29 t/s（+3.3%，默认 2080 token）** / **96.00 → 101.03 t/s（+5.2%，max=4096 的 4032 token）**；图像编码 **460 → 448 ms（−2.6%）** / **1213 → 1154 ms（−4.9%）**；prefill（图像解码批用时）1461 → 1495 ms / 2621 → 2574 ms（±2% 内）。**9 项 SYCL 提交没有针对本模型的定向优化，`#32750` dense ESIMD/XMX 未观察到 prefill 收益**
- **⚠️ `prompt eval` 行本版计时失真，别拿去跨版本比**：热跑② 报 315 ms（比它自己两个图像批的 1495 ms 还短），热跑③ 报 17.89 s（图像批只用了 2.57 s）；0.4.11 同口径是 1733.53 ms / 3111.19 ms 才与实际吻合。原因是新的 MTMD 直传走 `llama_process(LLAMA_PROCESS_TYPE_DECODE)`，`llama_batch_ext` 解码入口会先 `synchronize()`，把两次入队之间的墙钟一起算进 prompt。**本页用「图像解码批用时」代表 prefill**
- **上游主要新能力**：`generate()` 改用原生 `llama_sampler_sample()`（RTX 5090 峰值 +21.46%，多数 1~6%）；流式反分词只解新 token（修复 Nanbeige4.3 丢空格，上游流式耗时 −96.9% ~ −97.5%）；XTC 候选索引修复；聊天转发 `penalty_last_n` / `dynatemp_range` / `dynatemp_exponent` / `min_keep` / `grammar_lazy`；MTMD `assistant_prefill`；`active_loras` / `control_vector` 在 prefill 与图像评估生效；Phonon / Pocket TTS 中日文等断句；`n_layer_offload()`、`LLAMA_MAX_POOL_SPANS` = 64、`llama_batch_ext_add_embd_tensor()`；MTMD 批量直传（`mtmd_batch_clear` / `mtmd_batch_transfer_output` / `mtmd_helper_decode_batch_chunk`，本机日志可见新混合输入张量 `inp_mixed_embd` / `inp_mixed_tokens` / `inp_mixed_slots`）
- **显存工作集（+15 MiB）**：`SYCL0 compute buffer` **505.0000 MiB**、`SYCL_Host` **33.0254 MiB**（0.4.11 为 490.0000 / 33.0254 —— 计算缓冲 **+15.00 MiB**，Host 不变）；三次运行均 `matches expectation`。**纯文本冒烟仍是 490.0000 MiB** → 这 15 MiB 只出现在多模态混合输入图上
- **打包方式不变（方案 A 精简版），剔除名单 6 个**：`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll`（本版 `lib/` 实际只产出 5 个，`mkl_tbb_thread.3.dll` 未生成，均已剔除，零残留）；**启动脚本必须保留 `call setvars.bat`**。`ggml-sycl.dll` 依赖集与 0.4.11 一致，无新增第三方 DLL
- **whl 体积 54.04 → 68.40 MiB（71,721,039 B，md5 `ea86f4b18a656267e059d9df88e0bcf4`）**：增量几乎全部来自 `ggml-sycl.dll`（95.44 → 128.20 MB，+31.24 MiB，压缩后 +14.4 MiB）；包结构 **51 条目 / 28 个 `.py` / 15 个 DLL 路径**（`.py` 零增零删）
- **SYCL 环境变量 +6、无移除（无改名）**：新增 `GGML_SYCL_FA_DPAS_F16_KV`(0)、`GGML_SYCL_FA_DPAS_Q8_0_RETILE`(0)、`GGML_SYCL_DENSE_ESIMD_MAX_COLS`(按权重类型)、`GGML_SYCL_DENSE_ESIMD_MIN_WEIGHTS`(16 MiB)、`GGML_SYCL_DENSE_ESIMD_GM`(8)、`GGML_SYCL_DENSE_ESIMD_KRANGES`(-1)；既有默认值不变（`VRAM_CHECK`=1、`ENABLE_GRAPH`=0）
- **⚠️ 构建备查**：第一次构建在 wheel 打包阶段被 scikit-build-core 0.10.7 报 `FileNotFoundError: wheel/scripts`（编译 278 target 全部通过，空 `scripts` 目录消失，疑瞬时问题），**重试一次成功，11 分 56 秒**；宏 `XMX: yes` / `GRAPH: yes` / `LEVEL_ZERO: yes` / `VMM: yes` / `DNNL: yes` / `F16: no`；设备 `[level_zero:gpu:0]` / 160 CU / 12526 MB / `Reorder=Y`
- **⚠️ 已知集成注意（延续 0.3.48 起）：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃** —— 建议沿用默认 `-1`；官方插件自 `1f0fc15` 起已默认 `-1`。**本版 3 次真机跑均用 `-1`，仍未做专项复测**

**🚀 实测性能（Qwen3.5-4B 视觉模型 + 图像，0.4.12，Intel Arc B580）：**

> 测试机与 0.4.11 相同（B580 / oneAPI 2026.2 / 驱动 `1.17.39894+6`）。**本版 3 次真机跑**：① 冷跑默认、② 热跑默认、③ 热跑 `vision_image_max_tokens=4096`（只跑了一次）。
>
> ⚠️ 0.4.11 起 `#33377` 把默认图像上限压到 2116 tokens：同一张 1792×2304 图默认仍是 2080 tokens（`1280×1664`）。

| 指标 | ③ 热跑 4096 | ② 热跑 默认 | ① 冷跑 默认 |
|------|-------------|-------------|-------------|
| 图像输入 | 1792×2304 | 1280×1664 | 1280×1664 |
| 视觉 token / prompt token | 4032 / 4059 | 2080 / 2107 | 2080 / 2107 |
| 图像编码 | **1154 ms** | **448 ms** | 7961 ms |
| 图像解码批次 | 1116 + 1458 ms | 1139 + 356 ms | 1403 + 353 ms |
| 生成 | **101.03 t/s** | **105.29 t/s** | 46.12 t/s |
| 总耗时（image timing） | 39.39 s | 16.80 s | 98.64 s |
| Prompt executed | 41.06 s | 18.45 s | 108.40 s |
| `load time` | 130.76 ms | 130.16 ms | 51824.66 ms |
| 计算缓冲 | 505.00 / 33.03 MiB | 同左 | 同左 |

**与 0.4.11 热跑对比（同输入）：**

| 项 | 默认 2080 token | max=4096（4032 token） |
|----|-----------------|------------------------|
| 图像编码 | 460 → 448 ms（−2.6%） | 1213 → 1154 ms（−4.9%） |
| 图像解码（prefill 批用时） | 1461 → 1495 ms（−2.2%） | 2621 → 2574 ms（+1.8%） |
| 生成速度 | 101.93 → **105.29 t/s**（+3.3%） | 96.00 → **101.03 t/s**（+5.2%） |
| 总耗时 | 20.51 → 16.80 s | 24.26 → 39.39 s（仅一次，含失真计时段） |
| 计算缓冲 | 490.00 / 33.03 → 505.00 / 33.03 MiB | 同左 |

> **热跑结论：持平略优**。生成 +3.3% / +5.2%，图像编码 −2.6% / −4.9%，prefill 批用时 ±2% 内；9 项 SYCL 提交没有面向本模型的定向优化，`#32750` 的 dense ESIMD/XMX 未观察到收益。
>
> **别用 `prompt eval` 跨版本比**：② 315 ms（比它自己 1495 ms 的图像批墙钟还短）、③ 17890 ms（图像批只 2574 ms）都是新 MTMD 直传路径的计时归属问题（`llama_process` → `decode(batch_ext)` 入口先 `synchronize()`），0.4.11 同口径的 1733.53 / 3111.19 ms 才与实际吻合。
>
> **③ 的 39.39 s（0.4.11 为 24.26 s）只跑了一次**，多出的 ~15 s 全在失真的 prompt 计时段里，无法定性，本次不作结论、也未复测；编码 / prefill / 生成三项均未回退。
>
> **冷跑 108.40 s（0.4.11 为 201.27 s）是一次性读盘 + 首次 JIT**（`load time` 51.8 s vs 96.2 s、冷 prompt 52.3 s vs 149.4 s），不能当性能提升；稳态只看热跑。

**安装包**：`llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl`（**68.40 MiB / 71,721,039 B**，md5 `ea86f4b18a656267e059d9df88e0bcf4`，精简版，**需预装 oneAPI 2026.2** 且启动脚本必须保留 `setvars.bat`）

> 📥 **oneAPI 2026.2 下载**
>
> - 官方地址：https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html
> - 网盘备用：https://pan.quark.cn/s/be61433cc224
>
> 官方页是通用入口，下载器里请**手动选 2026.2**（别顺手装成更新或更旧的版本）；网盘那份是固定版本。安装前先完全退出 ComfyUI 等程序，装完**重启**，确认启动脚本仍有 `call setvars.bat` —— 日志出现 `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes` 与 `[level_zero:gpu:0]` 才算正常，否则说明**静默回退到了 CPU**。

---

## 0.3.39+ 重要变更说明

### 1. llama-cpp-python-sycl-windows 在 0.3.39 之后发生了哪些变化

从 0.3.39 版本开始，llama-cpp-python 引入了重大的 **MTMD（Multi-Modal Token Decomposition）重写**，对视觉模型的支持方式做了底层重构：

| 变更项 | 0.3.38 及之前 | 0.3.39+ |
|--------|-------------|---------|
| 视觉模型加载方式 | 手动创建 `clip_model_path` handler 注入 `Llama()` | `mmproj_path` 直接传给 `Lama()`，内部自动创建 handler |
| 视觉 handler 类 | 模型特定 handler（如 `Qwen3VLChatHandler`） | `GenericMTMDChatHandler` 统一处理 |
| handler 参数传递 | 直接传给 handler 构造函数 | 通过 `chat_handler_kwargs` dict 传递 |
| 混合架构模型 | 无特殊处理 | 用默认 `ctx_checkpoints=-1`（如 Qwen3.5）；**勿传 `0`**，0.3.48+ 会触发 hybrid fast-path 首 decode 崩溃 |

### 2. 从 0.3.38 或更早版本升级的用户需要手工清理哪些内容

> **重要**：不要直接使用 `pip install --upgrade`，旧版本残留文件可能与新版冲突。请按以下步骤操作：

#### 步骤 1：完全卸载旧版本

```bat
pip uninstall llama-cpp-python -y
```

#### 步骤 2：安装新版本 whl

```bat
pip install llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl
```

#### 步骤 3：更新 ComfyUI 插件

如果你在 ComfyUI 中使用此 whl，必须使用适配 0.3.39+ 的插件版本（见下方第 3 节）。

### 3. 对应适配的 ComfyUI 插件

原版 `comfyui-sg-llama-cpp` 插件不支持 0.3.39+ 的 MTMD 重写。以下 fork 已完成适配：

**https://github.com/allanmeng/comfyui-sg-llama-cpp**

适配内容：
- **`clip_model_path` → `mmproj_path`**：直接传给 `Llama()`，不再手动创建 handler
- **`GenericMTMDChatHandler` 参数过滤**：取 `GenericMTMDChatHandler` ∪ `MTMDChatHandler` 参数并集，过滤掉 `force_reasoning`、`enable_thinking` 等 0.3.39+ 不接受的参数
- **新增 `ctx_checkpoints` 选项**（默认 `-1`）：混合架构模型（Qwen3.5 等 Transformer+Mamba）使用默认即可；**勿设为 `0`**，0.3.48+ 会触发 hybrid fast-path 首 decode 崩溃
- **`vision_image_min_tokens` 默认值**从 `-1` 改为 `1024`（Qwen-VL 最低要求）
- **移除无效 UI 参数**：`vision_enable_thinking`、`vision_force_reasoning`、`vision_add_vision_id`

安装方式：
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/allanmeng/comfyui-sg-llama-cpp
```

---

## 0.3.43+ 构建与部署说明（oneAPI 2026 / Python XPU ≥ 2.13）

### 1. 为什么 0.3.43 起使用 oneAPI 2026 编译

从 0.3.43 开始，本项目的构建环境升级到 **Intel oneAPI Base Toolkit 2026**（对应 Intel Deep Learning Essentials 2026.0）。升级动机：

- Intel 官方建议安装并使用最新 oneAPI / 显卡驱动，以确保 Intel Arc B580 / B70（Battlemage）的性能与兼容性。
- 0.3.43 的编译需要搭配 **Python XPU 运行时（`intel-xpu-backend-for-pytorch` / PyTorch XPU）≥ 2.13**（即 PyTorch 2.13 生态）。oneAPI 2026 与之在 ABI 与运行时层面匹配；若混用旧版 Python XPU 后端（如 2.12 + oneAPI 2025）可能导致运行时不匹配。

> **重要**：若你的 ComfyUI / 推理环境使用 PyTorch XPU 方案，请确保 `intel-xpu-backend-for-pytorch` **≥ 2.13**，与 0.3.43 的 oneAPI 2026 构建保持一致。

### 2. whl 打包方式：方案 A（精简版，不含 oneAPI 运行时）

自 0.3.45 起，发布的 whl 采用**方案 A（精简版）**：**不包含** oneAPI 运行时 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll` 均已移除），whl 体积 0.4.3~0.4.7 约 36–43 MB，**0.4.9 约 47.5 MB、0.4.11 约 54 MB、0.4.12 起约 68.4 MB**（0.4.9 的增量来自 ESIMD 融合 GEMM 与 GDN kernel，0.4.11 的增量主要来自 `ggml-sycl.dll` 的 XMX 兼容层与设备镜像，0.4.12 的增量来自 `#32750` dense ESIMD/XMX 的设备代码）。

> **🆕 自 0.4.7 起剔除项增至 6 个**：新增 **`mkl_intel_thread.3.dll`**（38.95 MiB）—— oneAPI 2026.2 编出的 `ggml-sycl.dll` 新增依赖它。若不剔除，whl 会从 43 MB 膨胀到约 84 MB。**该 DLL 与其他被剔除项一样由目标机的 oneAPI 提供**，因此启动脚本里的 `setvars.bat` 不可省略。

因此部署目标机 **必须预先安装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。

> **⚠️ 注意**：`libomp140.x86_64.dll` **保留在 whl 中**（OpenMP 预加载修复依赖），不可删除。

若目标机未安装 oneAPI，SYCL 运行时无法加载，推理会失败。请先按下方「前置要求」安装 oneAPI Base Toolkit。

### 3. 已安装 oneAPI Toolkit 的用户（默认即精简版，无需再删）

方案 A 的 whl 本身已不含 oneAPI 冗余 DLL，目标机安装 oneAPI 后这些运行时由 oneAPI 经 `setvars.bat` 或系统 PATH 提供。whl 内仅保留 `libomp140.x86_64.dll`（必需）。

> 若你从旧版（0.3.43/0.3.44 自包含 whl）升级，site-packages 里可能残留旧版 oneAPI DLL，建议先 `pip uninstall` 清理再装新版。

### 4. PR #25880 补丁：修复 SYCL onednn fattn 长上下文乱码

0.3.43 版本本地应用了 [PR #25880](https://github.com/ggml-org/llama.cpp/pull/25880)（ggml-org/llama.cpp）补丁，修复了 SYCL onednn flash-attention 路径下的 **use-after-return** 问题。

**症状**：在较长上下文（n_kv ≥ ~26k，如多轮对话第二轮）时，oneDNN fattn 的输出塌缩为重复 token（"GGGGG…" 模式）。

**根因**：SDPA scale 值通过 async memcpy 从 CPU 上传到 GPU device buffer，源是栈局部变量。当 K/V staging 内核在 in-order 队列中先于 memcpy 完成时，栈帧已被回收，memcpy 读到垃圾值 → 后续 SDPA 使用错误的 scale → 输出乱码。

**修复方案**：
- 将 scale 上传改为**同步 memcpy**（`.wait()`），确保拷贝完成后再返回 buffer 指针
- 使用 **per-device device scalar 缓存**（`static std::unordered_map`），scale 值仅首次同步上传一次，后续复用缓存，消除重复 sync 开销
- 新增环境变量 `GGML_SYCL_FA_ONEDNN_MAX_KV`（默认 0 = 不限），可在极长序列场景选择性回退到原生 FA kernel

**与之前 PR #25741 的区别**：原先的 #25741 使用无条件 `wait_and_throw()` 来掩盖问题（靠撑住栈帧让 async memcpy 完成），但每调用付出 ~6% PP 性能代价。`#25880` 从根因修复，且单设备无性能损失。

---

## 前置要求

安装前，请确保已完成以下步骤：

### 1. Intel Arc 显卡驱动

从以下地址下载并安装最新的 Intel Arc 显卡驱动：
https://www.intel.com/content/www/us/en/download/785597/intel-arc-iris-xe-graphics-windows.html

### 2. Intel oneAPI Base Toolkit（必须安装）

SYCL 运行时依赖 Intel oneAPI，但 **无需安装完整工具包**，只需安装以下组件：

| 组件 | 用途 |
|------|------|
| Intel oneAPI DPC++/C++ Compiler | 提供 SYCL 编译器（icx）与 `OpenCL.dll` |
| Intel oneAPI DPC++ Library | 提供 `sycl9.dll` 运行时（oneAPI 2026.2） |
| Intel oneAPI Math Kernel Library (oneMKL) | 提供 `mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、**0.4.7 起新依赖的 `mkl_intel_thread.3.dll`**，以及 **0.4.9 起新依赖的 `libimalloc.dll`**（位于 `oneAPI/mkl/2026.2/bin`） |
| Intel oneAPI Deep Neural Network Library (oneDNN) | 提供 `dnnl.dll` |
| Intel oneAPI Threading Building Blocks (oneTBB) | 提供 `tbb12.dll` |

下载 Intel oneAPI Base Toolkit（安装时选择自定义安装）：
https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html

> **提示：** 安装时选择「自定义安装」，只勾选上表中的这几个组件，可节省大量磁盘空间。oneAPI 2025+ 中 **DPC++ Library** 是独立于 Compiler 的组件，需单独勾选。

---

## 环境要求

| 项目 | 要求 |
|------|------|
| 操作系统 | Windows 10/11 x64 |
| 显卡 | Intel Arc（炼金师 / 战法师架构） |
| 驱动 | Intel Arc 显卡驱动（最新版） |
| oneAPI | 必须安装 — DPC++ Compiler、oneMKL、oneDNN、oneTBB |

---

## 可用安装包

| 版本 | 文件 | 大小 |
|------|------|------|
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

从 [Releases](https://github.com/allanmeng/llama-cpp-python-sycl-windows/releases) 页面下载。

---

## 安装方法

### 方法一：pip 安装（推荐）

```bat
pip uninstall llama-cpp-python -y
pip install llama_cpp_python-0.4.12+sycl-cp313-cp313-win_amd64.whl
```

先 uninstall 再 install 是最干净的安装方式。

### 方法二：手动安装（适用于 ComfyUI 等嵌入式 Python 环境）

1. 将 whl 文件重命名为 `.zip` 后解压
2. 将 `llama_cpp` 文件夹复制到 `site-packages` 目录：
   ```
   your_python\Lib\site-packages\llama_cpp\
   ```

---

## 在 ComfyUI 中使用

### 在启动脚本中加载 oneAPI 环境

安装完 oneAPI 后，在 ComfyUI 的启动 `.bat` 文件里， **Python 启动之前** 加入以下一行：

```bat
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat" --force
```

启动脚本示例 `start_comfyui.bat`：

```bat
@echo off
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat" --force
......
......
"C:\python\python.exe" main.py --listen 0.0.0.0
```

---

### 创建专用的预加载插件

> **注意（自 0.3.43 起）**：`llama_cpp` 在导入时会自动将自身 `lib/` 目录注册到 DLL 搜索路径（继承上游 0.3.42 的 Windows DLL 搜索修复）。因此 **通常情况下，ComfyUI 中不再需要放置 `sycl-preloader` 插件**。以下内容仅供需要兼容 0.3.42 及更早版本，或自定义部署环境的用户参考。

> **另注（自 0.3.45 起）**：whl 采用方案 A（精简版），**不再自带** oneAPI 运行时 DLL；但仍会自动注册自身 `lib/` 目录，且目标机需预装 oneAPI（见上文「whl 打包方式」）。

为所有基于 llama-cpp-python 的 ComfyUI 节点启用 SYCL GPU 加速，需要创建一个专用的预加载插件。

#### 第一步：创建插件目录

```bat
mkdir "your_comfyui\custom_nodes\sycl-preloader"
```

#### 第二步：创建空的 `__init__.py`

```bat
echo. > "your_comfyui\custom_nodes\sycl-preloader\__init__.py"
```

#### 第三步：创建 `prestartup_script.py`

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
            print("[SYCL] 找不到 llama_cpp 包")
            return
        _pkg_dir = Path(_spec.origin).parent
        for _sub in ['', 'lib', 'bin']:
            _d = _pkg_dir / _sub if _sub else _pkg_dir
            if _d.exists():
                os.add_dll_directory(str(_d))
        for _p in os.environ.get("PATH", "").split(os.pathsep):
            if "Intel" in _p and os.path.exists(_p):
                os.add_dll_directory(_p)
        print("[SYCL] DLL搜索路径注册完成")
    except Exception as e:
        print(f"[SYCL] Error: {e}")

sycl_preloader()
```

#### 为什么使用 prestartup_script.py？

##### 问题背景

编译并安装 SYCL 版本的 llama-cpp-python 之后，直接用 Python 脚本调用时 GPU 可以正常工作。但是，ComfyUI 里基于 llama-cpp-python 的插件（例如提示词反推插件）却无法激活 SYCL，只能回退到 CPU 运行。

根本原因是 **Python 3.8+ 在 Windows 上引入的 DLL 加载限制**：

> 出于安全考虑，Python 3.8+ 在加载 DLL 时完全忽略 `PATH` 环境变量。即使 `setvars.bat` 已经正确地把 oneAPI 路径写入了 `PATH`，Python 也不会通过这个机制找到 SYCL DLL。唯一可靠的方式是在 Python 代码里显式调用 `os.add_dll_directory()`，在需要 DLL 之前提前注册搜索路径。

##### 为什么 bat 启动文件和 main.py 都不行？

- **启动 `.bat` 文件**：可以设置 `PATH` 和环境变量，但无法调用 Python 的 `os.add_dll_directory()`，DLL 加载限制依然存在。
- **ComfyUI 的 `main.py`**：看起来是个选项，但 `main.py` 第一行就开始导入 ComfyUI 核心模块（ `import comfy.options` 等），这些 import 会间接触发插件加载链，导致 `llama_cpp` 可能在预加载代码执行之前就已经被导入了。时机太晚，不可靠。

##### 解决方案：利用 ComfyUI 的 prestartup 机制

ComfyUI 内置了一个钩子函数 `execute_prestartup_script()`。启动时，ComfyUI 会扫描 `custom_nodes\` 下每一个子文件夹，找到并执行其中名为 `prestartup_script.py` 的文件。这个过程发生在 **所有插件节点被导入之前**，是整个 ComfyUI 进程中最早能可靠运行 Python 代码的时机。

启动顺序如下：

```
main.py 基础初始化
    ↓
execute_prestartup_script()  ← prestartup_script.py 在这里执行
    ↓
加载各插件的 __init__.py / nodes.py
    ↓
启动服务器
```

通过 `os.add_dll_directory()` 和 `ctypes.CDLL()` 加载 SYCL DLL 之后，效果是 **进程级别** 的。后续所有基于 llama-cpp-python 的插件（ComfyUI-QwenVL、comfyui-sg-llama-cpp 等）都能自动找到已经在内存中的 DLL，无需每个插件单独配置。

##### 为什么要建一个专用的插件文件夹？

如果把 `prestartup_script.py` 放在某个现有插件的文件夹里（例如 comfyui-sg-llama-cpp），风险很高——一旦那个插件被删除或更新，这个文件就消失了。最稳妥的做法是创建一个只包含两个文件的最小专用插件目录：

```
custom_nodes\sycl-preloader\
    __init__.py          （空文件）
    prestartup_script.py （SYCL DLL 预加载器）
```

这个文件夹没有节点、没有依赖，永远不会被 ComfyUI Manager 的更新机制修改。它只有一个职责：在正确的时机为整个 ComfyUI 进程完成 SYCL DLL 的预加载。

---

## ComfyUI 推荐参数

| 参数 | 推荐值 |
|------|--------|
| `n_gpu_layers` | `-1`（所有层卸载到 GPU） |
| `n_ctx` | `4096` |
| `n_threads` | `4` |
| `n_threads_batch` | `4` |
| `ctx_checkpoints` | `-1`（默认；混合架构模型如 Qwen3.5 用默认即可，**勿设 `0`**——0.3.48+ 会触发 hybrid fast-path 首 decode 崩溃） |
| `vision_image_min_tokens` | `1024`（Qwen-VL 最低要求） |
| `vision_image_max_tokens` | `-1`（使用默认值） |

---

## 已知限制

- Intel Arc（SYCL0）的 Flash Attention 通过 **oneDNN 路径**实现（`GGML_SYCL_DNNL`，默认开启）：B 系列（B580/B70 等）实测 `GGML_SYCL_ENABLE_FLASH_ATTN` / `GGML_SYCL_FA_ONEDNN` / `GGML_SYCL_ENABLE_MKL_FA` 均为开启；上游对 **A 系列（Alchemist）** 做了 oneDNN 特性 gate，A 系列上该路径不可用。无论哪种情况，显存占用都高于 CUDA 方案
- 部分 CLIP 图计算算子会回退到 CPU，视觉编码性能受限
- Qwen3.5-2B（混合/循环架构）可能导致不稳定，建议改用 Qwen3-2B

---

## 测试环境

| 项目 | 版本 |
|------|------|
| 显卡 | Intel Arc B580 Graphics（160 CU / 12526 MB / `Reorder=Y`） |
| 驱动 | SYCL 20.1 / driver `1.17.39894+6` |
| 操作系统 | Windows 11 x64 |
| Python | 3.13.11 |
| oneAPI | **2026.2.0 Build 20261001**（icx，clang 23） |
| ComfyUI | 0.33.2 |

---

## 致谢

- [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) by abetlen
- [JamePeng 的 SYCL 分支](https://github.com/JamePeng/llama-cpp-python)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) by ggml-org
