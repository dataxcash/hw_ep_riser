# m2ep 打样物料包 README（CARD-033 / ECN-20261130-05 / out/fab-033/）

- **项目**: m2ep — PCIe CEM 90° RISER ↔ SlimSAS x8 转接卡（Orin C5 以 EP 呈现）
- **阶段**: 06-construction **D7 重包 / 候选包 — awaiting supervisor fab acceptance**
- **状态**: **未验不得视为可下单；本包不是下单授权。** 监理 fab 验收通过后才转下单授权态。
- **日期**: 2026-11-30（Asia/Taipei）
- **源板**: `source/m2ep_routed_ecn033_final.kicad_pcb`
  - sha256 = `984656f7566484ffaf2c3d1816fcef1a46928a2d0b3d9a07f85a3dd2a554553c`
  - 上游 = `rcore-project/out/06-construction/rectified-033/routed/engine-033/drc-033/board.kicad_pcb`（06 DRC 后最终板，sha 相同）
- **引擎**: `rcore-cli` sha256 = `16e058cecf5b1f600ccb51df5233ef247a6d948117377e1246dc0107e081a852`；HEAD `da2628e1f41b05f317818e4d8a7059cee3206816`；**0 commit**
- **工具**: KiCad 10.0.5（`/mnt/sdb5/opt/kicad/AppDir/bin/kicad-cli`）+ pcbnew Python 3.11
- **自检**: `fab_selfcheck.json` **pass=true**，13/13 Gerber 层齐全，5 个钻带文件，`problems=[]`

> **制造底线（必读）**
> 本板含 **71 个盲/埋孔（49×F.Cu→In2.Cu 盲孔 + 21×B.Cu→In2.Cu 埋孔 + 1×B.Cu→In3.Cu 埋孔）**，不是纯通孔 6L 板；需顺序压合/HDI 类工艺。若板厂不能接盲埋孔，**请勿自行改通孔**，退回工程侧按 RCORE 引擎重跑后再出包。
> 表面处理为 **ENIG（沉金）钉死**。DRC 全量 12 条 warning 均为例行孔距/重复条目（7×hole_to_hole + 5×holes_co_located），逐条见 §5；无 error、无 unconnected、无 silk。
> **BUY-SAMPLE VERIFY：TE 2356320-1 模型接触行距 2.295 mm vs 板上焊盘行距 2.350 mm，按 CAP 裁定不缩放、best-effort；下单前必须用实样核对连接器焊脚/焊盘阵列。** 详见 §4.1。

---

## 1. 板厂下单参数（可直接抄给板厂）

| 项 | 值 | 依据/备注 |
|---|---|---|
| 板框 | **95.00 mm × 35.00 mm**（标称；Gerber job bbox 95.05×35.05 为线宽外扩） | Edge_Cuts profile；CEM 键槽 + 90° 矩形让位切口 |
| 板厚 | **1.60 mm** | gbrjob `BoardThickness=1.6` |
| 层数 | **6 层**（L1 F.Cu / L2 In1.Cu / L3 In2.Cu / L4 In3.Cu / L5 In4.Cu / L6 B.Cu） | gbrjob `LayerNumber=6` |
| 材料 | **FR-4** | gbrjob `Material=FR4` |
| 铜厚 | **1 oz（0.035 mm）各铜层** | gbrjob `Thickness=0.035` |
| 表面处理 | **ENIG（沉金）钉死** | owner 2026-11-30 令；gbrjob `Finish=None` 仅表示 KiCad 未写该字段，不改变本包 ENIG 要求 |
| 金手指 | 插入端 **20°±1.5° 斜边倒角（Bevel）**，上下两面；金手指区禁阻焊、保持清洁 | CEM Rev5.0 Fig 6-5 p107；bevel 位于 y=35 卡缘 |
| 阻焊/丝印 | 双面；阻焊绿色（板厂默认可改），丝印白色 | F/B Mask 负极性，F/B Silkscreen |
| 阻抗控制 | **16 对高速差分 85 Ω ±10%**（PER0–7 / PET0–7）；REFCLK 100 Ω 仅测试点，NC/DNP，不布线 | 最终线宽/间距由板厂按 Dk/介质反算回填 |
| 最小线宽 | **0.09 mm** | gbrjob `MinLineWidth=0.09` |
| 最小间距 | **0.10 mm**（PadToPad / PadToTrack / TrackToTrack）；铜到铜区 0.20 mm | gbrjob `DesignRules` |
| 过孔 | 通孔/盲孔/埋孔混合，共 **1013 孔**（详见 §2.2） | drill_report / fab_selfcheck |
| 插件孔 | J_PERST：**3 × Ø1.0 mm PTH**；J_SLIMSAS：**4 × Ø0.66 mm PTH** 屏蔽脚 | drill_report |
| 安装/定位孔 | **2 × Ø3.2 mm NPTH（M3）** + J_SLIMSAS **2 × Ø1.3 mm NPTH** 定位脚 | drill_report |
| 板边工艺 | 锣边；CEM 键槽 + 90° 矩形让位切口；**不做 45° 斜耳** | Edge_Cuts |
| 拼板 | 单只，不拼板（按 owner 下单数量） | — |
| 层序 | L1 F.Cu / L2 In1.Cu / L3 In2.Cu / L4 In3.Cu / L5 In4.Cu / L6 B.Cu | gbrjob `MaterialStackup` |

---

## 2. 叠层与孔结构

### 2.1 叠层（6L，KiCad 实际压合）

| 层 | 铜厚 | 介质到下铜层 |
|---|---:|---:|
| L1 `F.Cu` | 0.035 mm | 0.274 mm FR4 |
| L2 `In1.Cu` | 0.035 mm | 0.274 mm FR4 |
| L3 `In2.Cu` | 0.035 mm | 0.274 mm FR4 |
| L4 `In3.Cu` | 0.035 mm | 0.274 mm FR4 |
| L5 `In4.Cu` | 0.035 mm | 0.274 mm FR4 |
| L6 `B.Cu` | 0.035 mm | — |

gbrjob 实测：6 铜层各 0.035 mm，5 段介质各 0.274 mm FR4；加双面阻焊约 1.60 mm。Dk/Df、半固化片型号/厚度待板厂 EQ 回填。

### 2.2 钻孔结构（5 个钻带文件，fab_selfcheck 实测）

| 钻带文件 | 类型 | 孔数 | 说明 |
|---|---|---:|---|
| `*-PTH.drl` | 通孔 PTH | **938** | 普通 PTH / 通孔 via / 连接器插件孔 |
| `*-front-in2.drl` | 盲孔 | **49** | F.Cu→In2.Cu，Ø0.20 mm |
| `*-back-in2.drl` | 埋孔 | **21** | B.Cu→In2.Cu，Ø0.20 mm |
| `*-back-in3.drl` | 埋孔 | **1** | B.Cu→In3.Cu，Ø0.15 mm |
| `*-NPTH.drl` | 非金属化 | **4** | 2×Ø1.3 mm 定位 + 2×Ø3.2 mm M3 |
| **合计** | — | **1013** | 通孔 PTH 938 + 盲孔 49 + 埋孔 22 + NPTH 4 |

- 盲/埋孔合计 **71**（49 盲 + 22 埋 = 21×B→In2 + 1×B→In3）。
- 与 fab-032 的 69（48+20+1）相比，本轮 J_PERST 东移后重布线新增 **1×F.Cu→In2 盲孔 + 1×B.Cu→In2 埋孔**；工艺要求不变，均为顺序压合/HDI 类。
- 盲/埋孔、盘中孔、ENIG 属工艺升级项；本包按 owner 已裁口径维持，不自行改通孔。

---

## 3. 包内清单

```
gerber/       13 层 Gerber + .gbrjob
drill/        5 个 Excellon 钻带 + drill_report.txt
bom/          m2ep_bom.csv（逐 ref）+ m2ep_bom_grouped.csv（分组）
position/     m2ep_routed_pos.csv（原生）+ m2ep_routed_pos_normalized.csv（板框归一化）
assembly/     正/背 PDF + SVG（共 4 文件）
render3d/     7 张授权视角 + 2 张焊盘对齐局部图 + manifest/audit
qa/           DRC / construct / quality / skew / model-alignment / anchor / J_PERST 净空证据
source/       源板 .kicad_pcb + .kicad_pro + .kicad_prl
SHA256SUMS.txt 包内文件校验清单（sha256sum -c exit 0）
PROVENANCE.json 工具/命令/源板/run_id 追溯
```

---

## 4. 关键设计/模型注记

### 4.1 BUY-SAMPLE VERIFY：TE 2356320-1 行距 2.295 vs 2.350

- 真实 STEP 体特征提取：`VERTEX_POINT 2698 / 8253`；接触两排模型行距 **2.295 mm**，板上 2×37 pad 行距 **2.350 mm**。
- CAP-ENGINE-MODEL-ALIGN-V2 监理裁定：**不缩放，best-effort 配准**；本包不伪装成 1:1 几何一致。
- v2 registration 实测：max residual **0.054934 mm**、RMS **0.038844 mm**、row-pitch error **0.055000 mm**、seat z **≈0**、opening outward **true**。
- 局部渲染 anchor 机检：**74/74** 个 contact anchor 落在焊盘像素内，max **0.054934 mm**（阈值 0.08）。
- **下单前必须 BUY-SAMPLE VERIFY**：U10A474250T 连接器实物、TE 2356320-1 图纸/焊脚阵列、焊盘 2.35 mm 行距与模型 2.295 mm 的工艺容差；不得仅凭模型渲染放行。

### 4.2 J_PERST 新位、净空与三脚功能丝印

- J_PERST 由 TP3 以东空带、由 03 引擎闸裁决落位：footprint anchor **`(71.795, 17.995)` mm**，plan center **`(71.795, 20.535)` mm**；x≥60，避开 y≈5.47 passives 行与 TP1-3。
- 对 J_SLIMAS 80 个焊盘的 **最小 pad-bbox 净距 = 35.237 mm ≥ 10.0 mm**；与 R6 的 pad-bbox 净距 5.147 mm。
- 三脚功能丝印已标齐（功能性丝印允许，kicad DRC silk=0）：
  - pin1：`1 PERST_BUF J30.32`
  - pin2：`2 GND J30.20`
  - pin3：`3 NC`
- 丝印文字位于 J_PERST 左侧（x=69.595 mm），随器件东移；与焊盘/阻焊无 silk DRC 违规。

### 4.3 16 对高速差分 skew

板上实测：**16/16 PASS，max skew = 0.100 mm ≤ 0.127 mm**（`qa/pair_skew_board.json`）。明细见 §6。

### 4.4 DRC

- **error 0 / unconnected 0 / silk 0**。
- 全量 **12 warning**：`7×hole_to_hole + 5×holes_co_located`，逐条见 §5；均已在 D6 按 #031/#030 先例裁接受。
- 卡闸口径 = kicad-cli DRC；引擎严格 silk-check 的 `16+1+7` 为 #031/#030 同基线，见 `qa/silk-check-engine.json`。

### 4.5 model-alignment v2 / 渲染闭环

- 真实板正例 **PASS**；错偏移 / 错旋转 / 错面别 / rx+90 面翻负例全部 **FAIL**（`qa/model-align-v2-gate.json`）。
- 局部渲染：`render3d/view_local_iso_annotated.png` + `render3d/pad-align-anchors-annotated.png`（render-local 并入，本轮重出）。
- 全板 `view_top_facing.png` 经引擎 `board render-audit`：**PASS**，dark-body ratio `1.1524× #031` 基线（阈值 0.5），`errors=[]`。

---

## 5. DRC 全量 12 warning（逐条披露，禁止静默 waiver）

| # | 类型 | 对象 / 位置 | 实测 | 定性 |
|---:|---|---|---:|---|
| 1 | `holes_co_located` | Via [P3V3_CEM] on F.Cu - B.Cu @(62.2,5.8) ↔ Via [P3V3_CEM] on F.Cu - B.Cu @(62.2,5.8) | co-located | 重复条目/同点 |
| 2 | `holes_co_located` | Via [P3V3_CEM] on F.Cu - B.Cu @(69.9,5.5) ↔ Via [P3V3_CEM] on F.Cu - B.Cu @(69.9,5.5) | co-located | 重复条目/同点 |
| 3 | `hole_to_hole` | Via [GND] on F.Cu - B.Cu @(71.475,21.025) ↔ PTH pad 2 [GND] of J_PERST @(71.795,20.535) | 0.0000 mm | 孔距 warning |
| 4 | `hole_to_hole` | Via [GND] on F.Cu - B.Cu @(26.55,12.0) ↔ Via [GND] on F.Cu - B.Cu @(26.475,12.025) | 0.0000 mm | 孔距 warning |
| 5 | `holes_co_located` | Via [PERST_BUF] on F.Cu - B.Cu @(71.8,18.0) ↔ Via [PERST_BUF] on F.Cu - B.Cu @(71.8,18.0) | co-located | 重复条目/同点 |
| 6 | `hole_to_hole` | PTH pad 1 [PERST_BUF] of J_PERST @(71.795,17.995) ↔ Via [PERST_BUF] on F.Cu - B.Cu @(71.8,18.0) | 0.0000 mm | 孔距 warning |
| 7 | `hole_to_hole` | PTH pad 1 [PERST_BUF] of J_PERST @(71.795,17.995) ↔ Via [PERST_BUF] on F.Cu - B.Cu @(71.8,18.0) | 0.0000 mm | 孔距 warning |
| 8 | `holes_co_located` | Via [PERST_BUF] on F.Cu - B.Cu @(74.6,17.2) ↔ Via [PERST_BUF] on F.Cu - B.Cu @(74.6,17.2) | co-located | 重复条目/同点 |
| 9 | `holes_co_located` | Via [REMOTE_PERST_N] on F.Cu - B.Cu @(59.9,5.1) ↔ Via [REMOTE_PERST_N] on F.Cu - B.Cu @(59.9,5.1) | co-located | 重复条目/同点 |
| 10 | `hole_to_hole` | PTH pad 1 [PERST_BUF] of J_PERST @(71.795,17.995) ↔ Via [PERST_BUF] on F.Cu - B.Cu @(71.8,18.0) | 0.0000 mm | 孔距 warning |
| 11 | `hole_to_hole` | PTH pad 1 [PERST_BUF] of J_PERST @(71.795,17.995) ↔ Via [PERST_BUF] on F.Cu - B.Cu @(71.8,18.0) | 0.0000 mm | 孔距 warning |
| 12 | `hole_to_hole` | Via [GND] on F.Cu - B.Cu @(71.475,21.025) ↔ PTH pad 2 [GND] of J_PERST @(71.795,20.535) | 0.0000 mm | 孔距 warning |

> 以上均为 warning 级孔距/重复条目，不影响 0 error / 0 unconnected / 0 silk；按 #031/#030 先例由监理裁定“原型可制造 / 量产前优化”。本包不自行 waiver。

---

## 6. 16 对高速差分 skew 实测

| pair | P (mm) | N (mm) | skew (mm) | ≤0.127 |
|---|---:|---:|---:|:---:|
| PET0 | 27.0500 | 27.0500 | 0.0000 | ✅ |
| PET1 | 30.2500 | 30.2500 | 0.0000 | ✅ |
| PET2 | 28.8500 | 28.8500 | 0.0000 | ✅ |
| PET3 | 31.0500 | 31.0500 | 0.0000 | ✅ |
| PET4 | 37.4500 | 37.4500 | 0.0000 | ✅ |
| PET5 | 39.3500 | 39.2500 | 0.1000 | ✅ |
| PET6 | 40.1500 | 40.1500 | 0.0000 | ✅ |
| PET7 | 42.2500 | 42.2500 | 0.0000 | ✅ |
| PER0 | 31.5707 | 31.5707 | 0.0000 | ✅ |
| PER1 | 32.1707 | 32.2707 | 0.1000 | ✅ |
| PER2 | 33.3707 | 33.3707 | 0.0000 | ✅ |
| PER3 | 33.3707 | 33.3707 | 0.0000 | ✅ |
| PER4 | 38.7707 | 38.7707 | 0.0000 | ✅ |
| PER5 | 40.6707 | 40.6707 | 0.0000 | ✅ |
| PER6 | 39.6707 | 39.6707 | 0.0000 | ✅ |
| PER7 | 46.9707 | 46.9707 | 0.0000 | ✅ |
| **合计** | — | — | **max 0.1000** | **16/16 PASS** |

- 机器证据：`qa/pair_skew_board.json`（sha 见 `SHA256SUMS.txt`）。
- REFCLK 单端披露：`CEM_REFCLK_P/N` 与 `TP_REFCLK_P/N` 为单端 NC/测试网，不属 16 对差分锚；长度差仅作披露，不 waiver、不混入 16 对统计。

---

## 7. 渲染包（7 张 D7 + 2 张局部并入）

| 文件 | 说明 |
|---|---|
| `render3d/view_top_facing.png` | Top 俯视：TE 实体、J_PERST 新位与三脚丝印、金手指整体 |
| `render3d/view_bottom_facing.png` | Bottom 仰视：背面铜/丝印与板边结构 |
| `render3d/view_iso_front.png` | 3D 斜视（front）：整板与金手指 |
| `render3d/view_iso_slimsas_side.png` | 3D 斜视（SlimSAS side）：TE 连接器低斜视 |
| `render3d/view_iso_edge.png` | 3D 斜视（edge）：板边/厚度/连接器外伸 |
| `render3d/view_edge_goldfinger.png` | 金手指边缘特写：CEM x16 与 20° bevel |
| `render3d/view_slimsas_outward_annotated.png` | SlimSAS 朝外标注：TE 实体入画 + mating face outward + 金手指标注 |
| `render3d/view_local_iso_annotated.png` | 焊盘对齐局部斜视（render-local 并入）：TE 接触尾与 pad field |
| `render3d/pad-align-anchors-annotated.png` | 焊盘对齐 anchor 标注（render-local 并入）：74/74 anchors, max 0.0549 mm |

- 机器清单：`render3d/render-manifest.json`；渲染日志：`render3d/render.log`；全板审计：`render3d/render-audit.json`。
- 朝外标注：TE 2356320-1 实体入画；mating face outward；金手指 CEM x16 标注在图中可见。

---

## 8. 复现命令

```bash
cd /home/fila/jqdDev_2025/ic_hw/m2ep
export PATH=/home/fila/.cargo/bin:$PATH

# 1) 出包（源板已固定，sha 见页首）
FAB=$PWD/rcore-project/out/fab-033
OUT_ROOT=$FAB "$FAB/tools/export_fab.sh" \
  "$FAB/source/m2ep_routed_ecn033_final.kicad_pcb"

# 2) 7 视角渲染 + 朝外标注
export KICAD10_3DMODEL_DIR=/tmp/modelroot031b
"$FAB/render3d/make_render3d.sh" \
  "$FAB/source/m2ep_routed_ecn033_final.kicad_pcb"

# 3) 引擎全板渲染审计（以 #031 Top 为基线）
rcore-cli board render-audit \
  --in "$FAB/render3d/view_top_facing.png" \
  --manifest "$FAB/render3d/render-audit-manifest.json" \
  --baseline "$PWD/rcore-project/out/fab-031/render3d/view_top_facing.png" \
  --out "$FAB/render3d/render-audit.json"

# 4) 校验
cd "$FAB" && sha256sum -c SHA256SUMS.txt
```

---

## 9. 回归/测试口径（本轮引擎码零改）

- 电气域零变机检：与 fab-032 源板对比，17 个器件引用、273 个 pad→net 分配、81 个 net 名称**逐项一致**；仅布线几何因 J_PERST 东移重布而不同（`qa/electrical-equivalence.json`）。
- 本轮 CARD-033 只改项目侧布局分区/board YAML 与重跑 03-06 项目链；**引擎源码零改动**，BIN sha 与 #032 相同 `16e058ce…`。
- 因此全量 release 回归沿用 #032 同 BIN 账：**789 passed / 6 failed / 2 ignored**；`rcore-sch` 5 项外部 key_v2 pcb sha 漂移（`d7f1f95f…` vs 冻结 pin `bed48db0…`）+ card016 11 项已批 K1 迁移 case；逐项名见 `qa/test-baseline-032.md`（由 #032 同 BIN 结转）。
- 八探针 8/8 run_id 全锚、construct-pair 251-error 活负例 exit 5 报红：同 #032 BIN 证据结转；本轮不重跑引擎码。
- 本轮 06 实测：44/44 网 routed；GND stitch **applied 904 / blocked 442（全部具名）**；construct `layout-construct-f2f85696b1000e72` pass=true。

---

## 10. 红线自检

- **0 commit**；引擎 HEAD `da2628e1…`，工作树含他线并行改动（199 项），未 revert/clean。
- `fab-031/`、`fab-032/`、`engine-031/`、`rectified-032/` 既有证据未覆盖/未改动；`out/fab-033/` 为新建目录。
- golden 只读；手画版三件 `8bf4ccbf… / a06e0b8f… / b0446413…` 未动。
- 出包/渲染工具仅为项目侧只读导出/视图 aid；**无项目侧布线/加铜/等长/设计生成**。
- 本包为**候选包**：awaiting supervisor fab acceptance；未验不得下单。

---

## 11. 校验与证据

```
fab_selfcheck.json       pass=true, 13/13 layers, 5 drill files, 1013 holes, problems=[]
SHA256SUMS.txt           sha256sum -c exit 0
source board sha256      984656f7566484ffaf2c3d1816fcef1a46928a2d0b3d9a07f85a3dd2a554553c
rcore-cli sha256         16e058cecf5b1f600ccb51df5233ef247a6d948117377e1246dc0107e081a852
render-audit             PASS, ratio_vs_baseline=1.1524, errors=[]
```
