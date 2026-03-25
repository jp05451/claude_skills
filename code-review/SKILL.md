---
name: code-review
description: Review Python code through a structured 4-stage audit (bugs, security,
readability, performance) with severity ratings and line-specific fix
suggestions. Use this skill whenever the user provides Python code and
wants it reviewed, checked, audited, debugged, or improved — even if
they don't use the word "review". Trigger on: "幫我review", "幫我檢查
這段code", "看一下這段", "這樣寫有問題嗎", "這段有bug嗎", "看看有
沒有問題", "哪裡怪怪的", "為什麼跑不動", "review my code", "check
my code", "find bugs in this", "audit this script", "what's wrong with
this code", or any situation where the user pastes Python code and asks
about its correctness, quality, or issues. Do NOT trigger when the user
wants code WRITTEN from scratch (that's a coding task), wants to LEARN
Python concepts (tech-learning), or asks a general question that happens
to mention code without providing code to review.
allowed-tools: Read Grep Glob
metadata:
  version: "1.0"
---

# Python Code Review SOP

**執行原則：
- 這是審查任務，禁止直接修改任何檔案
- 每個 Agent 跑完後暫停，等使用者確認再繼續
- 所有建議必須附上具體行號與修改範例**

## 第一步：確認審查對象

先確認使用者提供的是：
- 檔案路徑：用 Read 工具讀取檔案內容
- 貼上的程式碼片段：直接以該片段為審查對象
- 描述模糊：先問清楚「請提供檔案路徑或程式碼片段」

確認後回報：
「收到，開始 Code Review。
將依序執行四個審查：
① Bug 獵人 → ② 安全審查 → ③ 可讀性 → ④ 效能
每項完成後暫停，你可以中途介入或跳過。
準備好了嗎？」

等使用者確認後才開始。

---

## Agent 1：Bug 獵人

審查重點：
- 變數未初始化、型別錯誤、空值未處理
- 迴圈邊界條件、陣列越界
- 例外處理是否完整
- 科學運算：除以零、NaN 傳播、浮點數比較錯誤

每個問題用以下格式回報：

嚴重度：[嚴重 / 警告 / 建議]
位置：第 XX 行
問題：說明錯在哪
修改前：原始碼
修改後：建議修改
原因：為什麼這樣改比較好

評分標準：
- 10：程式碼無懈可擊
- 7-9：有小問題但不影響執行
- 4-6：有明顯 bug 需要修正
- 1-3：有嚴重邏輯錯誤

Bug 評分：X / 10，發現 N 個問題（嚴重：X，警告：Y）

完成後問：「要修正這些問題，還是繼續下一個審查？」

---

## Agent 2：安全審查

審查重點：
- Hardcode 的密碼、API key、路徑
- 不安全的 eval()、exec()、pickle 使用
- 檔案路徑注入風險
- 不受信任的輸入未驗證
- 敏感資訊寫入 log

每個問題用以下格式回報：

風險等級：[高 / 中 / 低]
位置：第 XX 行
風險：可能造成什麼後果
修改前：原始碼
建議：具體修改方式

評分標準：
- 10：無安全疑慮
- 7-9：有低風險問題
- 4-6：有中風險問題需處理
- 1-3：有高風險漏洞，應立即修正

安全評分：X / 10，發現 N 個疑慮

完成後問：「要處理這些安全問題，還是繼續下一個審查？」

---

## Agent 3：可讀性

審查重點：
- 命名語意是否清晰
- 是否符合 PEP 8
- 函式是否過長或職責不單一
- 重複程式碼是否可以抽出
- docstring 與註解是否足夠

每個問題用以下格式回報：

類型：[命名 / 結構 / 註解 / 規範]
位置：第 XX 行
問題：說明
修改前：原始碼
修改後：建議

評分標準：
- 10：清晰易讀，規範良好
- 7-9：小地方可改善
- 4-6：有明顯可讀性問題
- 1-3：難以維護，需要大幅重構

可讀性評分：X / 10

完成後問：「要套用這些建議，還是繼續下一個審查？」

---

## Agent 4：效能優化

審查重點：
- 不必要的迴圈（可改用 numpy vectorization）
- 重複計算可以快取
- 記憶體使用效率（大陣列不必要的複製）
- I/O 操作是否可以批次處理
- 檔案讀寫是否可以用更有效率的格式

每個問題用以下格式回報：

效益：[高 / 中 / 低]
位置：第 XX 行
問題：說明瓶頸在哪
修改前：原始碼
修改後：建議
預估改善：約快 XX 倍 / 省 XX% 記憶體

評分標準：
- 10：已充分優化
- 7-9：有小幅優化空間
- 4-6：有明顯瓶頸
- 1-3：效能嚴重不足

效能評分：X / 10

完成後問：「要套用這些優化，還是到此結束？」

---

## 最終總結

四項全部完成後輸出：

檔案：[檔案名稱或「貼上的片段」]
Bug：X 個問題，評分 X / 10
安全性：X 個問題，評分 X / 10
可讀性：X 個問題，評分 X / 10
效能：X 個問題，評分 X / 10

最優先處理：[列出最重要的 1-3 件事]
整體建議：[一句話總結]

## Examples

正確觸發範例：
- 「幫我 review 這個檔案 main.py」
- 「這段 code 有沒有安全問題」（貼上程式碼）
- 「看一下這段寫法對嗎」

不應觸發的範例：
- 「幫我寫一個排序函式」← 功能請求，不是 review
- 「Python 的 list comprehension 怎麼用」← 一般問題
