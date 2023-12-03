## Environment:
- Ubuntu 22.04
- buildroot 2023.8 (d8ce1deff96c48a5d5dacf0ab82d9bce92c8cc6c)

## SD Card build + Uboot:

### Build
```
make stm32f769_disco_sd_defconfig
make
```
### Deploy
Flash uboot, where `output` is the default artifacts folder

```
./board/stmicroelectronics/stm32f769-disco/flash_sd.sh output
```

Write to SD, where `sdc` is the sdcard drive
```
sudo dd if=output/images/sdcard.img of=/dev/sdc
```
## Debug

OpenOCD
```
cd output/build/host-openocd-0.12.0/tcl
../src/openocd -f board/stm32f7discovery.cfg -c "init" -c "reset init"
```
Gdb
```
gdb-multiarch vmlinux
```
Inside gdb
```
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) break <....>
(gdb) c
```

this is where u-boot is flashed

`flash write_image erase ${OUTPUT_DIR}/images/u-boot.bin 0x08000000`

`0x08000000` is the start of Flash on AXIM interface

Memory defined in dts (16MB SRAM)
```
        memory@c0000000 {
                device_type = "memory";
                reg = <0xC0000000 0x1000000>;
        };
```