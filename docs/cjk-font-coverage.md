ESP32 骰仔字型覆蓋測試與穩定推薦
日期：2026-12-26
執行：維護者（離線測試；冇編譯、冇刷機、冇改設定、冇配對、冇掂 token、冇燒 eFuse）
使用者指示：揀最穩定嗰個，唔好淨睇靚。

結論（明確推薦）：Unifont（CONFIG_MUSE_CJK_FONT，現行 SDK 已有）
理由一句：Noto Sans TC 缺香港廣東話核心口語字，而且要升 SDK 先有；Unifont 覆蓋最闊、唔使升版，代價係食多約 430 KB flash 同字形係 1-bit 點陣冇咁靚。

一、字集同大小來源（核實）
1. Unifont：現行 commit dfff3ea 內 esp32/components/muse/fonts/muse_font_cjk_16.c（源檔 10,315,972 bytes），GNU Unifont 16.0.04，16x16 1-bit。
   生成範圍（gen_cjk_font.sh 原文）：U+3000-30FF、U+4E00-9FFF（全部 CJK 統一漢字）、U+FF00-FFEF、U+1100-11FF、U+3130-318F、U+AC00-D7AF（韓文）。
   實算 glyph 數 33,024（解析 C 檔 glyph_dsc 33,025 項含 id0 佔位），bitmap 陣列實算 965,373 bytes；官方 Kconfig/README 講約 1.2 MB flash（含 cmap/dsc）。
2. Noto Sans TC：官方新版 commit 09963075 新增，gen_cjk_noto_tc_font.sh 原文核實：Noto Sans TC Medium 2.004，16px 4bpp 抗鋸齒，字集 = Big5 常用字第一級 5,401 字（腳本以 Big5 編碼表實算 assert 5401，今次複算一致）+ U+3000-312F（標點、假名、注音）+ U+FF00-FFEF。總字集實算 5,945 個碼位。官方 Kconfig 講約 770 KB flash。我哋現行 commit 冇呢個選項，要升到新版先有。

二、樣本缺字實算（不重複字計，ASCII 不計）
樣本類別 | 不重複字 | Unifont 缺 | Noto TC 缺
香港繁體常用 | 85 | 0 | 0
廣東話口語字 | 81 | 17 | 45
工程詞彙 | 102 | 0 | 0
人名地名 | 88 | 0 | 1（埗）
冷僻罕用字 | 32 | 4 | 23
標點全形假名注音 | 78 | 38 | 4
簡體專用字 | 48 | 0 | 25
韓文 | 25 | 0 | 25

關鍵缺字明細：
- Noto TC 廣東話缺 45/81，包括核心字：嘅咗喺冇嚟啲嘢佢哋咁噉嗰乜瞓睇諗攞畀嚿嚡冧掂啱喎啫嘞啵吓。即係日常廣東話字幕句句出方框，唔係冷僻問題。
- Unifont 廣東話缺 17/81，全部係擴展區罕字（𠮶𡃁𠺢𠻹𠵱𠵿𡁻𢫏𣗥𤓓𥄫𦧲𧨾𨋢𨳊𩶘）加 㗎；核心口語字全部有。
- Unifont 唯一明顯輸嘅係注音（ㄅ-ㄦ 全缺，Noto 有）；香港用唔著注音。
- 兩者都缺擴展 B 區罕字，呢點邊個都解決唔到，字幕遇到照出方框。

三、穩定四維評估
1. 覆蓋缺字：Unifont 勝。繁體常用、工程、人名地名、簡體、韓文全覆蓋；Noto TC 廣東話核心字大面積缺失，對香港用戶係功能性缺陷。
2. 官方整合成熟度：Unifont 勝。現行 commit 已內置、Kconfig 選項成熟、e-paper 板都只用佢；Noto TC 係 2026-12-25 先加入嘅新選項，未經我哋編譯實測。
3. 空間餘量：Noto TC 勝。約 770 KB 對約 1.2 MB，差約 430 KB。ota 槽字型前剩約 1.5 MB（Patrick 審計數字，未編譯實算）：Unifont 後剩約 0.3 MB，之後 WASM apps/animations 空間緊；Noto 後剩約 0.73 MB。呢個係 Unifont 唯一實質代價，要接受字型優先、apps 之後再排空間。
4. 升版風險：Unifont 勝。用佢唔使升 SDK；用 Noto TC 要升 54 個 commit、重新套 CoreP4X overlay、全套回歸測試，一次過引入多個變量，違反一次一個變量原則。

四、推薦同下一步（等使用者拍板，唔自行實施）
- 揀 Unifont，維持今朝定案。穩定行先之下，覆蓋同免升版壓過靚字形同 430 KB 空間。
- 之後獨立一輪：開 CONFIG_MUSE_CJK_FONT 只編譯，實算 flash 餘量，交 維護者 QC，使用者批准先刷一次，實機驗繁體/廣東話字幕。
- 若日後 apps/animations 空間成為優先，再重估 Noto TC 或升版，唔好而家為慳空間犧牲廣東話覆蓋。

證據檔：20261226_ESP32骰仔_字型對照圖.png（16px cell x3 放大；U 行係 Unifont 真 bitmap，N 行係本地 Noto Sans CJK TC 同尺寸渲染示意，紅框=缺字；Noto 行字形係示意，實際 4bpp 效果以編譯後實機為準）。
