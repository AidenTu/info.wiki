# Prepare Envirment
```
sudo apt-get install libssl-dev
sudo apt install libdbus-1-dev dbus-x11
sudo apt install libnl-3-dev
sudo apt install libnl-genl-3-dev libnl-route-3-dev
cd wpa_supplicant
make
make install
```

```
iwconfig
sudo rfkill unblock all
sudo ifconfig wlx64f947f00120 up
```