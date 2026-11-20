**当前文档对应的版本 1.9.0+pre.4（fork: [o5-null/K7sfunc](https://github.com/o5-null/K7sfunc)）**

# K7SFUNC（增量部分）

上游的模块说明、参数与依赖见 **[hooke007/mpv_PlayKit wiki › 3_K7sfunc](https://github.com/hooke007/mpv_PlayKit/wiki/3_K7sfunc)**。
本页只写本 fork 新增/改动的内容。

## 0. 本 fork 的改动

| 范围 | 改动 |
| --- | --- |
| `src/k7sfunc/__init__.py` | 版本号 `1.9.0+pre.N`；导出 `mod_playkit` 与 `mod_memc` 的新模块 |
| `src/k7sfunc/mod_playkit.py` | 预设层：`PLAYKIT_RUN(...)` 一句话套用组合；`PLAYKIT_PRESETS` = `auto,upscale,memc,denoise,deband,clean,anime,live` |
| `src/k7sfunc/mod_memc.py` | **纯追加** 四个帧生成模块：`DLSSG_NV` / `XESSFG_NV` / `VFG_NV` / `FSR4`（内部共用 `FRAMEGEN_HUB`） |
| `mpv/portable_config/vs/` | 新增四个现成脚本：`MEMC_DLSSG_NV.vpy` / `MEMC_XESSFG_NV.vpy` / `MEMC_VFG_NV.vpy` / `MEMC_FSR4.vpy` |

新增模块依赖外部 VS 插件（[vs-framegen](https://github.com/o5-null/vs-framegen)），**不在 pip 包里**：
插件 DLL 与引擎包由 mpv 包（mpv-lazy / mpv-playkit）的拓展包提供，见 [[4_FrameGen]]。

## 运动补偿 · 帧生成

> 这四个模块用的是「游戏帧生成」引擎，不是光流插值：它们读两帧、直接在中间生成帧，
> 优点是极快（DLSS-G 1080p 单帧约 1 ms），缺点是静态细节偏软、对字幕/UI 的处理取决于引擎。
> 八个引擎的吞吐与质量对比见 [[4_FrameGen_基准与FAQ]]。

***

### DLSSG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vdlssg.dll` + `dlss45` 引擎包）

```python
DLSSG_NV(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 NVIDIA DLSS Frame Generation 生成中间帧，补到固定整数倍。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `2`\|`3`\|`4`\|`5`\|`6` | 帧率倍数，每对相邻帧插 `multi-1` 张 |
| <kbd>scene_threshold</kbd> | 浮点 | 切镜阈值，`0` 关闭；快节奏素材 `0.25`–`0.35` |
| <kbd>camera</kbd> | `0`\|`1`\|`2`\|`3` | 相机类型：默认 / 第一人称 / 第三人称 / 工具 |
| <kbd>fps_in</kbd> | 浮点 | 源帧率，用于换算输出帧率 |
| <kbd>gpu</kbd> | 整数 | 显卡序号（DXGI 适配器），不填跟随引擎包代理选中的卡 |
| <kbd>proxy_dir</kbd> | 字符串 | 引擎包目录，不填按插件默认位置查找 |
| <kbd>log</kbd> | `True`\|`False` | 每帧向 stderr 打一行耗时 |

> [!NOTE]
> 1080p 用 `6`，1440p 用 `3`–`4`，4K 只用 `2`（4K 6× 单帧 22 ms 级且会爆显存）。
> 引擎包（DLSS 4.5 / 310.9.16 + sm_86 解锁代理）缺了只有原版 4× 上限。

***

### XESSFG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vxessfg.dll` + `xessfg` 引擎包）

```python
XESSFG_NV(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 Intel XeSS-FG 生成中间帧，补到固定整数倍。参数含义同 [DLSSG_NV](#dlssg_nv)，区别只有倍率上限（<kbd>camera</kbd> 对本引擎无效）。

||||
|:---|:---|:---|
| <kbd>multi</kbd> | `2`\|`3`\|`4` | 帧率倍数（引擎 `MaxGeneratedFrames` 上限 3） |

> [!NOTE]
> `vdlssg` 与 `vxessfg` 不能在同一进程里同时用：NGX 每进程只能初始化一次，第二个必失败。

***

### VFG_NV

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vvfg.dll` + `vfg` 引擎包）

```python
VFG_NV(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 NVIDIA Video Frame Generation 生成中间帧，补到固定整数倍。参数含义同 [DLSSG_NV](#dlssg_nv)，区别只有倍率上限与显存代价（<kbd>camera</kbd> 对本引擎无效）。

> [!NOTE]
> 每个中间帧要一条独立 CUDA context，1080p 约 1.4 GB 显存且首次建 lane 需 0.5~0.7 秒；6x 在 10 GB 卡上可行，4K 不可行。
> 引擎包（NVIDIA Video Effects SDK 运行时）不在公开包里，需自备。

***

### FSR4

> 所需依赖：  
> plugins: [vs-framegen](https://github.com/o5-null/vs-framegen)（`vfsr4.dll` + `fsr4` 引擎包）

```python
FSR4(input=?, multi=2, scene_threshold=0.25, camera=0, fps_in=23.976, gpu=None, proxy_dir=None, log=False)
```

用 AMD FidelityFX FSR 4 帧生成补帧，**固定 2 倍**。

||||
|:---|:---|:---|
| <kbd>camera</kbd> | 整数 | 按该速度（像素/帧）在运动矢量上叠加"相机运动"，`0` 为禁用 |

> [!NOTE]
> 走 D3D12 后备缓冲 + Vulkan（vkd3d）共享纹理，引擎包缺失时报 `bin\fsr4 not found`；
> 速度与画质在 sm_86 上都不如同门的 DLSS-G。

***

## 示例

```python
import k7sfunc as k7f

clip = k7f.FMT_CTRL(video_in, fmt_pix=1)
clip = k7f.DLSSG_NV(clip, multi=2, fps_in=container_fps)
clip.set_output()
```

或用现成脚本（用户选项写在文件头）：

```text
vf set vapoursynth="~~/vs/MEMC_DLSSG_NV.vpy"
```
