# 1.xiaohu wifi connect
```
wifi reg_evt_cb
wifi sta_start
wifi sta_cfg aidentest 0 0 00:00:00:00:00:00 0 0
wifi sta_connect
```

# 2.xiaohu Plug into linux PC
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/d5296307-bdd1-4177-a2ab-c0ef9b73e1d9">

# 3.Host Code Build
```
cp configs/cfg_sdio_normal.mk cfg.mk
make
make apps
```
File sncmfmac.ko in xiaohu-ax/  
File sncm_link in xiaohu-ax/app/sncm_cmd  
File sncm_cmd in xiaohu-ax/app/sncm_cmd  


# 4.Host connect to xiaohu
4.1 make sure host identify the SDIO card
```
dmesg
mmc0: new SDIO card at address 0002
```
4.2 install ko
```
insmod sncmfmac.ko
dmesg
[   83.360882] sncmfmac: loading out-of-tree module taints kernel.
[   83.360991] sncmfmac: module verification failed: signature and/or required key mis
[   83.367122] sncmfmac: sncmf_c_preinit_dcmds: Chip     : 0x0
[   83.367135] sncmfmac: sncmf_c_preinit_dcmds: Chip  Rev: 0x0
[   83.367138] sncmfmac: sncmf_c_preinit_dcmds: Board Rev: 0x0
[   83.367141] sncmfmac: sncmf_c_preinit_dcmds: Ucode Rev: 0xf2272c35
[   84.382707] IPv6: ADDRCONF(NETDEV_CHANGE): wlan0: link becomes ready
```

4.3 get wifi info from wise
```
./sncm_link &
./sncm_cmd get_mac
./sncm_cmd get_ip
root@iot-ThinkPad-T430:/home/iot/aiden/xiaohu-ax/app/sncm_cmd/cmd# ifconfig
enp0s25: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.12.7.76  netmask 255.255.255.0  broadcast 10.12.7.255
        inet6 fe80::4e85:50cb:e58e:a335  prefixlen 64  scopeid 0x20<link>
        inet6 fde1:45bd:8ca5::df7  prefixlen 128  scopeid 0x0<global>
        inet6 fde1:45bd:8ca5:0:837a:ecfd:29ef:7c3e  prefixlen 64  scopeid 0x0<global>
        inet6 fde1:45bd:8ca5:0:bfb0:f966:307d:24d6  prefixlen 64  scopeid 0x0<global>
        ether 28:d2:44:19:70:86  txqueuelen 1000  (Ethernet)
        RX packets 2454  bytes 267771 (267.7 KB)
        RX errors 0  dropped 56  overruns 0  frame 0
        TX packets 628  bytes 104011 (104.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xf2500000-f2520000

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 256  bytes 26462 (26.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 256  bytes 26462 (26.4 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.3.3  netmask 255.255.255.0  broadcast 192.168.3.255
        inet6 fe80::731c:acda:8c25:9658  prefixlen 64  scopeid 0x20<link>
        ether 64:f9:47:f0:01:20  txqueuelen 1000  (Ethernet)
        RX packets 2  bytes 92 (92.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 50  bytes 12433 (12.4 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp3s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.31.113  netmask 255.255.255.0  broadcast 192.168.31.255
        inet6 fe80::fbbc:79f1:a570:a37f  prefixlen 64  scopeid 0x20<link>
        ether 7c:e9:d3:ef:38:05  txqueuelen 1000  (Ethernet)
        RX packets 96  bytes 12920 (12.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 170  bytes 23555 (23.5 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

# 5.ping
```
root@iot-ThinkPad-T430:/home/iot/aiden/xiaohu-ax/app/sncm_cmd/cmd# ping 192.168.3.1
PING 192.168.3.1 (192.168.3.1) 56(84) bytes of data.
64 bytes from 192.168.3.1: icmp_seq=1 ttl=64 time=2041 ms
64 bytes from 192.168.3.1: icmp_seq=2 ttl=64 time=1027 ms
64 bytes from 192.168.3.1: icmp_seq=3 ttl=64 time=435 ms
64 bytes from 192.168.3.1: icmp_seq=4 ttl=64 time=864 ms
64 bytes from 192.168.3.1: icmp_seq=5 ttl=64 time=1010 ms
^C
--- 192.168.3.1 ping statistics ---
```
