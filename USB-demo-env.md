# Check usb mount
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

# Install wpa_supplicat
```
sudo apt-get install libssl-dev
sudo apt install libdbus-1-dev dbus-x11
sudo apt install libnl-3-dev
sudo apt install libnl-genl-3-dev libnl-route-3-dev
cd wpa_supplicant
make
make install
```

# Get wifi interface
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

# config wpa_supplicant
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

# Connect to wifi
```
sudo killall wpa_supplicant
sudo /home/iot/aiden/wpa_supplicant-2.10/wpa_supplicant/wpa_supplicant -iwlx64f947f00120 -c/home/iot/aiden/wpa_supplicant.conf  -g/var/run/wpa_supplicant-global -ddt -B
sudo dhclient wlx64f947f00120
```