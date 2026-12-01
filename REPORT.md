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

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| … | … | … | … |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| (dừng ngay bước 1) | | | |
| (phải `follow_links`) | | | |
| q24 hoặc q25 | | | |

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: …
- Chi phí index wiki (`out/index_costs.json`): … lời gọi, … token vào / … token ra.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| … | … | … |

- Tỉ lệ triple bị loại: sai ontology …%, sai evidence …%.
- 3 triple hữu ích nhất: …
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: …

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
