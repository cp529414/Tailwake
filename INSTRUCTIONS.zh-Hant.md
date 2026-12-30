# Tailwake 操作說明

[← 首頁](README.zh-Hant.md) · [自動化喚醒](AUTOMATION.zh-Hant.md) · [支持開發](SUPPORT.zh-Hant.md) · [隱私權政策（英文）](https://cp529414.github.io/Tailwake/privacy/) · [使用條款（英文）](TERMS.md) · [English](INSTRUCTIONS.md)

**Tailwake（基本版）**提供不限次數的手動本地與遠端喚醒，廣告可用時會在底部顯示橫幅。基本版沒有 App 內購買，也不支援 Siri 或「捷徑」。 **Tailwake Pro** 是獨立的無廣告 App。有效的月訂閱、年訂閱或終身解鎖可啟用手動喚醒、Siri 和 Apple「捷徑」，包括排程自動化。

## 開始前

您需要：

- 執行 iOS 17 或更新版本的 iPhone 或 iPad
- 支援 Wake-on-LAN 的電腦及網路卡
- 電腦的 MAC 位址
- 遠端喚醒另需一台位於電腦區域網路內、支援 SSH 的中繼裝置

請先在電腦韌體及作業系統設定中啟用 Wake-on-LAN。

Tailwake 會要求「區域網路」權限以傳送本地喚醒。通知為選用，可用來回報已傳送、失敗及後續驗證結果。

## 喚醒 Mac

Tailwake 傳送標準 WoL 魔術封包，因此 Mac 也可以作為目標，但 macOS 需要一項設定，也有一些限制：

- 在 Mac 上開啟「系統設定」，前往「電池」（筆記型電腦）或「能源」（桌上型電腦），再選擇「選項」，將「網路存取喚醒」設為「永遠」或「僅限電源轉換器」。選單名稱會因 Mac 機型與 macOS 版本而異。
- 輸入 Mac 實際使用之網路連線的 MAC 位址。Wi-Fi 與 Ethernet 的位址不同。您可以在「系統設定」、「網路」、您的連線、「詳細資訊」、「硬體」中找到。若 Wi-Fi 網路使用私人位址，請在您的家用網路關閉此功能，或改用 Ethernet 喚醒 Mac，因為位址變動會導致喚醒封包無法比對。
- Mac 可以從睡眠喚醒，但無法從完全關機喚醒。
- 透過 Wi-Fi 喚醒取決於機型，Ethernet 較為穩定。筆記型電腦通常需要接上電源轉換器。

請在 Mac 睡眠時先測試喚醒，再依賴它進行遠端喚醒。

## 在同一網路喚醒

當 iPhone 或 iPad 與電腦位於同一區域網路，新增電腦時選擇 **Local (UDP)**。Tailwake 直接廣播 WoL 魔術封包，不需中繼裝置。

<img src="images/direct-udp-broadcast.png" alt="iPhone 或 iPad 透過區域網路，向目標電腦傳送 Wake-on-LAN 魔術封包。" width="900">

## 遠端喚醒

電腦所在區域網路內的路由器或小型 Linux 電腦可作為 SSH 中繼。選擇 **Relay (SSH)**，輸入中繼裝置的位址、連接埠、使用者、驗證方式及喚醒工具。中繼裝置收到 Tailwake 的 SSH 連線後，在電腦所在網路廣播喚醒封包。

### 使用路由器

路由器必須支援 SSH 並能執行選定的喚醒工具。OpenWrt 適合此用途；Asuswrt-Merlin、FreshTomato、DD-WRT 與 Gargoyle 在啟用 SSH 且具備所需工具時也可能適用。

<img src="images/router-relay-etherwake.png" alt="Tailwake 透過 SSH 連線至路由器，再由 etherwake 傳送乙太網路喚醒訊框。" width="900">

<img src="images/router-relay-wakeonlan.png" alt="Tailwake 透過 SSH 連線至路由器，再由 wakeonlan 廣播 WoL 封包。" width="900">

### 使用小型 Linux 電腦

Raspberry Pi 是其中一種選擇。任何持續運作、具備 SSH 與喚醒工具，並能存取電腦所在廣播網段或 VLAN 的 Linux 單板電腦都可能適用。

<img src="images/small-computer-relay-etherwake.png" alt="Tailwake 透過 SSH 連線至小型 Linux 電腦，再由 etherwake 傳送喚醒訊框。" width="900">

<img src="images/small-computer-relay-wakeonlan.png" alt="Tailwake 透過 SSH 連線至小型 Linux 電腦，再由 wakeonlan 廣播 WoL 封包。" width="900">

### 選擇中繼工具

| 工具 | 傳送方式 | 中繼裝置需求 |
| --- | --- | --- |
| `etherwake` | 原始乙太網路訊框 | Root 權限（或 `etherwake` 的免密碼 `sudo`）及本地網路介面；支援 SecureOn |
| `wakeonlan` | UDP WoL 魔術封包 | 不需 Root 權限或選擇網路介面；不支援 SecureOn |

Tailwake 必須能連至中繼裝置，中繼裝置也必須能連至電腦所在的廣播網段或 VLAN。安裝缺少的工具前，App 會先顯示將執行的指令，並在您確認後才使用中繼裝置的套件管理工具安裝。安裝需要網際網路，可能也需要 Root 或免密碼 `sudo` 權限。

### SSH 驗證與安全性

可使用 SSH 密碼，或未加密的 OpenSSH Ed25519 私鑰。中繼裝置需提供 Ed25519 或 ECDSA SSH 主機金鑰；僅支援 RSA 或其他過舊協定的 SSH 伺服器需先更新。

首次成功連線後，Tailwake 會記住中繼裝置的 SSH 主機金鑰。若金鑰變更，App 會在提供密碼或私鑰前中止連線，並要求您比較新金鑰。

## 在 Tailwake 新增電腦

1. 開啟 Tailwake 並新增電腦。
2. 輸入名稱與 MAC 位址。
3. 同一網路選擇 **Local (UDP)**，遠端喚醒選擇 **Relay (SSH)**。
4. 使用中繼時，輸入 SSH 設定、選擇密碼或 Ed25519 私鑰，再選 `etherwake` 或 `wakeonlan`。
5. 可啟用驗證並輸入電腦位址。加上 TCP 連接埠（例如遠端桌面的 3389）結果會更可靠。
6. 正式依賴遠端功能前，先在電腦仍開機時測試設定與驗證，再測試待機喚醒。

## 驗證與紀錄

「喚醒前驗證」會 ping 電腦，若有設定 TCP 連接埠也會一併嘗試；電腦已回應時便略過喚醒。「喚醒後驗證」在選定的 1–60 分鐘延遲後檢查一次，預設為五分鐘。

「喚醒紀錄」將每次嘗試、後續驗證及中繼工具安裝結果保存在裝置上。不開啟 App 的語音或排程喚醒請見[自動化喚醒](AUTOMATION.zh-Hant.md)。

廣告供應情況及同意選擇不會影響基本版的手動喚醒。Pro 權益與購買方式請見[版本與方案](SUPPORT.zh-Hant.md)。
