||Hi3861 TX|SCM1612 TX|Hi3861 RX|SCM1612 RX|
|:-:|:-:|:-:|:-:|:-:|
|**AP Mode**|||||
|TCP|15 Mbps||10.4 Mbps||
|UDP|20 Mbps||10.2 Mbps||
|**STA Mode**|||||
|TCP|14.4 Mbps|21.0 Mbps|10.3 Mbps|10.1 Mbps|
|UDP|19.7 Mbps|22.1Mbps|13.3 Mbps|27.6 Mbps|

用OOB 是因为我们使用的sdvt IP有问题

正常行为，应该在一个窗口期(interrupt period)内target去下拉data1，通知Host来read。

出问题的时候，target回完cmd53 response后，想要下拉D1通知host来read。
但是Host此时要发数据，D1 010101发包，与target行为冲突，导致接下来一堆错误处理。


所以我们现在借用外部一个GPIO来当中断。host判断这个GPIO来读值。

# XIP Mode
* Host Read Poll Mode
  * Only Host Write
  * Only Host Read
  * Simultaneous Host Write and Host Read
  * Host TX  
    `iperf3 -u -c 192.168.60.13 -b 20m -i 2`
  * PC TX   
    `iperf3 -u -c 192.168.60.13 -b 5m -i 2`  ---> why diff 20M & 5M
* Host Read IRQ Mode ---> **Enable CONFIG_SDIO_USE_TXIRQ**
  * Only Host Write
  * Only Host Read
* Switching 1bit and 4bit Mode ---> **Enable CONFIG_SDIO_USE_TXIRQ**
* 1bit Mode
  * Only Host Write
  * Only Host Read
  * TP低，原因是因为Limit by the MBUF nodes Num？
  * Simultaneous Host Write and Host Read[Depends on the PC iperf TX --bitrate config]
  * Host TX  
    `iperf -u -b 2M`
  * PC TX  
    `iperf -u -b 8M`
* UDP Throughput

| 芯片型号 | 协议类型 | 吞吐量 TX (Mbps) | 吞吐量 RX (Mbps) |
|---------|----------|------------------|------------------|
| Hi3861  | UDP      | 18.7             | 13.3             |
| Hi3861  | TCP      | 14.4             | 10.3             |
| Wisen-1 | UDP      | 22.1             | 27.6             |
| Wisen-1 | TCP      | 21.0             | 10.1             |
