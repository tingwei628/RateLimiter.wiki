Let's Encrypt 在面對迅速增長的憑證申請需求時，如何提升其 **速率限制（rate limits）** 系統的擴展性。以下是裡面提到的演算法與架構重點分析：

---

## 1. 使用 Redis + GCRA 演算法

### 為什麼選擇 Redis：

* Redis 的高吞吐量與低延遲適合儲存頻繁變動的速率限制狀態。
* 它支援每鍵 TTL（time-to-live），能自動移除過期資料，減少資料庫負擔。
* 支援原子操作與 pipeline，可在高併發情況下有效維護計數器和鍵值初始化邏輯 ([[letsencrypt.org](https://letsencrypt.org/2025/01/30/scaling-rate-limits/?utm_source=chatgpt.com)][1])。

### 為什麼選擇 GCRA（Generic Cell Rate Algorithm）：

* GCRA 是一種連續、動態的流量控制演算法，比傳統的「滑動視窗」更靈活。
* 定義了兩個核心參數：

  * **Emission Interval**：幾秒之內允許平均多少請求（例如 1 秒允許一請求）。
  * **Burst Tolerance**：允許一次性短暫突發請求的容量。
* 每次請求，系統使用「理論到達時間（TAT）」來判斷是否允許請求：

  * 若現在時間 ≥ TAT → 請求允許，TAT 增加 emission interval；
  * 若現在時間 + burst tolerance ≥ TAT → 也允許，但會消耗突發容量；
  * 若不滿足以上條件 → 請求拒絕，伺服端可在 `Retry-After` 回覆標頭中提示剩餘等待時間。
* GCRA 可以自動「填充」容量，無需等待整個窗口重置，使重試更流暢且即時 ([[letsencrypt.org](https://letsencrypt.org/2025/01/30/scaling-rate-limits/?utm_source=chatgpt.com)][1])。

### 優勢與效果：

* **儲存效益高**：只需儲存單一 TAT 時間戳，計算只需簡單算術。
* **性能提升**：減少 MariaDB 壓力、讀寫延遲與表格膨脹問題；服務穩定性與擴展性顯著提升 ([[letsencrypt.org](https://letsencrypt.org/2025/01/30/scaling-rate-limits/?utm_source=chatgpt.com)][1])。
* **使用者體驗更佳**：避免大批請求被一次拒絕，允許短突發並平滑跑量。

---

## 2. 與過往系統做對比

*舊系統* 使用 MariaDB 與固定窗口（sliding window）:

* 隨著請求量激增，資料表與索引體積龐大，效能下降，資料庫經常需要清除與重置。
* 在高峰時段系統負擔重，使用者等待時間長。

*新系統* 使用 Redis + GCRA：

* 降低資料庫負擔、更快速回應、高併發下表現穩定。
* 支援「準確流控」與「突發容忍」，兼顧公平與靈活。

---

## 小結：你可以這樣理解它的演算法構成

1. **Redis**：做為高效能資料暫存與操作的關鍵工具。
2. **GCRA 演算法**：結合 emission interval 與 burst tolerance，透過 TAT 計算管理請求速率與突發性，提供更流暢、公平、資源使用最經濟的速率限制機制。

如果你對 GCRA 的數學細節、Redis 的 pipeline 搭配、或是如何設定 emission interval 和 burst tolerance 有興趣，我很樂意繼續深入探討！

[1]: https://letsencrypt.org/2025/01/30/scaling-rate-limits/?utm_source=chatgpt.com "Scaling Our Rate Limits to Prepare for a Billion Active Certificates"