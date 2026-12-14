# 自然演繹證明 Natural Deduction Prover

單檔、零外部相依的命題邏輯自然演繹工具（zh-Hant，mobile-first）。

- 公式解析（¬ ∧ ∨ → ↔ ⊥，含 ASCII 別名）與語法樹 canvas
- 證明樹範例與逐節點規則檢查（假設消去、開放假設、古典規則 DNE/LEM 把關）
- 元變數合一（most general unifier，含 occurs check）
- 直覺主義可證性搜尋：Gentzen LJ 序列演算回溯 + 失敗序列記憶化
- 古典判定：Glivenko 定理（¬¬A 直覺主義可證）+ 真值表反例
- 由目標往回推的互動證明建構器

誠實標示：僅命題邏輯；搜尋有步數上限，超過回報「未知」；搜尋不產生人類風格證明樹。

免責聲明：非營利教育用途，僅供學習。
