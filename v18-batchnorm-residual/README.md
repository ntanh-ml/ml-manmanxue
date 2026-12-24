# EP15 梯度消失圖解：152 層的 ResNet，是怎麼疊上去的？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v18-batchnorm-residual/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 疊到 20 層：五種網路比一比

2015 年的 ResNet 疊到 152 層，多個模型合起來在 ImageNet 測試集的錯誤率是 3.57%，拿下 ILSVRC 2015 分類第一名（He et al., 2015）。

**五種網路，其他全部一樣。** 10,000 張 Fashion-MNIST 訓練、10,000 張驗證；SGD（momentum 0.9，學習率 0.01）、每批 128 張、12 輪、PyTorch 預設的初始值、三個亂數種子。五種：淺 2 層、深 20 層（20 個卷積區塊）、20 層＋批次標準化、20 層＋捷徑、20 層＋兩個都加。每次訓練停在驗證集交叉熵最低的一輪。

**訓練開始前的梯度。** 拿第一批 128 張算一次（還沒更新）：20 層什麼都不加，第 1 層卷積權重的梯度只有 1.75×10⁻¹¹，最後一層是 1.54×10⁻²，大約十億分之一；加了批次標準化是 0.72 和 0.19。

**結果（在這個設定裡）。** 驗證集準確率（三個種子）：20 層什麼都不加 9.9–10.2%，和亂猜一樣；淺 2 層 53–59%（第 12 輪還在進步）；批次標準化 83.7–85.2%；只加捷徑很不穩定（72.5%、10.1%、26.0%）；兩個都加 81.4–83.6%。測試集（官方 10,000 張，鎖定種子 2026，只評一次）：批次標準化 83.4%、兩個都加 80.9%、只加捷徑 71.7%、淺 2 層 52.5%、什麼都不加 10.0%。這個練習只疊到 20 層、只練 12 輪，也沒有另外挑初始值；ResNet 論文寫到，梯度消失大多已經靠好的初始值和中間的標準化層解決，捷徑要處理的是另一件事：網路更深時，連訓練誤差都變高。

<a id="english"></a>
## English: five networks, 20 layers deep

ResNet (2015) stacked 152 layers; an ensemble reached 3.57% error on the ImageNet test set and won ILSVRC 2015 classification. This notebook trains five networks on 10,000 Fashion-MNIST images (10,000 for validation) with SGD (momentum 0.9, lr 0.01), batch 128, 12 epochs, PyTorch's default initialization and three seeds: a 2-block shallow net, a 20-block plain net, 20 blocks + batch normalization, 20 blocks + shortcuts, and both. Before training, the plain 20-block net's first-layer gradient is about 10⁻⁹ of the last layer's (1.75×10⁻¹¹ vs 1.54×10⁻²); with batch normalization it is 0.72 vs 0.19. Validation accuracy: plain 20 blocks 9.9–10.2% (chance), shallow 53–59% (still improving at epoch 12), batch norm 83.7–85.2%, shortcuts only unstable (72.5%, 10.1%, 26.0%), both 81.4–83.6%. Test accuracy (official 10,000 images, seed 2026, scored once): batch norm 83.4%, both 80.9%, shortcuts only 71.7%, shallow 52.5%, plain 10.0%. These results hold for this setting only (20 blocks, 12 epochs, default initialization); the ResNet paper notes that vanishing gradients are largely addressed by good initialization and normalization layers, and that shortcuts target the degradation of training error in much deeper networks.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 下載 Fashion-MNIST（核對 MD5）、量第一步每一層的梯度、五種網路 × 三個亂數種子各訓練 12 輪（只用驗證集挑）、測試集只評一次。需要 PyTorch（Colab 已內建），CPU 約 30 分鐘 |
| `data/v18.json` | notebook 匯出、給影片動畫使用的資料 |

資料：Fashion-MNIST, Zalando Research (Xiao, Rasul & Vollgraf, 2017), MIT License — https://github.com/zalandoresearch/fashion-mnist 。執行時自動下載，不放在這個 repo。
來源：He K., Zhang X., Ren S., Sun J. Deep Residual Learning for Image Recognition. CVPR 2016, arXiv:1512.03385；Ioffe S., Szegedy C. Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift. ICML 2015, arXiv:1502.03167；Wang C.-Y., Liao H.-Y. M., Yeh I-H., Wu Y.-H., Chen P.-Y., Hsieh J.-W. CSPNet: A New Backbone that can Enhance Learning Capability of CNN. CVPR Workshops 2020, arXiv:1911.11929。本文與影片腳本由 AI 協助整理，內容經作者查證。
Text drafted with AI assistance and checked by the author.
