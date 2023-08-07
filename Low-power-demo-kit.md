# Step 1: Obtain the latest scm1612 evb board.
<image src="https://github.com/AidenTu/info/assets/126737324/213546a0-3f27-454a-81e3-e636c3522d52" width=600>

# Step 2: Download the wise code.
```shell
git clone git@github.com:Senscomm/wise.git
git submodule update --init
```

# Step 3: Modify the compilation options.
```shell
make distclean
make scm1612s_defconfig
make menuconfig
```
## Open the WiFi command line for network configuration.
```shell
   SDK--> Wi-Fi CLI
   [*] Include Wi-Fi STA CLIs for API testing                                                                                            
   [*] Include Wi-Fi SAP CLIs for API testing                                                                                            
   [*] Include Wi-Fi SCAN CLIs for API testing                                                                                           
   [*] Include WI-FI DHCP CLIs for API Testing
```
## Open the PM Test compilation options.
```shell
   Target platform  ---> Power management  ---> [*]   Enable SCM2010 PM test 
   Kernel  ---> Networking support: Disable
   BLE library: Disable
   SDK: Disable
```
