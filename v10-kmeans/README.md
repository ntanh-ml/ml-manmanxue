# EP09 K-Means 分群圖解：沒有答案的資料，電腦能自己分群嗎？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v10-kmeans/notebook.ipynb)

影片 Video：[▶️ YouTube](https://youtu.be/uTPQoWIl67U) · [English below](#english)

## 沒有答案，也分得出來嗎？

2015 年，臺南遇到歷年規模最大的本土登革熱疫情，一共確診 22,765 例（疾管署《疫情報導》）。疾管署的回顧簡報寫到，防疫人員要分析病例的分布，規劃一塊一塊的防治區塊。可是如果手上只有一堆點，沒有人告訴你哪幾個點是同一塊，要怎麼分？K-Means 做的就是這件事：只看點和點之間的距離，把資料分成 K 群。

**把答案蓋起來。** 前四集（EP05–EP08）每一分鐘都有答案：接下來一小時的一氧化碳平均有沒有超過自訂的警戒值 30 ppm。這一集把答案蓋起來，只給模型四個感測器的讀值，這叫非監督式學習。

**K-Means 怎麼分。** 先隨機挑 K 個點當中心；每一分鐘歸給最近的中心；每個中心搬到自己那群點的平均位置；重複到中心不再移動。示範的 240 分鐘、K = 3，搬了 9 次就停了。

![K-Means 示範](figures/kmeans_demo.png)
*起點、第 1 次、第 9 次：中心（×）一步一步搬到各群的平均位置（模擬資料，標準化後）。*

**單位不一樣，要先標準化。** 一次空氣流量的標準差有四千多 Nm³/h，含氧量卻不到 0.5%；直接算距離，距離平方平均有 99.998% 來自一次空氣流量。所以要像 EP03 那樣先標準化。在這組模擬資料裡，分成兩群時，標準化前後只有 6.8% 的分鐘換了群，因為一次空氣流量本來就跟著進料量變；但爐溫和含氧量原本幾乎沒被看到。

**要分幾群。** 每個點到自己中心的距離平方和，K 越大就越小，不能只看它；另一個分數是輪廓係數。規則事先寫好：K 從 2 試到 6，在驗證集上輪廓係數最高的那個，差不到 0.01 就選小的。結果 K = 2（0.217），K = 3 只差一點點。分數只有 0.2 左右，也是在提醒：這組資料其實沒有分得很開的群。

![選 K](figures/choose_k.png)
*左：群內距離平方和（訓練集）隨 K 一路下降；右：驗證集的輪廓係數（模擬資料）。*

**打開答案。** 兩群的中心進料量大約 11.9 t/h（低負載）和 13.8 t/h（高負載）。K-Means 從頭到尾沒看過一氧化碳；把答案打開，驗證集上超過警戒值的分鐘有 99.3% 落在低負載這一群。可是低負載這群裡，也有七成五的分鐘沒有超過：分出來的群不等於警報，只告訴我們這兩件事常常一起出現，沒有告訴我們為什麼。全新的 40 天測試集只評一次：99.8% 的超過警戒值的分鐘落在低負載，這群佔 65% 的分鐘，其中 23% 真的超過；每 4 天一段來看，落在低負載的分鐘從 15% 到 98% 都有。

**回到臺南。** K-Means 一樣可以把病例的點分成 K 塊，給出 K 個中心；不過疾管署的簡報裡，疫情分析是照行政區分工的。只看距離分出來的塊，是一個起點，不是答案。

<a id="english"></a>
## English: grouping data without answers

During Tainan's 2015 dengue outbreak (22,765 confirmed local cases, Taiwan CDC), responders had to analyse where cases were and plan control zones. K-Means groups points by distance alone: pick K centres, assign each point to the nearest centre, move each centre to the mean of its points, repeat until nothing moves. On the simulated incinerator data the four sensor readings must be standardised first: otherwise 99.998% of the squared distance comes from primary air flow. K was chosen on the validation set by a rule written in advance (highest silhouette for K = 2–6, prefer the smaller K within 0.01): K = 2 with a silhouette of only 0.217, a sign that the data has no well-separated clusters. Although K-Means never saw carbon monoxide, 99.3% of validation minutes above the 30 ppm warning level fell into the "low-load" cluster (99.8% on a fresh 40-day test set), yet about three quarters of that cluster's minutes were below the level: a cluster is not an alarm, and it says nothing about cause. These results hold for this simulated dataset only.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 產生影片中焚化爐範例的每一張資料圖和每一個數字（K-Means 用 numpy 自己寫；在 Colab 上另有一格和 scikit-learn 對照）。訓練／驗證 seed 2026，與 EP05 相同；測試集 seed 2070–2079 |
| `data/v10.json` | notebook 匯出、給影片動畫使用的資料 |
| `figures/` | 本文使用的圖，皆由 notebook 產生 |

焚化爐資料皆為**模擬資料，非實廠數據**；30 ppm 是為了示範自訂的警戒值，不是法規標準。「低負載／高負載」是影片依中心的進料量取的名字。影片中臺南的地圖與點是示意圖，不是真實病例位置。
來源：疾病管制署《疫情報導》31(23), 2015；33(10), 2017；疾管署南區管制中心〈2015年登革熱疫情回顧及提升地方防疫效能〉（2017/5/21，臺南市政府衛生局網站）。完整連結見影片說明欄。本文與影片腳本由 AI 協助整理，內容經作者查證。
All incinerator data are simulated. Text drafted with AI assistance and checked by the author.
