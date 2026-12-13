# 4_FrameGen · 插件与部署

`DLSSG_NV` / `XESSFG_NV` / `VFG_NV` / `FSR4` / `ANR` 的底层是 [vs-framegen](https://github.com/o5-null/vs-framegen)：
一份源码编出五个 VS 插件 DLL，一个引擎一个插件；引擎包（第三方运行时）单独放置。

| DLL | 引擎 | 后端 | 引擎包 | 倍率 |
| --- | --- | --- | --- | --- |
| `vdlssg.dll` | DLSS-G（DLSS 4.5，sm_86 解锁） | D3D12 + NGX | `dlss45` | 2×–6×（`multi=1` 为只超分） |
| `vxessfg.dll` | XeSS-FG | D3D12 + NGX | `xessfg` | 2×–4×（引擎上限 4×） |
| `vvfg.dll` | VFG（NVIDIA Video Frame Generation） | CUDA | `vfg` | 2×–8×（单对上限 8×，≥9× 只能级联） |
| `vfsr4.dll` | FSR4（AMD FidelityFX Frame Generation） | Vulkan 导入桥 | `fsr4` | 固定 2× |
| `vanr.dll` | ANR（Apex Neural Rendering） | D3D12 | `anr` | 2×–6× |

## 1. 装到 mpv 包里

| 位置 | 内容 |
| --- | --- |
| `<包根>\vs-plugins\` | 五个 DLL |
| `<包根>\vs-plugins\bin\<引擎>\` | 引擎包（`dlss45` / `xessfg` / `vfg` / `fsr4`） |
| `<包根>\vs-plugins\anr\` | ANR 引擎包（`nr_fg.ini` 必须在本目录；release 附件已带） |
| `<包根>\portable_config\vs\` | `MEMC_DLSSG_NV.vpy` 等五个脚本 |

引擎包也可以与 DLL 同级平铺（`vs-plugins\dlss45\`），插件两种都会找；脚本按
「`vs-plugins\bin\<引擎>` → `vs-plugins\<引擎>`」逐个探测，找到就作为 `proxy_dir` 传给插件。

> [!IMPORTANT]
> `vs-plugins\` **不是** VapourSynth 的自动加载路径（只有 `Lib\site-packages\vapoursynth\plugins\**` 里的才会被自动加载）。
> 五个脚本走 `FRAMEGEN_VPY` → `VPY_LOAD_PLUGIN`：`core.<ns>` 不存在时按
> 包根 `vs-plugins\` → 脚本旁 `..\..\vs-plugins\` → `..\vs-plugins\` → 脚本同目录 → 开发树 `vs-dlssg\bin\`
> 依次 `core.std.LoadPlugin`，所以放在 `vs-plugins\` 有效；自己拼 vpy 时也要显式加载，
> 或者干脆把 DLL 放进自动加载目录。五个插件在 VS R82（API 4）上实测均可加载。

`dlss45` / `xessfg` / `vfg` / `fsr4` / `anr` 都随发行 zip 提供，`vfg` / `fsr4` 目录内带各自
`licenses\`；`anr` 包来自游戏随附的私有运行时，包内没有 LICENSE/NOTICE，随附件分发与再分发
请自行确认授权。源码仓库本身仍不保存这些二进制，见 [[5_许可与第三方]]。

## 2. 环境要求

| 项目 | 要求 |
| --- | --- |
| VapourSynth | R74+ |
| 显卡驱动 | 真实 `_nvngx.dll` 在 DriverStore，NGX loader 自己会找，**不要拷进项目** |
| 日志目录 | `dlss45\dlssg_sm86\logs\` 必须预先存在，否则零日志静默失败 |
| 代理 | 跑 DLSS-G / XeSS-FG 时进程要能从引擎包目录拉起 `version.dll`；VFG 不需要额外代理 |
| 显存 | 1080p 2× 约 1–2 GB 富余（VFG 默认 medium 整套模型约 0.7 GB，high 1.4 GB）；4K high 8× 实占约 1.6 GB，10 GB 卡可行 |

## 3. 用脚本（开箱方式）

五个脚本只写用户选项（约 40 行），主流程在 `k7sfunc.mod_vpy.FRAMEGEN_VPY` 里。

| 脚本 | 引擎 | 倍率 | 额外选项 |
| --- | --- | --- | --- |
| `MEMC_DLSSG_NV.vpy` | DLSS-G | 1-6 | <kbd>Preset</kbd>（`a` 默认 / `c` FG Lite）、<kbd>Sr</kbd> / <kbd>Sr_Order</kbd> / <kbd>Sr_Sharp</kbd> / <kbd>Sr_Preset</kbd>（超分） |
| `MEMC_XESSFG_NV.vpy` | XeSS-FG | 2-4 | — |
| `MEMC_VFG_NV.vpy` | VFG | 2-8 | <kbd>Mode</kbd>（`0` low / `1` medium 默认 / `2` high）、<kbd>Dup</kbd>（节奏阈值） |
| `MEMC_FSR4.vpy` | FSR4 | 2 | <kbd>Camera</kbd>（像素/帧，`0` 关闭） |
| `MEMC_ANR.vpy` | ANR | 2-6 | <kbd>Proxy</kbd>（引擎包目录，空按 `vs-plugins\anr`） |

公共选项：<kbd>Multi</kbd> / <kbd>Scene</kbd> / <kbd>Dup</kbd> / <kbd>Gpu</kbd> / <kbd>Pre_H</kbd> / <kbd>Log</kbd> / <kbd>Stats</kbd>。
`Pre_H` 是预缩后的高度（`0` 不缩），在补帧前先等比缩小，省显存。

GPU 上下载的收敛（`Resident` 开关、vpy 显式链写法与退化规则）见 [[4_FrameGen_GPU驻留]]。
`Scene` 是切镜阈值（默认 `0.12`），`Dup` 是节奏阈值（默认 `0.005`），两者都是 0–1、`0` 关闭，判据见下节。
`Log` 每帧往 stderr 打一行耗时；`Stats` 每 0.5 s 写 `<脚本>.k7f-stats.json`，参数面板的「耗时显示」把它画在 OSD 上方。
<kbd>Mode</kbd> 只有 VFG 有（`mode=0/1/2`，默认 `1` medium）：medium 与 high 的画质只差 0.4 dB PSNR-Y，
显存却从整套 1.4 GB 降到 0.7 GB；1080p 每输出帧实测 medium 约 3 ms、high 约 5–6 ms
（单 context + batch；早期未批处理口径 high 会到 16 ms 级）。

### 切镜 / 节奏 / 耗时

- **切镜（`scene`）**：两帧亮度的**梯度方向直方图**（HOG）距离，与亮度无关，所以闪光、曝光跳变不会误判；
  默认 `0.12`，快节奏素材可调到 `0.15`–`0.2`，`0` 关闭。判到切镜时整对 hold、不生成中间帧。
- **节奏（`cadence`，即脚本里的 `Dup`）**：一拍二 / 一拍三检测，组内重复帧不再单独插值，
  而是用「组首 → 组后第一张」拉长插值区间、每位置复制 k 次，帧数与时长不变。
  默认 `0.005`，与离线 `DEDUP` 模块同口径；插件只复制、不删帧，所以能在 mpv 播放链里用。
  驻留（`Resident>0`）时由 `k7f.GPU_CADENCE` 在显存上打组标记并关掉插件旧内建去重，
  `Dup` 这时候作为 `cadence_threshold` 传给 `GPU_CADENCE`；`Resident=0` 时同一个 `Dup`
  由插件内建的 cadence 检测使用，旧的 `duplicate_threshold` 保留为旧名。
- **`force8bit`**：让 GPU 回读按 8bit 打包（省一半带宽、更快）；8bit 源无感，10bit 源会掉精度。
  `MEMC_*.vpy` 没有这个选项，要用 `user-data="force8bit=1"` 或环境变量 `<NS>_FORCE8BIT=1`。
- **`stats`**：构图各阶段耗时（一次性）与逐帧延迟（`avg`/`p50`/`p90`/`fps`/在飞帧数/切镜数）写到
  `<脚本>.k7f-stats.json`；`k7f_vpypar.lua` 每秒读一次，画在 OSC 上方。关掉就不写。

### DLSS 超分（`Sr` / `Sr_Order` / `Sr_Sharpness` / `Sr_Preset`，仅 DLSS-G）

<kbd>Sr</kbd> 是超分目标，空串表示不超分；<kbd>Sr_Order</kbd> 决定超分与插帧的先后；
<kbd>Sr_Sharpness</kbd> 是 DLSS 自带的对比度自适应锐化；
<kbd>Sr_Preset</kbd> 是引擎包 `[SuperResolution]` 的内核预设（`K` / `M` / `L`，默认 `K`）。

`Sr` 是**上限**写法：模块按源宽高比自动缩放，不拉伸。

| 写法 | 例子 | 说明 |
| --- | --- | --- |
| 高度（默认） | `1080` = `h:1080` | 限高，宽按源比例折算并取偶 |
| 单轴上限 | `w:1920` | 只限一轴，另一轴跟随源比例 |
| 两轴上限 | `h:1080,w:1920` | **先到达的那个轴停住**，另一轴跟随源比例 |
| 绝对尺寸 | `1920x1080`、`1920 1080` | 直接指定宽高（同样按上限取 `min`） |
| 相对倍率 | `2x`、`1.5x`（`2`、`1.5` 也行） | 按源尺寸等比放大 |
| 只要锐化 | `dlaa`（或留空配合锐化） | **DLAA**：不放大，在源尺寸上跑 SR + 锐化 |

- 目标不大于源时**自动跳过**、按纯补帧跑，不报错——换片源后旧目标不会让整条链失败。
- `Multi=1` 表示「只超分不插帧」：必须给 `Sr`（`1080`、`dlaa` 都行），且不能给 `Sr_Order`；不给 `Multi` 时只给 `Sr` 按 `multi=1` 处理。
- `Sr_Order=1`（默认）先补帧再超分：补帧在源尺寸做，交付帧（含生成帧）逐张放大；
  `Sr_Order=0` 先超分再补帧：每源帧先放大、补帧在目标尺寸上做（零拷贝，边缘/运动矢量更准，但 SR 历史被插出来的帧打断）。
- `Sr_Sharpness`：`0`（默认）= 运行时默认，不会注入；`-1..1`，越界钳回。无目标（`dlaa`）时只有这一项生效。
- `Sr_Preset`：`K`（默认）= DLSS 4.5 原厂预设；`M` = INT8 精度档（旧版固定的那一档）；
  `L` = INT8 性能档。大小写不敏感。插件在装载代理前把引擎包的 `[SuperResolution] Mode` 写成
  `<预设>-INT8`，用完回滚，所以它是**会话级**设置；没开 `Sr` 也能先写，等真正超分 / DLAA 时才生效。
  换档要重建滤镜，播放中改 `Sr_Preset` 同样需要重启 mpv 才稳妥。
- 超分只支持 `RGBS` 输入（插件限制），模块会自动转，输出回到目标尺寸的 `YUV420P10`。
- 换 `Sr` / 目标尺寸 / 像素布局时宿主**重建会话**（不拒绝，2026-12-12 起），不必重启进程。
- 右键菜单的「DLSS 超分」只放关闭 / 1080 / 1440 / 限高限宽 / 2×；「仅超分」「DLAA」「顺序」「锐化」在「设置 (&V)」参数面板里改。

```text
vf set vapoursynth="~~/vs/MEMC_DLSSG_NV.vpy"
```

调试时可临时用环境变量覆盖，不必改文件：
`VDLSSG_MULTI` / `VDLSSG_SCENE` / `VDLSSG_DUPLICATE` / `VDLSSG_PRESET` / `VDLSSG_SR` / `VDLSSG_SR_ORDER` / `VDLSSG_SR_SHARPNESS` / `VDLSSG_SR_PRESET` / `VDLSSG_FORCE8BIT` / `VDLSSG_PRE_H` / `VDLSSG_LOG` / `VDLSSG_STATS`
（其余引擎同名换前缀：`VXESSFG_*`、`VVFG_*`、`VFSR4_*`、`VANR_*`；VFG 的档位就是 `VVFG_MODE=0|1|2`）。
ANR 的引擎包路径可用 `VANR_PROXY_DIR` 或 `user-data="proxy_dir=…"` 指定，缺省是 DLL 同级的 `anr` 目录。
再高一级是 `user-data`：`vf set vapoursynth="~~/vs/MEMC_DLSSG_NV.vpy":user-data="multi=4;scene=0.18;sr=2x"`，
优先级为 脚本字面量 < 环境变量 < `user-data`。

### 原生滤镜（playkit）

除了 VS 插件链，还接了一条 mpv 原生 `playkit` 滤镜（D3D11 零拷贝），只有 DLSS-G（`multi` 上限 6）与
VFG（上限 8）两个引擎。倍数与 `cut` / `dup` / `mode` / `log` 由 `k7f_multi.lua` 统一注入并落盘
（`~~/_cache/k7f_multi.json`）；这些参数只在滤镜创建时读取，改动会重建一次滤镜。
原生滤镜没有 DLSS 超分，也不写 `stats` 耗时文件——这两项只有 VS 插件链有。

## 4. 用模块（写进自己的 vpy）

```python
import vapoursynth as vs
from vapoursynth import core
import k7sfunc as k7f

clip = video_in
clip = k7f.DLSSG_NV(clip, multi=2, scene_threshold=0.12, fps_in=float(container_fps))
clip.set_output()
```

带超分时多给两个参数（`multi=1` 表示只超分、不插帧）：

```python
clip = k7f.DLSSG_NV(clip, multi=2, sr="h:1080,w:1920", fps_in=float(container_fps))
clip = k7f.DLSSG_NV(clip, multi=1, sr="2x", fps_in=float(container_fps))   # 只超分
clip = k7f.DLSSG_NV(clip, multi=1, sr="2x", sr_preset="M", fps_in=float(container_fps))  # INT8 精度档
```

模块内部做的事（省掉样板）：

1. 校验 `input` / `multi` / `scene_threshold` / `log`，缺插件直接报 `缺失插件`；
2. 转 `RGBS`（`matrix_in_s="709"`），调用 `core.<引擎>.FrameGen(...)`；
3. 回到源像素格式（按源 `_ColorRange` 选 limited/full）；
4. `core.std.AssumeFPS(fpsnum=fps_in*multi, fpsden=1e6)` —— 不这么做会播成慢动作。

> 第 2 步是算子层的做法（保证任何输入都能用）。mpv 脚本不走它，而是 `FRAMEGEN_VPY`：
> YUV 帧直通进引擎，省掉两趟全分辨率转换；只有 RGB 源才转回 `YUV420P10`。自己写 vpy 处理
> mpv 的 YUV 帧时，优先用 `FRAMEGEN_VPY`。

## 5. 插件参数（宿主透传）

| 参数 | 缺省 | 说明 |
| --- | --- | --- |
| `multi` | 2 | 每对相邻帧插 `multi-1` 张；VFG 单对上限 8 |
| `scene_threshold` | 0.12 | 切镜阈值：两帧亮度梯度方向直方图（HOG）距离，与亮度无关；`0` 关闭。旧版是 8 采样平均绝对差，旧值 0.15/0.25 已不适用 |
| `duplicate_threshold` | 0.005 | 旧内建重复帧阈值：32px 块内亮度最大差低于它就整组复制、跳过引擎；`0` 关闭。驻留时该路径被 `GPU_CADENCE` 的节奏组取代（`cadence_threshold` 同口径） |
| `cadence_threshold` | 0.005 | 节奏阈值：`GPU_CADENCE` 用同口径的块差把连续重复帧并成一拍二 / 一拍三，插件按组插值；`0` 关闭 |
| `force8bit` | 0 | GPU 回读强制 8bit 打包（省带宽、更快）；10bit 源掉精度。仅 `FRAMEGEN_VPY` 透传 |
| `preset` | 无 | 仅 DLSS-G：`a` 默认模型、`c` FG Lite（每生成帧 GPU 时间少约 13%，HUD/遮挡边缘略软）。插件进程内固定，换档要重建滤镜；跑过 `c` 后引擎包里的 `dlssg_sm86.ini` 会停在 C |
| `sr` | 无 | 仅 DLSS-G：超分**上限**（`2160` = `h:2160` 只限高 / `w:1920` 只限宽 / `h:1080,w:1920` 两轴取先到的 / `2x` 倍率 / `dlaa`），模块按源比例自动缩放、不拉伸；目标两轴都不大于源时自动转 DLAA（只做 SR + 锐化，不放大）；`multi=1` 时只超分、不插帧 |
| `sr_order` | 1 | 仅 DLSS-G：**默认 `1`** 先补帧再超分（插帧在源尺寸、逐帧放大）、`0` 先超分再补帧（补帧在目标尺寸、零拷贝）；`multi=1`（只超分）时不能给 |
| `sr_sharpness` | 0 | 仅 DLSS-G：`-1..1` 钳制；`0` 不注入。`sr=dlaa` 时也可单用 |
| `sr_preset` | K | 仅 DLSS-G：引擎包 `[SuperResolution]` 的内核预设，`K` = DLSS 4.5 原厂默认 / `M` = INT8 精度档（旧版固定选择）/ `L` = INT8 性能档；大小写不敏感。插件装载代理前写 `Mode = <预设>-INT8`、用完回滚，是会话级设置；没有 `sr` 也能先写，真正超分 / DLAA 时才生效。需要 vs-fg v0.4.0 及以上 |
| `proxy_dir` | `<DLL 目录>\<引擎>` | 引擎包目录 |
| `gpu` | 自动 | DXGI 适配器序号；不填跟随代理 install 记录里的 `selected_luid` |
| `camera` | 0 | 仅 DLSS-G 有意义（0/1/2/3）；FSR4 是「像素/帧 的相机速度」；XeSS / VFG 忽略 |
| `mode` | 1 | 仅 VFG：`0` low / `1` medium / `2` high。medium 与 high 差 0.4 dB PSNR-Y、显存减半（0.7 对 1.4 GB）；越界钳回 0–2。其它引擎给了会直接报错 |
| `pre_h` | 0 | 预缩高度：补帧前先等比缩小到该高度（宽按比例取偶），`0` 不缩。省显存，代价是成片分辨率降低 |
| `model` | 4.14 | 仅 RIFE（vaji）：模型名（`4.6` / `4.7` / `4.14` / `4.25lite` / `4.26` / `4.26heavy` 等，随 vsmlrt 版本） |
| `ensemble` | 0 | 仅 RIFE：用双模型平均，运动更稳、耗时约翻倍 |
| `backend` | auto | 仅 RIFE：`auto` / `trt` / `trt_rtx` / `vsmlrt`；`trt_rtx` 是 TensorRT-RTX 后端 |
| `log` | 0 | 每帧向 stderr 打一行毫秒数 |
| `stats` | 0 | 每 0.5 s 写 `<脚本>.k7f-stats.json`（阶段耗时 + 逐帧延迟），OSD 耗时行读它；仅 `FRAMEGEN_VPY` |
| `mv` | 无 | 可选光流剪辑；实测运行库基本不用，可以不给 |

输出帧属性（五个插件同名）：`_DLSSGGenerated`、`_DLSSGFallback`、`_DLSSGSceneCut`、`_DLSSGMultiFrameIndex`。
`_DLSSGFallback` 取 `0` 正常 / `1` 切镜 / `2` 抑制（含杜比视界旁路）/ `3` 片尾 / `4` 重复帧。
驻留时 `GPU_CADENCE` 另写 `_CadenceStart` / `_CadenceRun`（`1` 不在组内，`2/3` 一拍二 / 一拍三）；
去重此时由节奏组承担，`_DLSSGDuplicate` 恒为 `0`。调试叠加见 [[4_FrameGen_GPU驻留]] 第 9 节。

## 6. 硬约束

1. 算子（`DLSSG_NV` 等）只接受 `RGBS`（内部会转）；`FRAMEGEN_VPY` 直接收 YUV，只有 RGB 源才转 `YUV420P10`。打开 `sr` 时例外：插件只收 `RGBS`，源会先转 `RGBS`，输出再回到目标尺寸的 `YUV420P10`。
2. **单进程只有一套会话形状**：换分辨率、开关 `sr`、换 `sr` 目标 / `sr_sharpness` / `sr_preset` 时，插件按新参数**重建会话**（不拒绝），不需要重启进程。`sr_preset` 要改引擎包 ini，代理已装载时只能在下次构建生效。
3. 插件不改 fps 只改帧数，必须 `AssumeFPS`（模块已做）。`multi=1`（只超分）不插帧，帧率不变。
4. NGX 每进程只初始化一次：`vdlssg` 与 `vxessfg` 不能同进程。
5. **HDR**：DLSS-G / XeSS-FG 在 HDR10（PQ/HLG）输入上按**线性光**插值（上传时解码、回读时再编码），
   SDR 与其它色彩空间仍按码值域处理，不需要先 tonemap；杜比视界整段旁路（`fallback=2`，不生成中间帧）；
   VFG 仍在码值域插值；HDR10+ 动态元数据只复制相邻源帧、不插值。细节与实测见 [[4_FrameGen_基准与FAQ]]。

## 7. 怎么验证装好了

```bat
python vs-dlssg\test\smoke.py 640 360 5 6          :: 默认找 ..\bin\dlss45
python vs-dlssg\test\all_engines.py                :: 四引擎各起一个子进程
```

`smoke.py` 绕过 VapourSynth 直接调插件，能区分「引擎包坏了」和「宿主接错了」。
mpv 里挂上脚本后，滤镜链应显示 `vapoursynth [file=~~/vs/MEMC_DLSSG_NV.vpy]`，帧率如实翻倍。
