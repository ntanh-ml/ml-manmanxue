# EP22 主成分分析圖解：22 個感測器，其實在說幾件事？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v23-pca/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 很多感測器一起動，到底在說幾件事？

**題目。** 沿用 EP03 的焚化爐模擬器（程式一字不差），**假設**（示意）爐上有 22 個感測器：每一個是 5 個模擬訊號的線性組合加上自己的雜訊，另有一支和爐子無關的外氣溫度。PCA 只用第 1–8 天（每分鐘一筆）。設計（感測器、k 的規則、門檻、測試集種子、漂移）在跑之前寫好；測試集只評估一次。

**結果。** 231 對感測器裡有 66 對的相關係數絕對值超過 0.7。第一個主成分解釋 46.0% 的變化（和蒸汽流量相關 0.98，「負載方向」），第二個 32.5%（和含氧量相關 0.95，「空氣方向」），兩個加起來 78.5%；第三個 4.5% 幾乎只有外氣溫度。依先定好的規則（累積 ≥ 90%）k = 8。

**監測。** 用 8 個方向的重建誤差 Q 做監測，門檻 = 第 9–14 天（正常）Q 的 99.5 百分位（正常時約 0.5% 的時間超過）。第一部分（`notebook.ipynb`，測試集種子 2032）讓爐溫 T3 在兩小時內漂高 1 個標準差（示意）：Q 只在 5.3% 的時間超過門檻。第二部分（`notebook_b.ipynb`，設計先寫好、全新 10 天測試集、種子 2033、只評估一次）**只改偏差大小**：0.5、1、2、3、5 個標準差，每種插入 10 次。

| T3 偏差 | 0.5 | 1 | 2 | 3 | 5 |
|---|---|---|---|---|---|
| PCA（Q）有警報的時間 | 0.9% | 4.9% | **72.2%** | 99.9% | 100% |
| 各自上下限 | 2.2% | 2.2% | 2.2% | 4.0% | 60.1% |

沒有故障時的誤報：PCA 0.52%，各自上下限 4.86%。**在這組模擬資料裡，T3 偏到 2 個標準差，PCA 才看得出來；1 個以下看不出來。** 教訓：用 PCA 做監測之前，先放進不同大小的假故障，量出它抓得到多小的偏差。

<a id="english"></a>
## English: how many things are 22 sensors really saying?

Same simulated incinerator as EP03 (code unchanged), plus an **illustrative** set of 22 sensors built as linear combinations of the 5 simulated signals with their own noise, and one unrelated outdoor-temperature sensor. PCA is fitted on days 1–8. The design was written before running; the test set is scored once. 66 of 231 sensor pairs have |r| > 0.7. PC1 explains 46.0% (r = 0.98 with steam, a "load" direction), PC2 32.5% (r = 0.95 with O₂, an "air" direction), together 78.5%; PC3 (4.5%) is almost only the outdoor temperature. By the pre-set rule (cumulative ≥ 90%) k = 8. Monitoring with the reconstruction error Q (threshold = 99.5th percentile on normal days 9–14). Part 1: an illustrative +1 SD drift of thermocouple T3 on a fresh 4-day test set — Q alarms in only 5.3% of drifted minutes. Part 2 (`notebook_b.ipynb`, design written first, fresh 10-day test set scored once) changes only the drift size (0.5 / 1 / 2 / 3 / 5 SD, 10 faults each): Q alarms in 0.9% / 4.9% / **72.2%** / 99.9% / 100% of drifted minutes; per-sensor limits 2.2% / 2.2% / 2.2% / 4.0% / 60.1%, with ~10× more false alarms (4.86% vs 0.52%). **In this simulated data PCA sees the drift from about 2 SD; 1 SD or less goes unnoticed.** Lesson: inject faults of several sizes to measure how small a drift your monitor can catch.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 22 個感測器（示意）、相關、標準化、PCA（SVD）、解釋變異量、權重、重建誤差監測、測試集只評一次。只需要 NumPy、Matplotlib，CPU 不到 1 分鐘 |
| `notebook_b.ipynb` | 第二部分：偏差大小 0.5～5 個標準差，全新 10 天測試集只評一次（NumPy，不到 1 分鐘） |
| `data/v23.json`、`data/v23b.json` | notebook 匯出、給影片動畫使用的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**。Incinerator data are simulated.
參考：Novembre et al., Nature 456, 98–101 (2008)。本文與影片腳本由 AI 協助整理，內容經作者查證。Text drafted with AI assistance and checked by the author.
