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

## Getting Zephyr shell on UART

1. Use this command to build the shell module
````csh
~/zephyrproject/zephyr> west build -b neorv32 samples/subsys/shell/shell_module --build-dir build2 --pristine -- -DCMAKE_PROGRAM_PATH=/home.filer/chandargi/GIT_repo/neorv32-setups/neorv32/sw/image_gen/
````
  If you get the below error:
````csh

/home/chandargi/zephyr-sdk-0.16.5-1/riscv64-zephyr-elf/bin/../lib/gcc/riscv64-zephyr-elf/12.2.0/../../../../riscv64-zephyr-elf/bin/ld.bfd: zephyr/zephyr_pre0.elf section `rodata' will not fit in region `ROM'
/home/chandargi/zephyr-sdk-0.16.5-1/riscv64-zephyr-elf/bin/../lib/gcc/riscv64-zephyr-elf/12.2.0/../../../../riscv64-zephyr-elf/bin/ld.bfd: region `ROM' overflowed by 596 bytes
collect2: error: ld returned 1 exit status
ninja: build stopped: subcommand failed.
FATAL ERROR: command exited with status 1: /home/chandargi/.local/bin/cmake --build /home/chandargi/zephyrproject/zephyr/build2
````
  then we need to enable ```CONFIG_SHELL_MINIMAL=y```.

  we can add this line in the prj.conf
```csh 
~/zephyrproject/zephyr/samples/subsys/shell/shell_module> nano prj.conf
```

2. After the build is completed, if there is no output in the UART terminal, then refer to this - https://github.com/stnolting/neorv32/discussions/172

  include the changes from this commit - https://github.com/zephyrproject-rtos/zephyr/pull/71294/commits/04e059eb8c6fd494c0f955e4e229445839062b0e

### Testing the Zephyr shell

![Screenshot from 2024-05-24 12-45-28](https://github.com/UmeshChandargi/riscv_fpga/assets/136109148/d1ca0382-77f2-4a7d-86f7-21d9f019499d)

1. Testing kernel commands

```csh
~/zephyrproject/zephyr> grep -r 'SHELL_CMD' .
```

````csh
./subsys/shell/modules/kernel_service.c:		return SHELL_CMD_HELP_PRINTED;
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(cold, NULL, "Cold reboot.", cmd_kernel_reboot_cold),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(warm, NULL, "Warm reboot.", cmd_kernel_reboot_warm),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(cycles, NULL, "Kernel cycles.", cmd_kernel_cycles),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(reboot, &sub_kernel_reboot, "Reboot.", NULL),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(stacks, NULL, "List threads stack usage.", cmd_kernel_stacks),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(threads, NULL, "List kernel threads.", cmd_kernel_threads),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(heap, NULL, "System heap usage statistics.", cmd_kernel_heap),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD_ARG(uptime, NULL, "Kernel uptime. Can be called with the -p or --pretty options",
./subsys/shell/modules/kernel_service.c:	SHELL_CMD(version, NULL, "Kernel version.", cmd_kernel_version),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD_ARG(sleep, NULL, "ms", cmd_kernel_sleep, 2, 0),
./subsys/shell/modules/kernel_service.c:	SHELL_CMD_ARG(log-level, NULL, "<module name> <severity (0-4)>",
./subsys/shell/modules/kernel_service.c:SHELL_CMD_REGISTER(kernel, &sub_kernel, "Kernel commands", NULL);
````
![Screenshot from 2024-05-24 13-19-28](https://github.com/UmeshChandargi/riscv_fpga/assets/136109148/69e13007-3199-4919-96ea-ecf9ad36299f)

2. Testing memory read/write

Add this ```CONFIG_DEVMEM_SHELL=y``` in `prj.conf`

![Screenshot from 2024-05-24 15-19-01](https://github.com/UmeshChandargi/riscv_fpga/assets/136109148/f66601e8-1137-4a46-830d-da2313eb8591)



## Additional References 
https://docs.zephyrproject.org/latest/boards/others/neorv32/doc/index.html
 