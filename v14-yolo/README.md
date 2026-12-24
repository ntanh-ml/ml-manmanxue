# EP17 YOLO 圖解：台灣團隊參與改良的物件偵測，怎麼一眼找出所有東西？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v14-yolo/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 看一眼，同時說出「哪裡有東西、是什麼」

中研院資訊所廖弘源、王建堯的團隊參與了 YOLO 系列的好幾代改良：YOLOv4（2020）、YOLOR（2021）、YOLOv7（2022）、YOLOv9（ECCV 2024）。2020 年公視報導過他們用 YOLOv4 在路口即時算車流；2025 年王建堯以 YOLOv9、YOLOv7 等研究獲中研院「年輕學者研究成果獎」。YOLO 之後還有其他公司的新版本，這一集只講核心想法。

**自己做一個小練習。** 把 1–4 件 Fashion-MNIST 的衣服、鞋子、包包隨機縮放、貼到 96 × 96 的畫布上，每一張圖的正確框和類別都已知。模型是**自己寫的小型 YOLO**（不使用 Ultralytics 或 YOLOv9 原始程式）：整張圖只看一次，輸出 12 × 12 個格子，每一格回答「這裡有沒有東西的中心、是哪一類、框的四條邊離格子中心多遠」（不用 anchor）。

**信心門檻、非極大值抑制（NMS）、IoU、AP、mAP。** 同一件東西常被好幾格框到，NMS 只留信心最高的那個；框和正確答案重疊多少用 IoU；把每一類的精確率–召回率曲線（EP06）下的面積平均起來，就是 mAP。

**結果（在這個拼貼練習裡）。** 設定鎖定後，測試集只評一次：mAP@0.5 = 0.721；信心門檻 0.25 時召回率 0.701，小東西比大東西難找。這只是簡單的拼貼練習，不能直接和 YOLOv9 論文在 COCO 上的 55.6% AP（IoU 0.5–0.95）比較。在不同電腦上重跑，訓練結果可能有幾個百分點的差異；影片用的是 `data/v14.json` 裡的數字。

<a id="english"></a>
## English: one look, every box

The Academia Sinica team of Hong-Yuan Mark Liao and Chien-Yao Wang contributed to several generations of YOLO: YOLOv4 (2020), YOLOR (2021), YOLOv7 (2022) and YOLOv9 (ECCV 2024). This notebook builds a tiny anchor-free YOLO from scratch (no Ultralytics or YOLOv9 code) on collages of Fashion-MNIST items pasted onto a 96×96 canvas, then walks through confidence thresholds, non-maximum suppression, IoU, AP and mAP. After locking the configuration, the test set is scored once: mAP@0.5 = 0.721 and recall 0.701 at a confidence threshold of 0.25. This simple exercise cannot be compared directly with YOLOv9's 55.6% AP (IoU 0.5–0.95) on COCO. Re-running on a different computer may change the training results by a few percentage points; the video uses the numbers in `data/v14.json`.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 下載 Fashion-MNIST（核對 MD5）、做拼貼圖、自己寫的小型 YOLO、解碼與 NMS、IoU / AP / mAP、測試集只評一次。需要 PyTorch（Colab 已內建），CPU 可跑 |
| `data/v14.json` | notebook 匯出、給影片動畫使用的資料 |

資料：Fashion-MNIST, Zalando Research (Xiao, Rasul & Vollgraf, 2017), MIT License — https://github.com/zalandoresearch/fashion-mnist 。執行時自動下載，不放在這個 repo。
來源：Bochkovskiy A., Wang C.-Y., Liao H.-Y. M. YOLOv4. arXiv:2004.10934 (2020)；Wang C.-Y., Yeh I-H., Liao H.-Y. M. YOLOR. arXiv:2105.04206 (2021)；Wang C.-Y., Bochkovskiy A., Liao H.-Y. M. YOLOv7. arXiv:2207.02696 (2022)；Wang C.-Y., Yeh I-H., Liao H.-Y. M. YOLOv9: Learning What You Want to Learn Using Programmable Gradient Information. ECCV 2024；中研院「2025年年輕學者研究成果獎」https://sub.daais.sinica.edu.tw/jriaaward/download/2025-math01.pdf ；公視（2020/7/2）https://news.pts.org.tw/article/485383 。本文與影片腳本由 AI 協助整理，內容經作者查證。
Text drafted with AI assistance and checked by the author.
