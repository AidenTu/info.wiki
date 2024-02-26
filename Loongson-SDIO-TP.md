```shell
[星期一 17:33] Aiden Tu
1.上电进入pmon

2.加载内核和文件系统：

  （1）usb方式（需要在板卡上电前插入U盘）：

       加载内核：    load （usb0,0)/文件路径/vmlinuz-ss-4

       加载文件系统：initrd  （usb0,0）/文件路径/initrd.cpio

   (1)网络tftp方式（需要主机安装tftp）：

       网线插入靠近usb一侧的网口

       配置ip：     ifconfig syn1 板卡ip

       加载内核：    load tftp://主机ip/主机tftp目录路径/vmlinuz-ss-4

       加载文件系统：initrd  tftp://主机ip/主机tftp目录路径/initrd.cpio
 
3.启动进入内核

    g console=ttyS0,115200
 
 
	ifconfig syn1 192.168.1.102

	load tftp://192.168.1.101/vmlinuz-ss-4

	initrd  tftp://192.168.1.101/initrd.cpio

	g console=ttyS0,115200

   ifconfig eth1 192.168.1.102

   tftp -g 192.168.1.101 -r sncmfmac.ko

   insmod sncmfmac.ko debug=0x001fffdf
[星期一 17:35] Aiden Tu
Files & images         R:\R&D\Aiden\0_bin\Loongson
```


**Update Date: 2023-08-08**

| Mode | Host TX | Host RX | SDIO Host|
| :---: | :---: | :---: | :---: | 
|UDP Throughput||||
| Host Read 1bit-IRQ Mode | 21.3  Mbps |  17.1 Mbps | Linux PC |
| Host Read OOB 4bit Mode | 22.1Mbps |  27.6 Mbps | Goke Platform |
|TCP Throughput|||
| Host Read 1bit-IRQ Mode |  17.9 Mbps | 14.1 Mbps |  Linux PC |
| Host Read OOB 4bit Mode |  21.0 Mbps |  10.1 Mbps |  Goke Platform |