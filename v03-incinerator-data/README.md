# EP02 焚化爐圖解：垃圾為什麼燒不完？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ntanh-ml/ml-manmanxue/blob/main/v03-incinerator-data/notebook.ipynb)

影片 Video：[▶️ YouTube](https://youtu.be/1i8C9MIJVls) · [English below](#english)

## 把焚化爐當成一個資料問題

2025 年，台灣的掩埋場和垃圾堆接連起火，到 12 月初至少 24 起；到 11 月底，全台還有超過 60 萬公噸垃圾露天堆著。台灣明明有二十多座焚化廠，為什麼垃圾還是燒不完？這一集不急著談模型，先走進焚化爐，從資料的角度看它。之後每一集的機器學習主題，都用焚化爐當例子。

**最難捉摸的燃料。** 垃圾不是標準燃料：濕廚餘、乾紙張、很會燒的塑膠，每一斗都不一樣。一公斤垃圾燒完放出多少熱叫熱值，熱值一變，爐溫和蒸汽量就跟著變。熱值還一路往上爬：2021 年台中焚化爐的垃圾熱值平均約每公斤 2300 大卡，文山廠當初只設計 1500 大卡。焚化爐每小時能承受的熱有上限，垃圾越會燒，每小時能吃進去的垃圾就越少。

**一座資料工廠。** 爐內量溫度、壓力和各段空氣量，鍋爐量蒸汽，煙囪有連續自動監測。我做 IoT、學 PLC，知道一個溫度訊號要經過感測器、傳送器、PLC 和網路，才會變成螢幕上的一個數字；每個數字按時間排成一條線，就是時間序列。

**三種資料。** 這些資料不是一樣好拿：

![三種資料](figures/three_kinds_of_data.png)
*上：量得到又即時（爐溫）。中：量得到但慢半拍（煙囪量到的是稍早爐內的狀況）。下：很難量、很久才量一次（熱值；虛線是看不到的真值，圓點是偶爾量到的值）。皆為模擬資料。*

**軟感測器。** 機器學習要做的，就是用第一種資料推估另外兩種：用量得到的，猜量不到的，還有還沒發生的。這種模型叫軟感測器，它不是新的儀器，而是從資料裡學出來的。

![軟感測器](figures/soft_sensor.png)
*用量得到的訊號推估垃圾熱值；灰底是模型訓練時沒看過的測試段（模擬資料）。*

**資料不是萬能。** 垃圾燒不完的原因很多：有些縣市沒有焚化廠，有些爐子老了要整修。資料解決不了所有問題，但爐子燒得越穩、越少意外停爐，每天能處理的垃圾就越多。我更喜歡把這類模型看成提早示警的助手：在數字變糟之前先提醒哪裡不對勁，最後拍板的還是人。

<a id="english"></a>
## English: the incinerator as a data problem

By early December 2025 at least 24 landfill and waste-pile fires had broken out in Taiwan, and more than 600,000 tonnes of waste were still stored in the open at the end of November, despite more than twenty incinerators. This episode, the foundation of the series, looks at a waste-to-energy plant through its data.

Waste is a fuel whose heating value changes with every grab of the crane, and that value has been rising, which lowers how much waste a furnace can burn per hour. The plant is full of sensors, but its data come in three kinds: available in real time (furnace temperature, air flow), available but delayed (stack measurements reflect earlier furnace conditions), and rarely or never measured directly (heating value, dioxin tests). A soft sensor is a model learned from the first kind to estimate the others; the notebook builds a simple one that tracks the simulated heating value on an unseen test segment. Such models are early-warning assistants; people still make the final call.

---

| 檔案 File | 說明 |
|---|---|
| `notebook.ipynb` | 產生影片中的每一張資料圖（seed 2026） |
| `data/v03.json` | notebook 匯出、給影片動畫使用的資料 |
| `figures/` | 本文使用的圖，皆由 notebook 產生 |

資料皆為**模擬資料，非實廠數據**，不代表任何一座真實焚化廠；起火、堆置量與熱值等事實的來源見影片說明欄。本文與影片腳本由 AI 協助整理，內容經作者查證。
All data are simulated and do not describe any real plant. Text drafted with AI assistance and checked by the author.
