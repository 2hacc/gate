# 住宅IP 本地筛选报告

- 生成: `2026-12-01 22:01:31 UTC`
- 数据源: VPN Gate `190` 台
- **检测发起地: 用户自己家（黑龙江电信 / iStoreOS 青龙容器）**

| 阶段 | 数量 |
|---|---|
| 本轮多批抽样并集 | 190 |
| 有SSTP入口 + 国家白名单 | 90 |
| 阶段A 本地TCP打得开 | 90 |
| 阶段B 判定为住宅且国家相符 | 57 |
| **跨轮台账中的住宅(总池)** | **510** |
| 阶段C 你家实测连通 | 9 |
| **最终写入清单** | **45** |

## 清单内容

| 编号 | 目标机器 | 出口IP | 运营商 | 你家实测 | 抽查 |
|---|---|---|---|---|---|
| 本地-日本-住宅-03 | `vpn129214879.opengw.net:1767` | 59.138.218.10 | Kddi Corporation | 1310ms | OK |
| 本地-日本-住宅-13 | `vpn271291179.opengw.net:1846` | 153.179.100.211 | NTT Communications Corpora | 1344ms | OK |
| 本地-日本-住宅-30 | `vpn617491321.opengw.net:1931` | 114.183.35.196 | NTT Communications Corpora | 1400ms | - |
| 本地-日本-住宅-10 | `vpn462090888.opengw.net:1721` | 121.103.176.25 | Sony Network Communication | 1902ms | - |
| 本地-日本-住宅-18 | `vpn609012261.opengw.net:1276` | 60.236.15.105 | BIGLOBE Inc. | 1917ms | - |
| 本地-日本-住宅-05 | `vpn669010119.opengw.net:1628` | 59.130.24.201 | KDDI | 2341ms | - |
| 本地-日本-住宅-09 | `vpn961954281.opengw.net:1890` | 126.214.179.9 | SoftBank Corp. | 2388ms | - |
| 本地-日本-住宅-01 | `vpn698111062.opengw.net:1727` | 60.153.240.76 | SoftBank Corp. | 2466ms | - |
| 本地-日本-住宅-11 | `vpn587057222.opengw.net:1817` | 133.218.182.132 | Internet Initiative Japan  | 5647ms | - |
| 本地-日本-住宅-20 | `vpn113368656.opengw.net:1956` | 125.14.182.207 | JCOM Co | 不通 | - |
| 本地-日本-住宅-06 | `vpn975520107.opengw.net:1929` | 112.69.44.243 | OPTAGE Inc. | 不通 | - |
| 本地-日本-住宅-17 | `vpn398717146.opengw.net:1289` | 180.198.191.71 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-04 | `vpn194891947.opengw.net:1301` | 125.3.239.35 | Hamamatsu Cable Television | 不通 | - |
| 本地-日本-住宅-491 | `vpn700189518.opengw.net:1843` | 175.129.193.120 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-469 | `vpn257845930.opengw.net:1256` | 115.36.211.48 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-528 | `vpn126961380.opengw.net:1840` | 60.97.32.246 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-26 | `vpn501671840.opengw.net:1285` | 119.83.242.105 | TOKAI Communications Corpo | 不通 | - |
| 本地-日本-住宅-34 | `vpn736504438.opengw.net:1834` | 126.103.157.140 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-35 | `vpn624472654.opengw.net:1588` | 220.147.184.189 | ARTERIA Networks Corporati | 不通 | - |
| 本地-日本-住宅-24 | `vpn540846288.opengw.net:1679` | 36.14.180.163 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-02 | `vpn790629726.opengw.net:1880` | 123.1.29.132 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-23 | `vpn914058380.opengw.net:1296` | 60.109.54.100 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-07 | `vpn333960353.opengw.net:1622` | 202.239.201.40 | ARTERIA Networks Corporati | 不通 | - |
| 本地-日本-住宅-599 | `vpn600849538.opengw.net:1258` | 133.209.108.50 | NET-JP-ERX | 不通 | - |
| 本地-日本-住宅-446 | `vpn372144975.opengw.net:1572` | 210.132.182.60 | Japan Network Information  | 不通 | - |
| 本地-日本-住宅-439 | `vpn634109661.opengw.net:1284` | 126.218.26.174 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-480 | `vpn173939682.opengw.net:1944` | 118.241.152.20 | Sony Network Communication | 不通 | - |
| 本地-日本-住宅-29 | `vpn344602886.opengw.net:1566` | 113.153.88.108 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-36 | `vpn102042272.opengw.net:1822` | 14.132.71.245 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-42 | `vpn777651061.opengw.net:1326` | 118.159.28.138 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-43 | `vpn401356693.opengw.net:1448` | 153.125.118.19 | Toyohashi Cable Network In | 不通 | - |
| 本地-日本-住宅-46 | `vpn396437599.opengw.net:1603` | 218.112.71.240 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-22 | `vpn294431000.opengw.net:1426` | 106.174.122.123 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-32 | `vpn110472687.opengw.net:1418` | 36.12.228.153 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-48 | `vpn500462083.opengw.net:1754` | 106.179.195.53 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-39 | `vpn262831086.opengw.net:1510` | 153.151.191.71 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-49 | `vpn532403382.opengw.net:1911` | 223.133.218.118 | So-net Entertainment Corpo | 不通 | - |
| 本地-日本-住宅-08 | `vpn161109829.opengw.net:1305` | 126.36.20.200 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-27 | `vpn277943631.opengw.net:1949` | 126.38.142.184 | SoftBank Corp. | 不通 | - |
| 本地-美国-住宅-16 | `vpn463069125.opengw.net:1957` | 69.178.55.98 | General Communication | 不通 | - |
| 本地-日本-住宅-31 | `vpn160014288.opengw.net:1701` | 106.157.175.170 | Kddi Corporation | 不通 | - |
| 本地-美国-住宅-12 | `vpn924983651.opengw.net:1442` | 50.39.199.184 | Wholesail networks LLC | 不通 | - |
| 本地-日本-住宅-15 | `vpn367701259.opengw.net:1818` | 114.19.192.131 | DION (KDDI CORPORATION) | 未下发 | - |
| 本地-日本-住宅-25 | `vpn210075524.opengw.net:1774` | 125.11.100.23 | JCOM Co | 未下发 | - |
| 本地-日本-住宅-28 | `vpn438652722.opengw.net:1947` | 90.149.94.71 | Sony Network Communication | 未下发 | - |

## 出口抽查（防假住宅回落）

本地-日本-住宅-03→OK; 本地-日本-住宅-13→OK

## 被剔除的

- 连续3轮实测不通: 22
- 96 小时未再出现在任何批次: 9

_由 gate-local 在本地生成，不经境外机房判断。_
