# Muse AI Gadget — M5Stack CoreP4X 移植版

> 非官方社群移植版，與 Meta 或 Muse 團隊冇任何關聯。

## 繁體中文

本項目將 Muse Gadget SDK 移植到 M5Stack CoreP4X（ESP32-P4 加 Stamp-AddOn C6），已於 2026 年 12 月 26 日在真實硬件上驗證。

### 現況（真機驗證）
- 成功配對，Wi-Fi 與 WebSocket 連線穩定，配對後藍牙停止廣播。
- 即時語音通話可用：廣東話出聲、咪高峰收音。
- 右下角綠色 Call 掣，通話中變紅色 End 收線。
- CJK Unifont 已編譯入韌體，支援繁體、簡體及廣東話字。
- 韌體 4,001,792 字節，OTA 槽剩餘 192,512 字節（4.59%）。
- 記憶體基線：內部約 168K 可用，PSRAM 約 28,517K 可用，無崩潰。

### 已知問題
- 字幕偶爾出現簡體，屬雲端文字來源問題，字型本身支援繁體。
- 頭像為靜態圖，暫無動畫。
- 通話質素受 Wi-Fi 訊號影響。

### 內容
- `patches/corep4x-current-full.patch`：現行完整源碼 patch。
- `patches/tap-avatar-call.patch`：短撳頭像開通話一步。
- `docs/sd-storage-plan.md`：SD 卡第二層儲存設計（未實施）。
- `docs/cjk-font-coverage.md`：Unifont 與 Noto Sans TC 覆蓋測試。
- `docs/sdk-diff-notes.md`：官方 SDK 新版差異筆記。
- `docs/font-comparison.png`：字型對照圖。

### 套用方法
先取得官方 Muse Gadget SDK，再在 SDK 根目錄套用完整 patch：

```bash
git apply patches/corep4x-current-full.patch
```

patch 共改動 30 個檔案：CoreP4X 板級支援、ST7102 顯示與 CST3xx 觸控組件、音頻引腳修正、CJK Unifont、即時語音、右下角綠／紅 Call 掣。編譯前請經官方安全流程設定自己的 SDK token，切勿將 token 提交入倉。

### 私隱
本倉不含 token、憑證、Wi-Fi 資料、個人路徑、log 或韌體二進制檔。

### 下一步
1. SD 儲存實施（apps、頭像影片、錄音、快取放卡；開機、配對、token 留機身）。
2. 雙帳戶設定原型。

## 简体中文

> 非官方社群移植版，与 Meta 或 Muse 团队没有任何关联。

本项目将 Muse Gadget SDK 移植到 M5Stack CoreP4X（ESP32-P4 加 Stamp-AddOn C6），已于 2026 年 12 月 26 日在真实硬件上验证。

### 现况（真机验证）
- 成功配对，Wi-Fi 与 WebSocket 连接稳定，配对后蓝牙停止广播。
- 实时语音通话可用：广东话出声、麦克风收音。
- 右下角绿色 Call 按钮，通话中变红色 End 挂断。
- CJK Unifont 已编译入固件，支持繁体、简体及广东话字。
- 固件 4,001,792 字节，OTA 槽剩余 192,512 字节（4.59%）。
- 内存基线：内部约 168K 可用，PSRAM 约 28,517K 可用，无崩溃。

### 已知问题
- 字幕偶尔出现简体，属于云端文字来源问题，字体本身支持繁体。
- 头像为静态图，暂无动画。
- 通话质量受 Wi-Fi 信号影响。

### 内容
- `patches/corep4x-current-full.patch`：现行完整源码 patch。
- `patches/tap-avatar-call.patch`：短按头像开通话一步。
- `docs/sd-storage-plan.md`：SD 卡第二层存储设计（未实施）。
- `docs/cjk-font-coverage.md`：Unifont 与 Noto Sans TC 覆盖测试。
- `docs/sdk-diff-notes.md`：官方 SDK 新版差异笔记。
- `docs/font-comparison.png`：字体对照图。

### 套用方法
先取得官方 Muse Gadget SDK，再在 SDK 根目录套用完整 patch：

```bash
git apply patches/corep4x-current-full.patch
```

patch 共改动 30 个文件：CoreP4X 板级支持、ST7102 显示与 CST3xx 触控组件、音频引脚修正、CJK Unifont、实时语音、右下角绿／红 Call 按钮。编译前请经官方安全流程设置自己的 SDK token，切勿将 token 提交入仓。

### 隐私
本仓不含 token、凭据、Wi-Fi 资料、个人路径、log 或固件二进制文件。

### 下一步
1. SD 存储实施（apps、头像视频、录音、缓存放卡；开机、配对、token 留机身）。
2. 双账户设置原型。

## English

A working port of the Muse Gadget SDK to the M5Stack CoreP4X (ESP32-P4 + Stamp-AddOn C6), verified on real hardware on 2026-12-26.

### Status (verified on device)
- Paired successfully; Wi-Fi and WebSocket stay up, BLE advertising stops after pairing.
- Realtime voice call works: Cantonese speech out, microphone in.
- Green Call button at bottom-right; turns red (End) during a call.
- CJK Unifont compiled in, supporting Traditional Chinese, Simplified Chinese, and Cantonese characters.
- Firmware 4,001,792 bytes; OTA slot headroom 192,512 bytes (4.59%).
- Heap baseline: internal ~168K free, PSRAM ~28,517K free, no panics.

### Known issues
- Captions may render in Simplified Chinese; the font itself supports Traditional Chinese.
- Avatar is a still image (no animation yet).
- Call quality depends on Wi-Fi signal.

### Contents
- `patches/corep4x-current-full.patch` — full current source patch.
- `patches/tap-avatar-call.patch` — tap-avatar-to-call step only.
- `docs/sd-storage-plan.md` — SD card second-tier storage design (not yet implemented).
- `docs/cjk-font-coverage.md` — Unifont vs Noto Sans TC coverage test.
- `docs/sdk-diff-notes.md` — upstream SDK difference notes.
- `docs/font-comparison.png` — font comparison image.

### How to apply
Clone the upstream Muse Gadget SDK, then apply the full patch from the SDK root:

```bash
git apply patches/corep4x-current-full.patch
```

The patch touches 30 files: CoreP4X board support, ST7102 display and CST3xx touch components, audio pin fixes, CJK Unifont, realtime voice, and the bottom-right green/red Call button. Configure your own SDK token through the official secure flow before building; do not commit it.

### Privacy
No tokens, credentials, Wi-Fi details, personal paths, logs, or firmware binaries are included.

### Next steps
1. SD storage implementation (apps, avatar clips, recordings, cache on card; boot/pairing/token stay internal).
2. Dual-account setting prototype.
