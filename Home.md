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
> Modify arch/arm/boot/dts/at91-sam9x60_curiosity.dts\
> $ ARCH=arm make at91_dt_defconfig\
> $ ARCH=arm make

