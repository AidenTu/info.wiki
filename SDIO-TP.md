||Hi3861 TX|Hi3861 RX|SCM1612 TX|SCM1612 RX|
|:-:|:-:|:-:|:-:|:-:|
|**AP Mode**|||||
|TCP|15 Mbps|10.4 Mbps|||
|UDP|20 Mbps|10.2 Mbps|||
|**STA Mode**|||||
|TCP|14.4 Mbps|10.3 Mbps|21.0 Mbps|10.1 Mbps|
|UDP|19.7 Mbps|13.3 Mbps|22.1Mbps|27.6 Mbps|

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