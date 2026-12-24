# EP21 LSTM 圖解：會記住過去的模型，什麼時候才比滑動視窗準？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v22-chuoi-thoi-gian/notebook.ipynb)

影片 Video：即將上架 · [English below](#english)

## 預測接下來一小時的蒸汽流量，要看過去多久？

**題目。** 沿用 EP03 的焚化爐模擬器（程式一字不差），預測接下來 60 分鐘的平均蒸汽流量。照時間切：第 1–8 天訓練、第 9–14 天驗證；測試集是全新的 4 天（種子從 2029 起，取第一個通過模擬器法規範圍檢查的：2030），鎖定設定後只評估一次。

**四個模型（平均絕對誤差，公噸／小時；驗證 → 測試）。** 照抄過去一小時的平均：1.10 → 1.30。EP03 只看現在的 4 個感測器：0.83 → 0.90。滑動視窗（4 個感測器加蒸汽流量，現在到 50 分鐘前每 10 分鐘一點，30 個特徵，線性迴歸）：0.75 → 0.84。LSTM（隱藏狀態 32、5,025 個參數，小批次 128、Adam，訓練 25 輪、用驗證集挑第 13 輪）：0.80 → 0.87。**在這組模擬資料裡，LSTM 沒有贏過線性的滑動視窗**；LSTM 的訓練誤差一路下降，驗證誤差在第 13 輪之後上升（過度擬合）。要注意：視窗和 LSTM 都比「只看現在」多了蒸汽流量這個輸入，所以誤差變小不能全算成「看過去」的功勞。

**補充實驗：把兩個因素拆開（`notebook.ipynb` 第 8 段，影片之後才加）。** 「只看現在」再加上蒸汽流量（5 個特徵），驗證誤差 0.74，和滑動視窗的 0.75 差不多。在 100 個新的 4 天測試集上，平均誤差是：只看現在 4 個感測器 0.90、只看現在加蒸汽流量 0.81、滑動視窗不含蒸汽流量 0.87、滑動視窗含蒸汽流量 0.81、LSTM 0.91。所以第一部分的進步主要來自蒸汽流量這個輸入，不是看得更久；有了現在的蒸汽流量，再往回看 50 分鐘幾乎沒有幫助。滑動視窗在 100 個測試集裡有 94 個比 LSTM 準（LSTM 只訓練了一個種子）。第二、三部分的模型都用同樣的 6 個輸入，沒有這個問題。

**第二部分（`notebook_b.ipynb`）：什麼時候 LSTM 比較有利？** 同一份模擬資料，**假設**多一個效應（示意，是模擬器的假設）：垃圾含水率的影響要 103～143 分鐘後才出現、只在低負載時明顯，超出 50 分鐘的視窗。設計（資料、模型、超參數範圍、測試集種子規則）在跑任何模型之前就寫好；測試集（種子 2031）只評估一次。驗證 → 測試：短視窗（50 分鐘，36 個特徵）0.81 → 0.93；長視窗（170 分鐘，108 個特徵，ridge）0.81 → 0.93；LSTM（讀過去 180 分鐘，隱藏 64）0.91 → 0.98。**LSTM 還是沒有贏**：只有 8 天的訓練資料，第 4 輪之後就過度擬合。長視窗只在低負載時較好（驗證 0.80 vs 0.83）；測試的 4 天剛好沒有低負載，假設的效應沒有出現。

**第三部分（`notebook_c.ipynb`）：資料變多，LSTM 追得上嗎？** 和第二部分只差一件事：**訓練資料的量**（8、30、90、180 天，大的包含小的；新增的天數來自新的模擬種子）。驗證集固定（同第二部分），測試集是全新的 20 天（種子 6009，30.7% 是低負載），設計先寫好，**整條曲線只評估一次**，這是本集最後一個實驗。測試誤差（短視窗／長視窗／LSTM）：8 天 0.884／0.882／0.989；30 天 0.868／0.848／0.882；90 天 0.870／0.853／0.849（差不多）；**180 天 0.871／0.850／0.807（這一次 LSTM 明顯勝出；每個資料量只訓練一個種子，換種子差距可能變小）**；低負載時差最多（180 天：長視窗 0.844、LSTM 0.741）。**在這組模擬資料裡，影響要拖得夠久、資料也要夠多，LSTM 才贏過簡單的方法。**

<a id="english"></a>
## English: does a model that remembers the past always win?

Same simulated incinerator as EP03 (code unchanged); target is next hour's average steam flow. Time-ordered split: days 1–8 train, days 9–14 validation; a fresh 4-day test set (first seed from 2029 that passes the simulator's legal-range check: 2030) is scored once after locking. MAE in t/h (validation → test): copy last hour's mean 1.10 → 1.30; EP03 current sensors only 0.83 → 0.90; sliding window (4 sensors + steam, 6 time points over the past 50 minutes, 30 features, linear regression) 0.75 → 0.84; LSTM (hidden 32, 5,025 parameters, mini-batch 128, Adam, epoch 13 of 25 chosen on validation) 0.80 → 0.87. **On this simulated data the LSTM does not beat the linear sliding window**; its validation error rises after epoch 13 (overfitting). Note that the window and the LSTM also receive steam flow, which the current-sensors model does not, so the gain cannot be credited to history alone.

**Added check: separating the two factors (section 8 of `notebook.ipynb`, added after the video).** Current readings plus steam flow (5 features) reach a validation error of 0.74, about the same as the sliding window (0.75). Mean error over 100 new 4-day test sets: current 4 sensors 0.90, current plus steam 0.81, window without steam 0.87, window with steam 0.81, LSTM 0.91. The gain in Part 1 therefore comes mainly from the steam-flow input, not from looking further back; once current steam flow is known, the past 50 minutes add almost nothing. The window beats the LSTM on 94 of the 100 test sets (one LSTM training seed). In Parts 2 and 3 every model gets the same 6 inputs, so they are not affected.

**Part 2 (`notebook_b.ipynb`): when does an LSTM have the edge?** Same simulated data plus one **assumed** effect (illustrative): waste moisture affects steam only after 103–143 minutes and mainly at low load, beyond the 50-minute window. Design was written before any model was run; the test set (seed 2031) is scored once. Validation → test: short window (50 min, 36 features) 0.81 → 0.93; long window (170 min, 108 features, ridge) 0.81 → 0.93; LSTM (180 min, hidden 64) 0.91 → 0.98. **The LSTM still does not win**: with only 8 days of training data it overfits after epoch 4. The long window helps only at low load (validation 0.80 vs 0.83); the 4 test days happen to contain no low-load periods.

**Part 3 (`notebook_c.ipynb`): does the LSTM catch up with more data?** Identical to Part 2 except for **the amount of training data** (8, 30, 90, 180 days, nested; extra days come from new simulator seeds). Validation is fixed; the test set is a fresh 20 days (seed 6009, 30.7% low load); the design was written first and **the whole curve is scored once** (final experiment of this episode). Test MAE (short / long / LSTM): 8 d 0.884 / 0.882 / 0.989; 30 d 0.868 / 0.848 / 0.882; 90 d 0.870 / 0.853 / 0.849 (about equal); **180 d 0.871 / 0.850 / 0.807 (LSTM clearly ahead in this run; one training seed per data size, so the gap may shrink with another seed)**, largest gap at low load (0.844 vs 0.741). **In this simulated data the LSTM wins only when the effect lasts long enough and there is enough data.**

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 模擬資料、照時間切、兩個基準、滑動視窗、LSTM（PyTorch，CPU 約 1 分鐘）、測試集只評一次 |
| `data/v22.json` | notebook 匯出、給影片動畫使用的資料 |
| `data/v22_check.json` | 第一部分補充實驗的結果（影片沒有使用） |
| `notebook_b.ipynb` | 第二部分：假設的延遲效應（示意）、短視窗／長視窗／LSTM，測試集只評一次 |
| `data/v22b.json` | 第二部分匯出的資料 |
| `notebook_c.ipynb` | 第三部分：學習曲線（8／30／90／180 天訓練資料），全新 20 天測試集只評一次。CPU 約 15 分鐘（PyTorch） |
| `data/v22c.json` | 第三部分匯出的資料 |

焚化爐資料皆為**模擬資料，非實廠數據**。Incinerator data are simulated.
參考：M4 Competition（University of Nicosia；排名與方法：github.com/Mcompetitions/M4-methods）；PyTorch documentation, `torch.nn.LSTM`。本文與影片腳本由 AI 協助整理，內容經作者查證。Text drafted with AI assistance and checked by the author.
