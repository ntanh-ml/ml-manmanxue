# EP18 梯度提升圖解：Kaggle 冠軍愛用的方法，在焚化爐上也最強嗎？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v15-gradient-boosting/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 一棵接一棵，每一棵只學「還差多少」

2016 年 XGBoost 的論文提到：2015 年 Kaggle 部落格公開的 29 個冠軍解法裡，有 17 個用了 XGBoost（Chen & Guestrin, 2016）。XGBoost 是一種梯度提升（Gradient Boosting）。

**和隨機森林反過來。** EP08 的隨機森林讓 200 棵樹各自獨立長大再投票；梯度提升是一棵接一棵種，每一棵新的樹只學前面所有樹加起來還沒做對的地方。題目和 EP05–EP08 一樣：每一分鐘判斷「接下來一小時的 CO 平均，會不會超過廠內自訂的警戒值 30 ppm」。

**設定一開始就固定。** 100 棵、學習率 0.1、每棵 3 層（scikit-learn 的預設），不拿驗證集來調；這本 notebook 自己寫的版本和 scikit-learn 的驗證集交叉熵幾乎一樣（0.2910 vs. 0.2914）。驗證集交叉熵在 16–30 棵左右最低，之後又慢慢變高。

**結果（在這組模擬資料裡）。** 門檻照 EP06 的規則（漏報 : 誤報 = 5 : 1）用驗證集選；鎖定後，40 天測試集（和 EP09 用的是同一批模擬種子 2070–2079，這一集的模型沒有用它訓練或挑設定）只評一次，總代價越低越好：梯度提升 18,827，比 EP08 的森林（20,347）好，但比 EP05 的公式（17,079）和 EP07 兩層的樹（16,136）差。比賽常勝的方法，不一定在每一份資料上都最好。

<a id="english"></a>
## English: one tree after another

The 2016 XGBoost paper reports that 17 of the 29 winning solutions published on Kaggle's blog in 2015 used XGBoost, a gradient-boosting library. On the channel's simulated incinerator data (will the next hour's average CO exceed a self-set 30 ppm alert level?), this notebook writes gradient boosting from scratch with scikit-learn's defaults (100 trees, learning rate 0.1, depth 3) and matches scikit-learn's validation cross-entropy (0.2910 vs. 0.2914). Validation loss bottoms out around 16–30 trees and then rises. After locking, on 40 held-out test days (the same simulated seeds, 2070–2079, as EP09's test set; not used here for training or tuning) scored once (cost = 5 × misses + 1 × false alarms), boosting (18,827) beats EP08's random forest (20,347) but loses to EP05's logistic regression (17,079) and EP07's two-level tree (16,136) — on this simulated dataset.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 重建資料、EP05 的公式、EP07 的樹、EP08 的森林（一個數字都不改）；自己寫梯度提升；（有 scikit-learn 才跑）對照；照 EP06 的規則選門檻；測試集只評一次 |
| `data/v15.json` | notebook 匯出、給影片動畫使用的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**；30 ppm 是為了示範自訂的警戒值，不是法規標準；漏報 : 誤報 = 5 : 1 是示範用的假設。影片中不是由資料畫出的圖皆為示意圖。
來源：Chen T., Guestrin C. XGBoost: A Scalable Tree Boosting System. KDD 2016, arXiv:1603.02754；scikit-learn GradientBoostingClassifier https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html 。本文與影片腳本由 AI 協助整理，內容經作者查證。
All incinerator data are simulated. Text drafted with AI assistance and checked by the author.
