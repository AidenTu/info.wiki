# 1. wise related files build and move to USB host /lib/firmware/
```
make distclean
make scm1612bu_defconfig
make menuconfig
make -j50

iot@iot-ThinkPad-T430:/lib/firmware$ ls -l wise*
-rw-r--r-- 1 root root 32384 9月   5 16:11 wise.bin
-rw-r--r-- 1 root root 37096 9月   5 16:11 wise.data
-rw-r--r-- 1 root root 16248 9月   5 16:11 wise.etext
-rw-r--r-- 1 root root 51988 9月   5 16:11 wise.text

```

# 2. usb host build
```
aiden.tu@sw-build-01:~/Working/xiaohu/xiaohu-ax$ cp configs/cfg_usb.mk cfg.mk
aiden.tu@sw-build-01:~/Working/xiaohu/xiaohu-ax$ make
```


# 3. Check host usb mount
```
iot@iot-ThinkPad-T430:~/aiden/xiaohu-ax$ lsusb
Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 004: ID 04f2:b2da Chicony Electronics Co., Ltd thinkpad t430s camera
Bus 001 Device 036: ID 0a5c:21e6 Broadcom Corp. BCM20702 Bluetooth 4.0 [ThinkPad]
Bus 001 Device 085: ID 3464:4010
Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

```

# 4. Install wpa_supplicat
```
sudo apt-get install libssl-dev
sudo apt install libdbus-1-dev dbus-x11
sudo apt install libnl-3-dev
sudo apt install libnl-genl-3-dev libnl-route-3-dev
cd wpa_supplicant
make
make install
```

# 5. Get wifi interface
```
iot@iot-ThinkPad-T430:~/aiden$ iwconfig
lo        no wireless extensions.

enp0s25   no wireless extensions.

wlp3s0    IEEE 802.11  ESSID:off/any
          Mode:Managed  Access Point: Not-Associated   Tx-Power=20 dBm
          Retry short limit:7   RTS thr=2347 B   Fragment thr:off
          Power Management:on

wlx64f947f00120  IEEE 802.11  ESSID:off/any
          Mode:Managed  Access Point: Not-Associated
          Retry short limit:7   RTS thr:off   Fragment thr:off
          Power Management:off

sudo rfkill unblock all
sudo ifconfig wlx64f947f00120 up
```

# 6. config wpa_supplicant
```
vi wpa_supplicant.conf
ctrl_interface=/run/wpa_supplicant
update_config=1
network={
        ssid="aidentest"
        key_mgmt=NONE
}
```

# Load/unloader driver
```
modprobe cfg80211
insmod sncmfmac.ko
rmmod sncmfmac
rmmod cfg80211
```

# 7. Connect to wifi
```
sudo killall wpa_supplicant
sudo /home/iot/aiden/wpa_supplicant-2.10/wpa_supplicant/wpa_supplicant -iwlx64f947f00120 -c/home/iot/aiden/wpa_supplicant.conf  -g/var/run/wpa_supplicant-global -ddt -B
sudo dhclient wlx64f947f00120

iot@iot-ThinkPad-T430:~/aiden/xiaohu-ax$ ifconfig
enp0s25: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.12.7.76  netmask 255.255.255.0  broadcast 10.12.7.255
        inet6 fde1:45bd:8ca5:0:837a:ecfd:29ef:7c3e  prefixlen 64  scopeid 0x0<global>
        inet6 fde1:45bd:8ca5:0:6b4a:717:de96:cf00  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::4e85:50cb:e58e:a335  prefixlen 64  scopeid 0x20<link>
        inet6 fde1:45bd:8ca5:0:723a:bb4e:111c:514c  prefixlen 64  scopeid 0x0<global>
        inet6 fde1:45bd:8ca5::df7  prefixlen 128  scopeid 0x0<global>
        ether 28:d2:44:19:70:86  txqueuelen 1000  (Ethernet)
        RX packets 974430  bytes 414340942 (414.3 MB)
        RX errors 0  dropped 24690  overruns 0  frame 0
        TX packets 110841  bytes 11442719 (11.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xf2500000-f2520000

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 6352  bytes 838038 (838.0 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6352  bytes 838038 (838.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp3s0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 7c:e9:d3:ef:38:05  txqueuelen 1000  (Ethernet)
        RX packets 8915  bytes 1189470 (1.1 MB)
        RX errors 0  dropped 106  overruns 0  frame 0
        TX packets 7634  bytes 951366 (951.3 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp3s0:avahi: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 169.254.7.86  netmask 255.255.0.0  broadcast 169.254.255.255
        ether 7c:e9:d3:ef:38:05  txqueuelen 1000  (Ethernet)

wlx64f947f00120: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.223  netmask 255.255.255.0  broadcast 192.168.1.255
        ether 64:f9:47:f0:01:20  txqueuelen 1000  (Ethernet)
        RX packets 78  bytes 27136 (27.1 KB)
        RX errors 0  dropped 57  overruns 0  frame 0
        TX packets 10  bytes 2085 (2.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```