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

## 8. 切镜 / 重复帧检测移入 k7（Scene 阶段）

原来由 vvfg / vdlssg 插件内部做的 HOG 切镜与重复帧测量，现在移出到 k7 的公用函数，
在显存里一次完成，两个引擎共用同一份结论。

- 公用函数：`k7f.GPU_SCENE(clip, scene_threshold=0.12, duplicate_threshold=0.005,
  script_file=…)`（`mod_vpy.py`）。它加载 `vsgpucopy.dll` 并建一个 `vsgpucopy.Scene`
  节点，输出帧**共享输入帧的平面**，只多写 `_SceneChangeNext` / `_DuplicateNext`
  两个属性；像素不出显存，主机只回读 88 字节的测量块。
- 自动接入：`FRAMEGEN_VPY` 在 `chain.resident` 且引擎是 `vvfg` / `vdlssg`、输入仍是
  平面 YUV 时自动在插件前插入这一阶段，然后给插件传 `scene_threshold=0`、
  `duplicate_threshold=0`。插件看到这两个属性就不再自己测量，只按属性里的结论决策
  （`fg_pair.cpp` 的 `decidePairFromMeasure`，`vfg_gpu_filter.cpp` / `dlssg_gpu_filter.cpp`
  同样先探测属性）。
- 检测口径与插件内建检测完全一致（同一个 `scene_measure` 核、同一份主机归约），所以
  把检测移到 k7 前后输出逐帧一致（实测 10/10 帧字节相同）。
- 退化：
  - 非驻留链（`Resident=0`）仍走插件内建检测，行为不变；
  - `vsgpucopy.dll` 不在 `vs-plugins` 或没有编入 `Scene`：`GPU_SCENE` 抛错被捕获，
    `[vpy]` warning 一次，保留插件内建检测，不影响播放；
  - SR 路径（`vdlssg` + `sr=`）输入已转成 RGBS，跳过这一阶段（`Scene` 只吃 YUV）。
- 部署：`vsgpucopy.dll` 与 `vsgpu_kernels.cubin` 都要进 `vs-plugins`（`vk-interop/build.ps1`
  部署表已加）。`Scene` 模式要求 cubin 里带 `scene_measure`，缺了会在建节点时报错。

