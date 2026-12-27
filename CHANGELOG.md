# Changelog
## [0.4.12+sycl] - 2026-12-27

> ### ⚠️ 升级本版前，请先把 Intel oneAPI 更新到 2026.2
>
> 本 wheel 由 **oneAPI 2026.2**（clang 23）编译，其 `ggml-sycl.dll` 依赖 **`mkl_intel_thread.3.dll`** 等运行库（均由 oneAPI 提供，不随包分发）。**若目标机仍是 2026.1 或更早，SYCL 后端会加载失败并「静默回退 CPU」——不报错、不提示，只是速度断崖式下降。**
>
> 📥 **oneAPI 2026.2 下载**
>
> - 官方地址：https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html
> - 网盘备用：https://pan.quark.cn/s/be61433cc224
>
> 安装前请先完全退出 ComfyUI 等调用该库的程序；安装完成后**重启**，并确认启动脚本中仍有 `call setvars.bat`。正常启动日志应出现 `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes` 与设备 `[level_zero:gpu:0] Intel Arc ...`。

### Changed from JamePeng (upstream 0.4.12)

升级至 llama-cpp-python 0.4.12（基于 JamePeng `f6549f0`，版本提交 `39cddf2` "Bump version to 0.4.12 — Christmas Edition 🎄"）。距 0.4.11 的 `6c8a126` 共 **49 个提交**；`vendor/llama.cpp` 由 `e922afc6`（b13496）推进至 **`9835ebd03`**（b13496 之后 **225 个提交**，其中触及 `ggml/src/ggml-sycl` 的 **9 个**）；llama.cpp `1.2.0` / GGML `1.3.0` / RPC 协议 `12` **均未变**。上游段头为 `[0.4.12] Christmas Edition 🎄 — Faster Sampling and Streaming, Phonon TTS, and API Changes`。

- **⚠️ 破坏性变更 1：`llama_context_params` 新增 `kv_offload_dir`（ABI 变了）** —— 自建者必须用匹配的 `vendor/llama.cpp`（`9835ebd03`）重新编译原生库，否则加载失败；本 wheel 已按该 revision 重建。该选项本身只在 Linux / macOS 生效（把 sparse attention 层的 K/V 放进临时 mmap 文件，默认关闭），Windows 上无功能变化。
- **⚠️ 破坏性变更 2：一批 `Llama()` / `LlamaGrammar` 旧参数被移除** —— `use_mmap` / `use_mlock` / `use_direct_io` 即使传 `False` 也抛 `TypeError`（改用 `load_mode`）；`last_n_tokens_size` / `mul_mat_q` 传即 `TypeError`（改用 `sample()` 等的 `penalty_last_n`，矩阵乘 kernel 自动选择）；`LlamaGrammar.from_string()` / `from_file()` / `from_json_schema()` 去掉 `verbose`；`LlamaDraftModel` 整个移除（改用 `speculative=SpecConfig(...)`）；server 侧去掉 `--last_n_tokens_size` / `--mul_mat_q`，`--draft_model prompt-lookup-decoding` 改为 `--draft_model ngram-map-k`。**旧 pickle 会自动把 legacy 加载标志转成 `load_mode` 并丢弃 `last_n_tokens_size` / `mul_mat_q`，不会因反序列化直接崩。**
- **✅ 插件 `comfyui-sg-llama-cpp` 零改动兼容** —— 它用 `inspect.signature` 过滤传给 `Llama()` 的 kwargs，且已处理 legacy 加载键，被移除的旧参数会被自动忽略；静态比对 `Llama.__init__` **76 → 72** 个参数、`create_chat_completion` **55**（不变）、`GenericMTMDChatHandler.__init__` **6**（不变）；**3 次真机跑图（冷 / 热默认 / 热 4096）全部正常输出**。
- **上游主要新能力（与本插件视觉路径无交集）** —— `Llama.generate()` 在普通生成与投机校验中改用原生 `llama_sampler_sample()`（上游 RTX 5090 数据：峰值 +21.46%，多数 1~6%）；流式反分词改为只解新 token（修复 Nanbeige4.3 等丢失词间空格；上游 Python 流式耗时 −96.9% ~ −97.5%）；XTC 候选索引修复；聊天处理器转发 `penalty_last_n` / `dynatemp_range` / `dynatemp_exponent` / `min_keep` / `grammar_lazy`，MTMD 聊天支持 `assistant_prefill=True`；`active_loras` / `control_vector` 在 prefill 与图像评估阶段也生效；Phonon / Pocket TTS 中日文等断句；`Llama.n_layer_offload()`、`LLAMA_MAX_POOL_SPANS` = 64、`llama_batch_ext_add_embd_tensor()`；server 新增 `penalty_last_n`（默认 64）、校验失败改 HTTP 422、`no_perf` 覆盖原生 sampler 计时；Muse Glimmer 视频抽帧对齐 Transformers、视觉编码器 BF16 累加。**上游性能数字均在 RTX 5090 上测得，本页只引用 B580 实测。**
- **MTMD 批量直传（本版与本机唯一相关的内核改动）** —— MTMD 可把媒体 embedding 不经 host 往返直接送入 `llama_batch_ext`（新绑定 `mtmd_batch_clear()` / `mtmd_batch_transfer_output()` / `mtmd_helper_decode_batch_chunk()`），标准多模态聊天自动走该路径。本机日志可见新增混合输入张量 `inp_mixed_embd`（f32，2560×512）/ `inp_mixed_tokens` / `inp_mixed_slots` / `rs_s_copy`，构图 `nodes = 2058, splits = 2`。**这是本版显存 +15 MiB 与 `prompt eval` 计时行失真的来源**（见下）。
- **SYCL 侧 9 个提交（按本机 Qwen3.5-4B-Q4_K_M + B580 逐项判断）**：
  - **命中本机**：`#32750` dense online-dequant ESIMD/XMX kernel（dense 权重、prefill 相关；本机实测 prefill 批用时持平，未观察到收益）、`#33487` FA `kv_rows`、`#35253` CONCAT 短行打包、`#35708` SOFT_MAX 本地内存修复、`#35355` FA mask 索引修复、`#35122` 移除 buffer reset hook、`#35186` pragma 调整。
  - **默认不生效 / 不命中**：`#32486` FA DPAS F16-KV 与 Q8_0 retile（Xe2 专用，且 `GGML_SYCL_FA_DPAS_F16_KV` / `GGML_SYCL_FA_DPAS_Q8_0_RETILE` 默认 `0`）、`#35073` Panther Lake / Wildcat Lake 的 XMX ESIMD（B580 不命中）。

### Changed (this build)

- **零本地补丁**：本构建未应用任何本地 patch。
- **打包方式不变（方案 A 精简版），剔除名单仍为 6 个**：`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll`（本版 `lib/` 实际只产出其中 5 个，`mkl_tbb_thread.3.dll` 未生成），**零残留**；启动脚本必须保留 `call setvars.bat`。
- **whl 体积 54.04 → 68.40 MiB（56,667,461 → 71,721,039 B）**，md5 **`ea86f4b18a656267e059d9df88e0bcf4`**，sha256 `76ba4757e5cf556ea36c931ff78df37fb7a1a969d0a3de8da70a89f9c9ebbfdc`。增量几乎全部来自 `ggml-sycl.dll`（95,441,920 → 128,197,632 B，**+32,755,712 B / +31.24 MiB**，压缩后 +14.4 MiB），对应 `#32750` 新增的 dense ESIMD/XMX 设备代码；其余 `llama.dll` 5.40 → 5.44 MB、`mtmd.dll` 3.70 → 3.71 MB、`llama-common.dll` 6.10 → 6.11 MB 基本不变。包结构仍为 **51 条目 / 28 个 `.py` / 15 个 DLL 路径**（`bin/` 7 + `lib/` 8），`.py` 零增零删；与 `site-packages` **44 个源文件逐字节一致**，METADATA `Version: 0.4.12`。
- **`dumpbin -dependents` 依赖集与 0.4.11 一致**：无新增第三方 DLL。
- **显存工作集**：`SYCL0 compute buffer size` **505.0000 MiB**、`SYCL_Host compute buffer size` **33.0254 MiB**（0.4.11 为 490.0000 / 33.0254 —— **计算缓冲 +15.00 MiB，Host 不变**）。冷跑与两次热跑三次均 `matches expectation`，无泄漏。**纯文本冒烟仍是 490.0000 MiB**，说明这 +15 MiB 只出现在多模态混合输入图上（`inp_mixed_embd` 等混合输入张量）。
- **SYCL 环境变量 +6、无移除、无改名**：新增 **`GGML_SYCL_FA_DPAS_F16_KV`**（`0`）、**`GGML_SYCL_FA_DPAS_Q8_0_RETILE`**（`0`）、**`GGML_SYCL_DENSE_ESIMD_MAX_COLS`**（未设置时按权重类型，设置后所有类型统一）、**`GGML_SYCL_DENSE_ESIMD_MIN_WEIGHTS`**（`16 MiB`）、**`GGML_SYCL_DENSE_ESIMD_GM`**（`8`）、**`GGML_SYCL_DENSE_ESIMD_KRANGES`**（`-1`）。既有变量默认值不变（`GGML_SYCL_VRAM_CHECK` = `1`、`GGML_SYCL_ENABLE_GRAPH` = `0`）。
- **构建**：第一次构建编译（278 个 target，约 12 分半）全部通过，但在 wheel 打包阶段被 scikit-build-core 0.10.7 报 `FileNotFoundError: ...\wheel\scripts`（空 `scripts` 目录在打包前消失，原因未定位，疑似瞬时文件系统问题）；**重试一次成功，11 分 56 秒**，`BUILD_INSTALL_EXIT=0`。宏状态 `GGML_SYCL_SUPPORT_XMX: yes`、`GGML_SYCL_GRAPH: yes`、`GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes`、`GGML_SYCL_SUPPORT_VMM: yes`、`GGML_SYCL_DNNL: yes`、`GGML_SYCL_F16: no`；设备 `[level_zero:gpu:0] Intel Arc B580 Graphics` / 160 CU / 12526 MB / `Reorder=Y`。
- **⚠️ 已知集成注意（延续 0.3.48 起）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃。**本版 3 次真机跑均沿用 `ctx_checkpoints=-1`，仍未做专项复测**；建议继续沿用默认 `-1`。
- **设备侧 checkpoint 日志瑕疵（延续 0.4.5 起）**：`saved device checkpoint ... size=0.00 MiB` 仍照旧，不影响功能。

### Performance (measured, Intel Arc B580)

> 测试机与 0.4.11 相同：**Intel Arc B580 Graphics**（160 CU / 12526 MB / `Reorder=Y`）、oneAPI 2026.2、驱动 **`1.17.39894+6`**。**本版 3 次真机跑**：① 冷跑（默认图像上限）、② 热跑（默认图像上限）、③ 热跑（`vision_image_max_tokens=4096`，只跑了一次）。
>
> 默认图像上限 2116 tokens（`#33377`）与 0.4.11 相同：同一张 1792×2304 图默认仍是 `nx=1280, ny=1664` / 2080 token。

**三次实测**：**Qwen3.5-4B-Uncensored-Q4_K_M + mmproj-BF16**（`n_ctx=8192`、`n_batch=2048`、`ctx_checkpoints=-1`）：

| 指标 | ③ 热跑 max=4096 | ② 热跑 默认上限 | ① 冷跑 默认上限 |
|------|------------------|-----------------|-----------------|
| 图像输入 | 1792×2304 | 1280×1664 | 1280×1664 |
| 视觉 token / prompt token | 4032 / 4059 | 2080 / 2107 | 2080 / 2107 |
| 图像编码 `clip_encode` | 1154 ms | 448 ms | 7961 ms |
| 图像解码批次 | 1116 + 1458 ms | 1139 + 356 ms | 1403 + 353 ms |
| 生成 | **101.03 t/s**（12411.95 ms / 1254 runs） | **105.29 t/s**（8443.73 ms / 889 runs） | 46.12 t/s（29400.90 ms / 1356 runs） |
| `load time` | 130.76 ms | 130.16 ms | 51824.66 ms |
| 总耗时（插件 image timing） | 39.39 s（Prompt executed 41.06 s） | 16.80 s（18.45 s） | 98.64 s（108.40 s） |
| 输出 token | 1254 | 889 | 1356 |
| SYCL 计算缓冲 | 505.0000 / 33.0254 MiB | 同左 | 同左 |

**与 0.4.11 热跑对比（同输入：默认 2080 token 对 0.4.11 ②；max=4096 的 4032 token 对 0.4.11 ③）**：

| 项 | 默认 2080：0.4.11 → 0.4.12 | max=4096：0.4.11 → 0.4.12 |
|----|-----------------------------|----------------------------|
| 图像编码 | 460 → 448 ms（−2.6%） | 1213 → 1154 ms（−4.9%） |
| 图像解码（按批用时） | 1461 → 1495 ms（1442 → 1410 t/s，−2.2%） | 2621 → 2574 ms（1549 → 1577 t/s，+1.8%） |
| 生成 | 101.93 → **105.29 t/s**（+3.3%） | 96.00 → **101.03 t/s**（+5.2%） |
| 总耗时（image timing） | 20.51 → 16.80 s | 24.26 → 39.39 s（见下） |
| 显存 SYCL0 / Host | 490.00 / 33.03 → 505.00 / 33.03 MiB | 同左 |

> **热跑结论：持平略优。** 生成 +3.3% / +5.2%、图像编码 −2.6% / −4.9%、prefill 批用时 ±2% 内。本版 9 项 SYCL 提交中只有 `#32750` dense ESIMD/XMX 可能影响 prefill，实测未出现量级变化——与 0.4.11 一样属「无针对本模型的定向优化」的一版。
>
> **⚠️ 不要用 `prompt eval` 行跨版本对比（本版该行计时失真）**：② 报 `315.09 ms / 2107 tok`（6687 t/s），但该次两个图像批的实际墙钟是 **1495 ms**，比它还长；③ 报 `17890.88 ms / 4059 tok`（226.9 t/s），而图像批实际只用 2574 ms。0.4.11 同口径是 1733.53 ms（1215 t/s）与 3111.19 ms（1305 t/s），与批用时吻合。原因是 0.4.12 的 MTMD 直传路径走 `llama_process(LLAMA_PROCESS_TYPE_DECODE)`（内部即 `ctx->decode`），其 `llama_batch_ext` 解码入口会先 `synchronize()` 再入队（`src/llama-context.cpp`），prompt 计时把「上一次入队到本次同步」之间的墙钟一并计入。**本页一律用「图像解码批用时」代表 prefill、用生成 t/s 代表 decode。**
>
> **③ 的总耗时 39.39 s（0.4.11 为 24.26 s）只跑了一次**，且差额 ~15 s 全部落在上述失真的 `prompt eval` 段（同一段里图像解码批反而更短），无法区分是一次性开销（首次走 4032-token 第二批 1984 → 含 448 ubatch 的新图路径）还是真实回退，本次不作结论、也未复测；要 4096 细节的用户看上面三项口径即可——编码、prefill、生成均未回退。
>
> **① 冷跑 108.40 s（0.4.11 为 201.27 s）不可当性能提升**：`load time` 51.8 s（0.4.11 为 96.2 s）、冷 `prompt eval` 52.3 s（0.4.11 为 149.4 s）都是一次性读盘与首次 JIT 开销，随缓存状态大幅波动；稳态只看热跑。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | **2026.2.0 Build 20261001**（icx，clang 23） |
| oneDNN | 3.13.2（随 oneAPI 2026.2 分发） |
| GPU | Intel Arc B580 Graphics（160 CU / 12526 MB / `Reorder=Y`） |
| SYCL runtime / driver | 20.1 / **1.17.39894+6** |
| llama.cpp | **b13496 之后 225 个提交**（`9835ebd03`；llama.cpp 1.2.0 / GGML 1.3.0） |
| 构建工具链 | Visual Studio 2022 BuildTools 17.14.27 + oneAPI `icx` 2026.2（`-fsycl`） |

## [0.4.11+sycl] - 2026-12-20

> ### ⚠️ 升级本版前，请先把 Intel oneAPI 更新到 2026.2
>
> 本 wheel 由 **oneAPI 2026.2**（clang 23）编译，其 `ggml-sycl.dll` 依赖 **`mkl_intel_thread.3.dll`** 等运行库（均由 oneAPI 提供，不随包分发）。**若目标机仍是 2026.1 或更早，SYCL 后端会加载失败并「静默回退 CPU」——不报错、不提示，只是速度断崖式下降。**
>
> 📥 **oneAPI 2026.2 下载**
>
> - 官方地址：https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html
> - 网盘备用：https://pan.quark.cn/s/be61433cc224
>
> 安装前请先完全退出 ComfyUI 等调用该库的程序；安装完成后**重启**，并确认启动脚本中仍有 `call setvars.bat`。正常启动日志应出现 `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes` 与设备 `[level_zero:gpu:0] Intel Arc ...`。

### Changed from JamePeng (upstream 0.4.10-Milestone + 0.4.11)

升级至 llama-cpp-python 0.4.11（基于 JamePeng `6c8a126`）。**本次一次性跨越两个上游版本**（0.4.10-Milestone + 0.4.11），距 0.4.9 的 `eee0c2e` 共 **66 个提交**；`vendor/llama.cpp` 由 `779b413a6`（b12881）推进至 **`e922afc6`**（**b13496**；llama.cpp `1.1.0 → 1.2.0`、GGML `1.1.1 → 1.3.0`；子模块跨 **615 个提交**，其中触及 `ggml/src/ggml-sycl` 的 **34 个**）。上游段头分别为 `[0.4.10-Milestone] Day-one Qwen4 multimodal chat and SystemOne decisions` 与 `[0.4.11] Muse Glimmer 1.5 and Wuffs in MTMD, Qwen4 Speculative Decoding Fixes, and Native API Alignment`。

- **⚠️ 破坏性迁移：决策批 API 重写（上游 0.4.10）** —— `refactor(batch)!` 删除 `LlamaBatchExt` 的 `decision_order` / `decision_group` 及 `llama_decision_order`、`llama_batch_ext_set_decision_order` / `..._decision_group` 绑定，改用显式 **`pool_span` / `pool_spans` + `attn_scope` / `attn_scopes`**（配合 `batch.set_pool_span_type()`、`ctx.get_embeddings_pool_span()`）。**已逐项 grep 插件源码：上述符号零引用，不受影响。**
- **⚠️ 新默认行为：图像 token 上限 2116（`#33377 mtmd: enforce no_realloc`，本版最需要留意）** —— `tools/mtmd/mtmd-model.h` 新增 `default_max_patches = 46 × 46 × 4` 与 `set_default_max_patches()`，**未显式设置上限时图像默认最多 2116 个 vision token**。本机实测同一张 1792×2304 大图由 0.4.9 的 **4032 tokens（`nx=1792, ny=2304`）缩到 2080 tokens（`nx=1280, ny=1664`）** —— 速度更快，但视觉细节随之下降。加载时会打印 `image max tokens is capped to 2116 by default ... use --image-max-tokens to raise it`。**要恢复 0.4.9 的细节，把插件的 `vision_image_max_tokens` 从 `-1` 调到 `4096`（本版已实测该取值，见性能段）。**
- **RPC 协议 10 → 12**：0.4.10 预检 `11.0.0`、0.4.11 预检 `12.0.0`，旧客户端 / 服务端会报协议不匹配。**单机推理不用 RPC，不受影响。**
- **MTMD 媒体 ABI 对齐（`#33377` 等）**：Python 侧视频元数据与媒体初始化布局已在 0.4.11 对齐到 llama.cpp `e43fe3ba5`，**自建者必须用匹配的 vendor revision 重建原生库**；本 wheel 已按 `e922afc6` 重建。新增：Wuffs 替代 `stb_image` 解码（JPEG / PNG / GIF / BMP / TGA / 二进制 PPM/PGM；PSD / HDR 需先转 PNG 或 JPEG；默认聊天仍走 Pillow；WebP 直输走视频解码器单帧）；Windows 侧视频缓冲改 16 MiB 分块（修复 ≥4 GiB 视频单次写失败）；`video_no_pixel_aspect` / `audio_resample_sinc` 单次请求覆盖；媒体标记与位图数量不一致在原生分词前报错。**本插件的视觉路径（JPEG / PNG 图片 + `GenericMTMDChatHandler`）默认参数未变，三次真机跑图均正常。**
- **其它上游新增（与本插件无交集）**：Qwen4-35B-A3B 首日支持（split GGUF / PLE / BF16 projector / 外部 MTP）；Muse Glimmer 1.5 图像与视频；SystemOne `Llama.create_decision()`（17 个决策头，含 Nemotron 3.5 Decision 8B、LFM3-D1）；`n_spans_max()`、`n_layer_swa()` / `n_swa()`、`state_seq_compat_id()`、`uses_kv_rows()`、`n_embd_nextn()`；MTP `n_embd_nextn()` 宽度修复与 DFlash2 `dflash.target_feature_tap`；CJK 单 token 反分词时延 **−28.8% ~ −30.4%**（上游基准）；`PTQ1_0` 三元量化与 `dkl_probes`；139 个 `ggml-alloc.h` / `ggml-backend.h` 公共函数绑定、`ggml_set_compute_type()` / `ggml_get_compute_type()`；`no_alloc=True` 选择 `LLAMA_LOAD_MODE_NONE`。**以上多为新模型 / 新能力 / 新绑定，纯文本与 Qwen3.5 视觉路径不受影响。**
- **SYCL 侧 34 个提交（按本机 Qwen3.5-4B-Q4_K_M + B580 逐项判断）**：**本版没有 0.4.9 那种面向本模型的定向加速提交**，34 项以新能力与正确性修复为主。
  - **命中本机但吞吐中性**：`#32733` ESIMD 分组 GEMM k-loop 抽成 `grouped_gemm_core`、`#34190` 按 dpas 宽度拆分 ESIMD grouped GEMM device image、`#34373` SYCL 2020 API 现代化替换、`#32728` / `#32730` XMX 兼容层与完整类型支持（基础设施）、`#34145` 延迟 graph 录制（`GGML_SYCL_ENABLE_GRAPH` 仍默认 `0`，不生效）、`#34435` 多 tile PVC 显存报告（B580 单 tile）、`#34895` 无 Xe2 dpas 的 AOT 构建裁剪（本机 JIT）。
  - **不命中**：`#31313` lightning indexer 优化（`GGML_SYCL_LIGHTNING_INDEXER: 0`）、`#33024` MUL_MAT / MUL_MAT_ID 的 BF16 输出（本机 F32）、`#33385` / `#32981` 量化 scale 与 NVFP4 解码、`#33903` MoE 多 token MMVQ（本模型 dense）、`#34401` Inkling 2 专用融合、`#33697` top_k mask、`#34061` FA indexed bias、`#33538` OUT_PROD（Vulkan 标题）、`#34215` BF16 SSM_CONV（CPU / CUDA，不含 SYCL）；`#32703` / `#33323` 仅拒绝不支持的 FA K/V 类型组合。
  - **正确性修复，无吞吐收益**：`#34567` add 测试、`#34671` bf16 GEMV 与 permuted fp16/bf16、`#34391` BF16 CONV_2D_DW 崩溃、`#33797` 批量 GROUP_NORM、`#33544` OUT_PROD 非连续 src0、`#32784` SCALE 非连续 src0、`#33696` convert_unary_nc 溢出、`#33657` get_rows int 溢出、`#34236` 标量 transpose 移植 SYCL、`#29672` PTQ1_0 类型、`#33609` COMMU_FAST 调试开关。

### Changed (this build)

- **零本地补丁**：本构建未应用任何本地 patch。
- **打包方式不变（方案 A 精简版），剔除名单仍为 6 个**：`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll`。本版 `lib/` 实际只产出其中 5 个（`mkl_tbb_thread.3.dll` 本次未生成），**零残留**；启动脚本必须保留 `call setvars.bat`。
- **whl 体积 47.54 → 54.04 MiB（49,847,300 → 56,667,461 B）**，md5 **`c523eaf8c41af17411bc0951c4706a98`**。增量主要来自 `ggml-sycl.dll`（82,377,728 → 95,441,920 B，**+13,064,192 B / +12.46 MiB**），另有 `llama.dll` 4.91 → 5.40 MB、`mtmd.dll` 3.24 → 3.70 MB、`llama-common.dll` 5.94 → 6.10 MB、`ggml-cpu.dll` 1.59 → 1.64 MB、`ggml-base.dll` 0.98 → 1.00 MB。包结构 **51 条目 / 28 个 `.py` / 15 个 DLL 路径**（`bin/` 7 + `lib/` 8）；`.py` 由 26 增至 28 —— 新增 `llama_cpp/llama_decision.py` 与 `llama_cpp/_decision_runtime.py`，其余零增零删；与 `site-packages` **44 个源文件逐字节一致**，METADATA `Version: 0.4.11`。
- **`dumpbin -dependents` 依赖集与 0.4.9 一致**：`ggml-sycl.dll` 仍依赖 `dnnl.dll` / `mkl_intel_thread.3.dll` / `mkl_sycl_blas.6.dll` / `tbb12.dll`、`libimalloc.dll` / `libiomp5md.dll` / `libmmd.dll` / `svml_dispmd.dll` / `sycl9.dll` / `ze_loader.dll`，**无新增第三方 DLL**。
- **插件兼容性零改动（AST 逐函数比对）**：`Llama.__init__` **76** 个参数、`create_chat_completion` **55** 个参数、`GenericMTMDChatHandler.__init__` **6** 个参数，三项与 0.4.7 / 0.4.9 同口径完全一致；handler 七件套（`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `Qwen35ChatHandler` / `Qwen3ASRChatHandler` / `GenericMTMDChatHandler` / `MTMDBaseHandler` / `Llava15ChatHandler`）全部可用。**3 次真机跑图（冷 / 热默认 / 热 4096）全部正常输出。**
- **显存工作集变化**：`SYCL0 compute buffer size` **490.0000 MiB**、`SYCL_Host compute buffer size` **33.0254 MiB**（0.4.9 为 513.0216 / 28.0254 —— **计算缓冲 −23.02 MiB、Host +5.00 MiB、合计 −18.02 MiB**）。冷跑、默认热跑、`max_tokens=4096` 热跑**三次均 `matches expectation`**，无泄漏。
- **SYCL 环境变量 +7、无移除（源码字面量口径 48 → 55）**：新增 **`GGML_SYCL_ENABLE_COMMU_FAST`**（默认 `0`）、**`GGML_SYCL_GRAPH_RECORD_THRESHOLD`**（`8`）、**`GGML_SYCL_LIGHTNING_INDEXER`**（`0`）、**`GGML_SYCL_LIGHTNING_INDEXER_XMX_TYPES`**（`7`）、**`GGML_SYCL_LIGHTNING_INDEXER_XMX_SHAPES`**（`255`）、**`GGML_SYCL_XMX_EMULATED_HW`**（`0`）；**`GGML_SYCL_BMG_VRAM_CHECK` 更名为 `GGML_SYCL_VRAM_CHECK`**（默认 `1`，旧名仍作回退被读取）。`GGML_SYCL_ENABLE_GRAPH` 仍默认 `0`。
- **⚠️ 冷跑 191.44 s（0.4.9 为 181.94 s，+5.2%）是一次性 JIT 变大**：`load time` 96.2 s（0.4.9 为 89.5 s），冷跑 `prompt eval` 149.4 s（0.4.9 为 130.5 s，**且本次图像 token 只有一半**）；`ggml-sycl.dll` 由 82.38 MB 增至 95.44 MB。缓存生效后 `load time` 回落至约 131 ms —— **升级 / 换驱动后第一次运行请忽略速度，第二次起才是真实水平。**
- **构建配置**：零错误一次通过（**11 分 42 秒**）。宏状态 `GGML_SYCL_SUPPORT_XMX: yes`、`GGML_SYCL_GRAPH: yes`、`GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes`、`GGML_SYCL_SUPPORT_VMM: yes`、`GGML_SYCL_DNNL: yes`、`GGML_SYCL_F16: no`；设备枚举 `[level_zero:gpu:0] Intel Arc B580 Graphics` / 160 CU / 12526 MB / `Reorder=Y`。
- **⚠️ 已知集成注意（延续 0.3.48 起）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃。**本版 3 次真机跑均沿用 `ctx_checkpoints=-1`，仍未做专项复测**；建议继续沿用默认 `-1`（官方插件自 `1f0fc15` 起已默认 `-1`）。
- **设备侧 checkpoint 日志瑕疵（延续 0.4.5 起）**：`saved device checkpoint ... size=0.00 MiB`，而上一行 `~llama_io_write_device: allocated 'SYCL0' buffer 50.250 MiB` 证明实际已分配 —— 属打印字段未填，不影响功能。

### Performance (measured, Intel Arc B580)

> 测试机与 0.4.9 相同：**Intel Arc B580 Graphics**（160 CU / 12526 MB / `Reorder=Y`）、oneAPI 2026.2、驱动 **`1.17.39894+6`**。**本版共 3 次真机跑**：① 冷跑（默认图像上限）、② 热跑（默认图像上限）、③ 热跑（`vision_image_max_tokens=4096`）。
>
> ⚠️ **0.4.11 起 `#33377` 把默认图像上限压到 2116 tokens**：同一张 1792×2304 图，0.4.9 用 **4032 tokens**（`nx=1792, ny=2304`），0.4.11 默认只用 **2080 tokens**（`nx=1280, ny=1664`）。因此 **② 与 0.4.9 不是同一输入，不能直接比**；只有 **③ 才是同输入严格对比**。

**三次实测**：**Qwen3.5-4B-Uncensored-Q4_K_M + mmproj-BF16**（`n_ctx=8192`、`n_batch=2048`、`ctx_checkpoints=-1`、`memory_cleanup=full_cleanup`）：

| 指标 | ③ 热跑 max=4096 | ② 热跑 默认上限 | ① 冷跑 默认上限 |
|------|------------------|-----------------|-----------------|
| 图像输入 | 1792×2304 | 1280×1664 | 1280×1664 |
| 视觉 token / prompt token | 4032 / 4059 | 2080 / 2107 | 2080 / 2107 |
| 图像编码 `clip_encode` | 1213 ms | 460 ms | 7831 ms |
| 图像解码批次 | 1146 + 1475 ms | 1108 + 353 ms | 1393 + 354 ms |
| `prompt eval` | **1304.65 t/s**（3111.19 ms / 4059 tok） | **1215.44 t/s**（1733.53 ms / 2107 tok） | 14.10 t/s（149421.92 ms / 2107 tok） |
| 生成 | **96.00 t/s**（12635.93 ms / 1213 runs） | **101.93 t/s**（11154.49 ms / 1137 runs） | 46.89 t/s（26762.63 ms / 1255 runs） |
| `load time` | 135.65 ms | 131.13 ms | 96215.74 ms |
| 总耗时（插件 image timing） | 24.26 s（Prompt executed 25.93 s） | 20.51 s（22.13 s） | 191.44 s（201.27 s） |
| 输出 token | 1213 | 1137 | 1255 |
| SYCL 计算缓冲 | 490.0000 / 33.0254 MiB | 同左 | 同左 |

**与 0.4.9 同输入对比（③ vs 0.4.9 热跑，均为 1792×2304 / 4032 / 4059）**：

| 项 | 0.4.9 | 0.4.11（max=4096） | Δ |
|----|-------|---------------------|---|
| 图像编码 | 1099 ms | 1213 ms | +10.4% |
| 图像解码 | 1123 + 1396 ms | 1146 + 1475 ms | +2.0% / +5.7% |
| `prompt eval` | 1351.06 t/s | 1304.65 t/s | −3.4% |
| 生成 | 97.33 t/s | 96.00 t/s | −1.4% |
| 输出 token | 1144 | 1213 | +6.0%（输出更长，总耗时不可直接比） |
| `load time` | 125.94 ms | 135.65 ms | 持平 |
| SYCL 计算缓冲 | 513.02 / 28.03 MiB | 490.00 / 33.03 MiB | 合计 −18.02 MiB |

> **结论：同输入下 0.4.11 基本持平** —— 生成 −1.4%、`prompt eval` −3.4%（与 0.4.7→0.4.9 时 ±1% 的运行波动同量级），图像编码 +10.4%（绝对 +114 ms，仍比 0.4.6 的 11158 ms 快 89%）。**本版 34 项 SYCL 提交以新能力与正确性为主，没有 0.4.9 `#32109` 那种定向优化，因此不应期待吞吐提升。**
>
> **默认上限下反而更快**：② 默认（2080 token）总耗时 **20.51 s**，比 0.4.9 的 21.40 s 快 4.2%，图像编码 1099 → 460 ms；代价是视觉细节随之降低。需要 0.4.9 级别的细节时把 `vision_image_max_tokens` 设 `4096`（③），上下文与耗时会回到 4032-token 水平。
>
> **② 生成 101.93 t/s 高于 4032 热跑的 96.00 t/s 不是矛盾**：上下文 2107 vs 4059 token，attention 工作量更小，属正常现象；同上下文比较只看 ③。
>
> **冷跑 191.44 s 比 0.4.9 的 181.94 s 慢 5% 是一次性 JIT 成本变大**（`load time` 89.5 → 96.2 s、冷 `prompt eval` 130.5 → 149.4 s，且本次输入 token 只有一半），不是稳态性能回退。缓存命中后 `load time` 回落到约 131 ms。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | **2026.2.0 Build 20261001**（icx，clang 23） |
| oneDNN | 3.13.2（随 oneAPI 2026.2 分发） |
| GPU | Intel Arc B580 Graphics（160 CU / 12526 MB / `Reorder=Y`） |
| SYCL runtime / driver | 20.1 / **1.17.39894+6** |
| llama.cpp | **b13496**（`e922afc6`；llama.cpp 1.2.0 / GGML 1.3.0） |
| 构建工具链 | Visual Studio 2022 BuildTools 17.14.27 + oneAPI `icx` 2026.2（`-fsycl`） |


## [0.4.9+sycl] - 2026-12-01

> ### ⚠️ 升级本版前，请先把 Intel oneAPI 更新到 2026.2
>
> 本 wheel 由 **oneAPI 2026.2**（clang 23）编译，其 `ggml-sycl.dll` 新增导入 **`mkl_intel_thread.3.dll`** 等运行库。**若目标机仍是 2026.1 或更早，SYCL 后端会加载失败并「静默回退 CPU」——不报错、不提示，只是速度断崖式下降。**
>
> 📥 **oneAPI 2026.2 下载**
>
> - 官方地址：https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html
> - 网盘备用：https://pan.quark.cn/s/be61433cc224
>
> 安装前请先完全退出 ComfyUI 等调用该库的程序；安装完成后**重启**，并确认启动脚本中仍有 `call setvars.bat`。正常启动日志应出现 `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes` 与设备 `[level_zero:gpu:0] Intel Arc ...`。

### Changed from JamePeng (upstream 0.4.8 + 0.4.9)

升级至 llama-cpp-python 0.4.9（基于 JamePeng `eee0c2e`）。**本次一次性跨越两个上游版本**（0.4.8 + 0.4.9），距 0.4.7 的 `c7c7055` 共 **71 个提交**；`vendor/llama.cpp` 由 `2a4daf0e0` 推进至 **`779b413a6`**（llama.cpp **b12881**，2026-12-01；子模块跨 **536 个提交**，其中触及 `ggml/src/ggml-sycl` 的 **27 个**）。上游段头分别为 `[0.4.8] Expanded TTS and Voice Cloning, YuE2 Stereo Song Generation, and llama.cpp 1.0 API Alignment` 与 `[0.4.9] Inkling 2 Mini Image Chat with DFlash2 or DSpark and Python Inference Migration to llama_batch_ext`。

- **⚠️ 破坏性迁移一：llama.cpp 1.0 原生 API 对齐（0.4.8）** —— 移除 `LlamaModel.token_cls()` 与 `defrag_thold`，`GGML_PREC_DEFAULT` 改为 `GGML_PREC_UNDEFINED`，RPC 协议 **9 → 10**（拒绝 protocol 9 服务端）。**已逐项 grep 插件源码：`token_cls` / `defrag_thold` / `GGML_PREC_DEFAULT` 均为零引用，不受影响。**
- **⚠️ 破坏性迁移二：Python 推理改用 `llama_batch_ext`（0.4.9 主线）** —— 文本生成、embedding、MTP、DFlash 全部改为提交扩展 batch，prefill 可重试更小的 token 范围。**新增校验：非因果 decode 在提交条目数超过 `n_ubatch` 时提前抛 `ValueError`** —— 本插件的生成与图像路径均为因果模式，且大图按 `2048 + 1984` 分批喂入，**不触发**。
- **MTMD handler 绑定到 `Llama` 实例（0.4.8）** —— `MTMDBaseHandler` 拒绝初始化后的跨模型复用，并释放部分 TTS 状态以便换模型重试。**本插件在 `memory_cleanup != persistent` 时每轮新建 `Llama()`（每次得到新 handler），`persistent` 时复用同一实例（`_global_llm`）—— 两种路径均不踩雷。**
- **与本插件无交集的能力扩张（简述）**：TTS / 语音克隆家族大幅扩张（Drama 3 参考克隆、Kokoro、tiny-voca、Qwen3-TTS 参考克隆、VoxCPM2、Zonos3、YuE2 立体声歌曲生成、Qwen3-ASR 语言元数据）；MTMD 支持自定义视频解码器；Inkling 2 Mini 图像对话 + DFlash2 / DSpark 投机解码。**均为纯文本 / 音频 / 新模型功能，与 Qwen3.5 视觉路径无交集。**
- **grammar / vocab / RPC 对齐**：JSON Schema→GBNF 拒绝倒置边界（`minLength > maxLength`、`minItems > maxItems`）、词表枚举补 PLAMO3 / SOPRANO / TEKKEN_NUM3、分词返回 INT32_MIN 按溢出处理、RPC 握手报告 `10.0.2`。**单机纯文本推理不命中。**
- **⚠️ vendor pin 语义已变更（重要，勿沿用 0.4.7 的告警）**：0.4.7 时上游把 pin 钉在 `ggml : prune`（`29dbbad2b`）与 `llama : prune`（`8ca5a8008`）**之前**，并要求不得改用更晚的 prune 提交；**本版 pin `779b413a6` 已包含这两个 prune 提交**（已核实祖先关系），ABI 断裂由上游通过 0.4.8 的 1.0 迁移正式消化。**因此 0.4.7 段那条警告对 0.4.9 不再适用**；但同样不要拿 0.4.7 时代的 Python 绑定去配本版 DLL，两者 ABI 不兼容。

- **SYCL 侧 27 个提交**，按本机 Qwen3.5-4B-Q4_K_M + B580 逐项判断。**先修正一个此前文档的认知偏差**：该模型元数据含 `qwen35.ssm.*`（`state_size = 128`、`conv_kernel = 4`、`inner_size = 4096`、`time_step_rank = 32`）与 `full_attention_interval = 4`、`block_count = 32`，即 **24 层 gated delta net（线性注意力）+ 8 层全注意力**交错，**并非此前 README 所述的纯 SWA hybrid**。这个结构决定了下面 kernel 的命中面：
  - **命中·视觉编码器（本版最大收益）**：**`#32109` sycl : optimize mtmd image processing** —— oneDNN SDPA 图在旧代码里的第一行判断是 `if (!mask || mask->type != GGML_TYPE_F16 || ...) return false;`，**必须有 mask 才走该路径**；而**视觉编码器是非因果、无 mask 的**，所以历版一直退回通用 SYCL FA。本提交在 `fattn-onednn.cpp` 增加**无 mask 版 SDPA 图**（省掉 Add 节点，scaled scores 直接喂 Softmax），源码注释原文即 *"the mask is optional: without one the SDPA graph has no Add node (e.g. vision encoders)"*。本机 `GGML_SYCL_FA_ONEDNN: 1`，**实测图像编码 11158 → 1099 ms（−90.2%）**。
  - **命中·24 层 GDN（线性注意力）**：**`#31762`** GDN **ESIMD** kernel —— 触发条件 `!kda && S_v == 128 && enable_esimd && state_slot_stride % 4 == 0 && state_d % 16 == 0`，本模型 `ssm.state_size = 128` **精确命中**、`GGML_SYCL_ENABLE_ESIMD: 1`；**`#32456`** column-blocked GDN kernel；**`#31669`** GDN 由 rollback 改为 replay；**`#31355`** 融合循环卷积窗（`ssm.conv_kernel = 4`，`GGML_SYCL_FUSE_CONV_WINDOW: 1`）。
  - **命中·8 层全注意力**：**`#30606`** BMG **D=256** 单查询 decode 路由到 FA vector kernel —— 条件为 BMG G21/G31 且 `Q->ne[0] == 256`，本机 B580 属 BMG G21、`attention.key_length = 256`，**精确命中**，且仅作用于 `n_tokens = 1` 的 decode 阶段（prefill 不走）。
  - **命中·全层**：**`#31753`** 融合 ADD / RMS_NORM / MUL 并向量化 RMS_NORM；**`#31428`** Grouped XMX GEMM 避免 SLM staging（配合 `GGML_SYCL_MMID_ESIMD: 1` 的 register-operand ESIMD kernel）。
  - **不命中**：`#31998` IQ4_NL / IQ4_XS 权重 reorder（Q4_K_M 不含该类型）；`#31871` / `#33035` / `#28898` FP8 E4M3 与 NVFP4 支持（本模型无 FP8 权重）；`#32533` / `#32387` / `#32135` / `#32202` BF16 支持（本构建 `GGML_SYCL_F16: no`）；`#31208` 移除 fattn-**mkl** 分支的 host-wait 图检查（本机 FA 走 oneDNN / vector 分支，非 mkl）。
  - **仅正确性 / 精度，无可测吞吐收益**：`#33214` batched f16 mul_mat 的广播 batch 与 strided src1 修复；`#32726` reorder 后 q6_K 按 f32 反量化以对齐 canonical kernel（Q4_K_M 中 Q6_K 张量极少且非热点）；`#32740` / `#33178` / `#31536` FA bias API 与 mask 广播修复；`#31799` ROLL 支持 permuted 源；`#31109` CONV_TRANSPOSE_1D 输入迭代边界；`#32213` bin-bcast 快速除法；`#29801` 全局 `ggml : prune`（不含 SYCL 特性）。

### Changed (this build)

- **零本地补丁**：本构建未应用任何本地 patch（`patches/` 下两个补丁自 0.3.49 起已作废，后续发版不要再 apply）。
- **打包方式不变（方案 A 精简版），剔除项仍为 6 个**：`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll`。**部署目标机需预装 Intel oneAPI，并由 `setvars.bat` 把运行库目录放入 `PATH`；启动脚本必须保留 `call setvars.bat`，否则会静默回退 CPU。**
- **`ggml-sycl.dll` 新增导入 `libimalloc.dll`**：来自 `oneAPI/mkl/2026.2/bin`（mimalloc 分配器），已确认位于 `setvars.bat` 设置的 `PATH` 内，**不随包分发，且无需新增剔除项**（它本就不在包内）。
- **whl 体积 43.13 → 47.54 MiB（45,220,961 → 49,847,300 B）**，增量几乎全部来自 `ggml-sycl.dll`（**75,456,512 → 82,377,728 B，+6,921,216 B / +6.60 MiB**），即新增的 ESIMD 融合 GEMM 与 GDN kernel。md5 = `43ad5b2d962c453327a88a9ebe9f0877`。包结构不变：**49 条目 / 26 个 `.py` / 15 个 DLL 路径**（`bin/` 7 + `lib/` 8），6 个应剔除项零残留，与 `site-packages` 逐字节一致。
- **插件兼容性零改动（AST 逐函数比对）**：`Llama.__init__` **76** 个参数、`create_chat_completion` **55** 个参数、`GenericMTMDChatHandler.__init__` **6** 个参数，三项与 0.4.7 **完全一致**。[comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) **无需任何改动**。
- **新增 SYCL 环境变量 3 个**：**`GGML_SYCL_FUSE_CONV_WINDOW`**（默认 `1`，融合循环卷积窗）、**`GGML_SYCL_MMID_ESIMD`**（默认 `1`，fused GEMM 走 register-operand ESIMD kernel、不落 SLM）、**`GGML_SYCL_FA_TILE_DEBUG`**（默认 `0`，仅调试用途）。按源码引用统计 **42 → 45**，**无移除**；`GGML_SYCL_ENABLE_GRAPH` 仍默认 `0`，`GGML_SYCL_FA_DPAS` / `GGML_SYCL_ENABLE_ESIMD` / `GGML_SYCL_XMX_MAX_COLS` 默认值不变。
- **显存工作集与 0.4.3 ~ 0.4.7 完全一致**：`SYCL0 compute buffer size` = **513.0216 MiB**、`SYCL_Host compute buffer size` = **28.0254 MiB**，冷热两次运行均 `matches expectation`，**未增长、无泄漏**。
- **构建配置**：零错误一次通过（**11 分 21 秒**）。宏状态 `GGML_SYCL_SUPPORT_XMX: yes`、`GGML_SYCL_GRAPH: yes`、`GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes`、`GGML_SYCL_SUPPORT_VMM: yes`、`GGML_SYCL_DNNL: yes`、`GGML_SYCL_F16: no`（决定 `GGML_SYCL_DYNAMIC_PRECISION: F32`）。设备枚举 `[level_zero:gpu:0] Intel Arc B580 Graphics` / 160 CU / 12526 MB / `Reorder=Y`。
- **⚠️ 冷跑生成速度只有热跑的一半（本版新增现象，非缺陷）**：新增的 decode-only kernel 在 prefill 阶段不触发，只能在首次生成时 JIT，详见性能段说明。**装完升级或换驱动后的第一次运行，请忽略生成速度。**
- **`find_slot: non-consecutive token position` 告警已消失（改善）**：0.4.7 及以前每条图像 batch 会刷 8 条该告警，本版两次运行**均为零条** —— 应是 `llama_batch_ext` 迁移改变了 batch 位置检查路径。同时新增了 `_create_bitmap_func` / `mtmd_group_mergeable_bitmaps` / `add_media: preproc_out` / `image_tokens->nx` 等 verbose 输出，属正常信息，非错误。
- **⚠️ 已知集成注意（延续 0.3.48 起）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题，**本版仍未做专项复测**（两次真机跑均沿用 `ctx_checkpoints=-1`）。**建议继续沿用 `-1`**；插件自 `1f0fc15` 起已默认 `-1` 并带响应式 `n_ctx` hint。
- **设备侧 checkpoint 的日志显示瑕疵（延续 0.4.5 ~ 0.4.7，不影响功能）**：`saved device checkpoint ... size=0.00 MiB`，而紧邻上一行 `~llama_io_write_device: allocated 'SYCL0' buffer 50.250 MiB` 证明实际已分配 50.25 MiB —— 设备路径未填 size 统计字段，属打印问题，显存核算不受影响。

### Performance (measured, Intel Arc B580)

> 测试机 **Intel Arc B580 Graphics**（160 CU / 12526 MB / `Reorder=Y`）。**本次热跑与 0.4.6 基线使用的是同一张图**（1792×2304 / 4032 视觉 token / 4059 prompt token），因此**可做全指标严格对比**，不再有 0.4.7 那种「图不同只能比速率」的限制。0.4.7 的热跑用的是另一张图（2336×1760 / 4015 token），仅备查。
>
> ⚠️ **驱动有小幅变化**：`1.17.39894+4` → **`1.17.39894+6`**（同一 SYCL 20.1 主线，仅构建号递进）。严格来说本次不是纯软件变量，但补丁号级差异不足以解释两位数百分比的变化。

**Qwen3.5-4B-Uncensored-Q4_K_M + mmproj-BF16**（`n_ctx=8192`、`n_batch=2048`、`ctx_checkpoints=-1`、`memory_cleanup=full_cleanup`）：

| 指标 | 0.4.9 冷跑 | 0.4.9 热跑 |
|------|-----------|-----------|
| 视觉 token / prompt token | 4032 / 4059 | 4032 / 4059 |
| 图像编码 `clip_encode` | 10346 ms | **1099 ms** |
| 图像解码 | 1317 + 1381 ms | 1123 + 1396 ms |
| `prompt eval` | 31.11 t/s（130456.75 ms / 4059 tok） | **1351.06 t/s**（3004.31 ms / 4059 tok） |
| 生成 | 46.53 t/s（26114.78 ms / 1215 runs） | **97.33 t/s**（11753.64 ms / 1144 runs） |
| 总耗时 | 181.94 s | **23.00 s** |
| `load time` | 89538.87 ms | 125.94 ms |
| `graphs reused` | 1209 | 1138 |
| `graph reallocs` | 0 / 0 | 0 / 0 |
| SYCL 计算缓冲 | 513.0216 / 28.0254 MiB | 同左 |

**与 0.4.6 同图同 token 对比（均为热跑）**：

| 项 | 0.4.6 | 0.4.9 | Δ |
|----|-------|-------|---|
| 图像编码 | 11158 ms | **1099 ms** | **−90.2%** |
| `prompt eval` | 1330.03 t/s | **1351.06 t/s** | **+1.6%** |
| 生成 | 90.66 t/s | **97.33 t/s** | **+7.4%** |
| 总耗时 | 38.22 s | **23.00 s** | **−39.8%** |
| SYCL 计算缓冲 | 513.0216 / 28.0254 MiB | 同左 | 一致 |

> **三处增益均可从源码定位，不是测量噪声**：
> 1. **图像编码 −90%** = `#32109` 让视觉编码器的**无 mask SDPA 首次走上 oneDNN GPU 路径**（旧代码 `if (!mask || ...) return false;` 直接跳过整条路径）。
> 2. **生成 +7.4%** = 24/32 层 GDN 命中 `#31762` ESIMD kernel（`state_size = 128` 精确匹配）+ `#32456` / `#31669` / `#31355`；8/32 层全注意力命中 `#30606` BMG D=256 FA vector kernel；全层再叠加 `#31753` 融合算子。
> 3. **prefill +1.6%** 幅度小且合理 —— prefill 是批量矩阵乘，受益于 `#31428`（XMX 不落 SLM）与 `#31753`，而 GDN 的 ESIMD kernel 主要面向 decode。**这个量级不应被解读为「prefill 没优化」**。

> **⚠️ 冷跑生成 46.53 t/s 只有热跑的一半，这是本版新增现象，请勿据此判断性能**：新增的 decode-only kernel（GDN ESIMD、D=256 FA vector、融合 RMS_NORM）只在 `n_tokens = 1` 时触发，**prefill 阶段完全碰不到它们，因此无法借 prefill 完成 JIT**；首次生成要现场编译，代价约 **13.6 s**（按热跑 10.27 ms/token 折算 1215 run 应为 12478 ms，实测 26114.78 ms）。同类成本在图像编码上同样存在（冷跑 10346 ms vs 热跑 1099 ms，约 9.2 s JIT）。**0.4.7 及以前冷跑生成与热跑几乎一致（90.53 vs 90.02），正是因为当时没有 decode-only 的新 kernel。**
>
> **该成本一次性**：`load time` 从 89538.87 ms 回落至 125.94 ms，即证明 Level Zero program cache 已生效。**升级 / 换驱动后的第一次运行请忽略速度，第二次起才是真实水平。**

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | **2026.2.0 Build 20261001**（icx，clang 23） |
| oneDNN | 3.13.2（随 oneAPI 2026.2 分发，版本目录仍为 2026.1） |
| GPU | Intel Arc B580 Graphics（160 CU / 12526 MB / `Reorder=Y`） |
| SYCL runtime / driver | 20.1 / **1.17.39894+6** |
| llama.cpp | **b12881**（`779b413a6`） |
| 构建工具链 | Visual Studio 2022 BuildTools 17.14.27 + oneAPI `icx` 2026.2（`-fsycl`） |

## [0.4.7+sycl] - 2026-11-13

> ### ⚠️ 升级本版前，请先把 Intel oneAPI 更新到 2026.2
>
> 本 wheel 由 **oneAPI 2026.2**（clang 23）编译，其 `ggml-sycl.dll` 新增导入 **`mkl_intel_thread.3.dll`** 等运行库。**若目标机仍是 2026.1 或更早，SYCL 后端会加载失败并「静默回退 CPU」——不报错、不提示，只是速度断崖式下降。**
>
> 📥 **oneAPI 2026.2 下载**
>
> - 官方地址：https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html
> - 网盘备用：https://pan.quark.cn/s/be61433cc224
>
> 安装前请先完全退出 ComfyUI 等调用该库的程序；安装完成后**重启**，并确认启动脚本中仍有 `call setvars.bat`。正常启动日志应出现 `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes` 与设备 `[level_zero:gpu:0] Intel Arc ...`。

### Changed from JamePeng (upstream 0.4.7)

升级至 llama-cpp-python 0.4.7（基于 JamePeng `c7c7055`；距 0.4.6 的 `1dd04be` 共 **16 个提交**，其中 `c7c7055` 仅提升版本号、`48f9e5f` / `53307b7` / `8861bb1` / `fc174e6` / `6751fef` 五个仅推进子模块指针，其余 10 个为实际代码改动）。上游 CHANGELOG 段头 `[0.4.7] MTP Device States, Extra GGUF Shards, and Native API Alignment`。关键改动（来自 JamePeng CHANGELOG）：

- **MTP 设备侧 hidden-state 传输（本版主线）**：非 shared MTP 的 catch-up 状态改为借用设备行提交，仅把待决 hidden 行拷回 host；保留接受率与回滚状态。shared-KV assistant、chained heads 与不支持的原生后端仍走 host 捕获，可用 **`LLAMA_MTP_DEV=0`** 强制 host 路径；新增 **`draft_n_ubatch`** 配置草稿物理微批大小。**本插件不使用投机解码，不命中。**
- **额外 GGUF 分片与外部 PLE 表**：新增 `Llama(model_shards=...)` 与 `SpecConfig.draft_model_shards`，可为主模型追加兼容的附属模型文件（主模型须排首位）；路径做校验与去重、保留 UTF-8 文件名、分片设置经构造器序列化保留。**单文件部署不命中，新增参数向后兼容。**
- **bindings 与原生导出对齐**：补可选 NextN device-state、architecture-capability、decision-label 绑定，并配 MSVC / Mach-O / ELF 三套符号别名；修正量化 enum 返回类型；context 参数对齐 **`moe_cache_cpu_share`** 并暴露其校验后的高层设置，draft context 保持 MoE 缓存禁用。**`Llama.__init__` 参数总数仍为 76，与本插件签名完全兼容。**
- **RPC protocol 9 预检对齐**：接受兼容的 protocol 9 服务端而非当作版本不符拒绝，保留原生 major/minor 兼容检查；补充握手分片、不兼容版本与空设备列表的覆盖。**单机运行不命中。**
- **MTMD 音频 ABI 与流式重采样器**：对齐原生音频输入 `temp` 字段、TTS 温度收敛为单一可选设置（缺省时保留模型默认）；新增 mono float32 PCM 重采样器 init/process/free 绑定（含输出所有权与透传别名说明）；多模态提示中识别 **Kimi K3.1** 图像占位符。**落在包内 `llama_multimodal.py`（+660 B）与 `mtmd_cpp.py`（+1,651 B），`GenericMTMDChatHandler.__init__` 仍为 6 参数，插件无需改动。**
- **grammar 对齐**：支持数值 `allOf` 交集、拒绝空整数区间、统一 128 层转换上限；修正国际象棋与日本将棋规则并同步 JSON 数组规则。**`llama_grammar.py` 首次出现内容变化（55,916 → 58,818 B，+2,902 B）**，0.4.6 时该文件零改动。
- **⚠️ vendor pin 语义（自建者必读）**：上游明确把 `vendor/llama.cpp` 钉在 **`2a4daf0e0`**，即位于 `ggml : prune`（`29dbbad2b`）与 `llama : prune`（`8ca5a8008`）**之前**，并注明 *"Native distributions must be rebuilt from this revision to match the updated context and audio parameter ABIs."* —— **本构建正是基于该修订编译**，不要改用更晚的 prune 提交重编，否则 context 与音频参数 ABI 会与 Python 绑定不匹配。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `18ab62a` 推进至 `2a4daf0e0`（llama.cpp **`b12174`** → **`b12345`**，2026-11-12；子模块跨 **171 个提交**）。SYCL 侧 **13 项**（触及 `ggml/src/ggml-sycl` 的 12 个提交 + 打包侧 `#32005`），按本机 Q4_K_M + B580 逐项判断：
  - **直接命中（打包侧，本版关键）**：**`#32005` 为 Windows SYCL 发布包补充缺失的 MKL 运行时 DLL** —— 上游同样发现了这个问题。oneAPI 2026.2 编出的 `ggml-sycl.dll` 新增导入 **`mkl_intel_thread.3.dll`**（以及 `libimalloc.dll` / `tbb12.dll` / `libiomp5md.dll`），缺失时 `LoadLibrary` 直接失败、SYCL 后端被静默跳过并回退 CPU。本构建按方案 A 把它一并列入剔除项（详见下方打包段），由目标机的 oneAPI 提供。
  - **命中本机（防护 / 稳定性 / 正确性）**：**`#31285` 拒绝超出显存的设备缓冲 + 新增 `GGML_SYCL_BMG_VRAM_CHECK`（默认 `1`）** —— 仅对 **BMG 架构** + `GGML_SYCL_MEM_BUFFER` 类型的分配生效，超出时打印 `cannot allocate ... MiB: ... MiB usable` 并**拒绝分配**（而非让驱动崩溃），**B580 属 BMG，本版默认生效**；**`#31138` oneDNN FA cache 线程安全化并 memoize 运行时失败**（本机 `GGML_SYCL_FA_ONEDNN: 1`，命中）；**`#31784` 修复 SYCL `CLAMP` 对 strided view 的支持**（视觉投影链路可能命中，属正确性修复）；**`#31896` MUL_MAT src1 精度 gating** —— 把 `dst->op_params[3]` 换成 `ggml_prec_get_src(dst, 1)`、`op_params[0] == GGML_PREC_DEFAULT` 换成 `ggml_prec_get_acc(dst) == GGML_PREC_UNDEFINED`，并在 `device_supports_op` 中拒绝 src1 精度为 BF16 / F32 的 MUL_MAT，本机 `DYNAMIC_PRECISION: F32` 且标准推理不设精度标注，**路径不变**；`#31126` / `#32013` 缓存 device-id（单卡仅有微优化，无可测收益）。
  - **不命中**：`#31873` AOT 超 4GB 修复（本机走 JIT，无 AOT 产物）；`#30156` 设备侧 MoE 调度器（dense 模型，`GGML_SYCL_MMID_SCHED: 1` = DEVICE 但无 MoE 不触发）；`#31574` 为 **Alchemist（DG2 / A770）** 在 `head_dim=64` 解禁 oneDNN fused SDPA —— **B580 是 Battlemage，不适用**；`#30802` YaRN 截断配置（`n_ctx=8192` 未启用 YaRN）；`#30857` `SWIGLU_OAI` 的 f16 支持（本构建 `GGML_SYCL_F16: no`，且 Qwen 走标准 SWIGLU）；`#31465` CPY 到 Q4_1 / Q5_1 / Q8_0 的精确舍入（本模型无这些类型主权重，属精度）。
  - **⚠️ 一条易误读**：`#31084`（CUDA / Metal radix Top-K 确定性）在本仓库中**不含任何 SYCL 代码改动**（改动仅 `ggml-cuda`、`ggml-metal` 与测试），不应计入 SYCL 项。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**（`patches/` 下两个补丁自 0.3.49 起已作废，上游已正式修复，**后续发版不要再 apply**）。
- **🆕 打包方式为精简版（方案 A），剔除项由 5 个增至 6 个**：新增剔除 **`mkl_intel_thread.3.dll`**（**38.95 MiB**）—— oneAPI 2026.2 编出的 `ggml-sycl.dll` 新增依赖它，若随包分发会让 whl 从 **43 MiB 直接翻到约 84 MB**。完整剔除名单：`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`、`mkl_intel_thread.3.dll`。**部署目标机需预装 Intel oneAPI，并由 `setvars.bat` 把 oneAPI 运行库目录放入 `PATH`。**
  - **实测确认**：剔除后在本机（`setvars.bat` 环境）SYCL 后端正常加载 —— `SYCL_DEVICE=YES`、`L0_FOUND=YES`、设备枚举为 `[level_zero:gpu:0] Intel Arc B580 Graphics`、`Reorder=Y`，未回退 OpenCL / CPU，生成速度与 0.4.6 持平（见性能段）。
  - **⚠️ 必须保留 `setvars.bat`**：若启动脚本去掉 `setvars.bat`，上述被剔除的 DLL 无人提供，`ggml-sycl.dll` 会加载失败并**静默回退 CPU**，且不会有醒目的报错。曾尝试「免 setvars」方案（补齐 12 个 DLL + 调整 `lib/` 加载路径），已实测否决：B580 在 2026.2 上要求 **Level Zero v2 adapter**，而 `ur_adapter_level_zero_v2.dll` 报 **error 127（入口点缺失）**，退回 `[opencl:gpu:0]`；且把 `ur_win_proxy_loader.dll` 放进 `lib/` 会改变 UR loader 的搜索路径，反而破坏正常配置。**结论：维持精简 whl + 强制 `setvars.bat`。**
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。其来源是 **VS 2022 VC Redist（`Microsoft.VC143.OpenMP.LLVM`）**，与 oneAPI 版本无关，**不受本次 oneAPI 升级影响**（字节数与 0.4.6 完全一致）。
- **oneAPI 2026.2 编译迁移**：编译器由 oneAPI 2026.1 的 clang **22** 升至 2026.2 的 clang **23**（`icx` 2026.2.0 Build 20261001）。**构建参数无需改动**，`build_install.bat` 仍旧 `call setvars.bat`；随附的 oneDNN 仍为 **3.13.2**（`dnnl/latest` 指向 2026.1，oneAPI 2026.2 安装包内**没有** 2026.2 版 oneDNN 目录），运行时 DLL 名称未变。
- **与 0.4.6 逐条目对拍**：包内条目数一致（**49 个条目 / 26 个 `.py` / 15 个 DLL 路径**，`llama_cpp/bin/` 与 `llama_cpp/lib/` 各一份为既有结构），`.py` **零新增零删除**，其中 **9 个文件内容变化**：`llama_cpp.py`（+8,227 B）、`_internals.py`（+5,313 B）、`llama_speculative.py`（+5,499 B）、`llama_grammar.py`（+2,902 B，0.4.6 为零改动）、`mtmd_cpp.py`（+1,651 B）、`llama.py`（+1,071 B）、`llama_multimodal.py`（+660 B），以及 **`__init__.py`、`_rpc.py` 字节数不变但 md5 变化**（版本字符串 / 空白差异，非逻辑改动）。
  - DLL 变化：**`ggml-sycl.dll` 75,746,304 → 75,456,512 B（−289,792 B / −283 KB，本版唯一缩小的 DLL）**、`llama-common.dll` +65,536 B、`mtmd.dll` +41,984 B、`llama.dll` +40,960 B、`ggml-cpu.dll` +14,848 B、`ggml-base.dll` +3,072 B、`ggml.dll` −512 B；`libomp140.x86_64.dll` 字节数完全不变。
  - **whl 体积 43.34 MiB（45,447,114 B）→ 43.13 MiB（45,220,961 B）**，md5 = `cbede18e0214fadc5c980d773a9e43ac`。whl 内 DLL 与本机 `site-packages` 逐字节一致，**6 个应剔除 DLL 无任何残留**（`dnnl` / `mkl_core.3` / `mkl_sycl_blas.6` / `mkl_tbb_thread.3` / `tbb12` / `mkl_intel_thread.3` 全部不在包内）。
- **插件兼容性零改动（AST 逐函数比对）**：`Llama.__init__` **76 个参数**、`create_chat_completion` **55 个参数**、`GenericMTMDChatHandler.__init__` **6 个参数**，三项与 0.4.6 **完全一致**。[comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) **无需任何改动**。
- **新增 API 位置核实（易踩坑）**：`LlamaModel.suppress_tokens` / `LlamaModel.classifier_free_guidance` / `LlamaContext.supports_embd_row` / `LlamaContext.set_embeddings_layer_inp_dev` 均已验证可用，但**全部位于 `llama_cpp._internals`**；顶层 `llama_cpp` **不导出** `LlamaModel` / `LlamaContext`（`dir(llama_cpp)` 中与 Model 相关者仅 `LlamaDraftModel` / `LlamaModelKVOverrideType` / `LlamaModelMetaKey`）。**写探测脚本时不可用 `hasattr(llama_cpp.LlamaModel, ...)` 判断，否则会误报缺失。**
- **显存工作集与 0.4.3 / 0.4.5 / 0.4.6 完全一致**：`SYCL0 compute buffer size` = **513.0216 MiB**、`SYCL_Host compute buffer size` = **28.0254 MiB**，冷热两次运行均 `matches expectation`，**未增长、无泄漏**。新增的 BMG VRAM 检查（`GGML_SYCL_BMG_VRAM_CHECK=1`）在本次 4032-token 大图下**未触发拒绝**，分配正常通过。
- **构建配置**：零错误一次通过（**10 分 28 秒**）。宏状态 `GGML_SYCL_SUPPORT_XMX: yes`、`GGML_SYCL_GRAPH: yes`、`GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes`、`GGML_SYCL_SUPPORT_VMM: yes`、`GGML_SYCL_DNNL: yes`、`GGML_SYCL_F16: no`（决定 `GGML_SYCL_DYNAMIC_PRECISION: F32`，与历版一致）。
- **⚠️ 构建环境注意（本机复现，备查）**：`-fsycl` 设备侧编译在 `fattn-vec-instance-q4_0-f16.cpp` 处**第二次出现死锁**（进程 CPU 零增长、构建目录停止更新，两次采样间隔 15 秒完全不变），`taskkill /F /T` 清理整棵进程树后在沙箱外重跑即通过。此现象与 0.4.5 记录的链接期死锁同源，**不是代码问题**。
- **新增 SYCL 环境变量 2 个**：**`GGML_SYCL_BMG_VRAM_CHECK`**（默认 `1`，仅 BMG + `GGML_SYCL_MEM_BUFFER` 分配时检查可用显存，超出则拒绝并报错，可用 `0` 关闭）、**`GGML_SYCL_MMID_SCHED`**（默认 `1` = `GGML_SYCL_MMID_SCHED_DEVICE`，设备侧 MoE 调度，仅 MoE 模型生效）。按源码引用统计，环境变量总数 **40 → 42**，**无移除**；其余（含 `GGML_SYCL_FA_DPAS`、`GGML_SYCL_ENABLE_XMX_ESIMD`、`GGML_SYCL_XMX_MAX_COLS`、`GGML_SYCL_GRAPH_EVICTION_TIMEOUT`）默认值不变，**`GGML_SYCL_ENABLE_GRAPH` 仍默认 `0`**（graph 录制/重放不自动生效）。
- **handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `Qwen35ChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` 七件套全部可正常导入。注意 `MTMDBaseHandler`、`MTMDAudioGenerator` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**（历次核对均为此结果，非缺失）。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49 / 0.4.0 / 0.4.1 / 0.4.2 / 0.4.3 / 0.4.5 / 0.4.6）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题，**本版仍未做专项复测**（两次真机跑均沿用 `ctx_checkpoints=-1`）。**建议继续沿用 `ctx_checkpoints=-1`**；插件自 `1f0fc15` 起已默认 `-1` 并带响应式 `n_ctx` hint。**本 wheel 本身不涉及该问题。**
- **设备侧 checkpoint 的日志显示瑕疵（延续 0.4.5 / 0.4.6，不影响功能）**：`saved device checkpoint ... size=0.00 MiB`，而紧邻上一行 `~llama_io_write_device: allocated 'SYCL0' buffer 50.250 MiB` 证明实际已分配 50.25 MiB —— 设备路径未填 size 统计字段，属打印问题，显存核算不受影响。
- **`find_slot: non-consecutive token position` 告警为非回归**：该告警在 0.4.3 / 0.4.5 / 0.4.6 日志中同样存在，源自图像 chunk 的 batch 分段解码，属既有行为，本版未新增。

### Performance (measured, Intel Arc B580)

> 测试机为 **Intel Arc B580 Graphics**，驱动与 0.4.6 完全一致（SYCL 20.1 / `1.17.39894+4` / 160 CU / `Reorder=Y`），硬件侧无变量。**⚠️ 但本次热跑所用的图与 0.4.6 基线不是同一张**（0.4.7 热跑为 **2336×1760 / 4015 tokens**，0.4.6 基线为 **1792×2304 / 4032 tokens**），因此**只对速率类指标做 Δ 对比，不对 `clip_encode` 与总耗时做跨版本横比**。同图对比（1792×2304 / 4032 tokens）由冷跑提供，仅作完整性与 JIT 成本备查。

**Qwen3.5-4B-Uncensored-Q4_K_M + mmproj-BF16**（`n_ctx=8192`、`n_batch=2048`、`ctx_checkpoints=-1`、`memory_cleanup=full_cleanup`）：

| 指标 | 大图 2336×1760（热） | 大图 1792×2304（冷，仅备查） |
|------|----------------------|------------------------------|
| 视觉 token 数 | 4015 | 4032 |
| 图像编码 `clip_encode` | **11233 ms** | 26731 ms |
| 图像解码 | 1125 + 1451 ms | 3935 + 3161 ms |
| `prompt eval` | **1328.76 t/s**（3041.93 ms / 4042 tok） | 31.59 t/s（128494.43 ms / 4059 tok） |
| 生成 | **90.02 t/s**（12897.76 ms / 1161 runs） | 90.53 t/s（13774.83 ms / 1247 runs） |
| 总耗时 | 42.03 s | 191.62 s |
| `load time` | 131.20 ms | 66111.51 ms |
| `graphs reused` | 1155 | 1241 |
| `graph reallocs` | 0 / 0 | 0 / 0 |
| SYCL 计算缓冲 | 513.0216 / 28.0254 MiB | 同左 |

**与 0.4.6 的对比**（速率类指标）：

| 项 | 0.4.6 | 0.4.7 | Δ |
|----|-------|-------|---|
| `prompt eval`（热） | 1330.03 t/s | **1328.76 t/s** | **−0.10%（持平）** |
| 生成（热） | 90.66 t/s | **90.02 t/s** | **−0.71%（噪声内）** |
| 生成（冷） | 89.89 t/s | **90.53 t/s** | +0.7%（噪声内） |
| SYCL 计算缓冲 | 513.0216 / 28.0254 MiB | 同左 | 一致 |

> **为什么本版没有性能提升（重要，勿误读上游数据）**：本次 SYCL 侧的 13 项改动**没有一项面向 `mul_mat` 吞吐** —— 逐项性质为：打包修复（`#32005`）、显存分配防护（`#31285`）、线程安全与失败记忆化（`#31138`）、`CLAMP` 正确性（`#31784`）、精度语义对齐（`#31896`）、device-id 缓存微优化（`#31126` / `#32013`）、AOT（`#31873`）、MoE 调度（`#30156`）、Alchemist 专用解禁（`#31574`）、YaRN（`#30802`）、CPY 舍入精度（`#31465`）、`SWIGLU_OAI` f16（`#30857`）。因此 **prefill 与生成双双持平正是预期结果**，而非"优化失效"；0.4.6 的 +5.9% 生成提升来自 `#31013` / `#31008` / `#31325` 那批 MMVQ 模板化，本版无同类提交。
>
> **冷跑数据为何不能横比**：冷跑 `load time` 66.1 s、`clip_encode` 26.7 s、`prompt eval` 31.59 t/s —— 原因是**全新 DLL 使 Level Zero 的 program cache 全部失效、kernel 被全量重新 JIT**。该成本**一次性**，第二次运行 `load time` 即回落至 **131 ms**，`prompt eval` 恢复至 1328.76 t/s。**但生成速度（90.53 t/s）在冷跑时已正常**，因为 decode 所需 kernel 在 encode 阶段就已完成 JIT。
>
> **生成速度两次独立读数一致性**：冷跑 90.53、热跑 90.02，跨两种图像尺寸与两种 cache 状态的偏差仅 **0.57%**，说明该指标稳定可复现，与 0.4.6 的 90.66 差异属测量噪声（历史同版本间波动即在此量级）。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | **2026.2.0 Build 20261001**（icx，clang 23） |
| oneDNN | 3.13.2（随 oneAPI 2026.2 分发，版本目录仍为 2026.1） |
| GPU | Intel Arc B580 Graphics（160 CU / 12526 MB / `Reorder=Y`） |
| SYCL runtime / driver | 20.1 / 1.17.39894+4 |
| 构建工具链 | Visual Studio 2022 BuildTools 17.14.27 + oneAPI `icx` 2026.2（`-fsycl`） |

## [0.4.6+sycl] - 2026-11-07

### Changed from JamePeng (upstream 0.4.6)

升级至 llama-cpp-python 0.4.6（基于 JamePeng `1dd04be`；距 0.4.5 的 `3fc39b2` 共 **30 个提交**，其中 `ec56af2` 仅提升版本号、`1dd04be` 仅修 macOS CI 的 Metal 后端注册检查，**Python 与原生代码零变化**）。上游 CHANGELOG 段头 `[0.4.6] Chatterbox & Drama 3 TTS, Faster Speculative Decoding, and Native API Alignment & Fixes`。关键改动（来自 JamePeng CHANGELOG）：

- **Gemma4 shared-KV MTP prefill 优化（投机解码）**：改用 masked target NextN 输出、跳过无输出批次的 hidden-state 读取、按原始 batch 索引访问稀疏 prefill 输出；非 shared MTP 与完整验证行仍走 dense catch-up，无输出媒体回调不保留陈旧缓冲。上游 RTX 5090 实测 1076-token prompt prefill 142.5 → 98.9 ms（**−30.6%**）、首 token 164.2 → 120.9 ms（−26.4%）、端到端 140.4 → 145.4 tok/s（+3.6%），256-token 输出与草稿接受率不变。**需 MTP 草稿模型；本插件未使用投机解码，不命中。**
- **DFlash 设备侧特征传输**：跨 Win/Linux/macOS 绑定可选 device-feature 扩展，为 `LlamaBatchExt` 增加 context-bound device row 引用；兼容路径改用原生 device buffer 传输 target 特征，保留源行索引。上游 RTX 5090 实测 Qwen3.6-27B+DFlash 137.6 → 147.3 tok/s（+7.0%）、Qwen3.8-27B+DSpark 68.9 → 71.8 tok/s（+4.3%）。**需投机解码，不命中。**
- **Chatterbox / Drama 3 TTS**：新增非流式 Chatterbox Turbo / Multilingual V3（参考音频或预置音色、token 采样、默认音色选择）；校验多语言 backbone 的 CFG 元数据、成对序列与统一 KV，保留显式 `n_seq_max` 不再翻倍；Drama 3 采用 helper 管理采样、speaker tag 与模型专属校验；Pocket TTS 允许从权重内嵌音色、拒绝参考音频与音色冲突。**纯 TTS 功能，与本构建的视觉推理路径无关。**
- **MTMD 音视频 ABI 对齐**：更新 audio stream、generation input/info、video、clip 参数布局，移除过时的 audio 布局探测；补齐缺失的 audio 查询、生成输出模式、音色查询、tensor 读取、reference-state 装配与 video 配置/模板绑定；能力探测集中化并保留可选查询缺失时的回退；新增 `video_no_soundtrack` 并纳入媒体缓存标识，对齐 Qwen3-VL 视频格式与 LFM3 视觉边界归一化；chunk 序列化要求可写缓冲，禁止写入不可变 `bytes`。**对应包内 `llama_multimodal.py` / `mtmd_cpp.py` 改动**；`GenericMTMDChatHandler` 仅在签名末尾追加 `video_no_soundtrack=None`，**向后兼容，插件无需改动**。
- **GGML enum / graph ABI 修正与 tensor API 扩展**：修正偏移的 op ID、为 graph 增加 UID 字段、拆分 optimizer 与 graph-build 枚举类；新增 FP8 E4M3 定义、precision 枚举、批量 tensor copy/set/get 绑定，以及 indexed flash attention 与 rank 通信回调；原生 tensor 传输回归改用 backend 对齐缓冲以避免对齐崩溃。**新增 `LlamaContext.supports_embd_row` / `set_embeddings_layer_inp_dev`、`LlamaBatchExt.add_embd_row`**（本构建已验证可用）。
- **context 单序列预算与采样器安全清理**：`n_ctx()` 保留为原生**总容量**，新增 **`n_ctx_seq()`** 用于生成、context shifting 与多模态容量检查；`truncate=False` 的超限 embedding 输入提前拒绝，合并 embedding 批次按总 KV 容量设界；采样器变更与 target/draft 重置同步到共享 KV 清理之前，原生拒绝后对齐采样器归属，detach 失败时保留至 context 析构；失败时释放部分初始化的采样器与 MTP 资源。**行为变化仅在 `n_seq_max > 1` 且 `kv_unified=False` 时出现**（每序列窗口变小）；本插件不传 `n_seq_max`（默认 1），**不受影响**。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `74bca39` 推进至 `18ab62a8e`（llama.cpp **`b11870`** → **`b12174`**，2026-11-06；子模块跨 **304 个提交**）。SYCL 侧 **14 项**，按本机 Q4_K_M + B580 逐项判断：
  - **命中本机路径**：**`#31013` plain MMVQ launch 三元组模板化**、**`#31008` per-quant concat 模板化**（Q4_K 单列走 XMX，但 **Q6_K / Q5_K 单列因 `min_cols=2` 不走 XMX，仍走普通 MMVQ** → 这两条是本次生成速度提升的来源）；`#31325` dmmv 代码清理；`#31062` reorder 临时内存上限收到 **32 MiB**（降低加载期峰值占用）；`#31146` 放宽 scale 到非连续视图（ggml 核心）；`#31110` 短 TOP_K 行的 work-group argmax（采样开销）。
  - **不命中**：**`#30976` reorder 布局反量化向量化** —— 详见下方性能段，它只优化 **primed prefill**，本插件每次新建模型实例走 fresh layout，**实测零收益**；`#31125` 量化 KV cache 的 DPAS flash attention（需 `q4_0` / `q8_0` KV cache，插件 `type_k` / `type_v` 默认 `auto` = f16）；`#30956` B70 专用 comm_exchange（B580 单卡无关）；`#31120` f32↔q2_0/q4_0/q5_0 的 CPY 取整修正（精度，本模型无 Q4_0 主权重）；`#30358` `set_tensor_2d` 加速 tensor-split 加载（单卡无分片）；`#30761` FLASH_ATTN_EXT 失败修复；`#31605` docker 修复、`#31076` Level Zero 的 pkg-config 查找（均为构建侧）。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**（`patches/` 下两个补丁自 0.3.49 起已作废，上游已正式修复，**后续发版不要再 apply**）。
- **打包方式为精简版（方案 A）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积 **43.3 MiB（45,447,114 B）**，0.4.5 为 42.0 MiB（44,059,015 B）。**部署目标机需预装 Intel oneAPI**。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **与 0.4.5 逐条目对拍**：包内条目数一致（**49 个条目 / 26 个 `.py` / 15 个 DLL 路径**，`llama_cpp/bin/` 与 `llama_cpp/lib/` 各一份为既有结构），`.py` **零新增零删除**，其中 **8 个文件有内容变化**（`__init__.py`、`_ggml.py`、`_internals.py`、`llama.py`、`llama_cpp.py`、`llama_multimodal.py`、`llama_speculative.py`、`mtmd_cpp.py`）；DLL 变化：`ggml-sycl.dll` 74,067,456 → **75,746,304 B（+1.60 MB）**、`mtmd.dll` +223 KB、`llama.dll` +136 KB、`llama-common.dll` +63.5 KB、`ggml-cpu.dll` +30 KB、`ggml-base.dll` +25 KB；`ggml.dll` 与 `libomp140.x86_64.dll` 字节数不变。whl 内 DLL 与本机 `site-packages` 逐字节一致（md5 校验通过）。whl md5 = `aac50548976c9dc62d0baf04d8322833`。
- **插件兼容性零改动（AST 逐函数比对）**：`Llama.__init__` **75 个参数**、`create_chat_completion` **58 个参数**、`GenericMTMDChatHandler.__init__` 6 个参数全部与 0.4.5 一致；`MTMDChatHandler` / `MTMDBaseHandler` 仅在末尾**追加** `video_no_soundtrack=None`，向后兼容。[comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) **无需任何改动**。
- **显存工作集与 0.4.3 / 0.4.5 完全一致**：`SYCL0 compute buffer size` = **513.0216 MiB**、`SYCL_Host compute buffer size` = **28.0254 MiB**，三次运行（冷 + 两次热）均 `matches expectation`，**未增长、无泄漏**。
- **构建配置**：零错误一次通过（10 分 11 秒）。宏状态 `GGML_SYCL_SUPPORT_XMX: yes`、`GGML_SYCL_GRAPH: yes`、`GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes`、`GGML_SYCL_SUPPORT_VMM: yes`、`GGML_SYCL_F16: no`（决定 `GGML_SYCL_DYNAMIC_PRECISION: F32`，与历版一致）。
- **⚠️ Level Zero 构建注意（上游 `#31076` 引入）**：0.4.6 把 L0 的查找从 `find_library` 改成 `pkg_check_modules`，但回退分支挂在 `if(PkgConfig_FOUND)` 上 —— 若机器**装了 pkg-config 却找不到 `level-zero.pc`，会静默跳过 L0 而不报警**。本机无 pkg-config，走原有 fallback，实测 `GGML_SYCL_SUPPORT_LEVEL_ZERO_API: yes`。**自建时请务必检查该行输出。**
- **新增 SYCL 调优项**：环境变量 1 个 —— **`GGML_SYCL_FA_DPAS`**（默认 `1`，量化 KV cache 的 DPAS flash attention 开关，需 KV cache 为 `q4_0` / `q8_0` 才实际生效）。其余 **29 个 env 与 0.4.5 完全一致**（含 `GGML_SYCL_ENABLE_XMX_ESIMD`、`GGML_SYCL_XMX_MAX_COLS`、`GGML_SYCL_GRAPH_EVICTION_TIMEOUT`），**`GGML_SYCL_ENABLE_GRAPH` 仍默认 `0`**（graph 录制/重放不自动生效）。
- **handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `Qwen35ChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` 七件套全部可正常导入。注意 `MTMDBaseHandler`、`MTMDAudioGenerator` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**；`LlamaChatCompletionHandlerRegistry` / `MTMDChatHandler` / `Llava15ChatHandler` 等同样位于 `llama_chat_format`，**不在顶层 `llama_cpp` 导出面**（历次核对均为此结果，非缺失）。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49 / 0.4.0 / 0.4.1 / 0.4.2 / 0.4.3 / 0.4.5）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题，**本版未做专项复测**（三次真机跑均沿用 `ctx_checkpoints=-1`）。**建议继续沿用 `ctx_checkpoints=-1`**；插件自 `1f0fc15` 起已默认 `-1` 并带响应式 `n_ctx` hint。**本 wheel 本身不涉及该问题。**
- **设备侧 checkpoint 的日志显示瑕疵（延续 0.4.5，不影响功能）**：`saved device checkpoint ... size=0.00 MiB`，而紧邻上一行 `~llama_io_write_device: allocated 'SYCL0' buffer 50.250 MiB` 证明实际已分配 50.25 MiB —— 设备路径未填 size 统计字段，属打印问题，显存核算不受影响。
- **`find_slot: non-consecutive token position` 告警为非回归**：该告警在 0.4.3 / 0.4.5 日志中同样存在，源自图像 chunk 的 batch 分段解码，属既有行为，本版未新增。

### Performance (measured, Intel Arc B580)

> 本版测试机已换回 **Intel Arc B580 Graphics**，且**驱动与 0.4.3 完全一致**（SYCL 20.1 / `1.17.39894+4` / 160 CU / `Reorder=Y`），因此本段**可以做严格的跨版本对比**，对比基线为 0.4.3 同图热跑。

**Qwen3.5-4B-Uncensored-Q4_K_M + mmproj-BF16**（`n_ctx=8192`、`n_batch=2048`、`ctx_checkpoints=-1`、`memory_cleanup=full_cleanup`）：

| 指标 | 小图 928×1152（热） | 大图 1792×2304（热） | 大图 1792×2304（冷，仅备查） |
|------|--------------------|----------------------|------------------------------|
| 视觉 token 数 | 1044 | 4032 | 4032 |
| 图像编码 `clip_encode` | 928 ms | **11158 ms** | 26948 ms |
| 图像解码 | 750 ms（1/1） | 1127 + 1427 ms | 1535 + 1438 ms |
| `prompt eval` | 1033.47 t/s | **1330.03 t/s**（3051.80 ms / 4059 tok） | 33.76 t/s（含全量 JIT） |
| 生成 | 94.43 t/s（1733 runs） | **90.66 t/s**（11449.51 ms / 1038 runs） | 89.89 t/s（1313 runs） |
| 总耗时 | 31.77 s | 38.22 s | 182.98 s |
| `load time` | 131.87 ms | 132.70 ms | 65891.55 ms |
| SYCL 计算缓冲 | 513.0216 / 28.0254 MiB | 同左 | 同左 |

**与 0.4.3 的严格同图同 token 对比**（1792×2304 / 4032 tokens，均为热跑）：

| 项 | 0.4.3 | 0.4.6 | Δ |
|----|-------|-------|---|
| `prompt eval` | 1331.59 t/s | **1330.03 t/s** | **−0.12%（持平）** |
| 生成 | 85.59 t/s | **90.66 t/s** | **+5.9%**（同 runs 口径的冷跑数据为 89.89 → **+5.0%**） |
| `clip_encode` | 11030 ms | 11158 ms | +1.2%（噪声） |
| 总耗时 | 40.58 s | 38.22 s | −5.8% |
| SYCL 计算缓冲 | 513.0216 / 28.0254 MiB | 同左 | 一致 |

> **为什么 prefill 没有提升（重要，勿误读上游数据）**：`#30976`（reorder 布局反量化向量化）在上游是 **+14.7%~15.3% pp512/pp2048 on Q4_K**，但其 commit 原文对每个量化类型都标注了前提 —— *"**primed prefill**（prefill after decode on a reorder-installed tensor）… **fresh-layout prefill, decode and PPL unchanged**"*。源码侧确认（`ggml/src/ggml-sycl/ggml-sycl.cpp:5087` `should_reorder_tensor()`）：reorder 只在 `src1->ne[1] <= 8` 的 mul_mat（即 decode 或 ≤8 列的短批）上惰性安装，注释写明 *"Used to decode/dequan in **next steps**"*；**prefill 的 `ne[1] = 2048/4032` 永远不触发 reorder**，权重保持 fresh layout。而本插件每轮工作流都新建 `Llama()` 实例（`load time` 130 ms 即重载证据），reorder 标志随 buffer 重建而清零 —— 因此**单轮图像描述这一用法永远落在 "fresh-layout prefill ... unchanged" 区间**。这是设计使然，**不是 B580 的缺陷，也不是回归**。要吃到该优化，需在**同一模型实例内**先 decode、再 prefill（多轮对话且不重建模型），本版未验证。
>
> **为什么生成快了**：Q4_K 单列走 XMX int8 DPAS，但 Q4_K_M 中的 **Q6_K / Q5_K 张量单列因 `min_cols=2` 不走 XMX，仍走普通 MMVQ** —— `#31013`（MMVQ launch 模板化）、`#31008`（per-quant concat 模板化）与 `#31325`（dmmv 清理）正好命中该路径，故生成速度稳定提升约 5%。
>
> **冷跑数据为何作废**：大图首跑 `load time` 65.9 s、`clip_encode` 26.9 s、`prompt eval` 33.76 t/s，三条链路同向劣化 1.7~12.6 倍，原因是**全新 DLL 使 Level Zero 的 program cache 全部失效、kernel 被全量重新 JIT**（0.4.3 当日的"冷跑"仅模型不在 page cache，kernel 缓存仍然命中）。该成本**一次性**，第二次运行即回到热跑量级（31.77 s / 38.22 s）。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 Graphics（160 CU / 12526 MB / `Reorder=Y`） |
| SYCL runtime / driver | 20.1 / 1.17.39894+4 |
| 构建工具链 | Visual Studio 2022 BuildTools 17.14.27 + oneAPI `icx`（`-fsycl`） |

## [0.4.5+sycl] - 2026-10-26

### Changed from JamePeng (upstream 0.4.5)

升级至 llama-cpp-python 0.4.5（基于 JamePeng `3fc39b2`；距 0.4.3 的 `ce261d1` 共 **26 个提交**）。⚠️ **上游 0.4.4 有 CHANGELOG 段但没有独立的版本提交**（`__version__` 从 0.4.3 直接跳到 0.4.5），因此本段一并覆盖上游 `[0.4.4]` 与 `[0.4.5]` 两段内容；上游 CHANGELOG 段头 `[0.4.5] LiliCorr Speculative Decoding, Soprano TTS & Multimodal Cache Optimization`。关键改动（来自 JamePeng CHANGELOG）：

- **LiliCorr 投机解码（本版主线）**：新增 LiliCorr 块解码、projected anchor 处理与 checkpoint 恢复；对齐 MTP/DFlash 的 CPU 抑制与候选概率以匹配厂商行为，同时保留既有 backend 与 lattice 路径。上游在 Nemotron-3.5-Bolt-74B-A9B-24GB + LiLiCorr 上实测解码 **132.6 → 198.0 tok/s（1.49x）**、含首 token 延迟 129.5 → 180.1 tok/s（1.39x），草稿接受率 33.4–59.1%。
- **Soprano TTS**：新增音频流行数与 flush 进度查询（可选 int64 API）；支持非流式 Soprano WAV/PCM 合成并做模型专属校验。上游用 Soprano-1.1-80M BF16 + F16 mmproj 验证 32 kHz GPU 输出、重复请求、帧数上限与错误恢复；Qwen3-TTS / Pocket TTS 在固定种子下输出逐字节不变。
- **MTMD 媒体缓存优化（多轮对话收益最大）**：无投机引擎或其他设备缓存占用槽位时改用**设备侧媒体 checkpoint**，槽位冲突时保留 host 快照并在设备导出失败后回退；媒体 ID 改为带冲突检查的负值、位置计数改用原生值；跨轮保留可复用历史与媒体 checkpoint；归一化 BOS/EOS 与 Qwen vision 边界以防重复。上游实测 Qwen3.5 第 2/3 轮首 token 延迟降约 **60%**、图像缓存命中率 **0% → 100%**（Gemma4E 第 2 轮同样命中）；首轮首 token 延迟 141.8 → 131.3 ms（−7.4%）。
- **`LlamaModel.suppress_tokens()`**：把原生词表的 suppressed token ID 复制为 Python list（本构建中定义于 `llama_cpp/_internals.py`，**非顶层导出**）。
- **采样修复**：模型级 suppressed token 与用户 logit bias 改为在候选过滤前合并，且不修改调用方的 sampling 参数；去掉用户 bias 的重复应用；reasoning budget 强制 token 时保留其既有分数，以匹配厂商行为且不覆盖 suppression 与 grammar mask。
- **0.4.4 段主要内容（本版一并生效）**：
  - **投机解码跳过无用的 final target checkpoint**：请求结束时不再导出仅 target 侧的快照，普通收尾前缀与验证回退捕获保持不变。上游 Qwen3.5-9B-MTP Q8_0 / RTX 5090 实测每请求少导出约 **50 MiB** 状态、清理耗时 27–28 ms → 约 **0.1 ms**，两项 64-token 负载端到端吞吐 **+8~12%**。
  - **MTP 验证钩子与 native rollback 对齐**：回调改传当前采样行与已接受的输入前缀；零 checkpoint 校验按 target 的原生回滚能力设上限；回滚失败后作废快照；原生后缀截断足够时不再复制已接受的 feature block。
  - **checkpoints 关闭时仍保留有效前缀复用**：仅当上一次采样输出有效时才复用完整 hybrid 前缀；跳过被禁用的 checkpoint 搜索与周期性历史准备；只加载能改进当前前缀且可安全恢复的快照。
  - **hybrid checkpoint 恢复不再因 live export size 变化而被拒**：改为校验保存载荷长度，并在恢复时借用不可变字节。
  - **缓存前缀匹配统一**：RAM / disk / trie 三路取最长非空公共前缀（含分歧历史与短于缓存键的请求）；压缩 trie 边、有界候选堆与 append 快捷路径降低插入/淘汰开销。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `27c7a76` 推进至 `74bca39`（llama.cpp **`b11870`**，2026-10-24；子模块跨 **167 个提交**）。SYCL 侧 16 项，其中可能命中本机 Q4_K 路径的：**ESIMD kernel 在 FFN 路径恢复启用（#30239，含 dmmv 与 fusion）**、**XMX 矩阵引擎多列 `mul_mat_vec_q` 重构（#29864，含融合 gate/up SWIGLU·GEGLU epilogue）**、**`get_rows` 在 reorder 权重上的修复（#30430，本机构建 `Reorder=Y` 直接命中）**、**SYCL graph 录制/重放（#28725，默认关闭）**、**反量化 fp16 与 fp32 开关合并（#30740）**、**fattn-mkl 以显式依赖替代 host wait（#30684）**、**CONV_2D 非连续输入错误结果修复（#30363，涉及视觉投影）**、**`memset` 改为有序写（#30812）**、**mmq 重复 `need_check` 启动体合并（#30739）**；其余为 Q8 快速反量化（#30775，本模型零 Q8_0 张量）、FA 在 D=2048/4096 且 query head 维度不匹配时的崩溃修复（#30286，本模型 kv len 256 不命中）、`MUL_MAT_ID` 支持 -1 索引跳过计算（#26631，MoE 路径）、IQ3 崩溃修复（#30604）、编译告警清理（#30271）。
  - **XMX 的适用范围（按合并后源码核实）**：该重构覆盖 Q2_K / Q3_K / Q4_K / Q5_K / Q6_K / Q8_0 六种类型。单列（普通自回归解码）是否走 XMX 由 `ggml_sycl_xmx_min_cols(type) == 1` 决定，实际为 **Q2_K / Q3_K / Q4_K** —— 即本模型的 Q4_K 权重在**单 token 解码时即走 XMX int8 DPAS 路径**；Q5_K / Q6_K / Q8_0 需 ≥2 列才启用。多列路径覆盖 2–80 列（面向投机解码验证每步 2–8 token 与短提示批 9–80 token），融合 gate/up GLU kernel 最多 16 列。前置条件为 `Reorder=Y`（权重已 reorder）与 BMG / LNL 架构。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**（`patches/` 下两个补丁自 0.3.49 起已作废，上游已正式修复，**后续发版不要再 apply**）。
- **打包方式为精简版（方案 A）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 **42 MiB**。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **与 0.4.3 逐条目对拍**：包内 **Python 文件集合完全一致**（26 个 `.py`、共 49 个条目，零增零减 —— 上游新增的 `suppress_tokens` 落在 `_internals.py`、Soprano 相关逻辑落在 `llama_multimodal.py` 的既有 TTS handler 内，**无新增 .py，也无新增 handler 类**）；DLL 变化：`ggml-sycl.dll` 68,933,120 → **74,067,456 B（+5.1 MB）**、`llama.dll` +107,520 B、`llama-common.dll` +86,016 B、`mtmd.dll` +64,512 B、`ggml-cpu.dll` +6,144 B、`ggml-base.dll` +1,024 B；`ggml.dll` 与 `libomp140.x86_64.dll` 字节数不变。
- **显存工作集与 0.4.3 完全一致**：同设置下 `SYCL0 compute buffer size` = **513.0216 MiB**、`SYCL_Host compute buffer size` = **28.0254 MiB**，两次运行均 `matches expectation`，**未增长、无泄漏**（设备侧媒体 checkpoint 的 50.25 MiB 走 io buffer，不抬高上下文工作集）。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49 / 0.4.0 / 0.4.1 / 0.4.2 / 0.4.3）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题，**本版未做真机复测**。上游 0.4.4 含一条 `fix(state): preserve valid prefix reuse with checkpoints disabled`，与该校验路径高度相关，**疑似即该问题的修复，但未经本机验证**；同时 `Llama.generate()` 中相关代码已大幅重写（原 0.4.3 的 `llama.py:2174-2178` 快路径已不存在）。因此**建议继续沿用 `ctx_checkpoints=-1`**（官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 自 `1f0fc15` 起已默认 `-1` 并带响应式 `n_ctx` hint）。**本 wheel 本身不涉及该问题**。
- **设备侧 checkpoint 的日志显示瑕疵（不影响功能）**：`saved device checkpoint ... size=0.00 MiB`，而紧邻上一行 `~llama_io_write_device: allocated 'SYCL0' buffer 50.250 MiB` 证明实际已分配 50.25 MiB —— 设备路径未填 size 统计字段，属打印问题，显存核算不受影响。
- **视觉 / 音频 / TTS handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `Qwen35ChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` 七件套在本构建下全部验证可正常导入。注意 `MTMDBaseHandler`、`MTMDAudioGenerator` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**。
- **SYCL 后端自检**：设备枚举正常（`Intel Arc Pro B70 Graphics`，SYCL 20.2，256 compute units，33530 MB，driver `1.15.39183+4`，`Reorder=Y`）；`GGML_SYCL_ENABLE_DNN=1`、`GGML_SYCL_FA_ONEDNN=1`、`GGML_SYCL_ENABLE_XMX_ESIMD=1`，oneDNN flash-attention 路径正常开启，无 `oneDNN has no optimized matmul` 回退告警。
- **新增 SYCL 调优项**：环境变量 **3 个** —— `GGML_SYCL_ENABLE_XMX_ESIMD`（默认 `1`）、`GGML_SYCL_XMX_MAX_COLS`（默认 `80`，XMX `mul_mat_vec_q` 处理的最大列数，更宽的批次走其他 kernel）、`GGML_SYCL_GRAPH_EVICTION_TIMEOUT`（默认 `10` 秒，缓存 SYCL graph 的空闲淘汰阈值，按该值的一半周期性扫描）。另有 **4 个编译期宏**（`GGML_SYCL_XMX_GLU_MAX_COLS`=16、`GGML_SYCL_XMX_MAX_COLS_DEFAULT`=80、`GGML_SYCL_MMVQ_HAS_XMX`、`GGML_SYCL_GRAPH_DNNL_SUPPORTED`）**不能用环境变量设置** —— 其中 `GGML_SYCL_XMX_GLU_MAX_COLS` 会出现在启动日志（`GGML_SYCL_XMX_GLU_MAX_COLS: 16`）里，但那是宏值打印而非 env 读取。**`GGML_SYCL_ENABLE_GRAPH` 默认 `0`** —— graph 录制/重放不会自动生效，需显式设为 `1`；该开关在 0.4.3 已存在（cmake 默认 ON 编入），但 0.4.3 无实现，本版才真正实装。
- **构建配置说明**：启动日志显示 `GGML_SYCL_DYNAMIC_PRECISION: F32` —— 因本构建**未定义 `GGML_SYCL_F16`**（上游 CMake 默认 OFF，与历版构建一致），源码走 F32 分支，XMX dequant-GEMM 路径不启用、library GEMM 保持 f32。此为本仓库一贯配置，非本版变更。
- **构建记录（与上游代码无关，备查）**：本版 `mmvq.cpp` 单文件编译产物达 13.8 MB，`ggml-sycl.dll` 的 `-fsycl` 链接明显变重；本机构建连续两次在同一步链接处死锁（进程 CPU 零增长、构建目录停止更新），改在编辑器沙箱外重跑即通过。

### Performance (measured, Arc Pro B70 32GB)

> ⚠️ **测试硬件说明**：本次测试机**临时更换为 Intel Arc Pro B70 32GB**（原 B580 暂时不在机内），且只做了两张图的跑通验证。按约定，下表**只列本版绝对数字，不与任何历史版本做 Δ 对比** —— B580 与 B70 在算力（160 → 256 CU）与显存带宽上的差距过大，跨硬件横比没有意义。

**Qwen3.5-4B 视觉模型：**

| 指标 | 小图 1088×1440（热跑） | 大图 1792×2304（冷跑） |
|------|------------------------|------------------------|
| 视觉 token 数 | 1530 | 4032 |
| 图像编码耗时 | **1120 ms**（clip_encode） | 21670 ms（clip_encode） |
| 图像解码耗时 | **515 ms**（batch 1/1） | 3101 ms（batch 1/2）+ 2403 ms（batch 2/2） |
| prompt eval | **1756.58 t/s**（886.38 ms / 1557 tokens） | 34.07 t/s（119133.96 ms / 4059 tokens） |
| 生成速度 | **117.45 t/s**（eval 9859.19 ms / 1158 runs） | 111.58 t/s（eval 10871.25 ms / 1213 runs） |
| 总耗时 | 19.00 s | 165.56 s |
| load time | 99.41 ms（热） | 62993.54 ms（冷） |
| Hybrid checkpoint | host 1×50.25 MiB（pos 64）+ device（pos 72 / 1230） | host 1×50.25 MiB（pos 91）+ device（pos 99 / 1312） |
| SYCL 计算缓冲 | SYCL0 513.0216 MiB / SYCL_Host 28.0254 MiB | 同左 |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`，`n_batch=2048`（大图按 `2048 + 1984` 两批喂入）。
>
> **大图为冷跑**（`load time` 62993.54 ms）：其 prompt eval 34.07 t/s 含 SYCL kernel 首次 JIT 编译与 oneDNN primitive 创建的一次性成本（同图第二次运行会回到热跑量级），**不可与本版小图热跑横比**。小图 `load time` 99.41 ms 为热跑稳定态。
>
> 需要跨版本性能结论时，请在 B580 上复测后单独记录，**不要引用本表做版本间比较**。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc Pro B70 32GB（临时替代 B580；B580 本版未复测） |
| SYCL runtime / driver | 20.2 / 1.15.39183+4 |

## [0.4.3+sycl] - 2026-10-17

### Changed from JamePeng (upstream 0.4.3)

升级至 llama-cpp-python 0.4.3（基于 JamePeng `ce261d1`；距 0.4.2 的 `528cf24` 共 **26 个提交**；上游 CHANGELOG 段头 `[0.4.3] Multimodal Embeddings, MTP Image Speculation & Extended Batch / Audio Stream APIs`）。关键改动（来自 JamePeng CHANGELOG）：

- **多模态嵌入（本版主线）**：新增 `MTMDEmbeddingHandler` 与 `LlamaEmbedding.embed_multimodal()`，**绕开 chat 模板**直接对文本 / 图像 / 音频做 pooled embedding；支持 marker 式 prompt 与有序 text/media 分段，兼容的媒体块自动 batch 并返回带 decoder 位置的 features；要求一次请求的全部输入装进**单个 decoder microbatch**。
- **MTP 图像投机解码**：MTMD 图像对话可走 MTP 投机解码 —— 媒体子批次连同 positions 与 shift 后的 target hidden states 一起前传，target / draft 状态一起重建，prefill 失败可恢复；上游用 Qwen3.5-9B-MTP + mmproj 验证并附解码基准。
- **投机解码相关修复**：**支持带 hidden states 与媒体位置的 MTP embedding 输入**；部分 device checkpoint 恢复后清理 attention KV；回滚时重放 pinned 媒体前缀；DFlash / DFlash2 最小长度检查提前到每次调用截断之前。
- **`LlamaBatchExt` 新增 + context 资源管理加固**：支持文本 / embedding / 配对 MTP 输入与显式 batch range，经 `llama_process` 编解码；同步 graph 预留并校验维度；保留已挂载 LoRA adapter、拦截已关闭 context 的操作；错误上报前完成资源清理、防双重释放。
- **batch 扩展支持独立 hidden states**：`LlamaBatchExt` 新增 `state` / `states` 参数与 `llama_batch_ext_set_embd_state`。
- **嵌入相关修正**：`Llama.embed()` 改用 `n_embd_out` 读取而非 hidden 维度（修复 EmbeddingGemma 2 的 768 维投影输出被截断）；非因果嵌入 batch 限制到 `n_ubatch`（避免 native 断言并保住全上下文注意力）；归一化抽为共享工具（保持既有模式、bool 兼容与零向量语义）。
- **多模态嵌入的注意力 / 位置契约修复**：保留模型注意力模式与标量文本位置，拒绝不支持的 chunk-local 注意力组合，防止 Lp 归一化过程中 float32 溢出，并补 Qwen3-VL 嵌入回归测试。
- **API 绑定同步**：`Sync llama.cpp llama/mtmd/ggml API Binding 20261016`（上游标题中的 Audio Stream APIs 落在该项）。
- **构建**：wheel 构建复用 native 库，上游 CI 由 3–4 小时降至 1.5–2 小时（仅影响其上 CI，不影响本机构建方式）。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `cb7934c` 推进至 `27c7a76`（llama.cpp **`b11703`**，2026-10-16；子模块跨 **330 个提交**）。SYCL 侧 16 项，其中与 B580 / Q4_K 路径相关的收益：**Q4_K/Q5_K 权重反量化 wide stores（#29696）**、**Q5_K reorder-layout MMVQ 与融合 GLU（#29375）**、**delta-net alpha gate 融合（#29687）**、**mul_mat / split buffer / host pool 内存错误修复（#29889）**、**模型加载经 pinned ring buffer 批量上传（#29608）**、DMMV 行尾越界防护（#29338）；其余为 MXFP4 MoE 算术解码与权重重排（#29809）、IQ3 代码重排（#29107）、IQ3_S 多列 MMVQ（#29500）、reordered Q8_0 MoE（#29337）、分组 MoE XMX GEMM（#29245）、GLM MLA prefill 走 MKL FA（#29171）、混合 GPU FA 修复（#29071）、FWHT 优化（#29605）、`fattn_kv_buffers` 清理（#27689）、op 头文件重复宏清理（#29507）。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**（`patches/` 下两个补丁自 0.3.49 起已作废，上游已正式修复，**后续发版不要再 apply**）。
- **打包方式为精简版（方案 A）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 **39 MiB**。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **与 0.4.2 逐条目对拍**：包内 **Python 文件集合完全一致**（上游新增的 `MTMDEmbeddingHandler` 落在 `llama_multimodal.py`、`LlamaBatchExt` 落在 `_internals.py`，**无新增 .py 文件**）；DLL 变化为 `ggml-sycl.dll` 64,837,120 → **68,933,120 B**（+4.1 MB）、`llama.dll` +309,760 B、`llama-common.dll` +216,064 B、`mtmd.dll` +116,224 B。
- **显存工作集略有增大**：同设置下 `SYCL0 compute buffer` 由 495.00 MiB 增至 **513.02 MiB**、`SYCL_Host` 由 18.02 MiB 增至 **28.03 MiB**（新增 kernel 的 workspace），`~llama_context` 两次仍 `matches expectation`，**非泄漏**；8192 上下文下建议多留约 18 MiB 显存。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49 / 0.4.0 / 0.4.1 / 0.4.2）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题在 0.4.3 中**依然适用**（已核实该 fast-path 仍在 `llama.py:2174-2178`）。规避方式不变：`ctx_checkpoints` 用默认 `-1`。**✅ 官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 已修复**（`1f0fc15` 起默认 `-1` + 响应式 `n_ctx` hint），使用该插件无需手动处理。**本 wheel 本身无此 bug**。
- **视觉 / 音频 / TTS handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `Qwen35ChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` 七件套在本构建下全部验证可正常导入。注意 `MTMDBaseHandler`、`MTMDAudioGenerator` 与新增的 `MTMDEmbeddingHandler` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**。
- **SYCL 后端自检**：设备枚举正常（`Intel Arc B580 Graphics`，SYCL 20.1，160 compute units，12526 MB，Reorder 可用）；`GGML_SYCL_ENABLE_DNN=1`、`GGML_SYCL_FA_ONEDNN=1`，oneDNN flash-attention 路径正常开启，运行时探测未回退（无 `oneDNN has no optimized matmul` 告警）。
- **新增 3 个 SYCL 环境变量（均默认开启，纯调优）**：`GGML_SYCL_UPLOAD_STAGING_SLOTS`（默认 `4`）、`GGML_SYCL_XMX_GATHER_SHAPES`（默认 `0xff`）、`GGML_SYCL_XMX_GATHER_TYPES`（默认 `-1`，全开）。
- **构建配置说明**：启动日志显示 `GGML_SYCL_DYNAMIC_PRECISION: F32` —— 因本构建**未定义 `GGML_SYCL_F16`**（上游 CMake 默认 OFF，与历版构建一致），源码走 F32 分支，XMX dequant-GEMM 路径不启用、library GEMM 保持 f32。此为本仓库一贯配置，非本版变更。

### Performance (measured, B580)

**Qwen3.5-4B 视觉模型 + 图像（0.4.3，热跑稳定态）：**

| 指标 | 小图 1088×1440 | 大图 1792×2304 |
|------|----------------|----------------|
| 视觉 token 数 | 1530 | 4032 |
| 图像编码耗时 | 1779 ms（clip_encode） | 11030 ms（clip_encode） |
| 图像解码耗时 | 760 ms（batch 1/1） | 1129 ms（batch 1/2）+ 1439 ms（batch 2/2） |
| prompt eval | **1212.81 t/s**（1284.62 ms / 1558 tokens） | **1331.59 t/s**（3048.99 ms / 4060 tokens） |
| 生成速度 | **88.75 t/s**（eval 13295.33 ms / 1180 runs） | **85.59 t/s**（eval 17010.77 ms / 1456 runs） |
| 总耗时 | 24.51 s | 40.58 s |
| Hybrid checkpoint | 2 次 host checkpoint（各 50.25 MiB），pos 73 / 1253 | 2 次 host checkpoint（各 50.25 MiB），pos 100 / 1556 |
| SYCL 计算缓冲 | SYCL0 513.02 MiB / SYCL_Host 28.03 MiB | 同左 |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`，`n_batch=2048`（大图按 `2048 + 1984` 两批喂入），均为热跑稳定态（`load time` ≈ 125 ms）。
>
> **与 0.4.1 同图对照**（同一组图、同一批切分）：小图生成 90.94 → **88.75 t/s**（−2.4%）、大图 86.64 → **85.59 t/s**（−1.2%）；小图 prompt eval 1266.65 → **1212.81 t/s**（−4.3%）、大图 1404.81 → **1331.59 t/s**（−5.2%）；图像编码 1639 → 1779 ms、10086 → 11030 ms（+8.5% / +9.4%）。两组数据相隔约 20 天、非同一会话，**未做同会话 A/B**，该幅度按跨会话波动记录（同会话内两张不同大图的单位 token 图像编码成本为 2.730 / 2.736 ms/token，测量本身稳定）。
>
> 与 0.4.2 的关系：0.4.2 当时使用的是另外两张图，**不可逐项横比**；按单位 token 图像编码成本（0.4.2 为 2.754 ms/token）两版基本一致。
>
> 读数说明：大图 prompt eval 的 t/s 高于小图，主要来自**批处理加成**（大图 4032 个视觉 token 按 `2048 + 1984` 两批喂入，小图 1530 为单批），不宜与小图直接横比。
>
> 冷启动提示：模型刚加载后的**首次**运行含一次性开销（SYCL kernel JIT 编译 + oneDNN primitive 创建），实测首次 prompt eval 427.40 t/s、生成 83.41 t/s、`clip_encode` 15907 ms（同图第二次运行降至 11030 ms），第二次运行即回到上表水平——属正常现象，不是性能回退。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

## [0.4.2+sycl] - 2026-10-04

### Changed from JamePeng (upstream 0.4.2)

升级至 llama-cpp-python 0.4.2（基于 JamePeng `528cf24`；距 0.4.1 的 `6332d8d` 共 **23 个提交**；上游 CHANGELOG 段头 `[0.4.2] RPC Device Selection and Extended Batch / Runtime Bindings`）。关键改动（来自 JamePeng CHANGELOG）：

- **RPC 远程设备选择（本版主线）**：`Llama` 支持显式选择远端与本地设备；原生注册前先探测 RPC 端点并校验协议与设备数，进程级复用注册以避免重复分配厂商自有后端资源；校验设备顺序与张量切分、拒绝不支持的 row splitting，并在 native 模型清理完成前保留 device 指针数组。RPC 测试覆盖端点校验、注册复用、设备隔离、握手检查与资源生命周期。
- **server 侧暴露本地设备选择**：新增 `rpc_local_devices` 模型设置并透传给 `Llama`；传空列表即可让服务端把模型层只放在选定的 RPC 设备上。
- **扩展 batch API 与状态返回类型修正**：新增 `llama_batch_ext`、`llama_embd`、`llama_process_type`、`llama_process` 绑定（支持 token 与 embedding 输入）；session save/load 返回类型修正为 `bool`、sequence state size 修正为 `size_t`；补充 token / embedding 解码等价性与 batch 上限的回归测试。
- **新增多张量 buffer 分配 API 绑定**：为 `ggml_backend_buft_alloc_buffer_n` 与 `ggml_backend_buft_get_alloc_size_n` 增加 ctypes 绑定。
- **MTMD 后解码回调对齐 embedding batch API**：新增 `mtmd_helper_embd_batch` 结构体并把它的指针传给 `mtmd_helper_post_decode_callback`（取代此前按值传 `llama_batch`）。
- **量化 / 训练参数 ABI 对齐**：`llama_model_quantize_params` 补 `max_buf_size`、`llama_opt_params` 补 `optimizer_type`；`llama_opt_init` 改为按值接收 `llama_opt_params`；optimizer 回调返回类型修正为按值返回 `ggml_opt_optimizer_params`。
- **构建配置清理**：所有 CUDA / Metal wheel 构建启用 RPC；用 `CMAKE_BUILD_PARALLEL_LEVEL` 限制构建并行度；移除无用 CMake 选项与多余的 Metal 交叉编译标志；修正 Metal 产物名。另有 "Reuse native libraries during the Python wheel build process" 以缩短编译时间。
- **文档**：README 改为指向 `docs/wiki` 作为维护中的文档源；新增 RPC 设置与多模态卸载指南（含 Qwen3.5 图像示例），并说明 **MTMD projector 独立于 RPC 模型设备列表选择自己的后端**。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `d834d44` 推进至 `cb7934c`（llama.cpp `b11372`，2026-10-03；子模块跨 **178 个提交**）。SYCL 侧值得注意的收益：**Q8_0 DMMV ESIMD + MMVQ wide load（#29186）**、**D=512 FA vec kernel 启用大寄存器文件（#29062）**、**运行时探测 oneDNN 能力、无优化实现时整体退回 SYCL kernel，避免误用慢速 reference matmul / fattn（#28985）**、**FWHT 宽块 kernel（#29243）**、**tensor allreduce 改用 pinned host buffer 减少同步（#29604）**、buffer type 接口新增 `alloc_buffer_n`（#23671）。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**（`patches/` 下两个补丁自 0.3.49 起已作废，上游已正式修复，**后续发版不要再 apply**）。
- **打包方式为精简版（方案 A）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 37 MiB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **与 0.4.1 逐条目对拍**：包内**唯一新增文件为 `llama_cpp/_rpc.py`**（对应上游 RPC 特性），无条目缺失；`ggml-sycl.dll` 由 67,144,192 B 变为 64,837,120 B，其余 DLL 小幅增大（上游 binding 与 native 库更新）。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49 / 0.4.0 / 0.4.1）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题在 0.4.2 中**依然适用**（该 fast-path 分支仍在）。规避方式不变：`ctx_checkpoints` 用默认 `-1`。**✅ 官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 已修复**（`1f0fc15` 起默认 `-1` + 响应式 `n_ctx` hint），使用该插件无需手动处理。**本 wheel 本身无此 bug**。
- **视觉 / 音频 / TTS handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `Qwen35ChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` 七件套在本构建下全部验证可正常导入。注意 `MTMDBaseHandler` 与 `MTMDAudioGenerator` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**。
- **SYCL 后端自检**：设备枚举正常（`Intel Arc B580 Graphics`，SYCL 20.1，160 compute units，12526 MB，Reorder 可用）；`GGML_SYCL_ENABLE_DNN=1`、`GGML_SYCL_FA_ONEDNN=1`，oneDNN flash-attention 路径正常开启，运行时探测未回退（无 `oneDNN has no optimized matmul` 告警）。

### Performance (measured, B580)

**Qwen3.5-4B 视觉模型 + 图像（0.4.2，热跑稳定态）：**

| 指标 | 小图 864×1248 | 大图 1696×2464 |
|------|----------------|----------------|
| 视觉 token 数 | 1053 | 4081 |
| 图像编码耗时 | 913 ms（clip_encode） | 11241 ms（clip_encode） |
| 图像解码耗时 | 787 ms（batch 1/1） | 1140 ms（batch 1/2）+ 1465 ms（batch 2/2） |
| prompt eval | **1022.37 t/s**（1057.35 ms / 1081 tokens） | **1307.20 t/s**（3143.37 ms / 4109 tokens） |
| 生成速度 | **88.27 t/s**（eval 16425.96 ms / 1450 runs） | **84.28 t/s**（eval 17655.87 ms / 1488 runs） |
| 总耗时 | 26.69 s | 42.02 s |
| Hybrid checkpoint | 2 次 host checkpoint（各 50.25 MiB），pos 67 / 1517 | 2 次 host checkpoint（各 50.25 MiB），pos 105 / 1593 |
| SYCL 计算缓冲 | SYCL0 495.00 MiB / SYCL_Host 18.02 MiB | 同左 |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`，`n_batch=2048`，均为热跑稳定态（`load time` ≈ 125 ms）。
>
> **与 0.4.1 同图对照**（同一组图、同一会话内连续运行）：图像编码 913 ms（**完全一致**）、大图图像编码 11211 → 11241 ms、小图 prompt eval 1055.11 → 1022.37 t/s、大图 prompt eval 1316.58 → 1307.20 t/s、小图生成 88.22 → 88.27 t/s、大图生成 83.79 → 84.28 t/s —— **逐项吻合，无性能回退**。
>
> 读数说明：大图 prompt eval 的 t/s 高于小图，主要来自**批处理加成**（大图 4081 个视觉 token 按 `2048 + 2033` 两批喂入，小图 1053 为单批），不宜与小图直接横比。
>
> 冷启动提示：模型刚加载后的**首次**运行含一次性开销（SYCL kernel JIT 编译 + oneDNN primitive 创建），实测首次 prompt eval 426.23 t/s、生成 83.06 t/s、`clip_encode` 约 15969 ms（同图第二次运行降至 11241 ms），第二次运行即回到上表水平——属正常现象，不是性能回退。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.4.1+sycl] - 2026-09-27

### Changed from JamePeng (upstream 0.4.1)

升级至 llama-cpp-python 0.4.1（基于 JamePeng release commit `6332d8d`，tag `v0.4.1-cu128-win-20260926`；距 0.4.0 共 15 个提交）。关键改动（来自 JamePeng CHANGELOG）：

- **MTMD 聊天模板媒体兼容性（本版主线）**：通用 MTMD handler 识别 **Muse Glimmer** 的 `<|patch|>` 图像标记；`Qwen3VLChatHandler` 渲染时注入 image / video URL 供 MTMD 处理；**`Qwen35ChatHandler` 启用视频输入**（接受字符串或 `{"url": ...}`）；为受支持的媒体输入格式补充回归测试。
- **模型聊天模板延后到首次请求再解析**：不再把预编译的 fallback 当成显式模板，而是保留"未解析"状态到首次请求；解析后的模板在提取媒体标签前重新编译，使渲染、占位符规范化与额外模板参数使用同一个模板。
- **解码位置结构体对齐 native ABI**：补回缺失的 `uint32 z` 字段，恢复 16 字节布局；更新类型注解与结构体文档；测试字段偏移、native 结构体返回与数组写入。（视觉推理相关修复）
- **媒体评估失败给出可操作指引**：错误信息包含 native 错误码、起始位置、媒体 token 数、上下文大小与 batch 大小；视频请求建议降低帧采样与图像 token 上限，或增大上下文；说明视频选项应设在显式构造的 chat handler 上。
- **注册标准 Jinja 模板 helper**：暴露 `raise_exception`（不支持的输入返回模板预期的错误信息，而非 undefined-function 报错）与 `strftime_now`（供使用日期格式化的模型模板）。
- **扩展 ggml 后端 API bindings**：绑定 `ggml-backend.h` 中 device / buffer / tensor / graph / event / scheduler API；修正 device initializer 与 buffer base pointer 签名。
- **文档对齐**：README 与 wiki 按内置 llama.cpp 实现校正（CUDA PDL 说明为运行时开关、以 `GGML_CUDA_CUBLAS_COMPUTE_TYPE` 取代过时的 cuBLAS 变量、移除已退役的 HIP rocWMMA 选项、**更正当前 SYCL Level Zero 与 oneDNN 变量名**），并明确 `n_gpu_layers=0` 只关闭模型层卸载、不保证所有算子绕开可用 GPU 后端。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `60081bb` 推进至 `d834d44`（llama.cpp `b11195`，2026-09-26；子模块跨 **149 个提交**）。SYCL 侧值得注意的收益：**支持 sparse Flash Attention（#28796）**、扩展 MMVQ GLU 融合并新增 `rms_norm+scale` 与 `ssm_conv+silu` 融合（#28931）、MKL-FA softmax 合并加载（#28918）、pinned memory 使用正确 device context（#28895）、gemma4-26b-a4b FA shape 调优（#28450）、新增 `get_rows_back` 算子（#25266）、TOP_K 改用 radix select（支持 k>32）、gated DSV4_HC_PRE 与可选 HC_POST 组合矩阵（#29132）。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**。本地 `patches/` 下的两个补丁**持续作废**（已再次核实：0.4.1 子模块 `d834d44` 中 `fattn-onednn.cpp` 相对 0.4.0 未变，`wait_and_throw()` 仍只保留 `device_count > 1` 多卡分支，上游 #25880 正式修复已内置）。**后续发版不要再 apply 这两个 patch。**
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 37 MiB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49 / 0.4.0）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题在 0.4.1 中**依然适用**——已核实 `llama.py:2138-2144` 中该 fast-path 分支（`self._hybrid_cache_mgr.max_checkpoints <= 0` 时打印 "Bypassing rollback/truncation"）在 0.4.1 中仍然存在。规避方式不变：`ctx_checkpoints` 用默认 `-1`（启用 checkpoint 缓存，避开该分支）。**✅ 官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 已修复**（`1f0fc15` 起默认 `-1` + 响应式 `n_ctx` hint），使用该插件无需手动处理。**本 wheel 本身无此 bug**（纯 `llama_cpp.Llama` 同模型同大图在 `n_ctx=8192` 下已双验证正常）。
- **视觉 / 音频 / TTS handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / **`Qwen35ChatHandler`** / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` **七件套**在本构建下全部验证可正常导入（SYCL 运行时 DLL 加载成功）。注意：`MTMDBaseHandler` 与 `MTMDAudioGenerator` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**，需从前者导入。
- **SYCL 后端自检**：设备枚举正常（`Intel Arc B580 Graphics`，`level_zero:gpu:0`，SYCL 20.1，160 compute units，12526 MB，driver `1.15.39183+4`，Reorder 可用）；`GGML_SYCL_ENABLE_DNN=1`、`GGML_SYCL_FA_ONEDNN=1`、`GGML_SYCL_ENABLE_MKL_FA=1`、`GGML_SYCL_ENABLE_FLASH_ATTN=1`，oneDNN flash-attention 路径正常开启。
- **新增可调环境变量（SPARSE FA 三件套，默认全关，本构建未启用/未推荐）**：`GGML_SYCL_SPARSE_FA`（默认 `0`）、`GGML_SYCL_SPARSE_FA_DEBUG`（默认 `0`）、`GGML_SYCL_SPARSE_FA_MARGIN`（默认 `256`）。作用范围很窄：仅在**单 token decode**、且模型侧提供了 `n_kv_max` 提示（DSA / QSA / MSA 等稀疏注意力架构）、且压缩比 ≥ 2:1 时，才把 K/V gather 成紧凑缓冲后复用 dense FA kernel；普通 dense 模型（含 Qwen3.x 系列）不受影响。⚠️ 超出 `n_kv_max + margin` 容量的位置会被**静默丢弃**（结果错误而非报错），仅 `..._DEBUG=1` 会打印 `OVERFLOW`；且 `..._DEBUG=1` 每次调用会引入一次 device→host 同步，**仅用于诊断，勿长期开启**。

### Performance (measured, B580)

**Qwen3.5-4B 视觉模型 + 图像（0.4.1，热跑稳定态）：**

| 指标 | 小图 1088×1440 | 大图 1792×2304 |
|------|----------------|----------------|
| 视觉 token 数 | 1530 | 4032 |
| 图像编码耗时 | 1639 ms（clip_encode） | 10086 ms（clip_encode） |
| 图像解码耗时 | 721 ms（batch 1/1） | 1063 ms（batch 1/2）+ 1358 ms（batch 2/2） |
| prompt eval | **1266.65 t/s**（1230.02 ms / 1558 tokens） | **1404.81 t/s**（2890.07 ms / 4060 tokens） |
| 生成速度 | **90.94 t/s**（eval 15900.85 ms / 1446 runs） | **86.64 t/s**（eval 17579.23 ms / 1523 runs） |
| 总耗时 | 34.53 s | 40.43 s |
| Hybrid checkpoint | 2 次 host checkpoint（各 50.25 MiB），pos 73 / 1519 | 2 次 host checkpoint（各 50.25 MiB），pos 100 / 1623 |
| SYCL 计算缓冲 | SYCL0 495.00 MiB / SYCL_Host 18.02 MiB | 同左 |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`。与 0.4.0 同类实测（同为第二次运行的热跑）相比：小图生成 86.27 → **90.94 t/s**（+5.4%）、prompt eval 1194.33 → **1266.65 t/s**（+6.1%）；图像编码 1771 → 1639 ms（−7.5%）、图像解码 759 → 721 ms（−5.0%）。**无性能回退，且有小幅提升**；视觉推理正常、无首 decode 崩溃，多轮 checkpoint 保存 / 清理正常。
>
> 读数说明：大图 prompt eval 的 t/s 高于小图，**主要来自批处理加成**（大图 4032 个视觉 token 按 `2048 + 1984` 两批喂入，小图 1530 为单批），不宜与小图直接横向比较。0.4.0 的大图记录为**冷跑**（load 63.2 s），与本表热跑口径不同，**不可跨版本横比**；本表大图所用图片（1792×2304）也与 0.4.0 大图（2336×1760）不同。
>
> 冷启动提示：模型刚加载后的**首次**运行含一次性开销（SYCL kernel JIT 编译），实测首次 prompt eval 约 25.75 t/s、生成约 45.52 t/s、`clip_encode` 约 16235 ms（同一张图热跑为 1639 ms），第二次运行即回到上表水平。这是首次运行的正常现象，不是性能回退。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.4.0+sycl] - 2026-09-19

> 本版为**主版本号跃迁**（0.3.x → 0.4.0）。上游以 `0.4.0-Milestone` 发布，CHANGELOG 段头为 `[0.4.0-Milestone] MTMD Text-to-Speech, Grammar Improvements, and Runtime State Reliability`；`llama_cpp.__version__` 为 `0.4.0`。

### Changed from JamePeng (upstream 0.4.0)

升级至 llama-cpp-python 0.4.0（基于 JamePeng release commit `5c83af7`，tag `v0.4.0-cu128-win-20260919`；距 0.3.49 共 61 个提交）。关键改动（来自 JamePeng CHANGELOG）：

- **MTMD 文本转语音（TTS）**：新增 `MTMDAudioGenerator`，并抽象出 `MTMDBaseHandler` 基类。支持 **Qwen3-TTS** 与 **Pocket TTS**；生成为自带 WAV 与 float32 PCM 结果；支持说话人参考音频、模型特定语言与采样选项；mmproj Flash Attention 配置独立于语言模型；生成音频做校验，失败或取消时释放资源；新增 CLI TTS 示例、Streamlit playground 与使用指南。
- **Grammar：自定义 root 与 lazy trigger**：`LlamaGrammar.from_string()` / `from_file()` 可指定自定义起始规则；grammar 定义上保留不可变 regex 与 token-ID trigger 配置；lazy 配置转发到 native sampling；grammar 输入做校验，关闭后拒绝 sampler 操作；native grammar state 由每个 sampling context 独占持有。
- **Grammar：JSON Schema 转换修复**：保留调用方 schema 所有权，正确解析引用与转义 JSON Pointer；改进空 schema、字符串/数组约束、整数边界、regex 转义、additional-property 名称排除；无效 count 与空 union/enum 在生成 GBNF 前即拒绝；空 `json_object` schema 规范化为显式 object schema；缺失/null/空 tool 参数视为"无声明属性的 object"。
- **Grammar 转换性能**（上游基准中位数）：20 个可选属性 0.297 → 0.146 ms（2.0x）；100 个 4.889 → 0.646 ms（**7.6x**）；200 个 21.689 → 1.339 ms（**16.2x**）；Unicode 属性 1.8x；重复 regex 模式 2.1x。
- **运行状态可靠性（`LlamaState`）**：随 native state 一并保存 committed token 数据、score 数组与 last logits；恢复前校验快照结构与 model/context 兼容性；不再依赖借用的 native logits 缓冲；快照无有效 last output 时拒绝立即采样；RAM/trie cache 计入 owned 数组。
- **Hybrid checkpoint 生命周期对齐 native 状态变更**：cache 通过 weakref 绑定所属 context；native 内存/状态变更后失效相关 checkpoint；host/device 两种模式下恢复前均拒绝陈旧 checkpoint；partial-state restore 与 attention suffix removal 作为一次操作；恢复后裁剪未来 checkpoint，native 恢复或后缀移除失败时失效相关历史；释放 native context 前先关闭已注册 cache。
- **运行期 prompt 复用与状态清理**：扩展 prompt 且与整个存活 context 全匹配时只评估新增后缀（不再重复评估已缓存 token）；复用 memory-only hybrid checkpoint 时要求 decode 后缀；仅在 native rollback 成功后才更新 Python token 游标；fatal decode / generation 错误后重置不确定状态；reset 或取消后不保存空 hybrid checkpoint。
- **context 线程池管理与安全取消**：可附加/分离外部持有的 generation 与 batch 线程池；`Llama.abort()` 接通 native abort callback；区分 native decode abort 与致命错误并重置部分处理状态；取消的 completion / chat 响应返回 `finish_reason="abort"`；生成循环内 `KeyboardInterrupt` 作为取消处理；被中止的请求不再写入 prompt cache。
- **投机解码与多模态修复**：DFlash 目标层特征直接经融合注入路径传递；遵循 sidecar causal-attention 元数据、校验 DSpark confidence-head 要求；draft 长度夹到训练块容量、device 恢复时重放特征；跳过重复位置的图像 embedding 批次；拒绝与目标验证不一致的高位 draft；拒绝来自其它引擎或过期捕获的 MTP / DFlash checkpoint。MTMD 侧：完成的 prefill 交给生成时不再把 media ledger ID 当文本解码；部分文本或媒体 prefill 失败后重置不确定状态；预处理/提交/分词/日志失败后释放媒体资源；绑定 `mtmd_input_part` 与 `mtmd_tokenize_from_parts`。
- **embedding 重构**：`LlamaEmbedding.embed()` 委托给 `Llama.embed()`，同时保留子类默认值；embedding 执行开始与最终清理时重置 generation 状态；拒绝不成功的 decode 结果并在 native 内存被清理前复制输出。
- **兼容性边界（重要）**：`LlamaState` **不是**可移植的序列化格式，也不是精确的随机续跑；带投机引擎加载 target state 需要一次全新的整 prompt 请求（`reset=True`），target-only 快照无法恢复 draft 状态；MTMD chat prefill 支持 `NGRAM_MAP_K` 与 `NGRAM_MAP_K4V`，但**仍拒绝 MTP 与 DFlash 系列引擎**；hybrid cache 通知只覆盖所属 context 上的包装操作，不覆盖任意裸 C 调用、SWA 自动驱逐或跨 context 共享 KV 变更。
- **llama.cpp 同步**：`vendor/llama.cpp` 由 `9723942` 推进至 `60081bb`（llama.cpp `b11046`，2026-09-19；子模块跨 **335 个提交**）。SYCL 侧值得注意的收益：TOP_K 改用 radix select（支持 k>32）、`rms_norm+mul+add` 与 `add+add` 残差链融合、`ssm_conv` 融合 SiLU epilogue、Q4_K 多列 MMVQ 去冗余、oneDNN scratchpad 修复 pool free 顺序、B70 >19.3 GB 分配修复、Level Zero 直分配路径与 `GGML_SYCL_MEMTRACE` 显存归因、L2_NORM 批处理 kernel。

### Changed (this build)

- **零本地补丁**：本构建**未应用任何本地 patch**。核实结论：本地 `patches/25741-fattn-onednn-sync.patch` 与 `patches/25880-fattn-onednn-scale-uaf.patch` **均已作废**——上游已把 PR #25880 的正式修复（SDPA scale 改为 device scalar 缓冲 + kernel 写入，不再从栈局部做 async memcpy）合入 ggml-org；0.3.49 的 `9723942` 与 0.4.0 的 `60081bb` 中 `fattn-onednn.cpp` 的 `wait_and_throw()` 都只保留 `device_count > 1` 多卡分支，源码注释明确说明"此前归咎于缺失 sync 的乱码实为 scale use-after-return"。**后续发版不要再 apply 这两个 patch。**
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 36 MiB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **⚠️ 已知集成注意（延续 0.3.48 / 0.3.49）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题在 0.4.0 中**依然适用**——已核实 `llama.py` 中该 fast-path 分支（`self._hybrid_cache_mgr.max_checkpoints <= 0` 时打印 "Bypassing rollback/truncation"）在 0.4.0 中仍然存在。规避方式不变：`ctx_checkpoints` 用默认 `-1`（启用 checkpoint 缓存，避开该分支）。**✅ 官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 已修复**（`1f0fc15` 起默认 `-1` + 响应式 `n_ctx` hint），使用该插件无需手动处理。**本 wheel 本身无此 bug**（纯 `llama_cpp.Llama` 同模型同大图在 `n_ctx=8192` 下已双验证正常）。
- **视觉 / 音频 / TTS handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` / `MTMDBaseHandler` / `MTMDAudioGenerator` **六件套**在本构建下全部验证可正常导入（SYCL 运行时 DLL 加载成功）。注意：`MTMDBaseHandler` 与 `MTMDAudioGenerator` 仅在 `llama_cpp.llama_multimodal` 中导出，**`llama_chat_format` 未做重导出**，需从前者导入。
- **SYCL 后端自检**：设备枚举正常（`Intel Arc B580 Graphics`，`level_zero:gpu:0`，SYCL 20.1，160 compute units，12526 MB，driver `1.15.39183+4`，Reorder 可用）；`GGML_SYCL_ENABLE_DNN=1`、`GGML_SYCL_FA_ONEDNN=1`、`GGML_SYCL_ENABLE_MKL_FA=1`，oneDNN flash-attention 路径正常开启。本版本新增可调环境变量：`GGML_SYCL_MEMTRACE` / `GGML_SYCL_MEMTRACE_STEP`、`GGML_SYCL_USE_LEVEL_ZERO_API`、`GGML_SYCL_GET_MEM_API`、`GGML_SYCL_ENABLE_HOST_PINNED_MEM`、`GGML_SYCL_HOST_PINNED_MEM_2G`。

### Performance (measured, B580)

**Qwen3.5-4B 视觉模型 + 图像（0.4.0）：**

| 指标 | 小图 1088×1440 | 大图 2336×1760 |
|------|----------------|----------------|
| 视觉 token 数 | 1530 | 4015 |
| 图像编码耗时 | 1771 ms（clip_encode） | 25899 ms（clip_encode） |
| 图像解码耗时 | 759 ms（batch 1/1） | 3627 ms（batch 1/2）+ 2850 ms（batch 2/2） |
| prompt eval | **1194.33 t/s**（1304.50 ms / 1558 tokens） | **57.70 t/s**（70067.12 ms / 4043 tokens） |
| 生成速度 | **86.27 t/s**（eval 18197.69 ms / 1570 runs） | **46.37 t/s**（eval 30798.45 ms / 1428 runs） |
| 总耗时 | 30.05 s | 143.40 s |
| Hybrid checkpoint | 2 次 host checkpoint（各 50.25 MiB），rollback 命中 73 prefix | 2 次 host checkpoint（各 50.25 MiB），rollback 命中 101 prefix |
| SYCL 计算缓冲 | SYCL0 495.00 MiB / SYCL_Host 18.02 MiB | 同左 |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`。与 0.3.49 同类实测相比：小图生成 84.88 → **86.27 t/s**（+1.6%）、prompt eval 1173.60 → **1194.33 t/s**（+1.8%）；大图生成 44.61 → **46.37 t/s**（+3.9%）、prompt eval 54.91 → **57.70 t/s**（+5.1%）。**两场景均无性能回退，且有小幅提升**；视觉推理正常、无首 decode 崩溃，多轮 checkpoint 保存 / 清理正常。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.49+sycl] - 2026-08-31

### Changed from JamePeng (upstream 0.3.49)

升级至 llama-cpp-python 0.3.49（基于 JamePeng release commit `34c1bfb`，tag `v0.3.49-cu128-win-20260831`）。关键改动（来自 JamePeng CHANGELOG）：

- **DFlash2 / DFlash / DSpark 投机解码**：新增 DFlash2 选择器（selector-lattice）解码支持，包含 M-RoPE 四平面位置存储、`draft_p_min` 置信度截断、checkpoint rollback 保留；支持 `dflash2 nvfp4-scale` draft 模型。DFlash / DSpark 文本解码统一走 `_LlamaModelDraftEngine`（共享 MTP 的模型加载、词汇验证、后端采样、清理流程）。注意：DFlash 系列自 **0.3.49-preview** 起可用。
- **MTMD 视频支持**：绑定 `mtmd_helper_init_opt`，暴露 `video FPS` / `ffmpeg 目录` / `timestamp` 配置，校验 ffmpeg/ffprobe，新增 MTMD 视频推理示例（Gemma 4 schema 兼容）。
- **`presence_penalty` 兼容别名**：completion / callable / chat API 及 OpenAI 兼容 server 均接受 `presence_penalty`，规范化为 `present_penalty`（内部沿用 `penalty_present`）。
- **MTMD prompt 计时拆分**：文本 / 图像 / 音频 prompt chunk 计时独立上报，多模态阶段边界显式同步。
- **性能计时重构**：context timings 改为 request-scoped，`no_perf` 生效，独立重置 completion/embedding 计数器。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `9723942`（v0.3.0-90-g9723942ad，2026-08-31）。

### Changed (this build)

- **零本地补丁**：本构建无需任何本地 patch（SYCL onednn fattn 修复 #25880 仍由上游原生合入，验证通过）。
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 36 MB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **⚠️ 已知集成注意（延续 0.3.48）**：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃问题在 0.3.49 中仍适用——规避方式不变：`ctx_checkpoints` 用默认 `-1`（启用 checkpoint 缓存，避开 "Bypassing rollback" 缺陷分支）。**✅ 官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 已修复**（`1f0fc15` 起默认 `-1` + 响应式 `n_ctx` hint），使用该插件无需手动处理。**本 wheel 本身无此 bug**（纯 `llama_cpp.Llama` 同模型同大图在 `n_ctx=8192` 下已双验证正常）。
- **视觉 handler 验证**：`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `GenericMTMDChatHandler` / `Qwen3ASRChatHandler` 四件套在本构建下均验证可正常导入（SYCL 运行时 DLL 加载成功）。

### Performance (measured, B580)

**Qwen3.5-4B 视觉模型 + 图像（0.3.49）：**

| 指标 | 小图 1088×1440 | 大图 2336×1760 |
|------|----------------|----------------|
| 视觉 token 数 | 1530 | 4015 |
| 图像编码耗时 | 1790 ms（clip_encode） | 27605 ms（clip_encode） |
| 图像解码耗时 | 768 ms（batch 1/1） | 3846 ms（batch 1/2）+ 3008 ms（batch 2/2） |
| prompt eval | 1173.60 t/s（1327.54 ms / 1558 tokens） | 54.91 t/s（73628 ms / 4043 tokens） |
| 生成速度 | **84.88 t/s**（eval 14620.22 ms / 1241 runs） | 44.61 t/s（eval 32053 ms / 1430 runs） |
| 总耗时 | 37.73 s | 154.89 s |
| Hybrid checkpoint | 2 次 host checkpoint（各 50.25 MiB），rollback 命中 73 prefix | 2 次 host checkpoint（各 50.25 MiB），rollback 命中 101 prefix |
| SYCL 计算缓冲 | SYCL0 495.00 MiB / SYCL_Host 18.02 MiB | 同左 |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`。小图 84.88 t/s 与 0.3.48 记录（大图 82.16 t/s）相当，推理核心性能无回退；大图（4015 vision tokens）下 44.61 t/s 为大图 hybrid 内存路径的正常负载差异。两场景均验证大图/小图视觉推理正常、无首 decode 崩溃。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.48+sycl] - 2026-08-22

### Changed from JamePeng (upstream 0.3.48)

升级至 llama-cpp-python 0.3.48（基于 JamePeng release commit `7562297`，tag `v0.3.48-cu128-win-20260821`）。关键改动（来自 JamePeng CHANGELOG）：

- **Stateful MTP 投机解码**：`feat(spec)` 落地 `LlamaSpecEngine` 生命周期管理 + `SpecConfig` / `SpeculativeType`；**BREAKING** 移除旧 `LlamaPromptLookupDecoding`，NGram 走新生命周期。推荐 Qwen3.8 27B 起手 `draft_n_max=2`；MTP 目前仅文本 / 单序列。
- **MTMD ctypes 指针绑定修正**：`fix(mtmd)` 将 `unsigned char *` 从 `c_char_p` 改为 `POINTER(c_uint8)`，修正视觉 / 音频缓冲区绑定（此前需手动 workaround 的坑已由上游修复）。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `bb4caa754`（llama.cpp 0.2.0，2026-08-21）。

### Changed (this build)

- **零本地补丁**：llama.cpp `bb4caa754` 原生包含 PR #25880 修复（SYCL onednn fattn use-after-return 修复），本构建无需任何本地 patch。
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除了与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 36 MB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。
- **⚠️ BREAKING：`GenericMTMDChatHandler` 构造签名变更（0.3.48）**：从 0.3.47 的 `GenericMTMDChatHandler(clip_model_path=...)` 变为 `GenericMTMDChatHandler(chat_format, mmproj_path, verbose=True, ...)`（`chat_format` 可为 `None` 自动解析，`mmproj_path` 为必填位置参数）。下游插件 / 自定义脚本作者必须跟进此变更，否则构造期直接报缺位置参数。视觉 handler（`Qwen3VLChatHandler` / `Qwen25VLChatHandler` / `GenericMTMDChatHandler`）及音频 handler（`Qwen3ASRChatHandler`）在本构建下均验证可正常导入。
- **⚠️ 已知集成注意：hybrid 视觉模型 + `ctx_checkpoints=0` 首 decode 崩溃**：Qwen3.5 等带 SWA 层的 hybrid 视觉模型，大图（约 4000+ vision tokens）下 prefill 正常但**首 decode token 崩溃**（`failed to prepare attention ubatches` / `failed to find a memory slot for batch of size 1`）。根因为调用方传 `ctx_checkpoints=0` 强制 hybrid 走 "Bypassing rollback" fast-path，大 prefill 下无槽余量给首 decode token，此问题在 0.3.48+ 稳定暴露。规避：`ctx_checkpoints` 用默认 `-1`（启用 checkpoint 缓存，避开缺陷分支）。**✅ 官方推荐插件 [comfyui-sg-llama-cpp](https://github.com/allanmeng/comfyui-sg-llama-cpp) 已在 `1f0fc15` 将默认改为 `-1` 并加响应式 `n_ctx` hint，大图视觉推理已恢复正常**。**本 wheel 本身无此 bug**：纯 `llama_cpp.Llama` 同模型同大图在 `n_ctx=8192` 下已双验证正常。

### Performance (measured, B580)

**Qwen3.5-4B 视觉模型 + 大图 2336×1760（0.3.48）：**

| 指标 | 数值 |
|------|------|
| 视觉 token 数 | 4015（image slice 4015 tokens） |
| 图像编码耗时 | 10846 ms（clip_encode） |
| 图像解码耗时 | 1126 ms（batch 1/2）+ 1484 ms（batch 2/2） |
| 生成速度 | 82.16 t/s（eval 18293.94 ms / 1503 runs） |
| 总耗时 | 23602.79 ms / 1504 tokens |
| Hybrid checkpoint | 2 次 host checkpoint（各 50.25 MiB），rollback 命中 101 prefix |
| SYCL 计算缓冲 | SYCL0 495.00 MiB / SYCL_Host 18.02 MiB |

> 测试场景：Qwen3.5-4B-Uncensored + mmproj-BF16，2336×1760 大图，hybrid 架构（含 SWA 层），`ctx_checkpoints=-1`，`n_ctx=8192`。本场景验证 hybrid 视觉模型在 0.3.48 下大图推理正常、无首 decode 崩溃。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.47+sycl] - 2026-08-16

### Changed from JamePeng (upstream 0.3.47)

升级至 llama-cpp-python 0.3.47。关键改动（来自 JamePeng 上游 commit 历史）：

- **MTMD Pocket TTS 音频绑定**：`feat(mtmd)` 同步 Pocket TTS 与音频辅助 API 绑定，继续演进 0.3.46 开启的音频生成实验线（目前仍为绑定级暴露）。
- **多输出后端采样器 API**：`feat(llama)` 新增 multi-output backend sampler API 支持；同时 `fix(internals)` 为自定义采样器禁用新的后端钩子（避免兼容性问题）。
- **模型 reset 修复**：`fix(llama)` 完全清理模型状态（`reset()` 更彻底，不再残留旧状态）。
- **类型修复**：`fix(types)` sampler count 改用 `size_t` 对齐原生签名。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `ad1de39e`（gguf-v0.19.0-1402）。

### Changed (this build)

- **零本地补丁**：llama.cpp `ad1de39e` 原生包含 PR #25880 修复（SYCL onednn fattn use-after-return 修复），本构建无需任何本地 patch。
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除了与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 36 MB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl9.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenCL/OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。

### Performance (measured, B580)

> 实测环境：Intel Arc B580 / Windows 11 / Python 3.13.11 / oneAPI 2026.1 / Qwen3-VL 视觉模型

| 指标 | 0.3.45 | 0.3.47 | 变化 |
|------|--------|--------|------|
| 生成速度 | 72.74 / 72.88 t/s | **83.61 t/s** | 🚀 +15% |
| 单 token 耗时 | 13.75 ms | **11.96 ms** | 更快 |
| 热启动总耗时 | 33.28s | **25.75s** | 快 7.5s |

> 0.3.46 未留存 perf 数据，故对比基准为 0.3.45。0.3.47 为历代实测性能最优版本。

### Notes

- **oneAPI / Python XPU 版本匹配**：搭配的 Python XPU 运行时（`intel-xpu-backend-for-pytorch` / PyTorch XPU）必须 **≥ 2.13**——与 oneAPI 2026 的 ABI 对齐。
- 自 0.3.43 起，whl 的 `llama_cpp` 在导入时自动注册自身 `lib/` DLL 搜索路径，**ComfyUI 中通常无需再放置 `sycl-preloader` 插件**。
- **音频生成接口目前仅绑定级暴露**：Pocket TTS 等 MTMD 音频 API 为实验性绑定适配，高层 Python 工作流尚未集成，等上游稳定后后续版本推出。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.46+sycl] - 2026-08-08

### Changed from JamePeng (upstream 0.3.46)

升级至 llama-cpp-python 0.3.46。关键改动（来自 JamePeng Release Note，discussion #166）：

- **扩展模型检查 API**：新增 `target_layer_ids()`（获取模型目标层索引）和 `get_tok_embd()`（提取 token 嵌入矩阵为 NumPy 数组），均含原生返回值校验（空指针、嵌入尺寸异常、数据拷贝不完整），运行时错误信息更清晰。
- **NextN / Layer 嵌入 API**：`LlamaContext` 内部暴露 NextN 嵌入能力（NextN 与层输入嵌入访问、NextN 层偏移配置、辅助 context 句柄），Python 层增加非法 layer ID / 非法偏移 / 嵌入输出不可用校验。为未来模型架构与高级推理流程打基础。
- **MTMD 绑定同步**：更新至 llama.cpp 最新实验性 MTMD API——输入 chunk 序列化/恢复、实验性生成音频 API 结构与处理接口（目前仅绑定层暴露，高层工作流后续版本推出）、HunyuanVL 解码器位置支持、枚举值同步与 ctypes 签名修正。
- **Windows 运行时兼容性改进**（ComfyUI 相关）：修复同一进程加载多个 OpenMP 运行时的潜在冲突；修复外部环境 ggml 动态库冲突；**移除 `/bin` 目录搜索**，ggml 动态库加载行为更可预测。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `69bf6437`（2026-08-08 API 绑定同步）。

### Changed (this build)

- **零本地补丁**：llama.cpp `69bf6437` 原生包含 PR #25880 修复（SYCL onednn fattn use-after-return 修复），本构建无需任何本地 patch。
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除了与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 35 MB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl7.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。

### Notes

- **oneAPI / Python XPU 版本匹配**：搭配的 Python XPU 运行时（`intel-xpu-backend-for-pytorch` / PyTorch XPU）必须 **≥ 2.13**——与 oneAPI 2026 的 ABI 对齐。
- 自 0.3.43 起，whl 的 `llama_cpp` 在导入时自动注册自身 `lib/` DLL 搜索路径（继承上游 0.3.42 的 Windows DLL 搜索修复），**ComfyUI 中通常无需再放置 `sycl-preloader` 插件**。
- **音频生成接口目前仅绑定级暴露**：0.3.46 的 MTMD 生成音频 API 为实验性绑定适配，高层 Python 工作流尚未集成，等上游稳定后后续版本推出。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.45+sycl] - 2026-08-01

### Changed from JamePeng (upstream 0.3.45)

升级至 llama-cpp-python 0.3.45。关键改动（来自 JamePeng CHANGELOG）：

- **llama-ext 绑定签名修正**：`fix(ctypes)` 修正 `llama-ext.h` API 绑定的函数签名，提升 ABI 兼容性。
- **模型加载选项扩展**：`feat(llama)` 暴露更多 `llama_model_params` 加载选项（如 `load_mode`），支持更细粒度的模型加载控制。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `876a432`。

### Changed (this build)

- **🎉 本地 #25880 补丁退役**：llama.cpp 上游已合并 PR #25880（`sycl: fix use-after-return of the SDPA scale in the oneDNN flash-attention path`，2026-07-28），0.3.45 所同步的 llama.cpp `876a432` 已原生包含该修复（scale 改为 kernel 写入 device scalar，`wait_and_throw()` 仅多设备分支，`GGML_SYCL_FA_ONEDNN_MAX_KV` 逃生口齐全）。**本构建不再需要本地 patch**，多轮对话乱码修复由上游原生提供。`patches/` 目录保留存档。
- **打包方式为方案 A（精简版）**：whl **不自包含 oneAPI 运行时**，移除了与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积约 36 MB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl7.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：0.3.44 引入的 OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。

### Notes

- **oneAPI / Python XPU 版本匹配**：搭配的 Python XPU 运行时（`intel-xpu-backend-for-pytorch` / PyTorch XPU）必须 **≥ 2.13**——与 oneAPI 2026 的 ABI 对齐。
- 自 0.3.43 起，whl 的 `llama_cpp` 在导入时自动注册自身 `lib/` DLL 搜索路径（继承上游 0.3.42 的 Windows DLL 搜索修复），**ComfyUI 中通常无需再放置 `sycl-preloader` 插件**。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.44+sycl+pr25880] - 2026-07-31

### Changed from JamePeng (upstream 0.3.44)

升级至 llama-cpp-python 0.3.44。关键改动（来自 JamePeng CHANGELOG）：

- **Windows DLL(OpenMP) 加载可靠性修复**：`fix(ggml)` 在加载 `ggml-base` 之前预加载包内自带的 `libomp140.x86_64.dll`（OpenMP 运行时），确保 CPU 后端 DLL 能正确解析 OpenMP 依赖。此前的风险：外部应用（如 ComfyUI 及第三方插件）可能修改进程 DLL 搜索行为，导致系统目录（如 `C:\Windows\System32`）中不兼容版本的 `libomp140.x86_64.dll`（非 VC143 构建）被优先加载，从而引发 `ggml-cpu` 加载失败。修复后用户无需配置 PATH 或手动安装 OpenMP 运行时。仅适用于 Windows + `llama-cpp-python >= 0.3.39`。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `846e991`（`cuda: add sqrt_softplus in topk-moe for dsv4`，DeepSeek V4 的 MoE topk 路由优化，CUDA 后端，对 SYCL 无影响）。

### Changed (this build)

- **#25880 补丁继续生效**：llama.cpp 上游已于 2026-07-28 合并 PR #25880（`sycl: fix use-after-return of the SDPA scale in the oneDNN flash-attention path`），但 0.3.44 所同步的 llama.cpp `846e991`（2026-07-21）尚未包含，故本构建仍保留本地 patch（与 0.3.43+pr25880 相同）。修复 SYCL onednn fattn 长上下文（n_kv ≥ ~26k）下 SDPA scale use-after-return 导致的多轮对话乱码问题。预计 JamePeng 后续版本同步包含 #25880 的 llama.cpp 后，可移除本地补丁。
- **打包方式切换为方案 A（精简版）**：whl **不再自包含 oneAPI 运行时**，移除了与 oneAPI 重复的 DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`），whl 体积从 ~109 MiB 降至 ~36 MiB。**部署目标机需预装 Intel oneAPI**（SYCL 核心运行时 `sycl7.dll` / `OpenCL.dll` 及上述数值库由 oneAPI 提供）。
- **`libomp140.x86_64.dll` 保留在 whl 中**：0.3.44 的 OpenMP 预加载修复依赖包内自带的该 DLL，不可删除。

### Notes

- **oneAPI / Python XPU 版本匹配**：搭配的 Python XPU 运行时（`intel-xpu-backend-for-pytorch` / PyTorch XPU）必须 **≥ 2.13**——与 oneAPI 2026 的 ABI 对齐。
- 自 0.3.43 起，whl 的 `llama_cpp` 在导入时自动注册自身 `lib/` DLL 搜索路径（继承上游 0.3.42 的 Windows DLL 搜索修复），**ComfyUI 中通常无需再放置 `sycl-preloader` 插件**。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.43+sycl+pr25880+oneapi2610] - 2026-07-20

### Changed from JamePeng (upstream 0.3.43)

升级至 llama-cpp-python 0.3.43。关键改动（来自 JamePeng CHANGELOG）：

- **更好的 llama.cpp ABI 兼容性**：`feat(llama_ext)` 新增可选 `llama-ext.h` API 绑定（NextN/MTP embeddings、模型元数据），符号可选加载以兼容 ABI 变更；`feat(ctypes)` 支持缺失可选符号优雅处理（`required` 标记）、ABI 兼容符号别名。
- **ctypes 健壮性**：`fix(ctypes)` 在绑定前校验 `argtypes` 参数类型，报错更清晰。
- **MTMD 性能**：`refactor(mtmd)` 缓存 `GenericMTMD` chat template 解析（每 handler 实例仅解析一次，加速 `__call__`）；`fix(mtmd)` 保留子类自定义 `chat_format`，避免 `AttributeError`。
- **Gemma4 模板同步**：`patch(Gemma4ChatHandler)` 同步 HuggingFace 最新 gemma4 chat template（null 处理、reasoning 保留、turn-tag 平衡）。
- **嵌入模块重构**：`refactor(embedding)` 将 `llama_cpp` 导入别名改为 `llama_cpp_lib`，避免命名冲突。
- **llama.cpp 同步**：同步至 `ggml-org/llama.cpp` commit `86d86ed`，并同步 2026-07-16 的 llama/mtmd/ggml API Binding。

### Changed (this build)

- 构建环境升级至 **Intel oneAPI Base Toolkit 2026.1**（对应 Intel Deep Learning Essentials 2026.0）。**为什么 0.3.43 起改用 oneAPI 2026 编译**：Intel 官方建议用最新 oneAPI / 驱动以确保最佳性能与兼容性，且新版 oneAPI 才对 **Arc B-Series（Battlemage，即本机 B580）** 提供更好支持；软件栈年度对齐（PyTorch 2.13 → DL Essentials 2026.0），故本次升级 oneAPI 后重编。
- 本地应用 **PR #25880** 补丁（SYCL onednn fattn use-after-return 修复）。根因：SDPA scale 经 async memcpy 上传、源为栈局部变量，长上下文（n_kv ≥ ~26k）时栈帧释放 → 读到垃圾 scale → 输出塌缩为重复 token。修复方案：将 scale 改为同步 memcpy 上传并使用 device scalar 缓存，确保 GPU 读取时 scale 值始终有效。同时新增环境变量 `GGML_SYCL_FA_ONEDNN_MAX_KV`（默认0=不限），可在极长序列场景选择性回退到原生 FA kernel。与原先的 PR #25741（无条件 wait_and_throw 掩盖症状，每调用多付出 ~6% PP 性能代价）相比，#25880 从根因修复且单设备无性能损失。
- **whl 自包含 oneAPI 运行时**（dnnl / mkl / tbb / libomp 等 DLL 一并打包），部署目标机无需预装 oneAPI。
- 若目标机已安装 Intel oneAPI Toolkit，可手动删除 `llama_cpp/lib/` 下的冗余 oneAPI DLL（`dnnl.dll`、`mkl_core.3.dll`、`mkl_sycl_blas.6.dll`、`mkl_tbb_thread.3.dll`、`tbb12.dll`）以节省空间；删除后运行时由已装 oneAPI 提供。

### Notes

- **oneAPI / Python XPU 版本匹配**：0.3.43 使用 oneAPI 2026 编译，搭配的 Python XPU 运行时（`intel-xpu-backend-for-pytorch` / PyTorch XPU）必须 **≥ 2.13**——因为 oneAPI 2026 的 ABI 与 PyTorch XPU 2.13（对应 DL Essentials 2026.0）对齐，若环境使用更低版本 PyTorch XPU，可能出现 ABI / 运行时不匹配。
- 自 0.3.43 起，whl 的 `llama_cpp` 在导入时自动注册自身 `lib/` DLL 搜索路径（继承上游 0.3.42 的 Windows DLL 搜索修复），**ComfyUI 中通常无需再放置 `sycl-preloader` 插件**。

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2026.1 |
| GPU | Intel Arc B580 (Battlemage) verified |

---

## [0.3.41+sycl] - 2026-07-11

### Changed from JamePeng

升级至 llama-cpp-python 0.3.41，包含 0.3.39 引入的 MTMD 重写及 0.3.41 的多项新特性。

---

#### 模板驱动的 MTMD（Template-Driven MTMD）

为 MTMD chat handler 新增 `extra_template_arguments` 参数，传递到 Jinja chat template 渲染调用中。这使得通用模型模板可以接收运行时选项，如 `enable_thinking`、`add_vision_id` 等模型特定的 Jinja 变量。

将 MTMD prompt 渲染逻辑拆分为独立 helper：

- `_render_mtmd_prompt()`：纯 chat template 渲染
- `_replace_media_placeholders()`：将渲染后的 media tag 规范化为 MTMD runtime marker
- `_render_and_replace_media()`：组合渲染与规范化

将 `mtmd_tokenize` 拆分为独立的 `_mtmd_tokenize()` helper，将混合 tokenization 逻辑与 `_process_mtmd_prompt` 解耦，改善 prompt 构建与 C++ binding 之间的关注点分离。

---

#### 更广泛的多模态输入（Broader Multimodal Inputs）

扩展 MTMD media extraction，支持模型 chat template 中常见的多种多模态内容格式。除了 OpenAI 风格的 `image_url`/`audio_url`/`video_url` chunk 之外，现在还接受 `image`/`audio`/`video` 类型的 chunk 以及直接的 media key，如 `{"image": "..."}`、`{"audio": "..."}`、`{"video": "..."}`。

新增 `video_url` 输入支持：`MTMDChatHandler` 现在可以处理视频输入。会检测加载的 libmtmd 是否支持 video helper，在不支持时提前拒绝视频输入。

---

#### GenericMTMDChatHandler 增强

增强 `GenericMTMDChatHandler` 对模型自带 chat template 的支持：

- 接受可选的命名 chat template
- 通过 `llama_model_chat_template()` 在调用时从模型加载
- 回退到模型默认 chat template
- 最终使用内置 `MTMD CHAT_FORMAT` 作为兜底

扩展通用 media placeholder 列表以适配常见多模态模板。

---

#### 更智能的 N-Gram 投机解码（Smarter N-Gram Drafting）

改进投机解码的 n-gram draft 选择和 accept 反馈机制：

- 按 key/value 存储已接受的 draft 长度，并相应截断未来的 draft
- key-only 模式下在任何 key 匹配时即进行 draft，不再要求 `min_hits`
- k4v continuation 按频率选择而非最近出现
- 当 top continuation 不占主导时跳过有歧义的 k4v draft
- 跟踪固定大小的 k4v continuation 以保持频率统计的可比性

---

#### 模块重构：多模态 handler 迁移至 llama_multimodal

将 `MTMDChatHandler`、`GenericMTMDChatHandler` 及模型特定的多模态 chat handler 从 `llama_chat_format.py` 迁移至独立的 `llama_multimodal.py` 模块。

`llama_chat_format.py` 随着多模态支持扩展已变得过于庞大。拆分后 chat formatting 层更精简，media loading、MTMD tokenization、KV-cache 管理和 handler 实现集中在专用模块中。

保留 `llama_chat_format.py` 的向后兼容 re-export，现有 import 不受影响。

将 `clip_model_path` 保留为 `mmproj_path` 的废弃初始化别名。

---

#### 其他改进

- llama.cpp 同步至 `ggml-org/llama.cpp` commit [`3899b39`](https://github.com/ggml-org/llama.cpp/commit/3899b39ce2acc2e019f149b7107f24b6ca297390)
- 改进 Windows LLVM OpenMP 运行时 `libomp140.x86_64.dll` 的发现逻辑，优先使用 VS 2022 VC143 OpenMP redist
- `load_shared_library` 失败时的错误信息现在包含搜索目录的内容列表，便于诊断缺失或错误命名的库文件
- `LlamaModel.model_chat_template()` 返回 `Optional[str]`，正确处理模型无 chat template 的情况
- 新增 `MTMDChatHandler` chunk type helper（`_is_text_chunk`/`_is_image_chunk`/`_is_audio_chunk`）

---

### Changed

- Upgraded to llama-cpp-python 0.3.41
- `bin/` directory DLL loading order fixed upstream by JamePeng (commit `516ec3f`)
  - `load_shared_library` now uses `reversed(base_paths)` to ensure `lib/` is prepended to PATH before `bin/`
  - All DLLs now load uniformly from `lib/`, eliminating the SYCL runtime initialization conflict (access violation)
  - No post-compile `bin/` deletion required — the whl can include `bin/` without issues
  - New diagnostic logging: `[llama-cpp-python].find_library: loaded library from ...` prints the actual load path
- Continued to remove bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size ~22 MB

### Notes

- This version includes MTMD rewrite (since 0.3.39), which breaks API compatibility with 0.3.38 and earlier for vision model usage
- Key API changes from 0.3.39+:
  - `clip_model_path` removed → use `mmproj_path` passed to `Llama()`
  - Model-specific vision handlers deprecated → `GenericMTMDChatHandler` handles all vision models
  - Handler parameters passed via `chat_handler_kwargs` dict
  - Hybrid architecture models (e.g. Qwen3.5) require `ctx_checkpoints=0`
- If you use vision models (Qwen-VL, etc.) in ComfyUI, you must use the adapted plugin: https://github.com/allanmeng/comfyui-sg-llama-cpp
- Installation still requires Intel oneAPI runtime to be installed on the target machine

### Environment

| Item | Version |
|------|---------|
| Python | 3.13.11 |
| Intel oneAPI | 2025.3.2 |
| GPU | Intel Arc B580 (Battlemage) verified |

### Upgrade from 0.3.38 or earlier

> **Do NOT use `pip install --upgrade` directly.** Residual files from the old version may conflict with the new one. Follow these steps:

**Step 1: Uninstall the old version**

```bat
pip uninstall llama-cpp-python -y
```

**Step 2: Install the new version**

```bat
pip install llama_cpp_python-0.3.41+sycl-cp313-cp313-win_amd64.whl
```

**Step 3: Update your ComfyUI plugin to the adapted version**

If you use `comfyui-sg-llama-cpp`, switch to the adapted fork:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/allanmeng/comfyui-sg-llama-cpp
```


---

## [0.3.38+sycl] 优化 CJK 解码回绕、同步语法解析器，并修复 CUDA Graph 日志 - 2026-05-01
Changed from JamePeng

### 主要新特性
#### 性能优化：针对 CJK 高频输出的解码缓冲区大小优化

- 将初始的解码回绕（detokenize）缓冲区估算值从原来的“token 数 x1”增大为“token 数 x5 + 32 字节”。性能分析显示，CJK 高频输出场景中每个 token 往往需要约 4.0 至 5.04 字节，处理极小 token 的边缘情况甚至需要约 6.0 字节。旧的估算值经常导致 llama_detokenize 调用失败，进而需要重新调整缓冲区大小并重试，这使得 llama_detokenize 的调用次数几乎翻倍。
- 本次优化减少了不必要的解码重试，降低了 CJK 场景下的调用开销，实测推理性能提升了约 3%–5%。

#### 补丁（日志）：过滤掉冗长且杂乱的 CUDA Graph 调试日志

- 在 ggml_log_callback 中添加了临时补丁，用于抑制底层 C++ 后端生成的、类似 CUDA Graph id %zu reused 这类嘈杂日志。未来计划对日志系统进行全面重构，以实现更好的日志控制。

#### 功能（语法）：与上游同步更新 JSON Schema 到 GBNF 转换器

- 允许 LlamaGrammar.from_json_schema 和 json_schema_to_gbnf 同时接受字符串和字典格式的 schema 输入。

- 将 allow_fetch、dotall 和 raw_pattern 参数暴露给公共 API，与上游脚本保持一致。

- 修复了处理空/无约束 schema 对象（例如 {"description": "..."}）时缺失的逻辑，现在此类情况会正确默认为接受任意值。

- 修复了当变量为零时 has_min 和 has_max 计算错误的问题。将 != None 替换为 is not None 以生成最小/最大整数。

- 更新了内部常量与正则表达式（INVALID_RULE_CHARS_RE、GRAMMAR_LITERAL_ESCAPE_RE、GRAMMAR_RANGE_LITERAL_ESCAPE_RE），解决了字符转义问题。

- 更新了参考链接，指向新的 ggml-org 组织。

### Changed
- Upgraded to llama-cpp-python 0.3.38
- Removed bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size reduced from ~130MB+ to ~22MB
- oneAPI runtime DLLs are now expected to be provided by the user's local oneAPI installation via `setvars.bat`

### Notes
- oneAPI upgrades no longer require repackaging the whl
- Installation now requires Intel oneAPI runtime to be installed on the target machine

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---

## [0.3.36+sycl] - 2026-04-17

### Changed from JamePeng
 Gemma-4 全模态和工具调用功能改进，支持 Qwen3.6 / Step3-VL，编译工作流程优化
  #### feat: 增强 Qwen35ChatHandler，支持 preserve_thinking 并兼容 Qwen3.6
  - 新增 `preserve_thinking` 参数，可选择性地在历史对话中保留 `<think>` 推理块（默认 `False` 以节省 Token）。
  - 在 Jinja 模板中为 `enable_thinking` 添加 `is defined` 安全检查。
  - 简化了模板中工具调用参数的 JSON 序列化逻辑。
  - 更新类文档，明确支持 Qwen 3.5 和 Qwen 3.6 模型。
  - 在详细日志中包含 `preserve_thinking` 状态。
  
  #### docs: 为 Gemma-4 添加全能多模态 (Omni Multimodal) 示例
  - 将 Qwen3-VL 示例移至 `<details>` 折叠块以优化 README 布局。
  - 新增生产级示例，展示使用 `Gemma4ChatHandler` 同时处理视觉与音频。
  - 引入通用 `build_media_payload` 助手函数，支持本地文件到 OpenAI 格式的动态编码。
  - 澄清 Gemma-4 各变体的多模态差异：E2B/E4B（全能型）对比 31B/26BA4B（仅视觉）。
  
  #### docs: 为 Gemma4ChatHandler 添加音频处理建议
  - 推荐针对 Gemma4 E2B/E4B 使用 BF16 精度的 `mmproj`。
  - 标注了其他量化版本中已知的音频性能退化问题。
  - 关联了相关 `llama.cpp` 的 PR/Issue 讨论链接。
  
  #### refactor: 同步 Gemma4ChatHandler 聊天模板
  - 对齐 HuggingFace 最新 `google/gemma-4-31B-it` 模板，引入 `format_tool_response_block` 和前向扫描工具解析。
  - 更新针对 OpenVINO/Metal/Vulkan/SYCL 的 README 说明。
  
  #### feat: 实现 Step3-VL-10B 专用 Step3VLChatHandler
  
  #### feat(types): 对齐最新 OpenAI API 规范
  - 扩展 `CompletionUsage`，支持 `PromptTokensDetails` 等细粒度 Token 追踪。
  - 为流式响应添加 `usage` 字段支持。
  - 修复 `CreateCompletionResponse` 中的字段重复问题。
  - 更新 `ChatCompletionRequestAssistantMessage` 支持 `None` 内容及 `refusal` 字段。
  - 优化 `ChatCompletionToolChoiceOption` 以支持 `allowed_tools` 自定义行为。
  
  #### feat(ci): 优化 CUDA 与 METAL 的 GitHub 构建工作流
  - **Action 版本升级**: 升级 `checkout` (v6), `upload-artifact` (v6) 等核心组件。
  - **构建优化**: 将 `cudaarch` 限制为 Volta-Hopper (7.0-9.0)，解决 CUDA 12.4+ 编译导致的 6 小时超时问题，确保现代 GPU 兼容性的同时缩短构建耗时。
  
  #### feat: 更新 llama.cpp 核心至 commit `9db77a0`
  
  #### feat: 同步 llama.cpp llama/mtmd 20260415 版 API 绑定

### Changed
- Upgraded to llama-cpp-python 0.3.36
- Removed bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size reduced from ~130MB+ to ~19MB
- oneAPI runtime DLLs are now expected to be provided by the user's local oneAPI installation via `setvars.bat`

### Notes
- oneAPI upgrades no longer require repackaging the whl
- Installation now requires Intel oneAPI runtime to be installed on the target machine

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---

## [0.3.35+sycl] - 2026-04-06

### Changed from JamePeng

1. Gemma 4 系列全面支持
- 新增对话处理器 (Gemma4ChatHandler)： 实现了 Gemma 4 特有的 Token 结构（如 <|turn|>、<|channel|> 等），支持多模态输入（图像、音频）和工具/函数调用。
- 停止逻辑优化： 修复了生成停止序列，增加了 GEMMA4_EOS_TOKEN 等识别，防止模型在生成结束或调用工具时出现“过度生成（幻觉复读）”的问题。
- 思维链控制 (Reasoning/Thinking)： 为 Gemma 4 的 31B 和 26BA4B 版本增加了 enable_thinking 开关。注意： 明确指出 E2B（你使用的版本）和 E4B 暂不支持此功能。

2. 新模型适配与修复
- LFM 2.5-VL 支持： 实现了针对 LFM 2.5-VL 视觉模型的对话处理器。
- Qwen 3.5 修复： 修正了 Qwen 3.5 对话模板中的拼写错误。

3. OpenAI API 规范深度对齐
- 结构化输出 (Structured Outputs)： 放弃了 Anyscale 的旧格式，全面采用官方 OpenAI json_schema 响应格式。
- 新增字段支持： 支持音频输入/输出、developer 角色（开发者角色定义）、拒绝回答（refusal）以及内容过滤（content_filter）等字段。

4. 底层架构迁移与重构
- 日志系统迁移： 将日志回调从旧的 llama_log_callback 迁移到了新的 ggml_log_callback，以匹配上游 GGML 的架构调整。
- 核心库同步： 引入了对 ggml-base 共享库的支持，并同步了 llama.cpp 截至 2026年4月2日 的最新 API 绑定。


### Changed
- Upgraded to llama-cpp-python 0.3.35
- Removed bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size reduced from ~130MB+ to ~19MB
- oneAPI runtime DLLs are now expected to be provided by the user's local oneAPI installation via `setvars.bat`

### Notes
- oneAPI upgrades no longer require repackaging the whl
- Installation now requires Intel oneAPI runtime to be installed on the target machine

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---
## [0.3.34+sycl] - 2026-04-01

### Changed
- Upgraded to llama-cpp-python 0.3.34
- Removed bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size reduced from ~130MB+ to ~19MB
- oneAPI runtime DLLs are now expected to be provided by the user's local oneAPI installation via `setvars.bat`

### Notes
- oneAPI upgrades no longer require repackaging the whl
- Installation now requires Intel oneAPI runtime to be installed on the target machine

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---

## [0.3.33+sycl] - 2026-03-17

### Changed
- Upgraded to llama-cpp-python 0.3.33
- Removed bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size reduced from ~130MB+ to ~18MB
- oneAPI runtime DLLs are now expected to be provided by the user's local oneAPI installation via `setvars.bat`

### Notes
- oneAPI upgrades no longer require repackaging the whl
- Installation now requires Intel oneAPI runtime to be installed on the target machine

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---

## [0.3.32+sycl] - 2026-03-09

### Changed
- Upgraded to llama-cpp-python 0.3.32
- Removed bundled oneAPI runtime DLLs from whl (`dnnl.dll`, `mkl_core.2.dll`, `mkl_sycl_blas.5.dll`, `mkl_tbb_thread.2.dll`, `tbb12.dll`)
- WHL size reduced from ~130MB+ to ~18MB
- oneAPI runtime DLLs are now expected to be provided by the user's local oneAPI installation via `setvars.bat`

### Notes
- oneAPI upgrades no longer require repackaging the whl
- Installation now requires Intel oneAPI runtime to be installed on the target machine

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---

## [0.3.31+sycl] - 2026-03-07

### Added
- Upgraded to llama-cpp-python 0.3.31
- Bundled full oneAPI runtime DLLs for standalone deployment (no oneAPI installation required)
- Added `ur_loader.dll`, `ur_adapter_level_zero.dll`, `ur_adapter_level_zero_v2.dll`, `ur_win_proxy_loader.dll`
- Added `ur_adapter_opencl.dll`, `libiomp5md.dll`, `libhwloc-15.dll`
- Added `umf.dll`, `tcm.dll`, `ggml-rpc.dll`, `svml_dispmd.dll`
- Support for `Qwen25VLChatHandler` and `Qwen3VLChatHandler`

### Fixed
- Removed duplicate DLLs from `bin/` and `lib/` subdirectories

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified

---

## [0.3.30+sycl] - 2026-03-07

### Added
- Initial release
- llama-cpp-python 0.3.30 compiled with SYCL support
- Intel Arc GPU acceleration via Intel oneAPI
- Verified working on Intel Arc B580 (Battlemage)
- Full oneAPI runtime DLLs bundled

### Environment
- Python 3.13.11
- Intel oneAPI 2025.3.2
- Intel Arc B580 (Battlemage) verified
