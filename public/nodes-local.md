# 住宅IP 本地筛选报告

- 生成: `2026-12-16 10:01:37 UTC`
- 数据源: VPN Gate `191` 台
- **检测发起地: 用户自己家（黑龙江电信 / iStoreOS 青龙容器）**

| 阶段 | 数量 |
|---|---|
| 本轮多批抽样并集 | 191 |
| 有SSTP入口 + 国家白名单 | 78 |
| 阶段A 本地TCP打得开 | 78 |
| 阶段B 判定为住宅且国家相符 | 45 |
| **跨轮台账中的住宅(总池)** | **438** |
| 阶段C 你家实测连通 | 7 |
| **最终写入清单** | **45** |

## 清单内容

| 编号 | 目标机器 | 出口IP | 运营商 | 你家实测 | 抽查 |
|---|---|---|---|---|---|
| 本地-日本-住宅-13 | `vpn271291179.opengw.net:1846` | 153.192.246.48 | NTT Communications Corpora | 2166ms | OK |
| 本地-日本-住宅-20 | `vpn756250316.opengw.net:1422` | 126.8.241.47 | SoftBank Corp. | 3247ms | 抽查失败 URLError |
| 本地-日本-住宅-24 | `vpn540846288.opengw.net:1679` | 36.14.180.163 | Kddi Corporation | 3251ms | - |
| 本地-日本-住宅-04 | `vpn694032449.opengw.net:1830` | 59.129.182.187 | Kddi Corporation | 4040ms | - |
| 本地-日本-住宅-03 | `vpn953025003.opengw.net:1520` | 112.70.195.227 | OPTAGE Inc. | 4069ms | - |
| 本地-日本-住宅-01 | `vpn135788344.opengw.net:1664` | 126.8.241.47 | SoftBank Corp. | 4687ms | - |
| 本地-日本-住宅-11 | `vpn468086289.opengw.net:1338` | 106.172.45.99 | Kddi Corporation | 4844ms | - |
| 本地-日本-住宅-528 | `vpn126961380.opengw.net:1840` | 60.97.32.246 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-10 | `vpn883578965.opengw.net:1331` | 126.58.189.224 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-19 | `vpn611897254.opengw.net:1750` | 14.101.163.7 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-02 | `vpn388646752.opengw.net:1224` | 153.209.161.19 | NTT Communications Corpora | 不通 | - |
| 本地-日本-住宅-472 | `vpn690984602.opengw.net:1648` | 163.58.201.94 | its communications Inc. | 不通 | - |
| 本地-日本-住宅-26 | `vpn501671840.opengw.net:1285` | 119.83.242.105 | TOKAI Communications Corpo | 不通 | - |
| 本地-日本-住宅-34 | `vpn736504438.opengw.net:1834` | 126.38.21.133 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-483 | `vpn479407213.opengw.net:1367` | 36.13.158.166 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-488 | `vpn154872091.opengw.net:1449` | 126.216.148.248 | SoftBank Corp. | 不通 | - |
| 本地-日本-住宅-346 | `vpn600849538.opengw.net:1258` | 133.202.239.16 | BIGLOBE Inc. | 不通 | - |
| 本地-日本-住宅-359 | `vpn624472654.opengw.net:1588` | 220.147.184.189 | ARTERIA Networks Corporati | 不通 | - |
| 本地-日本-住宅-439 | `vpn218087963.opengw.net:1394` | 59.142.10.22 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-416 | `vpn742036804.opengw.net:1665` | 116.12.0.241 | Community Network Center I | 不通 | - |
| 本地-日本-住宅-419 | `vpn173939682.opengw.net:1944` | 118.241.152.20 | Sony Network Communication | 不通 | - |
| 本地-日本-住宅-420 | `vpn372144975.opengw.net:1572` | 210.132.182.60 | Japan Network Information  | 不通 | - |
| 本地-日本-住宅-443 | `vpn663500256.opengw.net:1965` | 180.196.186.246 | Chubu Telecommunications C | 不通 | - |
| 本地-日本-住宅-460 | `vpn595249968.opengw.net:1647` | 175.129.84.161 | Kddi Corporation | 不通 | - |
| 本地-日本-住宅-29 | `vpn344602886.opengw.net:1566` | 113.153.88.108 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-42 | `vpn777651061.opengw.net:1326` | 118.159.28.138 | DION (KDDI CORPORATION) | 不通 | - |
| 本地-日本-住宅-43 | `vpn401356693.opengw.net:1448` | 153.125.118.19 | Toyohashi Cable Network In | 不通 | - |
| 本地-日本-住宅-46 | `vpn396437599.opengw.net:1603` | 218.112.71.240 | SoftBank Corp. | 不通 | - |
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
| 本地-日本-住宅-05 | `vpn753191891.opengw.net:1811` | 126.214.25.92 | SoftBank Corp. | 未下发 | - |
| 本地-日本-住宅-06 | `vpn182621256.opengw.net:1517` | 121.2.124.153 | Sony Network Communication | 未下发 | - |
| 本地-美国-住宅-15 | `vpn252968141.opengw.net:1293` | 73.51.215.33 | Comcast Cable Communicatio | 未下发 | - |
| 本地-日本-住宅-18 | `vpn291007099.opengw.net:1522` | 126.60.247.206 | SoftBank Corp. | 未下发 | - |

## 出口抽查（防假住宅回落）

本地-日本-住宅-13→OK

## 被剔除的

- 连续3轮实测不通: 19
- 96 小时未再出现在任何批次: 9

_由 gate-local 在本地生成，不经境外机房判断。_
