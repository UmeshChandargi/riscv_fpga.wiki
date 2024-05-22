## Introduction
After checking the default UART setup on the Zedboard FPGA implementing nerv32 softcore processor using the [`Zedboard-test-setup`](https://github.com/UmeshChandargi/riscv_fpga/tree/main/ZedBoard-test-setup), we try to implement ZephyrOS.

## Building Hello world program on Zephyr OS
1. First thing is to setup ZephyrOS requirements on the host linux system by following the setup page https://docs.zephyrproject.org/latest/develop/getting_started/index.html#clone-zephyr

2. Instead of building Blinky Sample, We will build the Hello world program. 
Clone the [`Zephyr Repo`](https://github.com/zephyrproject-rtos/zephyr/tree/main)

3. Source the zephyr environment and build the hello world project on neorv32
On the root of the ZephyrProject folder, type 
```csh
cd .venv/bin
source activate.csh
west build -b neorv32 samples/hello_world -- -DCMAKE_PROGRAM_PATH=/path/neorv32-setups/neorv32/sw/image_gen/
```

4. Send the zephyr_exe.bin file in the uart terminal and observe the output
```
[17:53:00:147] << NEORV32 Bootloader >>␍␊
[17:53:00:157] ␍␊
[17:53:00:157] BLDV: Mar 15 2024␍␊
[17:53:00:165] HWV:  0x01090901␍␊
[17:53:00:175] CLK:  0x05f5e100␍␊
[17:53:00:188] MISA: 0x40801104␍␊
[17:53:00:197] XISA: 0x00000083␍␊
[17:53:00:206] SOC:  0x0003800d␍␊
[17:53:00:219] IMEM: 0x00010000␍␊
[17:53:00:227] DMEM: 0x00008000␍␊
[17:53:00:237] ␍␊
[17:53:00:237] Autoboot in 8s. Press any key to abort.␍␊
[17:53:01:871] Aborted.␍␊
[17:53:01:881] ␍␊
[17:53:01:881] Available CMDs:␍␊
[17:53:01:888]  h: Help␍␊
[17:53:01:896]  r: Restart␍␊
[17:53:01:904]  u: Upload␍␊
[17:53:01:912]  s: Store to flash␍␊
[17:53:01:925]  l: Load from flash␍␊
[17:53:01:934]  x: Boot from flash (XIP)␍␊
[17:53:01:950]  e: Execute␍␊
[17:53:01:958] CMD:> s␍␊
[17:53:01:960] No executable available.␍␊
[17:53:01:977] CMD:> u␍␊
[17:53:04:182] Awaiting neorv32_exe.bin... OK␍␊
[17:53:16:626] CMD:> e␍␊
[17:53:18:972] Booting from 0x00000000...␍␊
[17:53:18:977] ␍␊
[17:53:18:982] *** Booting Zephyr OS build v3.6.0-4111-g4c4ff203837b ***␍␊
[17:53:19:015] Hello World! neorv32@1.8.6/neorv32␍␊
[18:10:26:273] <break>
```

5. If the hello world message is not seen after booting, then consider reading this issue https://github.com/stnolting/neorv32/issues/750 and applying patches from these [`commits`](https://github.com/zephyrproject-rtos/zephyr/pull/65627/commits) 

## Additional References 
https://docs.zephyrproject.org/latest/boards/others/neorv32/doc/index.html
 