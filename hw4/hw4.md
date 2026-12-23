# HW4：LED 乒乓球對戰

## 1. 功能概述

本程式用開發板上的 8 顆 LED 表示乒乓球的位置，左右兩位玩家各用一個按鍵發球和擊球。球會在 LED 之間左右移動，球到達自己這一側時，玩家要在限制時間內按下按鍵，否則對手得分。先得到 8 分的一方獲勝。

另外，程式可以用指撥開關調整球速和擊球時間，讓遊戲有不同難度。

| 訊號 | 用途 |
| --- | --- |
| `led_ball[7:0]` | 顯示球的位置；得分時顯示分數 |
| `btn_l` | 左方玩家發球、擊球 |
| `btn_r` | 右方玩家發球、擊球 |
| `rst` | 重置分數和遊戲狀態 |
| `sw_speed[1:0]` | 調整球移動的速度 |
| `sw_hit[1:0]` | 調整球到邊緣後可以等待擊球的時間 |

## 2. 遊戲規則

1. 重置後進入待機狀態。左方先按鍵時，球往右飛；右方先按鍵時，球往左飛。
2. 球到達右端 `LED0` 後，右方玩家要在限制時間內按 `btn_r`；球到達左端 `LED7` 後，左方玩家要在限制時間內按 `btn_l`。
3. 成功擊球後，球往反方向移動。
4. 如果球還沒到邊緣，防守方就先按鍵，視為提早擊球，對手得 1 分。
5. 如果球到邊緣後超過限制時間還沒擊球，也由對手得 1 分。
6. 得分後，LED 會閃爍顯示得分者的分數 2 秒，再由得分者發球。
7. 任一方先得到 8 分時遊戲結束，8 顆 LED 全亮。按下 `rst` 後可以重新開始。

### 難度設定

| 開關 | `00` | `01` | `10` | `11` |
| --- | ---: | ---: | ---: | ---: |
| `sw_speed`：球每移動一格的時間 | 0.50 秒 | 0.25 秒 | 0.15 秒 | 0.08 秒 |
| `sw_hit`：邊緣擊球等待時間 | 1.50 秒 | 1.00 秒 | 0.50 秒 | 0.25 秒 |

## 3. 狀態機

程式用 10 個狀態控制遊戲流程。為了讓流程圖容易閱讀，下圖不使用巢狀分組，只保留狀態和轉移條件。任意狀態下按下 `rst`，都會回到 `S_IDLE`，圖中省略這條重置線。

```mermaid
stateDiagram-v2
    direction TB

    [*] --> S_IDLE : 重置
    S_IDLE : S_IDLE 初始待機

    S_MOVING_RIGHT : S_MOVING_RIGHT 球往右飛
    S_WAIT_RIGHT : S_WAIT_RIGHT 等右方擊球
    S_MOVING_LEFT : S_MOVING_LEFT 球往左飛
    S_WAIT_LEFT : S_WAIT_LEFT 等左方擊球

    S_SCORE_LEFT : S_SCORE_LEFT 左方得分
    S_SCORE_RIGHT : S_SCORE_RIGHT 右方得分
    S_LEFT_WIN : S_LEFT_WIN 等左方發球
    S_RIGHT_WIN : S_RIGHT_WIN 等右方發球
    S_GAME_OVER : S_GAME_OVER 遊戲結束

    S_IDLE --> S_MOVING_RIGHT : 按 btn_l
    S_IDLE --> S_MOVING_LEFT : 按 btn_r

    S_MOVING_RIGHT --> S_WAIT_RIGHT : 到達 LED0
    S_MOVING_RIGHT --> S_SCORE_LEFT : 提早按 btn_r
    S_WAIT_RIGHT --> S_MOVING_LEFT : 按 btn_r
    S_WAIT_RIGHT --> S_SCORE_LEFT : 逾時

    S_MOVING_LEFT --> S_WAIT_LEFT : 到達 LED7
    S_MOVING_LEFT --> S_SCORE_RIGHT : 提早按 btn_l
    S_WAIT_LEFT --> S_MOVING_RIGHT : 按 btn_l
    S_WAIT_LEFT --> S_SCORE_RIGHT : 逾時

    S_SCORE_LEFT --> S_LEFT_WIN : 2 秒後，未滿 8 分
    S_SCORE_LEFT --> S_GAME_OVER : 2 秒後，已滿 8 分
    S_SCORE_RIGHT --> S_RIGHT_WIN : 2 秒後，未滿 8 分
    S_SCORE_RIGHT --> S_GAME_OVER : 2 秒後，已滿 8 分

    S_LEFT_WIN --> S_MOVING_RIGHT : 按 btn_l
    S_RIGHT_WIN --> S_MOVING_LEFT : 按 btn_r
```

| 狀態 | 說明 |
| --- | --- |
| `S_IDLE` | 初始待機，等待任一方發球 |
| `S_MOVING_RIGHT` | 球往右移動；右方提早按鍵時左方得分 |
| `S_WAIT_RIGHT` | 球停在 `LED0`，等待右方擊球 |
| `S_MOVING_LEFT` | 球往左移動；左方提早按鍵時右方得分 |
| `S_WAIT_LEFT` | 球停在 `LED7`，等待左方擊球 |
| `S_SCORE_LEFT` | 左方得分，閃爍顯示左方分數 2 秒 |
| `S_SCORE_RIGHT` | 右方得分，閃爍顯示右方分數 2 秒 |
| `S_LEFT_WIN` | 等待左方重新發球，球停在 `LED7` |
| `S_RIGHT_WIN` | 等待右方重新發球，球停在 `LED0` |
| `S_GAME_OVER` | 有一方得到 8 分，LED 全亮 |

## 4. 程式分工

### 開關設定

`p_sw_setting` 讀取 `sw_speed` 和 `sw_hit`，把它們換成計時器要用的計數上限。系統時脈是 100 MHz，所以等待時間換成計數值的方式是：

$$\text{計數值} = \text{等待秒數} \times 100{,}000{,}000$$

例如球速 0.50 秒就是計數 50,000,000 次。

### 三個計時器

- `p_timer`：控制球移動。計數完成時送出一次 `move_tick`，球才移動一格。
- `p_hit_timer`：球到邊緣後開始計時，用來判斷玩家是否逾時。
- `p_score_timer`：控制得分畫面顯示 2 秒，並每 0.25 秒切換一次 `blink_on`，讓分數閃爍。

每個計時器只在需要的狀態下計數，離開該狀態後就歸零，避免下一次使用時還留著舊數值。

### 狀態機

`p_fsm` 只負責決定目前要進入哪個狀態，例如球到邊緣時進入等待擊球狀態、玩家提早按鍵時進入對手得分狀態。它不直接改變球的位置和分數，這樣比較容易檢查遊戲流程。

### 球的位置

`p_ball_move` 負責更新 `ball_pos`。球往右飛時把位元往右移，往左飛時把位元往左移。例如球在最左邊時是 `"10000000"`，往右移動一格後變成 `"01000000"`。

### 計分

`p_score` 負責增加 `score_l` 或 `score_r`。因為得分畫面會停留 2 秒，如果不做限制，分數會在這段時間一直增加。因此程式用 `scored_flag` 記錄這一回合是否已經加過分，確保每次得分只加 1 分。

### LED 輸出

`p_led_output` 依目前狀態決定 LED 要顯示什麼：

- 一般對打時：顯示球的位置 `ball_pos`
- 得分時：閃爍顯示得分者的分數
- 遊戲結束時：8 顆 LED 全亮

左方分數由 `LED7` 往右累積，例如 3 分顯示 `"11100000"`；右方分數由 `LED0` 往左累積，例如 2 分顯示 `"00000011"`。

## 5. Deom 影片
https://youtu.be/J41zqityJ24
