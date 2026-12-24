# EP12 批次、SGD 與 Adam 圖解：一次看八千張圖，學習率為什麼也要跟著放大？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v16-batch-optimizer/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 同一個網路，換一種「往下走」的方法

2017 年，Facebook 的研究團隊用 256 張 GPU、每批 8,192 張圖，一小時訓練完 ResNet-50；原本每批 256 張、8 張 GPU 要 29 小時。他們的做法之一是：批次放大幾倍，學習率也跟著放大幾倍，開頭再慢慢暖身（Goyal et al., 2017）。

**損失函數。** 「損失函數」是統稱：EP01 預測數字用均方誤差，EP05 預測機率用交叉熵。這一集的網路輸出機率，所以用交叉熵（加上 EP04 的 L2 懲罰）。

**四種走法，其他全部一樣。** 網路就是 EP10 的 8 個隱藏神經元（49 個參數），同一個起點、同樣 20 輪、同樣的打亂順序，只換優化器：GD（整批，一輪走 1 步）、SGD（每批 64 筆，一輪 225 步）、momentum、Adam。每一種的學習率都只用驗證集挑。

**結果（在這組模擬資料裡）。** Adam 第一輪就降得最快，驗證集也最低（0.295）；但鎖定設定後，測試集（全新的 10 段 × 4 天，只評一次）上 SGD 和 momentum 都是 0.331，Adam 是 0.345，GD 0.364。學習率排程（第 15 輪起 × 0.1）讓驗證曲線平穩很多（每輪跳動 0.0026 → 0.0003），測試分數沒有比較好（0.341）。

<a id="english"></a>
## English: same network, different ways down the hill

Goyal et al. (2017) trained ResNet-50 on ImageNet in one hour with minibatches of 8,192 images on 256 GPUs (the 256-image, 8-GPU baseline took 29 hours), scaling the learning rate with the batch size and using a gradual warm-up. This notebook keeps EP10's 49-parameter network, starting point, data order and 20 epochs fixed and changes only the optimizer: full-batch GD, mini-batch SGD (64), momentum and Adam, each with its learning rate chosen on the validation set. On this simulated data Adam drops fastest and has the best validation loss (0.295), but on the test set (10 new 4-day segments, scored once after locking) SGD and momentum reach 0.331, Adam 0.345 and full-batch GD 0.364. A step learning-rate schedule makes the validation curve much smoother but does not improve the test score (0.341).

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 重建 EP05 的資料與 EP10 的網路，比較四種優化器、學習率排程，畫兩個權重的「下山路線」，測試集只評一次 |
| `data/v16.json` | notebook 匯出、給影片動畫使用的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**；30 ppm 是為了示範自訂的警戒值，不是法規標準。影片中不是由資料畫出的圖皆為示意圖。
來源：Goyal P. et al. *Accurate, Large Minibatch SGD: Training ImageNet in 1 Hour*. arXiv:1706.02677 (2017)；Kingma D.P., Ba J. *Adam: A Method for Stochastic Optimization*. ICLR 2015, arXiv:1412.6980。本文與影片腳本由 AI 協助整理，內容經作者查證。
All incinerator data are simulated. Text drafted with AI assistance and checked by the author.
