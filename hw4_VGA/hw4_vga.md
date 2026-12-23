# HW4：乒乓球對戰（VGA 顯示版）

## 1. 功能概述

本程式延續 HW4 的 LED 乒乓球遊戲，再把遊戲畫面同步顯示到 640×480 的 VGA 螢幕上。玩家一樣用左右按鍵發球和擊球，先得到 8 分的一方獲勝。

VGA 畫面包含球桌、中央球網、左右球拍、黃色圓球，以及上方兩邊的分數。板上的 8 顆 LED 也會同步顯示球的位置和得分狀態。

| 訊號 | 用途 |
| --- | --- |
| `btn_l`（N15） | 左方玩家發球、擊球 |
| `btn_r`（R18） | 右方玩家發球、擊球 |
| `rst`（P16） | 重置分數和遊戲狀態 |
| `sw_speed[1:0]` | 調整球移動的速度 |
| `sw_hit[1:0]` | 調整球到邊緣後可以等待擊球的時間 |
| `led_ball[7:0]` | 同步顯示球的位置；得分時顯示分數 |
| `hsync`、`vsync` | VGA 水平、垂直同步訊號 |
| `vga_r`、`vga_g`、`vga_b` | VGA 顏色輸出，各 4 bit |

## 2. 遊戲規則與難度

1. 重置後進入待機狀態。左方先按鍵時球往右飛，右方先按鍵時球往左飛。
2. 球到達自己這一側後，玩家要在限制時間內按鍵擊球。
3. 球還沒到邊緣就先按鍵，視為提早擊球，對手得 1 分。
4. 球到邊緣後逾時未擊球，也由對手得 1 分。
5. 得分後會閃爍顯示分數 2 秒，再由得分者發球。
6. 任一方先得到 8 分時遊戲結束，VGA 會把獲勝方的半邊畫面換成亮色，LED 全亮。

| 開關 | `00` | `01` | `10` | `11` |
| --- | ---: | ---: | ---: | ---: |
| `sw_speed`：球每移動一格的時間 | 0.50 秒 | 0.25 秒 | 0.15 秒 | 0.08 秒 |
| `sw_hit`：邊緣擊球等待時間 | 1.50 秒 | 1.00 秒 | 0.50 秒 | 0.25 秒 |

## 3. 狀態機

遊戲流程和 HW4 相同，一樣使用 10 個狀態。VGA 只是把目前狀態和球的位置畫到螢幕上，不另外控制遊戲流程。

下圖不使用巢狀分組，只保留狀態和轉移條件。任意狀態下按下 `rst`，都會回到 `S_IDLE`，圖中省略這條重置線。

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

| 狀態 | 遊戲流程 | VGA 畫面 |
| --- | --- | --- |
| `S_IDLE` | 等待任一方發球 | 顯示球桌、球拍、圓球和 0 分 |
| `S_MOVING_RIGHT` | 球往右移動 | 圓球往右移動 |
| `S_WAIT_RIGHT` | 等待右方擊球 | 右球拍變紅色，提醒右方按鍵 |
| `S_MOVING_LEFT` | 球往左移動 | 圓球往左移動 |
| `S_WAIT_LEFT` | 等待左方擊球 | 左球拍變紅色，提醒左方按鍵 |
| `S_SCORE_LEFT` | 左方得分 | 左上分數和進度格閃爍 2 秒 |
| `S_SCORE_RIGHT` | 右方得分 | 右上分數和進度格閃爍 2 秒 |
| `S_LEFT_WIN` | 等待左方發球 | 圓球停在左球拍前 |
| `S_RIGHT_WIN` | 等待右方發球 | 圓球停在右球拍前 |
| `S_GAME_OVER` | 有一方得到 8 分 | 顯示白色分數，獲勝方半邊換成亮色 |

## 4. 遊戲程式

遊戲部分和 HW4 使用相同的分工：

- `p_sw_setting`：把開關設定換成球速和擊球時間的計數上限。
- `p_timer`：時間到時送出 `move_tick`，讓球移動一格。
- `p_hit_timer`：計算球到邊緣後等待擊球的時間。
- `p_score_timer`：控制得分畫面顯示 2 秒和分數閃爍。
- `p_fsm`：依按鍵、球的位置和計時結果切換遊戲狀態。
- `p_ball_move`：更新 8-bit 球位置 `ball_pos`。
- `p_score`：更新雙方分數，並用 `scored_flag` 避免同一回合重複加分。
- `p_led_output`：決定 LED 顯示球的位置、分數或全亮。

和 HW4 相比，本版在判斷球是否到邊緣時，還會等到下一次 `move_tick` 才進入等待擊球狀態，讓球在邊緣多停留一拍，畫面看起來比較自然。

## 5. VGA 顯示程式

### 掃描時序

`p_vga_sync` 負責產生 VGA 需要的掃描位置和同步訊號。水平方向每行共 800 個像素，垂直方向每張畫面共 525 行，其中可顯示區域是 640×480。

程式用 `pclk_en` 每 4 個 100 MHz 系統時脈更新一次像素位置，等效速度是 25 MHz。`h_cnt` 和 `v_cnt` 分別記錄目前掃描到的水平、垂直位置，再依位置產生 `hsync`、`vsync` 和 `video_on`。

### 球的位置換算

遊戲內部用 8 顆 LED 的位置表示球在哪一格，VGA 畫面則需要圓球中心的 X 座標 `ball_cx`。兩者的對應關係如下：

| LED 位置 | `LED7` | `LED6` | `LED5` | `LED4` | `LED3` | `LED2` | `LED1` | `LED0` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `ball_cx` | 110 | 170 | 230 | 290 | 350 | 410 | 470 | 530 |

也就是球每往右移動一格，VGA 圓球中心就往右移動 60 個像素。

### 畫面繪製

`p_vga_draw` 會依目前掃描到的像素位置，判斷它屬於哪個圖形，再輸出對應顏色。判斷順序如下：

1. 黃色圓球：用圓方程式判斷，半徑 12 個像素。
2. 左右球拍：左球拍平時是青色，右球拍平時是洋紅色；等待該方擊球時變成紅色。
3. 分數：用 `digit_pixel` 函式查 5×7 點陣字型，放大 4 倍顯示 0～8 的數字，旁邊再畫分數進度格。
4. 球桌邊框和中央虛線球網：使用灰色顯示。

如果像素同時符合多個圖形，會用排在前面的圖形顏色。例如圓球移動到球拍前面時，會先畫圓球，不會被球拍蓋住。

在 `video_on = '0'` 的消隱區，RGB 一律輸出黑色。遊戲結束時則改畫白色分數，並把獲勝方半邊畫面換成金黃色或青綠色。

## 6. Deom 影片
https://youtu.be/7GiLBO1fRao
