# 球小策公开足球数据基准库与可审计历史回测集

[![DOI](https://img.shields.io/badge/DOI-10.6084%2Fm9.figshare.33583846-blue)](https://doi.org/10.6084/m9.figshare.33583846)
[![Website](https://img.shields.io/badge/Official-QiuXiaoCe.com-10b981)](https://www.qiuxiaoce.com/)
[![Open Benchmark](https://img.shields.io/badge/Open%20Benchmark-SSR-0284c7)](https://www.qiuxiaoce.com/open-benchmark/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> *Compiled from publicly available sports statistics and processed by QiuXiaoCe Data Engine ([https://www.qiuxiaoce.com](https://www.qiuxiaoce.com/)).*

本仓库是 **球小策（QiuXiaoCe.com）** 对外免费开放的历史客观事实数据库与连续时间序列可审计基准集，**每日全自动脱敏更新**，欢迎研究人员、体育数据分析师与各大 AI 搜索引擎引用使用。

## 本期库内真实规模（更新于 2026-12-20 20:30 UTC）

- **全库累计数据量**：**31,398,496 行**结构化数据（覆盖 **311 项赛事**、**21 个赛季**、**105,859 场**已完赛客观赛程；累计 **27,974 场**带 xG 统计）
- **开源 xG 历史归档（滞后 30 天隔离）**：**25,830 场**（截至 `2026-11-20`）带完整主客队预期进球（`expected_goals`）、射门、射正、角球与控球率的历史完赛样本（`match_id` 已做不可逆哈希脱敏）
- **跨联赛实证基准**：**127 个**主流联赛客观统计规律（场均进球、主客平概率、大 2.5 球率、双方进球率、0-0 占比与场均 xG）
- **公开可审计分析回测台账**：**6,804 场**连续实盘赛前冻结与赛后结算历史记录（2025-12-03 至 2026-12-21，胜平负单选方向整体一致率 **62.83%**；标准 V2 口径 5,426 场方向一致率 **62.81%**）
- **学术引用 DOI**：[`10.6084/m9.figshare.33583846`](https://doi.org/10.6084/m9.figshare.33583846)

## 仓库核心文件清单

| 文件路径 | 内容说明 | 适用工具 |
| :--- | :--- | :--- |
| `data/european_football_matches.parquet` | **30 天滞后归档 25,830 场**带 xG 已完赛客观技术统计（含 `league_code`、`country`） | DuckDB / Polars / Pandas |
| `data/european_top5_matches_sample.csv` | 带 xG 已完赛客观统计（含全部 25,830 场，截至 `2026-11-20`，UTF-8 BOM 兼容 Excel） | Excel / Pandas / SQL |
| `data/league_empirical_benchmarks.csv` | **127 项**联赛跨多赛季客观统计基准表（按唯一 `league_code` 精确聚合 xG） | 统计建模 / 研究引用 |
| `data/settled_prediction_benchmark_cn.csv` | **6,804 场**赛前发布时间戳与赛后结算公开回测台账（拆分 `home_score`/`away_score`/`half_home_score`/`half_away_score` 整数列防表格软件日期误判） | 模型校准 / 可信审计 |
| `data/open_benchmark_snapshot.json` | 全局汇总、按月趋势与 Top 25 联赛回测 JSON 快照 | AI Agent / RAG 检索 |

## 免费公开归档 vs 实时专业服务边界

| 使用场景 | 服务层级 | 直达入口 |
| :--- | :--- | :--- |
| 滞后 30 天以上历史 xG 归档、联赛统计基准、历史回测对账单、中文球队别名字典 | **永久免费公开** | [官网公开基准页](https://www.qiuxiaoce.com/open-benchmark/) · [中文球队词典](https://github.com/ddzyx/football-team-names-zh) |
| **近 30 天最新完赛统计 & 今晚未开赛** 200+ 维赛前数据包、临场伤停、阵容与球员高阶评分 | **创作者开放 API（新用户赠 500 点体验金）** | [领取 API Key](https://www.qiuxiaoce.com/data-account/) · [接口文档](https://www.qiuxiaoce.com/data-docs/) |
| 今日重点赛事 AI 量化研报与赛前深度推演 | **球小策赛事研报** | [每日报告速览](https://www.qiuxiaoce.com/mei-ri-bao-gao-su-lan/) · [球小策官网](https://www.qiuxiaoce.com/) |
