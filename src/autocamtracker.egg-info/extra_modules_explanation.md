# AutoCamTracker 附加模組深度剖析 (iOS 與 Model)

本文件針對專案目錄下的 `ios` 與 `code/model` 這兩個外部附屬區塊進行詳細的功能與職責拆解。

---

## 1. `ios` 模組 (iPhone DockKit 雲台控制與相機端)
這個資料夾存放的是一個**獨立的 iOS App 專案 (`DockKitTester`)**，它是專為 AutoCamTracker V1.61 開發的行動端外掛程式。

當您想使用真實的硬體雲台（例如 Insta360 Flow 2 Pro）來進行物理追蹤時，這個 App 扮演了極為重要的角色：

*   **相機串流發送 (Camera Streaming)**：
    *   App 內部實作了 WebSocket Client，會主動連線到桌機端 (Mac/PC) 預設的 8765 Port。
    *   連線後，會以最高 15 FPS 的幀率，將 iPhone 的相機畫面打包成 JPEG 格式，透過 Wi-Fi 或 USB-C 網路連續傳送給桌機進行 YOLO 辨識。
*   **DockKit 馬達控制 (Motor Control)**：
    *   它是利用 Apple 原生的 **DockKit** 框架來控制雲台，**不依賴任何廠牌的私有 SDK**。
    *   當 App 啟動時，它會強行關閉系統內建的人物追蹤 (System Tracking)，進入「手動模式 (Manual Mode)」。
    *   接著，它會接收桌機端傳來的 `TrackingCommand` (包含 Pan/Tilt 的方向與速度 JSON 訊號)，並轉化為雲台馬達的角速度 (`setAngularVelocity`) 來追蹤車輛。
*   **安全與防呆機制**：
    *   內建 Dead Zone (死區)、平滑化 (Smoothing) 與速度上限保護。
    *   只要網路斷線、收到無效訊息、目標遺失 (Target Lost) 或超過 500 毫秒沒有收到桌機的控制訊號，App 就會立刻下達 `STOP` 指令，確保雲台不會失控狂轉。

---

## 2. `code/model` 模組 (AI 模型權重與演算法)
這個資料夾是專案的「大腦知識庫」，存放了所有預先訓練好的神經網路權重檔案，以及外部引入的演算法原始碼。

### 絕對必須保留的檔案
*   **`yolo26s.pt`**：
    *   專案預設使用的車輛偵測 (Object Detection) 神經網路權重。負責在畫面上把車子框出來。
*   **`yolo26s-reid.onnx`**：
    *   身分識別 (ReID) 神經網路權重。當系統需要比對「這台車是不是剛剛那台車」時，就會呼叫這個模型把車子轉換為特徵向量。
    *   **注意**：BotSORT 追蹤器的設定檔中寫死了這個檔案的絕對路徑，若將其刪除會導致追蹤系統崩潰。
*   **`Deep-OC-SORT-main/` (資料夾)**：
    *   這是一個外部的追蹤演算法開源專案。
    *   為了讓 UI 提供「切換追蹤演算法」的功能，專案實作了一個轉接器動態載入這個資料夾。若保留此資料夾，才能確保您在介面上切換成 `deepocsort` 時能正常運作。

### 選擇性保留 / 可刪除的檔案
*   **`yolo26n.pt`, `yolo26m.pt`, `yolo26l.pt`**：
    *   這些是不同大小（nano, medium, large）的 YOLO 模型。如果您確定只會用到效能與準確度最平衡的 `yolo26s.pt` (small)，這些檔案可以全數刪除以節省硬碟空間。
*   **`BoT-SORT-main/` (資料夾)**：
    *   **完全可刪除**。這是開發初期留下的演算法參考與訓練用框架 (包含 `fast_reid`)。
    *   目前的專案程式碼已經完全改用 `ultralytics` 內建的 BotSORT 函式庫，因此這個資料夾中的任何程式碼**都不會被主程式呼叫到**，可安全移除。
