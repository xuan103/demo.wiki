* * *
## 目錄

*   [介紹](#ubuntu)
    *   [概述](#overview)

*   [方法](#method)
    *   [下載 Ubuntu ISO](#download)
    *   [系統要求](#System)
    *   [安裝先決條件](#pre-requisities)
    *   [獲取基本系統](#obtain)
        *   [1-1. 提取 .iso 內容](#.iso-contents)
        *   [1-2. 解壓縮桌面系統](#desktop-system)
        *   [1-3. 準備 chroot](#chroot)

*   [客制化](#customizations)
    *   [Apt](#apt)
        *   [2-1. 先決條件](#prerequisites)
        *   [2-2. 任務](#Tasks)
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

找到 “20.04” 點擊。

![download2](https://github.com/xuan103/Ubuntu_20.04/blob/master/downloads2.png)

選擇 “ubuntu-20.04-live-server-amd64.iso” 並下載。

![download3](https://github.com/xuan103/Ubuntu_20.04/blob/master/downloads3.png)
<br />

<h2 id="install">安裝 Ubuntu 20.04</h2> 

<h3 id="language">1-1. 選擇語言</h3>

選擇 `English` ，利於之後的安裝過程。

![language](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-1-language.png)


<h3 id="setup">1-2. 安裝設定</h3>

安裝時先不下載更新，等之後安裝完畢後再依據需求做更新動作。

![setup](https://github.com/xuan103/Ubuntu_20.04/blob/master/1-2-without_update.png)


<h3 id="keyboard">1-3. 鍵盤設定</h3>

<h2 id="references">參考文件</h2>

- https://help.ubuntu.com/community/LiveCDCustomization
