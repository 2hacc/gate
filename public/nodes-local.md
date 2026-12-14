# 住宅IP 本地筛选报告

- 生成: `2026-12-14 22:01:32 UTC`
- 数据源: VPN Gate `187` 台
- **检测发起地: 用户自己家（黑龙江电信 / iStoreOS 青龙容器）**

| 阶段 | 数量 |
|---|---|
| 本轮多批抽样并集 | 187 |
| 有SSTP入口 + 国家白名单 | 80 |
| 阶段A 本地TCP打得开 | 80 |
| 阶段B 判定为住宅且国家相符 | 46 |
| **跨轮台账中的住宅(总池)** | **436** |
| 阶段C 你家实测连通 | 10 |
| **最终写入清单** | **45** |

## 清单内容

| 编号 | 目标机器 | 出口IP | 运营商 | 你家实测 | 抽查 |
|---|---|---|---|---|---|
| 本地-日本-住宅-13 | `vpn271291179.opengw.net:1846` | 153.192.246.48 | NTT Communications Corpora | 1362ms | OK |
| 本地-日本-住宅-03 | `vpn953025003.opengw.net:1520` | 112.70.195.227 | OPTAGE Inc. | 1426ms | OK |
| 本地-日本-住宅-30 | `vpn150323799.opengw.net:1468` | 180.94.254.30 | Tonami System Solutions Co | 1453ms | - |
| 本地-日本-住宅-24 | `vpn540846288.opengw.net:1679` | 36.14.180.163 | Kddi Corporation | 2038ms | - |
| 本地-日本-住宅-05 | `vpn686159184.opengw.net:1669` | 126.73.205.252 | SoftBank Corp. | 2263ms | - |
| 本地-日本-住宅-01 | `vpn538168028.opengw.net:443` | 58.188.112.30 | OPTAGE Inc. | 2323ms | - |
| 本地-日本-住宅-18 | `vpn773202079.opengw.net:1602` | 126.114.183.30 | SoftBank Corp. | 2386ms | - |
| 本地-日本-住宅-10 | `vpn883578965.opengw.net:1331` | 126.58.189.224 | SoftBank Corp. | 2486ms | - |
| 本地-日本-住宅-04 | `vpn694032449.opengw.net:1830` | 59.129.182.187 | Kddi Corporation | 2524ms | - |
| 本地-日本-住宅-11 | `vpn560871234.opengw.net:1213` | 223.132.37.223 | Sony Network Communication | 3701ms | - |
| 本地-日本-住宅-469 | `vpn257845930.opengw.net:1256` | 115.36.211.48 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-528 | `vpn126961380.opengw.net:1840` | 60.97.32.246 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-26 | `vpn501671840.opengw.net:1285` | 119.83.242.105 | TOKAI Communications Corpo | 不通 | - |
| 本地-日本-住宅-34 | `vpn736504438.opengw.net:1834` | 126.38.30.173 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-483 | `vpn479407213.opengw.net:1367` | 36.13.158.166 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-06 | `vpn827763319.opengw.net:1761` | 60.96.38.196 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-444 | `vpn634109661.opengw.net:1284` | 126.218.26.174 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-488 | `vpn154872091.opengw.net:1449` | 126.216.148.248 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-346 | `vpn600849538.opengw.net:1258` | 133.202.239.16 | BIGLOBE Inc. | 不通 | - |
| 本地-日本-住宅-357 | `vpn318278401.opengw.net:1294` | 60.91.128.15 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-335 | `vpn188345165.opengw.net:1448` | 111.217.28.105 | Sony Network Communication | 不通 | - |
| 本地-日本-住宅-359 | `vpn624472654.opengw.net:1588` | 220.147.184.189 | ARTERIA Networks Corporati | 不通 | - |
| 本地-日本-住宅-439 | `vpn218087963.opengw.net:1394` | 59.142.10.22 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-416 | `vpn742036804.opengw.net:1665` | 116.12.0.241 | Community Network Center I | 未下发 | - |
| 本地-日本-住宅-419 | `vpn173939682.opengw.net:1944` | 118.241.152.20 | Sony Network Communication | 未下发 | - |
| 本地-日本-住宅-420 | `vpn372144975.opengw.net:1572` | 210.132.182.60 | Japan Network Information  | 未下发 | - |
| 本地-日本-住宅-29 | `vpn344602886.opengw.net:1566` | 113.153.88.108 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-42 | `vpn777651061.opengw.net:1326` | 118.159.28.138 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-43 | `vpn401356693.opengw.net:1448` | 153.125.118.19 | Toyohashi Cable Network In | 不通 | - |
| 本地-日本-住宅-46 | `vpn396437599.opengw.net:1603` | 218.112.71.240 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-22 | `vpn294431000.opengw.net:1426` | 106.174.122.123 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-32 | `vpn110472687.opengw.net:1418` | 36.12.228.153 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-39 | `vpn262831086.opengw.net:1510` | 153.151.191.71 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-49 | `vpn532403382.opengw.net:1911` | 223.133.218.118 | So-net Entertainment Corpo | 不通 | - |
| 本地-美国-住宅-16 | `vpn463069125.opengw.net:1957` | 69.178.55.98 | General Communication | 不通 | - |
| 本地-日本-住宅-31 | `vpn160014288.opengw.net:1701` | 106.157.175.170 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-28 | `vpn438652722.opengw.net:1947` | 90.149.94.71 | Sony Network Communication | 不通 | - |
| 本地-日本-住宅-27 | `vpn341413712.opengw.net:1809` | 219.211.210.169 | SoftBank Corp. | 不通 | - |
| 本地-美国-住宅-08 | `vpn924983651.opengw.net:1442` | 50.39.199.184 | Wholesail networks LLC | 不通 | - |
| 本地-美国-住宅-23 | `vpn199996561.opengw.net:1417` | 192.184.239.25 | Sonic Telecom LLC | 不通 | - |
| 本地-美国-住宅-12 | `vpn420445663.opengw.net:1570` | 74.101.116.127 | Verizon Business | 不通 | - |
| 本地-美国-住宅-09 | `vpn615343043.opengw.net:1600` | 47.229.129.14 | Charter Communications | 不通 | - |
| 本地-美国-住宅-17 | `vpn532328795.opengw.net:1549` | 24.101.172.173 | Armstrong | 不通 | - |
| 本地-日本-住宅-33 | `vpn570604960.opengw.net:1868` | 36.2.152.214 | ARTERIA Networks Corporati | 不通 | - |
| 本地-日本-住宅-02 | `vpn564633118.opengw.net:1476` | 111.168.189.45 | BIGLOBE Inc. | 未下发 | - |

## 出口抽查（防假住宅回落）

本地-日本-住宅-13→OK; 本地-日本-住宅-03→OK

## 被剔除的

- 连续3轮实测不通: 18
- 96 小时未再出现在任何批次: 9

_由 gate-local 在本地生成，不经境外机房判断。_
