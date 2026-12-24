# EP11 反向傳播圖解：49 個數字，怎麼一次算出該往哪改？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v12-backpropagation/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 49 個數字，要怎麼一次算清楚？

2024 年 10 月，諾貝爾物理學獎頒給了霍普菲爾德（John Hopfield）和辛頓（Geoffrey Hinton），得獎理由是用物理學的工具訓練人工神經網路，為機器學習打下基礎（公視，2024/10/8）。辛頓也是 1986 年一篇 *Nature* 論文的作者之一，題目是用反向傳播誤差來學習（Rumelhart, Hinton & Williams, 1986）。EP10 的網路有 49 個數字，每訓練一步，都要知道每個數字該往哪邊改、改多少。

**跟著一分鐘往前算。** 還是跟著 EP08 那一分鐘：四個感測器進到 8 個隱藏神經元，有 5 個大於零、3 個被 ReLU 變成零；網路說機率 91%，答案是 1，這一分鐘的交叉熵是 0.09。

**誤差從輸出開始。** 交叉熵配上 S 形函數，交叉熵對 z 的變化率剛好就是 p − y；這一分鐘大約是 −0.09，意思是 z 應該再大一點。

**連鎖律：一層一層往回。** 輸出層每個權重的梯度，是 p − y 乘上它接到的隱藏神經元；再往回一層，每個隱藏神經元收到 p − y 乘上它到輸出的權重；經過 ReLU 時，大於零的照樣傳回去，等於零的就斷掉；隱藏層的權重再乘上輸入。這一分鐘有 3 個隱藏神經元沒亮，跟它們有關的 18 個梯度全是零，只有 31 個數字有梯度。

**笨方法對答案。** 拿整個訓練集來試：每次只把一個數字加一點、減一點，看平均交叉熵變多少。49 個數字都試一遍，和反向傳播算出來的比，差距不到百萬分之一（相對誤差最大 3.8 × 10⁻⁷）。

**要算幾次。** 笨方法每個數字要算兩次，49 個就是 98 次；反向傳播只要往前一次、往回一次。在 notebook 跑的那台電腦上，反向傳播一次大約 2 毫秒，笨方法要 80 毫秒（換一台電腦，時間會不同）。網路有 100 萬個數字時，笨方法要兩百萬次，反向傳播還是往前一次、往回一次。每一步訓練就是往前算、往回算、每個數字照梯度改一點，再重複；EP10 的網路就是這樣走了 1,800 步。常見的深度學習工具都會自動做這一步。

<a id="english"></a>
## English: one pass forward, one pass back

The 2024 Nobel Prize in Physics went to John Hopfield and Geoffrey Hinton for foundational work enabling machine learning with artificial neural networks; Hinton co-authored the 1986 *Nature* paper on learning by back-propagating errors. Following one simulated minute through EP10's 49-parameter network (5 of 8 ReLU neurons active, predicted probability 0.91, label 1), the gradient of cross-entropy with respect to the output logit is simply p − y; the chain rule then carries it back layer by layer, and inactive ReLU units pass nothing (18 of 49 gradients are zero for this minute). A finite-difference check on the whole training set agrees with back-propagation to a relative error below 4 × 10⁻⁷. Finite differences need 98 forward passes for 49 parameters; back-propagation needs one forward and one backward pass (about 2 ms vs 80 ms on the machine that ran the notebook). This episode compares no models, so no test set is used.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 重建 EP10 的網路（一個數字都不改），跟著一分鐘往前、往回算，用差分法檢查 49 個梯度，量兩種方法的時間。只用訓練集／驗證集，沒有測試集 |
| `data/v12.json` | notebook 匯出、給影片動畫使用的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**；30 ppm 是為了示範自訂的警戒值，不是法規標準。影片中不是由資料畫出的圖皆為示意圖。
來源：公視（2024/10/8）https://news.pts.org.tw/article/718445 ；Rumelhart D.E., Hinton G.E., Williams R.J. Learning representations by back-propagating errors. *Nature* 323, 533–536 (1986), doi:10.1038/323533a0。本文與影片腳本由 AI 協助整理，內容經作者查證。
All incinerator data are simulated. Text drafted with AI assistance and checked by the author.
