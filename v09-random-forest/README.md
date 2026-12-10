# EP08 隨機森林圖解：每一棵樹都在背答案，為什麼一起投票反而更好？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v09-random-forest/notebook.ipynb)

影片 Video：[▶️ YouTube](https://youtu.be/vxsgNQ740q8) · [English below](#english)

## 很多棵樹一起投票

2024 年的山陀兒颱風，新聞形容各國的預報模式，每一報都在跳動（公視，2024/10/4）。登陸前五天，氣象署說最可能貼著東部海岸北上，也提醒路徑還不確定（NOWnews，2024/9/28）；最後它在 10 月 3 日從高雄小港登陸。天氣預報有個難處：一開始的狀態只要差一點點，算出來的路徑就可能差很多，所以有一種做法叫系集預報：把起點稍微改一改，算很多次，看路徑大多落在哪裡（香港天文台，2017）。EP07 的決策樹也有同樣的難處：資料改一點，樹就長得不一樣。那如果種很多棵樹，讓它們一起投票呢？

**一棵樹的兩個毛病。** 題目和 EP05–EP07 一樣：焚化爐的模擬資料，每一分鐘判斷接下來一小時的一氧化碳（CO）平均，會不會超過自訂的警戒值 30 ppm。EP07 兩層的樹，只要少給一天資料，答「是」那一邊的第二題就從進料量換成了含氧量；讓樹一直問到第 20 層，它又會把訓練資料的答案背下來。

**787 個人猜一頭牛。** 1907 年，高爾頓（Francis Galton）在 *Nature* 寫了英國一場牲畜展覽的猜重比賽：787 張有效的票，排成一排，最中間那一個離真正的重量差不到 1%（Wallis 2014 校正後仍不到 1%）。不過每個人得自己猜，要是大家都抄同一個人，787 票其實只等於一票。

**第一招：抽後放回（Bootstrap）。** 訓練集有 14,340 分鐘，每一棵樹都從裡面抽 14,340 次，每抽一次就放回去：有的分鐘被抽到兩三次，有的一次也沒抽到，一棵樹大約只看到 62.9% 的分鐘。

**第二招：每一題只給兩個感測器。** 如果每一題都能從四個感測器裡挑，種 200 棵，第一題全部都問一次空氣流量。每問一題先隨機抽兩個感測器之後，第一題問一次空氣流量的剩 96 棵，另外 71 棵先問進料量、33 棵先問含氧量。在這組模擬資料裡，驗證集的總代價只好一點點（1,303 → 1,297）。

![第一題問哪個感測器](figures/first_question_roots.png)
*200 棵樹的第一題：四個都能挑（灰）與每題只給 2 個（紅）（模擬資料）。*

**一起投票。** 200 棵樹都長到底，每一棵單獨看都在背答案；預測時每一棵各說一次「會」或「不會」，說會的樹佔幾成，就是森林給的機率。EP08 跟著的那一分鐘（第 12 天 15:18），200 棵裡有 130 棵說會，機率 65%。門檻照 EP06 的規則在驗證集上選（漏報算 5 分、誤報算 1 分）：0.40，也就是 200 棵裡有 80 棵說會就響。樹越多越穩：第一棵時驗證集總代價 2,180，50 棵 1,308，200 棵 1,297，沒有變差。

![樹的數量與單獨一棵樹](figures/number_of_trees.png)
*左：驗證集總代價對樹的數量；右：每一棵樹單獨用時的驗證集總代價，紅線是 200 棵一起投票（模擬資料）。*

**結果：全新的 40 天，只評一次。** EP07 那棵 20 層的樹總代價 11,959，森林 9,345，少了兩成多；森林裡單獨最好的那一棵是 10,980（驗證集上也是它），森林還比它低約 15%。不過跟前幾集比，森林、EP05 的公式（9,814）、EP07 兩層的樹（9,271）都差不多；兩層的樹總代價最低一點點，是靠多響警報，誤報是森林的兩倍（7,966 對 3,890）。機率準不準看交叉熵，還是 EP05 的公式最好（0.169 對森林 0.281）。森林的缺點是讀不懂：兩層的樹寫得進一張卡片，200 棵長到底的樹（每棵 325–403 片葉子）寫不進去。

<a id="english"></a>
## English: many trees, one vote

Typhoon Krathon (2024) showed why forecasters run ensembles: a tiny change in the starting state can send a computed track far away, so they run many slightly perturbed forecasts and see where most tracks land (Hong Kong Observatory, 2017). A single decision tree has the same weakness: change the data a little and the tree changes (EP07). A random forest grows many trees and lets them vote, using two tricks: each tree sees a bootstrap sample of the 14,340 training minutes (about 62.9% unique), and each split may only choose between two randomly drawn sensors. With all four sensors allowed, all 200 trees ask about primary air flow first; with two per split, 96 do, 71 ask about feed rate and 33 about oxygen. Every fully grown tree memorises its sample; the forest's probability is the share of trees voting "yes". With the threshold chosen on validation by the EP06 cost rule (a miss costs five false alarms), a fresh 40-day test set evaluated once gives a 5 : 1 total cost of 9,345 for the forest versus 11,959 for EP07's depth-20 tree and 10,980 for the best single tree in the forest; it is on par with EP05's logistic regression (9,814) and EP07's two-level tree (9,271, which raises twice as many false alarms), and EP05 still has the best cross-entropy (0.169 vs 0.281). Galton's 1907 ox-weighing contest is used as an everyday example of averaging independent guesses. These results hold for this simulated dataset only.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 產生影片中焚化爐範例的每一張資料圖和每一個數字（隨機森林用 numpy 自己寫，200 棵、每題 2 個感測器、抽後放回；在 Colab 上另有一格和 scikit-learn 對照）。訓練／驗證 seed 2026，與 EP05 相同；測試集 seed 2060–2069 |
| `data/v09.json` | notebook 匯出、給影片動畫使用的資料 |
| `figures/` | 本文使用的圖，皆由 notebook 產生 |

焚化爐資料皆為**模擬資料，非實廠數據**，不代表任何一座真實焚化廠；30 ppm 是為了示範自訂的警戒值，不是法規標準；「漏報 1 分鐘＝誤報 5 分鐘」是示範用的假設。影片中的颱風路徑是示意圖，不是任何預報模式的實際路徑。
來源：公視（2024/10/3、2024/10/4）；NOWnews（2024/9/28）；香港天文台（2017）集合預報說明；國研院颱洪中心（TechNews，2017）；Galton F., “Vox Populi”, *Nature* 75, 450–451 (1907)；Wallis K.F. (2014) 對 Galton 數字的校正。完整連結見影片說明欄。本文與影片腳本由 AI 協助整理，內容經作者查證。
All incinerator data are simulated; 30 ppm is an illustrative warning level, not a legal limit. Text drafted with AI assistance and checked by the author.
