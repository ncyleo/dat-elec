# CHANGELOG · 電學三欄

## 2026-12-11 · 第 16 課：系統 IPO 與運算放大器
- 開放第 16 課 `ipo-opamp`（系統 IPO 與運算放大器）：kind 改 lesson、locked=false、自由選。課文講 IPO、理想運算放大器（虛短／虛斷）、反相、非反相同比較器，加 10 題練習。
- 題庫 version 3 → 4。`questions.json` 同 `app.js` 內嵌 BANK 一齊更新。
- 主圖 `assets/ws_ipo_block.png`。三張運算放大器圖：`ws_opamp_inv.png`（替換舊圖，分母不再壓住說明）、`ws_opamp_noninv.png`、`ws_opamp_comp.png`。
- 第 1–15 課同第 17–21 課題目同圖未改。第 21 課仍然用 `ws_ipo_block.png` 同 `transistor_switch.png`，冇用反相圖。教學冇外連。

## 2026-12-11 · 第 17–21 課：集成電路、微控制器及界面
- 新增第 17–21 課：集成電路 IC（`ic`）、微控制器 MCU（`mcu`）、匯流排（`bus`）、軟件控制與硬接線（`soft-hard`）、界面技術（`interface`）。每課有教學說明同練習。
- 第 1–15 課未改，包括第 15 課摩爾定律。
- `questions.json` 同 `app.js` 內嵌 BANK 一齊更新。教學冇外連。
- 五張總覽圖已放入：`assets/card_ic.png`、`assets/mcu_core.png`、`assets/mcu_bus.png`、`assets/soft_vs_hardwired.png`、`assets/mcu_interface.png`。檔案未齊時會隱藏，唔顯示破圖。
- 右欄再加八張：`ic_discrete_vs_chip.png`、`ic_types.png`、`mcu_embedded.png`、`mcu_memory.png`、`bus_roles.png`、`traffic_soft_hard.png`、`interface_io.png`、`fire_alarm_ipo.png`。練習題改配對應嘅圖，唔再每題重複同一張總覽。
- 第 21 課仍然保留 `assets/ws_ipo_block.png`、`assets/transistor_switch.png`。

## 2026-12-09 · 第 15 課額外教學：摩爾定律
- 電晶體作開關／驅動（`transistor`）右欄同中欄頂部加「教學：摩爾定律」：原題 11(a) 逐步思路同答案。
- 原有開關概念同 8 題練習未改。`questions.json` 同 `app.js` 內嵌 BANK 一齊更新。
- 教學冇外連。

## 2026-10-23 · 去裁圖信用、改校本自製
- 頁腳／`noteZh`／`uiNoteZh`／零件 tips：改為「校本自製示意圖 · DAT」，唔再提及外來教材來源。
- `questions.json` 同 `app.js` 內嵌 BANK：舊裁圖路徑全部改指根目錄自畫／教學卡（`card_*`、`color_code_chart.png`、`formula_card.png`、`step_solve.png`、`led_power.png`、分壓／分流／串並聯／AC·DC 等）。
- 無卡覆蓋嘅三張（喇叭／蜂鳴器／咪、保險絲／開關／繼電器、變壓器）放喺 `assets/symbols/`。
- 刪未用 orphan 色環裁圖；生成腳本改名為 `make_symbol_photo_cards.py`。
- 重打 offline 包（主檔＋ no-edb 別名）。

## 較早
- 零件教學卡 `card_*.png`；右欄定義可附 figure；計數關 materializeLevel 抽數；分壓／分流 multi 輸入。

## 2026-10-23 no-EDB pure symbols
- Rewrote all card_*.png as pure circuit-symbol cards (no photos, ACK=校本自製示意 · DAT)
- Redrew card_color_code.png + assets/symbols/{fuse_switch_relay,speaker_buzzer_mic,transformer}.png
- Text: 符號＋實物 → 電路符號示意; removed 學習資源本節實物圖
