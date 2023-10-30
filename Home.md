**How to Build Linux Kernel Sam9x60 **

<span style=#0969DA>这是一个红色文本。</span>

**1. Step 1**

> mkdir test\
> sudo apt update\ 

**2. Step 2 下載相關complier工具**

> sudo apt install build-essential ccache ecj fastjar file g++ gawk \
gettext git java-propose-classpath libelf-dev libncurses5-dev \
libncursesw5-dev libssl-dev python python2.7-dev python3 unzip wget \
python3-distutils python3-setuptools python3-dev rsync subversion \
swig time xsltproc zlib1g-dev 
> 
**3. Step 3下載bison 工具**

> sudo apt-get install bison flex

**4. Step 4 下載檔案 Buildroot and Microcihp Device Tree**

$ git clone https://github.com/linux4sam/buildroot-at91.git

$ git clone https://github.com/linux4sam/buildroot-external-microchip.git 

**5. Step 5 檢查版本**

>cd buildroot-at91\
>sudo git checkout linux4microchip-2023.04 -b buildroot-linux4microchip-2023.04\
>sudo git checkout linux4sam-2022.10 -b buildroot-at91-linux4sam-2022.10

**6. Step 6 檢查版本** 

>cd buildroot-external-microchip\
>sudo git checkout linux4microchip-2023.04 -b buildroot-external-microchip-linux4microchip-2023.04\
>sudo git checkout linux4microchip-2022.10 -b buildroot-external-microchip-linux4microchip-2022.10

**7. Step 7 buildroot 下編譯** 

>$ cd buildroot-at91

**8. Step8 選擇板子 主要載入Device Tree**

>or\
>$ sudo BR2_EXTERNAL=../buildroot-external-microchip make sam9x60ek_graphics_defconfig\
>or\
>$ sudo BR2_EXTERNAL=../buildroot-external-microchip make sam9x60_curiosity_graphics_defconfig

**9. Step9 開始編譯 時間3-4小時 因為邊下載邊編譯**

>$ sudo make -j16

**建立 lunux and window 電腦通用**
> vmshare \
>sudo apt update\
>sudo apt install open-vm-tools open-vm-tools-desktop\
>sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty\
>目前每次使用vmplayer 都要下一次sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty 就會看到檔案 \ 


**一開始U-BOOT 沒有設定環境 面板不會亮，需要手動加入指令**
>開機後  馬上按ESE進入 U-Boot CMD mode\
>4吋\
> setenv bootcmd_boot 'fatload mmc 0:1  0x21000000 ${board_name}.itb; bootm 0x21000000#kernel_dtb#pda4#wilc${at91_overlays_config};'\
> saveenv\
> boot \

**EGT Eclipse**
>echo $PKG_CONFIG_PATH\
>export PKG_CONFIG_PATH=~/sam9x/buildroot-at91/output/host/arm-buildroot-linux-gnueabi/sysroot/usr/lib/pkgconfig/\
>~/sam9x/buildroot-at91/output/host/arm-buildroot-linux-gnueabi/sysroot/usr/lib/pkgconfig libegt --cflags --libs\
>使用EGT 2023版本可以\
>\

**EGT Eclipse 範例碼驗證是否可以編譯**

>#include <egt/ui>
>int main(int argc, char** argv)\
>{\
>   egt::Application app(argc, argv);\
>    egt::TopWindow window;\
>    egt::Button button(window, "Press MeLouis Test 123");\
>    center(button);\
>    window.show();\
>    return app.run();\
>}\

**EGT Eclipse 注意設定**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/c257187d-e7bd-4dc2-a01e-92c9cc755188)
![image](https://github.com/LouisTsa/sam9x60/assets/30428133/a217304b-f7bf-4d54-95c4-225fc80446cd)
![image](https://github.com/LouisTsa/sam9x60/assets/30428133/dc9ce4b2-8995-4ab5-a7ac-bd674e9845c1)


**EGT Build 好 需要傳送到板子**

>方法1:SSH 建議WIFI連接室內\
>手機很容易斷線\
>\
>方法2:利用UART傳到板子上\

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/1ef37b3f-6ea1-48f5-8c31-03c1dfa628aa)

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/1ef37b3f-6ea1-48f5-8c31-03c1dfa628aa)
**然後在下面指令 就可以**
>chmod u+x egt_basic_2\

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/111ab6a9-232f-4f7f-955a-1072ea4114fa)
**成功畫面**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/edfa8603-a43d-438b-a029-f0c7bd89becf)



