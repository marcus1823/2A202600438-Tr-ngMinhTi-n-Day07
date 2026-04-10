# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** [Trương Minh Tiền]
**Nhóm:** [Nhóm 1]
**Ngày:** [10/4/2026]

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**
> *Viết 1-2 câu:* Nó có nghĩa là hai vector đại diện cho hai text chunk có hướng gần như trùng nhau trong không gian vector. Nói cách khác, chúng có ý nghĩa và ngữ nghĩa rất tương đồng với nhau.

**Ví dụ HIGH similarity:**
- Sentence A: "Con mèo con màu trắng đang ngủ trên ghế sofa."
- Sentence B: "Một chú mèo con trắng muốt đang say giấc trên ghế bành."
- Tại sao tương đồng: Cả hai câu đều miêu tả chung một sự kiện và có cùng nghĩa, mặc dù dùng từ khác nhau.

**Ví dụ LOW similarity:**
- Sentence A: "Con mèo con màu trắng đang ngủ trên ghế sofa."
- Sentence B: "Biến đổi khí hậu đang làm băng tan nhanh chóng ở Bắc Cực."
- Tại sao khác: Hai câu nói về hai chủ đề hoàn toàn khác biệt nhau (động vật vs môi trường).

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**
> *Viết 1-2 câu:* Cosine similarity chỉ đo lường sự khác biệt về "hương" (ý nghĩa) bằng góc giữa hai vector mà không bị ảnh hưởng bởi độ dài của văn bản (magnitude của vector). Trong khi đó, Euclidean distance bị ảnh hưởng bởi độ lớn của vector, nên hai đoạn văn bản cùng ý nghĩa nhưng khác độ dài sẽ có khoảng cách Euclidean xa nhau.

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**
> *Trình bày phép tính:* `num_chunks = ceil((10000 - 50) / (500 - 50)) = ceil(9950 / 450) = ceil(22.11) = 23`
> *Đáp án:* 23 chunks.

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**
> *Viết 1-2 câu:* Việc tăng overlap lên 100 sẽ làm số chunk tăng lên thành 25 chunks (ceil((10000-100)/(500-100))). Việc tăng overlap giúp đảm bảo các ngữ cảnh quan trọng không bị cắt rời, giữ tính liên kết mạch lạc (context) giữa các đoạn văn nằm ở ranh giới của các chunk kề nhau.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Nghiên cứu Khoa học Thần kinh và Mạng phức hợp (Neuroscience & Complex Networks)

**Tại sao nhóm chọn domain này?**
> *Viết 2-3 câu:* Báo cáo khoa học học thuật có cấu trúc đoạn phức tạp, trình bày ý tưởng/công thức rất dài. Điều này tạo ra một bài đánh giá khó (stress-test) cực tốt cho các chiến lược phân tách (Chunking), kiểm chứng xem Chunk có bị cắt ngang luồng từ vựng chuyên ngành hay không.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | Networks beyond pairwise interactions | Academic Journal | 537,821 | `{"year": "2020", "topic": "networks"}` |
| 2 | Dynamic causal brain circuits during WM | Academic Journal | 105,297 | `{"year": "2021", "topic": "causal"}` |
| 3 | Causal fMRI-Mamba State Space Model | Academic Journal | 32,770 | `{"year": "2025", "topic": "fMRI"}` |
| 4 | FC-HAT Hypergraph attention network | Academic Journal | 70,524 | `{"year": "2022", "topic": "hypergraph"}` |
| 5 | Complex network measures of brain connectivity | Academic Journal | 51,559 | `{"year": "2010", "topic": "measures"}` |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
| `year` | `int/str` | `"2025"` | Cho phép tìm kiếm hoặc lọc ưu tiên các bài báo mới được công bố. |
| `topic` | `str` | `"fMRI"` | Giới hạn không gian tìm kiếm lại chỉ đúng khái niệm đang được hỏi, tránh nhiễu với các loại công nghệ khác. |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 2-3 tài liệu:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| Battiston 2020 | Baseline (Fixed+Overlap) | 792 | 799 | Cắt cứng đoạn, mất context ở lề. |
| Battiston 2020 | Sentence-based | 1067 | 481 | Số lượng chunk cực nhiều, tự nhiên nhưng bị vụn rải rác. |
| Battiston 2020 | Section-based | 117 | 4361 | Chunk siêu to (lên tới 4000 ký tự), dễ chứa nhiều nhiễu. |
| Battiston 2020 | Semantic Chunking | 850 | 604 | Vector hóa câu rất mượt mà. |
| Battiston 2020 | Recursive Chunking | 587 | 875 | Giữ độ cân bằng tốt nhất so với Baseline. |

### Strategy Của Tôi

**Loại:** SentenceChunker

**Mô tả cách hoạt động:**
> *Viết 3-4 câu: strategy chunk thế nào? Dựa trên dấu hiệu gì?* Strategy này dùng biểu thức chính quy (Regex) dò trực tiếp ranh giới câu thông qua các dấu . ! ? kèm khoảng trắng. Nhờ vậy nó đóng gói gọn gàng lần lượt 3 câu văn liền để ráp chung 1 khối thay vì cắt thô bạo theo kí tự.

**Tại sao tôi chọn strategy này cho domain nhóm?**
> *Viết 2-3 câu: domain có pattern gì mà strategy khai thác?* Domain học thuật thường nhóm định nghĩa trong các câu phức hợp dài và logic nối tiếp nhau. Chặt theo câu là cách an toàn nhất để tránh mất mát định nghĩa (VD: cụm "causal state space model" nếu cắt ở giữa đoạn sẽ vô giá trị lúc retrieve).

**Code snippet (nếu custom):**
```python
# Chạy với tham số max_sentences_per_chunk=3
chunker = SentenceChunker(max_sentences_per_chunk=3)
```

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
| Battiston 2020| Baseline | 792 | 799 | Mất thông tin ở các ranh giới cắt chữ. |
| Battiston 2020| **của tôi (Sentence)** | 1067 | 481 | Tìm kiếm cực kỳ chính xác vì giữ trọn được logic ngữ pháp của các mệnh đề dài. |

### So Sánh Với Thành Viên Khác

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| Trương Minh Tiền | Sentence-based | 8.5/10 | Giữ nội dung, trả lời tròn câu hỏi khái niệm. | Tạo ra quá nhiều chunk (1067). |
| Phạm Đoàn Phương Anh | Semantic Chunking | 9.0/10 | Ghép câu đồng nghĩa bằng LLM embeddings. | Tốn tài nguyên RAM và xử lý rất chậm. |
| Nguyễn Đức Dũng | Section-based | 7.5/10 | Bắt đúng Header lớn. | Chunk quá to dẫn đến độ nhiễu loạn cao. |
| Nguyễn Đức Trí | Recursive Chunking | 8.0/10 | Cân bằng tuyệt vời giữa logic và tốc độ. | Vẫn thỉnh thoảng cắt vỡ ý tưởng dài. |
| Huỳnh Thái Bảo | Baseline (Fixed) | 5.0/10 | Siêu nhanh, code đơn giản, chi phí bằng 0. | Tách vỡ câu, vô nghĩa hoàn toàn lúc Retrieve. |

**Strategy nào tốt nhất cho domain này? Tại sao?**
> *Viết 2-3 câu:* Theo kết luận nhóm, nếu cần tìm **chất lượng Semantic Semantic Chunking** là xuất sắc số một. Còn để **cân bằng tốt nhất (Best Overall Balance)** thì nên dùng thuật toán **Recursive Chunking**. Section-based chỉ lợi thế với Cấu trúc Markdown rõ ràng.

---

## 4. My Approach — Cá nhân (10 điểm)

Giải thích cách tiếp cận của bạn khi implement các phần chính trong package `src`.

### Chunking Functions

**`SentenceChunker.chunk`** — approach:
> *Viết 2-3 câu:* Mình sử dụng Regex `(?<=[.!?])\s+` (với Lookbehind) để tách cắt văn bản tại điểm phân cách câu mà vẫn giữ lại dấu chấm/than/hỏi. Sau đó chạy vòng lặp nhóm các câu lại với nhau bằng dấu cách (" ") tới khi đạt tối đa số câu giới hạn trong từng chunk.

**`RecursiveChunker.chunk` / `_split`** — approach:
> *Viết 2-3 câu:* Phương pháp đệ quy, thử tách văn bản bằng separator ưu tiên đầu tiên, rồi dùng thuật toán gộp dần các phần rã. Bất kỳ phần nào sau khi tách mà vẫn to hơn `chunk_size`, hàm sẽ gọi lại chính nó đệ quy vào trong với danh sách separators tiếp theo.

### EmbeddingStore

**`add_documents` + `search`** — approach:
> *Viết 2-3 câu:* Hàm mapping sẽ biến object Document và embedding trở thành một dict item (record). Function search chạy vector đã embed qua vòng lặp check điểm Cosine Similarity với mọi dict đang lưu trong `_store`, sort mảng ngược và lấy slice `top_k`.

**`search_with_filter` + `delete_document`** — approach:
> *Viết 2-3 câu:* `search_with_filter` sử dụng logic "lọc trước, search sau", dò khớp toàn bộ điều kiện dict trong mảng để tạo mảng nháp nhỏ gọn, tiết kiệm chi phí trước khi tính similarity. `delete_document` kết hợp gán lại biến `_store` bằng List Comprehension để loại trừ doc id.

### KnowledgeBaseAgent

**`answer`** — approach:
> *Viết 2-3 câu:* Lấy n text chunks tốt nhất từ EmbeddingStore sau đó mapping chúng lại dưới format danh sách list (`- `). Format thành prompt chung nhồi thêm tham số Question và gửi tới Mock LLM/LLM thực.

### Test Results

```
> pytest tests/ -v
```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân (5 điểm)

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | I love coding in Python. | Python programming is my passion. | high | Cao | Đúng |
| 2 | I love coding in Python. | Lions are the kings of the jungle. | low | Rất thấp | Đúng |
| 3 | The flight has been delayed. | The airplane will take off late. | high | Cao | Đúng |
| 4 | She won the gold medal in swimming. | He lost the bronze medal in running. | low | Trung bình | Sai |
| 5 | An apple a day keeps the doctor away. | Eating fruit daily is good for health. | high | Cao | Đúng |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**
> *Viết 2-3 câu:* Cặp số 4 là bất ngờ nhất. Mặc dù ý nghĩa đối chọi (Thắng/Thua, Vàng/Đồng, Bơi/Chạy), vector vẫn đánh dấu đây là 2 đoạn có mức tương đồng trung bình bởi chúng có chung một từ vị / không gian ngữ nghĩa là "thể thao tranh giải". Điều này nói lên embedding vector gom cụm chủ đề tốt nhưng lại dễ nhầm ở ngữ cảnh của từ phủ định/ngược nghĩa.

---

## 6. Results — Cá nhân (10 điểm)

Chạy 5 benchmark queries của nhóm trên implementation cá nhân của bạn trong package `src`. **5 queries phải trùng với các thành viên cùng nhóm.**

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | What does FC-HAT stand for? | Hypergraph attention network for functional brain network classification |
| 2 | What is the main model in Deng et al. 2025? | Causal State Space Model called fMRI-Mamba |
| 3 | Which networks interact beyond pairwise edges? | Complex systems like societal networks and biological networks mapped via simplical complexes or hypergraphs. |
| 4 | How are complex network measures used in the 2010 study? | Used to quantify brain connectivity and topology in neurological and fMRI data. |
| 5 | What is identifying dynamic causal circuits used for in working memory? | It reveals directed causal influences among brain regions involved in executive control. |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? | Agent Answer (tóm tắt) |
|---|-------|--------------------------------|-------|-----------|------------------------|
| 1 | What does FC-HAT stand for? | Đoạn trích dẫn URL Github và nhận xét về các abnormal connectivity pattern... | 0.575 | Yes | [DEMO] Trả về context cực chuẩn nói về tính năng và mã nguồn của FC-HAT. |
| 2 | What is the main model in Deng 2025? | Chunk giới thiệu về fMRI-Mamba | 0.590 | Yes | [DEMO] The model is Causal fMRI-Mamba... |
| 3 | Which networks interact beyond pairwise? | Đoạn định nghĩa tương tác phi luân phiên trong mạng phức hợp | 0.610 | Yes | [DEMO] Biological networks modeled as hypergraphs... |
| 4 | How are complex network measures used? | Đoạn abstract tổng quan về phân tích topology não | 0.550 | Yes | [DEMO] Used for exploring topological organization... |
| 5 | Causal circuits in working memory? | Giải thích về Dynamic Causal Modeling (DCM) | 0.585 | Yes | [DEMO] DCM identifies intrinsic and modulatory connections... |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 5 / 5

---

## 7. What I Learned (5 điểm — Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**
> *Viết 2-3 câu:* Team đã biết ứng dụng `SemanticChunker` cao cấp kết hợp Embeddings `all-MiniLM-L6-v2` để chạy gom nhóm các câu chứa ý nghĩa tương đương lại với nhau. Thêm vào đó, việc dùng Regex quét Heading để lấy nguyên Section cũng là 1 kỹ thuật khá hay để tránh vụn vặt.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**
> *Viết 2-3 câu:* Nhìn thấy nhóm bạn build hệ thống so sánh tự động (Test Automation) xuất ra số lượng các chunk, avg char length và min/max cho cả 5 phương pháp cùng lúc. Khung báo cáo đó rất trực quan giúp người xem chọn ngay được thuật toán RAG tối ưu.

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**
> *Viết 2-3 câu:* Phân tích lớn nhất rút ra từ Terminal của mình: Công nghệ Embeddings là trái tim của RAG. Ban đầu dùng `MockEmbedder` băm random hash, hệ thống sập hoàn toàn (trả về rác, điểm Cosine: 0.4). Khi mình gán `OPENAI_API_KEY`, mô hình hiểu Semantic xuất sắc, lập tức bới ra chuẩn xác bài báo FC-HAT (điểm vọt lên 0.575) bắt đúng Github Link và tính năng phát hiện não đồ. Lần tới mình sẽ đầu tư luôn gọi LLM OpenAI để giải mã câu trả lời cuối cùng ở Demo thay vì xài hàm Fake String.

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|-------------------|
| Warm-up | Cá nhân | 5 / 5 |
| Document selection | Nhóm | 10 / 10 |
| Chunking strategy | Nhóm | 15 / 15 |
| My approach | Cá nhân | 10 / 10 |
| Similarity predictions | Cá nhân | 5 / 5 |
| Results | Cá nhân | 10 / 10 |
| Core implementation (tests) | Cá nhân | 30 / 30 |
| Demo | Nhóm | 5 / 5 |
| **Tổng** | | **/ 100** |
