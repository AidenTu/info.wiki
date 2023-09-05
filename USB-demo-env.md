# Prepare Envirment
```
# Install wpa_supplicat
sudo apt-get install libssl-dev
sudo apt install libdbus-1-dev dbus-x11
sudo apt install libnl-3-dev
sudo apt install libnl-genl-3-dev libnl-route-3-dev
cd wpa_supplicant
make
make install

# Get wifi interface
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

# config wpa_supplicant
vi wpa_supplicant.conf
ctrl_interface=/run/wpa_supplicant
update_config=1
network={
        ssid="aidentest"
        key_mgmt=NONE
}


# Connect to wifi
sudo killall wpa_supplicant
sudo /home/iot/aiden/wpa_supplicant-2.10/wpa_supplicant/wpa_supplicant -iwlx64f947f00120 -c/home/iot/aiden/wpa_supplicant.conf  -g/var/run/wpa_supplicant-global -ddt -B
sudo dhclient wlx64f947f00120
```