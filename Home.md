Welcome to the tina wiki!
# 0.Ubuntu 12.04 64bit enviroment
You need to have installed gcc, binutils, bzip2, flex, python, perl, make,ia32-libs,
find, grep, diff, unzip, gawk, getopt, subversion, libz-dev and libc headers.
# SDK Download and Update
## 1.1.Download SDK
```
$ git clone https://github.com/pd2-linux/tina.git -b tina-v1-dev
$ mkdir -p tina/lichee
$ cd tina/lichee
$ git clone https://github.com/pd2-linux/linux-3.4.git
$ cd tina/lichee/linux-3.4
for r16
$ git checkout r16-tina-v1.y
for r8
$ git checkout r8-v1.y
for r58
$ git checkout r58-v1.y
$ cd tina/lichee/
$ git clone https://github.com/pd2-linux/brandy.git
$ cd tina/lichee/brandy
for r16
$ git checkout r16-tina-v1.y
```
## 2.1 Update SDK
If github-repo code update,you need sync code.
```
$ cd tina
$ git pull
$ cd lichee/linux-3.4
$ git pull
$ cd ../../
$ make target/linux/clean V=s #clean linux kernel
```
# 2.Compile SDK
## R8 and R16
```
$ cd tina
$ ./build.sh config
//for r16
  sun8iw5p1 -> tina -> ？ -> linux-3.4
//for r8
  sun5i->tina->？->linux-3.4
$ ./build.sh debug
```
## R58
```
$ cd tina
$ ./scripts/feeds install -a
$ cp config/r58_config-3.4 target/linux/sunxi/config-3.4
$ cp config/r58_defconfig .config
$ make V=s
```
## Compile bootloader
```
$ cd tina/lichee/brandy
$ ./build.sh
```
# 3.Flash firmware
r16 firmware put on tina/bin/sunxi/sun8iw5p1_tina_*_.img
r16 firmware put on tina/bin/sunxi/sun5i_tina_*_.img
## 3.1.Linux
```
you can use LiveSuit to Flash firmware
tool path:tools/aw_tools/LiveSuitV306_For_Linux32.zip,its for 32bit Linux OS
tool path:tools/aw_tools/LiveSuitV306_For_Linux64.zip,its for 64bit Linux OS
```
## 3.2.Windows
```
youcan use PhoneSuit to Flash firmware
tool path:tools/aw_tools/PhoenixSuit_CN.msi
```
# 4.Tina SDK Custome
```
you can use `make menuconfig to custome software packages
you can use `make kernel_menuconfig` to custome linux kernel
more infomantion refer to OpenWrt wiki
```
# 5.some spec configure
```
5.1.bootloader env config:package/boot/uboot-sunxi/env.cfg
5.2.board config:package/boot/uboot-sunxi/bootloader/sun8iw5p1/configs/evb/sys_config.fex
5.3.systom partitions config:package/boot/uboot-sunxi/bootloader/sun8iw5p1/config/evb/sys_partition.fex
```