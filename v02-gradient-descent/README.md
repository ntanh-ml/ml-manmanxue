# EP01 梯度下降法 Gradient Descent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v02-gradient-descent/notebook.ipynb)

影片 Video：[▶️ YouTube](https://youtu.be/WeixGkw59ps) · [English below](#english)

## 電腦怎麼從資料裡學會預測？

2021 年 5 月 17 日，台灣的用電衝上 3744 萬千瓦，創下五月新高，比台電預期的還多；同一天又碰上電廠機組故障等狀況，晚上分區輪流停電。停電的原因不只一個，但它提醒我們：明天會用多少電，要算得準。我在工作上做 IoT，也看過設備的用電資料，所以第一集想回答一個最基本的問題：電腦是怎麼從資料裡學會預測的？

**例子。** 用一組模擬資料：橫軸是每天的氣溫，縱軸是冷氣用電量。我們想用一條直線 y = wx + b 貼近這些點，問題是 w 和 b 該設多少。

**損失。** 每個點的預測值和真實值差多少，就是誤差；把誤差平方再取平均，就是均方誤差（損失）。先固定 b、只調 w，每換一個 w 就算一次損失，畫出來像一個碗，我們要找的就是碗底。

**往下坡走一小步。** 我念書的學校在陽明山上，起大霧時要下山，只能感覺腳下哪邊往下傾斜，朝那邊走一小步，再感覺、再走。梯度下降法做的就是這件事：腳下的坡度是損失對 w 的導數，新的 w 等於舊的 w 減去「學習率 × 斜率」。

![三種學習率](figures/learning_rate.png)
*同一個碗、同一個起點，三種學習率：太小要走很久；適中很快到碗底；太大一步跨過頭，越跳越遠（模擬資料）。*

**學習率是超參數。** 它在訓練前由我們設定。讀機電的人會覺得眼熟：這很像控制系統裡的增益，調太小反應慢，調太大就會震盪，甚至不穩定。

**兩個參數一起調。** w 和 b 一起調時，損失變成一個曲面；對每個參數分別求偏導數，排在一起就是梯度，每一步都往梯度的反方向走。從上往下看，就是等高線圖上一步一步走向中心的路徑。

![等高線上的路徑](figures/contour_path.png)
*w 和 b 同時更新時，在等高線圖上的路徑（模擬資料）。*

**限制。** 線性迴歸的損失只有一個谷底；神經網路的損失坑坑洞洞，可能停在不是最低的低窪處，參數很多時還常遇到幾乎平坦的鞍點。實務上更常用隨機梯度下降法、Adam 這些改良版，例如訓練 YOLO 時就能選 SGD 或 AdamW。

**總結：** 定義損失，算出斜率，往反方向走一小步，不斷重複。

<a id="english"></a>
## English: how does a computer learn to predict from data?

On 17 May 2021 Taiwan's power demand hit a May record of 37.44 GW, above the utility's forecast; together with generator failures that day, it ended in rolling blackouts in the evening. Forecasting tomorrow's demand matters, and the core tool behind most learned predictors is gradient descent.

Using simulated data (daily temperature → air-conditioning electricity use), the notebook fits a line y = wx + b. The mean squared error as a function of w is a bowl; gradient descent repeatedly takes a small step against the slope: w ← w − η · dL/dw. The learning rate η is a hyperparameter: too small and training crawls, too large and it overshoots and diverges, much like the gain of a controller. With two parameters the loss becomes a surface and the gradient collects the partial derivatives; on the contour plot the path zigzags step by step toward the centre. Linear regression has a single minimum, but neural networks have local minima and saddle points, which is why variants such as SGD, Adam and AdamW are used in practice.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 重現影片中的每一張圖與數字（seed 2026） |
| `data/v02.json` | notebook 匯出、給影片動畫使用的資料 |
| `figures/` | 本文使用的圖，皆由 notebook 產生 |

資料為模擬資料，非實際量測；2021 年 5 月 17 日的用電與停電資訊來源見影片說明欄。本文與影片腳本由 AI 協助整理，內容經作者查證。
Data are simulated. Text drafted with AI assistance and checked by the author.
