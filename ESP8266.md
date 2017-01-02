# ESP8266
This page describes the physical memory layout, IO-Register and Exception Vectors of the ESP8266.<br>


## ROM Layout (without OTA upgrades)
| Address 	| Size 	| Name 	| Description 	|
|---------	|------	|---------------------------	|---------------------------------------------------	|
| 00000h 	| 248k 	| app.v6.flash.bin 	| User application 	|
| 3E000h 	| 8k 	| master_device_key.bin 	| OTA device key. Unconfirmed: Not used without OTA 	|
| 40000h 	| 240k 	| app.v6.irom0text.bin 	| SDK libraries 	|
| 7C000h 	| 8k 	| esp_init_data_default.bin 	| Default configuration 	|
| 7E000h 	| 8k 	| blank.bin 	| Filled with FFh. May be WiFi configuration 	|

## ROM Layout (with OTA upgrades)
| Address 	| Size 	| Name                  	| Description                                 	|
|---------	|------	|-----------------------	|---------------------------------------------	|
| 00000h  	| 4k   	| boot.bin              	| Bootloader                                  	|
| 01000h  	| 64k  	| app.v6.flash1.bin     	| User application, slot 1                    	|
| 11000h  	| 180k 	| app.v6.irom0text1.bin 	| SDK libraries, slot 1                       	|
| 3E000h  	| 8k   	| master_device_key.bin 	| OTA device key                              	|
| 40000h  	| 4k   	|                       	| Unused                                      	|
| 41000h  	| 64k  	| app.v6.flash1.bin     	| User application, slot 2                    	|
| 51000h  	| 180k 	| app.v6.irom0text1.bin 	| SDK libraries, slot 2                       	|
| 7E000h  	| 8k   	| blank.bin             	| Filled with FFh. May be WiFi configuration. 	|
<br>

## Exception Vectors
Address         |Name
----------------|-------------------
40000010h       |NMIException
40000030h       |KernelException
40000050h       |UserException
40000070h       |DoubleException
40000080h       |Reset
<br>

## dport0 (3FF00000h&ndash;)
|  Address  | Bits | Description
|-----------|-----:|-------------
| 3FF00014h |    0 | When clear CPU runs at 80MHz. When set CPU runs at 160 MHz. Note that you need to call `os_update_cpu_frequency(int freq_in_mhz)` when changing the bit. Probably to calibrate timers. The UART divisor is not updated automatically, so you also have to call `uart_div_modify(uart_no, clock_freq_in_hz / baud_rate_in_baud)`.
| 3FF00024h |    3 | When clear IRAM is mapped at 40108000h..4010BFFFh. When set that region reads as 0.
|           |    4 | When clear IRAM is mapped at 4010C000h..4010FFFFh. When set that region reads as 0.

## iomux Pin Registers (60000804h&ndash;60000843h)
```
31    24       16        8        0
-------- -ffff--- -------- ud--UDEe
          `- Function      ||  |||`- Output Enable
                           ||  ||`- Output Enable during sleep
                           ||  |`- Pull-down during sleep
                           ||  `- Pull-up during sleep
                           |`- Pull-down
                           `- Pull-up
```

## References
- [Forum post Memory Layout, p274](http://www.esp8266.com/viewtopic.php?f=5&t=9&start=30#p274)
- [Forum post Firmware Dump, p263](http://www.esp8266.com/viewtopic.php?f=6&t=39&start=10#p263)
- [Forum post Memory Layout, p889](http://www.esp8266.com/viewtopic.php?f=5&t=9&start=50#p889)
- [Forum post Cloud update documentation, p2486](http://www.esp8266.com/viewtopic.php?f=5&t=454#p2486)
- lx106-rc-2010.1/xtensa-elf/lib/xt2000-rt/memmap.xmm
- esp_iot_sdk_v0.9.3/examples/IoT_Demo/ssl/app/espconn_ssl.c
- [ESP SDK linker scripts](https://github.com/metalheart/esp8266/tree/master/ld)

----------
_(Some tables and texts are from the wiki of Max Filippov)_