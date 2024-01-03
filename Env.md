远程软件使用VNC

|              |PC1                           |  PC3                           |PC2                           | 小型抓包本|Sniffer|QRA Win PC|屏蔽箱Robbie|
|--------------|------------------------------|-------------------------------|-------------------------------|-------------------|---|---|---|
| **IP**       | 10.12.7.101                  |  10.12.7.103                  |10.12.7.102                  |10.12.7.74|10.12.7.106|10.12.7.111|-|
| **AnyDesk**  | 899 652 765                  |                               |   943 989 677                |||||
| **Username** |     Senscomm                 |     SW-Test                   |SW-Test                   |da|iot|jason.wang|robbiejin|
| **Password** |        Senscomm2021          |     Senscomm2021              |Senscomm2021              |1|iot|qwerty|1|
| **SSID**     |       HUAWEI-Test            |    VelaOS                     |                      |sudo cp .Xauthority /root/<br>./start_sniffer_felix.sh 1||||




|      关联        | STA_Open                    | STA_WPA2-PSK                | STA_WPA3 SAE pmk强制使能   |   AP Mode                       |         
|--------------|---------------------------------|-----------------------------|---------------------------|---------------------------------|
|              |wapi mode wlan0 2                | wapi mode wlan0 2           | wapi pmf wlan0 2          |ifup wlan1                       |
|              |wapi psk wlan0 00000000 0        | wapi psk wlan0 12345678 3   | wapi psk wlan0 12345678 4 | wapi mode wlan1 3               |          
|              |wapi essid wlan0 VelaOS 1        | wapi essid wlan0 VelaOS 1   | wapi essid wlan0 VelaOS 1 | wapi freq wlan1 6 1             |
|              |renew wlan0                      | renew wlan0                 | renew wlan0               | wapi psk wlan1 12345678 3       |
|              |                                 |                             |                           | wapi essid wlan1 Jesse_VelaOs 1 |

EVB assoc
```shell
write 0xe0d0002c 1
write 0xF0E00008 0x00000080
write 0xf0e00018 0x5002

wpa_supplicant -iwlan0 -B -ddt
wpa_cli -i wlan0 add_network
wpa_cli -i wlan0 disable_network 0
wpa_cli -i wlan0 set_network 0 key_mgmt WPA-PSK WPA-EAP
wpa_cli -i wlan0 set_network 0 ssid "Xiaomi_7AB6"
wpa_cli -i wlan0 set_network 0 psk "12345678"
wpa_cli -i wlan0 set_network 0 mode 0
wpa_cli -i wlan0 enable_network 0
dhclient wlan0
```

# 确认FPGA烧录的版本是否正确
远程PC里的软件FPGA AEConsole生成config，目前用3.2.45版本或更高  

![image](https://user-images.githubusercontent.com/126737324/228411034-e50b4d41-9fe7-4ede-8e09-5af85f3a24eb.png)
--------------------------------------------------------------------------------
# 编译相关image  

|      Folder        |Description                         | CMD                           | File Name |
|--------------------|------------------------------------|-------------------------------|-----------|
|Nuttx               |nuttx elf文件                       |make distclean<br> ./tools/configure.sh xiaohu-fpga-p5:bootloader_ram<br>make               |**nuttx**      |
|Nuttx               |boot                       |make distclean<br> ./tools/configure.sh xiaohu-fpga-p5:bootloader<br>make               |**nuttx.scmboot.bin**      |
|Nuttx               |app                       |make distclean<br> ./tools/configure.sh -E -a ../apps/  -l xiaohu-fpga-p5:wapi<br>make               |**nuttx.mcuboot.bin**      |
|               |                      |make distclean<br> ./tools/configure.sh -E -a ../apps/  -l xiaohu-fpga-p5:concurrent<br>make               |      |
|               |                      |make distclean<br> ./tools/configure.sh -l xiaohu-fpga-p5:velaostest;<br>make               |      |
|Wise               |wise                       |make distclean<br> make scm2010_nuttx_dbg_defconfig<br>make               |**wise.bin**      |
--------------------------------------------------------------------------------
# GDB烧录  

| Step | Flash CMD |                                  |
| :---: | --- |---                                    |
| 0. | startup openocd.exe                            |
| 1. | /opt/nds32le-elf-mculib-v5/bin/riscv32-elf-gdb |
| 2. | target remote 10.12.7.103:1234 |IPC            |
|    | target remote 10.12.7.103:1235 |StandAlone     |
| 3. | mon program R:/R&D/Aiden/0_bin/xiaohu-fpga-ipc/0328/wise.bin 0x80140000  |       |
|    |mon program  R:/R&D/Aiden/0_bin/xiaohu-fpga-ipc/nuttx.mcuboot.bin 0x80040000 |    |
| 4. |reset-and-hold|    |
| 5. |jump *0x80040020|StandAlone   |
|     |jump *0x800000a0|IPC|

# Fiber v1 RF settings CMD
```shell
write 0xe0d0002c 1
write 0xF0E00008 0x00000080
write 0xf0e00018 0x5002
actt rf rx_dcoc_cal 10 1 0
actt rf tx_lo_leakage_coarse_cal 0
write 0xf0f28030 0x00201c05
write 0xF0E00008 0x00000080
write 0xf0e00018 0x00005002
write 0xf0f29000 0x00000010
write 0xe0209310 0x00000054
```

# suzhou office router
|Owner|Brand|Model|Chipset|
|-|-|-|-|
|QRA||||
||ASUS|ax3000|BCM6750 + BCM43684|
||ASUS|ax86u|BCM6710 + BCM43684|
||ASUS|ax86u pro|BCM6715 + BCM6715|
||ASUS|ax88u|BCM43684|
||ASUS|gt-ax6000|BCM6715 * 2|
|IoT||||
||XIAOMI|ax3600|QCA9889|
||HUAWEI|ax3|凌霄芯片|
||ASUS|ax89x|QCN5054 + 5024|
|TAIHU||||
||腾达|ax12 pro|BCM6756|
||TPLINK|XDR3020|MT7981|
||TPLINK|TL-XDR3010|IPQ5000|
||ZTE|E1630|ZX279128R+MT7916+MT7976|
|CE||||
|Robbie|TPLINK|TL-XDR3010 AX3000|QCN6102|
|Aiden|HUAWEI|AX3 Pro|IPQ5018|