# Boot Flow:
1. wise.scmboot.ram.bin(in D25) load wise.scmboot.bin from Flash to AHB-SRAM
2. Jump to SRAM to execute wise.scmboot.bin
3. The wise.scmboot.bin will load part of main firmware, e.g., start up, irq handlers, etc., into ILM and jump to the starting address.
The rest of the main firmware stays on the SPI flash memory, so XIP mode.
4. Our main firmware will run on both ILM and SPI flash.  

<image width=600 src="https://github.com/AidenTu/info/assets/126737324/80da6134-8af7-4ecd-807e-20b70599e089">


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