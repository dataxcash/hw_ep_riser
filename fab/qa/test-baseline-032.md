# CARD-032 / CAP-ENGINE-MODEL-ALIGN-V2 — D6 release 测试失败逐项核实

- 日期: 2026-11-30（Asia/Taipei）
- 命令: `cargo test --workspace --release --no-fail-fast`
- 最终日志: `D6-cargo-test-workspace-release-after-repin.log`
- 结果: 37 个 test suite，**789 passed / 6 failed / 2 ignored**。失败仅集中在两个既有目标：
  - `rcore-sch --lib`：**566 passed / 5 failed**
  - `rcore-cli --test card016_s3_fixtures`：**2 passed / 1 failed**（manifest drift 已清零；11 个既有 K1 迁移 case 失败）
- 结论: CAP V2 改动**未新增失败**。5 项 rcore-sch = 外部 key_v2 冻结件 pcb sha 漂移；11 项 card016 = #018 D8/D9 已批 K1 迁移口径，均与 #031 D8 同集合同定性。EXAM manifest 已按 D6 规则 re-pin，`fixtures/cases/expectations` 零改动。

## 1. rcore-sch 现 5 项失败（逐项列名 + 定性）

共同根因: 外部 `key_v2/key_v2.kicad_pcb` 实际 sha `d7f1f95f8797e2211474c321113938f7fa88f242831a56e646fd0243b2f80434`，仓库冻结 pin 为 `bed48db0e035e9f40c4460259b7abf9612d563c2e56bf6d1b2b5fbce02646ed3`。失败全部发生在 pin 校验处 fail-closed（`E_NEGCTL_CAPACITY_PIN`），未进入被测门本体。

| # | 失败测试名（逐字） | panic 位置 | 现象 | 定性 |
|---:|---|---|---|---|
| 1 | `negctl::capacity::tests::n2_all_24_operator_cases_are_caught_with_expected_codes` | `crates/sch/src/negctl/capacity.rs:2856` | 期望 `CAUGHT`，实际 `REJECTED`；`source_paths.pcb ... d7f1f95f != bed48db0` | 外部 key_v2 pcb sha 漂移；pin 闸先于 mutation 闸 |
| 2 | `negctl::capacity::tests::n2_expectation_evidence_is_forced` | `crates/sch/src/negctl/capacity.rs:2925` | 期望 `E_DIFF_GAP`，实际 `E_NEGCTL_CAPACITY_PIN` | 同上；期望证据被 pin 拒绝覆盖 |
| 3 | `negctl::capacity::tests::n2_near_miss_is_control_pass_not_caught` | `crates/sch/src/negctl/capacity.rs:2886` | 期望 `CONTROL-PASS`，实际 `REJECTED` | 同上；near-miss 控制组被 pin 拦截 |
| 4 | `negctl::capacity::tests::n3_capacity_matrix_is_24_plus_8_plus_4_and_golden_locked` | `crates/sch/src/negctl/capacity.rs:2956` | `summary.caught=6` vs 期望 `24` | 同上；矩阵 golden 锁定失败源于同一 pin 漂移 |
| 5 | `pcb::tests::board_review_fixture_a_matches_golden` | `crates/sch/src/pcb.rs:2452` | `board-review-bccba164f715e3db` vs golden `board-review-a8d32cce3baac2b2` | 同上；fixture A 直接读 key_v2 pcb，sha 漂移导致 review run_id 不一致 |

## 2. rcore-cli / card016_s3_fixtures（11 项既有 K1 迁移用例）

- `manifest_ok=True`，`manifest drift=[]`（D6 EXAM re-pin 合规；见 `D6/exam-repin/`）。
- 失败 case（逐字）: `EX-PWR-01`, `EX-R24-G1-01`, `EX-R24-G2-01`, `EX-R24-G3-01`, `EX016-01`, `EX033-01`, `EX033-02`, `EX033-03`, `EX034-03`, `EX035-01`, `NC035-01`。
- 定性: **已批 #018 D8/D9 K1 迁移口径**（schema 中性化 `k1-*`→`rcore-*`、K1 fixture 路径迁移、planner/emit golden 重锚等），与本 CAP 无关；#031 D8 已按同一口径结案（同一 11 项集合）。

## 3. 本 CAP 新增/相关单测（release，全绿）

| 测试组/测试 | 结果 |
|---|---|
| `rcore-model orient`（7 tests，含 TE family 解算、错符号负例、旧四族不变） | **7/7 ok** |
| `rcore-model model_alignment`（6 tests，含正例 + 错偏移/错旋转/错面负例） | **6/6 ok** |
| `rcore-sch device_models`（5 tests，orient→construct `(model)` 写通/缺 ref fail-closed/无 orient 字节不变/冲突） | **5/5 ok** |
| `rcore-cli --test model_alignment_gate`（1 test = 正例 + 2 负例，共 3 检查） | **1/1 ok（3/3 检查）** |
| `plan_io::pair_equalize_tests::equalize_shorter_leg_hits_skew_budget` | ok |
| `plan_io::pair_equalize_tests::equalize_flips_meander_side_to_retreat_from_foreign_copper`（退让） | ok |
| `plan_io::pair_equalize_tests::equalize_fails_closed_when_both_sides_are_blocked` | ok |
| `construct_exec::pair_equalize_gate_tests::construct_gate_{accepts,rejects,ignores}...` | 3/3 ok |
| `construct_exec::tests::dogleg_fanout_places_four_through_vias_on_non_f_lane`（via fanout） | ok |
| `pair::tests::materialize_pair_parallel_gate_passes_and_lands_on_pads` / `..._too_tight_pad_pitch_is_named_error` / `route_pair_goldens_byte_equal` | 3/3 ok |

## 4. 证据文件 sha256

```
b1ad5fc3216aef6e5bee4db44ca4bf1c532d3568a12f35dc48335d3cad8030ec  D6-cargo-test-workspace-release-after-repin.log
c135ec12952ad5b05b4c78287ced57702afce2d6a4efeca96cee52dea960e615  D6-cargo-test-workspace-release.log
00d303fdd3a3f0551e7e23c53c49267cbe8c4ad4e4c3379d7d4797e28913ec0d  D6-targeted-tests.log
8b108e18c3f94652fb132d65e3b215e3b19ead354c6fd61c5cfd42cef23ce3f6  D6/exam-repin/EXAM-SHA256.after-032-D6.json
```
