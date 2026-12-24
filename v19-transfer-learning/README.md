# EP16 遷移學習圖解：只有 40 張圖，借別人學過的網路有用嗎？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v19-transfer-learning/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 只有 40 張圖：從頭學、微調、凍結

Yosinski 等人（NIPS 2014）量了一件事：網路每一層學到的東西，搬到另一個工作上還能用多少。

**題目。** 新題目是分辨 Fashion-MNIST 的「T恤/上衣」和「襯衫」：在 EP13 的測試結果裡，這兩類最常互相認錯。先用其他 8 類（40,036 張）訓練一個「底子」網路，驗證集準確率 92.2%。新題目每類只給 20 張（共 40 張），另外也試 50 張、200 張，比三種做法：從頭學、微調（借底子的卷積層當起點，全部再學）、凍結（借來的卷積層不動，只學輸出層）。每種做法 × 5 個亂數種子。三種做法都停在同一份驗證集（2,036 張）交叉熵最低的那一輪；這份驗證集比訓練圖多得多，真的只有 40 張圖時不一定有這種條件。

**結果（在這個練習裡）。** 每類 20 張，驗證集準確率平均：從頭學 80.3%、微調 80.8%、凍結 80.9%。借了平均只多不到一個百分點，五個種子之間的起伏（從頭學 79.2–81.0%，微調 80.4–81.5%）比差距還大。每類 200 張：84.1%、84.6%、85.1%。測試集（2,000 張，45 個模型只評一次）：每類 20 張 78.5% / 78.7% / 78.9%；每類 200 張 82.4% / 83.1% / 83.6%。在這個練習裡，多給圖比借底子更有用。

<a id="english"></a>
## English: 40 images — scratch, fine-tune, or freeze

Yosinski et al. (NIPS 2014) measured how well the features learned by each layer transfer to a different task. Here the new task is telling Fashion-MNIST "T-shirt/top" from "shirt", the most confused pair in EP13's test results. A base network is first trained on the other 8 classes (40,036 images; 92.2% validation accuracy). With only 20 images per class (40 in total), plus 50 and 200 for comparison, three methods are compared over 5 seeds: training from scratch, fine-tuning (start from the base convolution layers, train everything) and freezing (keep the base convolution layers fixed, train only the output layer). All runs stop at the epoch with the lowest cross-entropy on the same 2,036-image validation set, which is far larger than the training set and may not be available in a real 40-image situation. With 20 images per class the mean validation accuracy is 80.3% / 80.8% / 80.9%; borrowing helps by less than one point, smaller than the seed-to-seed spread. With 200 per class: 84.1% / 84.6% / 85.1%. Test accuracy (2,000 images, 45 models, scored once): 78.5% / 78.7% / 78.9% at 20 per class and 82.4% / 83.1% / 83.6% at 200 per class. In this exercise, more images helped more than borrowing a pretrained base.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 下載 Fashion-MNIST（核對 MD5）、訓練 8 類的底子網路、三種做法 × 三種張數 × 五個亂數種子（只用驗證集挑）、測試集只評一次。需要 PyTorch（Colab 已內建），CPU 約 5 分鐘 |
| `data/v19.json` | notebook 匯出、給影片動畫使用的資料 |

資料：Fashion-MNIST, Zalando Research (Xiao, Rasul & Vollgraf, 2017), MIT License — https://github.com/zalandoresearch/fashion-mnist 。執行時自動下載，不放在這個 repo。
來源：Yosinski J., Clune J., Bengio Y., Lipson H. How transferable are features in deep neural networks? *Advances in Neural Information Processing Systems 27* (NIPS 2014), arXiv:1411.1792。本文與影片腳本由 AI 協助整理，內容經作者查證。
Text drafted with AI assistance and checked by the author.
