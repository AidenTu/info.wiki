Boot Flow:
1. wise.scmboot.ram.bin(in D25) load wise.scmboot.bin from Flash to AHB-SRAM
2. Jump to SRAM to execute wise.scmboot.bin
3. The wise.scmboot.bin will load part of main firmware, e.g., start up, irq handlers, etc., into ILM and jump to the starting address.
The rest of the main firmware stays on the SPI flash memory, so XIP mode.
4. Our main firmware will run on both ILM and SPI flash.  

<image width=600 src="https://github.com/AidenTu/info/assets/126737324/80da6134-8af7-4ecd-807e-20b70599e089">
