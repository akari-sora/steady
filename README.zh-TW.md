# Steady

**給 Linux、macOS 和 Windows 用的防暈車餘光提示，搭配省電的 Android 背景 IMU 傳送 App。**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE) [![Download](https://img.shields.io/badge/Download-GitLab_Releases-orange.svg)](https://gitlab.com/aa22396584/steady/-/releases)

**下載與發行版本：** <https://gitlab.com/aa22396584/steady/-/releases> · **正式 repository 與 issue：** <https://gitlab.com/aa22396584/steady>（GitHub 上的是唯讀鏡像）

[English](README.md) · **繁體中文**

**文件（英文）：** [疑難排解](docs/TROUBLESHOOTING.md) · [傳輸協定](docs/PROTOCOL.md) · [開發與建置](docs/DEVELOPMENT.md) · [安全與隱私](SECURITY.md) · [更新紀錄](CHANGELOG.md) · [貢獻方式](CONTRIBUTING.md)

Steady 在主螢幕的左右邊緣畫出不擋滑鼠的動態圓點（類似 Apple 的「車輛動態效果提示」和 Android 的 Motion Assist）。圓點跟著車子的加減速和轉彎移動，資料來自內建的行車模擬，或是 Android 手機透過區網 Wi-Fi 或 Tailscale 即時送來的加速度計和陀螺儀讀數。餘光看到的動態和內耳感受到的一致，視覺和前庭的訊號衝突就會少一些。

> Steady 是舒緩不適的輔助工具，不是醫療器材。餘光動態提示的效果因人而異，這裡的內容都不是醫療建議。它是給乘客用的，開車時請不要使用。

本頁是英文 [README.md](README.md) 的中文版。兩邊有出入時以英文版為準。

---

## 展示與截圖

<p align="center">
  <img src="docs/media/demo.gif" alt="Steady 在 Wayland 上的動態提示展示" width="760">
</p>

<p align="center">
  <em>12 秒行車循環（右轉 → 煞車 → 左轉 → 加速 → 停車後自動隱藏並降到 1 Hz 省電）· <a href="docs/media/demo.mp4">下載 30fps MP4（196 KB）</a></em>
</p>

| 桌面 overlay（Wayland） | 控制面板（Qt 6） | Android 背景傳送 App |
| :---: | :---: | :---: |
| <img src="docs/media/desktop-overlay.png" alt="桌面 overlay" width="380"> | <img src="docs/media/control-panel.png" alt="Steady 控制面板" width="230"> | <img src="docs/media/android-sender.png" alt="Android Steady Sender" width="200"> |

---

## 功能

### 桌面端（Qt 6.10 以上）

- **不擋滑鼠的左右兩條 overlay**：兩條 `116 px` 寬的區域跟著主螢幕。Linux Wayland 用 `LayerShellQt` 的 overlay surface，不佔版面也不搶鍵盤焦點。Linux X11、macOS 和 Windows 用透明的置頂視窗。X11 要有 compositor 才能透明。
- **閒置時不耗電**：
  - 有動態時用 `40 Hz` 的 `Qt::CoarseTimer`。
  - 圓點靜止或淡出後動畫計時器會停掉，CPU 不再被喚醒，Wayland 也不再送畫面。
  - 面板上的數值以 `4 Hz` 更新。斷線偵測和 TLS 閒置連線的清理計時器在沒事時會自己停。
- **內建行車模擬**：市區、高速公路、山路和手動脈衝四種，方便沒有手機時看效果。連續模擬閒置 10 分鐘後會暫停，面板會說明並提供 **繼續模擬**。
- **外觀**：有系統強調色時會使用。找得到 Omarchy 主題的顏色檔時會跟著主題。動態和外觀設定會保存到下次啟動。
- **區網配對**：UDP 接收與區網搜尋（`:8766`）、可選的 HTTPS/WSS（`:8765`）、內建 QR code，以及 APK 下載端點（`/steady-sender.apk`）。

### Android 傳送端（`Steady Sender` APK，約 50 KB）

- **真的能在背景和關螢幕時運作**：原生 Android `ForegroundService`（`specialUse`，相容 Android 8–17 和 One UI），`PARTIAL_WAKE_LOCK` 有時限，通知上有 **校正原點** 和 **停止**。
- **依狀態調整傳送頻率來省電**：
  - 行車時以 `25 Hz` 取樣加速度和陀螺儀，兩兩平均後以 `12.5 Hz` 送出，感測器批次為 `80 ms`。
  - 大約 4 秒沒有動態（線性加速度低於 `0.22 m/s²` 且偏航角速度低於 `0.08 rad/s`）後，會停用陀螺儀，改成每 100 ms 取樣一次加速度，每秒只送一個 keepalive。keepalive 會帶 `"idle":true` 和實際讀數。第一筆超過門檻的讀數會結束靜止模式並立刻送出。
  - 大約每 10 秒會用同一個 UDP socket 送一次搜尋封包。連續三次沒收到回覆就暫停送資料，改成最多每秒探測一次，並顯示 **desktop not reachable**。收到回覆就恢復。連不上滿五分鐘，或靜止滿二十分鐘，服務會自己停止並釋放 wake lock。
- **不用打字的配對**：區網搜尋直接用回覆封包的來源位址。`steady://connect?host=&port=` 連結在改掉已存的目標前會先請你確認。

---

## 架構

```text
+------------------------------+     UDP :8766（行車 12.5 Hz／靜止 1 Hz）      +-----------------------------------+
|  Android 手機                |  ------------------------------------------>  |  Linux / macOS / Windows          |
|  Steady Sender（約 50 KB）   |     HTTPS :8765（QR／APK／網頁備援）          |  Steady GUI / steady-cli (Qt 6)   |
|  - ForegroundService         |  <----------------------------------------->  |  - SensorServer (UDP + TLS/WSS)   |
|  - 感測器 FIFO 批次          |                                               |  - MotionEngine（3Hz 低通 + 彈簧）|
|  - 12.5 Hz 與 1 Hz 自動切換  |                                               |  - GUI：兩條 116px overlay        |
+------------------------------+                                               +-----------------------------------+
```

---

## 快速開始

### 1. 建置並執行桌面端

#### Arch Linux

相依套件（`qt6-tools` 提供 `lrelease`，建置時要用它編譯英文翻譯）：

```bash
sudo pacman -S --needed gcc make qt6-base qt6-declarative qt6-tools qt6-wayland layer-shell-qt openssl
```

建置並啟動：

```bash
./bin/build
./build/steady
```

跑自動化測試（ASan + UBSan）：

```bash
./bin/test
```

裝成 Arch Linux 套件（會加上應用程式選單項目和圖示）：

```bash
./bin/install
```

只給 Linux X11 用、不需要 LayerShellQt 的建置：`./bin/build CONFIG+=no_layershell`。要在 Wayland 上貼齊螢幕邊緣請用預設建置。

#### Debian 與 Ubuntu

Steady 需要 Qt 6.10 以上，Ubuntu 26.04 內建的版本符合。Qt 較舊的發行版請另外安裝新的 Qt kit，並把它的 `qmake6` 放在 `PATH` 最前面。

```bash
sudo apt install g++ make qt6-base-dev qt6-declarative-dev qt6-l10n-tools qt6-wayland \
  liblayershellqtinterface-dev qml6-module-qtquick qml6-module-qtquick-controls \
  qml6-module-qtquick-layouts qml6-module-qtquick-window qml6-module-qtquick-templates \
  qml6-module-qtqml-workerscript openssl
./bin/build
./build/steady
```

測試和其他平台的細節在 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。

#### macOS

安裝 Xcode 或 Apple Command Line Tools，並把 Qt 6 的 `qmake6` 或 `qmake` 放進 `PATH`。需要的模組 Homebrew 都有：

```bash
brew install qtbase qtdeclarative qttools
./bin/build
./build/steady
./bin/test
```

#### Windows

安裝給 MSVC 2022 用的 Qt 6（含 Qt Declarative），開啟 **x64 Native Tools Command Prompt for VS 2022**。把 `QTDIR` 設成你的 Qt kit 目錄，或把 kit 的 `bin` 放進 `PATH`。

```bat
set "QTDIR=C:\Qt\6.10.3\msvc2022_64"
bin\build.bat
bin\test.bat
set "PATH=%QTDIR%\bin;%PATH%"
build\steady.exe
```

qmake 要在一般的主控台字碼頁下執行，原因和處理方式見英文版 README。

#### 桌面端操作

第一次啟動會進入 **手機 IMU 串流** 並等待封包，這時動畫計時器是停的。之後啟動會載入上次的模式和預設。關掉控制面板只會卸載面板畫面，overlay 和接收端會繼續執行。再執行一次 `steady` 可以重新開啟面板，也可以用 `steady --no-panel` 啟動。要結束請按 **離開**，或執行 `steady --quit`。

接收端預設會鎖定第一支送來資料的手機的 IP，面板上看得到這個位址。連線逾時或按下 **釋放來源** 後，下一筆資料可以重新取得鎖定。取消勾選面板上的 **鎖定單一手機來源**，或啟動時加 `--no-source-lock`，就能接受多個來源。

來源鎖定是用來避免誤連和隨手的干擾，不是身分驗證。UDP 的來源位址可以偽造。

#### 語言

桌面介面預設是繁體中文，另有英文翻譯。在控制面板的語言選單選 **跟隨系統**、**繁體中文** 或 **English**，選擇會存進 `settings.ini` 並立即生效，手機配對頁面也會跟著換。Android 傳送端跟隨系統語言（繁體中文或英文）。

#### HTTPS 與配對

Steady 用 `openssl` 執行檔產生自簽憑證，再用 Qt 的 TLS 後端提供 HTTPS。可以用 `STEADY_OPENSSL` 指定別的執行檔，設成空值會停用 HTTPS。HTTPS 停用或 TLS 失敗時，UDP 接收和搜尋照常運作。桌面端和 CLI 都接受 `--no-https`、`--https-port` 和 `--udp-port`。

把自己建置的 `steady-sender.apk` 放在 GUI 執行檔旁邊，或執行檔 `bin` 目錄旁的 `share/steady`，配對頁面就能提供下載。Steady 也會找使用者的應用程式資料目錄，Linux 上還會找 `/usr/share/steady/`。

#### 無畫面的 CLI

`steady-cli` 只用 Qt Core 和 Qt Network，Linux、macOS 和 Windows 都能跑。完整選項見 `steady-cli --help`。

跑三秒市區模擬並輸出 JSON：

```bash
./build/steady-cli run --mode sim --no-https --json --duration 3
```

在一個終端機啟動接收端，從另一個終端機送模擬的山路資料：

```bash
./build/steady-cli run --no-https --udp-port 28766
./build/steady-cli send --host 127.0.0.1 --port 28766 --preset mountain --duration 3
```

成功時回傳 0，參數錯誤回傳 2，socket 或連線錯誤回傳 3。其餘子命令（`pair`、`discover`、`release`）的說明見英文版 README。

#### 發行壓縮檔

在 Linux x86_64 或 macOS arm64 執行 `./bin/package`，在 Windows 的 x64 MSVC 命令提示字元執行 `bin\package.bat`。產出的壓縮檔和 `SHA256SUMS.txt` 會放在 `dist/`。已發行的 macOS 和 Windows 壓縮檔沒有簽章，第一次開啟的步驟和 macOS 版本需求見英文版 README 的 *Release archives*。

### 2. 建置 Android 背景 APK

需要 JDK 21 以上和 Android SDK（`platforms/android-35` 加上 `build-tools/35.0.0` 或更新版本，不需要 Gradle）：

```bash
# 選用：使用自己的 release keystore 和密碼
export STEADY_KEYSTORE="$HOME/.local/share/steady/android-signing.jks"
export STEADY_KS_PASS="your-strong-password"

./android/build-apk.sh
# 產出：./build/steady-sender.apk
```

### 3. 配對手機

1. 啟動 `steady`。如果正在跑模擬，請選 **手機 IMU 串流**。
2. 用手機掃 QR code（需要接受一次本機的自簽憑證），點 **下載 Android 背景版 APK**。也可以用 LocalSend 或 `adb install` 安裝 `build/steady-sender.apk`。
3. 在手機上開啟 **Steady Sender**，點 **自動搜尋同區網 Omarchy**（或輸入 Tailscale IP），再點 **開始背景串流**。之後可以把 App 縮小或關掉螢幕。

> **防火牆**：手機預設透過 UDP `8766` 連到電腦（動態資料和搜尋）。選用的 QR 配對頁面使用 TCP `8765`。如果 Steady 正在執行而手機顯示 **desktop not reachable**，表示探測封包沒有收到回覆，通常是電腦的防火牆擋住了。
>
> Linux 啟用 `ufw` 時：
> ```bash
> sudo ufw allow 8765/tcp
> sudo ufw allow 8766/udp
> ```
>
> Windows：第一次啟動可能會跳出「Windows 安全性」提示。對你目前所在的網路類型選 **允許**（家用 Wi-Fi 常被設成「公用」）就會開放連接埠，但帳號要有系統管理員權限。如果當時按了 **取消**、沒有管理員權限，或根本沒看到提示，程式會一直被擋，而且這筆封鎖紀錄的優先度高於之後才加的允許規則。請在系統管理員的命令提示字元裡先刪掉這個程式既有的輸入規則，再加上兩條允許規則，路徑要用你實際執行的執行檔完整路徑：
> ```bat
> netsh advfirewall firewall delete rule name=all dir=in program="C:\path\to\steady.exe"
> netsh advfirewall firewall add rule name="Steady UDP" dir=in action=allow program="C:\path\to\steady.exe" protocol=UDP localport=8766 remoteip=LocalSubnet
> netsh advfirewall firewall add rule name="Steady pairing" dir=in action=allow program="C:\path\to\steady.exe" protocol=TCP localport=8765 remoteip=LocalSubnet
> ```
> `remoteip=LocalSubnet` 把規則限制在電腦所在的子網路。手機透過 Tailscale 或其他 VPN 連線時，請改填手機的 VPN 位址或那個子網路。不寫 `remoteip` 會允許任何來源。
>
> macOS：系統防火牆開啟時，第一次有連線進來會詢問是否允許 Steady。請選允許，或到 **系統設定 → 網路 → 防火牆 → 選項** 加入這個 App。

更多狀況見 [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)（英文）。

---

## 傳輸協定（UDP `:8766`）

除了自己的 Android APK，Steady 也接受第三方 IMU App（例如 HyperIMU 和 Sensor Logger）。每個欄位、上限和端點，以及不需要手機就能跑的範例，都在 [docs/PROTOCOL.md](docs/PROTOCOL.md)（英文）。

- **直接 JSON**：`{"ax":0.12,"ay":-0.45,"az":0.01,"gz":-0.08,"grav":false,"src":"Steady Android"}`
- **靜止 keepalive**：同樣的欄位再加 `"idle":true`
- **校正**：`{"cmd":"calibrate"}`
- **區網搜尋**：對 `:8766` 廣播 `{"cmd":"discover"}`（或 `STEADY_DISCOVER`）
- **CSV（HyperIMU）**：`ax,ay,az` 或 `timestamp,ax,ay,az,gx,gy,gz`
- **Sensor Logger JSON**：`{"payload":[{"name":"linearAcceleration","values":{"x":...,"y":...,"z":...}}]}`

送出含重力加速度（`grav:true`）的來源，在手機轉向或重新固定後大約一分鐘內提示可能不準，重新校正就會恢復。

---

## 隱私

手機只會把加速度和旋轉讀數送到你指定的電腦位址，沒有別的：不含位置、不含識別碼、沒有分析追蹤。桌面端不保存動態資料，也不會主動對外連線。細節以及來源鎖定能保護和不能保護的範圍，見 [SECURITY.md](SECURITY.md)（英文）。

---

## 已知限制

- **Windows overlay**：已建置、測試，並確認過原生的滑鼠穿透、分層、置頂和不搶焦點視窗樣式，但實際在螢幕上的測試比 Linux 和 macOS 少。歡迎回報。
- **電腦防火牆**：Steady 不會自己加防火牆規則。防火牆擋掉輸入的 UDP `8766` 時，手機會顯示 *desktop not reachable* 並暫停傳送。
- **macOS 壓縮檔**：已發行的 arm64 壓縮檔需要 macOS 27 以上。較舊的系統請用別的 Qt kit 從原始碼建置。
- **壓縮檔未簽章**：macOS 和 Windows 壓縮檔沒有簽章，也沒有公證。
- **感測器有偏移的手機**：靜止時讀數仍高於門檻的手機不會進入靜止省電模式，串流仍然正常。
- **沒有線性加速度感測器的手機**：會改用原始加速度計並以移動平均判斷動態。這類手機上，持續超過約五秒的等加速度會被當成靜止。
- **來源鎖定**：能避免共用網路上的誤連和隨手干擾，不是身分驗證，擋不住偽造的來源位址。

---

## 第三方元件

內建的 QR 編碼器是 [Project Nayuki 的 QR Code generator library](https://www.nayuki.io/page/qr-code-generator-library) C 版 1.8.0，採用 [MIT 授權](third_party/qrcodegen/LICENSE)。內含 Qt 或其他執行期函式庫的發行壓縮檔，在 `THIRD-PARTY-LICENSES` 裡附有完整的授權聲明。

## 授權

Steady 是自由軟體，採用 **GNU Affero General Public License v3.0 或更新版本**（`AGPL-3.0-or-later`）。全文見 [LICENSE](LICENSE)。
