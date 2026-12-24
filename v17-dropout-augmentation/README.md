# EP14 Dropout 與資料增強圖解：只給 2,000 張圖，網路怎麼不背答案？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v17-dropout-augmentation/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 只給 2,000 張圖：四種設定比一比

2012 年的 AlexNet 有 6,000 萬個參數，論文寫到它會嚴重過度擬合，用來對付的兩招是 Dropout 和資料增強（Krizhevsky et al., 2012）。

**同一個網路，只差兩個開關。** EP13 的卷積神經網路多加一層 128 個神經元（103,018 個參數），只用 2,000 張 Fashion-MNIST（每類 200 張）訓練 60 輪，比四種設定：什麼都不加、Dropout（p = 0.5）、資料增強（上下左右平移 −2 到 +2 格、50% 左右翻轉）、兩招一起。每次訓練都停在驗證集（10,000 張）交叉熵最低的那一輪，再換三個亂數種子重做。

**結果（在這個 2,000 張的練習裡）。** 什麼都不加：驗證集交叉熵在第 24 輪最低（0.453），到第 60 輪升到 0.601。Dropout 最低在第 44 輪（0.458），第 60 輪 0.512；資料增強最低在第 52 輪（0.462），第 60 輪 0.467。練得越久，加了兩招的交叉熵變糟得越少。但看最好的那一輪，驗證集準確率差不多：什麼都不加 85.1%、Dropout 85.4%、資料增強 84.1%；兩招一起只有 82.2%，換兩個種子也一樣最低，60 輪後連訓練集也只答對 86%，看起來還沒學夠。測試集（官方 10,000 張）：Dropout 84.7%、什麼都不加 84.1%、資料增強 83.8%、兩招一起 81.8%。

**關於測試集。** 設定和挑選規則在跑之前就寫好（種子 2026、取驗證集交叉熵最低的一輪）。鎖定前的那次執行因為一個停止旗標的錯誤，順便算到了測試集；看到分數後沒有改任何設定，重新從頭跑一次，得到完全一樣的數字。

<a id="english"></a>
## English: 2,000 training images, four settings

AlexNet (2012) had 60 million parameters; the paper reports substantial overfitting and uses two remedies, dropout and data augmentation. This notebook trains EP13's small CNN plus a 128-unit hidden layer (103,018 parameters) on only 2,000 Fashion-MNIST images (200 per class) for 60 epochs, in four settings: nothing, dropout (p = 0.5), augmentation (shifts of −2…+2 pixels and 50% horizontal flips), and both. Each run keeps the epoch with the lowest validation cross-entropy (10,000 validation images), repeated with three seeds. Without either remedy the validation cross-entropy bottoms out at epoch 24 (0.453) and climbs to 0.601 by epoch 60; with dropout it ends at 0.512, with augmentation at 0.467. The best validation accuracies are similar (85.1%, 85.4%, 84.1%), while using both reaches only 82.2% and is last for all three seeds; after 60 epochs it fits only 86% of the training set, so it appears to need more training. Test accuracy (official 10,000 images): dropout 84.7%, nothing 84.1%, augmentation 83.8%, both 81.8%. Note on the test set: the settings and selection rule were fixed in advance; one pre-lock run reached the test cell because of a stop-flag bug, nothing was changed after seeing it, and a clean re-run gave identical numbers.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 下載 Fashion-MNIST（核對 MD5）、四種設定 × 三個亂數種子各訓練 60 輪（只用驗證集挑）、測試集只評一次。需要 PyTorch（Colab 已內建），CPU 約 10 分鐘 |
| `data/v17.json` | notebook 匯出、給影片動畫使用的資料 |

資料：Fashion-MNIST, Zalando Research (Xiao, Rasul & Vollgraf, 2017), MIT License — https://github.com/zalandoresearch/fashion-mnist 。執行時自動下載，不放在這個 repo。
來源：Krizhevsky A., Sutskever I., Hinton G.E. ImageNet Classification with Deep Convolutional Neural Networks. NIPS 2012；Srivastava N., Hinton G., Krizhevsky A., Sutskever I., Salakhutdinov R. Dropout: A Simple Way to Prevent Neural Networks from Overfitting. *JMLR* 15(56), 1929–1958 (2014)。本文與影片腳本由 AI 協助整理，內容經作者查證。
Text drafted with AI assistance and checked by the author.
