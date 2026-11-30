# CARD-033 / ECN-20261130-05 — D7 fab-033 重包与渲染报告

- 日期: 2026-11-30（Asia/Taipei）
- 状态: **D7 DELIVERED — 候选包已出，停等监理 fab 验收；未验不得下单**
- 源板: `source/m2ep_routed_ecn033_final.kicad_pcb`
- 源板 sha256: `984656f7566484ffaf2c3d1816fcef1a46928a2d0b3d9a07f85a3dd2a554553c`
- 上游: `rcore-project/out/06-construction/rectified-033/routed/engine-033/drc-033/board.kicad_pcb`（同 sha）
- 引擎 BIN sha256: `16e058cecf5b1f600ccb51df5233ef247a6d948117377e1246dc0107e081a852`（HEAD `da2628e`，0 commit）
- KiCad: `/mnt/sdb5/opt/kicad/AppDir/bin/kicad-cli` 10.0.5；pcbnew Python 3.11.2

## 1. 出包结果

| 项 | 实测 |
|---|---:|
| Gerber 层 | 13/13，另加 `.gbrjob` |
| 钻带文件 | 5 |
| 总孔数 | 1013 |
| PTH 通孔 | 938 |
| 盲孔 | 49（F.Cu→In2.Cu） |
| 埋孔 | 22（21×B.Cu→In2.Cu + 1×B.Cu→In3.Cu） |
| NPTH | 4 |
| BOM | 17 行 / 13 组 |
| 坐标 | 17 行，原生 + 归一化 |
| 装配图 | 正/背 PDF + SVG，共 4 文件 |
| `fab_selfcheck.json` | pass=true，problems=[] |
| `SHA256SUMS.txt` | `sha256sum -c` exit 0（外部日志 `rcore-project/out/card033/evidence/fab-033-sha256sum-check.log`） |
| 包文件数 | 89（含 SHA256SUMS.txt） |

- 盲/埋孔较 fab-032 的 69 增加 2（本轮 J_PERST 东移重布线新增 1 盲 + 1 埋）；README §2.2 已披露，工艺要求不变。

## 2. 渲染

- 7 张授权视角全部落 `render3d/`：
  `view_top_facing.png` / `view_bottom_facing.png` / `view_iso_front.png` / `view_iso_slimsas_side.png` / `view_iso_edge.png` / `view_edge_goldfinger.png` / `view_slimsas_outward_annotated.png`
- render-local 两张并入：`view_local_iso_annotated.png` / `pad-align-anchors-annotated.png`
- 机器清单：`render3d/render-manifest.json`
- 全板 `view_top_facing.png` 经 `rcore-cli board render-audit`：**PASS**，`ratio_vs_baseline=1.1524`，`errors=[]`
- 朝外标注：TE 2356320-1 实体入画；mating face outward；金手指 CEM x16 标注在图中可见（本轮已修正标注箭头指向，见 `view_slimsas_outward_annotated.png`）
- 焊盘对齐局部：74/74 anchors 在焊盘像素内，max 0.054934 mm（`qa/anchor-check.json`）

## 3. README 必含项核验

- [x] BUY-SAMPLE VERIFY：模型接触行距 2.295 mm vs 焊盘 2.350 mm，不缩放 best-effort，已披露
- [x] 12 warning 表：7×hole_to_hole + 5×holes_co_located，逐条列名/坐标/实测
- [x] 盲埋孔结构：本轮 71 = 49 + 21 + 1，顺序压合/HDI 警告，并披露较 fab-032 69 的 +2 来源
- [x] ENIG 维持：README/板厂参数钉死；gbrjob `Finish=None` 已解释
- [x] J_PERST 新位净空：min 35.237 mm ≥ 10.0 mm；三脚功能丝印 `1 PERST_BUF J30.32 / 2 GND J30.20 / 3 NC`
- [x] 16/16 pair skew max 0.100 mm 明细
- [x] 源板/BIN/PROVENANCE/复现命令/SHA 校验说明

## 4. 红线自检

- 引擎仓 0 commit；未 revert/clean 他线并行改动（工作树 199 项）。
- 未改 `fab-031/`、`fab-032/`、`engine-031/`、`rectified-032/` 既有证据；未改 01/02 电气域与铜皮。
- golden 只读；手画版三件未动。
- 本包仅由引擎源板 + 只读导出/渲染/汇总工具生成；无项目侧设计生成。
- **候选包状态：awaiting supervisor fab acceptance；PASS 前不是下单授权。**

## 5. 停等监理 fab 验收

1. 验收源板 sha 与包内 13 层 Gerber / 5 钻带 / BOM / 坐标 / 装配图。
2. 验收 7 张渲染与 2 张焊盘对齐局部图（尤其 `view_slimsas_outward_annotated.png` 的 TE 实体/朝外语义、`pad-align-anchors-annotated.png` 的 74/74）。
3. 验收 README 的 BUY-SAMPLE VERIFY / 12 warning / 盲埋 71 / ENIG / J_PERST 净空+三脚丝印披露。
4. `sha256sum -c SHA256SUMS.txt` exit 0。
