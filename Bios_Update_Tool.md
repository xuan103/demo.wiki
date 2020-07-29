* * *
## 目錄

*   [介紹](#ubuntu)
    *   [概述](#overview)

*   [方法](#method)
    *   [下載 Ubuntu ISO](#download)
    *   [系統要求](#system)
    *   [安裝先決條件](#pre-requisities)
    *   [獲取基本系統](#obtain)
        *   [1-1. 提取 .iso 內容](#.iso-contents)
        *   [1-2. 解壓縮桌面系統](#desktop-system)
        *   [1-3. 準備 chroot](#chroot)

*   [客制化](#customizations)
    *   [Apt](#apt)
        *   [2-1. 先決條件](#prerequisites)
        *   [2-2. 任務](#tasks)
        *   [2-3. 刪除軟件包](#del)
        *   [2-4. 定制限制](#limits)
        *   [2-5. 加入 Bios Update Tool](#bios)

*   [高級定制](#advanced)
        *   [3-1. Live CD Kernel](#kernel)
        *   [3-2. 重建 initrd](#initrd)

*   [清理](#cleanup)
    *   [製作 CD 映像](#image)
        *   [4-1. 組裝文件系統](#assembling)
        *   [4-2. 測試 ISO ](#testing)
        *   [4-3. 將 ISO 刻錄到 USB ](#testing)

*   [參考文件](#references)

* * *

<h1 id="ubuntu">介紹</h1> 

<h2 id="overview">概述</h2> 

ZZZZ
ZZZZZ

<h1 id="method">方法</h1> 

<h2 id="download">下載 Ubuntu 20.04</h2>

* Ubuntu 官網 : https://www.ubuntu-tw.org/modules/tinyd0/

於 “下載選項” 下方 “至此瀏覽所有版本及檔案” 點擊，如下圖。

![download1](https://github.com/xuan103/Ubuntu_20.04/blob/master/downloads1.png)

選擇版本。（範例：下載 20.04 版本）

![download2](https://github.com/xuan103/Ubuntu_20.04/blob/master/downloads2.png)

選擇桌面版本： “ubuntu-20.04-desktop-amd64.iso” 並下載。

![download3](https://github.com/xuan103/Ubuntu_20.04/blob/master/downloads3.png)
<br />

<h2 id="system">系統要求</h2> 

* 至少 3-5 GB 的可用空間

* 至少 512 MB RAM 和 1 GB 交換空間（推薦）

* 支持 squashfs 的 Ubuntu 內核（自 Ubuntu 6.06 起出現）

* QEMU / KVM，VirtualBox 或 VMware 進行測試（可選）

* squashfs-tools：解壓縮並重新編譯 “live” 文件系統

* genisoimage：以編譯新的 ISO 映像


<h2 id="pre-requisities">安裝先決條件</h2> 

* 確保已安裝所需的工具

`sudo apt install squashfs-tools genisoimage`

<h2 id="obtain">獲取基本系統</h2> 

從 http://releases.ubuntu.com 下載官方桌面映像，將其移動或複製到空目錄中。

    mkdir ~/livecdtmp
    mv ubuntu-18.04-desktop-amd64.iso ~/livecdtmp
    cd ~/livecdtmp

![obtain](https://github.com/xuan103/Ubuntu_20.04/blob/master/obtain.png)

<h3 id=".iso-contents">1-1. 提取 .iso 內容</h3>

掛載桌面.iso

    sudo mkdir /mnt
    sudo mount -o loop ubuntu-18.04.4-desktop-amd64.iso /mnt

將 .iso 內容提取到 dir 'extract-cd'

    mkdir extract-cd
    sudo rsync --exclude=/casper/filesystem.squashfs -a /mnt/ extract-cd


![.iso-contents](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-1-.iso-contents.png)


<h3 id="desktop-system">1-2. 解壓縮桌面系統</h3>

提取 SquashFS 文件系統

    sudo unsquashfs /mnt/casper/filesystem.squashfs
    sudo mv squashfs-root edit

![desktop-system](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-2-desktop-system.png)


<h3 id="chroot">1-3. 準備 chroot</h3>

`/etc/resolv.conf` 應該仍然是 `/run/resolvconf/resolv.conf` 的符號鏈接。

要啟用名稱解析，請暫時編輯該文件。如果您需要 chroot 中的網絡連接。


    sudo cp /etc/resolv.conf edit/etc/


在較新的發行版中，可以通過僅綁定 /run 來避免此問題，這會將主機的 resolvconf 信息拉入 chroot：

    sudo mount -o bind /run/ edit/run

 * 注意：建議您不要這樣做，除非您知道自己在做什麼！ 根據配置的不同，可能還需要復制主機文件。

    sudo cp /etc/hosts edit/etc/

其餘步驟​​：

    sudo mount --bind /dev/ edit/dev
    sudo chroot edit
    mount -t proc none /proc
    mount -t sysfs none /sys
    mount -t devpts none /dev/pts

上面的命令會將主機系統的重要目錄掛載到 edit 目錄。<br />
如果以後決定刪除編輯目錄，請確保先卸載所有目錄（請參見下面的“清除”一章）。<br />
否則主機系統將無法使用，直到重新引導它。<br />

為了避免區域設置問題並導入 GPG 密鑰。

    export HOME=/root
    export LC_ALL=C

![chroot](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-3-chroot.png)

<h1 id="customizations">客制化</h1> 

<h2 id="apt">Apt</h2> 

<h3 id="prerequisites">2-1. 先決條件</h3>

在安裝或升級軟件包之前，需要運行

    dbus-uuidgen > /var/lib/dbus/machine-id
    dpkg-divert --local --rename --add /sbin/initctl
    ln -s /bin/true /sbin/initctl

![prerequisites](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-1-prerequisites.png)

<h3 id="tasks">2-2. 任務</h3>

按大小查看已安裝的軟件包

    dpkg-query -W --showformat='${Installed-Size}\t${Package}\n' | sort -nr | less

當要刪除軟件包時，請記住使用清除

    apt purge package-name

![tasks](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-2-tasks.png)


<h3 id="del">2-3. 刪除軟件包</h3>

![del](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-3-del.png)

1.
    apt purge firefox* gnome* language-pack-gnome* -y
    apt-get remove python* python3* -y

2.
    apt purge alsa-utils aspell avahi-autoipd avahi-daemon adwaita-icon-theme bc dc bluez* -y
    apt purge colord* bolt branding-ubuntu brltty cups* desktop-file-utils command-not-found -y
    apt purge console-setup dictionaries-common linux-sound-base network* ppp* xdg-utils* -y

3.
    apt purge espeak-ng-data gir1.2 gstreamer* x11* glib* language-pack-de* gsfonts -y
    apt purge language-pack-es*  language-pack-fr* language-pack-it* language-pack-pt* -y
    apt purge language-pack-ru* language-pack-zh* language-selector-common* xbrlapi* -y

4.
    apt purge gstreamer* iproute2 iputils* isc* ifupdown ubuntu-sounds vim* wget  xfonts-utils -y
    apt purge ubuntu-wallpapers-bionic ubuntu-wallpapers ubiquity-slideshow-ubuntu -y
    apt purge gsettings-desktop-schemas gsettings-ubuntu-schemas fonts* Xorg* xdg-utils -y
    apt purge unattended-upgrades uno-libs3 rsync tcpdump zip xul-ext-ubufox xul-ext-ubufox -y

5.
    apt purge xfonts-base tegaki-zinnia-japanese ure ureadahead update-notifier qpdf -y 
    apt purge python3.6-minimal python3-cupshelpers python3 python printer-driver* -y
    apt purge dirmngr libproxy1-plugin-networkmanager:amd64 libpython-stdlib:amd64 -y

6.
    apt purge python2.7-minimal ubuntu-release-upgrader-core system-config-printer -y
    apt purge libpython2.7-minimal:amd64 libpython2.7-stdlib:amd64 btrfs-progs casper -y
    apt purge qt5-gtk-platformtheme:amd64 qttranslations5-l10n  netbase linux-firmware ibus -y


8.
    apt purge cifs-utils cryptsetup dmeventd finalrd zeitgeist-core -y
    apt purge archdetect-deb btrfs-tools cryptsetup-bin dmraid example-content -y

* `apt autoremove -y` ：自動徹底移除套件

<h3 id="limits">2-4. 定制限制</h3>

定制後，請確保沒有用戶的UID ==999。否則，由於沒有可用的初始用戶，映像將無法啟動。

（請參見 /usr/share/initramfs-tools/scripts/casper-bottom/25adduser, -> 'db_set passwd/user-uid 999' ）。

例如，安裝後可能會發生這種情況 VirtualBox/GuestAdditions

在 chroot 中：

    sudo chroot edit
    awk -F: '$3 == 999' /etc/passwd
    usermod -u 500 $hit

![limits](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-4-limits.png)

<h3 id="bios">2-5. 加入 Bios Update Tool</h3>

複製整個 tool 資料夾

    sudo cp -rv ~/bios/* ~/livecdtmp/edit/etc
    cd edit/etc
    sudo chmod +x afulnx_64 amidelnx_64 amifldrv64.sys FWUpdLcl Go_Lnx.sh
    sudo nano bash.bashrc
    cd ../..

* `sudo cp -rv ~/bios/* ~/livecdtmp/edit/etc` :複製家目錄下 bios 資料夾至 `livecdtmp/edit/etc`路徑下
* `cd edit/etc`：進入指定資料夾。
* sudo chmod +x `afulnx_64 amidelnx_64 amifldrv64.sys FWUpdLcl Go_Lnx.sh`：給予檔案權限。
* `sudo nano bash.bashrc`：於此設定開機檔
* `cd ../..`：回到家目錄。

<h1 id="advanced">高級定制</h1> 

<h3 id="initrd">3-1. 重建 initrd</h3>

修改內核，初始化腳本或添加新的內核模塊後，您需要重建 initrd.gz 文件並將其替換為 casper 目錄。
將內核版本替換為 CD 可以啟動的版本 - 可以在 edit/lib/modules 中可找到


    sudo chroot edit
    mkinitramfs -o /initrd.gz 5.3.0-28-generic

從chroot監獄退出，然後將此文件移至extract-cd / casper：

    exit
    sudo mv edit/initrd.gz extract-cd/casper/

![initrd](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-1-initrd.png)


<h1 id="cleanup">清理</h1> 

由於 CD 上的空間有限，請確保刪除不再需要的任何臨時文件。一個典型的例子是下載的軟件包文件，可以使用以下方法清除該文件：

    sudo chroot edit
    apt clean

刪除臨時文件

    rm -rf /tmp/* ~/.bash_history

警告：請參閱前面有關 resolv.conf 的註釋，不要再在 14.04 LTS 中甚至在 12.04 LTS 中將其刪除。 或名稱服務器設置

rm /var/lib/dbus/machine-id

如果安裝了軟件，請確保運行

rm /sbin/initctl

dpkg-divert --rename --remove /sbin/initctl

在chroot環境中。

現在卸載所有特殊文件系統並退出 chroot

umount /proc || umount -lf /proc
umount /sys
umount /dev/pts
umount /dev
exit

警告：如果/ dev無法卸載，請不要強行使用它，否則您將遇到主要問題。 相反，請確保edit目錄中沒有進程正在運行，然後從chroot中重試'umount / dev'命令。如果仍然失敗，則必須重新啟動計算機才能擺脫它。


<h2 id="image">製作 CD 映像</h2> 


![image](https://github.com/xuan103/Ubuntu_20.04/blob/master/)


<h3 id="assembling">4-1. 組裝文件系統</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![assembling](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-1-assemblings.png)


<h3 id="testing">4-2. 測試 ISO </h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![testing](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-2-testing.png)


<h3 id="testing">4-3. 將 ISO 刻錄到 USB </h3>

![testing](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-3-testing.png)




<h2 id="references">參考文件</h2>

- https://help.ubuntu.com/community/LiveCDCustomization
