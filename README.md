# 中美利率与 CPI 数据快照（月度）

本仓库只存放自动更新的数据快照与来源说明，不含代码、账号或密钥。
供「观澜」程序（原名《中美利率与CPI四曲线》）经 jsDelivr CDN 读取。

## data.csv（约 1990-01 起的全量月度历史）

表头 `month,cn_rate,cn_cpi,us_ff,us_cpi`；一行一个月；数值为空表示该月官方尚未发布。

| 列 | 系列 | 口径与来源 |
|---|---|---|
| month | 月份 | YYYY-MM，1990-01 起 |
| cn_rate | 中国利率（%） | 一年期贷款基准利率；2019-08 起 1 年期 LPR（贷款市场报价利率）。取每月最后一个自然日生效的值。来源：中国人民银行、全国银行间同业拆借中心（中国货币网） |
| cn_cpi | 中国CPI同比（%） | 月度同比。1998 年起取国家统计局月度数据库“上年同月=100”（1 月亦有值）；1990-01 至 1997-12 国家统计局线上月度库无值，取 IMF（IFS 血统）月度同比（推算值，与官方值不同源） |
| us_ff | 美国联邦基金利率（%） | 有效联邦基金利率（EFFR）的月度均值。来源：纽约联储 / FRED（代码 FEDFUNDS） |
| us_cpi | 美国CPI同比（%） | CPIAUCSL（城市消费者、季调）指数计算的 12 个月同比。来源：美国劳工统计局（BLS） |

## meta.json

每次生成时写入：生成时间（UTC）、来源代码提交号、行数、数据截至月份、
data.csv 的 sha256、各来源取数状态（fetch.cn_ok / fetch.us_ok）与已知数据缺口（notes）。
引用方应校验 data_sha256 与实际文件一致后再使用。

## 更新机制

由（私有的）代码仓库的 Actions 工作流 update-snapshot 取数与比对：data.csv 或
本 README 内容发生变化时才提交并推送到本仓库（meta.json 随提交一并更新），
无变化不产生新提交。官方发布后通常 4–5 小时内进入本快照，以 Actions 实际
运行为准，不承诺准点。

## 引用方式

按提交号经 jsDelivr CDN 引用（立即生效、响应带 immutable 缓存头）：

    https://cdn.jsdelivr.net/gh/FARFMS/cn-us-rates-cpi-data@<提交号>/data.csv

数据截至月份以 meta.json 的 last_month 为准（当前为 2026-10）。


## sz_index_daily.csv 与 sz_meta.json（深证成指 399001 日线）

`date,close`，一个交易日一行，1991-04-03 起收盘为编制机构官方 4 位小数；主源
（国证指数）失败时备源东方财富只在尾部追加新交易日，均失败则沿用上一版并在
sz_meta.json 标 `ok=false` 与原因（fetched_at 为最近一次数据实际更新时间）。
