|              |PC1                           |  PC3                           |PC2                           | Linux PC(borrow from QRA)|Sniffer|
|--------------|------------------------------|-------------------------------|-------------------------------|-------------------|---|
| **IP**       | 10.12.7.101                  |  10.12.7.103                  |10.12.7.102                  |10.12.7.74|10.12.7.106|
| **AnyDesk**  | 899 652 765                  |                               |   943 989 677                |||
| **Username** |     Senscomm                 |     SW-Test                   |SW-Test                   |scm|iot|
| **Password** |        Senscomm2021          |     Senscomm2021              |Senscomm2021              |1234|iot|
| **SSID**     |       HUAWEI-Test            |    VelaOS                     |                      |startup vnc server: `x11vnc &`||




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