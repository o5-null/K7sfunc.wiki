**当前文档对应的版本 1.9.0+pre.14（fork: [o5-null/K7sfunc](https://github.com/o5-null/K7sfunc)）**

# K7SFUNC（增量部分）

上游的模块说明、参数与依赖见 **[hooke007/mpv_PlayKit wiki › 3_K7sfunc](https://github.com/hooke007/mpv_PlayKit/wiki/3_K7sfunc)**。
本页只写本 fork 新增/改动的内容。

## 0. 本 fork 的改动

| 范围 | 改动 |
| --- | --- |
| `src/k7sfunc/__init__.py` | 版本号 `1.9.0+pre.N`；导出 `mod_playkit`、`mod_memc`、`mod_vpy`、`mod_dedup` 的新模块 |
| `src/k7sfunc/mod_playkit.py` | 预设层：`PLAYKIT_RUN(...)` 一句话套用组合；`PLAYKIT_PRESETS` = `auto,upscale,memc,denoise,deband,clean,anime,live` |
| `src/k7sfunc/mod_memc.py` | **纯追加** 五个帧生成模块：`DLSSG_NV` / `XESSFG_NV` / `VFG_NV` / `FSR4` / `ANR`（内部共用 `FRAMEGEN_HUB`） |
| `src/k7sfunc/mod_dedup.py` | **新增** `DEDUP`：补帧前删重复帧（一拍二/一拍三源），仅离线 vspipe 路径可用 |
| `src/k7sfunc/mod_vpy.py` | vpy 宿主层：`FRAMEGEN_VPY` 一次调用完成参数解析/钳制、插件定位、预缩、`FrameGen`、帧率兜底与 OSD 上报；另导出 `VPY_PARSE_USER_DATA` / `VPY_GET` / `VPY_LOAD_PLUGIN` / `VPY_PUBLISH` / `VPY_DEBUG_OVERLAY`（帧右上角调试叠加：帧类型/切镜累计/节奏，背景色可配）。`pre.14` 起支持 `duplicate` / `force8bit` / `stats`；`vdlssg` 增加 `sr` / `sr_order` / `sr_sharpness` / `sr_preset`（DLSS 超分，`multi=1` 为只超分；`sr_preset` 需 vs-fg v0.4.0+），`vvfg` 增加 `mode`（模型档位） |
| `mpv/portable_config/vs/` | 新增五个现成脚本：`MEMC_DLSSG_NV.vpy` / `MEMC_XESSFG_NV.vpy` / `MEMC_VFG_NV.vpy` / `MEMC_FSR4.vpy` / `MEMC_ANR.vpy`（只留用户选项，约 45 行） |
| `mpv/portable_config/scripts/` | `k7f_multi.lua` 统一倍数/原生滤镜参数（切镜、节奏/去重、VFG 档位、日志）与 DLSS 超分入口；`k7f_vpypar.lua` 参数面板与耗时行；`k7f_bridge.lua` 错误块上报 |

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
DLSSG_NV(input=?, multi=2, scene_threshold=0.12, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False, sr=None, sr_order=1, sr_sharpness=0.0)
```

用 NVIDIA DLSS Frame Generation 生成中间帧，补到固定整数倍；同一条链路也可只做超分（`multi=1` + `sr`）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `1`\|`2`\|`3`\|`4`\|`5`\|`6` | 帧率倍数，每对相邻帧插 `multi-1` 张；`1` = 只超分不插帧（必须同时给 `sr`） |
| <kbd>scene_threshold</kbd> | 浮点 `0`–`1` | 切镜阈值：两帧亮度**梯度方向直方图**（HOG）距离，与亮度无关；默认 `0.12`，`0` 关闭。闪光/曝光跳变不会误判，快节奏素材可调到 `0.15`–`0.2` |
| <kbd>camera</kbd> | `0`\|`1`\|`2`\|`3` | 相机类型：默认 / 第一人称 / 第三人称 / 工具 |
| <kbd>sr</kbd> | 字符串 | 超分**上限**：`2160` / `h:2160`（只限高）、`w:1920`（只限宽）、`h:1080,w:1920`（两轴取先到的）、`1920x1080`、`2x`、`dlaa`；`None` 不超分。按源比例自动缩放、不拉伸；目标两轴都不大于源时自动转 DLAA（只 SR + 锐化，不放大）；`multi=1` 时只超分 |
| <kbd>sr_order</kbd> | `0`\|`1` | **默认 `1`**：先补帧再超分（插帧在源尺寸）；`0` 先超分再补帧（补帧在目标尺寸、零拷贝）；`multi=1` 时不能给 |
| <kbd>sr_sharpness</kbd> | 浮点 | `-1..1` 钳制，`0`（默认）不注入；DLSS 对比度自适应锐化，`sr=dlaa` 时也可单用 |
| <kbd>sr_preset</kbd> | `"K"`\|`"M"`\|`"L"` | **默认 `"K"`**：K = DLSS 4.5 原厂预设、M = INT8 精度档（旧版固定选择）、L = INT8 性能档；大小写不敏感。会话级（插件装载代理前写引擎包 `Mode = <预设>-INT8`，用完回滚），不给 `sr` 也能先写 |
| <kbd>fps_in</kbd> | 浮点 | 源帧率，用于换算输出帧率 |
| <kbd>gpu</kbd> | 整数 | 显卡序号（DXGI 适配器），不填跟随引擎包代理选中的卡 |
| <kbd>proxy_dir</kbd> | 字符串 | 引擎包目录，不填按插件默认位置查找 |
| <kbd>log</kbd> | `True`\|`False` | 每帧向 stderr 打一行耗时 |

> [!NOTE]
> 1080p 用 `6`，1440p 用 `3`–`4`，4K 只用 `2`：4K 6× 实测约 22.6 ms/对，连续第二遍会掉到 8 fps 级。
> 引擎包（DLSS 4.5 / 310.9.16 + sm_86 解锁代理）缺了只有原版 4× 上限。
> 超分只支持 `RGBS` 输入（模块自动转），输出尺寸为 `sr` 目标；换目标/开关超分由宿主重建会话，不必重启进程。
> 算子层没有暴露 `duplicate_threshold`（重复帧）与 `force8bit`；需要时用 `FRAMEGEN_VPY` 或直接给插件传参。

***

### XESSFG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vxessfg.dll` + `xessfg` 引擎包）

```python
XESSFG_NV(input=?, multi=2, scene_threshold=0.12, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 Intel XeSS-FG 生成中间帧，补到固定整数倍。参数含义同 [DLSSG_NV](#dlssg_nv)，区别只有倍率上限为 **4×**（<kbd>camera</kbd> 对本引擎无效）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `2` | 帧率倍数 2–4×（引擎上限 4×，`MaxGeneratedFrames=3`；sm_86 上旧的 3×/4× `0xe0d55001` 已在 vs-framegen 新桥修复） |

> [!NOTE]
> `vdlssg` 与 `vxessfg` 不能在同一进程里同时用：NGX 每进程只能初始化一次，第二个必失败。

***

### VFG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vvfg.dll` + `vfg` 引擎包）

```python
VFG_NV(input=?, multi=2, scene_threshold=0.12, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False, mode=1)
```

用 NVIDIA Video Frame Generation 生成中间帧，补到固定整数倍。参数含义同 [DLSSG_NV](#dlssg_nv)，区别只有倍率上限与显存代价（<kbd>camera</kbd> 对本引擎无效）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `2`–`8` | 帧率倍数，每对相邻帧插 `multi-1` 张。`8` 是单对帧的硬上限（SDK `FrameMultiplier` 最大 8，`FrameIndex` 只有 1..7） |
| <kbd>mode</kbd> | `0`\|`1`\|`2` | 模型档位：`0` low / `1` medium（默认）/ `2` high；越界钳回 0–2 |

> [!NOTE]
> 单 context 连续出帧：模型权重只加载一份，换倍率不换模型。1080p 实测（RTX 3080，2026-12-02）：
>
> | 档位 | 每输出帧生成 | 整套模型显存 | 首次加载 | 画质 |
> | --- | --- | --- | --- | --- |
> | low | — | 约 0.35 GB | 约 1.8 s | 最低 |
> | medium（默认） | 2.8–3.6 ms | 约 0.7 GB | 1.7–2.3 s | 与 high 只差 0.4 dB PSNR-Y |
> | high | 5–6 ms | 约 1.4 GB | 0.6–0.9 s | 最好 |
>
> 4K（3840×1632）high 8× 每输出帧约 8–11 ms、显存约 1.6 GB：10 GB 卡放得下，但吞吐受限。
> 1080p medium 8× 在 mpv 实播只有约 0.78–0.85× 实时（约 150 fps），2×/4× 才完全流畅。
> 要 9× 以上只能级联两次插值（8× 之后再插），单对成本约翻倍、误差还会累积，不建议。
> 引擎包（NVIDIA Video Effects SDK 运行时）随 release 附件提供（`vs-plugins\vfg`），单独分发时注意 SDK 条款。

***

### FSR4

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vfsr4.dll` + `fsr4` 引擎包）

```python
FSR4(input=?, multi=2, scene_threshold=0.12, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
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
| <kbd>multi</kbd> | `2`–`6` | 帧率倍数；上限是 provider 声明（`MultiFrameCountMax`，引擎包配置里是 6） |
| <kbd>proxy_dir</kbd> | 字符串 | ANR 引擎包目录，空则按 `vanr.dll` 同级的 `anr\` |

> [!NOTE]
> 引擎以 RGBA16F 工作，最小分辨率 640×360；每帧要整帧回读到 host（1080p 约 25 MB/帧），
> 所以同口径下比 DLSS-G 慢得多。多倍率走 batch 路径：2×→6× 的 ms/pair 只涨约 42%，
> 1080p 6× 仍能到约 60 fps；4K 在 10 GB 卡上显存溢出，不可用。实测见 [[4_FrameGen_基准与FAQ]]。
> 引擎包的上游授权不明确（包内无 LICENSE/NOTICE）：release 附件带了 `vs-plugins\anr\`，再分发自行确认授权；
> 自己装时把 ANR 安装目录整份放进 `vs-plugins\anr\`，`nr_fg.ini` 必须在这个目录里；
> 缺件时报 `vanr: no Apex Neural Rendering provider under …`。
> 本 fork 只封装 D3D12 后端（`vanr.dll`）；上游另有 Vulkan 版 `vanrvk.dll`，未提供。
> 只有 VS 插件，**没有原生滤镜**（不参与 `k7f_multi` 的 playkit 链）。

## 运动补偿 · 帧生成（mpv 脚本宿主）

`FRAMEGEN_VPY` 是给 mpv 脚本用的宿主：五个 `MEMC_*.vpy` 只写用户选项，末尾一次调用，
参数解析、插件定位、预缩、引擎调用、帧率兜底和 OSD 上报都在包里。

```python
FRAMEGEN_VPY(input, script_file, *, engine, fps_in, user_data=None,
             multi=2, mode=1, scene=0.12, duplicate=0.005, cadence=0.005, force8bit=False,
             camera=0, preset=None, sr=None, sr_order=1, sr_sharpness=0.0,
             model=None, ensemble=False, backend="auto",
             pre_h=0, gpu=None, proxy_dir="", log=False, stats=False,
             publish=True)
```

||||
|:---|:---|:---|
| <kbd>engine</kbd> | `vdlssg`\|`vxessfg`\|`vvfg`\|`vfsr4`\|`vanr`\|`vaji` | 用哪个引擎，同时决定读哪些键 |
| <kbd>script_file</kbd> | 字符串 | 传 `__file__`：用于找插件、决定 `<脚本>.k7f.json` / `.k7f-stats.json` 的位置 |
| <kbd>user_data</kbd> | 字符串 | 传 `globals().get("user_data")`，即 mpv 的 `user-data` |
| <kbd>duplicate</kbd> | 0–1，默认 `0.005` | 旧内建重复帧阈值：32px 块内亮度最大差低于它就整组复制前一帧、跳过引擎；`0` 关闭。驻留时由节奏组取代 |
| <kbd>cadence</kbd> | 0–1，默认 `0.005` | 节奏阈值：`GPU_CADENCE` 用同口径把连续重复帧并成一拍二 / 一拍三，插件按组插值；`0` 关闭 |
| <kbd>force8bit</kbd> | `True`\|`False` | GPU 回读强制按 8bit 打包：省一半回读带宽、更快；10bit 源会掉精度 |
| <kbd>stats</kbd> | `True`\|`False` | 每 0.5 s 写 `<脚本>.k7f-stats.json`（构图各阶段 + 逐帧延迟/在飞帧数/切镜数），OSD 耗时行读它 |
| <kbd>publish</kbd> | `True`\|`False` | `False` 时不写 `<脚本>.k7f.json` 上行报告（多阶段脚本最后统一上报用） |

其余关键字参数（`multi` / `mode` / `scene` / `camera` / `preset` / `sr` / `sr_order` / `sr_sharpness` / `model` / `ensemble` / `backend` / `pre_h` / `gpu` / `proxy_dir` / `log`）就是脚本里的默认值，
每个引擎只读自己支持的键：FSR4 固定 2×（没有 `multi` 通道）、XeSS-FG 与 VFG 没有 `preset`、
只有 FSR4 的 `camera` 是「像素/帧」的相机速度，只有 VFG 有 `mode`（`0` low / `1` medium / `2` high），
只有 DLSS-G 有 `sr` / `sr_order` / `sr_sharpness` / `sr_preset`（超分+锐化+内核预设；`multi=1` 表示只超分，此时必须给 `sr`，`sr_order` 不传），
`proxy_dir` 目前只传给 ANR（普通引擎仍按约定目录自动探测）；
`model` / `ensemble` / `backend` 只有 RIFE-AJI（`vaji`）读。
`mode=0` 是合法取值，`user-data="mode=0"` 与 `VVFG_MODE=0` 都能生效。

取值优先级 **脚本字面量 < 环境变量 `<NS>_<KEY>`（如 `VDLSSG_MULTI=4`、`VDLSSG_FORCE8BIT=1`）< `user-data`**，
之后按引擎允许表再钳一次（`multi` 见上表、`scene`/`duplicate`/`cadence` 0–1、`mode` 0–2、其余下限 0），非法值只提示一次。
老构建的插件不认识 `duplicate_threshold` / `cadence_threshold` / `force8bit` 时，宿主会去掉这些键重建一次并提示。

与 `DLSSG_NV` 这类算子的区别：

- **YUV 直通**：mpv 给的 YUV 帧直接进引擎，不再两趟全分辨率 `RGBS` 往返；只有 RGB 源才转回 `YUV420P10`（709）。打开 `sr` 时例外：SR 只收 `RGBS`，源会先转 `RGBS`，输出再回到目标尺寸的 `YUV420P10`。
- **预缩**：`pre_h` 指定预缩后的高度（等比、宽取偶），先缩再补帧，省显存也更快。
- **插件定位**：`VPY_LOAD_PLUGIN` 在 `core.<ns>` 缺失时依次找 包根 `vs-plugins/`、脚本旁 `../`、`../../`、同目录、开发树 `vs-dlssg/bin/`。
- **上行报告**：把实际生效的参数写到 `<脚本>.k7f.json`，`k7f_vpypar.lua` 轮询显示在 OSD。
- **耗时统计**：`stats=True`（或面板「耗时显示」）时每 0.5 s 写 `<脚本>.k7f-stats.json`：`stages` 是构图各阶段的一次性耗时，`live` 是滚动窗口的逐帧统计（`avg`/`p50`/`p90`/`fps`/`inflight`/`cuts`）；关掉就不写文件。
- **错误上报**：构图失败会连续打印「阶段 / 参数 / 原因 / traceback 末行」，并写一份 `ok:false` 的 `<脚本>.k7f.json`，前端据此弹一次 OSD。

***

## 补帧前处理 · DEDUP

一拍二（A A B B）或一拍三的源，直接补帧会出现「停一半、冲一半」：重复帧那一对的位移是 0，
接缝那一对又要在一次里走完全部位移。`DEDUP` 先删掉重复帧，把位移摊到整段上，再接补帧。

```python
DEDUP(input, threshold=0.005, mode=1, sample_step=4, log=False)
```

|||
|:---|:---|:---|
| <kbd>threshold</kbd> | 0–1，默认 `0.005` | 判重阈值（亮度尺度，与插件 `duplicate_threshold` 同口径）：`0.001` 近重复（编码噪声/轻微抖动）、`0.005` 8bit 约 1.3 个码值、`0.027` 10bit 两个码值、`1.0` 全部判重复 |
| <kbd>mode</kbd> | `1`\|`2` | `1`（默认）按输出帧数缩放帧率（CFR），总时长不变，接补帧用这个；`2` 保留原帧率、用逐帧 `_Duration` 表达真实时长（VFR） |
| <kbd>sample_step</kbd> | 整数，默认 `4` | 亮度采样步长，与插件同口径（4px 步长、8 采样 = 32px 块）；调大更快、更抗噪 |
| <kbd>log</kbd> | `True`\|`False` | 向 stderr 打每帧判重结果与汇总 |

- 测量口径与插件一致：亮度按 `sample_step` 点采样后比 32px 块的最大绝对差；RGB 源先按 BT.709 转 GRAY。
- 上游标了 `_SceneChangeNext` 的边界不判重（那里本来就有真实位移）；整片静止时删到只剩一帧没有意义，会原样返回。
- **不能在 mpv 的 `vf=vapoursynth` 链里用**：那里的输入长度未知、按绝对帧号请求，删帧会让后续请求错位，函数会直接报错。
  播放时请用插件的 `cadence_threshold`（节奏组、帧数不变）；`DEDUP` 是 `vspipe` 离线路径的删帧版。
- 代价：判重要先把片源完整解码一遍，输出时再解码一遍，离线转码的解码时间约翻倍；判重本身只在小图上做减法。

***

## 原生滤镜（vf_playkit + k7f_multi）

除了 VS 插件链，本 fork 还接了 mpv 原生 `playkit` 滤镜（D3D11 零拷贝），只有 DLSS-G（上限 6×）与
VFG（上限 8×）两个引擎；XeSS-FG / FSR4 / ANR 没有原生滤镜，也没有 SR（超分只在 VS 插件链）。

- `k7f_multi.lua` 把一套设置同时写进 vpy 的 `user-data` 和原生滤镜参数；改倍数 = 整条滤镜重建（引擎重新初始化），不是逐帧生效。
- 原生滤镜同样读切镜/节奏（字段仍叫 `dup`）/VFG 档位：`cut` 默认 `0.12`、`dup` 默认 `0.005`、`mode` 默认 `1`；菜单在 `VF 滤镜 > 原生滤镜` 下，每个条目带一个参数子菜单。
- 没设过全局倍数时原生滤镜按 **2×**（`k7f_multi` 的 `NATIVE_DEFAULT`，与 `vf_playkit` 的默认一致）；状态存 `~~/_cache/k7f_multi.json`，换片/重启沿用。
- 命令：`script-message-to k7f_multi set 4` / `clear` / `status`、`cut 0.2`、`dup 0.01`、`mode 2`、`native playkit:dll=vs-plugins/vdlssg.dll:proxy_dir=vs-plugins/dlss45`。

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
Scene = 0.12
Pre_H = 0

out = k7f.FRAMEGEN_VPY(
	video_in, __file__, engine="vdlssg", fps_in=container_fps,
	user_data=globals().get("user_data"),
	multi=Multi, scene=Scene, pre_h=Pre_H,
)
out.set_output()
```
