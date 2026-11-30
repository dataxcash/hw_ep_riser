# CARD-033 / ECN-20261130-05 — D6 全链重跑与终验证据

- 日期: 2026-11-30（Asia/Taipei）
- 卡: `supervision/CARD-033`（owner 授权监理自裁；ECN-20261130-05）
- 状态: **D6 DELIVERED — 03/04/05/06 全绿，07 已知项具名披露，停等监理终验**
- 引擎 BIN: `16e058cecf5b1f600ccb51df5233ef247a6d948117377e1246dc0107e081a852`（双路径一致）
- 引擎 HEAD: `da2628e1f41b05f317818e4d8a7059cee3206816`，**0 commit**
- 源板（DRC 后）: `drc-033/board.kicad_pcb` sha `984656f7566484ffaf2c3d1816fcef1a46928a2d0b3d9a07f85a3dd2a554553c`

## 0. 结论

J_PERST 由 03 引擎闸在 TP3 以东空带落位（footprint anchor `(71.795, 17.995)`，plan center `(71.795, 20.535)`，x≥60）；三脚功能丝印 `1 PERST_BUF J30.32 / 2 GND J30.20 / 3 NC` 已随封装落板。03/04/05/06 重跑全绿：44/44 网 routed，16/16 PAIR skew max 0.100 mm，DRC **0 error / 0 unconnected / silk 0**（12 warning 全为孔距/重复条目，逐条具名），model-alignment v2 正例 PASS + 四负例 FAIL，局部渲染 anchor 74/74、max 0.054934 mm。J_PERST 到 J_SLIMSAS pad 最小净距 **35.237 mm ≥ 10.0 mm**。

## 1. 03/04/05 重跑

| 阶段 | run_id | 结果 | sha256 |
|---|---|---|---|
| 03 gen | `layout-gen-db8a138dd8b8a95d` | pass=true, errors=[] | `7c0f1b69…` |
| 03 audit | `layout-audit-ed39c0370edfd99e` | pass=true, errors=[] | `07b1e06b…` |
| 03 quality-plan | `layout-quality-0575d1958b8159a7` | pass=true, errors=[] | `1a69e236…` |
| 03 check | `layout-check-0e0cf36ffcffe681` | pass=true, errors=[] | `aaafe023…` |
| 04 diff-pairs | `diff-pairs-03c8b077a5a2b40f` | pass=true, errors=[] | `2e3bd4d4…` |
| 04 capacity 6L | `capacity-plan-6d9dce3fdb9ee72d` | pass=true, over_capacity=[] | `cc8badf4…` |
| 04 capacity 4L | `capacity-plan-c4c84c725cde0724` | pass=true, over_capacity=[] | `3c92eafc…` |
| 04 audit-plan | `plan-audit-094f90a52f37b35e` | pass=true, errors=[] | `e904a0c2…` |
| 05 construction plan | `layout-construction-60f7d62463290873` | pass=true, errors=[] | `7bc7322e…` |

- 03 plan 中 J_PERST zone=`perst_header`，plan center `(71.795,20.535)`，bbox `[70.0,16.2,73.59,24.87]`；D1 `(75.615,17.175)`、R6 `(78.57,16.67)` 同区。03 `self_check.pass=true`，`reconciliation` 17/17 对齐。

## 2. 06 construct / DRC / quality / skew

- construct: `layout-construct-f2f85696b1000e72`，pass=true，errors=[]，coverage 44/44；machine routes 9259 tracks / 98 vias；`rip_up.applied=0`；GND stitch **applied 904 / blocked 442（全部具名 E_CONSTRUCT_STITCH_BLOCKED）**。
- construct PCB: `construct/m2ep_engine_routed_033.kicad_pcb` sha `3c0dc6875e930f566a620a17c59cce185e519e61bdfcbef31654964e79543506`。
- 最终 DRC 板: `drc-033/board.kicad_pcb` sha `984656f7…`。
- DRC（kicad-cli 10.0.5）:
  - `drc-error-only.json`: **0 violations / 0 unconnected**，exit 0。
  - `drc-all.json`: **12 warning = 7×hole_to_hole + 5×holes_co_located**，0 error / 0 unconnected / silk 0，sha `d2d3d100…`。
  - 12 条逐项见 `drc_all.json`；本轮新增 J_PERST 新位附近 4 条同类孔距/重复条目（pad1-via、pad2-via），均按 #031/#030 先例具名披露，不静默 waiver。
- quality-routed: `layout-quality-da0cea3e629a9ff3`，pass=true，errors=[]，sha `c8344434…`。
- pair skew（pcbnew GetLength 逐网求和）: **16/16 PASS，max 0.100 mm**（PET5 / PER1 各 0.1；limit 0.127），sha `0e289431…`。
- kicad DRC silk = **0**；引擎严格 `board silk-check` 仍 `16 pad-overlap + 1 silk-overlap + 7 value`，与 #031/#030 同基线，卡闸口径为 kicad DRC silk 0。

## 3. model-alignment v2 / 渲染闭环

正例（真实 TE STEP VERTEX_POINT 2698）：

| 指标 | 实测 | 阈值 |
|---|---:|---:|
| as-built max residual | **0.054934 mm** | ≤0.080 |
| RMS residual | **0.038844 mm** | ≤0.050 |
| row pitch model / pad | 2.295 / 2.350 | — |
| row pitch error | **0.055000 mm** | ≤0.080 |
| seat mean z | **0.000000 mm** | ≤0.150 |
| opening outward | **true** | — |

- 正例 `model_alignment.json` verdict=PASS / error_count=0，board_sha `984656f7…`。
- 四负例（当前板实测，均 exit 1 / FAIL）:
  - `wrong-offset-y+1mm` → `E_MODEL_ALIGNMENT_REGISTRATION_MAX, _RMS`
  - `wrong-rotation-rz0` → `..._MAX, _RMS, _OPENING`
  - `wrong-face-z-2.62` → `..._FEATURES_MISSING`
  - `wrong-face-flip-rx90` → `..._FEATURES_MISSING`
- 局部渲染 anchor 机检：**74/74** 个 contact anchor 落在焊盘像素内，max **0.054934 mm**（threshold 0.08）；`anchor-check.json` pass=true。

## 4. J_PERST 净空与三脚丝印

- J_PERST pad bbox 到 J_SLIMSAS 80 pad bbox 最小距离 **35.236871 mm**（锚 ≥10.0 mm，pass=true）；最近点 pad1 perst ↔ S2 shield pad。
- 其余器件披露（pad-bbox 距离）：R6 5.147 mm、D1 1.620 mm、TP1 13.797 mm、TP2 15.994 mm、TP3 11.446 mm。
- 板内 F.Silkscreen 文本实测：
  - `1 PERST_BUF J30.32` @ `(69.595,17.995)`
  - `2 GND J30.20` @ `(69.595,20.535)`
  - `3 NC` @ `(69.595,23.075)`
- kicad DRC silk 0；三脚标齐不引入 silk error。

## 5. 07 已知项（不静默）

- `board-review` run `board-review-666900c45e9eba90` 顶层 pass=false，唯一错误：
  `E_BOARD_REVIEW_OUT_OF_BOARD: ["H1","H2","J_SLIMSAS"]`。
  - H1/H2：M3 安装孔封装外框越板边（与 #031/#032 同族机械封装口径）；
  - J_SLIMSAS：0.5 mm 屏蔽脚/模型机械搭边探出（封装实体需要，非铜/网络越界）。
- `audit-pcb` run `layout-audit-720902e971139fbd` 顶层 pass=true、errors=[]；其 `board_fit` 子项对 J_SLIMSAS 同样报 `fits=false`（同一 known delta），`check_placement` 仅此一项。
- 结论：这是渲染/机械封装 out-of-board 口径差，不是电气或 DRC 硬错误；已在 README/07 具名披露，交监理裁定，不静默。

## 6. 电气域零变（机检）

- 与 fab-032 源板对比：17 个器件引用、273 个 pad→net 分配、81 个 net 名称**逐项一致**；仅布线几何因 J_PERST 东移重布而不同。
- 证据: `rcore-project/out/fab-033/qa/electrical-equivalence.json`（footprint_refs_equal=true / pad_net_assignments_equal=true / net_names_equal=true / pad_net_diffs=[]）。

## 7. 红线自检

- 0 commit；引擎仓 HEAD `da2628e1…`，他线并行改动未 revert/clean。
- `fab-032/**`、`rectified-032/**`、`fab-031/**`、`engine-031/**` 未改。
- golden 只读；手画版三件 `8bf4ccbf…/a06e0b8f…/b0446413…` 未动。
- 本轮只改项目侧 CARD-033 批准范围（布局分区/board YAML + 03-06 项目产物），无项目侧设计生成，无引擎源码改动。
