1. VNC viewer登录远程PC1(不要用windows remote desk，会把别人踢掉)  

|              |PC1                           | PC3                           | 
|--------------|------------------------------|-------------------------------|
| **IP**       | 10.12.7.101                  |  10.12.7.103                  |
| **AnyDesk**  | 899 652 765                  |                               |
| **Username** |     Senscomm                 |     SW-Test                   |
| **Password** |        Senscomm2021          |     Senscomm2021              |
| **SSID**     |       HUAWEI-Test            |                               |
--------------------------------------------------------------------------------
2. 确认FPGA烧录的版本是否正确
远程PC里的软件FPGA AEConsole生成config，目前用3.2.45版本或更高  

![image](https://user-images.githubusercontent.com/126737324/228411034-e50b4d41-9fe7-4ede-8e09-5af85f3a24eb.png)
--------------------------------------------------------------------------------
3. 编译相关image  

|      Folder        |Description                         | CMD                           | File Name |
|--------------------|------------------------------------|-------------------------------|-----------|
|Nuttx               |nuttx elf文件                       |make distclean<br> ./tools/configure.sh xiaohu-fpga-p5:bootloader_ram<br>make               |**nuttx**      |
|Nuttx               |boot                       |make distclean<br> ./tools/configure.sh xiaohu-fpga-p5:bootloader<br>make               |**nuttx.scmboot.bin**      |
|Nuttx               |app                       |make distclean<br> ./tools/configure.sh -E -a ../apps/  -l xiaohu-fpga-p5:wapi<br>make               |**nuttx.mcuboot.bin**      |
|               |                      |make distclean<br> ./tools/configure.sh -E -a ../apps/  -l xiaohu-fpga-p5:concurrent<br>make               |      |
|               |                      |make distclean<br> ./tools/configure.sh -l xiaohu-fpga-p5:velaostest;<br>make               |      |
|Wise               |wise                       |make distclean<br> make scm2010_nuttx_dbg_defconfig<br>make               |**wise.bin**      |
--------------------------------------------------------------------------------
4. GDB烧录  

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