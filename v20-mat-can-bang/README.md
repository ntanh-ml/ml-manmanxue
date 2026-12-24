# EP19 不平衡資料圖解：精確率、召回率、F1，警報門檻怎麼設？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v20-mat-can-bang/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 答案是「1」的情況很少時，準確率還能相信嗎？

衛生福利部的資料：113 年有 133,137 位新生兒做聽力篩檢，發現 779 位聽力損失兒童（約 0.59%）。一個不管是誰都說「聽力正常」的「模型」，準確率是 99.4%，卻一個聽損兒都沒有找到。（篩檢本身是用儀器量測，這裡只借用比例。）

**題目。** 沿用 EP05 的焚化爐模擬器（程式一字不差），把廠內自訂的高警戒值設成 40 ppm（示意值；法規是 CO 一小時動平均低於 100 ppm）：預測接下來一小時的 CO 平均會不會超過 40 ppm。超過的時間在訓練資料裡約 3.3%。訓練、驗證、測試各用好幾段 20 天的模擬資料，因為超過的比例在不同時段之間差很多。

**結果（在這組模擬資料裡）。** 驗證集上，全部猜「不會超過」的準確率是 96.1%；EP05 的邏輯斯迴歸、門檻 0.5，準確率 96.3%，召回率只有 31.7%。把門檻調到 F1 最高的 0.23，召回率升到 62.3%，精確率從 52.7% 降到 38.8%，準確率反而掉到 94.7%。ROC 曲線下面積 0.95，精確率–召回率曲線下面積只有 0.46（亂猜約 0.04）。類別權重讓門檻 0.5 的召回率變成 93.3%、精確率 17.7%，但兩個模型的排序幾乎一樣（等級相關 0.9995）。鎖定設定後，全新的 120 天測試集只評估一次：超過的比例只有 1.9%，門檻 0.23 抓到 46%，門檻 0.5 只抓到 18%。

<a id="english"></a>
## English: when the positive class is rare

Taiwan's Ministry of Health and Welfare reports 133,137 newborns screened for hearing in 2024 (ROC year 113), with 779 children found to have hearing loss (about 0.59%). A "model" that calls every baby "normal" is 99.4% accurate and finds none of them. (Screening uses instruments, not machine learning; only the ratio is borrowed.)

Using the same simulated incinerator as EP05 (code unchanged), the label is whether next hour's average CO exceeds an in-house alert level of 40 ppm (illustrative; the legal limit is a 1-hour average below 100 ppm). Positives are about 3% of minutes. On the validation set, predicting "no" for everything gives 96.1% accuracy; logistic regression at threshold 0.5 gives 96.3% accuracy but only 31.7% recall. The best-F1 threshold (0.23) raises recall to 62.3% while precision falls from 52.7% to 38.8% and accuracy falls to 94.7%. ROC AUC is 0.95 while the area under the precision–recall curve is only 0.46 (random ≈ 0.04). Class weighting mostly shifts the threshold (rank correlation 0.9995). After locking the setup, a fresh 120-day test set is scored once: positives are only 1.9%; threshold 0.23 catches 46%, threshold 0.5 catches 18%.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 模擬資料、全部猜 0、邏輯斯迴歸（牛頓法）、F1、精確率–召回率曲線、ROC、類別權重；只用驗證集挑門檻，測試集只評一次。只需要 NumPy、Matplotlib，CPU 約 1 分鐘 |
| `data/v20.json` | notebook 匯出、給影片動畫使用的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**。Incinerator data are simulated.
來源：衛生福利部新聞稿（113 年新生兒聽力篩檢）https://www.mohw.gov.tw/cp-16-85326-1.html ；Saito T., Rehmsmeier M. The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets. *PLoS ONE* 10(3): e0118432 (2015)。本文與影片腳本由 AI 協助整理，內容經作者查證。
Text drafted with AI assistance and checked by the author.
