commit 47a42068f4bcd7e1bf5dfae552d75731a9b599ef

# build image
```
make distclean
make scm16102s_defconfig
make menuconfig
```
<image src="https://user-images.githubusercontent.com/126737324/236416474-0c01261f-a143-425d-bdfe-28b39f192840.png" width=600>
<image src="https://user-images.githubusercontent.com/126737324/236416666-e3011a95-0b36-44f3-a12b-618d998e7529.png" width=600>
<image src="https://user-images.githubusercontent.com/126737324/236416731-166ba601-039e-4a36-b7c5-8a4a493543df.png" width=600>

# flash image
```
/opt/nds32le-elf-mculib-v5/bin/riscv32-elf-gdb
(gdb) target remote 10.12.7.102:1235
(gdb) mon program R:/R&D/Aiden/0_bin/demo/wise.mcuboot.bin 0x80040000
(gdb) reset-and-hold
(gdb) jump *0x80040020
```

# auto run association
<image src="https://user-images.githubusercontent.com/126737324/236418368-f4d36862-ef62-476a-a85a-ab604ff60dc7.png" width=600>
