# LowPower CLI from v1.2.1
```shell
wifi reg_evt_cb
wifi sta_start
wifi sta_cfg ce-ayla 0 0 00:00:00:00:00:00 0 0
wifi sta_connect
wifi dhcp_start
watcher set ignore_bcmc 1 
watcher set bcnloss 0
watcher set ignore_uc 1
watcher log 1
watcher on 1
dhclient -k wlan0
wifi sta_set_ps 1
pm reg_cb
pm enable
```

------

# EVB3.1 跳帽
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/c68cd5c6-0f23-4bf8-8197-40f3f9ead660">

# EVB3.0 low power test
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/c2438812-8df4-450a-aa16-60e5bbfe1b97">

```
pmtc sm 5
#pmtc sd 100
pmtc wsd 5
pmtc wsd 4
pmtc wsd 3
pmtc wsd 2
pmtc wsd 1 
#pmtc wsd 0
pmtc show
write 0xf0700010 0x00000080
write 0xf0700020 0x88888888
write 0xf0700024 0x80000008
write 0xf0700028 0x80088888
write 0xf0700004 0x00006E00
write 0xf0e004d8 0x58
pm start
pmt 1 1
```

There're 2 wake up:  RX beacon wake up , and full wake up
* RX beacon wake up : in this case, it's not belongs to hibernation mode limit, due to it won't do any flash I/O, just keep in AON ram for RX beacon
* Fully wake up: in this case, (as the last wake up shown in your previous diagram), XH get a beacon where there's packet for XH, so XH needs to perform fully wake up, to receive packets, in this case it may send a packet leading to ~300mA, to AP (option), or just keep in ~40mA level to receive packet. This fully wake up times , in hibernation mode, cannot exceed 10 times per day,  after that, will switch to deep sleep only after exceeding this limit 

the calculated idle time = save+restore should enough to enter the specific pm states.


========>  
Q: From the logs, it seems that it always first goes into deep sleep, and then, after becoming active, it enters hibernation.

A: I am not so sure, but probably wifi API related thread or timer need some time to finish.

When wifi gets connected, PM start entering one of the low power mode, but there is a thread or timing still running, so the next wake time at this point is closer than the hibernation requirement.

If you use the normal CLI, and connect wifi first, and then run pm CLI, it always goes into the hibernation.


# Hibernation Floor Current
## How to Wire an Ammeter
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/941a02d7-eac4-4c10-a543-ab34a3b5a826">

## How to Wire for Measuring Current on an EVB
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/96f2b877-ad67-460f-86c0-2a84c71f4bd0">
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/869840c7-26d3-4991-bd8f-67a21e9b68ec">


## Waking Up by Pulling GPIO6 High After Entering Sleep Mode
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/0ca80f27-eddb-4d2b-9600-04efce22cdcc">

## CMD
```shell
pmtc sm 5
pmtc wsd 5
pmtc wsd 4
pmtc wsd 3
pmtc wsd 2
pmtc wsd 1 
pmtc show
write 0xf0700020 0x88888800
write 0xf0700024 0x80000008
write 0xf0700028 0x88888888
write 0xf0700004 0x00006E00
write 0xf0700008 0x000000C0
write 0xf0e004d8 0x58
pmt 1 1
```

## DTIM10
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/7fc78213-f6a3-4907-a4b9-607bc6f59394">

## DTIM 10 log
```shell
WISE 2018.02+ (Aug 25 2023 - 14:37:36 +0800)
$
$
$
lowpower_dtim10 1
I (5591) DEMO_DTIM10:
DTIM10 mode: ON!
I (5592) DEMO_DTIM10: mode_onoff: ON
duration: 1000
I (5593) DEMO_DTIM10: Sta Hello world!
I (5685) DEMO_DTIM10: Starting wifi sta connect!
$ I (12322) SCM_API: AP SSID: demotest
I (12323) SCM_API: AP BSSID: 54:f2:94:18:bf:b8
I (12323) SCM_API: AP CH: 11
I (12324) SCM_API: AP RSSI: -60
I (12325) SCM_API: Status: CONNECTED
HIBERNATION

>>> Watcher <<<
DTIM Parser(1) run AID(0x0000c00a), chan(2452)
No UC/BC time wait::recv (3ms::14ms)
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No UC/BC time wait::recv (3ms::1ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(6ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(7ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(8ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(11ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(12ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(13ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(16ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(17ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(18ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(22ms)
[PM WiFi] Full booting by consecutive bcn loss
ACTIVE
HIBERNATION

>>> Watcher <<<
DTIM Parser(1) run AID(0x0000c00a), chan(2452)
No UC/BC time wait::recv (3ms::12ms)
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No UC/BC time wait::recv (3ms::1ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(6ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(7ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(8ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(11ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(12ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(13ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(16ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(17ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(18ms)

>>> Watcher <<<
DTIM Parser(0) run AID(0x0000c00a), chan(2452)
No BCN for(22ms)
[PM WiFi] Full booting by consecutive bcn loss
ACTIVE
I (44141) DEMO_DTIM10: WIFI DISCONNECT
```


## Hibernation Floor current
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/a1397fe5-da5c-4111-9b3b-2a91958666b1">


## Work Flow
```
void _vPortSuppressTicksAndSleep( TickType_t xExpectedIdleTime )
pm_pre_sleep_processing(tick);
pm_lowpower_mode_start()

pm_rram.h
wise.lds
```

# Low power demo kit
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

# DTIM golden sample
1.good die(底电筛选40uA,软体再降压，达到35uA。)  
2.0.8mil bonding线(bonding线细，电阻高。0.8 bond线，电阻下降，dcdc变高。 这样dcdc  能到78%)  
3.BAT54的肖特基二极管  

 deep sleep    
 	只留下memory的供电源    digit ldo   memory ldo   3个电流源
 	东西(register value恢复)都存在memory--》backup restore，
 	10ms就醒来

 hibernation   
 	电源全关，只留下aon。      memory只留下32k
 	backup restore，东西存在flash。
 	第一次会耗时。中间都在等beacon，软件没有做什么。只是rf/mac/phy收beacon
 	单纯醒来。没有fully awake

