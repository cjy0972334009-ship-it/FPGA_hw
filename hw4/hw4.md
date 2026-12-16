# HW4：LED 乒乓球對戰系統（動態調速與揮拍判定版）

## 1. 程式簡介

本專案為基於 FPGA 開發板（系統時脈 $100\text{ MHz}$）的** LED 乒乓球對戰系統（Ping Pong）**。系統利用板載 8 顆 LED（`led_ball[7:0]`）模擬乒乓球在球桌上的左右飛行軌跡，兩位玩家分別透過左右按鍵（`btn_l` / `btn_r`）進行發球與揮拍回擊。

相較於基礎版本，本程式額外整合了**指撥開關動態難度調整**（支援 4 段球速與 4 段揮拍反應時間窗）以及**提早揮拍犯規判定**，並具備得分進度條閃爍特效與 8 分制終局判定，完整呈現硬體數位邏輯設計中的「控制器與資料路徑解耦（Controller-Datapath Decoupling）」架構。

### 核心硬體規格與功能
* **球桌顯示 (`led_ball[7:0]`)**：8 顆 LED 燈珠，最左側為 `LED7`（`"10000000"`），最右側為 `LED0`（`"00000001"`）。
* **玩家操作介面**：
  * `btn_l`：左方玩家發球與擊球鍵。
  * `btn_r`：右方玩家發球與擊球鍵。
  * `rst`：高電位觸發系統重置，比分歸零並回到初始待機狀態。
* **指撥開關難度設定**：
  * `sw_speed[1:0]`（SW1, SW0）：即時切換 4 段球體移動速度（$0.50\text{ s}$ / $0.25\text{ s}$ / $0.15\text{ s}$ / $0.08\text{ s}$ 每格）。
  * `sw_hit[1:0]`（SW3, SW2）：即時切換 4 段邊緣揮拍反應時間上限（$1.50\text{ s}$ / $1.00\text{ s}$ / $0.50\text{ s}$ / $0.25\text{ s}$）。
* **遊戲規則與特效**：
  * **提早按犯規**：球尚在飛行途中（尚未抵達邊緣）若防守方提前按下擊球鍵，直接判對手得分。
  * **得分與終局**：漏接或犯規時對手得 1 分，LED 顯示得分者累積比分條並以 $0.25\text{ s}$ 週期閃爍 $2\text{ s}$；任一方率先累積達 **8 分** 即進入 `S_GAME_OVER` 全亮結束畫面。

---

## 2. 狀態機介紹 (FSM)

本系統的主狀態機（`p_fsm`）共定義了 **10 個獨立狀態**，精準掌控開局發球、飛行移動、提早揮拍犯規、邊緣反應等待、得分閃爍動畫與終局流程：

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

### 狀態定義總覽表

| 狀態名稱 | 功能說明 | 球位 / LED 畫面狀態 |
| :--- | :--- | :--- |
| **`S_IDLE`** | 開機或重置後的初始待機狀態 | 球預設停在最左側 `LED7` (`"10000000"`) |
| **`S_MOVING_RIGHT`** | 球正在往右方飛行 | 依 `sw_speed` 設定之節拍向右移位；若提前按 `btn_r` 判左方得分 |
| **`S_MOVING_LEFT`** | 球正在往左方飛行 | 依 `sw_speed` 設定之節拍向左移位；若提前按 `btn_l` 判右方得分 |
| **`S_WAIT_RIGHT`** | 球已達 `LED0`，等待右方玩家揮拍 | 啟動 `sw_hit` 設定之倒數計時窗，及時按下則反彈向左 |
| **`S_WAIT_LEFT`** | 球已達 `LED7`，等待左方玩家揮拍 | 啟動 `sw_hit` 設定之倒數計時窗，及時按下則反彈向右 |
| **`S_SCORE_LEFT`** | 右方漏接或犯規，左方得分展示 | 左方分數 +1，LED 顯示左方累積比分條並閃爍 $2\text{ s}$ |
| **`S_SCORE_RIGHT`** | 左方漏接或犯規，右方得分展示 | 右方分數 +1，LED 顯示右方累積比分條並閃爍 $2\text{ s}$ |
| **`S_LEFT_WIN`** | 得分展示結束，等待左方重新發球 | 球自動歸位至 `LED7` (`"10000000"`) |
| **`S_RIGHT_WIN`** | 得分展示結束，等待右方重新發球 | 球自動歸位至 `LED0` (`"00000001"`) |
| **`S_GAME_OVER`** | 任一方累積達 8 分，比賽結束 | 8 顆 LED 全亮 (`"11111111"`)，等待按下 `rst` 重置 |

---

## 3. 程式介紹（詳細解析）

為避免多個 `process` 同時驅動同一訊號（Multi-driver 合成衝突）並提升電路可讀性，本設計將系統嚴格切分為 **10 個獨立運作的區塊**，實現控制器與資料路徑完全解耦：

### (1) 動態難度設定多工器 (`p_sw_setting`)
此為純組合邏輯 `process`，即時監聽指撥開關 `sw_speed` 與 `sw_hit`，動態更新計時器上限值（以 $100\text{ MHz}$ 時脈、週期 $10\text{ ns}$ 計算）：

* **球速檔位 (`sw_speed[1:0]`)**：
  * `"00"`：$50,000,000\text{ clk} = 0.50\text{ s}$ / 格（慢速）
  * `"01"`：$25,000,000\text{ clk} = 0.25\text{ s}$ / 格（中速）
  * `"10"`：$15,000,000\text{ clk} = 0.15\text{ s}$ / 格（快速）
  * `"11"`：$8,000,000\text{ clk} = 0.08\text{ s}$ / 格（極快）
* **回擊等待時間檔位 (`sw_hit[1:0]`)**：
  * `"00"`：$150,000,000\text{ clk} = 1.50\text{ s}$（寬鬆）
  * `"01"`：$100,000,000\text{ clk} = 1.00\text{ s}$（標準）
  * `"10"`：$50,000,000\text{ clk} = 0.50\text{ s}$（困難）
  * `"11"`：$25,000,000\text{ clk} = 0.25\text{ s}$（極限）

### (2) 多重時基計時器群 (`p_timer`, `p_hit_timer`, `p_score_timer`)
從 $100\text{ MHz}$ 系統時脈衍生出三組獨立計時器，並採用**狀態致能（State-Gated）**設計，僅在特定狀態下計數，非相關狀態立即歸零以節省動態功耗：
1. **球速移動計時器 (`p_timer`)**：僅在 `S_MOVING_LEFT` 或 `S_MOVING_RIGHT` 狀態計數，每達 `tick_max_val - 1` 輸出單一週期脈衝 `move_tick <= '1'`。
2. **擊球等待計時器 (`p_hit_timer`)**：僅在 `S_WAIT_RIGHT` 或 `S_WAIT_LEFT` 狀態遞增 `hit_cnt`，一旦計滿 `hit_max_val` 即觸發逾時漏接判定。
3. **得分閃爍計時器 (`p_score_timer`)**：在 `S_SCORE_LEFT` 或 `S_SCORE_RIGHT` 狀態下，同步計算總展示時間 `score_time_cnt`（$200,000,000\text{ clk} = 2\text{ s}$）與閃爍除頻 `blink_cnt`（每 $25,000,000\text{ clk} = 0.25\text{ s}$ 翻轉一次 `blink_on`）。

### (3) 有限狀態機控制器 (`p_fsm`)
* 作為遊戲邏輯大腦，僅負責更新 `current_state`，**絕不直接修改 `ball_pos` 或分數暫存器**。
* **邊界與犯規雙重檢查**：在 `S_MOVING_RIGHT` 中，優先檢查球是否已到達 `"00000001"` 轉入 `S_WAIT_RIGHT`；若尚未到達邊界卻偵測到 `btn_r = '1'`，則立即轉入 `S_SCORE_LEFT` 判定右方提前揮拍犯規（`S_MOVING_LEFT` 亦同）。

### (4) 球位移資料路徑 (`p_ball_move`)
* 系統中唯一有權寫入 `ball_pos` 暫存器的區塊。
* **發球與歸位**：處於 `S_IDLE`（若僅按右鍵則置於 `"00000001"`，否則預設 `"10000000"`）、`S_SCORE_LEFT`、`S_LEFT_WIN` 或 `S_WAIT_LEFT` 時將球固定於最左端 `"10000000"`；處於右側對應狀態時則固定於最右端 `"00000001"`。
* **位元平移運算**：收到 `move_tick = '1'` 且尚未觸底時，向右飛行執行邏輯右移 `'0' & ball_pos(7 downto 1)`，向左飛行執行邏輯左移 `ball_pos(6 downto 0) & '0'`。

### (5) 防連加計分單元 (`p_score`)
* **單次加分鎖定機制 (`scored_flag`)**：由於系統會停留在 `S_SCORE_LEFT` 或 `S_SCORE_RIGHT` 長達 $2\text{ s}$（$2 \times 10^8$ 個時脈週期），程式利用 `scored_flag` 確保在進入得分狀態的第一個時脈將 `score_l` 或 `score_r` 加 1 後，立刻將旗標立起（`'1'`），直到離開得分狀態才將旗標清除為 `'0'`，徹底避免分數在單回合內暴衝的硬體常見錯誤。

### (6) 累積式 LED 計分轉碼與輸出多工器 (`p_score_left`, `p_score_right`, `p_led_output`)
* **雙向累積進度條**：`p_score_left` 將左方分數由 `LED7` 往 `LED0` 方向點亮（例如 3 分為 `"11100000"`）；`p_score_right` 則將右方分數由 `LED0` 往 `LED7` 方向點亮（例如 2 分為 `"00000011"`），視覺上呈現雙方從各自陣地向中央推進的比分氣勢。
* **最終畫面多工 (`p_led_output`)**：
  * `S_SCORE_LEFT` / `S_SCORE_RIGHT`：結合 `blink_on` 訊號交替輸出累積比分圖案與全滅 `"00000000"`，達成閃爍報分效果。
  * `S_GAME_OVER`：輸出 `"11111111"` 全亮燈號。
  * 其餘狀態：直接輸出 `ball_pos` 顯示乒乓球即時位置。
