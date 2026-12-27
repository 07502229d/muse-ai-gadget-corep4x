ESP32 骰仔第一條腿：SD 儲存方案研究
日期：2026-12-26
裝置：M5Stack CoreP4X（ESP32-P4NRW32X v3.2，16MB Flash，32MB PSRAM，Stamp-AddOn C6）
範圍：只出方案。冇改分區、冇編譯、冇刷機、冇擦 NVS、冇掂 token／配對、冇燒 eFuse。
背景：使用者 2026-12-26 晚定暫時保留現版，先做第一條腿（SD 儲存），儲存空間唔夠係主因。

一、現行空間實數（PC 編譯樹唯讀查核）
1. 現行已刷版編譯目錄：<local-path>
   muse-gadget.bin = 4,001,792 bytes（2026-12-26 23:23:56，右下角 Call 掣版）。
2. 分區表：CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions_muse.csv"，表在 0x10000。
   nvs 0x11000 大小 0xC000（48KB）；otadata 0x1D000 8KB；phy_init 0x1F000 4KB；
   ota_0 0x20000 4MB；ota_1 0x420000 4MB；prod_data/prod_bak 各 4KB；
   apps（LittleFS）0x830000 2MB；files（LittleFS）0xA30000 4MB；
   mg_queue 0xE30000 0x1D0000（1.8125MB）。尾端 0x1000000，即 16MB 用盡，冇未分配空間。
3. OTA 槽餘量：4,194,304 - 4,001,792 = 192,512 bytes（4.59%）。呢個係最緊嘅瓶頸：
   之後任何新功能程式碼（SD 掛載、WASM apps、動畫、字幕改版）都要喺呢 192KB 入面，
   或者先騰空 app 槽。SD 卡解決「資料」空間，唔直接解決「程式碼」空間，兩樣要分開睇。
4. 現行開關：CONFIG_MUSE_CJK_FONT=y（Unifont，bitmap 約 965KB 喺 app 入面）、
   CONFIG_MUSE_AVATAR_SYNC=y、CONFIG_MUSE_REALTIME_VOICE=y、CONFIG_MUSE_VOICE_SESSION=y；
   CONFIG_MUSE_WASM_APPS 未開、CONFIG_MUSE_AVATAR_ANIMATIONS 未開。
   即係 apps 2MB + files 4MB 分區已經喺表入面，但 apps 功能未啟用；
   files 分區現時主要俾頭像快取用（/files/.muse-avatar-v1/a.dat、b.dat、metadata.dat，
   avatar_sync.c:256-259；motion pack 同 pixel 檔亦預定放同一目錄）。
5. mg_queue 1.8125MB 係 BLE 離線 clip 佇列（partitions_muse.csv 註解：約 4.2 分鐘 SBC
   或 7.9 分鐘 LC3），唔係會議錄音空間。會議錄音現時未有實作。

二、SDK SD 支援現況（源碼查核，commit dfff3ea 現行版）
1. SDK 已有 SD 先例：reTerminal Sticky（board_reterminal_sticky.c，CONFIG_MUSE_STICKY_SD，
   預設關）。做法：SDSPI、掛 /sdcard、format_if_mount_failed=false（永不格式化）、
   max_files=4、card-detect 腳輪詢、拔卡 unmount、掛唔到 5 秒後重試。
   Kconfig 註明「Nothing in the firmware reads the card yet」，即係掛載骨架有，消費者未有。
2. muse component 已經 link fatfs + esp_driver_sdspi + sdmmc（components/muse/CMakeLists.txt，
   註解講明 requirements 喺 Kconfig 之前解析，唔可以跟開關），即係驅動程式庫已經喺
   連結範圍，新增 SD 掛載程式碼增量預計細；但實際增量未量度，要編譯先知（見風險 1）。
3. CoreP4X 硬件（M5Stack 官方文件 docs.m5stack.com/en/arduino/corep4x/microsd）：
   microSD 用 1-bit SPI：SCK GPIO10、MOSI GPIO7、MISO GPIO8、CS GPIO50；
   卡槽供電 3V3_L3B，由 M5IOE1 IO12 控制。我哋 board 檔已經有 IOE_L3B_EN（PIN_12）
   並喺開機時著咗（board_m5stack_corep4x.c:99、548），即係 SD 供電 rail 現時已開，
   唔使新加電源序列；但要核實著 rail 同掛卡之間嘅延遲夠唔夠。
   注意 GPIO7/8/10 同時係 M-Bus MOSI/MISO/SCK，插擴充板時可能衝突（見風險 6）。
4. 檔案系統：現行 sdkconfig 有 FATFS（LFN heap、codepage 437、sector 4096），
   未見 exFAT 開關。即係第一版按 FAT32 設計（單檔上限 4GB，錄音分段本身要做，
   唔構成問題）；大卡（>32GB）出廠多數 exFAT，要格式化做 FAT32 先用得，
   呢點要喺用家指引寫明，唔可以假設插卡即用。
5. C6 Wi-Fi 用 SDIO slot 1（GPIO43-48），同 SD 卡 SPI 腳完全分開，冇總線衝突。
   ESP-Hosted 例程入面 SDMMC slot 0 嗰套係 P4 Dev Board 嘅接法，唔適用 CoreP4X
   （CoreP4X 卡槽係 SPI 接線，唔係 SDMMC），唔好照抄。

三、設計方案（唔改分區表，SD 做第二層儲存）
原則：機身 Flash 保留開機、配對、token、NVS、現行頭像同細 apps，冇卡都要正常運作；
SD 只放「大、可重建、或者本身就應該可攜」嘅資料。分區表一格都唔郁，
OTA 兼容同回退底完全不受影響。

1. 掛載層（board 層新增，仿 Sticky 先例）
   - 新增 CONFIG_MUSE_COREP4X_SD（預設關，逐輪批准先開），SDSPI：CS50/MOSI7/MISO8/CLK10，
     先以 20MHz 起步（Sticky 先例值），實測穩定先考慮加。
   - 掛 /sdcard，format_if_mount_failed=false，永不自動格式化；掛唔到只 log，唔阻開機。
   - CoreP4X 未核實有 card-detect 腳：第一版用「開機試掛 + Settings 手動重新掛載 +
     寫入失敗即標記離線」代替 detect 輪詢；拔卡後所有 SD 消費者要收到離線事件即停寫。
   - 目錄佈局（全部喺一個根目錄，方便備份同清除）：
     /sdcard/MUSE/apps/、/sdcard/MUSE/avatar/、/sdcard/MUSE/recordings/、
     /sdcard/MUSE/cache/、/sdcard/MUSE/logs/，加 /sdcard/MUSE/manifest.json
     （格式版本、裝置綁定雜湊、配額、最後寫入時間）。檔名用 ASCII，
     避開 FAT codepage 437 對中文檔名嘅問題；顯示名放 manifest 入面。

2. Apps（WASM）
   - 現況：muse_apps_store 硬編碼 /apps、/files 兩個 LittleFS 分區同 esp_littlefs_info，
     搬 SD 要改 store 抽象，唔係改個路徑咁簡單。
   - 建議分層：catalog 索引同細 app 留機身 apps 2MB（冇卡都開到 launcher）；
     大 app 本體（.wasm）同 assets 放 SD，執行前讀入 PSRAM（每 app 預算 2MB，
     guardrail 要 free PSRAM >2MB，我哋約 30MB，足夠），載入前驗 manifest 入面嘅
     SHA-256，驗唔過唔執行。SD 上嘅 app 一律當不可信輸入，權限 manifest 照舊。
   - 次序：先開 WASM 用機身分區驗證功能同量度程式碼增量，之後先加 SD 後端；
     唔好兩樣一齊上，出事分唔清邊層。

3. Avatar（頭像／動畫）
   - 現行靜態頭像快取留 /files（開機即有樣，冇卡唔受影響），a/b 雙緩衝 + CRC +
     binding 檢查嘅機制已經喺 avatar_cache.c，唔使改。
   - 動畫 clip／表情 pack 放 SD /MUSE/avatar/，沿用 motion.dat 嘅 tmp+rename 寫法；
     冇卡或者 pack 損壞就退回靜態頭像，唔好黑屏。
   - Unifont 字型暫時唔搬 SD：字型係開機同字幕必需，搬走會令冇卡時中文變方框；
     若日後 app 槽真係爆，先評估「字型放 SD、載入 PSRAM、機身留細字集做後備」，
     嗰陣要獨立一輪量度同實測，唔好同 SD 第一版捆綁。

4. 錄音（會議紀錄方向嘅前置）
   - SD 係錄音主儲存：分段寫入（建議每段 5 分鐘一個檔，檔名含日期時間序號），
     每段寫完 fsync 先開下一段，index 檔記錄段序、時長、雜湊；斷電／拔卡最多失最後一段。
   - 容量實算：16kHz 16-bit mono WAV = 115.2MB/小時，3 小時會議 345.6MB；
     Opus 32kbps = 14.4MB/小時。機身 mg_queue 1.8125MB 連 1 分鐘 WAV 都唔夠，
     所以長錄音必須 SD，呢點冇替代方案；編碼揀 WAV（簡單、後處理易）定 Opus
     （細 8 倍、要編碼器程式碼空間）等會議紀錄嗰路開工先定，SD 佈局兩者都容得落。
   - 錄音係敏感資料：SD 可拔走即係可攜帶外洩，加密與否、原音去留、上雲批准
     跟返既定邊界，SD 方案唔預先決定，唔好因為「放 SD 方便」就放寬。

5. 快取同 log
   - /MUSE/cache/ 做 LRU 快取（圖片、字幕、TTS 片段等可重建資料），設配額
     （建議唔過卡容量 10% 或 512MB，取細者），滿咗刪最舊，唔好逼爆錄音空間。
   - /MUSE/logs/ 放診斷 log 輪替檔，方便日後查問題唔使插串口；log 唔可以含 token。
   - 永遠唔放 SD：SDK token、device token、Wi-Fi 密碼、NVS 內容、私鑰。
     呢啲留機身，SD 遺失唔應該等於帳戶外洩。

6. Owner 轉換／清除
   - 現行 owner_data 會 wipe apps/files/mg_queue 分區。SD 上嘅 MUSE 目錄要納入同一
     清除流程（或者明確標示「SD 資料唔跟機身清除，要人手刪」俾用家揀），
     唔可以出現換 owner 之後舊資料仲喺卡上面俾新 owner 讀到嘅情況。
     雙帳戶（第二條腿）若實施，SD 目錄要按帳戶分開或者綁定，呢點要同第二條腿一齊設計。

四、風險同未核實事項
1. 程式碼空間：OTA 餘 192,512 bytes。SD 掛載 + 目錄管理 + 消費者程式碼增量未量度；
   WASM 開啟嘅增量亦未量度（之前空間預算表已註明唔承諾入到）。兩樣加埋好可能爆槽。
   對策：每步先只編譯量度，爆槽先傾騰空（例如字型、測試碼、未用功能），唔好估。
2. 卡本身未核實：使用者張 microSD 容量、格式（FAT32/exFAT）、速度等級未確認；
   里程碑 0 驗過原廠韌體錄入 SD 正常，但我哋韌體未試過掛卡。
3. 拔卡／斷電寫入中：FAT 冇 journal，寫入中拔卡可損壞檔案系統。
   對策：分段 + fsync + tmp/rename + manifest 雜湊，損壞時只失一段、唔好成卡報廢；
   永不自動格式化，掛唔到就提示用家喺電腦檢查。
4. SPI 速度：1-bit SPI 理論遠慢過 SDMMC。錄音寫入（WAV 32KB/s）同 app 載入
   （MB 級）都應該夠，但未實測；動畫 clip 即時串流讀取要實測先知順唔順，
   唔順就預載入 PSRAM 先播。
5. 供電同相容：L3B rail 已著，但唔同卡嘅啟動電流同延遲唔同，掛卡失敗要重試
   兼 log 原因，唔好一試唔得就當冇卡。電池供電時 SD 寫入電流要另計（電池未定案）。
6. M-Bus 衝突：GPIO7/8/10 同 M-Bus SPI 共用，日後插擴充板（例如 StackChan）
   要核實會唔會同 SD 搶總線，CS 分開都唔保證時序冇問題。
7. 安全：SD 明文可讀，app 本體驗雜湊、錄音按敏感資料處理、token 永不落卡（見上）。
   卡俾人換咗入面啲檔，韌體要當全部不可信，manifest 綁定雜湊對唔上就唔用。
8. 壽命：快取同 log 高頻寫入會磨卡，用配額、輪替同減少 fsync 頻率控制；
   錄音同 app 屬低頻，唔係主要磨損源。

五、建議次序（每步逐次批准，唔自動延續）
第 0 步（今次）：方案研究完成，交 維護者 review，使用者拍板先行下一步。
第 1 步：只編譯量度——加 SD 掛載骨架（預設關嘅 Kconfig + board 掛載碼），
        量度 bin 增量同 OTA 餘量，唔刷機。
第 2 步：刷機實測掛卡——插使用者張卡，驗掛載、讀寫、拔卡、重插、冇卡開機，
        log 留底；唔掂分區同 NVS。
第 3 步：錄音分段寫 SD 原型（合成音源先，唔接真會議），驗斷電恢復。
第 4 步：WASM apps 先用機身分區開通量度，之後先加 SD 後端。
第 5 步：avatar 動畫 pack 放 SD（等表情動畫嗰邊解凍先做）。
每步完成交 維護者 QC，先申請下一步批准。

六、結論
SD 方案可行而且唔使改分區：SDK 有掛載先例、驅動已連結、硬件腳位同供電 rail
都已核實、目錄分層可以令冇卡時照常運作。真正嘅瓶頸唔係 SD 本身，
係 OTA 槽只剩 192,512 bytes 程式碼空間，同埋卡格式／拔卡損壞呢啲實測事項。
建議按上面次序，先編譯量度，先至刷機試卡。
