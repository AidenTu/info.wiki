- SDIO 讲解
   - [WISEN端讲解 by Page](https://senscomm2-my.sharepoint.com/:v:/r/personal/aiden_tu_senscomm_com/Documents/%E5%BD%95%E5%88%B6/sdio%20code%20study%20byPage.mp4?csf=1&web=1&e=OnN9bt)
   - [Host端讲解 by Felix](https://senscomm2-my.sharepoint.com/:v:/r/personal/aiden_tu_senscomm_com/Documents/%E5%BD%95%E5%88%B6/sdio%20code%20study%20host%20by%20Felix.mp4?csf=1&web=1&e=17Jtx4)

-----------------------------------------------
- Goke SDIO  
![image](https://user-images.githubusercontent.com/126737324/228499834-29b9e456-98cb-418a-9a3d-30aa48d62038.png)

-----------------------------------------------
- 君正开发板上验证SDIO  
  - username: **root**<br>passwd: 空
  - echo 8 > /proc/sys/kernel/printk
  - cd /lib/modules/
  - insmod mmc_core.ko
  - insmod mmc_block.ko
  - insmod sdhci.ko
  - insmod ingenic_sdhci_sdio.ko
  - ifconfig eth0 192.168.3.5 netmask 255.255.255.0
  - tftp -r scmsdiot41-2.ko 192.168.3.52 -g (X:\R&D\Felix\SDIO)
  - insmod scmsdiot41-2.ko debug=0x001fffff  

```
scmsdiot41-2.ko      100% |*******************************| 15592   0:00:00 ETA
[root@Zeratul:modules]#   insmod scmsdiot41-2.ko debug=0x001fffff
[   39.089366] scmsdio: unknown parameter 'debug' ignored
[   39.094958] +scm_sdio_init
[   39.097867] wbuf        : 82079000
[   39.101406] rbuf        : 82078000
[   39.105020] sdio boot   : yes
[   39.108123] netlink initailized
[   39.111591] +scm_sdio_probe
[   39.114644] func num 1
[   39.117542] SDIO_CCCR_IF  : 0x00
[   39.120899] -scm_sdio_probe
[   39.124031] +scm_sdio_probe
[   39.126925] func num 2
[   39.129583] -scm_sdio_probe
[   39.132609] +scm_sdio_probe
[   39.135546] func num 3
[   39.138222] -scm_sdio_probe
[   39.141258] +scm_sdio_probe
[   39.144181] func num 4
[   39.147183] -scm_sdio_probe
[   39.150401] +scm_sdio_probe
[   39.153344] func num 5
[   39.156028] -scm_sdio_probe
[   39.159095] +scm_sdio_probe
[   39.161989] func num 6
[   39.164680] -scm_sdio_probe
[   39.167724] +scm_sdio_probe
[   39.170617] func num 7
[   39.173306] download start /lib/firmware/wise.data
[   39.178352] Can not find /lib/firmware/wise.data
[   39.183429] -scm_sdio_probe
[   39.186343] Test command information by page
[   39.190766] fn num    : 1
[   39.193516] cmd_idx   : 1
[   39.196225] operation : write
[   39.199289] addr_fixed: yes
[   39.202172] addr      : 0x00000000
[   39.205732] len       : 600
[   39.209009] write return 0
[   39.211814] no liteners

 

[   41.627761] Test command information by page
[   41.632190] fn num    : 1
[   41.634921] cmd_idx   : 1
[   41.637629] operation : write
[   41.640693] addr_fixed: yes
[   41.643589] addr      : 0x00000000
[   41.647186] len       : 600
[   41.650566] write return 0
[   41.653434] no liteners
[   44.078342] Test command information by page
[   44.082920] fn num    : 1
[   44.085658] cmd_idx   : 1
[   44.088370] operation : write
[   44.091434] addr_fixed: yes
[   44.094377] addr      : 0x00000000
[   44.097892] len       : 600
[   44.101243] write return 0
[   44.104090] no liteners

 

[   46.519811] Test command information by page
[   46.524324] fn num    : 1
[   46.527032] cmd_idx   : 1
[   46.529736] operation : write
[   46.532821] addr_fixed: yes
[   46.535707] addr      : 0x00000000
[   46.539219] len       : 600
[   46.542578] write return 0
[   46.545429] no liteners
```

- wise测试sdio发包  
```
$
$ sdio tx 20 1
[003654.14$ 3137] [SDIO] TEST Result Total try(1), m_buf fail(0) successful tx
[003654.143847] [SDIO] Test end

[root@Zeratul:modules]# [   61.343082] irq 1
[   61.345198] read len : 36
[   61.348033] no liteners
```

- 君正识别xiaohu EVB sdio失败  

| 模块 | 转接头 | 厂家 | 结果 |
|:---:|:---:|:---:|:---:|
| FPGA | 有 | Ingenic | $\color{green}{OK} $ |
| EVB | 无 | Fullhan | $\color{green}{OK} $ |
| EVB | 有 | Ingenic | $\color{red}{Fail} $ |
| EVB | 有 | Goke | $\color{red}{国科console没显示(可能没识别到,也有可能日志没打印)} $<br>$\color{red}{准备从wise端看log} $ |