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
> vmshare \
>sudo apt update\
>sudo apt install open-vm-tools open-vm-tools-desktop\
>sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty\
>\



