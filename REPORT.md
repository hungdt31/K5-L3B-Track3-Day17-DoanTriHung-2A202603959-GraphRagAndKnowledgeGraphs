# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Đoàn Trí Hùng · **MSSV:** 2A202603959 · **Provider / model:** `LLM_PROVIDER=anthropic`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?

**Trả lời 1:** _[tự viết]_

**Trả lời 2:** Số trang (trên 110) có giá trị ở từng trường: `prev` 95 · `next` 95 · `links` 86 · `symbols` 34. _[tự viết: dùng ở phần nào]_

**Trả lời 3:** `single_hop` 13 · `multi_hop` 4 · `cross_component` 3 · `aggregation` 2 · `unanswerable` 2 · `conflict` 1. _[tự viết: dự đoán và lý do]_

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |
| **Tổng** | **110** |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41.246 ký tự) / `examples-teammessages` (105 ký tự); trung vị 2.836 ký tự · Số cặp gần trùng: **17 cặp** (shingle 5 từ, Jaccard ≥ 0,5), trong đó **16 cặp khác section** đều giữa `timeline-js` ↔ `timeline-react` (cao nhất `handling-time` 0,978 và `time-zones` 0,967) và 1 cặp cùng section (`react` ↔ `vue` 0,568); nếu tính theo Jaccard tập từ ≥ 0,5 là 24 cặp (19 cặp khác section) · Top symbol (số trang có link tới): `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), cùng 6 trang: `Chart.expand`, `Chart.merge`, `Chart.setProperties`, `Chart.options`, `Graph.neighbours`.

Nhận xét (đặc điểm làm chunk-level retrieval khó):
- **Trùng lặp diện rộng:** 16 cặp trang gần trùng giữa `timeline-js` và `timeline-react` (45/110 trang, chiếm ~41% corpus) khiến top-k của BM25 dễ bị lấp đầy bởi các chunk trùng lặp gần giống nhau, đẩy mất các trang bổ sung cần thiết ra khỏi ngữ cảnh.
- **Độ dài phân hóa mạnh & tri thức rải nhiều trang:** Trang dài nhất lớn gấp ~393 lần trang ngắn nhất (41.246 vs 105 ký tự), còn các symbol cốt lõi như `Chart.load` (12 trang) hay `Chart.layout` (10 trang) xuất hiện phân mảnh qua nhiều section (`basics`, `features`, `best-practices`, `integrations`), nên truy hồi độc lập ở mức chunk khó nối đủ ngữ cảnh cho câu hỏi multi-hop hoặc cross-component.
- **Mâu thuẫn nằm ở các section tách biệt:** Ví dụ về PDF export, `graph-nexus-features-pdf-export` viết không cần thư viện ngoài (*"The PDF writer is built into Nexus"*), nhưng `graph-nexus-about-security` và `graph-nexus-integrations-third-party-libraries` lại yêu cầu `PDFKit` / `SVG-to-PDFKit`; flat chunk retrieval dễ chỉ lấy trang `features` sát từ khóa nhất và bỏ sót trang chứa mâu thuẫn.

## 2. Chunking, BM25, flat RAG

Thống kê trên toàn bộ 23 câu hỏi có `gold_pages` (chạy `python -m out.compare_chunks`, top-6 BM25; bổ sung `no-crumb` = `heading` bỏ dòng breadcrumb để tách riêng tác dụng của breadcrumb):

| Câu hỏi | Loại | Gold page(s) | `fixed` top-6 (hạng đầu) | `heading` top-6 (hạng đầu) | `no-crumb` top-6 (hạng đầu) |
|---|---|---|---|---|---|
| `q01` | single_hop | `integrations-webgl` | 1/1 (#1) | 1/1 (#1) | 1/1 (#1) |
| `q06` | multi_hop | `features-self-links`, `features-graph-centrality` | 2/2 (#2) | 2/2 (#1) | 2/2 (#1) |
| `q09` | cross_component | `basics-map-mode`, `basics-combos` | 1/2 (#2) | 1/2 (#1) | 1/2 (#1) |
| `q10` | cross_component | `features-3d-view`, `basics-map-mode` | 1/2 (#3) | 1/2 (#1) | 1/2 (#5) |
| `q11` | conflict | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | 2/3 (#2) | **3/3 (#1)** | 3/3 (#1) |
| `q13` | single_hop | `timeline-js-migration` | 1/1 (#2) | 1/1 (#1) | 1/1 (#1) |
| `q18` | multi_hop | `about-deprecation-process`, `installing-upgrading` | 1/2 (#2) | 1/2 (#4) | 1/2 (#3) |
| **Tổng 23 câu** | — | — | **recall 92%, MRR 0.86, 6.654 ký tự/câu** (499 chunk) | **recall 93%, MRR 0.95, 3.673 ký tự/câu** (808 chunk) | **recall 93%, MRR 0.89, 3.634 ký tự/câu** (808 chunk) |

- **Chiến lược nào tốt hơn:** `heading_chunks` vượt trội hơn `fixed_chunks` — đưa đủ toàn bộ gold page vào top-6 ở **20/23** câu (so với **19/23** của `fixed`, nổi bật là `q11` lấy đủ cả 3/3 trang mâu thuẫn PDF trong khi `fixed` bỏ sót `features-pdf-export`), đồng thời nâng **MRR từ 0.86 → 0.95** và giảm gần một nửa dung lượng ngữ cảnh (**3.673 vs 6.654 ký tự/câu**).
- **Vai trò của breadcrumb:** Nhiều mục con không lặp lại tên tính năng trong thân đoạn — ví dụ `q10`, thân chunk `graph-nexus-features-3d-view#9` chỉ ghi *"Map mode is always 2D: `view3d` is ignored..."* mà không hề nhắc cụm `"3D view"`. Nhờ tiền tố `3D View > Limitations`, BM25 đưa đúng chunk này lên **#1**; khi bỏ breadcrumb (`no-crumb`), chunk tụt xuống **#5** và MRR chung giảm từ **0.95 → 0.89**.
- **Vai trò của tokenizer tách `camelCase` và `dotted.names`:** `tokenize()` vừa giữ nguyên định danh đầy đủ (`graphnexus.webglsupport`), vừa tách theo dấu chấm (`graphnexus`, `webglsupport`) và tách `camelCase` (`web`, `gl`, `support`). Nhờ đó BM25 khớp tốt cả khi câu hỏi nêu chính xác tên hàm (`chart.getAggregateInfo()` ở `q22`) lẫn khi diễn đạt tự nhiên (`"WebGL support"` ở `q01` khớp `webGLSupport`, `"self links"` ở `q05` khớp `selfLinks`).

## 3. Agentic loop

Trace trên 3 câu minh hoạ đủ cả **3 điều kiện dừng** của vòng lặp (đủ ngữ cảnh, hết `max_steps=4` có dùng `follow_links`, và bị kẹt `added=0`):

| Câu | Số bước | Chuỗi hành động (`[+added]`) | Dừng vì |
|---|---|---|---|
| `q01` (dừng ngay bước 1) | 1 | `answer()` | Đủ ngữ cảnh (`sufficient=True`); tìm thấy ngay `GraphNexus.webGLSupport()` |
| `q25` (phải `follow_links`, unanswerable) | 4 | `search("Svelte installation graph-nexus")[+4]` → `open_page("graph-nexus-timeline-js-getting-started")[+1]` → **`follow_links("graph-nexus")[+1]`** → `open_page("graph-nexus-installing-installing-graph-nexus")[+1]` | Hết ngân sách `max_steps=4` (`sufficient=False`) → trả lời từ chối *"The documentation does not cover this."* |
| `q24` (unanswerable) | 3 | `search("commercial license price per developer seat")[+1]` → `search("Graph Nexus pricing plans subscription license terms")[+3]` → `search("Graph Nexus commercial license seat pricing enterprise")[+0]` | Bị kẹt — hành động bước 3 không thêm bằng chứng mới (`added=0`, `sufficient=False`) → trả lời từ chối |

**Chi phí `agentic` so với `flat`** (đo trên 11 câu gồm `q01, q06, q09, q10, q11, q14, q17, q18, q23, q24, q25`):
- **Số lời gọi LLM:** `flat` luôn tốn **1** lời gọi (`strong`), còn `agentic` tốn thêm đúng `steps` lời gọi `fast` judge — trung bình **2.45 lời gọi/câu** (**+1.45** lời gọi; từ **2** lời gọi ở câu dừng bước 1 như `q01` đến **4–5** lời gọi ở câu unanswerable `q24`, `q25`).
- **Token & chi phí:** trung bình `agentic` dùng **4.177** token vào / **530** token ra (**+2.607 in / +321 out**, ~2,6× so với `flat`: 1.570 in / 210 out), nhưng tổng chi phí chỉ tăng **1,14×** (\$0.00598 vs \$0.00524/câu) vì judge chạy trên `MODEL_FAST` rẻ hơn `MODEL_STRONG` và `tool_search(k=4)` ban đầu gọn hơn `k=6` của `flat`. Tuy nhiên ở câu không có đáp án như `q25`, vòng lặp 4 bước làm chi phí vọt lên **3,95×** `flat` (\$0.01484 vs \$0.00376); đồng thời ở `q11`, judge sớm kết luận `sufficient=True` ngay bước 1 khi `k=4` mới có 2 trang cùng nói cần `PDFKit`, nên bỏ lỡ mâu thuẫn ở `features-pdf-export`.

## 4. Compiled wiki

- **Phát hiện mâu thuẫn (`data/wiki/_lint.md` — 17 dòng cảnh báo trên 22/22 bài chủ đề hoàn chỉnh, phát hiện 16 trang gần trùng `timeline-react-*` → `timeline-js-*`):**
  - Trích nguyên văn từ `data/wiki/export.md`:
    > `CONFLICT: PDF export is built in and needs no dependency, import or script tag [graph-nexus-features-pdf-export] vs Nexus includes extra dependencies for map mode and PDF export [graph-nexus-installing-using-graph-nexus-with-plain-javascript].`
  - Ngoài ra `data/wiki/dependencies-security.md` cũng phát hiện mâu thuẫn liên quan (`"no runtime dependencies" [site]` vs `Leaflet and PDFKit used by optional features [graph-nexus-integrations-third-party-libraries]`) cùng mâu thuẫn về yêu cầu obfuscation (`best-practices-obfuscation-requirements` vs `timeline-js-obfuscation-requirements`) và mặc định `showEventFolds` (`timeline-js-migration` vs `timeline-js-events`).
  - **Kiểm chứng trên trang gốc (`data/raw/`):** Hoàn toàn chính xác — `graph-nexus-features-pdf-export.md` ghi *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag"*, trong khi `graph-nexus-installing-using-graph-nexus-with-plain-javascript.md` ghi *"Nexus also includes extra dependencies for map mode and PDF export"*, còn `graph-nexus-about-security.md` và `graph-nexus-integrations-third-party-libraries.md` nêu rõ cần `PDFKit` (và tuỳ chọn `SVG-to-PDFKit`). Chạy `--ask` cho `q11`, wiki chỉ ra rõ cả hai phía mâu thuẫn thay vì chọn một phía.
- **Chi phí index wiki (`out/index_costs.json`):** **132** lời gọi LLM (110 `fast` + 22 `strong`), **318.403** token vào / **89.019** token ra, tổng thời gian LLM **509,3s**, ước tính **\$0.5823**.

## 5. Knowledge graph

Đồ thị đầy đủ (`out/graph.json`, 110 trang): **1.082 node** và **4.067 cạnh** (chi phí build: **110** lời gọi `strong`, **181.890** token vào / **95.963** token ra, **613,9s**, **\$1.3234**; bản `--no-llm` có 398 node / 1.398 cạnh):

| Nhóm | Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|---|
| **Node (1.082)** | `Symbol` (266), `Page` (110), `Section` (11), `Object` (11) | **398** | `deterministic` |
| **Node (1.082)** | `Feature` (199), `Option` (135), `Value` (89), `Component` (66), `Method` (66), `Library` (59), `Mode` (43), `Event` (27) | **684** | `llm` |
| **Cạnh (4.067)** | `MENTIONS` (434), `LINKS_TO` (347), `MEMBER_OF` (256), `IN_SECTION` (110), `NEXT` (95) | **1.242** | `deterministic` |
| **Cạnh (4.067)** | `CONFIGURED_BY` (256), `REQUIRES` (214), `PART_OF` (145), `DEFAULT_IS` (84), `ALTERNATIVE_TO` (73), `INCOMPATIBLE_WITH` (47), `IGNORES` (45), `REPLACED_BY` (25) | **889** | `llm` |
| **Cạnh (4.067)** | `MENTIONED_IN` (1.220), `RELATED` (716) | **1.936** | `derived` |

- **Tỉ lệ triple bị loại (trên tổng 889 triple thô LLM sinh ra từ 110 trang):** sai `relation` / thiếu `head`/`tail` **0%** (`0/889`), sai `evidence` **0%** (`0/889`, nhờ `claude-sonnet-5-5` tuân thủ tốt ontology đóng và trích nguyên văn); có **0,22%** (`2/889`, trên trang `timeline-react-state-management`) dùng loại thực thể ngoài danh mục (`Concept`) được chuẩn hoá về `Feature`.
- **3 triple hữu ích nhất:**
  1. `map mode -[INCOMPATIBLE_WITH]-> 3D view` (`[graph-nexus-features-3d-view]`, `"Map mode is always 2D: view3d is ignored while a map is shown."`) — trả lời trực tiếp câu cross-component `q10`.
  2. `centrality metrics -[IGNORES]-> self links` (`[graph-nexus-features-self-links]`, `"The centrality metrics (betweenness, closeness, eigenCentrality and pageRank) don't consider self links in their calculations"`) — nối thẳng hai vế của câu multi-hop `q06`.
  3. `PDF export -[REQUIRES]-> PDFKit` (`[graph-nexus-integrations-third-party-libraries]`, `"PDF export uses PDFKit and can also use SVG-to-PDFKit."`) — kết hợp với `PDF chart export -[REQUIRES]-> PDFKit` (`[graph-nexus-about-security]`) và các cạnh ở `[graph-nexus-features-pdf-export]` để lộ rõ mâu thuẫn ở `q11`.
- **1 triple sai lọt qua bộ lọc và vì sao lọt:** `organic (Feature) -[REQUIRES]-> view3d (Option)` trên `[graph-nexus-features-3d-view]` với evidence `"With view3d on, every layout has depth. organic, tweak and structural place nodes in 3D directly"` (tương tự `z -[IGNORES]-> 2D view` bị đảo ngược chiều). Về thực tế `organic` là layout 2D mặc định và **không** cần `view3d`; triple lọt lưới vì `REQUIRES` hợp lệ trong `RELATIONS`, các `type` hợp lệ trong `ENTITY_TYPES`, và chuỗi trích dẫn xuất hiện nguyên văn trên trang nên qua `evidence_ok()` — bộ lọc chỉ kiểm **cú pháp ontology + khớp từ vựng**, không kiểm được **chiều suy luận hay ngữ nghĩa**.

## 6. GraphRAG

- q11: trang nào lọt vào subgraph? So với top-6 của flat: …
- Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời): …

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)
