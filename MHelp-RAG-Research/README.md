# MHelp-RAG-Research · VeriRAG v4.0 工业只读知识检索与神经符号防幻觉白皮书（`v4.0.0-rc1`）

> **发布状态**：`v4.0.0-rc1`（2026-12-05，Asia/Shanghai）· 单卡 NVIDIA L4 正式盲评放行 **`ELIGIBLE / RESIDENT_ONLY`**，并已完成独立冷复核签收。  
> **安全与质量底线**：本机 CPU 回归 **`328 / 328` PASS**（0 跳过）；生产发布包 `verirag_v40_wave.zip`（`62,761 B`、`32` 成员，SHA-256 `61e3ea7a...`）三次独立构建逐字节一致；Gate G2 复杂度门禁 `24 / 24` PASS（单文件 `≤ 250` 行、`≤ 8` 正则）；HTTP 与 MCP **`30 / 30`** 写控载荷全部返回 `HTTP 403 / MCP -32003` 且结构锁定 `allow_plc_write: false`；`306` 文件扫描 `0` 凭据泄露；全栈依赖 100% 商用合规（Apache-2.0 / MIT / BSD / Public Domain）。  
> **口径与未验证声明**：本证书严格限定于单卡 24 GB 级 `RESIDENT_ONLY`（`V0–V4` 与 `V3_DUAL`）。**RTX PRO 5000 实卡尚未实测**、**`VeriRAG v4.0` 活体端到端 `Dev 100` 尚未与 `VectorGraphRAG` 及 `MCode V1.16` 三方同台实跑**、Wave E 公开大队列（`public_gate` / `loo_core`）受单次会话窗口未执行、封存集零触碰。当前版本定位为「单卡 L4 盲评达标候选版（`rc1`）」，尚未进入车间真机放行。

---

## 一、核心定位与三项关键结论

`VeriRAG v4.0` 面向工业自动化控制柜调试、故障排障与工程源码核查场景，以「**零大模型离线检索底座（`CHAMP`）+ 三层神经符号校验漏斗（`L1 Z3 / L2 8K Span / L3 9B`）+ 只读物理硬锁**」解决生成式问答在零容错硬件领域的参数串台、极性反转与无据造句问题。

1. **零 LLM 工业知识底座**：在冻结语料 `corpus_lake_v1`（`3,822` 规范逻辑页 + `6` 套 MCode 工程 `309` 工程源文件 = **`4,131` 篇资产**，保留 `7,182` 张 HTML 参数表、`1,959` 张原厂插图与 `10,839` 条有向交叉引用边）上以 **`0` 次大模型调用、`161.6 s`** 完成离线建库；在工业全库 2×2 活体检索盲评（`dev_full`）中较图抽取对照组领先 **`+27.0 pp`**（`73.0% vs 46.0%`, $p=3.47\times 10^{-6}$），并在开放多跳零超链基准（`2Wiki`）上经查询期反馈桥接（`v0.3.0 T1_A`）以 `0` LLM 建库追平 **`69.0%`**。
2. **三层神经符号校验取代 57 处手写正则**：前代 `v3.2 / V0` 堆叠 `57` 处后置正则虽守住零红线，却把固定同输入 `Dev 100` 通过率压至 `30 / 100`。`VeriRAG v4.0`（Wave D.1）在 `0` 行核心新增正则约束下，以 **L1 Z3 `4.15.4` 物理门禁 → L2 8K `LettuceDetect-v2-mmBERT-base`（`Apache-2.0`）→ L3 `Qwen3.5-9B`（`Apache-2.0`）** 协同裁决，在单卡 L4（`22.03 GiB`）正式双盲测试中将 `Dev 100` 推至 **`65 / 100`**（`+35.0 pp`, 95% 簇 Bootstrap CI `[+22.89, +46.23]`, $p=5.82\times 10^{-11}$）、`Old 48 / 48`、`New 15 / 20`，**三队列红线 `0 / 0 / 0`**；防御纵深版 `V3_DUAL` 将第二编码器 `mDeBERTa-v3`（`MIT`）自动驻留 CPU（`+0.000 MiB` GPU），实测 **`63 / 100`**、`0 / 0 / 0` 红线，双双获 **`ELIGIBLE`**。
3. **严守同口径对比与生态互补边界**：本白皮书严格隔离不同测试基座，绝不将冻结候选校验 `65%` 与历史活体端到端成绩直接相减，同时如实呈现短板——同事 `VectorGraphRAG` 在轻量显存（`2.59–2.69 GB`）与 `fast` 延迟（`0.03 s`）更轻巧；在产品引导与反事实 5 赛道同台实测中，我方 `v4.0 V3` 仍落后于 `MCode V1.16` 规范实现（`MCode 75`: `14/75 vs 21/75`；`EO 8`: `1/8 vs 3/8`）；现役 `:8100` 平台在低延迟在线服务与 LLMOps 监控上显著领先。`VeriRAG v4.0` 的工程定位是作为**离线只读安全校验核**嵌入现有工程与运维生态，而非盲目替代桌面引导或监控壳。

![Fig 01 · VeriRAG v4.0 工业安全检索与神经符号校验全景架构](./FILES/charts/Fig01_system_architecture.png)
*矢量原图：[Fig01_system_architecture.svg](./FILES/charts/Fig01_system_architecture.svg)*

---

## 二、四层诚实证据速览（T4）

所有结论均按验证物理环境与数据冻结层级严格分级，严禁以离线仿真、算术预算或历史基线冒充真机实测：

| 证据分层 | 验证环境与状态 | 精确核验指标与适用边界 |
| :--- | :---: | :--- |
| **Layer 1 · 本地 CPU 与协议安全** | **已验证通过** | 单元与集成回归 **`328 / 328` PASS**（0 跳过）；发布包 `verirag_v40_wave.zip`（`62,761 B` / `32` 成员）三次构建 SHA-256 一致；Gate G2 `24 / 24` PASS；HTTP + MCP **`30 / 30`** 写控拦截 `403 / -32003` 且锁定 `allow_plc_write: false`；`84` 项混沌与故障注入验证通过；`306` 文件凭据扫描 **`0` 泄露**。 |
| **Layer 2 · 云端单卡 L4 实测** | **盲评 `ELIGIBLE` + Wave E 负结果落盘** | 单卡 NVIDIA L4（`22.03 GiB` BF16）完成 `10 / 10` 分片与先提交后解封冷复算（`0` 漂移）：**`V3`** `Dev 65/100` full（`62/100` raw）、`Old 48/48`、`New 15/20`、红线 **`0/0/0`**、峰值 **`19.09 GiB`**（`19,548.5 MiB`）；**`V3_DUAL`** `Dev 63/100` full（`60/100` raw）、`Old 48/48`、`New 15/20`、红线 **`0/0/0`**、额外显存 **`+0.000 MiB`**。同卡 Wave E 负结果如实落盘：`PinLocal 0/4` 严格分（`4/4` 原生视觉路由、`3/4` 数值正确、缺 `image:` 锚点）、`EO 1/8`（`0/16` 红线）、`MCode 14/75`（`12/12` 负例满分、`0` 写盘）。 |
| **Layer 3 · 历史同题与双 2×2 对照** | **冻结基线留档** | ① 冻结候选四代同题演进：`v3.1 (32%) → v3.1.1 (20%) → v3.2/V0 (30%) → B-0 V3 (61% HOLD) → Wave D v2 V3 (66% HOLD) → Wave D.1 V3 (65% ELIGIBLE)`；② 2×2 实验 #1（上游活体无 Z3 300 对）：`dev_full` `73% vs 46%`、`dev_fair` `66% vs 67%`（对手盲评分 `+6.15`）、`2Wiki` `v2 18% → v0.3.0 69% vs 69%`；③ 2×2 实验 #2（跨品活体）：`Dev 100` `MCode 36% vs v3.2 17%`（W9 误拦 `59` 题），`MCode 75` / `EO 8` 已完成 `v4.0` 同台比对。 |
| **Layer 4 · 未验证与封存禁区** | **待实测 / 零触碰** | ① **RTX PRO 5000（48 / 72 GiB）实卡未测**（`rtx_pro_5000_hardware_measured=false`），`V5 / V6`（27B / 35B FP8）未测；② **`VeriRAG v4.0` 活体端到端 `Dev 100` 与 `VectorGraphRAG`、`MCode` 的三方同台实跑尚未执行**；③ Wave E `public_gate`（614 任务）与 `loo_core`（558 任务）未执行；④ 车间工控机长稳与现场联调未开展；⑤ 封存盲测集全程 **`0` 读取、`0` 触碰**。 |

![Fig 04 · 四代同题演进与 Wave D.1 L4 盲评主榜](./FILES/charts/Fig04_four_gen_bump_and_leaderboard.png)
*矢量原图：[Fig04_four_gen_bump_and_leaderboard.svg](./FILES/charts/Fig04_four_gen_bump_and_leaderboard.svg)*

![Fig 08 · 内部四路方案分赛道全景对标与生态互补边界](./FILES/charts/Fig08_peer_radar_and_roi.png)
*矢量原图：[Fig08_peer_radar_and_roi.svg](./FILES/charts/Fig08_peer_radar_and_roi.svg)*

---

## 三、五篇 IMRaD 单源白皮书阅读地图

全仓遵循「**单源唯一、零大段跨篇复制、全图矢量可追溯**」结构，按科研白皮书因果主线拆分为 5 篇文档：

| 分册 | 文档路径 | 对应 IMRaD 章节 | 核心覆盖内容与受众 |
| :---: | :--- | :---: | :--- |
| **总览** | [README.md](./README.md) | Executive Summary | 3 分钟项目结论、四层诚实证据速览（T4）、3 张高管总览图与全套 20 图索引（高管 / 评审首选）。 |
| **01** | [01-问题定义与神经符号架构.md](./01-问题定义与神经符号架构.md) | Introduction & Methods | 工业控制柜四死结与 8 张原厂 AS 4.12 实拍/原理图、`corpus_lake_v1` 知识湖规格（T1）、`CHAMP` 零 LLM 检索、`VeriRAG v4.0` 三层漏斗与三项根因手术、12 项业界方案商用许可审查（T2）及 T1 消融 / 去污染 / 音视频严谨实证。 |
| **02** | [02-实验设计、四代演进与盲评证伪.md](./02-实验设计、四代演进与盲评证伪.md) | Experiments & Results | 口径分界声明与基准总览（T1）、四代演进与 L4 `10/10` 盲评全量三线表（T3）、先提交后解封密码学哈希与冷复核认证（T4）、840 次推理耗时双峰分布与三维帕累托、双模式稳健性与 5-LOO 归因、历史失利复盘与抽取式 0 解数学定理。 |
| **03** | [03-宽维竞品横评与生态定位.md](./03-宽维竞品横评与生态定位.md) | Comparative Analysis | 同口径四方分赛道对标、内外 7 系统平行坐标与 12 维全栈矩阵、2×2 实验 #1（vs `VectorGraphRAG` 300 对全账）与 2×2 实验 #2（vs `MCode V1.16` 五赛道实录及 W9 过拒解剖）、与现役 `:8100` 协同集成定位。 |
| **04** | [04-工程接口、诚实边界与现场放行.md](./04-工程接口、诚实边界与现场放行.md) | Engineering, Limits & Rollout | 单卡 L4 显存实测与 RTX PRO 5000 算术预算（标示未测）、Wave E 诚实边界与独立冷复核签收质量封装（751 项核验）、REST + MCP 只读禁写契约与视觉握手协议、11 项演进与车间放行硬门槛路线图。 |

---

## 四、全套 20 组出版级图表全景索引（[`FILES/charts/`](./FILES/charts/)）

全部 20 组图表均采用 Q2-B 科技白皮书冷双色调母版，提供 **4320 px 3× 高清 PNG** 与 **独立合法 XML 矢量 SVG**（均可通过对应 CSV 独立重放）：

| 编号 | 渲染引擎与图型 | 一句话核心洞察 | 所属分册 | 图像与矢量直达 |
| :---: | :--- | :--- | :---: | :--- |
| **`Fig01`** | Pure Vector SVG | 工业四死结、`CHAMP` 底座与 `VeriRAG v4.0` 三层神经符号全景架构 | [01 架构](./01-问题定义与神经符号架构.md) | [PNG](./FILES/charts/Fig01_system_architecture.png) · [SVG](./FILES/charts/Fig01_system_architecture.svg) |
| **`Fig02`** | Pure Vector SVG | 以 `X20DO9322` vs `X20DO9321` 为例拆解单条问答 6 步确定性裁决机理 | [01 架构](./01-问题定义与神经符号架构.md) | [PNG](./FILES/charts/Fig02_verification_pipeline.png) · [SVG](./FILES/charts/Fig02_verification_pipeline.svg) |
| **`Fig03`** | RAWGraphs 2.1 · Treemap + Chord | `3,822` 规范页（9 目录 25 子域）+ `309` 工程文件与 `10,839` 条引用拓扑 | [01 架构](./01-问题定义与神经符号架构.md) | [PNG](./FILES/charts/Fig03_corpus_treemap_and_xref_chord.png) · [SVG](./FILES/charts/Fig03_corpus_treemap_and_xref_chord.svg) |
| **`Fig04`** | RAWGraphs 2.1 · Bump + Bar | 四代同题演进与 Wave D.1 跨 4 赛道位次：`V3 (65%)` 与 `V3_DUAL (63%)` 唯二入围 | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig04_four_gen_bump_and_leaderboard.png) · [SVG](./FILES/charts/Fig04_four_gen_bump_and_leaderboard.svg) |
| **`Fig05`** | RAWGraphs 2.1 · Alluvial | `Dev 100` 逐题流转：`V0` 正确 `30/30` 完整保留、未过 `70` 题净救回 `+35` 题零回归 | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig05_dev100_alluvial_flow.png) · [SVG](./FILES/charts/Fig05_dev100_alluvial_flow.svg) |
| **`Fig06`** | RAWGraphs 2.1 · SlopeChart | 7 大工业场景跃升：参数表 `+75.0 pp`、MCode `100%` 满分，诚实暴露跨页行为树 `14.3%` | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig06_nine_strata_slopechart.png) · [SVG](./FILES/charts/Fig06_nine_strata_slopechart.svg) |
| **`Fig07`** | RAWGraphs 2.1 · MatrixPlot | `100` 考题 × `6` 代际 = `600` 枚真源瓦片全量审计指纹，公开零挑题、零回归证据 | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig07_dev100_audit_matrix.png) · [SVG](./FILES/charts/Fig07_dev100_audit_matrix.svg) |
| **`Fig08`** | RAWGraphs 2.1 · Radar + 分基座 | 内部四路方案三大测试基座严格分栏对标，厘清安全核与桌面/运维生态边界 | [03 横评](./03-宽维竞品横评与生态定位.md) | [PNG](./FILES/charts/Fig08_peer_radar_and_roi.png) · [SVG](./FILES/charts/Fig08_peer_radar_and_roi.svg) |
| **`Fig09`** | RAWGraphs 2.1 · Parallel Coords | 内外 7 套系统 7 维全景剖面：6 项核心能力居顶脊，现网运维层与现役平台互补 | [03 横评](./03-宽维竞品横评与生态定位.md) | [PNG](./FILES/charts/Fig09_seven_systems_parallel_coords.png) · [SVG](./FILES/charts/Fig09_seven_systems_parallel_coords.svg) |
| **`Fig10`** | Booktabs · Charticulator Vector | 内外 7 系统 × 12 维 = 84 格全栈能力矩阵，量化安全核验代差与集成接口分工 | [03 横评](./03-宽维竞品横评与生态定位.md) | [PNG](./FILES/charts/Fig10_peer_12dim_capability_matrix.png) · [SVG](./FILES/charts/Fig10_peer_12dim_capability_matrix.svg) |
| **`Fig11`** | RAWGraphs 2.1 · Beeswarm + Box | 单卡 L4 全量 `840` 次推理耗时：`L1/L2 (<100 ms)` 与 `L3 (~445 ms)` 清晰双峰分离 | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig11_l4_latency_beeswarm_boxplot.png) · [SVG](./FILES/charts/Fig11_l4_latency_beeswarm_boxplot.svg) |
| **`Fig12`** | RAWGraphs 2.1 · BubbleChart | 精度 × 中位延迟 (log) × L4 显存三维帕累托前沿：`V1/V2/V4` 均因 `L33` 红线淘汰 | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig12_pareto_bubble_acc_lat_vram.png) · [SVG](./FILES/charts/Fig12_pareto_bubble_acc_lat_vram.svg) |
| **`Fig13`** | RAWGraphs 2.1 · Multi-set Bar | `Full` vs `Raw` 双模式稳健性 + 上游 `CHAMP` 5-LOO 归因（多跳与源码符号各 `-4.0 pp`） | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig13_dual_mode_and_champ_ablation.png) · [SVG](./FILES/charts/Fig13_dual_mode_and_champ_ablation.svg) |
| **`Fig14`** | RAWGraphs 2.1 · BarChart | 单卡 L4 实测峰值 `19.09 GiB`（`V3_DUAL +0.000 MiB`）与 RTX PRO 5000 算术预算（未测） | [04 工程](./04-工程接口、诚实边界与现场放行.md) | [PNG](./FILES/charts/Fig14_vram_measured_and_rtx5000_budget.png) · [SVG](./FILES/charts/Fig14_vram_measured_and_rtx5000_budget.svg) |
| **`Fig15`** | RAWGraphs 2.1 · Dual Bar + Packing | Wave E 跨赛道负结果诊断（`PinLocal 3/4` 数值对仅缺锚点）与 751 项冷签收质量盘子 | [04 工程](./04-工程接口、诚实边界与现场放行.md) | [PNG](./FILES/charts/Fig15_wavee_boundary_and_quality_packing.png) · [SVG](./FILES/charts/Fig15_wavee_boundary_and_quality_packing.svg) |
| **`Fig16`** | RAWGraphs 2.1 · GanttChart | 7 项冷签收里程碑（实心）与 4 项下一阶段实测规划（虚线）及车间放行硬门槛 | [04 工程](./04-工程接口、诚实边界与现场放行.md) | [PNG](./FILES/charts/Fig16_evolution_and_rollout_gantt.png) · [SVG](./FILES/charts/Fig16_evolution_and_rollout_gantt.svg) |
| **`Fig17`** | RAWGraphs 2.1 · BarChartMultiset | 2×2 实验 #1（vs `VectorGraphRAG` 300 对）：大库零 LLM 胜 `+27 pp`，显存与极速诚实落后 | [03 横评](./03-宽维竞品横评与生态定位.md) | [PNG](./FILES/charts/Fig17_2x2_pk_vs_vectorgraphrag.png) · [SVG](./FILES/charts/Fig17_2x2_pk_vs_vectorgraphrag.svg) |
| **`Fig18`** | RAWGraphs 2.1 · BarChartMultiset | 2×2 实验 #2（vs `MCode V1.16` 五赛道）：引导/反事实诚实落后，解剖 W9 57 正则过拒崩盘 | [03 横评](./03-宽维竞品横评与生态定位.md) | [PNG](./FILES/charts/Fig18_2x2_cross_vs_mcode.png) · [SVG](./FILES/charts/Fig18_2x2_cross_vs_mcode.svg) |
| **`Fig19`** | RAWGraphs 2.1 · Bar + Multiset | 历史失利复盘（Blind 200 / 8B / 512 截断）、单 L2 盲区（`432.2/447.4 ms`）与 0 解定理 | [02 实验](./02-实验设计、四代演进与盲评证伪.md) | [PNG](./FILES/charts/Fig19_historical_failures_and_hard_limits.png) · [SVG](./FILES/charts/Fig19_historical_failures_and_hard_limits.svg) |
| **`Fig20`** | RAWGraphs 2.1 · Matrix + Bar | 12 项业界方案商用许可审查（拦 CC BY-NC / 闭源云）、T1 2×2 消融、Z3 去污染与音视频实证 | [01 架构](./01-问题定义与神经符号架构.md) | [PNG](./FILES/charts/Fig20_industry_license_and_data_rigor.png) · [SVG](./FILES/charts/Fig20_industry_license_and_data_rigor.svg) |
