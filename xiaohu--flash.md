First of all wise.mcuboot.bin start address is CONFIG value.

CONFIG_FLASH_IMAGE_OFFSET is in .config

There is same config in bootloader (wise.scmboot.bin)  


 

wise.scmboot.bin header size is 0xa0 and header structure is in /hal/soc/scm2010/head.h

You can find how to verify bootloader header in /app/rom/main.c

/hal/soc/scm2010/mkimage.c (mkimage binary) create header of after build.  

<image width=600 src="https://github.com/AidenTu/info/assets/126737324/cd1b51ac-ce77-499a-aee5-f284ae6ded63">  


 

We are using mcuboot (open source bootloader),

0x20 is mcuboot header size. 

The start of verification to jump from mcuboot (wise.scmboot.bin) to wise.mcuboot.bin can be found in /lib/scm_mcuboot/boot/wise/main.c.

wise.mcuboot.bin is created by "imgtool" application after build.

 

https://docs.mcuboot.com/design.html