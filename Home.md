How to Build Linux Kernel Sam9x60 
>  2023/09/26
>1. Step 1\
> mkdir test\
> sudo apt update\ 
>2. Step 2\
> sudo apt install build-essential ccache ecj fastjar file g++ gawk \
gettext git java-propose-classpath libelf-dev libncurses5-dev \
libncursesw5-dev libssl-dev python python2.7-dev python3 unzip wget \
python3-distutils python3-setuptools python3-dev rsync subversion \
swig time xsltproc zlib1g-dev 
> 
>3. Step 3\
> sudo apt-get install bison flex\
>4. Step 4\
> $ git clone https://github.com/linux4microchip/linux.git -b linux4microchip+sam9x60-curiosity-2022.07\
> $ cd linux\
> Modify arch/arm/boot/dts/at91-sam9x60_curiosity.dts

>
>vmshare\
>git clone https://github.com/linux4sam/buildroot-at91 -b 2022.02-at91\
>git clone https://github.com/linux4sam/buildrootexternal-microchip.git -b 2022.02-at91\
>
>cd buildroot-at91\
>BR2_EXTERNAL=../buildroot-external-microchip make sam9x60_curiosity_graphics_defconfig\
>make\
>建立 lunux and window 電腦通用\
> vmshare \
>sudo apt update\
>sudo apt install open-vm-tools open-vm-tools-desktop\
>sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty\
>目前每次使用vmplayer 都要下一次sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty 就會看到檔案 \ 
>建立 lunux and window 電腦通用\


>關鍵問題是, 這片是 4.3吋 , 預設BSP沒這設定, 所以要在 buildroot 下的dt-overlay 加入 附件專門給這塊4.3吋的設定\


>路徑: \buildroot-at91\output\build\dt-overlay-mchp-linux4microchip-2023.04\sam9x60_curiosity\

>然後執行一次 sudo make dt-overlay-mchp-rebuild , 之後再包image \

 

>燒完SD 之後, 開機進u-boot \

>開機後 UBOOT下 輸入\
>4吋\
>setenv bootcmd_boot 'fatload mmc 0:1 ${loadaddr} ${board_name}.itb; bootm ${loadaddr}#kernel_dtb#pda4#wilc${at91_overlays_config};'\
>5吋\
>setenv bootcmd_boot 'fatload mmc 0:1 ${loadaddr} ${board_name}.itb; bootm ${loadaddr}#kernel_dtb#pda5#wilc${at91_overlays_config};'\

>saveenv\

>boot\
>EGT Eclipse\
>echo $PKG_CONFIG_PATH\
>export PKG_CONFIG_PATH=~/sam9x/buildroot-at91/output/host/arm-buildroot-linux-gnueabi/sysroot/usr/lib/pkgconfig/\
>~/sam9x/buildroot-at91/output/host/arm-buildroot-linux-gnueabi/sysroot/usr/lib/pkgconfig libegt --cflags --libs\


