# EP03 多元線性迴歸圖解：能預測下一小時的蒸汽流量嗎？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v04-multiple-linear-regression/notebook.ipynb)

影片 Video：[▶️ YouTube](https://youtu.be/NbI8iNe9hfA) · [English below](#english)

## 只看感測器，能預測下一個小時嗎？

高雄市環保局在 2024 年指出，一座營運超過 24 年的焚化廠，焚化效能只剩設計值的六成；新廠的案名就叫「AI 智能高效焚化爐」。新聞沒有公開 AI 的細節，我們也不猜。這一集回答上一集留下的問題：只看現在的感測器（進料量、一次空氣流量、爐溫、含氧量），能不能預測接下來一小時的平均蒸汽流量？

**多元線性迴歸。** 每個感測器配一個權重，相乘之後全部加起來，再加上 b。資料整理成一張表：每一列是一個時間點，每一欄是一個感測器，最後一欄是答案，也就是**接下來一小時**的平均蒸汽流量。輸入只能用那個時間點已經量到的數字；如果偷看到未來，模型在紙上很準，真的上線就會露餡。

**麻煩：數字大小差太多。** 我做 IoT 時，同一個畫面上就有攝氏度、百分比和千瓦。在這組模擬資料裡，爐溫九百多度，含氧量只有個位數，一次空氣流量卻是好幾萬。數字大的感測器，權重動一點點損失就劇烈變化，損失的碗被壓成一條又長又窄的山谷，梯度下降法在陡的那一側來回彈跳，順著谷底卻走得很慢。

![山谷與圓碗](figures/valley_vs_bowl.png)
*只看爐溫、含氧量兩個權重：沒標準化要 2,964 步，標準化後 4 步（各自用最佳的固定學習率，走到離最低點 1% 以內；模擬資料）。*

**特徵標準化。** 減掉平均值、再除以標準差，讓每個感測器用同一把尺。我學 PLC 時，類比訊號讀進來只是一個原始數字，要換算成工程單位才看得懂；標準化剛好反過來，把單位拿掉，讓每個感測器站上同一條起跑線。四個感測器一起用時，標準化後 38 步就到；沒標準化走 100 萬步，損失仍是最低點的 764 倍。標準化之後，權重的意思變成「這個感測器多一個標準差，預測值變多少」，權重終於可以互相比較；但兩個感測器如果本來就一起漲跌，個別權重可能不穩定，權重大也不代表它就是原因。

![測試期的預測](figures/test_prediction.png)
*用前面的資料訓練，拿模型沒看過的後面幾天來測：預測值大致跟得上目標值（模擬資料）。*

**要注意的地方。** 用公式（一般最小平方法）直接解時，標準化前後的預測完全相同；標準化幫的是梯度下降法，以及讓權重能比較。線性迴歸只畫得出直的關係，模擬資料也比真實工廠乾淨。如果預測在現場驗證過，就能提供操作員提早判斷的參考；實際值和預測差很多時，也可能是設備出了狀況。

<a id="english"></a>
## English: can four sensors predict the next hour of steam?

The question left by EP02: using only current readings of four simulated incinerator sensors (waste feed, primary air flow, furnace temperature, flue-gas oxygen), can we predict the average steam flow over the next hour? Multiple linear regression multiplies each sensor by a weight and adds a bias; the target column is shifted one hour into the future, and inputs may only use values already measured at that time, to avoid leaking the future.

The sensors differ by orders of magnitude (≈900 °C, single-digit %, tens of thousands for air flow), which squeezes the loss bowl into a long narrow valley. With two weights, gradient descent needs 2,964 steps unscaled versus 4 after standardization; with all four sensors, 38 steps after standardization, while one million unscaled steps still leave the loss 764× above the minimum. Standardization also makes weights comparable (per standard deviation), though correlated inputs can make individual weights unstable and a large weight does not imply causation. Solved in closed form (OLS), predictions are identical with or without scaling. On unseen later days the model roughly tracks the simulated target.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 產生影片中的每一張資料圖和每一個數字（seed 2026） |
| `data/v04.json` | notebook 匯出、給影片動畫使用的資料 |
| `figures/` | 本文使用的圖，皆由 notebook 產生 |

資料皆為**模擬資料，非實廠數據**，不代表任何一座真實焚化廠；高雄焚化廠的資訊來源見影片說明欄，本文的迴歸模型不代表該廠實際使用的 AI 方法。本文與影片腳本由 AI 協助整理，內容經作者查證。
All data are simulated and do not describe any real plant. Text drafted with AI assistance and checked by the author.
