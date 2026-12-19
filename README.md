[中文](README.md) | [English](README_EN.md)

# llama-cpp-python-sycl-windows

为 Windows 平台预编译的 [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) 安装包，支持 **Intel Arc GPU (SYCL)** 加速。

基于 [JamePeng 的分支](https://github.com/JamePeng/llama-cpp-python) 编译，为 Intel Arc GPU 提供 SYCL 加速支持。

手工安装/升级whl的步骤扫盲包 [https://www.yuque.com/allan-gmwqz/xq0z39/ckgeuiklqkazz75k?singleDoc#](https://www.yuque.com/allan-gmwqz/xq0z39/ckgeuiklqkazz75k?singleDoc)

---

## 最新版本说明（v0.4.11+sycl · 2026-12-20）

**核心亮点：图像默认 token 上限改为 2116（同图 4032 → 2080 token，更快但细节减半）+ 一次性跨越上游 0.4.10-Milestone / 0.4.11（Qwen4、Muse Glimmer 1.5、Wuffs、SystemOne 决策 API）+ 插件零改动**

- 升级至 llama-cpp-python **0.4.11**（基于 JamePeng `6c8a126`，距 0.4.9 的 `eee0c2e` 共 **66 个提交**，覆盖 **0.4.10-Milestone + 0.4.11** 两段；同步 llama.cpp `779b413a6` → **`e922afc6`** = **b13496**，llama.cpp `1.1.0 → 1.2.0`、GGML `1.1.1 → 1.3.0`；子模块跨 **615 个提交**、其中 SYCL 侧 **34 项**；零本地补丁）
- **⚠️ 本版最需要知道的变化：图像默认上限 2116 token（`#33377 mtmd: enforce no_realloc`）**：同一张 1792×2304 图，0.4.9 用 **4032 tokens**（`nx=1792, ny=2304`），0.4.11 默认只给 **2080 tokens**（`nx=1280, ny=1664`）——更快，但视觉细节随之下降。日志会打印 `image max tokens is capped to 2116 by default ... use --image-max-tokens to raise it`。**要恢复 0.4.9 的细节：把插件的 `vision_image_max_tokens` 从 `-1` 改成 `4096`（本版已实测该取值）**
- **🚀 实测性能（Intel Arc B580，同输入严格对比 0.4.9）**：生成 **97.33 → 96.00 t/s（−1.4%）**、`prompt eval` **1351.06 → 1304.65 t/s（−3.4%）**、图像编码 **1099 → 1213 ms（+10.4%，绝对 +114 ms）**。**34 项 SYCL 提交以新能力与正确性为主，没有 0.4.9 `#32109` 那种定向优化，因此不期待吞吐提升**；同输入下整体基本持平。默认上限（2080 token）下总耗时 **20.51 s**（0.4.9 为 21.40 s，−4.2%，但视觉 token 减半）
- **⚠️ 破坏性迁移（上游 0.4.10，本插件不受影响）**：`LlamaBatchExt` 删除 `decision_order` / `decision_group` 与 `llama_decision_order`、`llama_batch_ext_set_decision_order` / `..._decision_group` 绑定，改为显式 `pool_span` / `attn_scope`；RPC 协议 **10 → 12**。**已逐项 grep 插件源码：上述符号零引用**
- **MTMD 媒体 ABI 对齐**：Python 侧视频元数据与媒体初始化布局对齐 llama.cpp `e43fe3ba5`（**自建者需用匹配 vendor revision 重建**；本 wheel 已按 `e922afc6` 重建）；新增 Wuffs 图片解码（JPEG / PNG / GIF / BMP / TGA / PPM / PGM；PSD / HDR 请先转 PNG 或 JPEG；默认聊天仍走 Pillow）、Windows 视频缓冲 16 MiB 分块、`video_no_pixel_aspect` / `audio_resample_sinc` 单次覆盖
- **上游新能力（与本插件无交集）**：Qwen4-35B-A3B 首日支持、Muse Glimmer 1.5 图/视频、SystemOne `Llama.create_decision()`（17 个决策头）、`n_layer_swa()` / `n_swa()` / `state_seq_compat_id()` / `uses_kv_rows()` / `n_spans_max()` / `n_embd_nextn()`、`PTQ1_0` 三元量化、CJK 单 token 反分词 **−28.8% ~ −30.4%**
- **打包方式不变（方案 A 精简版），剔除名单 6 个**：`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll`（本版 `lib/` 实际只产出 5 个，均已剔除，零残留）；**启动脚本必须保留 `call setvars.bat`**。`ggml-sycl.dll` 的依赖集与 0.4.9 一致，无新增第三方 DLL
- **whl 体积 47.54 → 54.04 MiB（56,667,461 B，md5 `c523eaf8c41af17411bc0951c4706a98`）**，增量主要来自 `ggml-sycl.dll`（82.38 → 95.44 MB，+12.46 MiB）；包结构 **51 条目 / 28 个 `.py` / 15 个 DLL 路径**（新增 `llama_decision.py`、`_decision_runtime.py`）
- **插件兼容性零改动**：`Llama.__init__` **76 参数**、`create_chat_completion` **55 参数**、`GenericMTMDChatHandler.__init__` **6 参数**，与 0.4.7 / 0.4.9 同口径完全一致；handler 七件套齐全；**3 次真机跑图（冷 / 热默认 / 热 4096）全部正常**。[comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 无需任何改动
- **显存工作集（变化）**：`SYCL0 compute buffer` **490.0000 MiB**、`SYCL_Host` **33.0254 MiB**（0.4.9 为 513.0216 / 28.0254 —— 计算缓冲 −23.02 MiB、Host +5.00 MiB，**合计 −18.02 MiB**）；三次运行均 `matches expectation`
- **SYCL 环境变量 +7、无移除（源码字面量口径 48 → 55）**：新增 `GGML_SYCL_ENABLE_COMMU_FAST`（默认 `0`）、`GGML_SYCL_GRAPH_RECORD_THRESHOLD`（`8`）、`GGML_SYCL_LIGHTNING_INDEXER`（`0`）、`GGML_SYCL_LIGHTNING_INDEXER_XMX_TYPES`（`7`）、`GGML_SYCL_LIGHTNING_INDEXER_XMX_SHAPES`（`255`）、`GGML_SYCL_XMX_EMULATED_HW`（`0`）；`GGML_SYCL_BMG_VRAM_CHECK` 更名为 `GGML_SYCL_VRAM_CHECK`（默认 `1`，旧名仍作回退被读取）。`GGML_SYCL_ENABLE_GRAPH` 仍默认 `0`
- **⚠️ 冷跑 191.44 s（0.4.9 为 181.94 s，+5.2%）是一次性 JIT 变大**：`load time` 96.2 s、冷 `prompt eval` 149.4 s（且本次输入 token 只有一半）；`ggml-sycl.dll` 82.38 → 95.44 MB。缓存命中后 `load time` 回落至约 131 ms —— **升级 / 换驱动后第一次运行请忽略速度**
- **构建备查**：零错误一次通过（**11 分 42 秒**）；宏 `XMX: yes` / `GRAPH: yes` / `LEVEL_ZERO: yes` / `VMM: yes` / `DNNL: yes` / `F16: no`；设备 `[level_zero:gpu:0]` / 160 CU / 12526 MB / `Reorder=Y`
- **⚠️ 已知集成注意（延续 0.3.48 起）：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃** —— 建议沿用默认 `-1`；官方插件自 `1f0fc15` 起已默认 `-1`。**本版 3 次真机跑均用 `-1`，仍未做专项复测**

**🚀 实测性能（Qwen3.5-4B 视觉模型 + 图像，0.4.11，Intel Arc B580）：**

> 测试机与 0.4.9 相同（B580 / oneAPI 2026.2 / 驱动 `1.17.39894+6`）。⚠️ **本版共 3 次真机跑**：③ 热跑 `vision_image_max_tokens=4096`（与 0.4.9 同输入）、② 热跑默认、① 冷跑默认。
>
> ⚠️ **0.4.11 起 `#33377` 把默认图像上限压到 2116 tokens**：同一张 1792×2304 图，0.4.9 用 **4032 tokens**，0.4.11 默认只用 **2080 tokens**。**② 与 0.4.9 不是同一输入，不能直接比**；只有 **③ 才是同输入严格对比**。

| 指标 | ③ 热跑 4096 | ② 热跑 默认 | ① 冷跑 默认 |
|------|-------------|-------------|-------------|
| 图像输入 | 1792×2304 | 1280×1664 | 1280×1664 |
| 视觉 token / prompt token | 4032 / 4059 | 2080 / 2107 | 2080 / 2107 |
| 图像编码 | **1213 ms** | 460 ms | 7831 ms |
| 图像解码 | 1146 + 1475 ms | 1108 + 353 ms | 1393 + 354 ms |
| `prompt eval` | **1304.65 t/s** | 1215.44 t/s | 14.10 t/s |
| 生成 | **96.00 t/s** | 101.93 t/s | 46.89 t/s |
| 总耗时（image timing） | 24.26 s | 20.51 s | 191.44 s |
| Prompt executed | 25.93 s | 22.13 s | 201.27 s |
| `load time` | 135.65 ms | 131.13 ms | 96215.74 ms |
| 计算缓冲 | 490.00 / 33.03 MiB | 同左 | 同左 |

**与 0.4.9 同输入对比（均为热跑，1792×2304 / 4032 / 4059）：**

| 项 | 0.4.9 | 0.4.11（max=4096） | Δ |
|----|-------|------------------|---|
| 图像编码 | 1099 ms | 1213 ms | +10.4% |
| `prompt eval` | 1351.06 t/s | 1304.65 t/s | −3.4% |
| 生成速度 | 97.33 t/s | 96.00 t/s | −1.4% |
| 输出 token | 1144 | 1213 | 输出更长，总耗时不可直接比 |
| 计算缓冲 | 513.02 / 28.03 MiB | 490.00 / 33.03 MiB | 合计 −18.02 MiB |

> **同输入下本版基本持平**：生成 −1.4%、`prompt eval` −3.4%（与 0.4.7→0.4.9 时 ±1% 的运行波动同量级），图像编码 +10.4%（绝对仅 +114 ms，仍比 0.4.6 的 11158 ms 快 89%）。**本版 34 项 SYCL 提交以新能力与正确性为主，没有 0.4.9 `#32109` 那种定向优化，因此不应期待吞吐提升。**
>
> **默认上限下反而更快**：② 默认（2080 token）总耗时 **20.51 s**，比 0.4.9 的 21.40 s 快 4.2%，图像编码 1099 → 460 ms；代价是视觉细节随之降低。需要 0.4.9 级别的细节时把 `vision_image_max_tokens` 设 `4096`（③），上下文与耗时会回到 4032-token 水平。
>
> **② 生成 101.93 t/s 高于 4032 热跑的 96.00 t/s**：上下文 2107 vs 4059 token，attention 工作量更小，属正常现象；同上下文比较只看 ③。
>
> **冷跑 191.44 s 比 0.4.9 的 181.94 s 慢 5% 是一次性 JIT 成本变大**（`load time` 89.5 → 96.2 s），不是稳态回退；缓存命中后回落到约 131 ms。

**安装包**：`llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl`（**54.04 MiB / 56,667,461 B**，md5 `c523eaf8c41af17411bc0951c4706a98`，精简版，**需预装 oneAPI 2026.2** 且启动脚本必须保留 `setvars.bat`）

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
pip install llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl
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

自 0.3.45 起，发布的 whl 采用**方案 A（精简版）**：**不包含** oneAPI 运行时 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll` 均已移除），whl 体积 0.4.3~0.4.7 约 36–43 MB，**0.4.9 约 47.5 MB、0.4.11 起约 54 MB**（0.4.9 的增量来自 ESIMD 融合 GEMM 与 GDN kernel，0.4.11 的增量主要来自 `ggml-sycl.dll` 的 XMX 兼容层与设备镜像）。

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
pip install llama_cpp_python-0.4.11+sycl-cp313-cp313-win_amd64.whl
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
