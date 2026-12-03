**当前文档对应的版本 1.9.0+pre.10（fork: [o5-null/K7sfunc](https://github.com/o5-null/K7sfunc)）**

# K7SFUNC（增量部分）

上游的模块说明、参数与依赖见 **[hooke007/mpv_PlayKit wiki › 3_K7sfunc](https://github.com/hooke007/mpv_PlayKit/wiki/3_K7sfunc)**。
本页只写本 fork 新增/改动的内容。

## 0. 本 fork 的改动

| 范围 | 改动 |
| --- | --- |
| `src/k7sfunc/__init__.py` | 版本号 `1.9.0+pre.N`；导出 `mod_playkit`、`mod_memc`、`mod_vpy` 的新模块 |
| `src/k7sfunc/mod_playkit.py` | 预设层：`PLAYKIT_RUN(...)` 一句话套用组合；`PLAYKIT_PRESETS` = `auto,upscale,memc,denoise,deband,clean,anime,live` |
| `src/k7sfunc/mod_memc.py` | **纯追加** 五个帧生成模块：`DLSSG_NV` / `XESSFG_NV` / `VFG_NV` / `FSR4` / `ANR`（内部共用 `FRAMEGEN_HUB`） |
| `src/k7sfunc/mod_vpy.py` | vpy 宿主层：`FRAMEGEN_VPY` 一次调用完成参数解析/钳制、插件定位、预缩、`FrameGen`、帧率兜底与 OSD 上报；另导出 `VPY_PARSE_USER_DATA` / `VPY_GET` / `VPY_LOAD_PLUGIN` / `VPY_PUBLISH`。`pre.10` 起 `vvfg` 多认一个 `mode`（模型档位）；`vdlssg` 增加 `sr` / `sr_order`（DLSS 超分，`multi=1` 为只超分） |
| `mpv/portable_config/vs/` | 新增五个现成脚本：`MEMC_DLSSG_NV.vpy` / `MEMC_XESSFG_NV.vpy` / `MEMC_VFG_NV.vpy` / `MEMC_FSR4.vpy` / `MEMC_ANR.vpy`（只留用户选项，约 40 行） |

新增模块依赖外部 VS 插件（[vs-framegen](https://github.com/o5-null/vs-framegen)），**不在 pip 包里**：
插件 DLL 与引擎包由 mpv 包（mpv-lazy / mpv-playkit）的拓展包提供，见 [[4_FrameGen]]。

## 运动补偿 · 帧生成

> 这五个模块用的是「游戏帧生成」引擎，不是光流插值：它们读两帧、直接在中间生成帧，
> 优点是极快（DLSS-G 1080p 单帧约 1 ms），缺点是静态细节偏软、对字幕/UI 的处理取决于引擎。
> 各引擎的吞吐与质量对比见 [[4_FrameGen_基准与FAQ]]。

***

### DLSSG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vdlssg.dll` + `dlss45` 引擎包）

```python
DLSSG_NV(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False, sr=None, sr_order=0)
```

用 NVIDIA DLSS Frame Generation 生成中间帧，补到固定整数倍；同一条链路也可只做超分（`multi=1` + `sr`）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `1`\|`2`\|`3`\|`4`\|`5`\|`6` | 帧率倍数，每对相邻帧插 `multi-1` 张；`1` = 只超分不插帧（必须同时给 `sr`） |
| <kbd>scene_threshold</kbd> | 浮点 | 切镜阈值，`0` 关闭；快节奏素材 `0.25`–`0.35` |
| <kbd>camera</kbd> | `0`\|`1`\|`2`\|`3` | 相机类型：默认 / 第一人称 / 第三人称 / 工具 |
| <kbd>sr</kbd> | 字符串 | 超分目标：`2x` / `1.5x` / `1080p` / `4k` / `1920x1080`；`None` 不超分。只放大，目标必须大于源 |
| <kbd>sr_order</kbd> | `0`\|`1` | `0` 先超分再插帧（零拷贝，默认）；`1` 先插帧再超分；`multi=1` 时不能给 |
| <kbd>fps_in</kbd> | 浮点 | 源帧率，用于换算输出帧率 |
| <kbd>gpu</kbd> | 整数 | 显卡序号（DXGI 适配器），不填跟随引擎包代理选中的卡 |
| <kbd>proxy_dir</kbd> | 字符串 | 引擎包目录，不填按插件默认位置查找 |
| <kbd>log</kbd> | `True`\|`False` | 每帧向 stderr 打一行耗时 |

> [!NOTE]
> 1080p 用 `6`，1440p 用 `3`–`4`，4K 只用 `2`（4K 6× 单帧 22 ms 级且会爆显存）。
> 引擎包（DLSS 4.5 / 310.9.16 + sm_86 解锁代理）缺了只有原版 4× 上限。
> 超分只支持 `RGBS` 输入（模块自动转），输出尺寸为 `sr` 目标；超分目标是进程级固定的，换目标要重启进程。

***

### XESSFG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vxessfg.dll` + `xessfg` 引擎包）

```python
XESSFG_NV(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 Intel XeSS-FG 生成中间帧，补到固定整数倍。参数含义同 [DLSSG_NV](#dlssg_nv)，区别只有倍率被限制为 **2×**（<kbd>camera</kbd> 对本引擎无效）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `2` | 帧率倍数（sm_86 上 3×/4× 会触发 `0xe0d55001` 引擎自杀，只放行 2×） |

> [!NOTE]
> `vdlssg` 与 `vxessfg` 不能在同一进程里同时用：NGX 每进程只能初始化一次，第二个必失败。

***

### VFG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vvfg.dll` + `vfg` 引擎包）

```python
VFG_NV(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False, mode=1)
```

用 NVIDIA Video Frame Generation 生成中间帧，补到固定整数倍。参数含义同 [DLSSG_NV](#dlssg_nv)，区别只有倍率上限与显存代价（<kbd>camera</kbd> 对本引擎无效）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `2`–`8` | 帧率倍数；8× 是单对帧的硬上限 |
| <kbd>mode</kbd> | `1` | 模型档位：`0` low / `1` medium / `2` high。medium 与 high 的 PSNR-Y 只差 0.4 dB，速度却快一倍多，显存也从整套 1.4 GB 降到 0.7 GB；越界钳回 0–2 |

> [!NOTE]
> 单个 CUDA context 连续出帧：medium 档 1080p 整套模型约 0.7 GB、首次加载 1.5–2.5 秒（high 档 1.4 GB / 0.5–0.7 秒）；2-8× 在 10 GB 卡上均可行，4K 8× 显存约 1.6 GB 占用、但吞吐受 GPU 限制。
> 引擎包（NVIDIA Video Effects SDK 运行时）随 release 附件提供（`vs-plugins\vfg`），单独分发时注意 SDK 条款。

***

### FSR4

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vfsr4.dll` + `fsr4` 引擎包）

```python
FSR4(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 AMD FidelityFX Frame Generation（FSR4）补帧，**固定 2 倍**。

||||
|:---|:---|:---|
| <kbd>camera</kbd> | 整数 | 按该速度（像素/帧）在运动矢量上叠加"相机运动"，`0` 为禁用 |

> [!NOTE]
> 走 D3D12 后备缓冲 + Vulkan（vkd3d）共享纹理，引擎包缺失时报 `bin\fsr4 not found`；
> 速度与画质在 sm_86 上都不如同门的 DLSS-G。

***

### ANR

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vanr.dll` + `anr` 引擎包，随 release 附件）

```python
ANR(input=?, multi=2, scene_threshold=0.12, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 Apex Neural Rendering 的 OptiScaler 提供者补帧，**2-6 倍**（`nr_fg.ini` 的 `max_generated=5`）。

||||
|:---|:---|:---|
| <kbd>proxy_dir</kbd> | 字符串 | ANR 引擎包目录，空则按 `vanr.dll` 同级的 `anr\` |

> [!NOTE]
> 引擎包的上游授权不明确（包内无 LICENSE/NOTICE）：release 附件带了 `vs-plugins\anr\`，再分发自行确认授权；
> 自己装时把 ANR 安装目录整份放进 `vs-plugins\anr\`，`nr_fg.ini` 必须在这个目录里；
> 缺件时报 `vanr: no Apex Neural Rendering provider under …`。
> 最小分辨率 640×360；只有 VS 插件，**没有原生滤镜**（不参与 `k7f_multi` 的 playkit 链）。

## 运动补偿 · 帧生成（mpv 脚本宿主）

`FRAMEGEN_VPY` 是给 mpv 脚本用的宿主：五个 `MEMC_*.vpy` 只写用户选项，末尾一次调用，
参数解析、插件定位、预缩、引擎调用、帧率兜底和 OSD 上报都在包里。

```python
FRAMEGEN_VPY(input, script_file, *, engine, fps_in, user_data=None,
             multi=2, scene=0.12, camera=0, preset=None, sr=None, sr_order=0,
             pre_h=0, gpu=None, proxy_dir="", log=False, mode=1)
```

||||
|:---|:---|:---|
| <kbd>engine</kbd> | `vdlssg`\|`vxessfg`\|`vvfg`\|`vfsr4`\|`vanr` | 用哪个引擎，同时决定读哪些键 |
| <kbd>script_file</kbd> | 字符串 | 传 `__file__`：用于找插件、决定 `<脚本>.k7f.json` 的位置 |
| <kbd>user_data</kbd> | 字符串 | 传 `globals().get("user_data")`，即 mpv 的 `user-data` |

其余关键字参数（`multi` / `scene` / `camera` / `preset` / `sr` / `sr_order` / `pre_h` / `gpu` / `proxy_dir` / `log` / `mode`）就是脚本里的默认值，
每个引擎只读自己支持的键：FSR4 固定 2×（没有 `multi` 通道）、XeSS-FG 与 VFG 没有 `preset`、
只有 FSR4 的 `camera` 是「像素/帧」的相机速度，只有 VFG 有 `mode`（`0` low / `1` medium / `2` high），
只有 DLSS-G 有 `sr` / `sr_order`（超分；`multi=1` 表示只超分，此时必须给 `sr`，`sr_order` 不传），
`proxy_dir` 目前只传给 ANR（普通引擎仍按约定目录自动探测）。
`mode=0` 是合法取值，`user-data="mode=0"` 与 `VVFG_MODE=0` 都能生效。

取值优先级 **脚本字面量 < 环境变量 `<NS>_<KEY>`（如 `VDLSSG_MULTI=4`）< `user-data`**，
之后按引擎允许表再钳一次（`multi` 见上表、`scene` 0–1、其余下限 0），非法值只提示一次。

与 `DLSSG_NV` 这类算子的区别：

- **YUV 直通**：mpv 给的 YUV 帧直接进引擎，不再两趟全分辨率 `RGBS` 往返；只有 RGB 源才转回 `YUV420P10`（709）。打开 `sr` 时例外：SR 只收 `RGBS`，源会先转 `RGBS`，输出再回到目标尺寸的 `YUV420P10`。
- **预缩**：`pre_h` 指定预缩后的高度（等比、宽取偶），先缩再补帧，省显存也更快。
- **插件定位**：`VPY_LOAD_PLUGIN` 在 `core.<ns>` 缺失时依次找 包根 `vs-plugins/`、脚本旁 `../`、`../../`、同目录、开发树 `vs-dlssg/bin/`。
- **上行报告**：把实际生效的参数写到 `<脚本>.k7f.json`，`k7f_vpypar.lua` 轮询显示在 OSD。

***

## 示例

写自己的 vpy 时用算子：

```python
import k7sfunc as k7f

clip = k7f.FMT_CTRL(video_in, fmt_pix=1)
clip = k7f.DLSSG_NV(clip, multi=2, fps_in=container_fps)
clip.set_output()
```

用现成脚本（用户选项写在文件头，逻辑走 `FRAMEGEN_VPY`）：

```text
vf set vapoursynth="~~/vs/MEMC_DLSSG_NV.vpy"
```

也可以直接抄成自己的脚本，选项块照旧，只改一行调用：

```python
import k7sfunc as k7f

Multi = 3
Scene = 0.25
Pre_H = 0

out = k7f.FRAMEGEN_VPY(
	video_in, __file__, engine="vdlssg", fps_in=container_fps,
	user_data=globals().get("user_data"),
	multi=Multi, scene=Scene, pre_h=Pre_H,
)
out.set_output()
```
