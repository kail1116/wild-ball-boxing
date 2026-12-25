# 真人野球拳 — 素材位置與新角色匯入規範

本文件記錄遊戲所有靜態／動態 CG 的存放位置、命名規則與匯入格式，供之後新增人物時依此準備素材與匯入。

---

## 1. 目錄結構總覽

`C:\Users\kail1\OneDrive\桌面\TEST\真人野球拳\`

| 位置 | 內容 |
|---|---|
| `真人野球拳.html` | 遊戲本體（約 14MB）。**所有素材都以 base64 內嵌在裡面**：圖片＝JPEG data URI、影片＝mp4 data URI（無音軌、CRF 31）。 |
| `image\` | 來源靜態圖（PNG，1280×720）。命名：`<角色>_01..08.png`、`<角色>準備動作01..07.png`。 |
| `video\` | 來源影片（mp4、H.264、**已去音軌**、864×480）。命名：`<角色>01..07.mp4`、`<角色>脫01..07.mp4`。 |
| `CG_extract\` | 舊版從 HTML 反抽取出來的素材（fy／xk 早期 clips、strip、poster），僅供參考，遊戲目前不使用。 |
| `*.py` | 歷史匯入／補丁腳本（見第 6 節）。 |

> 注意：`image\`、`video\` 是「來源檔」；遊戲實際播放的是 HTML 內嵌的 base64 版本。新增人物時兩邊都要有（來源檔存檔、內嵌版上線）。

---

## 2. 小右（xk）的 CG 實際擺放位置

### 靜態 CG（圖）
- **來源檔**：`image\小右準備動作01.png` ～ `小右準備動作07.png`（1280×720）。
- **遊戲內嵌位置**（HTML 內 `GIRLS.xk` 區塊，約 389–395 行附近，錨點字串 `GIRLS.xk.stills =`）：
  - `GIRLS.xk.poster` ＝ 準備動作01（轉 JPEG 內嵌）。
  - `GIRLS.xk.stills[0..6]` ＝ `[poster, 準備動作02 … 準備動作07]`（七階段待機 CG，全部轉 JPEG 內嵌）。
- 另一組 `image\小右_01.png` ～ `小右_08.png` **目前沒有內嵌進遊戲**（屬影片生成用的素材圖）。

### 動態 CG（影片）
| 來源檔 | 遊戲內嵌欄位 | 用途 |
|---|---|---|
| `video\小右01.mp4` | `GIRLS.xk.clips[0]`（rock／paper／scissors 三者共用同一支） | 第 1 層（L0）對決 |
| `video\小右02.mp4` ～ `小右07.mp4` | `GIRLS.xk.clips[1..6]` | L1–L6 對決（撥放速度由 `clipRate` 控制，xk＝1.4 倍） |
| `video\小右脫01.mp4` ～ `小右脫06.mp4` | `GIRLS.xk.winCG[0..5]` | L0–L5 勝利脫衣 CG（1 倍速播完整段） |
| `video\小右脫07.mp4` | `GIRLS.xk.finale` | 第七層獲勝＝她認輸的 finale CG（1 倍速播完整段） |

- 內嵌位置：HTML 內 `GIRLS.xk = {` 區塊（約 338–402 行附近，錨點字串 `GIRLS.xk.winCG =`、`GIRLS.xk.finale =`）。
- 現況：小右（xk）、緋月（fy）、小葵（sk）皆已內嵌 `winCG[0..5]` 與 `finale`（緋月、小葵依 §4／§5 流程匯入；小葵對決片直接內嵌來源檔、脫片去音軌＋CRF31 後內嵌）。尚无 winCG／finale 的人物 victory 時改用 `strip[layer]`、最終認輸改用 `strip[6]` 佔位（見第 3 節的缺漏補位規則）。

---

## 3. 新增人物的命名規範（與現有慣例一致）

假设角色代號為 `<id>`（英文小寫，如 `xx`），顯示名稱為 `<角色>`：

| 檔案（放進 `image\` 或 `video\`） | 對應遊戲欄位 | 説明 |
|---|---|---|
| `<角色>準備動作01.png` | `poster` ＋ `stills[0]` | 选人卡片封面＋第 1 階段待機圖 |
| `<角色>準備動作02.png` ～ `07.png` | `stills[1..6]` | L1–L6 待機圖（七階段照順序） |
| `<角色>01.mp4` ～ `07.mp4` | `clips[0..6]` | 七層對決影片；同層三個手勢可共用同一支（xk 慣例） |
| `<角色>脫01.mp4` ～ `脫06.mp4` | `winCG[0..5]` | L0–L5 勝利脫衣 CG |
| `<角色>脫07.mp4` | `finale` | 第七層獲勝的認輸 CG |
| `<角色>_01.png` ～ `_08.png`（选用） | 不內嵌 | 僅當素材圖存放，遊戲不使用 |

**缺漏自動補位規則**（HTML 內建，不必手写補丁）：
- `clips`／`strip` 缺某層時，自動用較低層的素材補滿七層。
- 勝利時若無 `winCG[layer]`，改播 `strip[layer]`。
- 認輸時若無 `finale`，改播 `strip[6]`。
- 因此**最小完整組**＝準備動作01–07（圖）＋ 01–07（對決片）；要有「勝利脫衣＋認輸」完整體驗則再加 脫01–07。

---

## 4. 匯入格式規格

### 圖片
- 內嵌格式：**JPEG**，1280×720（與現有內嵌圖一致）。
- 來源檔放 `image\`（PNG 亦可，匯入時轉 JPEG）。
- 轉換範例：`ffmpeg -i <角色>準備動作01.png -q:v 3 out.jpg` 或以 Pillow 轉存。

### 影片
- 內嵌格式：**mp4（H.264）、無音軌、CRF 31**；現有來源片解析度為 **864×480**，請維持一致。
- 來源檔放 `video\`。
- 轉換範例（去音軌＋CRF 31）：
  ```
  ffmpeg -i 來源.mp4 -an -c:v libx264 -crf 31 -preset medium 輸出.mp4
  ```
  （`-an`＝去音軌；`-crf 31`＝質量設定。目前 `video\` 內所有檔已符合「僅影像串流」。）
- 現況（已統一規範化）：HTML 內嵌 **45 支影片全部 CRF 31、21 張圖全部 JPEG**。`GIRLS.xk`／`GIRLS.fy` 的舊內嵌 clips（CRF 26）與 strip 佔位片屬死重（clips 被 `XY01_CLIP`／`XY_DUEL`／`FY_DUEL` 覆蓋、strip 被 winCG／finale 蓋過），已刪除改留 `clips:{}, strip:{}`，由補位迴圈與覆蓋迴圈自動補滿；新角色匯入時仍照本表準備。

---

## 5. 匯入流程（給agent／下次執行用）

1. 將新角色的圖、檔依第 3 節命名放進 `image\`、`video\`，並依第 4 節轉成規格格式。
2. 將每張圖／每支影片做 base64，組出 `GIRLS.<id>` 物件後插入 HTML 的 `GIRLS` 定義區（錨點：`GIRLS.xk = {` 之前或 `GIRLS.sk` 之後皆可；七層補位迴圈與 `finaleOf` 会自动生效）：
   - 必要欄位：`id`、`name`、`tag`、`focusRate`、`poster`、`clips[0..6]`（每層 `{rock, paper, scissors}`）。
   - 選填欄位：`clipRate`（各層撥放倍速）、`strip`（勝利／認輸佔位片）、`stills[0..6]`、`winCG[0..5]`、`finale`、`peekMs`（按集中後預覽她下一手的顯示毫秒數，預設 2000；小右 2000／緋月 1700／小葵 1400）、`bio`（選人卡片上的背景介紹一句）。
   - 卡片文案現況：tag＝小右「清純大學生 · 偶爾使壞」／緋月「精明主管 · 眼光銳利」／小葵「運動員 · 迅速敏捷」；集中率 5%／10%／15%；七層列舉已自卡片移除（LAYERS 仍供對決提示使用）。
3. **不需要改其他程式碼**：选人卡片由 `renderCards()` 自動從 `GIRLS` 的 key 生成；補位迴圈、`finaleOf`、勝利／認輸分支都会自動讀新欄位。
4. 驗證：
   - 用 regex 抽出兩個 `<script>` 塊寫暫檔，以 `node --check` 確認語法。
   - （可選）headless Edge 跑一輪强制胜利流程，確認無 hang、CG 播完整段。
5. HTML 約 14MB、含多條超長 base64 行：**勿整檔重寫**，用 patch 腳本或带精确 context 的定点編輯。

---

## 6. 參考腳本（資料夾內既有）

| 腳本 | 用途 |
|---|---|
| `extract_cg.py` | 從 HTML 反抽取內嵌的 poster／clips／strip 到 `CG_extract\`（核对用）。 |
| `patch_card.py` | 示例：用 Python 把圖片 base64 補丁進 HTML（poster）。 |
| `patch_idle_still.py` | 示例：補丁七階段待機圖（stills）。 |
| `patch_round_clip.py` | 示例：把 `video\小右01.mp4` base64 內嵌成對決 clips。 |

新角色匯入可直接仿照 `patch_*.py` 的寫法（讀檔→base64→錨點替換→寫回）。