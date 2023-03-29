|              |PC1                           | PC3                           | 
|--------------|------------------------------|-------------------------------|
| **IP**       | 10.12.7.101                  |  10.12.7.103                  |
| **AnyDesk**  | 899 652 765                  |                               |
| **Username** |     Senscomm                 |     SW-Test                   |
| **Password** |        Senscomm2021          |     Senscomm2021              |
| **SSID**     |       HUAWEI-Test            |                               |



| Step | Flash CMD |                                  |
| :---: | --- |---                                    |
| 1. | /opt/nds32le-elf-mculib-v5/bin/riscv32-elf-gdb |
| 2. | target remote 10.12.7.103:1234 |IPC            |
|    | target remote 10.12.7.103:1235 |StandAlone     |
| 3. | mon program R:/R&D/Aiden/0_bin/xiaohu-fpga-ipc/0328/wise.bin 0x80140000  |       |
|    |mon program  R:/R&D/Aiden/0_bin/xiaohu-fpga-ipc/nuttx.mcuboot.bin 0x80040000 |    |
| 4. |reset-and-hold|    |
| 5. |jump *0x80040020|   |

|      关联        | STA_Open                    | STA_WPA2-PSK                | STA_WPA3 SAE pmk强制使能   |   AP Mode                       |         
|--------------|---------------------------------|-----------------------------|---------------------------|---------------------------------|
|              |wapi mode wlan0 2                | wapi mode wlan0 2           | wapi pmf wlan0 2          |ifup wlan1                       |
|              |wapi psk wlan0 00000000 0        | wapi psk wlan0 12345678 3   | wapi psk wlan0 12345678 4 | wapi mode wlan1 3               |          
|              |wapi essid wlan0 VelaOS 1        | wapi essid wlan0 VelaOS 1   | wapi essid wlan0 VelaOS 1 | wapi freq wlan1 6 1             |
|              |renew wlan0                      | renew wlan0                 | renew wlan0               | wapi psk wlan1 12345678 3       |
|              |                                 |                             |                           | wapi essid wlan1 Jesse_VelaOs 1 |