# AutoCamTracker 專案全模組功能深度剖析

本文件針對 `src/autocamtracker` 下的所有核心模組與檔案進行詳細的功能與職責拆解。專案全面採用了 MVC 模式與多執行緒背景運算架構。

---

## 1. `core` 模組 (核心管線與多執行緒)
此模組負責神經中樞、資料流的串接，以及多執行緒的安全管理。

*   **`pipeline_worker.py` (背景工作執行緒)**：
    *   實作 `TrackingWorker`。負責在獨立的背景執行緒中不斷拉取影片新畫面，確保繁重的 AI 運算不會卡住 UI 介面。
*   **`pipeline_processor.py` (影像處理管線)**：
    *   單幀處理的總管。負責呼叫 YOLO 偵測 $\rightarrow$ 追蹤 $\rightarrow$ ReID 特徵比對 $\rightarrow$ 畫面裁切，將各個獨立的演算法串接成流暢的管線。
*   **`frame_data.py` (單幀資料封裝)**：
    *   定義 `FrameData` 資料結構。負責將背景算完的影像、框線座標、目標狀態安全地打包，傳送回主 UI 執行緒繪製。
*   **`track_shot_plan.py` (追蹤拍攝計畫)**：
    *   負責運算與控制手機雲台 (DockKit) 的拍攝模式（包含 `AI Tracking`、`Fixed Cut` 與陷阱式拍攝 `In/Out Auto`）。
*   **`desktop_state.py` (桌面端狀態暫存)**：
    *   輕量級的狀態管理器，負責記錄當下這部影片中，短期 LID 到長期 GID 的暫存綁定狀態。
*   **`self_test.py` (自我測試指令碼)**：
    *   不啟動 UI 的診斷腳本，用來快速檢驗 YOLO、BotSORT 與 ReID 是否能正常推論。

---

## 2. `tracking` 模組 (身分識別與追蹤大腦)
此模組不處理影像繪製，專注於「這台車是誰？」的短長期身分管理。

*   **`tracker_adapter.py` & `target_tracker.py` (短期追蹤 / LID)**：
    *   將 YOLO 框轉換成帶有緩衝期 (Lost-buffer) 的連續追蹤目標 (LID)。並實作了轉接器，允許掛載外部的 Deep OC-SORT 演算法。
*   **`identity_manager.py` (身分總管)**：
    *   模組的核心控制器。負責處理 LID 與 GID 的綁定、Find GID (找車) 邏輯，以及維護車輛目前的狀態 (Tracking/Lost)。
*   **`reid_embedding.py` (特徵萃取器)**：
    *   封裝 Ultralytics 的 ReID 神經網路。利用批次推論 (Batch Inference) 快速將車輛影像轉換為高維度的特徵向量。
*   **`feature_gallery.py` (特徵圖庫)**：
    *   利用餘弦相似度 (Cosine Similarity) 進行特徵比對，判定身分；同時過濾品質不佳的車輛裁切畫面。
*   **`auto_feature_sampler.py` (自動特徵採樣員)**：
    *   在背景自動幫目標車輛拍照。內建嚴格的「防污染機制」，確保抓進資料庫的特徵真的是同一台車，並提供多樣的採樣嚴格度模式。
*   **`vehicle_identity_store.py` (資料庫管理員)**：
    *   操作 SQLite，將 GID 以及其特徵資料永久寫入硬碟。
*   **`detection_store.py` (偵測狀態暫存)**：
    *   維護當下畫面所有車輛的邊界框，協助系統判斷使用者的滑鼠點擊落在哪台車上。

---

## 3. `vision` 模組 (電腦視覺與畫面處理)
負責取得影像來源、找尋物體，以及產生視覺上好看的特寫畫面。

*   **`detector.py` (影像讀取與 YOLO 偵測)**：
    *   支援讀取 Webcam、影片檔、YouTube 等網路網址、以及 iPhone 串流。
    *   載入 YOLO 模型並執行推論，找出畫面中的車輛。
*   **`reframer.py` (數位變焦與構圖)**：
    *   根據使用者選定的目標車輛，將原始畫面進行裁切與放大 (Digital Zoom)，計算出永遠將車輛維持在畫面中心的「After 視角」。
*   **`scene_cut.py` (鏡頭切換偵測)**：
    *   透過影像差異分析，判斷影片是否發生「切分鏡」。一旦發生切鏡，就會自動阻斷自動特徵採樣，避免將不同場景的車輛誤認為同一台。

---

## 4. `ui` 模組 (使用者介面)
全面採用 MVC 與 Mixin 解耦設計，負責接收操作與繪製畫面。

*   **`app.py` (主應用 Controller)**：
    *   啟動 Tkinter 的進入點，繼承所有 Mixin 的功能。
*   **`mixins/ui_builder.py` (UI 排版與繪圖引擎)**：
    *   負責所有按鈕、選單的 Grid 排版。
    *   最重要的是，它使用 `tk.Canvas` 的雙重緩衝更新機制來繪製 Before/After 畫面，徹底消除了高頻閃爍 (Screen Tearing) 問題。
*   **`mixins/commands.py` (事件處理與邏輯)**：
    *   處理所有按鈕的點擊事件（如 Start、Add GID、Link BBox）以及熱鍵綁定。
*   **`mixins/identity_panel.py` (右側資料庫面板)**：
    *   負責維護畫面右側的 Vehicle Database 樹狀列表。實作了滑鼠移過去會彈出「第一張特徵大頭照」的 hover 預覽功能。
*   **`mixins/video_pipeline.py` (管線同步控制)**：
    *   負責控制 `TrackingWorker` 的啟動與暫停。它會定期檢查資料佇列，把最新的 `FrameData` 拿出來交給 UI 繪製。

---

## 5. `server` 模組 (外部通訊)
*   **`websocket_server.py` (WebSocket 伺服器)**：
    *   負責開起 Port (預設 8765) 等待 iOS 裝置連線。它不僅接收手機高速傳來的 JPEG 影像，也會將桌機算出來的追蹤指令 (Pan/Tilt) 回傳給手機，從而控制 iPhone 內建的 DockKit 雲台系統進行物理追蹤。

---

## 6. `main.py` (系統入口)
*   **`main.py`**：
    *   啟動點。程式碼極短，單純用來初始化環境變數、建立 `App` 實體並啟動 Tkinter 主迴圈 (Mainloop)。
