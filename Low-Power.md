# Hibernation Floor Current
## How to Wire an Ammeter
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/941a02d7-eac4-4c10-a543-ab34a3b5a826">

## How to Wire for Measuring Current on an EVB
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/96f2b877-ad67-460f-86c0-2a84c71f4bd0">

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


## Pic
<image width=600 src="https://github.com/AidenTu/info/assets/126737324/a1397fe5-da5c-4111-9b3b-2a91958666b1">


## Work Flow
```
void _vPortSuppressTicksAndSleep( TickType_t xExpectedIdleTime )
pm_pre_sleep_processing(tick);
pm_lowpower_mode_start()

pm_rram.h
wise.lds
```


