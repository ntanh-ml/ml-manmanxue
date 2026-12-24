# EP13 卷積神經網路圖解：電腦怎麼從一堆數字裡看出一隻鞋？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v13-cnn/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 一張照片，對電腦來說只是一格一格的數字

2023 年，台大團隊在 *Radiology* 發表用深度學習在電腦斷層（CT）上找胰臟癌的研究：在全國 1,473 例真實 CT 的測試資料上，敏感度 89.7%、特異度 92.8%；小於 2 公分的腫瘤，敏感度 74.7%（Chen et al., 2023）。他們用的模型是卷積神經網路（CNN）。

**這一集不用焚化爐的資料。** 主角是照片，所以用公開的 Fashion-MNIST：7 萬張 28 × 28 的灰階衣物照片，10 類（Zalando Research，MIT 授權）。

**卷積：一個小格子滑過整張圖。** 手做一次：一個 3 × 3 的卷積核（左 −1、右 +1）滑過一隻短靴，在「左暗右亮」的鞋子邊緣反應最大。CNN 讓網路自己學這些小格子。

**全連接網路 vs. CNN（在這組資料裡）。** EP10 那種全連接網路有 101,770 個權重，CNN 只有 9,098 個（少 11.2 倍）。測試集（官方 1 萬張，鎖定後只評一次）準確率幾乎一樣：87.81% vs. 88.04%。差別在「把圖往右挪兩格」：驗證集上全連接網路掉到約 56%，CNN 還有約 72–76%（三個亂數種子都一樣）；挪四格兩個都不行。CNN 每一輪也比較慢（每個權重在每個位置都要用一次）。

<a id="english"></a>
## English: a picture is just a grid of numbers

A 2023 *Radiology* study from National Taiwan University used deep learning (CNNs) to detect pancreatic cancer on CT, with 89.7% sensitivity and 92.8% specificity on a nationwide test set of 1,473 real-world CT studies. This notebook uses the public Fashion-MNIST dataset instead (70,000 28×28 grayscale clothing images, 10 classes, MIT License). It applies one hand-made 3×3 kernel to a boot, then compares an EP10-style fully connected network (101,770 weights) with a small CNN (9,098 weights). Test accuracy (official 10,000 images, scored once after locking) is almost the same, 87.81% vs. 88.04%; the difference shows when images are shifted by two pixels (validation accuracy about 56% vs. 72–76% across three seeds). Both fail at four pixels, and the CNN is slower per epoch.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 下載 Fashion-MNIST（核對 MD5）、手做一次卷積、訓練全連接網路與 CNN、挪動圖片的檢查（只用驗證集）、測試集只評一次。需要 PyTorch（Colab 已內建），CPU 約 3 分鐘 |
| `data/v13.json` | notebook 匯出、給影片動畫使用的資料 |

資料：Fashion-MNIST, Zalando Research (Xiao, Rasul & Vollgraf, 2017), MIT License — https://github.com/zalandoresearch/fashion-mnist 。執行時自動下載，不放在這個 repo。
來源：Chen P.-T., Wu T., Wang P., et al. Pancreatic Cancer Detection on CT Scans with Deep Learning: A Nationwide Population-based Study. *Radiology* 306(1), 172–182 (2023), doi:10.1148/radiol.220152。影片中的數字為論文結果，不代表 AI 比醫師好。本文與影片腳本由 AI 協助整理，內容經作者查證。
Text drafted with AI assistance and checked by the author.
