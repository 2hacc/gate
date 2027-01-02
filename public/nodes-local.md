# 住宅IP 本地筛选报告

- 生成: `2027-01-02 07:01:45 UTC`
- 数据源: VPN Gate `99` 台
- **检测发起地: 用户自己家（黑龙江电信 / iStoreOS 青龙容器）**

| 阶段 | 数量 |
|---|---|
| 本轮多批抽样并集 | 99 |
| 有SSTP入口 + 国家白名单 | 46 |
| 阶段A 本地TCP打得开 | 46 |
| 阶段B 判定为住宅且国家相符 | 35 |
| **跨轮台账中的住宅(总池)** | **21** |
| 阶段C 你家实测连通 | 0 |
| **最终写入清单** | **21** |

## 清单内容

| 编号 | 目标机器 | 出口IP | 运营商 | 你家实测 | 抽查 |
|---|---|---|---|---|---|
| 本地-日本-住宅-09 | `vpn313091159.opengw.net:1308` | 126.75.105.218 | SoftBank Corp. | 不通 | 抽查失败 HTTPError |
| 本地-日本-住宅-06 | `vpn220480694.opengw.net:1900` | 60.119.0.51 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-01 | `vpn393802235.opengw.net:1908` | 115.38.103.41 | Chubu Telecommunications C | 未下发 | - |
| 本地-日本-住宅-02 | `vpn254301879.opengw.net:1377` | 126.6.50.185 | SoftBank Corp. | 未下发 | - |
| 本地-美国-住宅-03 | `vpn684255323.opengw.net:1681` | 100.8.85.22 | Verizon Communications | 未下发 | - |
| 本地-美国-住宅-04 | `vpn715045206.opengw.net:1414` | 66.108.11.42 | Charter Communications Inc | 未下发 | - |
| 本地-日本-住宅-05 | `vpn304914558.opengw.net:1366` | 219.107.196.147 | BIGLOBE Inc. | 未下发 | - |
| 本地-日本-住宅-07 | `vpn307734083.opengw.net:1519` | 218.226.73.111 | Suzuka Cable Co., Ltd | 未下发 | - |
| 本地-日本-住宅-14 | `vpn119456018.opengw.net:1926` | 60.129.90.182 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-16 | `vpn245471364.opengw.net:1567` | 14.132.183.118 | Chubu Telecommunications C | 未下发 | - |
| 本地-日本-住宅-17 | `vpn150365618.opengw.net:1680` | 60.73.48.68 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-18 | `vpn437052982.opengw.net:1460` | 59.138.123.178 | Kddi Corporation | 未下发 | - |
| 本地-日本-住宅-21 | `vpn937625385.opengw.net:1961` | 126.83.37.47 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-25 | `vpn940449603.opengw.net:1752` | 114.178.132.25 | NTT Communications Corpora | 未下发 | - |
| 本地-日本-住宅-27 | `vpn313685464.opengw.net:1988` | 125.58.83.173 | STARCAT Co ., LTD. | 未下发 | - |
| 本地-日本-住宅-29 | `vpn569645682.opengw.net:1534` | 60.92.112.248 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-30 | `vpn977256605.opengw.net:1567` | 128.28.52.141 | NTT PC Communications, Inc | 未下发 | - |
| 本地-日本-住宅-32 | `vpn492098027.opengw.net:1439` | 203.145.125.82 | EditNet, Incorporated | 未下发 | - |
| 本地-日本-住宅-33 | `vpn220817134.opengw.net:1425` | 223.217.104.84 | NTT Communications Corpora | 未下发 | - |
| 本地-日本-住宅-34 | `vpn986036793.opengw.net:1862` | 60.95.2.247 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-35 | `vpn664227637.opengw.net:1988` | 60.90.73.13 | SoftBank Corp. | 未下发 | - |

## 出口抽查（防假住宅回落）

未完成

## 被剔除的

- 96 小时未再出现在任何批次: 373
- 连续3轮实测不通: 14

_由 gate-local 在本地生成，不经境外机房判断。_
