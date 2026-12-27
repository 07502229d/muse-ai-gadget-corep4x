# Muse AI Gadget — M5Stack CoreP4X Port


> Unofficial community port. Not affiliated with or endorsed by Meta or the Muse team.
A working port of the Muse Gadget SDK to the M5Stack CoreP4X (ESP32-P4 + Stamp-AddOn C6), verified on real hardware on 2026-12-26.

## Status (verified on device)
- Paired successfully; Wi-Fi and WebSocket stay up, BLE advertising stops after pairing.
- Realtime voice call works: Cantonese speech out, microphone in.
- Green Call button at bottom-right; turns red (End) during a call.
- CJK Unifont compiled in for Traditional Chinese / Cantonese characters.
- Firmware 4,001,792 bytes; OTA slot headroom 192,512 bytes (4.59%).
- Heap baseline: internal ~168K free, PSRAM ~28,517K free, no panics.

## Known issues
- Captions may render in Simplified Chinese.
- Avatar is a still image (no animation yet).
- Call quality depends on Wi-Fi signal.

## Contents
- `patches/corep4x-current-full.patch` — full current source patch against the SDK base.
- `patches/tap-avatar-call.patch` — tap-avatar-to-call step only.
- `docs/sd-storage-plan.md` — SD card second-tier storage design (not yet implemented).
- `docs/cjk-font-coverage.md` — Unifont vs Noto Sans TC coverage test.
- `docs/sdk-diff-notes.md` — upstream SDK difference notes.
- `docs/font-comparison.png` — font comparison image.

## Privacy
No tokens, credentials, Wi-Fi details, personal paths, logs, or firmware binaries are included. Build with your own SDK token through the official secure flow; never commit it.

## Next steps
1. SD storage implementation (apps, avatar clips, recordings, cache on card; boot/pairing/token stay internal).
2. Dual-account setting prototype.

## How to apply
Clone the upstream Muse Gadget SDK, then apply the full patch from the SDK root:

```bash
git apply patches/corep4x-current-full.patch
```

The patch touches 30 files: CoreP4X board support, ST7102 display and CST3xx touch components, audio pin fixes, CJK Unifont, realtime voice, and the bottom-right green/red Call button. Configure your own SDK token through the official secure flow before building; do not commit it.

## 繁體中文簡介
本項目將 Muse Gadget SDK 移植到 M5Stack CoreP4X（ESP32-P4 加 Stamp-AddOn C6），已於 2026 年 12 月 26 日在真實硬件上驗證：成功配對、Wi-Fi 與 WebSocket 連線穩定、即時語音通話可用廣東話對答、右下角綠色 Call 掣通話中變紅色 End 收線、CJK Unifont 支援繁體、簡體及廣東話字。字幕偶爾出現簡體，屬雲端文字來源問題，字型本身支援繁體。

## 简体中文简介
本项目将 Muse Gadget SDK 移植到 M5Stack CoreP4X（ESP32-P4 加 Stamp-AddOn C6），已于 2026 年 12 月 26 日在真实硬件上验证：成功配对、Wi-Fi 与 WebSocket 连接稳定、实时语音通话可用广东话对答、右下角绿色 Call 按钮通话中变红色 End 挂断、CJK Unifont 支持繁体、简体及广东话字。字幕偶尔出现简体，属于云端文字来源问题，字体本身支持繁体。
