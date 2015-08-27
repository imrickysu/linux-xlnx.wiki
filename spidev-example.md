### spidev usage example
Branch name: [spidev_example](https://github.com/imrickysu/linux-xlnx/tree/spidev_example)
Based on: XLNX_3.8 of official branch

## Modified files
- device tree: `arch/arm/boot/dts/zynq-zc706.dts` [link](https://github.com/imrickysu/linux-xlnx/blob/spidev_example/arch/arm/boot/dts/zynq-zc706.dts)
- defconfig: `arch/arm/configs/xilinx_zynq_spi_defconfig` [link](https://github.com/imrickysu/linux-xlnx/blob/spidev_example/arch/arm/configs/xilinx_zynq_spi_defconfig)
- spidev_test.c: `Documentation/spi/spidev_test.c` [link](https://github.com/imrickysu/linux-xlnx/blob/spidev_example/Documentation/spi/spidev_test.c)

## Reproduce Steps

On host machine

1. prepare kernel image
    1. `git checkout spidev_example`
    1. [setup compile environment](http://www.wiki.xilinx.com/Install+Xilinx+Tools#x-Task%20Description-    Setting%20Up%20the%20Tools) for `CROSS_COMPILE=arm-xilinx-linux-gnueabi-`, `ARCH=arm`, load Xilinx tools into `PATH`
    1. load the defconfig file which includes spidev `make xilinx_zynq_spi_defconfig`
    1. [compile kernel](http://www.wiki.xilinx.com/Build+Kernel#Zynq) `make ARCH=arm UIMAGE_LOADADDR=0x8000 uImage`
1. prepare test application
    1. compile spidev_test.c `${CROSS_COMPILE}gcc spidev_test.c –o spidev_test`
1. prepare bit file to demo SPI input = invert of output
    1. enable spi0 of ZYNQ
    1. connect SPI0_SCLK_I to 0
    1. connect SPI0_SS_I to 1
    1. connect SPI0_MOSI_I and SPI0_MISO_O to IP util_vector_logic's output and input, whose logic is "NOT"
1. prepare fsbl
    1. export hardware in Vivado
    1. create new appliation with FSBL template in SDK
1. prepare u-boot
    1. fetch u-boot-xlnx source code
    1. `git checkout xilinx-v14.6.01`
    1. `make zynq_zc70x_config`
    1. `make`
1. combine fsbl, bit file, u-boot to BOOT.BIN
1. copy files to SD card and boot from SD
    - BOOT.BIN
    - uImage (from arch/arm/boot/uImage)
    - devicetree.dtb (from arch/arm/boot/dts/zynq-zc706.dtb)
    - uramdisk.image.gz (extract from [14.5-release.tar.xz](http://www.wiki.xilinx.com/file/view/14.5-release.tar.xz/431555724/14.5-release.tar.xz) from this [page](http://www.wiki.xilinx.com/Zynq+14.5+-+2013.1+Release))
    - spidev_test (from Documentation/spi/spidev_test)


On target device

1. Check SPI driver has been loaded
    ```
    xspips e0006000.spi: master is unqueued, this is deprecated
    xspips e0006000.spi: at 0xE0006000 mapped to 0xF0064000, irq=58
    ```

2. mount sd to /mnt `mount /dev/mmcblk0p1 /mnt`
3. run test application `/mnt/spidev_test`