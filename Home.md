# K7sfunc（fork）

本 wiki 记录 **o5-null/K7sfunc**（mpv_PlayKit 的 K7sfunc 分支版）相对上游的增量。
模块的原理、参数与依赖，以上游 [hooke007/mpv_PlayKit wiki › 3_K7sfunc](https://github.com/hooke007/mpv_PlayKit/wiki/3_K7sfunc) 为准，本 fork 不改上游已发布模块的行为。

| 页面 | 内容 |
| --- | --- |
| [[3_K7sfunc]] | 本 fork 的改动清单与新增模块（`FRAMEGEN_VPY` 宿主 + 运动补偿 · 帧生成五引擎 + DLSS 超分） |
| [[4_FrameGen]] | 五引擎的插件、引擎包、部署布局与 mpv 用法 |
| [[4_FrameGen_GPU驻留]] | `Resident` 0/1/2 的语义、vpy 显式链写法、退化规则与验收 |
| [[4_FrameGen_基准与FAQ]] | 引擎取舍、八引擎基准、报错对照 |
| [[5_许可与第三方]] | 哪些能发、哪些只能本机自用 |

## 这个 fork 是什么

- 包名相同（`k7sfunc`），版本号带 `+pre.N` 后缀，比上游多一点东西；
- 多出来的部分都写在 `FORK.md`，且**只做追加**：`mod_memc.py` 的上游函数一行未改；
- 预设层 `mod_playkit`（`PLAYKIT_RUN` / `PLAYKIT_PRESETS`）提供 `auto,upscale,memc,denoise,deband,clean,anime,live` 八套组合；
- 帧生成五引擎（DLSS-G / XeSS-FG / VFG / FSR4 / ANR）走 [vs-framegen](https://github.com/o5-null/vs-framegen)，插件与引擎包由拓展包提供，不进 PyPI 包（ANR 的授权边界见 [[5_许可与第三方]]）；
- vpy 宿主层 `mod_vpy`（`FRAMEGEN_VPY`）把 mpv 脚本里的参数解析、插件定位、预缩与 OSD 上报收进包里，脚本只留用户选项。

## 当前版本

`1.9.0+pre.14` —— 上游 `1.9.0` + 预设层 + 帧生成五引擎 + vpy 宿主层 + 补帧前处理；
VFG 有模型档位 `mode`（low / medium / high，默认 medium），脚本、OSD 与 `VFG_NV` 都能调，
见 [[4_FrameGen]]。
新增 ANR 引擎预设（2-6×，仅 VS 插件，引擎包随 release 附件）。
DLSS-G 支持超分（`sr` / `sr_order` / `sr_sharpness` / `sr_preset`，`multi=1` 为只超分；
`sr` 是上限、目标不大于源时转 DLAA；`sr_preset` 取 K/M/L，默认 K），右键菜单有「DLSS 超分」段，
细节参数在「设置」参数面板。
`pre.14` 起补上 `duplicate` / `force8bit` / `stats` 三个公共选项、原生滤镜参数子菜单
（切镜 / 去重 / 模型档位）与 `DEDUP` 补帧前处理模块；VFG 单对上限从 6× 提到 8×。
