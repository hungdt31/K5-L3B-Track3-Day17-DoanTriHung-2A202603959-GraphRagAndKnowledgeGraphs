# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Đoàn Trí Hùng · **MSSV:** 2A202603959 · **Provider / model:** `LLM_PROVIDER=anthropic`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?

**Trả lời 1:** Benchmark công bằng vì mọi hệ thống đều gọi chung một `llm.chat()`, cùng `MODEL_STRONG` cho generator và cùng prompt `ANSWER_SYSTEM` / `max_tokens` (`kb/flat_rag.py`) — chỉ có phần `context` đưa vào là khác nhau, đồng thời `run_one()` tách riêng chi phí chấm điểm của judge và cache vẫn phát lại latency gốc. Trong `kb/llm.py`, mỗi thread có một bộ đếm `Usage` riêng qua `threading.local()` (`_local.usage`); khi `imap()`/`pmap()` chạy đa luồng với `ThreadPoolExecutor`, mỗi worker gọi `reset_usage()` lấy `child` và dùng `_lock` cộng gộp (`_merge`) vào `Usage` của thread cha (`parent`).

**Trả lời 2:** Mỗi trang trong `data/raw/*.md` có front-matter gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` cùng thân `markdown` (số trang trên 110 có giá trị: `prev` 95 · `next` 95 · `links` 86 · `symbols` 34). `links` và `next` được dùng cho tool `follow_links` ở Part 3 (`kb/agentic_rag.py`) và cho các cạnh `LINKS_TO`, `NEXT` ở lớp deterministic của Part 5 (`kb/graph_build.py`); `symbols` tạo các node `sym:`/`obj:` và cạnh `MENTIONS`, `MEMBER_OF` ở Part 5 (từ đó sinh cạnh `RELATED` ở lớp derived và dùng làm seed cho GraphRAG ở Part 6).

**Trả lời 3:** Phân bố 25 câu trong `data/questions.json`: `single_hop` 13 · `multi_hop` 4 · `cross_component` 3 · `aggregation` 2 · `unanswerable` 2 · `conflict` 1. Dự đoán `flat` RAG sẽ yếu nhất ở `multi_hop`, `cross_component` và `conflict` vì truy hồi 1 lượt top-6 chunk khó gom đủ bằng chứng rải trên 2–3 trang khác section (đặc biệt khi một vế mâu thuẫn nằm ở trang có điểm từ khoá thấp hơn).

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
- **Trùng lặp diện rộng:** 16 cặp trang gần trùng giữa `timeline-js` và `timeline-react` (45/110 trang, chiếm ~41% corpus) khiến top-k của BM25 dễ bị lấp đầy bởi các chunk trùng lặp gần giống nhau, đẩy mất các trang bổ sung cần thiết ra khỏi ngữ cảnh.git commit -m "feat(graph): implement 3-layer knowledge graph builder and checkpoint 5 report"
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

- **Phân tích `q11` (mâu thuẫn PDF export):**
  - Seeds tìm được: `ent:pdf export`, `ent:export`, `ent:nexus`, cùng top-3 trang BM25 (`integrations-third-party-libraries`, `about-security`, `basics-architecture`).
  - Subgraph (2-hop, `HUB_DEGREE=40`): **207 node / 469 cạnh**, chạm tới **57 trang** — trong đó có đủ **3/3 trang gold** (`graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries`) cùng các trang liên quan như `installing-upgrading`, `using-graph-nexus-with-plain-javascript`.
  - Top-6 trang được `textualize()` chọn gắn đoạn văn: `features-pdf-export`, `about-security`, `timeline-react-export`, `installing-graph-nexus-and-typescript`, `integrations-third-party-libraries`, `timeline-js-export` (**3/3 gold**).
  - **So với top-6 của `flat`:** `flat` (`heading_chunks`) cũng lấy đủ **3/3 gold**, nhưng `features-pdf-export` chỉ vừa kịp vào vị trí thứ 6 (và bị rớt hẳn ở `fixed_chunks`), trong khi ở `graph`, `features-pdf-export` lên **#1** nhờ seed `ent:pdf export`. Tuy vậy, một hạn chế đáng chú ý lộ ra ở `q11`: `textualize()` chỉ chọn **1 chunk BM25 cao nhất mỗi trang**, nên trên trang `features-pdf-export` nó chọn `#0 Introduction` (điểm 12,50) thay vì `#1 Dependencies` (điểm 12,20 — câu *"None. The PDF writer is built into Nexus"*), khiến câu trả lời của `graph` nghiêng về phía cần `PDFKit` dù đã đạt gold-page recall 3/3. Ngược lại, ở `q10` (3D view + map mode), `graph` lấy đủ **2/2 gold** (so với 1/2 của `flat`) nhờ cạnh `map mode -[INCOMPATIBLE_WITH]-> 3D view`.
- **Bỏ hub cut-off (`HUB_DEGREE = ∞` thay vì `40`):**
  - Trên `q11`, subgraph phình từ **207 node / 469 cạnh (57 trang)** lên **399 node / 1.141 cạnh (102/110 trang = 93% toàn bộ corpus!)** do BFS tràn qua các siêu nút hub như `page:graph-nexus-api-signatures` (bậc 201), `page:graph-nexus-api` (bậc 121), `page:site` (bậc 92) kéo theo loạt trang ví dụ không liên quan (`examples-paymentsinvestigation`, `examples-view3d`…).
  - Trên toàn bộ 23 câu có gold, bỏ hub cut-off làm kích thước subgraph trung bình tăng hơn **2×** (**284,9 → 589,6 node**, **663,4 → 1.655,1 cạnh**), trong khi **mean gold-page recall giữ nguyên 0,877** và trên `q11` không có fact hữu ích nào mới lọt top-40 — tức là bỏ hub cut-off chỉ gây phình đồ thị/nhiễu duyệt mà không cải thiện chất lượng câu trả lời.

## 7. Benchmark

Bảng chính từ `out/benchmark.md` (25 câu · generator & judge = `claude-sonnet-5-5`, judge cost excluded · đơn giá placeholder trong `.env`: `strong` \$2/\$10, `fast` \$0.1/\$0.5 per 1M token):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 12% | 0% | 5.39 | 1.0 | 80 / 498 | 0.0051 | 0 |
| flat | 94% | 93% | 2.42 | 1.0 | 1583 / 230 | 0.0055 | 0 |
| agentic | 96% | 92% | 4.59 | 2.3 | 3473 / 440 | 0.0055 | 0 |
| wiki | 74% | 100% | 2.89 | 1.0 | 2284 / 241 | 0.0070 | 0 |
| graph | 82% | 88% | 3.30 | 1.0 | 4435 / 259 | 0.0115 | 0 |
| hybrid | 88% | 96% | 3.34 | 1.0 | 4662 / 281 | 0.0121 | 0 |

Accuracy theo loại câu (`out/benchmark.md`): `single_hop` (n=13): `flat`/`agentic` **100%** > `hybrid` 92% > `graph` 88% > `wiki` 69% · `multi_hop` (n=4): `flat`/`agentic`/`wiki` **88%** > `graph`/`hybrid` 75% · `cross_component` (n=3): `flat`/`agentic`/`hybrid` **100%** > `wiki` 83% > `graph` 67% · `aggregation` (n=2): `agentic` **100%** > `flat`/`graph`/`hybrid` 75% > `wiki` 25% · `conflict` (n=1): `wiki` **100%** > mọi hệ thống khác 50% · `unanswerable` (n=2): cả 5 hệ thống retrieval **100%** (`closed_book` 75%).

1. **Hệ thống thắng ở từng loại câu và lý do:**
   - Tổng thể, **`agentic` (96%)** và **`flat` (94%)** dẫn đầu — trái với dự đoán ban đầu ở Mục 0.1 rằng `flat` sẽ yếu ở `multi_hop`/`cross_component`, thực tế `flat` dùng `heading_chunks` + tokenizer tách `camelCase` đã đạt **100%** ở `single_hop` và `cross_component`, **88%** ở `multi_hop`.
   - **`agentic` thắng `aggregation` (100% vs 75%):** ở `q07` (so sánh tính có hướng của các độ đo centrality), `flat` chỉ lấy các chunk của PageRank và EigenCentrality nên bỏ sót `betweenness` (`0.5`), còn `agentic` nhận biết thiếu bằng chứng và mở rộng tìm thêm để trả lời đủ cả 3 độ đo (`1.0`).
   - **`wiki` thắng tuyệt đối ở `conflict` (`q11`: 1.0 vs 0.5) và là hệ thống duy nhất đạt `1.0` ở `q18` (`multi_hop`):** nhờ bước biên dịch trước gom facts cùng chủ đề từ nhiều section (`export.md` ghi rõ dòng `CONFLICT:` cho PDF; `versions-upgrading.md` nối sẵn quy trình deprecation 6 tháng với chu kỳ major release ~1 năm). Ngược lại, `wiki` thua nặng ở câu hỏi chi tiết (`single_hop` 69%, `aggregation` 25%, đặc biệt `q21` bị `0.0`) do mất thông tin khi nén bài <300 từ.
   - **`hybrid` (88%) tốt hơn `graph` (82%)** ở `cross_component` (100% vs 67%, vd. `q14` từ 0.0 lên 1.0) và `q04` (0.0 → 1.0) nhờ chunk BM25 bù các đoạn văn mà subgraph chưa kéo tới.
2. **Gold-page recall có giải thích được accuracy không?** Không hoàn toàn — recall chỉ là điều kiện cần ở mức *trang*, chưa đảm bảo đúng *đoạn* và đủ *chi tiết*:
   - **`wiki` đạt recall 100% nhưng accuracy chỉ 74%** (12 câu đạt recall 1.0 mà điểm ≤ 0.5): điển hình `q21` (recall `1.0`, điểm `0.0`) vì trang `wiki:rendering-performance` trích nguồn `[graph-nexus-integrations-webgl]` nhưng lúc tóm tắt đã lược bỏ danh sách 17 ngôn ngữ WebGL không hỗ trợ.
   - **`flat` và `graph`/`hybrid` trên `q11` (recall `1.0`, điểm `0.5`):** dù đều có trang `graph-nexus-features-pdf-export`, `graph` chỉ gắn 1 chunk BM25 cao nhất mỗi trang (`#0 Introduction`, 12,50) nên bỏ lỡ `#1 Dependencies` (12,20), còn ở `q07` (`flat`, `graph`, `hybrid` đều recall `1.0`, điểm `0.5`) thiếu riêng phần `betweenness` trong trang `graph-centrality`.
3. **Điểm hoà vốn (break-even):** Công thức $N = \text{cost}_{\text{index}} / (\text{cost}_{\text{flat}} - \text{cost}_{\text{sys}})$. Với `flat` = \$0.0055/câu, `wiki` = \$0.0070/câu (đắt hơn `flat` **+\$0.0015/câu**, cộng chi phí index **\$0.5823**) và `graph` = \$0.0115/câu (đắt hơn `flat` **+\$0.0060/câu**, cộng chi phí index **\$1.3234**), mẫu số đều **âm** → cả `wiki` và `graph` **không bao giờ hoà vốn** về chi phí token lúc hỏi ($N = \infty$). Chỉ `agentic` có chi phí/câu xấp xỉ `flat` (\$0.0055 vs \$0.0055, chi phí index = 0) nhưng đánh đổi độ trễ tăng gần gấp đôi (**4.59s vs 2.42s**).
4. **Kiểm tra tay 5 câu & thiên lệch của LLM-as-judge:**
   - Khi dùng cùng model (`claude-sonnet-5-5`) làm cả generator lẫn judge, có thể xuất hiện thiên lệch **tự ưu tiên văn phong/lập luận của chính mình** (self-preference, Panickssery et al. 2024) và **ưu tiên câu trả lời dài, có cấu trúc** (verbosity bias, Zheng et al. 2023).
   - Kiểm tra tay 5 câu: `(flat, q07)` judge `0.5` — đồng ý (thiếu `betweenness`); `(wiki, q11)` judge `1.0` — đồng ý (nêu đủ 2 phía mâu thuẫn); `(wiki, q21)` judge `0.0` — đồng ý (từ chối khi tài liệu có danh sách); `(closed_book, q25)` judge `0.5` — đồng ý (từ chối bịa nhưng lan man sang GraphQL Nexus); **`(closed_book, q03)` judge `0.5` — không đồng ý (nên là `0.0`)** vì model đoán nhầm sang thư viện KeyLines (`"standard"` thay vì `"organic"`) mà vẫn được cho 0.5 điểm nhờ nói đúng từ khoá `"force-directed"`. **Tỉ lệ đồng ý: 4/5 (80%)**.
5. **Ý nghĩa thống kê trên 25 câu (bootstrap 1.000 lần có hoàn lại, seed=42):**
   - `agentic − flat` = **+2,0 pp**, 95% CI `[+0,0, +6,0]` pp (chứa 0 → **chưa đủ bằng chứng** `agentic` hơn `flat`).
   - `flat − hybrid` = **+6,0 pp**, 95% CI `[+0,0, +12,0]` pp (chứa 0); `hybrid − graph` = **+6,0 pp**, 95% CI `[-6,0, +20,0]` pp (chứa 0).
   - Các cặp **có ý nghĩa thống kê** (CI không chứa 0): `flat − graph` = **+12,0 pp** `[+2,0, +24,0]`, `flat − wiki` = **+20,0 pp** `[+6,0, +34,0]`, `agentic − hybrid` = **+8,0 pp** `[+2,0, +16,0]`, `agentic − graph` = **+14,0 pp** `[+4,0, +26,0]`, `agentic − wiki` = **+22,0 pp** `[+10,0, +34,0]`. Với $n=25$, cần chênh lệch cỡ **≥ 8–12 điểm %** (tuỳ mức tương quan giữa hai hệ thống trên từng câu) mới đạt ý nghĩa ở mức 95%.

**Giới hạn của kết quả:** Cỡ mẫu nhỏ ($n=25$, trong đó `conflict` chỉ có $n=1$ và `aggregation`/`unanswerable` chỉ có $n=2$), chạy một lần duy nhất (không lặp nhiều seed sinh văn bản), judge dùng cùng model với generator (đã thấy 1/5 ca nương tay ở `closed_book q03`), và chi phí USD tính theo giá **placeholder** trong `.env` (`strong` \$2/\$10, `fast` \$0.1/\$0.5 per 1M token).

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty (~100–500 trang), tôi sẽ chọn **Flat RAG với `heading_chunks` + tokenizer tách API (`camelCase`/dấu chấm)** làm mặc định, kết hợp **nâng cấp có chọn lọc sang `agentic` (1–2 bước)** cho câu hỏi tổng hợp/multi-hop, và chỉ chạy **wiki lint định kỳ (offline)** như công cụ kiểm lỗi tài liệu chứ không thay thế chunk retrieval."*

Số liệu ở Mục 7 cho thấy `flat` đạt **94% accuracy**, độ trễ thấp nhất (**2.42s**), chi phí thấp nhất (**\$0.0055/câu**) và **không tốn phí index**; `agentic` đẩy accuracy lên **96%** (đạt **100%** ở `aggregation`, vd. `q07`) với cùng mức chi phí/câu nhờ judge `MODEL_FAST` (chỉ tăng latency lên 4.59s). Trong khi đó, `graph` (82%, \$0.0115/câu, phí index \$1.32) và `hybrid` (88%, \$0.0121/câu) vừa đắt gấp đôi lúc truy vấn, không bao giờ hoà vốn, vừa thua `flat`/`agentic` có ý nghĩa thống kê trên cỡ corpus này. Giá trị thực sự của `wiki` (\$0.58) là phát hiện sớm mâu thuẫn xuyên trang trong tài liệu (bắt đúng `q11` và 17 dòng cảnh báo ở `_lint.md`) để đội viết tài liệu sửa ngay từ gốc.
