# 4_FrameGen · 基准与常见问题

## 1. 怎么选引擎（四个有实测数据的）

| 场景 | 选 | 理由 |
| --- | --- | --- |
| 1080p / 720p，要快 | DLSS-G | 1080p 输出 108 fps，单帧 1 ms 级；代价是最软（锐度 0.61× 真实帧） |
| 1440p / 4K | VFG | 19.77→22.63 ms 几乎与分辨率无关，4K 反超 DLSS-G；代价是显存与首次加载（表里是 high 档；默认的 medium 档快 3–4 倍、画质只差 0.4 dB） |
| 只要 2×、省显存 | FSR4 | 8.9 ms/输出帧，其中一半是打包与回读 |
| XeSS-FG | 1080p 尚可，1440p 起不建议 | 1440p 64 ms、4K 143 ms |
| 静态细节不能糊（字幕、文字） | 考虑 RIFE 系列 | 见下节，VMAF 与锐度都更高 |

每帧开销分解（1080p，RTX 3080）：DLSS-G 六倍速墙钟 5.99 ms（引擎 0.93 ms，宿主 5.06 ms）、
XeSS-FG 四倍速 6.00 ms（1.25 + 4.75）、VFG 四倍速 20.17 ms（引擎约 27 ms/tween，high 档）、FSR4 8.90 ms。
DLSS / XeSS 那 5 ms 宿主时间基本是内存带宽地板（每输出帧 50 MB 搬运）。

> VFG 的 `mode` 三档（2026-11-26 起默认 medium）插件口径实测 1080p 每输出帧：
> medium 6× 约 4.2 ms、high 6× 约 16.6 ms；4K medium 4× 约 10.7 ms。表里的 20.17 ms 是 high 档。

> XeSS-FG 的 4× 数据是限制之前测的：sm_86 上 3×/4× 会触发 `0xe0d55001` 引擎自杀，
> 现在模块和脚本都只放行 2×。

## 2. 八引擎吞吐（ms/pair，2 倍速，越低越好；5 遍取最小）

RTX 3080 10GB (sm_86)，1080p 动漫素材 40 帧，2026-11-19。

| 引擎 | 720p | 1080p | 1440p | 4K |
| --- | --- | --- | --- | --- |
| dlssg | **4.15** | **8.00** | **13.63** | 29.38 |
| vfg | 18.36 | 19.77 | 20.82 | **22.63** |
| xess | 17.68 | 37.63 | 64.38 | 142.13 |
| fsr4 | 17.99 | 38.19 | 65.50 | 143.98 |
| rife4.6 | 7.19 | 16.20 | 25.49 | 69.97 |
| rife4.25lite | 11.79 | 31.42 | 38.93 | 75.58 |
| rife4.26 | 14.55 | 37.78 | 37.99 | 83.63 |
| rife4.26heavy | 14.14 | 37.34 | 49.94 | 105.92 |

## 3. 质量（1080p，19 个真实中间帧）

| 引擎 | VMAF | PSNR-Y | SSIM | 锐度/GT | 赢帧 |
| --- | --- | --- | --- | --- | --- |
| rife4.26heavy | 63.19 | 32.16 | 0.9684 | 0.859 | 13 |
| rife4.26 | 62.79 | 32.07 | 0.9679 | 0.858 | 1 |
| rife4.6 | 62.37 | 32.11 | 0.9681 | 0.821 | 0 |
| rife4.25lite | 61.86 | 31.91 | 0.9665 | 0.864 | 2 |
| vfg | 61.43 | 32.13 | 0.9686 | 0.653 | 3 |
| xess | 59.61 | 31.64 | 0.9650 | 0.867 | 0 |
| dlssg | 58.11 | 31.63 | 0.9656 | 0.612 | 0 |
| fsr4 | 56.15 | 31.31 | 0.9642 | 1.029 | 0 |

锐度是生成帧与真实帧的高频能量比（`1.0` 持平）：`dlssg` 0.61×（明显偏软），`fsr4` 1.029×（略过锐）。

## 4. 读表须知

- 表中的 `ms per pair` 是**引擎本体**（不含进程启动与模型加载），由 SmoothMyVideo 的 `smv-live.exe --offline` 驱动测得，
  含宿主 I/O（1080p 每帧 6.2 MB）。与插件内 `evaluate` 耗时不是同一口径。
- **长跑噪声很大**：同档位跨轮差异 5–40%，引擎间 20% 以内的差不宜下结论。
- 表中的 VFG 数字是 **high 档**（插件写死 high 时期的旧口径）。现在默认 medium：1080p 每输出帧约快 3–4 倍，
  显存从整套 1.4 GB 降到 0.7 GB，代价是画面更软一点（PSNR-Y −0.4 dB）。要复现旧数字用 `mode=2`。
- 2026-12-02 单 context 改造后，VFG 4K high 8× 实占约 1.6 GB，3080 10GB 可行；基准仍固定 `multi=2` 以便横向对比。

## 5. 常见问题

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `模块 DLSSG_NV 依赖错误：缺失插件，检查项目 vdlssg` | 插件 DLL 没在 VS 插件路径 | 放 `vs-plugins\` 或 `Lib\site-packages\vapoursynth\plugins\`；自己拼 vpy 时要 `core.std.LoadPlugin` —— `vs-plugins\` 不会自动加载 |
| `vdlssg: only one frame size per process is supported` | 同进程里先播了别的分辨率 | 重启进程；一进程一种帧尺寸 |
| `another NGX engine plugin (vdlssg) already initialized NGX ...` / `0xbad00004` / `0xbad00001` | `vdlssg` 与 `vxessfg` 同进程 | 一次只挂一个 |
| `0xbad00002` | `gpu` 指到了代理没覆写的那张卡 | 去掉 `gpu`，跟随代理的 `selected_luid` |
| `the model's load failed: unknown error (status -1999)` | VFG 的 sm_89 cubin 在 sm_86 被拒（解锁没生效） | 用 vs-framegen 构建的 `vvfg.dll` |
| `max_generated_frames_unsupported` | XeSS-FG 倍率超限（现在只放行 2×） | 用 2×；3×/4× 在 sm_86 上还会 `0xe0d55001` 崩引擎 |
| `0xe0d55001` | XeSS-FG 3×/4× 在 sm_86 上引擎自杀 | 降到 2×；模块与脚本都只放行 2 |
| `backbuffer_format_<n>` + `xefg_feature_refused` | 给 XeSS 的纹理不是 `R10G10B10A2` | 用本模块，别自己喂 RGBA16F |
| `bin\fsr4 not found` | 找不到 `smv_fsrfg_bridge.dll` | 摆好 `fsr4\` 或指定 `proxy_dir` |
| 零日志、无报错 | `dlss45\dlssg_sm86\logs\` 不存在 | 手动建目录 |

其它：

- **画面成慢动作**：插件不改 fps，必须 `AssumeFPS`；用模块或脚本时已处理，自己拼 vpy 时要写。
- **首帧卡一下**：VFG 首次加载模型（medium 约 1.5–2.5 s，high 0.5–0.7 s），之后不再重复；换档会重建滤镜。
- **VFG 画质想更好 / 想更快**：改脚本里的 <kbd>Mode</kbd>（`0` low / `1` medium 默认 / `2` high），
  或 `VVFG_MODE=2` / `user-data="mode=2"` 临时覆盖。三档的模型只在引擎包里，换档不用换插件。
- **4K 跑不动**：DLSS-G 4K 6× 单次 22.62 ms 且第二次重复掉到 8.3 fps；XeSS / FSR4 4K 约 143 ms/pair。
- **性能不如表里数字**：表是引擎本体；插件侧还要加宿主的打包与回读（1080p 约 5 ms）。`log=True` 可逐帧看耗时。
- **HDR**：五个引擎都不做 HDR 色调映射，先 tonemap 再补帧。
- **改了脚本选项没反应**：五个脚本走 `FRAMEGEN_VPY`，优先级是 脚本字面量 < 环境变量 < `user-data`，
  后两级别会覆盖文件里的值；`script-message-to k7f_vpypar status` 看“设置/实际”两行。
- **想确认到底为什么没生效**：控制台（`mpv.com` 启动的终端，或日志里的 stderr 段）搜
  `[k7sfunc] ✗` —— 会连续打出「阶段 / 参数 / 原因 / traceback 末几行」，同时写一份
  `ok:false` 的 `<脚本>.k7f.json`，`k7f_vpypar.lua` 会据此弹一次 OSD；插件自己的失败行
  是 `[vdlssg] error:` / `[vvfg] error:` / `[vsaji] error:` 这类前缀。
- **找不到 `k7f_bridge.py`**：`1.9.0+pre.8` 起已删除，逻辑在 `k7sfunc.mod_vpy`；
  脚本只需 `import k7sfunc as k7f`。
