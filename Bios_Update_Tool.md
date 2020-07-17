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

*   [清理](#cleanup)
    *   [製作 CD 映像](#image)
        *   [3-1. 組裝文件系統](#assembling)
        *   [3-2. 測試 ISO ](#testing)
        *   [3-3. 將 ISO 刻錄到 USB ](#testing)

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


![system](https://github.com/xuan103/Ubuntu_20.04/blob/master/)




<h2 id="pre-requisities">安裝先決條件</h2> 


![pre-requisities](https://github.com/xuan103/Ubuntu_20.04/blob/master/)




<h2 id="obtain">獲取基本系統</h2> 


![obtain](https://github.com/xuan103/Ubuntu_20.04/blob/master/)


<h3 id=".iso-contents">1-1. 提取 .iso 內容</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![.iso-contents](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-1-.iso-contents.png)


<h3 id="desktop-system">1-2. 解壓縮桌面系統</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![desktop-system](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-2-desktop-system.png)


<h3 id="chroot">1-3. 準備 chroot</h3>

![chroot](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-3-chroot.png)



<h1 id="customizations">客制化</h1> 

<h2 id="apt">Apt</h2> 


![apt](https://github.com/xuan103/Ubuntu_20.04/blob/master/)


<h3 id="prerequisites">2-1. 先決條件</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![prerequisites](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-1-prerequisites.png)


<h3 id="tasks">2-2. 任務</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![tasks](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-2-tasks.png)


<h3 id="del">2-3. 刪除軟件包</h3>

![del](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-3-del.png)


<h3 id="limits">2-4. 定制限制</h3>

![limits](https://github.com/xuan103/Ubuntu_20.04/blob/master/2-4-limits.png)





<h1 id="cleanup">清理</h1> 

<h2 id="image">製作 CD 映像</h2> 


![image](https://github.com/xuan103/Ubuntu_20.04/blob/master/)


<h3 id="assembling">3-1. 組裝文件系統</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![assembling](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-1-assemblings.png)


<h3 id="testing">3-2. 測試 ISO </h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![testing](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-2-testing.png)


<h3 id="testing">3-3. 將 ISO 刻錄到 USB </h3>

![testing](https://github.com/xuan103/Ubuntu_20.04/blob/master/3-3-testing.png)




<h2 id="references">參考文件</h2>

- https://help.ubuntu.com/community/LiveCDCustomization
