ESP32 骰仔官方 SDK 新版差異對照報告
日期：2026-12-26
執行：維護者（只研究；冇編譯、冇刷機、冇還原、冇配對、冇掂 token、冇燒 eFuse、冇改設定）
派工來源：維護者 交接檔 20261226_維護者_to_維護者_官方新版差異對照開工.txt（660 bytes，SHA-256 85356e6120112439fb58b26e9858372014c99fddaa1da53b9379f3f3269b44f6）
另讀：20261226_維護者_to_維護者_設計書更新同字型定案.txt（499 bytes，SHA-256 b5e2fa70febfd96fb89928d106d0e38d81be1c47123c786a6fff210ce7dbbdc0）；20261226_骰仔配對候選名單_設計書v144預備.md（3,919 bytes，SHA-256 502540d025dcda9bb28aa855baa890abae63536ba12e489534c6dab5901829f0）

一、版本基準（實算）
- 我哋現行：meta/muse-gadget-sdk commit dfff3ea5e2b97b493b0b6495cb290dd2221662ed（2026-12-20）
- 官方最新（2026-12-26 查）：1c26f96031f60c2d2b5919a69bdad00d8e83db5c（2026-12-25）
- 差異：54 個 commit，305 檔改動，+353,468／-1,767 行（大半係新字型資料檔）
- CoreP4X 官方支援：新版仍然冇。我哋塊 ESP32-P4NRW32X CoreP4X 板級移植仍然要自己維護，升版要重新套 overlay 同回歸測試。
- 配對對象未定（維護者／維護者／M3／M4），本報告唔假設。

二、關 CoreP4X 事（按價值排序）

1. 繁體中文字型 Noto Sans TC（commit 09963075，2026-12-25）— 最重要，要使用者再確認
   - 新增 CONFIG_MUSE_CJK_FONT_NOTO_TC：Noto Sans TC Medium 16px 抗鋸齒，覆蓋 Big5 常用 5,401 字、注音、假名，冇韓文；冷僻字、簡體專用字出方框。約 770 KB flash。
   - 對照今朝字型定案：使用者揀咗 Unifont（約 1.2 MB，覆蓋全部 CJK 統一漢字、1-bit 點陣），唔揀 Noto 簡體集。呢個新選項唔係簡體集，係繁體集，而且細約 430 KB、字形靚啲；代價係冷僻字出方框。
   - 我哋 ota 槽剩約 1.5 MB（Patrick 審計數字）：Unifont 食 1.2 MB 後剩約 0.3 MB；Noto TC 食 770 KB 後剩約 0.73 MB，對之後 WASM apps／animations 空間排位影響大。
   - 建議：字型定案維持定改揀 Noto TC，等使用者拍板，唔好 維護者 自行改。價值高；risk 低（只係覆蓋範圍取捨）；hassle 低（一個 overlay 設定）；批准：編譯、刷機逐次；驗證：繁體字幕實測常用字＋冷僻字方框行為、flash 餘量實算。

2. CJK 同畫面語言一齊畫（commit 3d6b5f11）
   - 字幕同介面語言文字並排顯示修正，連 simulator 測試。關我哋事：中文介面／字幕排版。升版自然包入，唔使獨立做。價值中；risk 低；驗證：中文長句唔重疊。

3. 喚醒詞直接開即時通話（commit 4b17c2b2，opt-in）
   - CONFIG_MUSE_WAKEWORD_STARTS_CALL + CONFIG_MUSE_REALTIME_VOICE：「Hey Muse」開即時語音通話代替語音訊息，Muse 出聲答；通話唔會長過聆聽期，鎖定時唔留訊息。
   - 前提：配對戶口要有即時對話（維護者／維護者 有，M3／M4 未開通）；喚醒詞模型要另外編入，CoreP4X 咪路徑要實測誤觸率同功耗。
   - 價值高（日常陪伴定位）；risk 中（誤觸開咪、私隱）；hassle 中；批准：編譯／刷機逐次，開通與否使用者決定；驗證：誤觸率、通話開關、鎖定行為。次序：配對後先試，唔好未配對加。

4. Apps 出聲（commit 80d085a3 + 85ba4416）
   - WASM apps 可以播音（snd_play／tone），要 manifest 聲明 speaker；Muse 通話／回覆優先，app 聲自動讓路；關機／重啟即停。
   - 我哋 WASM apps 本身未開（guardrail 要 free PSRAM >2 MB，我哋約 30 MiB，唔使調低）。字型優先次序已定，apps 之後先開，升版順便有出聲能力。
   - 價值中；risk 低至中（音頻仲裁複雜）；hassle 中；驗證：番茄鐘類 app 出聲、通話打斷、關機即停。

5. M5Stack Tab5 支援（commit fe07a25a）— 對移植嘅影響
   - Tab5 同係 ESP32-P4 + C6 SDIO + MIPI-DSI，但係 v1.x 硅（360 MHz、PSRAM 200 MHz）、5 吋 720x1280、ES8388、引腳全唔同。我哋 CoreP4X 係 v3.x（400 MHz）。
   - 影響：官方 P4 參考多一塊，C6 SDIO／ESP-Hosted 2.12／NimBLE VHCI 設定寫法可對照；但 Tab5 overlay 唔可以直接用，rev 設定（SELECTS_REV_LESS_V3）更加唔可以抄，抄錯開唔到機。
   - 價值中（參考）；risk：誤抄 rev／引腳高，要逐行對；hassle 低（只參考）。

6. 其他關事細項
   - 觸控撳 Muse 打斷免提回覆（87f00282）：我哋有觸控，價值中，升版包入。
   - Settings > Chat 送去 side chat（1e471744）：對話分流，價值中；要配對先用到。
   - Avatar face 修復（ff2d1248）同本地 pixel pack（e36df9b8）：頭像生命週期 bug 修復＋多幀本地包；我哋頭像同步已開，升版減少黑面／舊圖風險。價值中。
   - Watcher 軟件 AEC（56692288）：SenseCap Watcher 專用 opt-in，我哋 ES7210 本身有硬件 AEC 路徑，唔直接適用；只作參考，唔抄。
   - AI Passport 慳 RAM（88590838、8ac4af05）：ESP32-C3 無 PSRAM 板專用，唔關我哋事。
   - BLE 斷線／配對記憶等細修（c1e974ef 等）：升版包入，低 risk。

三、唔關 CoreP4X 事
- Linux 版約一半 commit（H.264 RTP、Wi-Fi、終端 chat、proxy、musl 等）：桌面／Linux gadget 用，唔影響 ESP32 韌體。
- Waveshare S3-175／S3-18 專屬（43487288、6051960d、0d4b5c0d、31ae8009）、Stack-Chan 頭部／LED（8b788677、93d280c8）、CrowPanel、ESP-Mosaico 韓文 24px（a03e40d1）、opengnd 音量曲線、Bambu Lab skill、Web flasher、BK7258：其他板／工具，唔抄。
- Web flasher 備份／驗證（be8ee12d、0d5efcbf）：我哋已有原廠備份流程，只作概念參考。

四、建議次序（跟已定案：字型優先，TTS／eFuse 押後）
1. 使用者確認字型：Unifont（全覆蓋、1.2 MB）定 Noto TC（繁體常用、770 KB、靚字形）。呢個決定影響 apps／animations 空間。
2. 配對對象定案（等 M3／M4 即時對話開通情況）後，先配對、量 heap 基線、試中文。
3. 升版做獨立一輪：套 overlay、只編譯、交 維護者 QC、使用者批准先刷一次、實機回歸（畫面／觸控／Wi-Fi／喇叭／Mic／中文）。唔好同配對、字型、喚醒詞綁埋一齊改，一次一個變量。
4. 之後先開 WASM apps（連出聲）、animations、喚醒即時通話（opt-in 逐項批准）。
5. TTS provider 同 eFuse 繼續押後，私隱同不可逆決定另傾。

五、未核實
- 新版喺 CoreP4X 未編譯、未實測；升版衝突量要套 overlay 先知。
- Noto TC 770 KB 係官方 Kconfig 講法，我哋分區實佔要編譯先實算到。
- 喚醒詞喺 CoreP4X 嘅誤觸率、功耗未測。
- M3／M4 即時對話開通規則官方未有文件，唔估。

證據：commit 清單檔 20261226_SDK新版commit清單_dfff3ea至1c26f96.txt（54 行）同本報告一齊交 維護者 實檔 QC。
