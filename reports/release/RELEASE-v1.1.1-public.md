# Christos 1.1.1 公开发布说明（2026-11-29）

> 产品名：**Christos（炼膏师）**；内部包名与命令仍为 `chemreact`。
> 本版对应 GitHub 标签 `v1.1.1`；`v1.1.0` 保留。

> **本仓库不包含论文正文、图件与投稿材料。** 论文通过单独渠道提交，不随本仓分发。

## 一、这一版是什么

1.1.0 之后的**可复现性补丁**。引擎与规则库没有变化；这一版把“专家从 GitHub 下载后能跑出什么”补完整了。

- 随仓分发基准数据：`data/benchmark/`（USPTO-50k 目标、官方 test split、两个逆向模板库）。
- 随仓分发 31 条炮制留出集专用子集：`data/tcm_holdout.db`（56 个 seed/target，约 524 KB），留出集现在可以独立复跑。
- 新增 `README.md`、`PUBLIC_REPRO.md`、`TEST_EXAMPLES.md`、`requirements.txt`、`LICENSE`，写清能复现/不能复现的边界。
- `libs/rdchiral` 随仓分发；`start_ui.bat` 与命令行入口不再写死作者路径。
- 方剂库缺失时按空库处理，不再在单味药预测时抛警告；补齐 `mined_top_template_conditions.json`。
- 新增 `reports/holdout_rule_families_status_20261127.md`，记录五个规则族已实现，以及 r1/r3 的选择性权衡。

## 二、复现数字（2026-11-27 重跑）

| 项目 | 结果 |
|---|---|
| 正向 USPTO-50k，50,016 | 92.01%（基线 55.53%，立体关 82.77%） |
| 官方 test split，4,993 | 91.71% any-position（top-1 43.28% 仅诊断） |
| 逆向覆盖，5,002 / 50,016 | 94.74% / 79.81% |
| 多步，深度 ≤2 / ≤3 | 47.67% / 72.33%（路线找回） |
| 炮制留出集，r1 | 21 条阳性中 20 条骨架级命中（95.2%）；10 条负对照不计分 |
| 炮制留出集，r3（开发配置） | 21/21 阳性；负对照 9/10 也出产物 |

## 三、怎么复核

从仓库根目录：

```powershell
pip install -r requirements.txt

$env:CHEMCREACT_BENCH_OUT='out'
python -I tools\paper_bench_50k_forward.py 100000 4
python -I tools\paper_bench_official_test.py 2
python -I tools\paper_bench_50k_coverage.py 4 data/benchmark/lib_uspto50k_excl_v2.jsonl 10
python -I tools\paper_bench_50k_coverage.py 4 data/benchmark/lib_uspto50k_excl.jsonl 1

$env:CHEMCREACT_TCM_DB='data\tcm_holdout.db'
python -I tools\run_holdout_paozhi.py --mode evidence --rounds 1
python -I tools\score_holdout_presence.py reports\holdout_paozhi_20261127.json `
  reports\holdout_paozhi_20261127_structure_supplement_20261127.json
```

完整命令、耗时和“不能复现的部分”见 `REPRODUCE.md` 与 `PUBLIC_REPRO.md`；可复制的测试样例见 `TEST_EXAMPLES.md`。

## 四、发布闸门

本次发布闸门记录：`reports/benchmarks/release-0820623-20261129-1632.json`（quick 档，dirty 0，verdict pass）：safety ERROR 0 / WARN 14；holdout 23/31 consistent；smoke 45/45/49/45/83/45/45/824；forward 0.8659（600 条子集，不能与 50,016 条的 92.01% 直接比较）；official 0.91（any-position；top-1 0.4167 仅诊断）；rerank 0.93 / 0.7567 / 0.9167（可选重排序）；multistep 0.56（路线找回）。

## 五、已知边界

1. **没有实验室验证。** 31 条炮制留出集只是文献定性检验，样本小。
2. **特异性缺陷。** 引擎分不清“会不会反应”；r3 能找全阳性，但 10 条负对照里 9 条也出产物。当前验收只要求文献产物必须出现，不要求抑制假阳性。
3. **条件层只标注。** 不预测速率、产率或选择性。
4. **多步与方剂覆盖不能从公开仓独立复现。** 缺 ORD 砌块索引和 `formula_db.json`，缺口逐项列在 `PUBLIC_REPRO.md`。
5. **论文不随本仓分发。**

## 六、引用

见 `CITATION.cff`（1.1.1，2026-11-29）。本版 DOI：`10.5281/zenodo.24647020`；所有版本：`10.5281/zenodo.23499423`。GitHub Release：https://github.com/VegFisx/Christos/releases/tag/v1.1.1。
