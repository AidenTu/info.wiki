# SDK compile
- source ./build/env.sh
- cp configs/xm72020330/xm72020330_linux-4.9_tiny_cfg.mk ./cfg.mk
- make menuconfig
- make build -j

# Goke SDIO wired
<image src="https://github.com/AidenTu/info/assets/126737324/68f18998-0fb6-4d40-a191-7039de73d1c9" width=600>

# Open debug on sdio host & target
Host
```
echo 8 > /proc/sys/kernel/printk
insmod sncmfmac.ko debug=0x001fffdf
```

Target
```
SDIO_TRX_DUMP=y

__ilm__ int sdio_vendor_pre_in(uint8_t itf, uint8_t bufidx, void *pinfo)
{
	int err;
	uint16_t data_len = 0;
	u8 dat_offset = 0;
	u8 chan = SDPCM_CONTROL_CHANNEL;
	struct sdio_netif_context *ctx = &sdio_netif_ctx;
	struct device *dev = ctx->dev;
	sdio_fifo_buffer_info_t *pfinfo = (sdio_fifo_buffer_info_t *)pinfo;

	sdio_dump_data(pfinfo->ptr_lin, pfinfo->len_lin);
```