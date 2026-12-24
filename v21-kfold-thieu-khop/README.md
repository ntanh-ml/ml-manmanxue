# EP20 交叉驗證圖解：換一份考卷，分數就掉了，資料少時怎麼挑模型？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v21-kfold-thieu-khop/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 只有 8 天的資料，要怎麼挑模型？

**題目。** 沿用 EP03／EP04 的焚化爐模擬器（程式一字不差），預測接下來一小時的平均蒸汽流量。假設手上只有前 8 天：每小時一筆，共 191 筆，正好是 EP04 的訓練資料。要挑模型（只猜平均、只用爐溫、1～4 次多項式），只能從這 8 天裡自己切一部分出來驗證。切的時候一次切一整天，訓練資料的答案（接下來 60 分鐘）不能跑進驗證那一天。

**結果（在這組模擬資料裡，平均絕對誤差，公噸／小時）。** 每次只留一天驗證，8 種切法挑出的模型不一樣：1 次贏 5 次、2 次贏 2 次、3 次贏 1 次（只留第 1 天會挑 2 次，只留第 5 天會挑 3 次）。一天的驗證只有 23 筆，同一個 1 次模型在 8 天裡的誤差從 0.67 到 1.31。8 折交叉驗證（一天一折）的平均：1 次 0.913 最小、2 次 0.959、3 次 1.202、4 次 1.703。只猜平均（訓練 2.41、交叉驗證 2.56）和只用爐溫（1.20、1.26）兩種誤差都高、彼此接近，是擬合不足。鎖定「8 折挑的 1 次」和「只考第 1 天會挑的 2 次」，都用 8 天重新訓練後，在全新的 4 天（種子 2028）只評估一次：1 次 0.971、2 次 1.016。

<a id="english"></a>
## English: picking a model with only 8 days of data

Using the same simulated incinerator as EP03/EP04 (code unchanged), the task is next hour's average steam flow. Suppose we only have the first 8 days: 191 hourly rows, exactly EP04's training set. Validation must be carved out of these 8 days, one whole day at a time, and training targets (next 60 minutes) must not reach into the held-out day.

Holding out a single day picks different winners: degree 1 wins 5 of 8 splits, degree 2 wins 2, degree 3 wins 1. Each held-out day has only 23 rows; the same degree-1 model scores from 0.67 to 1.31 t/h across days. 8-fold (leave-one-day-out) cross-validation averages: degree 1 0.913, degree 2 0.959, degree 3 1.202, degree 4 1.703. The mean-only model (train 2.41, CV 2.56) and the temperature-only model (1.20, 1.26) are underfitting: both errors high and close. After locking "degree 1 chosen by 8-fold CV" and "degree 2 chosen by holding out day 1" (both refit on all 8 days), a fresh 4-day test set (seed 2028) is scored once: 0.971 vs 1.016 t/h.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 模擬資料、每次留一天驗證、8 折交叉驗證、擬合不足與過度擬合、測試集只評一次。只需要 NumPy、Matplotlib，CPU 不到 1 分鐘 |
| `data/v21.json` | notebook 匯出、給影片動畫使用的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**。Incinerator data are simulated.
本文與影片腳本由 AI 協助整理，內容經作者查證。Text drafted with AI assistance and checked by the author.
