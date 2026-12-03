# 4_FrameGen · 插件与部署

`DLSSG_NV` / `XESSFG_NV` / `VFG_NV` / `FSR4` / `ANR` 的底层是 [vs-framegen](https://github.com/o5-null/vs-framegen)：
一份源码编出五个 VS 插件 DLL，一个引擎一个插件；引擎包（第三方运行时）单独放置。

| DLL | 引擎 | 后端 | 引擎包 | 倍率 |
| --- | --- | --- | --- | --- |
| `vdlssg.dll` | DLSS-G（DLSS 4.5，sm_86 解锁） | D3D12 + NGX | `dlss45` | 2×–6×（`multi=1` 为只超分） |
| `vxessfg.dll` | XeSS-FG | D3D12 + NGX | `xessfg` | 2×（sm_86 上更高倍率会崩） |
| `vvfg.dll` | VFG（NVIDIA Video Frame Generation） | CUDA | `vfg` | 2×–8× |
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
| `MEMC_DLSSG_NV.vpy` | DLSS-G | 1-6 | <kbd>Preset</kbd>（`a` 默认 / `c` FG Lite）、<kbd>Sr</kbd> / <kbd>Sr_Order</kbd>（超分） |
| `MEMC_XESSFG_NV.vpy` | XeSS-FG | 2 | — |
| `MEMC_VFG_NV.vpy` | VFG | 2-8 | <kbd>Mode</kbd>（`0` low / `1` medium 默认 / `2` high） |
| `MEMC_FSR4.vpy` | FSR4 | 2 | <kbd>Camera</kbd>（像素/帧，`0` 关闭） |
| `MEMC_ANR.vpy` | ANR | 2-6 | <kbd>Proxy</kbd>（引擎包目录，空按 `vs-plugins\anr`） |

公共选项：<kbd>Multi</kbd> / <kbd>Scene</kbd> / <kbd>Gpu</kbd> / <kbd>Pre_H</kbd> / <kbd>Log</kbd>。
`Pre_H` 是预缩后的高度（`0` 不缩），在补帧前先等比缩小，省显存。
<kbd>Mode</kbd> 只有 VFG 有（`mode=0/1/2`，默认 `1` medium）：medium 与 high 的画质只差 0.4 dB PSNR-Y，
速度却快一倍多（1080p 每张内插约 3 ms 对约 30 ms），显存也从整套 1.4 GB 降到 0.7 GB。

### DLSS 超分（`Sr` / `Sr_Order`，仅 DLSS-G）

<kbd>Sr</kbd> 是超分目标，空串表示不超分；<kbd>Sr_Order</kbd> 决定超分与插帧的先后。

| 写法 | 例子 | 说明 |
| --- | --- | --- |
| 相对倍率 | `2x`、`1.5x`（`2`、`1.5` 也行） | 按源尺寸等比放大，宽高取偶 |
| 高度档 | `1080p`、`1440p`、`2160p`、`4k`、`8k` | 按高度等比放大 |
| 绝对尺寸 | `1920x1080`、`1920 1080` | 直接指定目标宽高 |

- 超分**只放大**：目标必须大于源，等于或小于源都直接报错；插件只收绝对像素，`2x` / `1080p` 由模块按源尺寸折算。
- `Multi=1` 表示「只超分不插帧」：必须给 `Sr`，且不能给 `Sr_Order`（没有插帧，顺序无意义）。
- `Sr_Order=0`（默认）先超分再插帧，引擎在目标尺寸上工作、零拷贝；`1` 先插帧再超分，插帧在源尺寸、逐帧放大，更省显存但慢。
- 超分只支持 `RGBS` 输入（插件限制），模块会自动转，输出回到目标尺寸的 `YUV420P10`。
- 超分目标是进程级固定的：换目标尺寸或开关超分要重启 mpv，同一进程里反复换会复用旧会话。
- 右键菜单的「DLSS 超分」只放关闭与 1.5×/2×；「仅超分」与顺序在「设置 (&V)」参数面板里改。

```text
vf set vapoursynth="~~/vs/MEMC_DLSSG_NV.vpy"
```

调试时可临时用环境变量覆盖，不必改文件：
`VDLSSG_MULTI` / `VDLSSG_SCENE` / `VDLSSG_PRESET` / `VDLSSG_SR` / `VDLSSG_SR_ORDER` / `VDLSSG_PRE_H` / `VDLSSG_LOG`
（其余引擎同名换前缀：`VXESSFG_*`、`VVFG_*`、`VFSR4_*`、`VANR_*`；VFG 的档位就是 `VVFG_MODE=0|1|2`）。
ANR 的引擎包路径可用 `VANR_PROXY_DIR` 或 `user-data="proxy_dir=…"` 指定，缺省是 DLL 同级的 `anr` 目录。
再高一级是 `user-data`：`vf set vapoursynth="~~/vs/MEMC_DLSSG_NV.vpy":user-data="multi=4;scene=0.35;sr=2x"`，
优先级为 脚本字面量 < 环境变量 < `user-data`。

## 4. 用模块（写进自己的 vpy）

```python
import vapoursynth as vs
from vapoursynth import core
import k7sfunc as k7f

clip = video_in
clip = k7f.DLSSG_NV(clip, multi=2, scene_threshold=0.25, fps_in=float(container_fps))
clip.set_output()
```

带超分时多给两个参数（`multi=1` 表示只超分、不插帧）：

```python
clip = k7f.DLSSG_NV(clip, multi=2, sr="1080p", sr_order=0, fps_in=float(container_fps))
clip = k7f.DLSSG_NV(clip, multi=1, sr="2x", fps_in=float(container_fps))   # 只超分
```

模块内部做的事（省掉样板）：

1. 校验 `input` / `multi` / `scene_threshold` / `log`，缺插件直接报 `缺失插件`；
2. 转 `RGBS`（`matrix_in_s="709"`），调用 `core.<引擎>.FrameGen(...)`；
3. 回到源像素格式（按源 `_ColorRange` 选 limited/full）；
4. `core.std.AssumeFPS(fpsnum=fps_in*multi, fpsden=1e6)` —— 不这么做会播成慢动作。

> 第 2 步是算子层的做法（保证任何输入都能用）。mpv 脚本不走它，而是 `FRAMEGEN_VPY`：
> YUV 帧直通进引擎，省掉两趟全分辨率转换；只有 RGB 源才转回 `YUV420P10`。自己写 vpy 处理
> mpv 的 YUV 帧时，优先用 `FRAMEGEN_VPY`。

## 5. 插件参数（模块已透传）

| 参数 | 缺省 | 说明 |
| --- | --- | --- |
| `multi` | 2 | 每对相邻帧插 `multi-1` 张 |
| `scene_threshold` | 0.15（插件）/ 0.25（模块与脚本） | 三平面 8 采样平均绝对差超阈值判切镜、整对 hold；`0` 关闭 |
| `preset` | 无 | 仅 DLSS-G：`a` 默认模型、`c` FG Lite（每帧 GPU 时间少约 13%，HUD 边缘略软）。插件进程内固定，换档要重建滤镜；跑过 `c` 后引擎包里的 `dlssg_sm86.ini` 会停在 C |
| `sr` | 无 | 仅 DLSS-G：超分目标尺寸，插件只收绝对 `WxH`；`2x` / `1080p` 这类写法由模块/脚本折算 |
| `sr_order` | 0 | 仅 DLSS-G：`0` 先超分再插帧、`1` 先插帧再超分；`multi=1`（只超分）时不能给 |
| `proxy_dir` | `<DLL 目录>\<引擎>` | 引擎包目录 |
| `gpu` | 自动 | DXGI 适配器序号；不填跟随代理 install 记录里的 `selected_luid` |
| `camera` | 0 | 仅 DLSS-G 有意义（0/1/2/3）；FSR4 是「像素/帧 的相机速度」；XeSS / VFG 忽略 |
| `mode` | 1 | 仅 VFG：`0` low / `1` medium / `2` high。medium 与 high 差 0.4 dB PSNR-Y，但快一倍多、显存减半；越界钳回 0–2。其它引擎给了会直接报错 |
| `log` | 0 | 每帧向 stderr 打一行毫秒数 |
| `mv` | 无 | 可选光流剪辑；实测运行库基本不用，可以不给 |

输出帧属性（五个插件同名）：`_DLSSGGenerated`、`_DLSSGFallback`、`_DLSSGSceneCut`、`_DLSSGMultiFrameIndex`。

## 6. 硬约束

1. 算子（`DLSSG_NV` 等）只接受 `RGBS`（内部会转）；`FRAMEGEN_VPY` 直接收 YUV，只有 RGB 源才转 `YUV420P10`。打开 `sr` 时例外：插件只收 `RGBS`，源会先转 `RGBS`，输出再回到目标尺寸的 `YUV420P10`。
2. **单进程只一种帧尺寸**，换分辨率要重启进程；`sr` 的目标尺寸同样在进程内固定，开关超分或换目标也要重启。
3. 插件不改 fps 只改帧数，必须 `AssumeFPS`（模块已做）。`multi=1`（只超分）不插帧，帧率不变。
4. NGX 每进程只初始化一次：`vdlssg` 与 `vxessfg` 不能同进程。
5. 不做 HDR 色调映射：输出按 8/10 bit SDR 观感处理。

## 7. 怎么验证装好了

```bat
python vs-dlssg\test\smoke.py 640 360 5 6          :: 默认找 ..\bin\dlss45
python vs-dlssg\test\all_engines.py                :: 四引擎各起一个子进程
```

`smoke.py` 绕过 VapourSynth 直接调插件，能区分「引擎包坏了」和「宿主接错了」。
mpv 里挂上脚本后，滤镜链应显示 `vapoursynth [file=~~/vs/MEMC_DLSSG_NV.vpy]`，帧率如实翻倍。
