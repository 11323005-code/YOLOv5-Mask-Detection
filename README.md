# YOLOv5 口罩偵測模型訓練（YOLOv5-Mask-Detection）

- **學號**：11323005 劉威成 11325032 湯景淳
- **課程作業**：人工智慧實作 — 基於 YOLOv5 之即時口罩偵測

## 專案簡介
本專案使用 **Google Colab (Tesla T4 GPU)** 搭配 **YOLOv5** 目標偵測演算法，訓練一個能夠自動辨識影像中人物是否配戴口罩的深度學習模型。

## 檔案說明
- `mask_detection.ipynb`：完整訓練與測試推論之 Colab 程式碼筆記本
- `best.pt`：訓練完成之最佳模型權重檔
- `results.png`：模型訓練過程之 Loss 與 mAP 準確率變化曲線
- `confusion_matrix.png`：模型驗證集混淆矩陣
- `detect_result.jpg`：實際測試影像偵測結果

## 實驗結果展示

### 1. 訓練曲線圖（Training Results）
![Training Results](results.png)

### 2. 混淆矩陣（Confusion Matrix）
![Confusion Matrix](confusion_matrix.png)

### 3. 口罩偵測測試結果（Detection Result）
![Detection Result](detect_result.jpg)
