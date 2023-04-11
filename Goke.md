# SDK compile
- source ./build/env.sh
- cp configs/xm72020330/xm72020330_linux-4.9_tiny_cfg.mk ./cfg.mk
- make menuconfig
- make build -j