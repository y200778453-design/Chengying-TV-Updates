# 澄映 TV

Android TV 安裝包與更新清單。[查看最新發行版](https://github.com/y200778453-design/Chengying-TV-Updates/releases/latest)

| 裝置 | 下載 |
| --- | --- |
| 海信等 ARM 電視，支援 32 位元和 64 位元 | [電視版 APK](https://github.com/y200778453-design/Chengying-TV-Updates/releases/latest/download/Chengying-TV-arm.apk) |
| x86_64 模擬器或需要通用包的裝置 | [通用版 APK](https://github.com/y200778453-design/Chengying-TV-Updates/releases/latest/download/Chengying-TV.apk) |

## 電視更新

**3.2（26）起支援斷點續傳**　退出、關機或斷網後，下次開啟播放器會核對更新資料，在符合自動下載條件時接續下載。已驗證的安裝包會保留，可到「播放設定 → 檢查與推送更新」離線安裝或清除。若來源檔案變更或伺服器不支援續傳，可能需要重新下載。手機上傳中斷時需要重新傳送。

**3.1（25）及後續版本**　開啟播放器後，預設會在非計量網路上背景下載新版。右上角出現已下載提醒時，按「確定」開啟 Android 安裝器，再依系統提示確認。想先看完節目，可按「返回」或等 12 秒，稍後在「播放設定 → 檢查與推送更新」安裝。安裝會中斷播放。更新選單也可以關閉背景下載。

**從 3.0 升級**　從 3.0（版本代碼 24）起，開啟播放器後會自動檢查新版本。看到提示時，進入「我的 → 播放設定 → 檢查與推送更新」下載，核對版本後在系統安裝器確認。也可以在同一選單用手機掃碼推送 APK。

已使用自訂來源的裝置會保留原設定。選「恢復預設更新來源」即可切回本倉庫。早期 3.0（版本代碼 23）可用手機推送覆蓋一次。

[更新清單](https://github.com/y200778453-design/Chengying-TV-Updates/releases/latest/download/update.json) 供播放器讀取。更新包需通過包名、版本與簽章檢查。請保留原應用與設定。
