
**在Window,7 10下都可以安裝一個虛擬機編譯Linux環境**

下載並安裝 [VMWARE Workstation Player](https://www.vmware.com/tw/products/workstation-player/workstation-player-evaluation.html).

下載 [Ubuntu 1804LTS 64位元桌面版本](https://www.ubuntu-tw.org/modules/tinyd0//)

安裝 Ubuntu, 空間建議開到 60G

**Step1 開啟這個VMWARE**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/4e2d2f7d-a288-4fc6-a8ec-9679ae6cc64c)

**Step2 新建一個虛擬的Linux環境**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/c1e21bdf-6a0e-4c3b-9fc2-2975a55c1498)

**Step3 選擇Linux的安裝檔**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/c8d527d2-da74-4a77-99b7-08bf76ae1ab2)

**Step4 建議使用linux 比較不容易忘記密碼(可改)**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/7c8efd48-c691-4082-b38a-f5f00e8c81c3)

**Step5 建議加入版本linux，linux很吃版本，不同版本會有不一樣錯誤**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/281d9a2a-b2ed-4d94-9aef-f03796e3ea64)

**Step6 可以開60G 建議一個虛擬機開一個案子**

**EX:SAM9X60 or A5D27 分成兩個60G, 不然改壞了，就要再開一個60G，不建議合併在一個EX:120G**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/e70923cc-97a4-4208-88a9-16afb4bca6ef)

**開機進 ubuntu系統後，進入終端機，先安裝必要的 套件**

**How to Build Linux Kernel Sam9x60 **

**1. Step 1 '$'不要複製**
>建立資料夾ex:Home 下面\

> mkdir sam9x60\
> sudo apt update\ 

**2. Step 2 下載相關complier工具'$'不要複製**

> sudo apt install build-essential ccache ecj fastjar file g++ gawk \
gettext git java-propose-classpath libelf-dev libncurses5-dev \
libncursesw5-dev libssl-dev python python2.7-dev python3 unzip wget \
python3-distutils python3-setuptools python3-dev rsync subversion \
swig time xsltproc zlib1g-dev 
> 
**3. Step 3下載bison 工具 '$'不要複製**

> sudo apt-get install bison flex

**4. Step 4 下載檔案 Buildroot and Microcihp Device Tree '$'不要複製**

git clone https://github.com/linux4sam/buildroot-at91.git

git clone https://github.com/linux4sam/buildroot-external-microchip.git 

**5. Step 5 檢查版本 '$'不要複製**

>cd buildroot-at91\
>sudo git checkout linux4microchip-2023.04 -b buildroot-linux4microchip-2023.04


**6. Step 6 檢查版本 '$'不要複製** 
>cd ..

>cd buildroot-external-microchip

>sudo git checkout linux4microchip-2023.04 -b buildroot-external-microchip-linux4microchip-2023.04


**7. Step 7 buildroot 下編譯 '$'不要複製** 

>cd ..

>$ cd buildroot-at91

**8. Step8 選擇板子 主要載入Device Tree '$'不要複製**

>$ sudo BR2_EXTERNAL=../buildroot-external-microchip make sam9x60_curiosity_graphics_defconfig

**9. Step9 開始編譯 時間3-4小時 因為邊下載邊編譯 '$'不要複製**

>$  sudo make

***備註sudo make -j16 ***

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/c2d8f9e4-36fe-469a-95f9-09d1e1c7a299)

**Step 10 成功**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/908c6cbd-aa11-4c42-b37d-62bcb4e1070a)

**把檔案燒錄到SD CARD**

https://etcher.balena.io/

**Step 1 linux 檔案Copy到window 下 開啟下面exe**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/9b980050-8d08-42a1-ab5a-9b0aed5c2ee2)

**Step 2 載入sd card**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/93f6220a-6f02-46b6-a2f8-b575bf1f4921)

**Step 3 載入成功**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/8f45e44d-cb6d-4c82-ac74-f8024311f4f1)

**SD放入板子**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/183579aa-c92e-40dc-8de5-9d2b723ef892)

**Step 1 載入成功**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/58ac7ae6-460d-45bc-8ee1-82e61d276ddf)

**Step 2 Reset Button**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/fe524ad8-248c-4f2b-80c7-b63068092dc2)

**Step 3 成功畫面**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/43934a5e-2f20-47d8-bfb4-fbebe96e4b8b)

**建立 lunux and window 電腦通用**

**Step1 設定**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/28acd3db-66ff-4865-bcfe-061ace529a08)

**Step2 設定**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/8e22a406-d658-4f3c-a49b-244435b4320d)

**Step3 設定**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/57680473-1b41-4eab-8de5-b4084b84849d)



> vmshare \
>sudo apt update\
>sudo apt install open-vm-tools open-vm-tools-desktop\
>sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty\
>目前每次使用vmplayer 都要下一次sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs  -o nonempty 就會看到檔案 \ 

**加入Device Tree PDA4**
>手動修改Device Tree\
![image](https://github.com/LouisTsa/sam9x60/assets/30428133/8c87ee7b-7311-402d-99ce-520a5894b3de)

>加入sam9x60_curiosity.its\
>路徑 如下

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/54e64223-cae0-4d09-abe3-57b045599d1c)

>加入sam9x60_curiosity_pda4.dtso\
>路徑 如下

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/512f1140-835a-46f8-be27-f9f91036b072)

>cd ..

>在/home/linux/sam9x/buildroot-at91

>執行sudo make dt-overlay-mchp-rebuild 確認是否有 dtbo檔

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/e0072fcd-c6e9-4745-8437-db927d98e6a0)

>cd buildroot-at91\
>執行sudo make dt-overlay-mchp-rebuild 路徑參考  

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/fe4dd49d-bb3a-4ffc-a47c-bcb221796f9c)

>最後在Build code 就可以有PDA4 的檔案
> cd buildroot-at91 

> sudo make 

**加入Device Tree PDA4 結束**

**測試是否PDA4成功**

**設定 MPU 使用 WIFI 跟面板 相關 環境設定**

>開機後  馬上按ESE進入 U-Boot CMD mode\

>**一開始U-BOOT 沒有設定環境 面板不會亮，需要手動加入指令**\

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/0024747f-d5d6-471c-a95c-298c942f7e28)

>開機後  馬上按ESE進入 U-Boot CMD mode\

>4吋\

>Command 1 不要複製到\

> setenv bootcmd_boot 'fatload mmc 0:1 ${loadaddr} ${board_name}.itb; bootm ${loadaddr}#kernel_dtb#pda4${at91_overlays_config};'

>Command 2 不要複製到\ \

> saveenv

>Command 3 不要複製到\  \

> boot 

>檢查是否成功\

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/1191a00b-b9ea-45b6-b5c8-6e6261d766b2)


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


*** 新增EGT Library**

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/756cbe11-cf57-4dde-a0bd-302a23e602a4)

>執行

> unzip include 

>執行

>cp libegt.so.7.0.0 /home/linux/sam9x/buildroot-at91/output/target/usr/lib

>執行

> cp libegt.so.7.0.0 /home/linux/sam9x/buildroot-at91/output/host/arm-buildroot-linux-gnueabi/sysroot/usr/lib  

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/9a35ea73-dd4a-4c51-b430-4bed6a63fae4)

>執行

>cp -r ./include/egt /home/linux/sam9x/buildroot-at91/output/host/arm-buildroot-linux-gnueabi/sysroot/usr/include    

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/69c40ff7-d3b5-4772-927c-0edeb7b74429)

>確認 兩邊檔案

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/57f8914c-69fa-463f-a56e-503e80a56c26)

>新增library and .h 成功畫面

![image](https://github.com/LouisTsa/sam9x60/assets/30428133/1370aa07-9bbe-4d13-834f-f1a98a225ad7)
//

cp libegt.so.7.0.0 libegt.so.7
![image](https://github.com/LouisTsa/sam9x60/assets/30428133/7dc2b7d2-65e9-469b-858e-8f505e7b8fcb)

忽然不能Build 這邊檢查
![image](https://github.com/LouisTsa/sam9x60/assets/30428133/d951dc82-16e2-4cb7-b6cd-bbe480891f39)
