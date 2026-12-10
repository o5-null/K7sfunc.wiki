# 4_FrameGen · GPU 驻留（Resident）

`MEMC_*` / `MIX_*` 脚本的 `Resident` 开关，把整条 vpy 链的 GPU 上下载收敛到链头与链尾各一次，
中间各段（补帧、超分、时序）全部在显存里串起来。默认 `0`，行为与旧版完全一致。

## 1. 开关语义

| 值 | 链头 | 链尾 | 适用宿主 |
| --- | --- | --- | --- |
| `0`（默认） | 不插节点 | 不插节点 | 所有宿主，逐帧与旧版一致 |
| `1` | `std.GPUUpload` 一次 | `std.GPUDownload` 一次 | PlayKit 主线 mpv 等只吃 CPU 帧的宿主 |
| `2` | `std.GPUUpload` 一次 | 不下载，直接交 GPU 帧 | interop mpv + `vsxexport` 这类能接 GPU 帧的宿主 |

- 头尾次数与层数无关：超分 + 补帧 + 时序叠三层也只有一次上传、一次回读。
- 单层脚本（`MEMC_*`）直接 `resident=Resident`；叠层脚本（`MIX_*`）用
  `k7f.VPY_GPU_CHAIN(Resident)` 建链，链头 `head()`、链尾 `tail()`，每层传
  `stack=True` 与同一个 `resident`。
- 中间段不下载：每层按能力把 `resident=2` 传给插件（插件看到 GPU 帧就不回读）。

## 2. 写法：上传/回读由终端 vpy 显式写

模板正文只保留三条语句，k7sfunc 不替脚本决定链头链尾：

```python
core = vs.core          # mpv 的 VS 上下文不注入 core

clip = core.std.GPUUpload(video_in) if Resident else video_in

out = k7f.FRAMEGEN_VPY(clip, __file__, engine=…, resident=Resident, stack=bool(Resident), …)

out = core.std.GPUDownload(out) if Resident == 1 else out
out.set_output()
```

- `stack=True`：头尾已由脚本处理，模块只往里传 `resident=2`，不再调 `chain.head/tail`；
  叠层脚本用 `k7f.VPY_GPU_CHAIN(Resident)` 建链时同理，每层都传 `stack=True`。
- `resident=Resident` 让 sidecar / 日志反映真实驻留状态，并让模块按参数走插件的 GPU 路径。
- **不要做 `hasattr` 能力探测**：resident 包是 R82，缺函数时 `getattr` 直接抛
  `AttributeError`，比静默退回 CPU 好排查。
- `Resident` 只认脚本字面量，不要从 `user-data` / 环境变量覆盖，否则插件状态会和真实链错位。

### 常见踩坑

| 现象 | 根因 |
| --- | --- |
| `NameError: name 'core' is not defined` | mpv 的 VS 上下文不注入 `core`，要写 `core = vs.core` |
| `hasattr(core.std,"GPUUpLoad")` 为 False、`output node residency = 0` 且无报错 | 函数名是 `GPU` + `Upload`（小写 l）；拼错时 `hasattr` 静默为假，退回 CPU 路径 |
| `OSError: [Errno 22] Invalid argument`，在建节点时抛出 | `mpv.exe`（GUI 子系统）里 `sys.stdout.flush()` 失败；k7sfunc 的 `_warn()` 原来直写 `print`，`Resident=2` 的首条 warning 就会炸。已在 `2980ca1` 改为经 `_console_stream()` 尽力写、失败即跳过 |

## 3. 退化规则

| 情况 | 行为 |
| --- | --- |
| 核心没有 GPU 上传函数（R74 / API 4.2） | 整链折回 `0`，`[vpy]` warning 一次 |
| 插件签名没有 `resident`（旧 DLL） | 该段回读一次、按 CPU 跑，warning 一次；后续层不再上传 |
| 插件声明了 `resident` 但没有 GPU 路径（如 `vvfg_cpu.dll`） | 运行时识别错误，回读该段后退回 CPU，warning 一次 |
| `Resident=2` 但宿主只吃 CPU 帧 | `[vpy]` warning 说明宿主必须能接 GPU 帧；普通 `vf_vapoursynth` 会在边界隐式回读或报错 |

## 4. 支持矩阵

| 引擎 / 插件 | `resident` 参数 | GPU 路径 | 说明 |
| --- | --- | --- | --- |
| vvfg / vdlssg / vxessfg（vs-dlssg） | 有 | 有（需 4.3 头文件 + CUDA 构建） | GPU 帧进、GPU 帧出 |
| vsaji Rife / Upscale / TemporalFix | 有 | 有 | `resident=2` 要求输入已是 GPU 帧；`1` 强制 CPU |
| vfsr4 / vanr | 有 | 无 | 声明了参数但没有 GPU 路径，按退化处理 |
| 旧 DLL（无 `resident`） | 无 | 无 | 签名探测后回读该段，warning 一次 |
| R74 核心 | — | 无 | 整链回退 `0` |

## 5. 已知限制

- PlayKit 主线 mpv 的 `vf_vapoursynth` 末端一定回读，`Resident=1` 是它能用的上限；
  `Resident=2` 只对 interop 构建 + `vsxexport` 有意义。
- interop 链尾可以免下载，但 NGX 系代理在该宿主上受限（sm86 包 `arch 190 > 170`），
  与驻留开关无关。
- vsaji 的 GPU 路径与 CPU 路径不是逐位一致：`sc_mode=0`（aji 内建镜头检测）在显存帧上
  不可用，首帧/切镜处可能复制而不是插值；超分层的首帧与 CPU 有约 6 级亮度差。
  这是插件侧行为，k7 只负责把帧留在显存里。
- 同一进程里先建 CPU 链再建 GPU 链（或反向）时，vsaji 偶尔会给出未初始化帧；
  切换 `Resident` 后请重启 mpv，不要在同一进程里来回切。
- `Resident=2` 时 `_color_probe` 不再挂 `ModifyFrame`（它会对显存帧做 CPU 拷贝，
  实测会让首帧错乱），所以 `range=` / `matrix=` 那行日志在 1/2 下不出现。

## 6. 验收

`utils/gpu_resident_check.py`（R82 核）：

```bat
set PYTHONPATH=E:\code\dlssg-vfi\k7sfunc\src
set AJI_PLUGIN=E:\code\dlssg-vfi\vsaji\bin\vsaji.dll
set AJI_DIR=E:\code\dlssg-vfi\vsaji\dist\aji
python utils\gpu_resident_check.py baseline vvfg|vdlssg|vaji|stack
python utils\gpu_resident_check.py compare  vvfg|vdlssg|vaji|stack
python utils\gpu_resident_check.py fallback
```

`MIX_AJI.vpy`（`stages=fut`：vvfg 补帧 → aji 超分 → aji 时序），R82 核：

- `Resident=1`：三层中间节点全部 `gpu_resident=true`（`compare stack`），输出 CPU 帧；
- `Resident=2`：输出 GPU 帧；
- `Resident=0`：与改动前基线逐帧 sha256 一致。

## 7. 实现要点（开发者）

- `k7sfunc/src/k7sfunc/mod_vpy.py`：`VPY_GPU_CHAIN(resident)` 提供 `head()` / `tail()` /
  `disable()`；`resident` 不在 `(0,1,2)` 时抛错；核心缺 GPU 上传函数时自动降到 `0`。
- `FRAMEGEN_VPY(..., resident=, stack=)`：`stack=True` 时跳过 `chain.head/tail`，
  只把 `resident` 传给插件；插件不支持时 `disable()` 回读当前段并把后续层降为 CPU。
- 9 个 `MEMC_*` / `MIX_*` 模板只写用户选项与一次 `FRAMEGEN_VPY` 调用；
  上传/回读节点在模板正文里显式写，模块不再暗中插入。
- 验收脚本：`utils/gpu_resident_check.py`；本轮实验日志在 `vs-framegen` 的
  `vk-interop/results/resident-*.log`。

## 8. 切镜 / 节奏检测移入 k7（GPU 驻留，vpy 显式调用）

原来由 vvfg / vdlssg 插件内部做的 HOG 切镜测量移出到 k7 的公用函数；去重不再单独存在，
已并入一拍二 / 一拍三的节奏组（组内 k 帧只保留组首，按组插值）。检测不再由
`FRAMEGEN_VPY` 隐式插入，由 `.vpy` 显式调用。

- 两个公用函数（`k7sfunc/src/k7sfunc/mod_vpy.py`）：
  - `GPU_SCENE(clip, scene_threshold=0.12, script_file=…)` → `vsgpucopy.Scene`，
    写 `_SceneChangeNext`（切镜）；
  - `GPU_CADENCE(clip, cadence_threshold=0.005, script_file=…)` → `vsgpucopy.Cadence`，
    写 `_CadenceStart`（组首帧号）与 `_CadenceRun`（组长度 1..3）。
  两者共用同一个 `scene_measure` 核，主机只回读 88 字节；输出帧共享输入平面，像素不出显存。
- 模板写法（`MEMC_VFG_NV.vpy` / `MEMC_DLSSG_NV.vpy`，`Resident` 时）：

  ```python
  clip = core.std.GPUUpload(video_in)
  clip = k7f.GPU_SCENE(clip, scene_threshold=Scene, script_file=__file__)
  clip = k7f.GPU_CADENCE(clip, cadence_threshold=Dup, script_file=__file__)
  out = k7f.FRAMEGEN_VPY(clip, __file__, …, resident=Resident, stack=True,
                         scene=Scene, duplicate=0, cadence=Dup)
  ```

  驻留时 `duplicate=0` 关掉插件旧的重复帧测量；`Dup` 作为 `cadence=Dup` 传给
  `GPU_CADENCE`（节奏阈值），去重已并入节奏组。非驻留时同一个 `Dup` 由插件内建的
  cadence 检测使用，`duplicate_threshold` 只是旧名。
- 插件侧：
  - 切镜：`fg_pair.cpp` / `vfg_gpu_filter.cpp` / `dlssg_gpu_filter.cpp` 探测
    `_SceneChangeNext` / `_SceneChangePrev`，存在即按属性决策、不再测量。
  - 节奏：`vvfg` 的 GPU 路径读 `_CadenceStart/_CadenceRun`，按节奏组处理：
    组首 + 拉长插值区间 + 每位置复制 k 次（见下节）。`vdlssg` 用同一条公式
    （`residentRun` 的 pass2 取 `multiFrameIndex = p`），两个引擎行为一致。
- 检测口径与插件内建 HOG 相同。切镜前后输出逐帧一致（vvfg 旧插件 vs 新插件 10/10 帧字节相同）。
  一拍二合成源上，组 `[V,V]` 的 4 个输出从 V 逐步过渡到下一张 H
  （实测采样 8,224,224 → 54,101,197 → 77,71,149 → 86,43,111），不再"停一格、冲一格"。
- 参数面（vpy 插件）：
  - `scene_threshold` 仍可传，但只对非驻留有效；`duplicate_threshold` 保留为旧名；
    新加 `cadence_threshold`（一拍二/三阈值，>0 时启用组调度并关掉 duplicate 的整组复制）。
  - 驻留（`resident=2`）时 `FRAMEGEN_VPY` 不再发送这三个阈值；直接调用插件时若传了
    `scene_threshold>0` 或 `cadence_threshold>0`，插件打一次 warning 说明以 k7 的属性为准。
  - 非驻留时阈值生效，插件在 `log=1` 下打一行 `built-in detection on the CPU path`。
  - 原生滤镜（`vf_playkit` / bridge desc）本次未改，仍按旧的 `scene/duplicate` 字段运行。
- 退化：
  - `Resident=0` 仍走插件内建检测，行为不变；
  - `vsgpucopy.dll` 缺失或未编 `Scene`/`Cadence`：`GPU_*` 捕获 `vs.Error`、warning 一次并
    返回原 clip，播放不受影响；
  - `vdlssg` + `sr=` 的 RGBS 输入由插件内部转换，属性随 resize 保留。
- 部署：`vsgpucopy.dll` 与 `vsgpu_kernels.cubin` 都要进 `vs-plugins`（`vk-interop/build.ps1`
  部署表已加）。`Scene`/`Cadence` 模式要求 cubin 带 `scene_measure`，缺了会在建节点时报错。


### 8.1 一拍二 / 一拍三的实际处理

设检测到组 `[g, g+k-1]`（k=2 一拍二、k=3 一拍三），组后的第一张不同帧是 `h = g+k`，
输出倍率 `multi = M`。

1. **节奏组（概念上）**：组内 k 帧是同一张图，只保留组首 `g`，组内其余 k-1 帧不再单独插值。
2. **拉长插值区间**：用 `g → h` 这个大区间，按 M 个位置切分，第 p 个位置
   `t = p / M`（p = 0 … M-1）。
3. **复制保帧率**：每个位置重复 k 次，输出帧数仍是 `N × M`，时长与帧率不变。

对输出帧号 n：`j = n - g*M`，`p = ⌊j / k⌋`；
`p == 0` 输出 `g` 本身，否则输出 `g → h` 的第 p 个插值帧。
引擎侧 `FrameMultiplier = M`（一次生成 M-1 张），同组只生成一次，第 p 个取 `dst[p-1]`。

例：源 `A A B B C C`（一拍二，k=2），M=2

| 输出 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8… |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 内容 | A | A | A→B(.5) | A→B(.5) | B | B | B→C(.5) | B→C(.5) | C… |

- 原来插件“整组复制”得到的是 `A A A A B B…`（停两格、动一格）；现在是 `A A i i B B…`，
  位移摊到整组，节奏均匀。
- 末组后面没有不同帧时（片尾）退回逐对插值，只复制源帧。
- 引擎的 `FrameMultiplier` 只跟 `M` 走（`M ≤ 8`），与一拍几无关。

## 9. 调试叠加（帧类型 / 切镜累计 / 节奏）

`VPY_DEBUG_OVERLAY(clip, scale=None, alignment=9, colors=None, gpu=None)` 在帧右上角画两行 ASCII 文字，并给盒子背景按状态上色：

```text
GEN
CUT2 RUN2
```

第一行是帧类型：

| 标签 | 含义 | 来源 |
| --- | --- | --- |
| `SRC` | 原始源帧（slot 0） | `_DLSSGGenerated=0` |
| `GEN` | 真正由引擎插出来的帧 | `_DLSSGGenerated=1` 且 `_DLSSGFallback=0` |
| `HOLD` | 切镜/末帧/抑制的复制帧 | `_DLSSGGenerated=1` 且 `_DLSSGFallback` 为 1/2/3 |
| `DUP` | 旧内建去重的复制帧 | `_DLSSGGenerated=1` 且 `_DLSSGFallback=4` |
| `???` | 帧上没有这些属性 | — |

第二行：

- `CUT{n}`：`n` 是**上次 seek 后**切镜点的累计数量。正常逐帧输出时递增；输出帧号不连续（seek/跳帧）或后退时清零；同一帧号被重复请求不会重复累加。`CUT0` 表示当前段还没有切镜。
- `RUN1/2/3` 来自 `_CadenceRun`：`1` = 不在节奏组内，`2/3` = 一拍二 / 一拍三。
- 属性缺失时显示 `???` / `CUT?` / `RUN?`。

驻留时去重已并入 `GPU_CADENCE` 的节奏组，`DUP` 不会再出现，看 `RUN2/3`；
`DUP` 只会在 `Resident=0` 的旧内建去重路径出现。

### 背景色

`colors` 是可选 dict，键 `default` / `cut` / `run1` / `run2` / `run3`，值是 RGB 0..255。
每个键只影响自己的背景色，文字始终白色：

| 状态 | 默认颜色 | RGB |
| --- | --- | --- |
| `default`（其他/缺属性） | 绿色 | `(0, 255, 0)` |
| `cut`（切镜点那一帧） | 黄色 | `(255, 255, 0)` |
| `run1` | 绿色 | `(0, 255, 0)` |
| `run2` | 黄色 | `(255, 255, 0)` |
| `run3` | 橙色 | `(255, 165, 0)` |

同一帧多个状态时优先级 `cut > run3 > run2 > run1 > default`。例如把一拍三改成红色：

```python
out = k7f.VPY_DEBUG_OVERLAY(out, colors={"run3": (255, 0, 0)})
```

- `colors=None` 用上表默认值；未知键、非 3 元组会 warning 并忽略。
- RGB 输入直接按 R/G/B 着色；YUV 用 BT.709 有限范围转换；GRAY 只取亮度。
- `gpu` 可选：`None` 时自动读第一帧的 `gpu_resident`；vpy 里已知驻留状态时传
  `gpu=bool(Resident == 2)`，避免在构图阶段先求值第一帧。

### 实现与性能

- 每个状态在黑色/GRAY 参考帧上画 `text.Text`；GRAY 上做 `Lut` 背景/文字 mask，
  彩色参考上 `Lut` 出目标色；两次 `MaskedMerge`（先盒、后文字）。GRAY mask 会让
  YUV 的 U/V 也按同一形状合并，避免只染 Y。
- 节点按 `(类型, CUT 计数, RUN)` 缓存；每出现一个新的切镜计数会新建一组节点。
  早期“24 个固定变体”的实现已改为按计数动态缓存。
- GPU 上这些 filter 都支持 vnode：实测 640×360 约 1.2 ms/帧，1080p GPU 约 4 ms/帧
  （CPU 约 10 ms/帧）。新计数首帧有一次性链构建开销（调试用）。
- 非整数格式、帧数未知、没有 `GPUUpload` 时退化为只画文字、不染色。

### vpy 写法

```python
Debug = False
DebugColors = None   # 或 dict，见上
...
out = core.std.GPUDownload(out) if Resident == 1 else out
out = k7f.VPY_DEBUG_OVERLAY(
    out, colors=DebugColors, gpu=bool(Resident == 2),
) if Debug else out
out.set_output()
```

- 放在链尾回读之后：`Resident=1` 时是 CPU 帧、不重复上传；`Resident=2` 时是 GPU 帧、直接画。
- `scale=None` 按帧高自动选（1080p → 3，2160p → 6）；`alignment=9` 是右上角。
- 当前 resident `MEMC_VFG_NV.vpy` 的调试叠加是**常开**（该文件没有 `Debug` 开关）；
  不需要时把调用改成 `if Debug else out` 或注释掉。

### 验证

- 合成 640×360 帧：CPU/GPU 输出逐像素相同（U 平面最多 1 LSB 舍入差）。
- 状态映射：`CUT0` 绿、`CUT1` 黄、`RUN2` 黄、`RUN3` 橙；`CUT` 计数跨帧递增，
  跳到远处帧后从 `CUT1` 重新开始。
- `Resident=2` 端到端（vvfg）：GPU 帧 `True`，`_CadenceRun` 存在，右上角有彩色盒子；
  `colors={"run3": (255, 0, 0)}` 可改成红色。
- **中文限制**：`std.Text` 的内置字体只有 Latin-1，中文会按 UTF-8 字节画成乱码，
  所以标签固定用 ASCII。要中文得换带字体渲染的 text/subtitle 插件。
