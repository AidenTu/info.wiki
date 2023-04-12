# 国科硬件文档
[7202V330RB_B_VER.A.pdf](https://github.com/AidenTu/info/files/11206163/7202V330RB_B_VER.A.pdf)


# USB PHY的I2C
J8.1： GPIO23, mode 0,  E9,     I2C0_SCL
J8.2： GPIO24, mode 0,  E10,  I2C0_SDA,  

![image](https://user-images.githubusercontent.com/126737324/231093979-97f60672-f413-467d-9f4d-8d86cefffa45.png)<br>
![image](https://user-images.githubusercontent.com/126737324/231094006-0d1a2370-cf38-43d4-a7ea-c2b04a4b63d5.png)<br>
![image](https://user-images.githubusercontent.com/126737324/231094026-a82749c0-ed60-4782-b48a-a43259ac22e2.png)


# sdio转接板硬件图
![sdio硬件图](https://user-images.githubusercontent.com/126737324/231067022-fb8585d6-1b73-40d1-a8a2-388eef6def29.jpg)


# SDIO 讲解
   - [WISEN端讲解 by Page](https://senscomm2-my.sharepoint.com/:v:/r/personal/aiden_tu_senscomm_com/Documents/%E5%BD%95%E5%88%B6/sdio%20code%20study%20byPage.mp4?csf=1&web=1&e=OnN9bt)
   - [Host端讲解 by Felix](https://senscomm2-my.sharepoint.com/:v:/r/personal/aiden_tu_senscomm_com/Documents/%E5%BD%95%E5%88%B6/sdio%20code%20study%20host%20by%20Felix.mp4?csf=1&web=1&e=17Jtx4)

-----------------------------------------------
# Goke SDIO  
![image](https://user-images.githubusercontent.com/126737324/228499834-29b9e456-98cb-418a-9a3d-30aa48d62038.png)

-----------------------------------------------
# 君正开发板上验证SDIO  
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

```shell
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
```bash
$
$ sdio tx 20 1
[003654.14$ 3137] [SDIO] TEST Result Total try(1), m_buf fail(0) successful tx
[003654.143847] [SDIO] Test end

[root@Zeratul:modules]# [   61.343082] irq 1
[   61.345198] read len : 36
[   61.348033] no liteners
```

- scm_sdio.c
```c
#include <linux/module.h>
#include <linux/moduleparam.h>
#include <linux/init.h>
#include <linux/kernel.h>
#include <linux/version.h>
#include <linux/mm.h>
#include <linux/uaccess.h>
#include <linux/sched.h>
#include <linux/slab.h>
#include <linux/fs.h>
#include <linux/delay.h>

#include <linux/mmc/core.h>
#include <linux/mmc/host.h>
#include <linux/mmc/card.h>
#include <linux/mmc/mmc.h>
#include <linux/mmc/sdio.h>
#include <linux/mmc/sdio_func.h>
#include <linux/mmc/sdio_ids.h>

#include "netlink_k.h"

#define dbg printk

#define SCM_VENDOR_ID       0x3364
#define SCM_DEVICE_ID       0x4010

#define NETLINK_SDIO        30

#define MAX_SDIO_DATA_LEN   4096

#define DOWNLOAD_SIZE       2048

#define DEVICE_TIMEOUT_SEC  5

#define SDIO_BLOCK_SIZE     512

#define SDIO_BOOT_COMPLETE  1
#define SDIO_DATA_COMPLETE  2
#define SDIO_BOOT_FAIL      3

#define MAX_SDIO_FN_NUM     7

#define WISE_SPLIT_IMAGE_DATA   "/lib/firmware/wise.data"
#define WISE_SPLIT_IMAGE_ETEXT  "/lib/firmware/wise.etext"
#define WISE_SPLIT_IMAGE_TEXT   "/lib/firmware/wise.text"
#define WISE_SPLIT_IMAGE_BIN    "/lib/firmware/wise.bin"

char * split_image_name[4]  = {
    WISE_SPLIT_IMAGE_DATA,
    WISE_SPLIT_IMAGE_ETEXT,
    WISE_SPLIT_IMAGE_TEXT,
    WISE_SPLIT_IMAGE_BIN,
};


char * cmd_name[3] = { "CMD52", "CMD53", "CMD_HW_RESET" };

int sdio_boot = 1;
module_param(sdio_boot, int, 0660);

uint8_t *wbuf;
uint8_t *rbuf;

struct delayed_work mmc_reset_work;
struct sock *netlink_sock;
struct sdio_func *func_list[MAX_SDIO_FN_NUM + 1];

enum sdio_cmd_idx  {
    CMD_52          = 0,
    CMD_53          = 1,
    CMD_HW_RESET    = 2,
};

struct sdio_test_cmd {
    uint8_t fn_num;
    uint8_t cmd_idx;
    uint8_t is_write;
    uint8_t addr_fixed;
    uint32_t addr;
    uint32_t len;
    uint8_t data[0];
};


struct sdio_test_evt {
    int status;
    uint8_t fn_num;
    uint8_t cmd_idx;
    uint8_t is_write;
    uint8_t addr_fixed;
    uint32_t addr;
    uint32_t len;
    uint8_t data[0];
};

static void scm_sdio_set_len(struct sdio_func *func, uint32_t len)
{
    int ret;

    sdio_f0_writeb(func, len & 0xFF, 0xF4, &ret);
    sdio_f0_writeb(func, (len >> 8) & 0xFF, 0xF5, &ret);
    sdio_f0_writeb(func, (len >> 16) & 0xFF, 0xF6, &ret);
    sdio_f0_writeb(func, (len >> 24) & 0xFF, 0xF7, &ret);

    (void)ret;
}

static void scm_sdio_get_len(struct sdio_func *func, uint32_t *len)
{
    int ret;

    *len = sdio_f0_readb(func, 0xF0, &ret);
    *len |= sdio_f0_readb(func, 0xF1, &ret) << 8;
    *len |= sdio_f0_readb(func, 0xF2, &ret) << 16;
    *len |= sdio_f0_readb(func, 0xF3, &ret) << 24;

    (void)ret;
}

static void scm_sdio_event_rcv(void *msg, int len)
{
    struct sdio_func *func;
    struct sdio_test_cmd *t_cmd = msg;
    struct sdio_test_evt *t_evt = (struct sdio_test_evt *)rbuf;
    int ret;

    if (t_cmd->fn_num > MAX_SDIO_FN_NUM) {
        dbg("Invalid function number: %d\n", t_cmd->fn_num);
        t_evt->status = -201;
        goto err_out;
    }

    func = func_list[t_cmd->fn_num];

    if (t_cmd->cmd_idx == 0) {
        func = func_list[1];
    }

    if (func == NULL) {
        dbg("No SDIO function: %d\n", t_cmd->fn_num);
        t_evt->status = -202;
        goto err_out;
    }

    if (t_cmd->cmd_idx > CMD_HW_RESET) {
        dbg("Invalid command indext: %d\n", t_cmd->cmd_idx);
        t_evt->status = -203;
        goto err_out;
    }

    dbg("Test command information by page\n");
    dbg("fn num    : %d\n", t_cmd->fn_num);
    dbg("cmd_idx   : %d\n", t_cmd->cmd_idx);
    dbg("operation : %s\n", t_cmd->is_write ? "write" : "read");
    dbg("addr_fixed: %s\n", t_cmd->addr_fixed? "yes" : "no");
    dbg("addr      : 0x%08x\n", t_cmd->addr);
    dbg("len       : %d\n", t_cmd->len);

    sdio_claim_host(func);

    t_evt->fn_num = t_cmd->fn_num;
    t_evt->cmd_idx = t_cmd->cmd_idx;
    t_evt->is_write = t_cmd->is_write;
    t_evt->addr_fixed = t_cmd->addr_fixed;
    t_evt->addr = t_cmd->addr;
    t_evt->len = t_cmd->len;

    if (t_cmd->cmd_idx == CMD_52) {
        if (t_cmd->is_write) {
            if (t_cmd->fn_num == 0) {
                sdio_f0_writeb(func, t_cmd->data[0], t_cmd->addr, &t_evt->status);
            } else {
                sdio_writeb(func, t_cmd->data[0], t_cmd->addr, &t_evt->status);
            }
        } else {
            if (t_cmd->fn_num == 0) {
                t_evt->data[0] = sdio_f0_readb(func, t_cmd->addr, &t_evt->status);
                dbg("%02x\n", t_evt->data[0]);
            } else {
                t_evt->data[0] = sdio_readb(func, t_cmd->addr, &t_evt->status);
                dbg("%02x\n", t_evt->data[0]);
            }
        }
    } else if (t_cmd->cmd_idx == CMD_53) {
        if (t_evt->fn_num == 0) {
            sdio_release_host(func);
            t_evt->status = -204;
            goto err_out;
        }


        scm_sdio_set_len(func, t_cmd->len);

        sdio_f0_writeb(func, 0x02, 0x07, &ret);

        if (t_cmd->is_write) {
            if (t_cmd->addr_fixed) {
                t_evt->status = sdio_writesb(func, t_cmd->addr, t_cmd->data, t_cmd->len);
            } else {
                t_evt->status = sdio_memcpy_toio(func, t_cmd->addr, t_cmd->data, t_cmd->len);
            }
            memcpy(t_evt->data, t_cmd->data, t_cmd->len);
        } else {
            if (t_cmd->addr_fixed) {
                t_evt->status = sdio_readsb(func, t_evt->data, t_cmd->addr, t_cmd->len);
            } else {
                t_evt->status = sdio_memcpy_fromio(func, t_evt->data, t_cmd->addr, t_cmd->len);
            }
        }

        sdio_f0_writeb(func, 0x00, 0x07, &ret);
    } else {
        mmc_hw_reset(func->card->host);
    }

    sdio_release_host(func);

    printk("write return %d\n", t_evt->status);

err_out:
    nelink_send(netlink_sock, 0, 0, rbuf, sizeof(struct sdio_test_evt) + t_evt->len);
}

static void scm_sdio_irq(struct sdio_func *func)
{
    struct sdio_test_evt *t_evt = (struct sdio_test_evt *)rbuf;
    int ret;
    uint32_t len;

    scm_sdio_get_len(func, &len);

    dbg("irq %d\n", func->num);

    sdio_f0_writeb(func, 0x02, 0x07, &ret);

    ret = sdio_memcpy_fromio(func, t_evt->data, 0, len);

    dbg("read len : %d\n", len);

    sdio_f0_writeb(func, 0x00, 0x07, &ret);

    t_evt->fn_num = func->num;
    t_evt->cmd_idx = CMD_53;
    t_evt->is_write = 0;
    t_evt->addr_fixed = 0;
    t_evt->addr = 0;
    t_evt->len = len;

    nelink_send(netlink_sock, 0, 0, rbuf, sizeof(struct sdio_test_evt) + t_evt->len);
}

static void scm_sdio_mmc_reset(struct work_struct *work)
{
    struct sdio_func *func;

    dbg("reset mmc host\n");

    func = func_list[1];
    if (func) {
        mmc_hw_reset(func->card->host);
    }
}

static int scm_sdio_wait_for_dev_ready(struct sdio_func *func)
{
    uint8_t dev_ready;
    int ret;
    unsigned long t;

    t = jiffies;

    while(1) {
        if (time_after(jiffies, t + DEVICE_TIMEOUT_SEC * HZ)) {
            dbg("TIMEOUT\n");
            return -1;
        }

        dev_ready = sdio_f0_readb(func, 0xF0, &ret);
        if (dev_ready) {
            break;
        }

        schedule_timeout(1);
    }

    return 0;
}

static int scm_sdio_wait_for_next_image_ready(struct sdio_func *func)
{
    uint8_t val;
    int ret;
    unsigned long t;

    t = jiffies;

    while(1) {
        if (time_after(jiffies, t + DEVICE_TIMEOUT_SEC * HZ)) {
            dbg("TIMEOUT\n");
            return -1;
        }

        val = sdio_f0_readb(func, 0xF1, &ret);
        if (val == 0) {
            break;
        }

        schedule_timeout(1);
    }

    return 0;
}

static int scm_sdio_download_complete(struct sdio_func *func, uint8_t type)
{
    int ret;

    sdio_f0_writeb(func, type, 0xF1, &ret);

    if (ret) {
        return -1;
    }

    return 0;
}

static int scm_sdio_download_failed(struct sdio_func *func)
{
    int ret;

    sdio_f0_writeb(func, SDIO_BOOT_FAIL, 0xF1, &ret);

    if (ret) {
        return -1;
    }

    return 0;
}

static int scm_sdio_fw_download(struct sdio_func *func, char *image_name)
{
    struct file *filp = NULL;
    loff_t pos = 0;
    int ret = 0;
    int bret;
    int len;

    dbg("download start %s\n", image_name);

    sdio_f0_writeb(func, 0x02, 0x07, &bret);

    filp = filp_open(image_name, O_RDONLY | O_LARGEFILE, 0);
    if (IS_ERR(filp)) {
        dbg("Can not find %s\n", image_name);
        ret = -ENOENT;
        goto restore_fs;
    }

	if (!S_ISREG(file_inode(filp)->i_mode)) {
        dbg("Invalid file type : %s\n", image_name);
        ret = -EIO;
        goto out;
    }

    while ((len = kernel_read(filp, wbuf, DOWNLOAD_SIZE, &pos))) {
        ret = scm_sdio_wait_for_dev_ready(func);
        if (ret < 0) {
            goto out;
        }

        if (len > SDIO_BLOCK_SIZE && (len % SDIO_BLOCK_SIZE)) {
            uint32_t block_len;
            uint32_t remain;

            block_len = len - (len % SDIO_BLOCK_SIZE);
            remain = (len % SDIO_BLOCK_SIZE);

            dbg("len : %d\n", block_len);

            ret = sdio_memcpy_toio(func, 0, wbuf, block_len);
            if (ret < 0) {
                dbg("sdio_memcpy_toio %d(%d)\n", ret, block_len);
                goto out;
            }

            ret = scm_sdio_wait_for_dev_ready(func);
            if (ret < 0) {
                goto out;
            }
            dbg("len : %d\n", remain);

            ret = sdio_memcpy_toio(func, 0, &wbuf[block_len], remain);
            if (ret < 0) {
                dbg("sdio_memcpy_toio %d(%d)\n", ret, remain);
                goto out;
            }

        } else {
            dbg("len : %d\n", len);

            ret = sdio_memcpy_toio(func, 0, wbuf, len);

            if (ret < 0) {
                dbg("sdio_memcpy_toio %d(%d)\n", ret, len);
                goto out;
            }
        }
    }

out:
    filp_close(filp, current->files);

restore_fs:
    if (!ret) {
        dbg("%s SDIO download DONE!\n", image_name);
    } else {
        scm_sdio_download_failed(func);
    }

    sdio_f0_writeb(func, 0x00, 0x07, &bret);

    return ret;
}

static int scm_sdio_probe(struct sdio_func *func, const struct sdio_device_id *id)
{
    dbg("+%s\n", __func__);

    dbg("func num %d\n", func->num);

    sdio_claim_host(func);

    sdio_enable_func(func);
    sdio_claim_irq(func, scm_sdio_irq);
    sdio_set_block_size(func, 512);

    func->card->quirks |= MMC_QUIRK_LENIENT_FN0;

    func_list[func->num] = func;

    if (func->num == 7 && sdio_boot) {
        int ret;
        int i;

        sdio_boot = 0;

        for (i = 0; i < 4; i++) {
            ret = scm_sdio_fw_download(func, split_image_name[i]);
            if (ret < 0) {
                goto out;
            }

            if (i == 3) {
                ret = scm_sdio_download_complete(func, SDIO_BOOT_COMPLETE);
                if (ret < 0) {
                    goto out;
                }

                schedule_delayed_work(&mmc_reset_work, msecs_to_jiffies(500));

            } else {
                scm_sdio_download_complete(func, SDIO_DATA_COMPLETE);

                ret =  scm_sdio_wait_for_next_image_ready(func);
                if (ret < 0) {
                    goto out;
                }
            }
        }
    }


    if (func->num == 1) {
        uint8_t val;
        int ret;

        /* change 4bit to 1bit */

        sdio_f0_writeb(func, 0, 0x07, &ret);
        val = sdio_f0_readb(func, 0x07, &ret);
        dbg("SDIO_CCCR_IF  : 0x%02x\n", val);

        (void)ret;
    }

out:
    sdio_release_host(func);

    dbg("-%s\n", __func__);

#define TEST_LEN 600
    if (func->num == 7) {
        int i;
        struct sdio_test_cmd *msg;
        msg = kmalloc(sizeof(struct sdio_test_cmd) + TEST_LEN, GFP_KERNEL);

        msg->fn_num = 1;
        msg->cmd_idx = CMD_53;
        msg->is_write = 1;
        msg->addr_fixed = 1;
        msg->addr = 0;
        msg->len = TEST_LEN;
        for (i = 0; i < TEST_LEN; i++) {
            msg->data[i] = i;
        }

        for (i = 0; i < 4; i++) {
            scm_sdio_event_rcv(msg, 0);
            mdelay(2000);
        }
        kfree(msg);
    }


    return 0;
}

static void scm_sdio_remove(struct sdio_func *func)
{
    dbg("+%s\n", __func__);

    sdio_claim_host(func);

    sdio_release_irq(func);
    sdio_disable_func(func);

    sdio_release_host(func);

    dbg("-%s\n", __func__);
}

static struct sdio_device_id scm_sdio_ids[] = {
    { SDIO_DEVICE(SCM_VENDOR_ID, SCM_DEVICE_ID) },
    {0},
};

static struct sdio_driver scm_sdio_driver = {
    .probe = scm_sdio_probe,
    .remove = scm_sdio_remove,
    .name = "SCM SDIO Driver",
    .id_table = scm_sdio_ids,
};

static int __init scm_sdio_init(void)
{
    int ret;
    int i;

    dbg("+%s\n", __func__);

    wbuf = kmalloc(MAX_SDIO_DATA_LEN, GFP_KERNEL);
    if (!wbuf) {
        dbg("write buf alloc fail\n");
    }
    rbuf = kmalloc(MAX_SDIO_DATA_LEN, GFP_KERNEL);
    if (!rbuf) {
        dbg("read buf alloc fail\n");
    }

    if (wbuf) {
        for (i = 0; i < MAX_SDIO_DATA_LEN; i++) {
            wbuf[i] = i;
        }
    }

    dbg("wbuf        : %p\n", wbuf);
    dbg("rbuf        : %p\n", rbuf);
    dbg("sdio boot   : %s\n", sdio_boot ? "yes" : "no");

    INIT_DELAYED_WORK(&mmc_reset_work, scm_sdio_mmc_reset);

    netlink_sock = netlink_init(NETLINK_SDIO, scm_sdio_event_rcv);
    if (!netlink_sock) {
        dbg("netlink init failed\n");
    } else {
        dbg("netlink initailized\n");
    }

    ret = sdio_register_driver(&scm_sdio_driver);
    if (ret) {
        dbg("sdio_register_driver failed %d\n", ret);
    }

    dbg("-%s\n", __func__);

    return ret;
}

static void __exit scm_sdio_exit(void)
{
    dbg("+%s\n", __func__);

    if (netlink_sock) {
        netlink_exit(netlink_sock);
    }

    sdio_unregister_driver(&scm_sdio_driver);

    if (wbuf) {
        kfree(wbuf);
    }

    if (rbuf) {
        kfree(rbuf);
    }

    dbg("-%s\n", __func__);
}

module_init(scm_sdio_init);
module_exit(scm_sdio_exit);

MODULE_DESCRIPTION("SCM SDIO Driver");
MODULE_LICENSE("GPL");

```