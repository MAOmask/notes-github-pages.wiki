
## 流媒体及 AI 解锁测试
```
bash <(curl -L -s check.unlock.media)
```

效果:

```
============[ Multination ]============
 Dazn:                                  Failed (Error: )
 Disney+:                               No (IP Banned By Disney+ 1)
 Netflix:                               Yes (Region: AE)
 YouTube Premium:                       Yes (Region: TR)
 Amazon Prime Video:                    Yes (Region: TR)
 TVBAnywhere+:                          Yes
 Spotify Registration:                  No
 OneTrust Region:                       TR [Istanbul]
 iQyi Oversea Region:                   INTL
grep: (standard input): binary file matches
 Bing Region:                           AE (Risky)
 Apple Region:                          TR
 YouTube CDN:                           [GIBIRNET] in [Istanbul]
 Netflix Preferred CDN:                 [GIBIRNet] in [Konya]
 ChatGPT:                               Yes
 Google Gemini:                         Yes (Region: TUR)
 Claude:                                Yes
 Wikipedia Editability:                 Yes
 Google Play Store:                     Türkiye 
 Google Search CAPTCHA Free:            Yes
 Steam Currency:                        AED
 ---Forum---
 Reddit:                                No
 ---Game---
 SD Gundam G Generation Eternal:        No
=======================================

```

## 硬件性能及全球测速

```
curl -sL yabs.sh | bash
```

效果

```
# ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## #
#              Yet-Another-Bench-Script              #
#                     v2025-04-20                    #
# https://github.com/masonr/yet-another-bench-script #
# ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## #

Mon Feb 23 02:03:08 AM UTC 2026

Basic System Information:
---------------------------------
Uptime     : 2 days, 10 hours, 14 minutes
Processor  : Intel(R) Xeon(R) Platinum 8160 CPU @ 2.10GHz
CPU cores  : 1 @ 2095.077 MHz
AES-NI     : ✔ Enabled
VM-x/AMD-V : ❌ Disabled
RAM        : 971.2 MiB
Swap       : 2.0 GiB
Disk       : 29.4 GiB
Distro     : Ubuntu 22.04.5 LTS
Kernel     : 5.15.0-43-generic
VM Type    : VMWARE
IPv4/IPv6  : ✔ Online / ❌ Offline

IPv4 Network Information:
---------------------------------
ISP        : Eniyisunucum Veri Merkezi Bilisim Hizmetleri Ticaret VE Sanayi Limited Sirketi
ASN        : AS215068 ENIYISUNUCUM VERI MERKEZI BILISIM HIZMETLERI TICARET VE SANAYI LIMITED SIRKETI
Host       : ORG Disabled
Location   : İncesu, Kayseri (38)
Country    : Turkey

fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda2):
---------------------------------
Block Size | 4k            (IOPS) | 64k           (IOPS)
  ------   | ---            ----  | ----           ---- 
Read       | 141.38 MB/s  (35.3k) | 1.41 GB/s    (22.1k)
Write      | 141.76 MB/s  (35.4k) | 1.42 GB/s    (22.2k)
Total      | 283.14 MB/s  (70.7k) | 2.84 GB/s    (44.4k)
           |                      |                     
Block Size | 512k          (IOPS) | 1m            (IOPS)
  ------   | ---            ----  | ----           ---- 
Read       | 2.11 GB/s     (4.1k) | 3.05 GB/s     (2.9k)
Write      | 2.23 GB/s     (4.3k) | 3.25 GB/s     (3.1k)
Total      | 4.35 GB/s     (8.4k) | 6.30 GB/s     (6.1k)

iperf3 Network Speed Tests (IPv4):
---------------------------------
Provider        | Location (Link)           | Send Speed      | Recv Speed      | Ping           
-----           | -----                     | ----            | ----            | ----           
Clouvider       | London, UK (10G)          | 2.09 Gbits/sec  | 893 Mbits/sec   | 54.2 ms        
Eranium         | Amsterdam, NL (100G)      | 4.13 Gbits/sec  | 4.48 Gbits/sec  | 40.9 ms        
Uztelecom       | Tashkent, UZ (10G)        | 1.27 Gbits/sec  | 642 Mbits/sec   | 123 ms         
Leaseweb        | Singapore, SG (10G)       | 830 Mbits/sec   | 830 Mbits/sec   | 183 ms         
Clouvider       | Los Angeles, CA, US (10G) | 795 Mbits/sec   | 401 Mbits/sec   | 180 ms         
Leaseweb        | NYC, NY, US (10G)         | 1.28 Gbits/sec  | 1.49 Gbits/sec  | 123 ms         
Edgoo           | Sao Paulo, BR (1G)        | 676 Mbits/sec   | busy            | 211 ms         

Geekbench 6 Benchmark Test:
---------------------------------
Test            | Value                         
                |                               
Single Core     | 650                           
Multi Core      | 542                           
Full Test       | https://browser.geekbench.com/v6/cpu/16708702

YABS completed in 20 min 53 sec
```

## 国内三网回程速度测试

```
wget -qO- git.io/besttrace | bash
```

效果：

```
----------------------------------------------------------------------
北京电信
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 213.55ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 219.141.147.210, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.19 ms / 0.16 ms / 0.13 ms
2   10.2.5.1        *                         RFC1918          
                                              1.69 ms / 0.99 ms / 1.01 ms
3   10.134.34.4     *                         RFC1918          
                                              3.47 ms / 8.50 ms / 1.89 ms
4   10.134.34.1     *                         RFC1918          
                                              0.35 ms / 14.41 ms / 0.38 ms
5   10.253.3.17     *                         RFC1918          
                                              14.25 ms / 14.06 ms / 4.62 ms
6   10.252.6.197    *                         RFC1918          
                                              0.57 ms / 0.76 ms / 0.65 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           0.83 ms / 0.79 ms / 0.63 ms
8   81.212.212.226  AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-1---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.65 ms / 0.79 ms / 0.66 ms
9   81.212.203.102  AS9121                    土耳其 伊斯坦布尔省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-1---00-atakoy-sr14s-t2-1.statik.turktelekom.com.tr   1.03 ms / 1.29 ms / 1.16 ms
10  *
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.80 ms / 37.67 ms / 37.69 ms
12  81.173.22.37    AS4134   [CTE-NET]        德国 黑森 美因河畔法兰克福  chinatelecom.com.cn  电信
                                              35.66 ms / 36.05 ms / 37.10 ms
13  202.97.58.53    AS4134   [CHINANET-BB]    中国 北京   chinatelecom.com.cn  电信
                                              * ms / 229.45 ms / 230.08 ms
14  202.97.12.149   AS4134   [CHINANET-BB]    中国 北京   chinatelecom.com.cn  电信
                                              230.18 ms / * ms / * ms
15  202.97.94.209   AS4134   [CHINANET-BB]    中国 北京   chinatelecom.com.cn  电信
                                              * ms / * ms / 186.10 ms
16  *
17  *
18  106.120.254.6   AS4847   [CHINANET-GD]    中国 北京   bj.189.cn 
                                              * ms / * ms / 189.69 ms
19  219.141.147.210 AS4847   [CHINATELECOM-BJ] 中国 北京   bj.189.cn 
                                              * ms / * ms / 230.73 ms
----------------------------------------------------------------------
上海电信
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 183.12ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 202.96.209.133, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
                                              0.29 ms / 0.15 ms / 0.11 ms
2   10.2.5.1        *                         RFC1918          
                                              1.91 ms / 0.97 ms / 7.97 ms
3   10.134.34.12    *                         RFC1918          
                                              1.47 ms / 6.00 ms / 15.14 ms
4   10.134.34.9     *                         RFC1918          
                                              0.38 ms / 0.32 ms / 0.36 ms
5   10.253.3.17     *                         RFC1918          
                                              713.77 ms / 763.87 ms / 723.32 ms
6   10.252.6.197    *                         RFC1918          
                                              0.50 ms / 0.62 ms / 0.56 ms
7   *
8   81.212.212.226  AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-1---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.63 ms / 0.66 ms / 0.75 ms
9   81.212.203.102  AS9121                    土耳其 伊斯坦布尔省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-1---00-atakoy-sr14s-t2-1.statik.turktelekom.com.tr   0.91 ms / 1.03 ms / 0.93 ms
10  *
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.62 ms / 37.55 ms / 38.01 ms
12  81.173.22.37    AS4134   [CTE-NET]        德国 黑森 美因河畔法兰克福  chinatelecom.com.cn  电信
                                              36.79 ms / 35.92 ms / 37.16 ms
13  202.97.43.25    AS4134   [CHINANET-BB]    中国 北京   chinatelecom.com.cn  电信
                                              229.95 ms / * ms / * ms
14  202.97.12.181   AS4134   [CHINANET-BB]    中国 上海   chinatelecom.com.cn  电信
                                              230.21 ms / 233.82 ms / * ms
15  202.97.24.129   AS4134   [CHINANET-BB]    中国 上海   chinatelecom.com.cn  电信
                                              239.95 ms / 239.67 ms / 238.84 ms
16  *
17  61.172.92.30    AS4812                    中国 上海市   chinatelecom.cn  电信
                                              241.77 ms / 241.90 ms / 241.78 ms
18  202.96.209.133  AS4812   [CHINANET-SH]    中国 上海   chinatelecom.cn  电信
                                              240.80 ms / 240.87 ms / 240.56 ms
----------------------------------------------------------------------
深圳电信
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 186.66ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 58.60.188.222, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.14 ms / 0.21 ms / 0.20 ms
2   10.2.5.1        *                         RFC1918          
                                              7.54 ms / 7.76 ms / 7.95 ms
3   10.134.34.4     *                         RFC1918          
                                              0.99 ms / 8.71 ms / 3.01 ms
4   10.134.34.1     *                         RFC1918          
                                              0.26 ms / 0.22 ms / 0.38 ms
5   10.253.3.17     *                         RFC1918          
                                              8.82 ms / 1.91 ms / 6.11 ms
6   10.252.6.197    *                         RFC1918          
                                              0.54 ms / 0.57 ms / 0.60 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           0.56 ms / 0.65 ms / 0.65 ms
8   81.212.212.226  AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-1---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.64 ms / 0.67 ms / 0.90 ms
9   81.212.203.102  AS9121                    土耳其 伊斯坦布尔省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-1---00-atakoy-sr14s-t2-1.statik.turktelekom.com.tr   1.05 ms / 1.11 ms / 1.08 ms
10  *
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.83 ms / 38.20 ms / 37.72 ms
12  81.173.22.37    AS4134   [CTE-NET]        德国 黑森 美因河畔法兰克福  chinatelecom.com.cn  电信
                                              36.49 ms / 35.79 ms / 35.85 ms
13  202.97.43.25    AS4134   [CHINANET-BB]    中国 北京   chinatelecom.com.cn  电信
                                              230.04 ms / 230.27 ms / 230.00 ms
14  202.97.12.193   AS4134   [CHINANET-BB]    中国 上海   chinatelecom.com.cn  电信
                                              238.94 ms / * ms / * ms
15  202.97.50.157   AS4134   [CHINANET-BB]    中国 上海   chinatelecom.com.cn  电信
                                              245.99 ms / 246.21 ms / 256.25 ms
16  *
17  14.147.127.206  AS4134   [CHINANET-GD]    中国 广东 深圳  chinatelecom.com.cn 
                                              263.96 ms / * ms / * ms
18  *
19  *
20  *
21  *
22  *
23  *
24  *
25  *
26  *
27  *
28  *
29  *
30  *
----------------------------------------------------------------------
北京联通
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 184.62ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 202.106.50.1, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.20 ms / 0.25 ms / 0.10 ms
2   10.2.5.1        *                         RFC1918          
                                              39.51 ms / 89.39 ms / 0.89 ms
3   10.134.34.12    *                         RFC1918          
                                              6.13 ms / 4.74 ms / 4.82 ms
4   10.134.34.9     *                         RFC1918          
                                              0.34 ms / 0.48 ms / 0.25 ms
5   10.253.3.17     *                         RFC1918          
                                              0.98 ms / 1.28 ms / 9.21 ms
6   10.252.6.197    *                         RFC1918          
                                              0.64 ms / 0.65 ms / 0.65 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           1.18 ms / * ms / * ms
8   81.212.214.26   AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-2---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.87 ms / 0.84 ms / 0.99 ms
9   212.156.252.237 AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-2---00-atakoy-sr14s-t2-2.statik.turktelekom.com.tr   1.03 ms / 1.12 ms / 1.10 ms
10  *
11  212.156.140.114 AS9121   [TTNET]          奥地利 维也纳 维也纳  turktelekom.com.tr 
    305-vie-col-1---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   26.46 ms / 26.49 ms / 26.51 ms
12  212.162.39.25   AS3356   [UK-LVLT]        奥地利 维也纳 维也纳  lumen.com 
    ae59.edge4.Vienna1.Level3.net             34.10 ms / 34.94 ms / 33.97 ms
13  4.69.210.97     AS3356                    美国 加利福尼亚 洛杉矶  lumen.com 
                                              185.40 ms / 185.39 ms / 185.35 ms
14  4.26.2.166      AS3356                    美国 加利福尼亚 洛杉矶  lumen.com 
                                              188.87 ms / 190.90 ms / 189.71 ms
15  219.158.4.9     AS4837   [CU169-BACKBONE] 中国 北京市   chinaunicom.cn  联通
                                              349.80 ms / * ms / * ms
16  *
17  219.158.9.201   AS4837   [CU169-BACKBONE] 中国 北京   chinaunicom.cn  联通
                                              342.36 ms / 341.98 ms / 341.76 ms
18  *
19  202.106.50.1    AS4808   [UNICOM-BJ]      中国 北京  丰台区 www.bbn.com.cn  联通
                                              343.02 ms / 343.04 ms / 343.07 ms
----------------------------------------------------------------------
上海联通
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 191.82ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 210.22.97.1, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
                                              0.15 ms / 0.20 ms / 0.12 ms
2   10.2.5.1        *                         RFC1918          
                                              5.81 ms / 16.17 ms / 21.45 ms
3   10.134.34.12    *                         RFC1918          
                                              5.06 ms / 5.17 ms / 8.74 ms
4   10.134.34.9     *                         RFC1918          
                                              0.44 ms / 0.29 ms / 0.27 ms
5   10.253.3.17     *                         RFC1918          
                                              2.92 ms / 2.67 ms / 13.30 ms
6   10.252.6.197    *                         RFC1918          
                                              0.55 ms / 0.62 ms / 0.53 ms
7   *
8   81.212.214.26   AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-2---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.57 ms / 0.75 ms / 0.95 ms
9   81.212.217.102  AS9121                    土耳其 加济安泰普省   turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-2---00-atakoy-sr14s-t2-2.statik.turktelekom.com.tr   1.16 ms / 1.19 ms / 1.21 ms
10  81.212.213.76   AS9121                    土耳其 伊斯坦堡省 希什利  turktelekom.com.tr 
    00-ebgp-gayrettepe-sr12e-k---00-gayrettepe-sr14s-t2-2.statik.turktelekom.com.tr   1.17 ms / 1.35 ms / 1.24 ms
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.76 ms / 37.74 ms / 37.68 ms
12  62.115.38.34    AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-b16-link.ip.twelve99.net              34.56 ms / 34.66 ms / 34.53 ms
13  62.115.132.226  AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-bb1-link.ip.twelve99.net              36.54 ms / 36.42 ms / 36.57 ms
    [MPLS: Lbl 410540, TC 0, S 1, TTL 1]
14  62.115.132.209  AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-b14-link.ip.twelve99.net              37.57 ms / 37.97 ms / 37.18 ms
15  219.158.43.21   AS4837   [CU169-BACKBONE] 德国 黑森 美因河畔法兰克福  chinaunicom.cn  联通
                                              241.43 ms / * ms / * ms
16  219.158.6.21    AS4837   [CU169-BACKBONE] 中国 北京   chinaunicom.cn 
                                              241.58 ms / * ms / * ms
17  *
18  *
19  *
20  *
21  *
22  210.22.97.1     AS17621  [CNCNET-SH]      中国 上海  闵行区 chinaunicom.cn  联通
                                              276.40 ms / 276.49 ms / 276.37 ms
----------------------------------------------------------------------
深圳联通
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 184.43ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 210.21.196.6, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.18 ms / 0.25 ms / 0.11 ms
2   10.2.5.1        *                         RFC1918          
                                              4.93 ms / 5.04 ms / 4.70 ms
3   10.134.34.12    *                         RFC1918          
                                              4.86 ms / 4.22 ms / 3.47 ms
4   10.134.34.9     *                         RFC1918          
                                              0.43 ms / 0.40 ms / 0.21 ms
5   10.253.3.17     *                         RFC1918          
                                              4.79 ms / 3.10 ms / 3.02 ms
6   10.252.6.197    *                         RFC1918          
                                              0.51 ms / 0.63 ms / 0.54 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           0.59 ms / 0.64 ms / 0.66 ms
8   81.212.214.26   AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-2---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.60 ms / 0.58 ms / 0.69 ms
9   81.212.217.102  AS9121                    土耳其 加济安泰普省   turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-2---00-atakoy-sr14s-t2-2.statik.turktelekom.com.tr   1.14 ms / 1.33 ms / 1.30 ms
10  *
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.73 ms / 37.69 ms / 38.15 ms
12  62.115.38.34    AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-b16-link.ip.twelve99.net              34.56 ms / 34.63 ms / 34.68 ms
13  62.115.132.228  AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-bb2-link.ip.twelve99.net              34.70 ms / 34.83 ms / 34.80 ms
    [MPLS: Lbl 403020, TC 0, S 1, TTL 1]
14  62.115.124.119  AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-b11-link.ip.twelve99.net              36.60 ms / 36.56 ms / 36.60 ms
15  219.158.43.25   AS4837   [CU169-BACKBONE] 德国 黑森 美因河畔法兰克福  chinaunicom.cn  联通
                                              293.62 ms / 291.97 ms / 292.39 ms
16  219.158.3.237   AS4837   [CU169-BACKBONE] 中国 广东 广州  chinaunicom.cn  联通
                                              299.27 ms / * ms / * ms
17  219.158.3.161   AS4837   [CU169-BACKBONE] 中国 广东 广州  chinaunicom.cn  联通
                                              314.44 ms / 314.38 ms / 314.40 ms
18  219.158.3.129   AS4837   [CU169-BACKBONE] 中国 广东 广州  chinaunicom.cn  联通
                                              290.69 ms / * ms / * ms
19  *
20  120.80.147.254  AS17623  [APNIC-AP]       中国 广东 深圳  chinaunicom.cn  联通
                                              308.94 ms / 308.38 ms / 353.78 ms
21  210.21.196.6    AS17623                   中国 广东 深圳 宝安区 chinaunicom.cn  联通
                                              304.71 ms / 304.72 ms / 304.72 ms
----------------------------------------------------------------------
北京移动
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 185.39ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 221.179.155.161, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.18 ms / 0.27 ms / 0.23 ms
2   10.2.5.1        *                         RFC1918          
                                              6.98 ms / 13.87 ms / 2.02 ms
3   10.134.34.4     *                         RFC1918          
                                              5.48 ms / 4.38 ms / 3.91 ms
4   10.134.34.1     *                         RFC1918          
                                              0.53 ms / 0.34 ms / 0.51 ms
5   10.253.3.17     *                         RFC1918          
                                              4.35 ms / 42.45 ms / 1.02 ms
6   10.252.6.197    *                         RFC1918          
                                              0.50 ms / 0.62 ms / 0.52 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           0.64 ms / 0.64 ms / 0.57 ms
8   81.212.212.226  AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-1---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.60 ms / 0.66 ms / 0.77 ms
9   81.212.203.102  AS9121                    土耳其 伊斯坦布尔省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-1---00-atakoy-sr14s-t2-1.statik.turktelekom.com.tr   1.04 ms / 1.15 ms / 1.12 ms
10  81.212.220.238  AS9121                    土耳其 伊斯坦堡省 希什利  turktelekom.com.tr 
    00-ebgp-gayrettepe-sr12e-k---00-gayrettepe-sr14s-t2-1.statik.turktelekom.com.tr   1.23 ms / * ms / * ms
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.79 ms / 37.73 ms / 37.64 ms
12  *
13  171.75.8.101    AS3356                    德国 黑森 美因河畔法兰克福  lumen.com 
    ae2.3222.edge9.frf1.neo.colt.net          34.67 ms / 34.71 ms / 34.68 ms
14  4.68.110.26     AS3356                    德国 黑森 美因河畔法兰克福  lumen.com 
    58453-3356-frf.sp.lumen.tech              35.19 ms / 35.22 ms / 35.46 ms
15  *
16  223.120.14.174  AS58453  [CMI-INT]        德国 黑森 美茵河畔法兰克福  cmi.chinamobile.com 
                                              241.72 ms / 233.46 ms / 232.54 ms
17  221.183.55.106  AS9808   [CMNET]          中国 北京  X-I chinamobileltd.com  移动
                                              234.32 ms / 234.61 ms / 234.27 ms
18  221.183.46.250  AS9808   [CMNET]          中国 北京  I-C chinamobileltd.com  移动
                                              234.43 ms / 234.36 ms / 242.25 ms
19  *
20  221.183.46.178  AS9808   [CMNET]          中国 北京   chinamobileltd.com  移动
                                              237.38 ms / 237.82 ms / 237.66 ms
21  221.183.130.142 AS9808   [CMNET]          中国 北京   chinamobileltd.com  移动
                                              238.08 ms / * ms / * ms
22  221.179.155.161 AS56048  [CMNET]          中国 北京   bj.10086.cn  移动
                                              238.29 ms / 237.68 ms / 237.62 ms
----------------------------------------------------------------------
上海移动
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 184.83ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 211.136.112.200, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.15 ms / 0.23 ms / 0.13 ms
2   10.2.5.1        *                         RFC1918          
                                              3.67 ms / 3.13 ms / 1.71 ms
3   10.134.34.4     *                         RFC1918          
                                              6.41 ms / 4.17 ms / 34.11 ms
4   10.134.34.1     *                         RFC1918          
                                              0.39 ms / 0.26 ms / 13.85 ms
5   10.253.3.17     *                         RFC1918          
                                              16.49 ms / 1.26 ms / 8.34 ms
6   10.252.6.197    *                         RFC1918          
                                              0.53 ms / 0.58 ms / 0.58 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           0.56 ms / 0.54 ms / 0.59 ms
8   81.212.212.226  AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-1---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.58 ms / 0.68 ms / 1.05 ms
9   81.212.203.102  AS9121                    土耳其 伊斯坦布尔省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-1---00-atakoy-sr14s-t2-1.statik.turktelekom.com.tr   0.88 ms / 1.06 ms / 0.92 ms
10  *
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.60 ms / 37.66 ms / 37.65 ms
12  213.198.83.221  AS2914   [EU-NTTEUROPE]   德国 黑森 美因河畔法兰克福  gin.ntt.net 
                                              34.63 ms / 34.73 ms / 34.50 ms
13  129.250.7.43    AS2914   [NTT-BACKBONE]   德国 黑森 美因河畔法兰克福  gin.ntt.net 
    ae-10.r27.frnkge13.de.bb.gin.ntt.net      36.46 ms / 36.71 ms / 36.52 ms
    [MPLS: Lbl 822304, TC 0, S 1, TTL 1]
14  129.250.3.39    AS2914   [NTT-BACKBONE]   意大利 伦巴第大区 米兰广域市  gin.ntt.net 
    ae-7.r23.mlanit02.it.bb.gin.ntt.net       43.21 ms / 43.25 ms / 43.61 ms
    [MPLS: Lbl 725815, TC 0, S 1, TTL 1]
15  129.250.6.14    AS2914   [NTT-BACKBONE]   意大利 伦巴第大区 米兰广域市  gin.ntt.net 
                                              43.18 ms / 44.20 ms / 43.24 ms
    [MPLS: Lbl 415256, TC 0, S 1, TTL 1]
16  129.250.7.8     AS2914   [NTT-BACKBONE]   新加坡    gin.ntt.net 
    ae-8.r24.sngpsi07.sg.bb.gin.ntt.net       418.35 ms / * ms / * ms
    [MPLS: Lbl 896362, TC 0, S 1, TTL 1]
17  129.250.6.65    AS2914   [NTT-BACKBONE]   新加坡    gin.ntt.net 
    ae-15.a03.sngpsi07.sg.bb.gin.ntt.net      188.24 ms / 188.34 ms / 188.27 ms
18  116.51.17.238   AS2914   [NTT-GIN]        新加坡    gin.ntt.net 
    ce-1-2-3-0.a03.sngpsi07.sg.ce.gin.ntt.net   189.78 ms / 189.82 ms / 189.88 ms
19  *
20  223.120.3.186   AS58453  [CMI-INT]        中国 上海   cmi.chinamobile.com  移动
                                              252.20 ms / 252.34 ms / 252.23 ms
21  221.183.89.170  AS9808   [CMNET]          中国 上海  X-I chinamobileltd.com  移动
                                              304.53 ms / 304.59 ms / * ms
22  221.183.89.33   AS9808   [CMNET]          中国 上海  I-C chinamobileltd.com  移动
                                              303.06 ms / * ms / * ms
23  221.183.89.14   AS9808   [CMNET]          中国 上海   chinamobileltd.com  移动
                                              268.42 ms / 255.60 ms / * ms
24  *
25  *
26  211.136.112.252 AS24400  [CMNET]          中国 上海   sh.10086.cn  移动
                                              256.92 ms / 256.87 ms / 256.85 ms
27  211.136.112.200 AS24400  [CMNET]          中国 上海  浦东新区 sh.10086.cn  移动
                                              305.28 ms / 305.17 ms / 305.10 ms
----------------------------------------------------------------------
深圳移动
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 193.00ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 120.196.165.24, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.15 ms / 0.26 ms / 0.10 ms
2   10.2.5.1        *                         RFC1918          
                                              4.20 ms / 3.89 ms / 3.49 ms
3   10.134.34.12    *                         RFC1918          
                                              8.45 ms / 8.04 ms / 8.55 ms
4   10.134.34.9     *                         RFC1918          
                                              0.29 ms / 0.22 ms / 0.27 ms
5   10.253.3.17     *                         RFC1918          
                                              49.73 ms / 59.68 ms / 9.21 ms
6   10.252.6.197    *                         RFC1918          
                                              0.54 ms / 0.56 ms / 0.57 ms
7   *
8   81.212.212.226  AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-1---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.58 ms / 0.62 ms / 0.66 ms
9   81.212.203.102  AS9121                    土耳其 伊斯坦布尔省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-1---00-atakoy-sr14s-t2-1.statik.turktelekom.com.tr   0.89 ms / 0.91 ms / 0.97 ms
10  *
11  212.156.101.196 AS9121   [TTNET]          德国 黑森 美因河畔法兰克福  turktelekom.com.tr 
    301-fra-col-2---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   37.64 ms / 37.69 ms / 37.57 ms
12  *
13  *
14  4.68.127.18     AS3356                    德国 黑森 美因河畔法兰克福  lumen.com 
    58453-3356-frf.sp.lumen.tech              40.04 ms / 40.08 ms / 40.05 ms
15  223.120.11.197  AS58453  [CMI-INT]        中国 香港   cmi.chinamobile.com  移动
                                              35.16 ms / 35.20 ms / 35.40 ms
    [MPLS: Lbl 53803, TC 0, S 1, TTL 1]
16  223.120.14.154  AS58453  [CMI-INT]        德国 黑森 美因河畔法兰克福  cmi.chinamobile.com  移动
                                              267.28 ms / * ms / * ms
    [MPLS: Lbl 4142, TC 0, S 1, TTL 1]
17  221.183.92.21   AS9808   [CMNET]          中国 广东 广州 I-C chinamobileltd.com  移动
                                              256.77 ms / 256.69 ms / 256.59 ms
18  221.183.89.246  AS9808   [CMNET]          中国 广东 广州  chinamobileltd.com  移动
                                              311.16 ms / * ms / * ms
19  221.183.71.82   AS9808   [CMNET]          中国 广东 广州  chinamobileltd.com  移动
                                              261.52 ms / 261.48 ms / 261.48 ms
20  221.183.110.170 AS9808   [CMNET]          中国 广东 广州  chinamobileltd.com  移动
                                              265.14 ms / 264.99 ms / 265.02 ms
21  120.196.165.24  AS56040  [APNIC-AP]       中国 广东 深圳  gd.10086.cn  移动
                                              266.75 ms / 266.81 ms / 266.93 ms
----------------------------------------------------------------------
成都教育网
NextTrace v1.5.0 2025-11-28T02:24:32Z 82cebb7
[NextTrace API] preferred API IP - 45.131.71.225 - 185.47ms - Misaka.BER
IP Geo Data Provider: LeoMoeAPI
traceroute to 202.112.14.151, 30 hops max, 52 bytes payload, ICMP mode
1   91.132.51.1     AS215068                  土耳其 伊斯坦堡省 伊斯坦布尔  eniyisunucum.com 
    _gateway                                  0.22 ms / 0.18 ms / 0.10 ms
2   10.2.5.1        *                         RFC1918          
                                              6.83 ms / 6.05 ms / 5.33 ms
3   10.134.34.4     *                         RFC1918          
                                              1.89 ms / 1.05 ms / 3.00 ms
4   10.134.34.1     *                         RFC1918          
                                              0.34 ms / 0.59 ms / 0.29 ms
5   10.253.3.17     *                         RFC1918          
                                              38.40 ms / 21.14 ms / 36.18 ms
6   10.252.6.197    *                         RFC1918          
                                              0.49 ms / 0.53 ms / 0.62 ms
7   95.3.56.189     AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    95.3.56.189.static.ttnet.com.tr           0.59 ms / 0.62 ms / 0.72 ms
8   81.212.214.26   AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-atakoy-sr14s-t2-2---00-atakoy-sr7s-t3-1.statik.turktelekom.com.tr   0.65 ms / 0.68 ms / 0.85 ms
9   212.156.252.237 AS9121                    土耳其 伊斯坦堡省 伊斯坦布尔  turktelekom.com.tr 
    00-gayrettepe-sr14s-t2-2---00-atakoy-sr14s-t2-2.statik.turktelekom.com.tr   1.26 ms / 1.17 ms / 1.28 ms
10  *
11  212.156.140.114 AS9121   [TTNET]          奥地利 维也纳 维也纳  turktelekom.com.tr 
    305-vie-col-1---00-ebgp-gayrettepe-sr12e-k.statik.turktelekom.com.tr   26.61 ms / 26.69 ms / 26.67 ms
12  62.115.36.190   AS1299   [ARELION-NET]    奥地利 维也纳 维也纳  arelion.com 
    win-b2-link.ip.twelve99.net               36.50 ms / 36.38 ms / 36.37 ms
13  62.115.114.184  AS1299   [ARELION-NET]    奥地利 维也纳 维也纳  arelion.com 
    win-bb1-link.ip.twelve99.net              38.45 ms / 38.36 ms / 38.36 ms
    [MPLS: Lbl 415600, TC 0, S 1, TTL 1]
14  62.115.137.202  AS1299   [ARELION-NET]    德国 黑森州 美因河畔法兰克福  arelion.com 
    ffm-bb1-link.ip.twelve99.net              36.16 ms / 36.28 ms / 36.19 ms
    [MPLS: Lbl 415600, TC 0, S 1, TTL 1]
15  62.115.124.59   AS1299   [ARELION-NET]    法国 普罗旺斯-阿尔卑斯-蓝色海岸大区 马赛  arelion.com 
    mei-b5-link.ip.twelve99.net               52.06 ms / 51.88 ms / 51.98 ms
    [MPLS: Lbl 415600, TC 0, S 1, TTL 1]
16  62.115.139.164  AS1299   [ARELION-NET]    新加坡    arelion.com 
    sng-b7-link.ip.twelve99.net               283.98 ms / 283.37 ms / 283.81 ms
    [MPLS: Lbl 415600, TC 0, S 1, TTL 1]
17  62.115.142.87   AS1299   [ARELION-NET]    中国 香港   arelion.com 
    hnk-b4-link.ip.twelve99.net               282.12 ms / 281.94 ms / * ms
18  80.239.130.173  AS1299                    中国 香港   arelion.com 
                                              272.88 ms / 272.79 ms / 283.05 ms
19  101.4.114.181   AS4538   [BJR-CERNET]     中国 北京 海淀区清华园李兆基科技大楼 CERNET-HKG_BJR X-I edu.cn  教育网
                                              314.85 ms / 314.58 ms / 314.43 ms
20  *
21  101.4.117.81    AS4538   [BJR-CERNET]     中国 北京   edu.cn  教育网
                                              * ms / * ms / 319.71 ms
22  101.4.115.249   AS4538   [BJR-CERNET]     中国 北京   edu.cn  教育网
                                              322.54 ms / 322.57 ms / 323.58 ms
23  101.4.112.14    AS4538   [BJR-CERNET]     中国 北京   edu.cn  教育网
                                              346.06 ms / 345.90 ms / 346.69 ms
24  101.4.112.49    AS4538   [BJR-CERNET]     中国 陕西 西安  edu.cn 
                                              326.05 ms / 325.66 ms / 327.09 ms
25  *
26  101.4.112.194   AS4538   [BJR-CERNET]     中国 宁夏省 银川市  edu.cn 
                                              360.41 ms / 367.15 ms / 360.53 ms
27  202.115.255.213 AS4538   [CERNET-CN]      中国 四川 成都 武侯区 edu.cn  教育网
                                              * ms / * ms / 349.93 ms
28  *
29  *
30  *
----------------------------------------------------------------------
```
