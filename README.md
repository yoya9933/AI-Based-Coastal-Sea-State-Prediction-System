# 近岸海況預測｜Coastal Sea-State Prediction

近岸海況研究原型。用 Streamlit 探索浮標觀測，並以 LSTM 對照波高、風速等變數的預測與歷史趨勢。航行與現場作業請依官方海象預報、航行規範及現場判斷。

- **本機入口：**`app.py`，見「如何開始」。
- **延伸專案：**[浮標資料分析與航道風險評估 V2](https://github.com/yoya9933/Buoy-data-analysis-V2) 整合資料品質檢查、門檻判讀與模型驗證說明。

## 核心功能

- 探索與視覺化浮標觀測資料。
- 執行 LSTM 時間序列預測，並對照歷史觀測。

## 🛠️ 技術棧 (Technology Stack)

- **前端框架**: [Streamlit](https://streamlit.io/)
- **數據處理**: [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)
- **資料視覺化**: [Plotly](https://plotly.com/python/), [Matplotlib](https://matplotlib.org/), [Windrose](https://github.com/python-windrose/windrose)
- **機器學習/深度學習**: [TensorFlow](https://www.tensorflow.org/), [Scikit-learn](https://scikit-learn.org/), [Prophet](https://facebook.github.io/prophet/)
- **時間序列分析**: [ruptures](https://centre-borelli.github.io/ruptures-docs/), [pmdarima](https://alkaline-ml.com/pmdarima/)

## 🚀 如何開始 (Getting Started)

請依照以下步驟在本機端運行此專案：

1.  **前置需求**
    - 確認已安裝 Python 3.9 ~ Python 3.12。

2.  **建立並啟動虛擬環境**
    - 確認您的作業系統支援 `virtualenv`。
    - 在專案根目錄執行以下指令：

    首先，建立一個虛擬環境來隔離專案的依賴套件：
    ```bash
    python -m venv .venv
    ```

    接著，根據您的作業系統啟動虛擬環境：

    - **Windows (使用 PowerShell):**
      ```powershell
      .venv\Scripts\Activate.ps1
      ```

    - **Windows (使用 Command Prompt):
      ```batch
      .venv\Scripts\activate.bat
      ```

    - **macOS / Linux (使用 bash/zsh):**
      ```bash
      source .venv/bin/activate
      ```

3.  **安裝相依套件**
    ```bash
    pip install -r requirements.txt
    ```

4.  **執行應用程式**
    ```bash
    streamlit run app.py
    ```

5.  開啟您的瀏覽器並前往 `http://localhost:8501`。

## 主要架構概覽

本專案採用模組化的結構設計，將應用程式拆分為設定、主程式、功能頁面與共用工具，以實現高內聚、低耦合的目標。

```
浮標資料航道分析必要/
├── Noto_Sans_TC/           # 專案使用的字體檔案
├── pages/                  # Streamlit 功能頁面模組
│   └── 🌊_LSTM模型預測(beta).py
├── utils/                  # 共用工具模組
│   └── helpers.py          # 輔助函式 (資料讀取、圖表設定等)
├── 資料檔/                 # 專案所需資料
│   ├── 浮標資料/           # 各測站的觀測數據 (CSV)
│   └── 座標CSV/            # 測站地理座標資訊
├── app.py                  # 應用程式主入口 (負責全局設定與導航)
├── config.json             # 專案的核心設定檔
├── requirements.txt        # Python 相依套件列表
└── README.md               # 本文件
```

### 關鍵模組說明

-   `app.py`: 作為應用程式的**主入口**，負責載入全局設定、初始化 Streamlit 環境，並定義側邊欄的導航結構。
-   `pages/`: 此目錄下的每個 `.py` 檔案都對應一個獨立的**功能頁面**。Streamlit 會自動將這些檔案渲染為應用程式的不同分頁。
-   `utils/helpers.py`: 一個**共用工具模組**，封裝了重複使用的函式，如資料載入、數據清理、圖表樣式設定等，確保程式碼的 DRY (Don't Repeat Yourself) 原則。
-   `config.json`: **集中式設定檔**，用於管理專案中的所有可變參數，例如檔案路徑、站點座標、參數單位等。這種設計讓非程式碼的修改變得更加方便，無需更動主要邏輯。

## 📊 功能展示

- **時間序列預測：**以 LSTM 預測數小時至數天的海況，並繪製預測與歷史觀測對照。展示範圍為歷史資料探索與模型輸出。

## 📝 未來展望

-   **模型優化**: 引入更多先進的時間序列預測模型，並提供參數調整介面。
-   **即時資料整合**: 嘗試接入即時浮標資料 API，實現近乎即時的近岸作業風險評估。
-   **使用者自訂分析**: 開放讓使用者上傳自己的數據集進行分析。
-   **警報系統**: 當預測數據超過安全閾值時，自動發送通知。

## 🤝 貢獻 (Contributing)

我們非常歡迎任何形式的貢獻！如果您有任何新功能的建議、發現程式中的錯誤，或是希望優化現有流程，請隨時提出 Issue 或提交 Pull Request。

## 📄 授權 (License)

本專案採用 MIT License 授權。詳情請參閱 `LICENSE` 檔案。
