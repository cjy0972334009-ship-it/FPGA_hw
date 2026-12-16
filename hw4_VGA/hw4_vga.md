# HW4：雙人乒乓球對戰系統（VGA 顯示延伸版）

## 1. 程式簡介

本專案為基於 FPGA 開發板（系統時脈 $100\text{ MHz}$）的 ** VGA＋LED 同步乒乓球對戰系統（`hw4_vga_pingpong`）**。系統延續基礎版的「控制器與資料路徑解耦（Controller-Datapath Decoupling）」設計，將原本的 8 顆 LED 球桌同步擴充至 **$640 \times 480\text{ @ }60\text{ Hz}$ VGA 彩色螢幕** 呈現，讓玩家在對戰時能同時觀看板載 LED 指示燈與大螢幕上的動態球桌畫面。

### 核心硬體規格與功能

* **雙輸出同步顯示**：

  * **VGA 彩色畫面輸出**：以 $640 \times 480\text{ @ }60\text{ Hz}$（4-bit RGB）繪製完整球桌框線、中央虛線球網、左右兩側全高球拍、黃色圓形乒乓球，以及螢幕上方雙方的 **$5 \times 7$ 點陣大數字比分（$0 \sim 8$）＋得分進度方塊列**。

  * **板載 LED 同步顯示 (`led_ball[7:0]`)**：即時同步顯示當前球位，並在得分時閃爍顯示累積分數進度條。

* **玩家操作與動態難度調整**：

  * `btn_l` (N15) / `btn_r` (R18)：左、右方玩家發球與揮拍按鍵。

  * `rst` (P16)：高電位觸發系統重置，比分歸零並回到初始待機狀態。

  * `sw_speed[1:0]`：即時切換 4 段球體飛行速度（$0.50\text{ s}$ / $0.25\text{ s}$ / $0.15\text{ s}$ / $0.08\text{ s}$ 每格）。

  * `sw_hit[1:0]`：即時切換 4 段邊緣揮拍反應時間上限（$1.50\text{ s}$ / $1.00\text{ s}$ / $0.50\text{ s}$ / $0.25\text{ s}$）。

* **進階遊戲規則與視覺提示**：

  * **提早揮拍犯規**：球尚未抵達邊界前若防守方提前按下按鍵，立即判對手得分。

  * **球拍紅燈警戒**：球進入邊緣等待狀態（`S_WAIT_LEFT` / `S_WAIT_RIGHT`）時，VGA 螢幕上的對應球拍會由原本的青色／洋紅色變為**亮紅色**，提示玩家立即揮拍。

  * **8 分制終局畫面**：任一方累積達 **8 分** 即進入 `S_GAME_OVER`，VGA 螢幕將獲勝方半場染上金黃色或青綠色並保留雙方白色大數字比分，板載 8 顆 LED 全亮。

---

## 2. 狀態機介紹 (FSM)

主狀態機（`p_fsm`）包含 **10 個完整遊戲狀態**，採左右半場對稱分流結構，清楚呈現發球、對打反彈、提早揮拍犯規、逾時漏接與 8 分終局的狀態轉移邏輯：

```mermaid
stateDiagram-v2
    direction LR

    [*] --> S_IDLE : rst = '1'

    state "初始待機" as S_IDLE
    state "球往右飛\n(進攻右方)" as Right_Attack {
        state "向右移動" as S_MOVING_RIGHT
        state "等待右方擊球" as S_WAIT_RIGHT

        S_MOVING_RIGHT --> S_WAIT_RIGHT : 球抵達 LED0
        S_MOVING_RIGHT --> S_SCORE_LEFT : 提早按 btn_r
        S_WAIT_RIGHT --> S_SCORE_LEFT : 逾時未擊球
    }

    state "球往左飛\n(進攻左方)" as Left_Attack {
        state "向左移動" as S_MOVING_LEFT
        state "等待左方擊球" as S_WAIT_LEFT

        S_MOVING_LEFT --> S_WAIT_LEFT : 球抵達 LED7
        S_MOVING_LEFT --> S_SCORE_RIGHT : 提早按 btn_l
        S_WAIT_LEFT --> S_SCORE_RIGHT : 逾時未擊球
    }

    state "得分結算" as Score_Phase {
        state "左方得分" as S_SCORE_LEFT
        state "右方得分" as S_SCORE_RIGHT
        state "左方重新發球" as S_LEFT_WIN
        state "右方重新發球" as S_RIGHT_WIN

        S_SCORE_LEFT --> S_LEFT_WIN : 2秒後且 score_l < 8
        S_SCORE_RIGHT --> S_RIGHT_WIN : 2秒後且 score_r < 8
    }

    state "遊戲結束" as S_GAME_OVER

    %% 初始發球
    S_IDLE --> S_MOVING_RIGHT : btn_l = '1'
    S_IDLE --> S_MOVING_LEFT : btn_r = '1'

    %% 成功回擊
    S_WAIT_RIGHT --> S_MOVING_LEFT : btn_r = '1'
    S_WAIT_LEFT --> S_MOVING_RIGHT : btn_l = '1'

    %% 重新發球
    S_LEFT_WIN --> S_MOVING_RIGHT : btn_l = '1'
    S_RIGHT_WIN --> S_MOVING_LEFT : btn_r = '1'

    %% 達到8分，遊戲結束
    S_SCORE_LEFT --> S_GAME_OVER : 2秒後且 score_l = 8
    S_SCORE_RIGHT --> S_GAME_OVER : 2秒後且 score_r = 8

    S_GAME_OVER --> [*]

    %% 狀態配色
    classDef idle fill:#DCEBFF,stroke:#2874C8,color:#17365D,stroke-width:2px
    classDef moving fill:#D9F2E6,stroke:#26945E,color:#145A32,stroke-width:2px
    classDef waiting fill:#FFF1C9,stroke:#D69E20,color:#765400,stroke-width:2px
    classDef scoring fill:#FADBD8,stroke:#CB4335,color:#78281F,stroke-width:2px
    classDef serving fill:#E8DAEF,stroke:#884EA0,color:#512E5F,stroke-width:2px
    classDef ending fill:#D5D8DC,stroke:#566573,color:#273746,stroke-width:2px

    class S_IDLE idle
    class S_MOVING_RIGHT,S_MOVING_LEFT moving
    class S_WAIT_RIGHT,S_WAIT_LEFT waiting
    class S_SCORE_LEFT,S_SCORE_RIGHT scoring
    class S_LEFT_WIN,S_RIGHT_WIN serving
    class S_GAME_OVER ending
```

> **註**：任意狀態下只要按下 `rst = '1'` 皆會非同步重置回到 `S_IDLE`（為保持圖面簡潔，省略全域重置回頭線）。

### 狀態定義總覽表

| 狀態名稱 | 功能說明 | LED 狀態 | VGA 螢幕畫面狀態 |
| :--- | :--- | :--- | :--- |
| **`S_IDLE`** | 開機或重置後的初始待機狀態 | 球預設停在 `LED7` (`"10000000"`) | 顯示完整球桌、雙拍、黃球與 `0` 比分 |
| **`S_MOVING_RIGHT`** | 球正在往右方飛行 | 依 `sw_speed` 節拍向右移位 | 黃色圓球依序向右移動；若提前按 `btn_r` 判犯規 |
| **`S_MOVING_LEFT`** | 球正在往左方飛行 | 依 `sw_speed` 節拍向左移位 | 黃色圓球依序向左移動；若提前按 `btn_l` 判犯規 |
| **`S_WAIT_RIGHT`** | 球已達 `LED0`，開啟右方擊球窗 | 停在最右側 `LED0` (`"00000001"`) | 右側球拍轉為**亮紅色**警示，等待 `btn_r` |
| **`S_WAIT_LEFT`** | 球已達 `LED7`，開啟左方擊球窗 | 停在最左側 `LED7` (`"10000000"`) | 左側球拍轉為**亮紅色**警示，等待 `btn_l` |
| **`S_SCORE_LEFT`** | 右方漏接或犯規，左方得分展示 | 閃爍左方累積比分條 $2\text{ s}$ | 左上角綠色大數字與進度方塊閃爍 $2\text{ s}$ |
| **`S_SCORE_RIGHT`** | 左方漏接或犯規，右方得分展示 | 閃爍右方累積比分條 $2\text{ s}$ | 右上角藍色大數字與進度方塊閃爍 $2\text{ s}$ |
| **`S_LEFT_WIN`** | 得分展示結束，等待左方發球 | 球歸位至 `LED7` (`"10000000"`) | 球拍恢復青色，黃球停於左拍前等待 `btn_l` |
| **`S_RIGHT_WIN`** | 得分展示結束，等待右方發球 | 球歸位至 `LED0` (`"00000001"`) | 球拍恢復洋紅色，黃球停於右拍前等待 `btn_r` |
| **`S_GAME_OVER`** | 任一方累積達 8 分，比賽結束 | 8 顆 LED 全亮 (`"11111111"`) | 保留雙方白色大數字，獲勝方半場亮起金黃／青綠底色 |

---

## 3. 程式介紹（詳細解析）

本設計將遊戲邏輯與 VGA 顯示引擎嚴格切分為 **11 個獨立運作的區塊**，確保控制訊號、資料路徑與像素掃描互不衝突：

### (1) 動態難度設定多工器 (`p_sw_setting`)

純組合邏輯區塊，即時讀取指撥開關 `sw_speed` 與 `sw_hit`，動態決定計時器上限值（以 $100\text{ MHz}$ 時脈、週期 $10\text{ ns}$ 計算）：

* **球速檔位 (`sw_speed[1:0]`)**：`"00"` 為 $0.50\text{ s}$、`"01"` 為 $0.25\text{ s}$、`"10"` 為 $0.15\text{ s}$、`"11"` 為 $0.08\text{ s}$ 每格。

* **揮拍時間檔位 (`sw_hit[1:0]`)**：`"00"` 為 $1.50\text{ s}$、`"01"` 為 $1.00\text{ s}$、`"10"` 為 $0.50\text{ s}$、`"11"` 為 $0.25\text{ s}$。

### (2) 多重時基計時器群 (`p_timer`, `p_hit_timer`, `p_score_timer`)

* **`p_timer`**：在飛行狀態下依 `tick_max_val` 產生單一週期移動脈衝 `move_tick`。

* **`p_hit_timer`**：在邊緣等待狀態下遞增 `hit_cnt`，逾時即判定漏接。

* **`p_score_timer`**：在得分狀態下控制 $2\text{ s}$ 總展示時間（`SCORE_TIME_MAX`）與每 $0.25\text{ s}$ 翻轉一次的閃爍訊號 `blink_on`（供 LED 與 VGA 比分同步閃爍）。

### (3) 遊戲主狀態機控制器 (`p_fsm`)

* 僅負責更新 `current_state`，不直接修改球位或分數。

* **邊緣對齊與犯規判定**：在 `S_MOVING_RIGHT` 中，需同時滿足 `move_tick = '1'` 且 `ball_pos = "00000001"` 才轉入 `S_WAIT_RIGHT`，確保球在最右格停留完整一拍後才進入揮拍窗；若球還在飛行途中就偵測到 `btn_r = '1'`，則立即轉入 `S_SCORE_LEFT` 判提早揮拍犯規（`S_MOVING_LEFT` 亦對稱處理）。

### (4) 球位移資料路徑 (`p_ball_move`)

* 系統中唯一寫入 `ball_pos` 暫存器的區塊，負責開局發球定位、得分後歸位，以及收到 `move_tick = '1'` 時執行邏輯右移（`'0' & ball_pos(7 downto 1)`）或邏輯左移（`ball_pos(6 downto 0) & '0'`）。

### (5) 防連加計分與 LED 累積進度輸出 (`p_score`, `p_score_left`, `p_score_right`, `p_led_output`)

* 透過 `scored_flag` 旗標鎖定單回合僅加 1 分，避免在 $2\text{ s}$ 得分狀態內重複累加。

* 將 `score_l` 與 `score_r` 轉碼為雙向累積進度條，並由 `p_led_output` 依據目前狀態多工輸出至實體 `led_ball`。

### (6) VGA $640 \times 480\text{ @ }60\text{ Hz}$ 時序產生器 (`p_vga_sync`)

* 利用 2-bit 計數器 `clk_cnt` 將 $100\text{ MHz}$ 系統時脈除 4，產生 $25\text{ MHz}$ 像素致能訊號 `pclk_en`。

* 驅動水平計數器 `h_cnt`（$0 \sim 799$）與垂直計數器 `v_cnt`（$0 \sim 524$），依標準 VGA 時序產生負脈衝 `hsync`、`vsync` 與可視區致能訊號 `video_on`。

### (7) 8 顆 LED 球位至 VGA 座標映射表

* 組合邏輯查表將 8-bit 獨熱碼 `ball_pos` 精準映射到 VGA 螢幕水平中心座標 `ball_cx`（由最左 `LED7` 的 $X = 110$ 遞增至最右 `LED0` 的 $X = 530$，每格間距 $60\text{ px}$），實現板載 LED 與螢幕圓球位置的零延遲同步。

### (8) VGA 畫面繪製與點陣字型引擎 (`digit_pixel` 函式 & `p_vga_draw`)

* **`digit_pixel` 點陣查表函式**：內建數字 $0 \sim 8$ 的 $5 \times 7$ 位元點陣字型，在繪圖時放大 4 倍（佔 $20 \times 28\text{ px}$），直接於左上角（$X: 50 \sim 69$）與右上角（$X: 570 \sim 589$）渲染清晰大數字比分。

* **圖層優先順序繪製 (`p_vga_draw`)**：在 `video_on = '1'` 期間，依序判定像素歸屬並決定 4-bit RGB 輸出色彩：

  1. **黃色圓球 (`is_ball`)**：以圓方程式 $(h\_cnt - ball\_cx)^2 + (v\_cnt - 250)^2 \le 12^2$ 繪製半徑 $12\text{ px}$ 實心圓。

  2. **左右全高球拍 (`is_paddle_l`, `is_paddle_r`)**：填滿球桌上下邊界之間（$Y: 80 \sim 419$），平時顯示青色／洋紅色，進入等待揮拍狀態時變為**亮紅色**。

  3. **大數字比分與得分進度方塊 (`is_num_l/r`, `is_bar_l/r`)**：在分數旁同步繪製最多 8 格進度方塊，並於得分狀態結合 `blink_on` 產生閃爍效果。

  4. **球桌邊框與中央虛線球網 (`is_net`)**：以灰色線條繪製上下邊界（$Y = 76 \sim 79$ 與 $420 \sim 423$）及中央虛線。
