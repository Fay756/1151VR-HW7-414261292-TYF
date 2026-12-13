1. 按下 Play 開始遊戲。
2. 移動滑鼠，盤子會跟著左右移動。
3. 接到金幣 +1000、銀幣 +100、銅幣 +10。
4. 沒接到的硬幣掉出畫面後會自動消失。
5. 倒數時間結束後，硬幣停止產生，畫面顯示最後的總金額。

- PlayerController：讓盤子跟著滑鼠左右移動，碰到硬幣時通知 Director 加錢，並刪除該硬幣。
- Coin：讓硬幣往下掉落，掉出畫面（低於 Destroy Y）時自動刪除。
- Factory：依照設定的時間和機率，在隨機位置產生硬幣。
- Director：計時、更新 UI、時間到時停止 Factory。

可以在 Inspector 調整的參數(以下)
Factory（產生器）
- Gold / Silver / Copper Prefab：三種硬幣的 Prefab。
- Interval：每隔幾秒產生一個硬幣。
- Speed：硬幣掉落速度。
- Gold Rate：金幣出現機率 0 到 1
- Silver Rate：銀幣出現機率 0 到 1
- 銅幣機率 = 1 - Gold Rate - Silver Rate（目前為 60%）。
- Min X / Max X：硬幣左右產生的範圍。
- Spawn Y：硬幣從多高的位置開始掉落。
- Spawn Z：硬幣產生的前後位置，要和盤子的 Z 一樣，否則接不到。

Coin（硬幣，在各 Prefab 上調整）
- Value：這個硬幣的金額。金幣 1000、銀幣 100、銅幣 10。
- Destroy Y：硬幣掉到這個高度以下就自動刪除。
- Speed：掉落速度（遊戲中會由 Factory 的 Speed 覆蓋）。

PlayerController（盤子）
- Min X / Max X：盤子可以移動的左右範圍。
- Director：用來通知加錢的 Director 物件。

Director（導演）
- Game Time：遊戲總秒數，預設30秒。
- Money Text / Timer Text：顯示金額與時間的 UI 文字。
- Factory：時間結束時要停止的產生器。
