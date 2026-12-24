# EP10 神經網路圖解：AlphaGo 靠它贏了棋王，焚化爐也用得上嗎？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v11-neural-network/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 神經網路到底是什麼？

2016 年 3 月，AlphaGo 和南韓棋王李世乭下了五盤棋，4 比 1 贏了；坐在棋盤前替 AlphaGo 落子的，是台灣的資工博士黃士傑（數位時代，2016/3/18），他也是那篇 *Nature* 論文的第二作者（Silver et al., 2016）。AlphaGo 裡有兩個主要的網路，一個挑下一步，一個判斷局面好不好。神經網路到底是什麼？拿它來預測焚化爐，會比 EP05 那條公式更好嗎？

**一個神經元。** 題目和 EP05 一樣：接下來一小時的一氧化碳平均，會不會超過自訂的警戒值 30 ppm。一個神經元只做兩件事：把輸入加權相加、加上偏差，再過一個函數。EP05 的公式正好就是這樣，所以 EP05 其實就是只有一個神經元的網路。

**一層一層接起來。** 隱藏層的每個神經元都看同樣四個感測器，但權重各不一樣，用 ReLU（小於零就變成零）；最後一個神經元把隱藏層加權相加，過 S 形函數輸出機率。隱藏層 8 個神經元時，要學的數字從 5 個變成 49 個。只看兩個感測器時，一個神經元的 50% 邊界一定是直線，8 個隱藏神經元的邊界可以轉折；可是在這組資料上，驗證集的交叉熵只從 0.323 變成 0.319。

![一個神經元與 8 個隱藏神經元的邊界](figures/one_neuron_vs_network.png)
*只用進料量與含氧量（標準化後）時，機率 50% 的邊界：一個神經元是直線，8 個隱藏神經元可以轉折（模擬資料）。*

**訓練與提早停止。** 49 個數字一開始是隨機的，訓練就像 EP01 順著梯度一步一步往下走。訓練集的交叉熵一直降，驗證集到第 1,800 輪最低，再練下去反而變差，所以在那一輪停下來。

![訓練曲線](figures/training_curve.png)
*一個 8 個神經元的網路：訓練集與驗證集的交叉熵；直線是驗證集最低的那一輪（模擬資料）。*

**要幾個神經元？結果出乎意料。** 規則事先寫好：2、4、8、16 個神經元，每種換 5 個隨機起點，一共 20 個網路，驗證集交叉熵最低者勝出。選出 8 個神經元的網路（0.274，比 EP05 的 0.293 低）；但同樣 8 個神經元只是起點不同，就從 0.273 到 0.302 都有。全新的 40 天測試集只評一次：網路的交叉熵 0.262，EP05 只有 0.230；照 EP06 的規則挑門檻算總代價，網路 17,485，比 EP05 的 15,191 高了一成五。在這組模擬資料裡，驗證集上的那一點領先到了新資料就沒有了；一個可能的原因是，靠驗證集從 20 個網路裡挑出來的，有一部分是運氣（這一點沒有另外驗證）。

**什麼時候用得上。** 這組模擬資料是用幾條平滑的公式生出來的，關係本來就不複雜；神經網路要贏，通常要有更複雜的關係和多得多的資料。所以先拿簡單的模型當基準，複雜的模型要在新資料上贏過它，才值得用。

<a id="english"></a>
## English: one neuron, many neurons

AlphaGo beat Lee Sedol 4–1 in March 2016; Aja Huang, the Taiwanese engineer who placed the stones, is the second author of the *Nature* paper. A neuron computes a weighted sum plus a bias and passes it through a function, so EP05's logistic regression is a one-neuron network. A hidden layer of 8 ReLU neurons raises the number of parameters from 5 to 49 and lets the decision boundary bend, yet on this data the validation cross-entropy only moves from 0.323 to 0.319. Twenty networks (2/4/8/16 hidden neurons × 5 seeds, Adam, L2, early stopping) were compared on validation by a rule written in advance; the selected 8-neuron network beat EP05 on validation (0.274 vs 0.293), but on a fresh 40-day test set evaluated once it lost (cross-entropy 0.262 vs 0.230; 5 : 1 total cost 17,485 vs 15,191). Seeds alone moved the validation score from 0.273 to 0.302, so part of the validation lead was likely luck (not separately tested). The data comes from a few smooth formulas; a simple baseline should be beaten on new data before a bigger model is worth using.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 產生影片中焚化爐範例的每一張資料圖和每一個數字（神經網路用 numpy 自己寫：1 個隱藏層、ReLU、Adam、L2、提早停止）。訓練／驗證 seed 2026，與 EP05 相同；測試集 seed 2080–2089 |
| `data/v11.json` | notebook 匯出、給影片動畫使用的資料 |
| `figures/` | 本文使用的圖，皆由 notebook 產生 |

焚化爐資料皆為**模擬資料，非實廠數據**；30 ppm 是為了示範自訂的警戒值，不是法規標準；「漏報 1 分鐘＝誤報 5 分鐘」是示範用的假設。影片中不是由資料畫出的圖皆為示意圖。
來源：數位時代（2016/3/18）https://www.bnext.com.tw/article/38967/BN-2016-03-18-152017-117 ；Silver D. et al. Mastering the game of Go with deep neural networks and tree search. *Nature* 529, 484–489 (2016), doi:10.1038/nature16961。本文與影片腳本由 AI 協助整理，內容經作者查證。
All incinerator data are simulated. Text drafted with AI assistance and checked by the author.
