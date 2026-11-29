# 住宅IP 本地筛选报告

- 生成: `2026-11-29 22:01:40 UTC`
- 数据源: VPN Gate `100` 台
- **检测发起地: 用户自己家（黑龙江电信 / iStoreOS 青龙容器）**

| 阶段 | 数量 |
|---|---|
| 本轮多批抽样并集 | 100 |
| 有SSTP入口 + 国家白名单 | 43 |
| 阶段A 本地TCP打得开 | 43 |
| 阶段B 判定为住宅且国家相符 | 26 |
| **跨轮台账中的住宅(总池)** | **516** |
| 阶段C 你家实测连通 | 7 |
| **最终写入清单** | **45** |

## 清单内容

| 编号 | 目标机器 | 出口IP | 运营商 | 你家实测 | 抽查 |
|---|---|---|---|---|---|
| 本地-日本-住宅-30 | `vpn617491321.opengw.net:1931` | 114.183.35.196 | NTT Communications Corpora | 1409ms | OK |
| 本地-日本-住宅-18 | `vpn609012261.opengw.net:1276` | 60.236.15.105 | BIGLOBE Inc. | 1779ms | 抽查失败 URLError |
| 本地-日本-住宅-09 | `vpn961954281.opengw.net:1890` | 126.214.179.9 | SoftBank Corp. | 2281ms | - |
| 本地-日本-住宅-10 | `vpn462090888.opengw.net:1721` | 121.103.176.25 | Sony Network Communication | 2391ms | - |
| 本地-日本-住宅-05 | `vpn669010119.opengw.net:1628` | 59.130.24.201 | KDDI | 2446ms | - |
| 本地-日本-住宅-11 | `vpn829943921.opengw.net:1589` | 126.84.60.88 | SoftBank Corp. | 2468ms | - |
| 本地-日本-住宅-01 | `vpn873543396.opengw.net:1556` | 122.210.82.161 | ARTERIA Networks Corporati | 2507ms | - |
| 本地-日本-住宅-06 | `vpn718496341.opengw.net:1625` | 110.135.205.179 | JCOM Co., Ltd. | 不通 | - |
| 本地-日本-住宅-12 | `vpn193342579.opengw.net:1863` | 111.96.174.175 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-14 | `vpn392989032.opengw.net:1770` | 119.83.19.157 | TOKAI Communications Corpo | 不通 | - |
| 本地-日本-住宅-04 | `vpn938522983.opengw.net:1822` | 153.161.249.162 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-491 | `vpn700189518.opengw.net:1843` | 175.129.193.120 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-469 | `vpn257845930.opengw.net:1256` | 115.36.211.48 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-26 | `vpn501671840.opengw.net:1285` | 119.83.242.105 | TOKAI Communications Corpo | 不通 | - |
| 本地-日本-住宅-34 | `vpn736504438.opengw.net:1834` | 126.103.157.140 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-35 | `vpn624472654.opengw.net:1588` | 220.147.184.189 | ARTERIA Networks Corporati | 不通 | - |
| 本地-日本-住宅-23 | `vpn255636415.opengw.net:1452` | 175.129.113.227 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-03 | `vpn129214879.opengw.net:1767` | 59.138.218.10 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-02 | `vpn237175431.opengw.net:1877` | 218.183.18.84 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-15 | `vpn956787848.opengw.net:1293` | 114.186.154.45 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-07 | `vpn440254653.opengw.net:1665` | 180.28.67.45 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-599 | `vpn600849538.opengw.net:1258` | 133.209.108.50 | NET-JP-ERX | 不通 | - |
| 本地-日本-住宅-446 | `vpn372144975.opengw.net:1572` | 210.132.182.60 | Japan Network Information  | 不通 | - |
| 本地-日本-住宅-439 | `vpn634109661.opengw.net:1284` | 126.218.26.174 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-480 | `vpn173939682.opengw.net:1944` | 118.241.152.20 | Sony Network Communication | 不通 | - |
| 本地-日本-住宅-29 | `vpn344602886.opengw.net:1566` | 113.153.88.108 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-38 | `vpn582749252.opengw.net:1558` | 118.158.49.173 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-36 | `vpn102042272.opengw.net:1822` | 14.132.71.245 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-42 | `vpn777651061.opengw.net:1326` | 118.159.28.138 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-43 | `vpn401356693.opengw.net:1448` | 153.125.118.19 | Toyohashi Cable Network In | 不通 | - |
| 本地-日本-住宅-46 | `vpn396437599.opengw.net:1603` | 218.112.71.240 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-47 | `vpn664739414.opengw.net:1722` | 60.107.169.27 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-22 | `vpn294431000.opengw.net:1426` | 106.174.122.123 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-32 | `vpn110472687.opengw.net:1418` | 36.12.228.153 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-48 | `vpn500462083.opengw.net:1754` | 106.179.195.53 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-39 | `vpn262831086.opengw.net:1510` | 153.151.191.71 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-49 | `vpn532403382.opengw.net:1911` | 223.133.218.118 | So-net Entertainment Corpo | 不通 | - |
| 本地-日本-住宅-08 | `vpn161109829.opengw.net:1305` | 126.36.20.200 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-27 | `vpn277943631.opengw.net:1949` | 126.38.142.184 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-13 | `vpn271291179.opengw.net:1846` | 153.179.100.211 | NTT Communications Corpora | 未下发 | - |
| 本地-美国-住宅-16 | `vpn463069125.opengw.net:1957` | 69.178.55.98 | General Communication | 未下发 | - |
| 本地-日本-住宅-20 | `vpn798662158.opengw.net:1893` | 59.136.192.205 | Kddi Corporation | 未下发 | - |
| 本地-日本-住宅-21 | `vpn781255925.opengw.net:1674` | 153.203.26.185 | NTT Communications Corpora | 未下发 | - |
| 本地-日本-住宅-24 | `vpn540846288.opengw.net:1679` | 36.14.180.163 | Kddi Corporation | 未下发 | - |
| 本地-日本-住宅-25 | `vpn817586559.opengw.net:1580` | 153.200.131.48 | NTT Communications Corpora | 未下发 | - |

## 出口抽查（防假住宅回落）

本地-日本-住宅-30→OK

## 被剔除的

- 连续3轮实测不通: 12
- 96 小时未再出现在任何批次: 10

_由 gate-local 在本地生成，不经境外机房判断。_
