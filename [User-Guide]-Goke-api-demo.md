# Auto Connection  
After startup, it will connect to the corresponding Wi-Fi based on the default configuration.
```shell
WISE 2018.02+ (May 08 2023 - 16:18:30 +0800)
$
WIFI CONNECTED
AP SSID: Xiaomi_7AB6
AP BSSID: 8c:de:f9:b7:70:22
AP CH: 6
AP RSSI: -22
Status: CONNECTED

WIFI GOT IP

$ ifconfig
lo: flags=11<UP,BROADCAST,LOOPBACK>  mtu 2048  metric 0
        inet 127.0.0.1  netmask 255.0.0.0  broadcast 127.255.255.255
        ether 00:00:00:00:00:00  txqueuelen 0
        RX packets 96 dropped 0
        TX packets 96

wlan0: flags=104451<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500  metric 0
        inet 192.168.31.228  netmask 255.255.255.0  broadcast 192.168.31.255
        ether 64:f9:47:f0:01:20  txqueuelen 0
        RX packets 52 dropped 0
        TX packets 5

wlan1: flags=34818<BROADCAST,MULTICAST>  mtu 1500  metric 0
        inet 0.0.0.0  netmask 0.0.0.0  broadcast 255.255.255.255
        ether 66:f9:47:f0:01:20  txqueuelen 0
        RX packets 0 dropped 0
        TX packets 0

$ ping 192.168.31.1
PING 192.168.31.1 (192.168.31.1) 56(84) bytes of data.
64 bytes from 192.168.31.1 (192.168.31.1): icmp_seq=1 ttl=64 time=116.551 ms
64 bytes from 192.168.31.1 (192.168.31.1): icmp_seq=2 ttl=64 time=104.677 ms
64 bytes from 192.168.31.1 (192.168.31.1): icmp_seq=3 ttl=64 time=104.031 ms

--- 192.168.31.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2235 ms
rtt min/avg/max = 104.031/108.419/116.551 ms
```

# Disconnect/Connect  
```shell
$ scm_cli sta disconnect

WIFI DISCONNECT
scm_cli_sta_disconnect.
$
$ scm_cli sta connect
scm_cli_sta_connect.
$
WIFI CONNECTED
AP SSID: Xiaomi_7AB6
AP BSSID: 8c:de:f9:b7:70:22
AP CH: 6
AP RSSI: -24
Status: CONNECTED

WIFI GOT IP
```

# SCAN  
1. Full channel scan
```shell
$ scm_cli scan
WiFi: Scan results available
SSID: Xiaomi_7AB6         , ch: 6 , auth_mode: wpa2_psk
SSID: NFC                 , ch: 6 , auth_mode: wpa_wpa2_psk
SSID: Xiaomi_8296_2.4G    , ch: 13, auth_mode: wpa2_psk
SSID: TP-3010             , ch: 11, auth_mode: wpa_wpa2_psk
SSID:                     , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Ent              , ch: 1 , auth_mode: unknown
SSID: SC-IoT              , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Guest            , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: xiaomi2             , ch: 11, auth_mode: wpa2_psk
SSID: SC-Guest            , ch: 1 , auth_mode: wpa_wpa2_psk
SSID:                     , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Ent              , ch: 1 , auth_mode: unknown
SSID: SC-IoT              , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Ent              , ch: 1 , auth_mode: unknown
SSID:                     , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Guest            , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: ASUS_D8             , ch: 5 , auth_mode: wpa2_psk
SSID: SC-IoT              , ch: 1 , auth_mode: wpa_wpa2_psk
SSID:                     , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Ent              , ch: 1 , auth_mode: unknown
SSID: SC-Guest            , ch: 1 , auth_mode: wpa_wpa2_psk
SSID:                     , ch: 1 , auth_mode: wpa_wpa2_psk
SSID: SC-Ent              , ch: 1 , auth_mode: unknown
SSID: pNlMEFD2yL          , ch: 6 , auth_mode: open
SSID: 2222a               , ch: 1 , auth_mode: open
SSID: ChinaNet-Test       , ch: 10, auth_mode: open
SSID: 2222n               , ch: 8 , auth_mode: open
SSID: NMDko9K             , ch: 10, auth_mode: open
```

2. Target channel scan
```shell
$ scm_cli scan channel 8
scan ch 8
WiFi: Scan results available
SSID: 2222n               , ch: 8 , auth_mode: open
$
$
$ scm_cli scan channel 10
scan ch 10
WiFi: Scan results available
SSID: ChinaNet-Test       , ch: 10, auth_mode: open
SSID: NMDko9K             , ch: 10, auth_mode: open
```
# RSSI  
```shell
$ scm_cli sta rssi
scm_cli_sta_get_ap_rssi.
AP RSSI: -23
```
# Reconnection Policy  
1. View parameters
```shell
$ scm_cli sta policy
enable: 0
timeout: 0
period: 0
count: 0
```

2. Set parameters
```shell
$ scm_cli sta policy 1 10 5 10
$ scm_cli sta policy
enable: 1
timeout: 10
period: 5
count: 10
```

3. Re-connect
```shell
$ Wifi reconnect try count: 1

WIFI DISCONNECT
Wifi reconnect try count: 2
Wifi reconnect try count: 3

WIFI CONNECTED
AP SSID: Xiaomi_7AB6
AP BSSID: 8c:de:f9:b7:70:22
AP CH: 6
AP RSSI: -20
Status: CONNECTED

WIFI GOT IP
```
# Manual Connection  
1. Init
```shell
$ scm_cli sta init
scm_cli_sta_init.
```
2. Set config
```shell
$ scm_cli sta setcfg Xiaomi_7AB678 12345678 2
ssid:Xiaomi_7AB678 key:12345678 auth:2
scm_cli_sta_set_cfg.
```
3. Connect
```shell
$ scm_cli sta connect
scm_cli_sta_connect.
$
WIFI CONNECTED
AP SSID: Xiaomi_7AB678
AP BSSID: 8c:de:f9:b7:70:22
AP CH: 6
AP RSSI: -23
Status: CONNECTED

WIFI GOT IP
```