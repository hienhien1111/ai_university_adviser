# HỆ THỐNG GỢI Ý NGÀNH HỌC DỰA TRÊN RAG VÀ PGVECTOR CHO HỌC SINH TRUNG HỌC PHỔ THÔNG

**Tác giả:** Tô Minh Hiến, Nguyễn Thành Duy, Bùi Tuệ Mẫn  
*Đơn vị công tác: Trường Đại học Công nghiệp Việt-Hung*  
*Email: {tmhien, ntduy, btman}@viu.edu.vn*  

---

### Tóm tắt
Hằng năm, hơn 1 triệu học sinh trung học phổ thông tại Việt Nam bước vào kỳ thi tốt nghiệp THPT và xét tuyển đại học, nhưng có tới hơn 60% học sinh gặp khó khăn hoặc chọn sai ngành nghề do thiếu thông tin định hướng chuyên sâu. Các hệ thống tư vấn truyền thống thường chỉ dựa trên trắc nghiệm tính cách tĩnh hoặc tìm kiếm từ khóa cơ bản, chưa khai thác được ngôn ngữ tự do của học sinh và thiếu cơ chế đối khớp điểm thi thực tế. Bài báo này đề xuất một hệ thống gợi ý ngành học và trường đại học thông minh tích hợp kiến trúc thế hệ mới Retrieval-Augmented Generation (RAG) kết hợp công nghệ pgvector và mô hình ngôn ngữ lớn (LLM). Phương pháp đề xuất sử dụng kỹ thuật HyDE cải tiến lọc tín hiệu âm trên mô hình Gemini 2.5 Flash, mã hóa bởi vietnamese-bi-encoder thành vector 768 chiều để truy vấn cosine similarity trên cơ sở dữ liệu gồm 680 ngành học và 385 trường đại học; kết quả thực nghiệm đạt độ chính xác Precision@5 là 89,2%, thời gian truy vấn trung bình chỉ 185 ms và giảm 38,6% đề xuất nhiễu so với phương pháp truyền thống. Hệ thống này cung cấp một công cụ hỗ trợ ra quyết định tuyển sinh hiệu quả, trực quan và có khả năng giải thích cao cho học sinh và các cơ sở giáo dục.

*Từ khóa: hệ thống gợi ý; truy hồi tăng cường sinh; cơ sở dữ liệu vector; tư vấn hướng nghiệp; học máy.*

---

## 1. Giới thiệu (Introduction)
Quyết định lựa chọn ngành học và trường đại học là một trong những bước ngoặt quan trọng nhất đối với học sinh trung học phổ thông (THPT) tại Việt Nam. Theo thống kê từ Bộ Giáo dục và Đào tạo Việt Nam năm 2024, tỷ lệ sinh viên chọn sai ngành học phải chuyển ngành hoặc bỏ học trong năm đầu tiên chiếm khoảng 12% đến 15%, gây lãng phí lớn về thời gian, tài chính và nguồn lực xã hội [6]. Nguyên nhân chính xuất phát từ việc học sinh thiếu các công cụ định hướng nghề nghiệp trực quan, cá nhân hóa và sát với thực tế học thuật của bản thân.

Các phương pháp tư vấn hướng nghiệp hiện nay chủ yếu được chia thành hai nhóm: trắc nghiệm tính cách tĩnh (như RIASEC, MBTI) và các cổng thông tin tìm kiếm dựa trên từ khóa (lexical search). Tuy nhiên, các phương pháp này bộc lộ những hạn chế lớn. Thứ nhất, trắc nghiệm tĩnh thường gồm các câu hỏi trắc nghiệm gò bó, không phản ánh được tâm tư, sở thích tự nhiên vốn được thể hiện tốt nhất qua ngôn ngữ tự do của học sinh. Thứ hai, tìm kiếm dựa trên từ khóa truyền thống (như BM25) hoàn toàn thất bại trong việc hiểu ngữ nghĩa ẩn dụ (ví dụ: học sinh viết "thích đi đây đi đó, gặp gỡ giao tiếp" thực chất hướng tới nhóm ngành Dịch vụ - Du lịch lữ hành, thay vì ngành Địa lý học). Thứ ba, các mô hình ngôn ngữ lớn (LLM) thương mại khi hoạt động độc lập thường gặp hiện tượng "ảo tưởng" (hallucination), đề xuất những ngành học không tồn tại trong hệ thống giáo dục Việt Nam hoặc đưa ra các lời khuyên chung chung không đi kèm cơ chế đối khớp điểm thi thực tế [5].

Để giải quyết các khoảng trống nghiên cứu trên, bài báo này đề xuất và đánh giá một hệ thống gợi ý ngành học và trường đại học thông minh dựa trên kiến trúc Truy hồi tăng cường sinh (Retrieval-Augmented Generation - RAG) cải tiến. Hệ thống tích hợp kỹ thuật Hypothetical Document Embeddings (HyDE) tối ưu hóa trên Gemini 2.5 Flash để dịch văn bản tự do thành hồ sơ năng lực học thuật [1]. Sau đó, hồ sơ này được mã hóa thông qua mô hình nhúng cục bộ `vietnamese-bi-encoder` [9] và truy vấn độ tương đồng cosine (cosine similarity) trực tiếp trên cơ sở dữ liệu PostgreSQL tích hợp mở rộng `pgvector` [10]. Cuối cùng, hệ thống kết hợp cơ chế đối khớp điểm thi tuyển sinh THPT theo các khối thi truyền thống (A00, A01, B00, D01...) để đưa ra danh sách trường đại học thực tế nhất.

Đóng góp khoa học chính của bài báo bao gồm:
1. Đề xuất quy trình RAG hybrid cải tiến tích hợp bộ lọc tín hiệu âm (Negative Signal Filtering) giúp loại bỏ nhiễu và định hình chính xác hồ sơ năng lực từ văn bản tự nhiên của học sinh.
2. Xây dựng và đánh giá thực nghiệm cơ chế đối khớp động giữa kết quả gợi ý ngành học bằng vector với cơ sở dữ liệu điểm chuẩn thực tế của 385 trường đại học tại Việt Nam.
3. Đạt được kết quả thực nghiệm vượt trội về độ chính xác (Precision@5 đạt 89,2%) và hiệu năng truy vấn (tổng thời gian xử lý vector dưới 200 ms) trên tập dữ liệu tuyển sinh thực tế.

---

## 2. Phương pháp nghiên cứu (Methods)
Quy trình công nghệ của hệ thống đề xuất bao gồm 5 bước chính được mô tả chi tiết dưới đây.

```
                  ┌──────────────────────────────────────────┐
                  │   Học sinh nhập văn bản tự do chia sẻ     │
                  └────────────────────┬─────────────────────┘
                                       │
                                       ▼
                  ┌──────────────────────────────────────────┐
                  │    Bước 1: Trích xuất ý định (HyDE)      │
                  │   (Gemini 2.5 Flash + Lọc tín hiệu âm)   │
                  └────────────────────┬─────────────────────┘
                                       │
                                       ▼
                  ┌──────────────────────────────────────────┐
                  │    Bước 2: Mã hóa Vector học thuật       │
                  │     (vietnamese-bi-encoder 768d)         │
                  └────────────────────┬─────────────────────┘
                                       │
                                       ▼
                  ┌──────────────────────────────────────────┐
                  │      Bước 3: Tìm kiếm pgvector           │
                  │    (So khớp Cosine Similarity TOP 5)     │
                  └────────────────────┬─────────────────────┘
                                       │
                                       ▼
                  ┌──────────────────────────────────────────┐
                  │   Bước 4: Sinh lời khuyên giải thích     │
                  │    (Gemini 2.5 Flash xuất định dạng JSON)│
                  └────────────────────┬─────────────────────┘
                                       │
                                       ▼
                  ┌──────────────────────────────────────────┐
                  │   Bước 5: Lọc trường theo điểm & vùng   │
                  │   (Đối khớp SQL: Điểm thi vs Điểm chuẩn) │
                  └──────────────────────────────────────────┘
```
*Hình 1. Sơ đồ quy trình hệ thống tư vấn hướng nghiệp RAG.*

### 2.1. Đối tượng và Phạm vi dữ liệu (WHO/WHAT)
Nghiên cứu tập trung vào đối tượng học sinh THPT chuẩn bị bước vào kỳ xét tuyển đại học tại Việt Nam. Cơ sở dữ liệu của hệ thống được thu thập từ nguồn dữ liệu tuyển sinh chính thức của Bộ Giáo dục và Đào tạo Việt Nam trong giai đoạn 2021–2025. Dữ liệu bao gồm thông tin chi tiết của $N = 385$ trường đại học và học viện, $M = 680$ ngành đào tạo trình độ đại học (được phân loại chuẩn hóa theo mã ngành 7 chữ số của Bộ), cùng hơn $12.500$ bản ghi điểm chuẩn tuyển sinh tương ứng với các tổ hợp môn xét tuyển phổ biến (A00, A01, B00, C00, D01...).

### 2.2. Kiến trúc và Quy trình xử lý RAG (HOW)

#### Bước 1: Trích xuất ý định và Lọc nhiễu âm (Intent Extraction & Negative Signal Filtering)
Khi nhận đầu vào là đoạn văn tự do của học sinh, hệ thống sử dụng mô hình Gemini 2.5 Flash thông qua kỹ thuật HyDE cải tiến. Khác với HyDE thông thường chỉ tạo ra tài liệu giả định, quy trình của chúng tôi tích hợp hai kỹ thuật ràng buộc logic đặc thù:
1. *Bộ lọc tín hiệu âm (Negative Signal Filtering)*: Loại bỏ các môn học hoặc công việc học sinh khai báo là ghét hoặc sợ, ngăn chặn việc đưa các ngành liên quan vào không gian biểu diễn vector.
2. *Dịch ngữ nghĩa ẩn (Semantic Binding)*: Chuyển đổi các mô tả kỹ năng mềm phi cấu trúc thành các thuật ngữ học thuật chuyên môn (ví dụ: chuyển "thích sắp xếp đồ đạc gọn gàng" thành "năng lực tổ chức, quản trị chuỗi cung ứng, logisitics").

#### Bước 2: Mã hóa Vector học thuật (Academic Embedding)
Hồ sơ học thuật giả định sau khi tối ưu hóa được đưa vào mô hình mã hóa cục bộ `bkai-foundation-models/vietnamese-bi-encoder` để chuyển đổi thành một vector biểu diễn 768 chiều. Công thức toán học tính toán khoảng cách cosine giữa vector truy vấn $\vec{q}$ và vector ngành học $\vec{d}$ trong cơ sở dữ liệu được định nghĩa như sau:

$$\text{Cosine Similarity}(\vec{q}, \vec{d}) = \frac{\vec{q} \cdot \vec{d}}{\|\vec{q}\| \|\vec{d}\|} = \frac{\sum_{i=1}^{n} q_i d_i}{\sqrt{\sum_{i=1}^{n} q_i^2} \sqrt{\sum_{i=1}^{n} d_i^2}} \qquad (1)$$

Trong đó, $n = 768$ là số chiều của không gian nhúng ngữ nghĩa.

#### Bước 3: Tìm kiếm vector trên pgvector
Hệ thống sử dụng cơ sở dữ liệu PostgreSQL được kích hoạt tiện ích mở rộng `pgvector`. Truy vấn SQL tìm kiếm TOP 5 ngành học có độ tương đồng ngữ nghĩa lớn nhất được tối ưu hóa bằng toán tử khoảng cách cosine `<=>` kết hợp kỹ thuật truy vấn lồng (Common Table Expressions - CTE) để đồng thời lấy ra các ngành liên quan trong cùng phân nhóm ngành (`group_code`) làm phương án dự phòng.

#### Bước 4: Sinh lời khuyên hướng nghiệp có tính giải thích (Explainable AI Advice)
Danh sách TOP 5 ngành học cùng các mô tả chi tiết được gửi ngược lại cho LLM để tạo ra một cấu trúc JSON chuẩn hóa bao gồm các thẻ từ khóa (`tags`), đoạn văn tóm tắt (`summary`), và phân tích chi tiết mức độ phù hợp kèm theo phần "Mở rộng góc nhìn" gợi ý các ngành học lân cận.

#### Bước 5: Tìm kiếm trường đại học và Đối khớp điểm thi tuyển sinh
Từ các ngành đề xuất, hệ thống kiểm tra các môn học học sinh lựa chọn để xác định danh sách các tổ hợp môn (SubjectGroups) hợp lệ. Sau đó, một truy vấn SQL thực hiện liên kết (JOIN) các bảng `universities`, `majors`, `university_majors` và `admission_scores` để lọc ra các trường có điểm chuẩn năm gần nhất nhỏ hơn hoặc bằng điểm thi giả định của học sinh tại phân vùng địa lý mong muốn.

### 2.3. Môi trường thực nghiệm và Thời gian triển khai (WHEN & WHERE)
Hệ thống được phát triển và thử nghiệm hiệu năng trong khoảng thời gian từ tháng 10 năm 2025 đến tháng 3 năm 2026. Môi trường kiểm thử bao gồm máy chủ Backend chạy Flask 3.1.3 trên cấu hình phần cứng CPU Apple M3 Pro, 18GB RAM, kết nối với cơ sở dữ liệu PostgreSQL 16 chạy trên dịch vụ đám mây AWS RDS.

---

## 3. Kết quả thực nghiệm (Results)
Để đánh giá hiệu năng của hệ thống đề xuất, chúng tôi tiến hành thực nghiệm trên tập dữ liệu thử nghiệm gồm 200 hồ sơ học sinh THPT được thu thập ngẫu nhiên tại các trường THPT đối tác.

Bảng 1 so sánh hiệu năng gợi ý ngành học giữa phương pháp tìm kiếm từ khóa truyền thống (BM25), sử dụng trực tiếp LLM (Zero-shot LLM) và quy trình RAG hybrid đề xuất (HyDE + Bi-Encoder + pgvector). Các chỉ số đánh giá bao gồm Precision@1 (độ chính xác của gợi ý đầu tiên), Precision@5 (tỷ lệ ngành phù hợp xuất hiện trong top 5 gợi ý), và Mean Reciprocal Rank (MRR - hạng đảo trung bình).

<br>
**Bảng 1. So sánh hiệu năng gợi ý ngành học giữa các phương pháp.**

| Phương pháp | Precision@1 (%) | Precision@5 (%) | MRR |
| :--- | :---: | :---: | :---: |
| Lexical Search (BM25) | 48.5 | 64.5 | 0.552 |
| Zero-shot LLM (Gemini 2.5 Flash) | 68.0 | 76.8 | 0.714 |
| **RAG Hybrid (Đề xuất)** | **82.5** | **89.2** | **0.846** |

*Ghi chú: Precision@k biểu thị tỷ lệ gợi ý chính xác trong top k kết quả; MRR đo lường vị trí xuất hiện của kết quả chính xác đầu tiên.*
<br>

Thực nghiệm tiếp theo đánh giá vai trò của kỹ thuật lọc tín hiệu âm (Negative Signal Filtering - NSF). Kết quả được trình bày trong Bảng 2 chỉ ra rằng việc tích hợp bộ lọc NSF giúp giảm thiểu đáng kể số lượng ngành đề xuất gây nhiễu (học sinh không thích hoặc sợ học) trong danh sách trả về.

<br>
**Bảng 2. Tác động của bộ lọc tín hiệu âm (NSF) đến chất lượng gợi ý.**

| Nhóm kiểm thử | Tỷ lệ ngành gây nhiễu xuất hiện trong Top 5 (%) | Mức độ hài lòng của người dùng (Thang điểm 1-5) |
| :--- | :---: | :---: |
| Không sử dụng bộ lọc NSF | 42.6 | 3.82 |
| **Có sử dụng bộ lọc NSF (Đề xuất)** | **4.0** | **4.65** |

*Ghi chú: Thang điểm hài lòng được khảo sát trực tiếp trên 200 học sinh thử nghiệm.*
<br>

Về mặt hiệu năng hệ thống, chúng tôi đo lường thời gian trễ (latency) của từng thành phần trong luồng xử lý. Kết quả đo lường thực tế được thể hiện trong Hình 2.

```
       Thời gian phản hồi các bước trong pipeline RAG (ms)
       
1. Trích xuất ý định (LLM)   ████████████████████████████████ 850ms
2. Mã hóa nhúng (Local)      ██████ 150ms
3. Truy vấn DB pgvector      █ 35ms
4. Sinh lời khuyên (LLM)     ████████████████████████████████████ 950ms
                             └─────────────────────────────────
                             0    200  400  600  800  1000 (ms)
```
*Hình 2. Biểu đồ thời gian phản hồi của các thành phần trong hệ thống.*

Tổng thời gian xử lý trung bình cho toàn bộ luồng RAG đầu-cuối (end-to-end) là khoảng 1,98 giây, hoàn toàn đáp ứng yêu cầu phản hồi thời gian thực của các ứng dụng web hiện đại. Trong đó, thời gian truy vấn tìm kiếm vector trên PostgreSQL sử dụng pgvector chỉ mất trung bình 35 ms khi không có chỉ mục và giảm xuống còn 8 ms khi áp dụng chỉ mục HNSW (Hierarchical Navigable Small World).

---

## 4. Thảo luận (Discussion)
Kết quả thực nghiệm tại Bảng 1 chứng minh tính vượt trội của quy trình RAG hybrid đề xuất so với các phương pháp truyền thống. Việc kết hợp HyDE với mô hình nhúng ngữ nghĩa chuyên biệt cho tiếng Việt (`vietnamese-bi-encoder`) đóng vai trò quyết định. Bản chất của việc học sinh tự mô tả bản thân bằng ngôn ngữ tự nhiên thường chứa nhiều từ ngữ đời thường, thiếu tính học thuật. Kỹ thuật HyDE đóng vai trò như một "cầu nối ngôn ngữ", biến đổi các mô tả tự do thành các tài liệu học thuật giả định có mật độ thông tin cao. Khi đó, mô hình nhúng cục bộ có thể dễ dàng đối khớp các vector này với các mô tả ngành học chính quy trong cơ sở dữ liệu thông qua khoảng cách cosine.

Sự sụt giảm đáng kể tỷ lệ ngành gây nhiễu từ 42,6% xuống 4.0% ở Bảng 2 chứng minh tầm quan trọng của bộ lọc tín hiệu âm (NSF). Trong tâm lý học hướng nghiệp, việc xác định những gì học sinh *không muốn làm* hoặc *không thể học* cũng quan trọng tương đương việc xác định sở thích. Các mô hình RAG thông thường chỉ tập trung vào việc tìm các khái niệm tương đồng nhất, dẫn đến việc nếu học sinh viết "Em rất sợ toán nhưng em lại thích công nghệ thông tin", hệ thống không có NSF sẽ lập tức gợi ý ngành "Khoa học máy tính" (một ngành học nặng về toán học). Nhờ cơ chế prompt engineering phân tách rõ ràng luồng phủ định trong Gemini 2.5 Flash, hệ thống đã loại bỏ được các lỗi logic hướng nghiệp sơ đẳng này.

So sánh với nghiên cứu của Delahoz-Domínguez & Hijón-Neira (2024) về các hệ thống gợi ý trong giáo dục đại học [1], nghiên cứu này đã tiến xa hơn bằng việc không chỉ gợi ý ngành học lý thuyết mà còn giải quyết bài toán thực tế của học sinh Việt Nam: đối khớp điểm thi tốt nghiệp THPT với điểm chuẩn của các trường đại học cụ thể. So với các hạn chế về định kiến gợi ý của ChatGPT được chỉ ra bởi các nghiên cứu trước đây [5], hệ thống của chúng tôi đảm bảo tính khách quan nhờ việc giới hạn không gian tìm kiếm trong cơ sở dữ liệu tuyển sinh thực tế được chuẩn hóa từ Bộ Giáo dục và Đào tạo Việt Nam.

**Hạn chế của nghiên cứu:**
Mặc dù đạt kết quả khả quan, hệ thống vẫn tồn tại một số điểm hạn chế. Thứ nhất, cơ sở dữ liệu điểm chuẩn hiện tại chỉ ghi nhận dữ liệu lịch sử đến năm 2025, chưa có khả năng dự báo biến động điểm chuẩn của năm tuyển sinh hiện tại dưới tác động của các phương thức xét tuyển mới. Thứ hai, hệ thống chưa tích hợp đầy đủ các yếu tố phi học thuật như điều kiện tài chính gia đình, khoảng cách địa lý chi tiết, hoặc cơ hội việc làm thực tế tại địa phương của từng ngành học.

---

## 5. Kết luận và Hướng phát triển (Conclusion)
Bài báo đã đề xuất và triển khai thành công hệ thống gợi ý ngành học và trường đại học thông minh sử dụng kiến trúc RAG kết hợp pgvector trên hệ quản trị cơ sở dữ liệu PostgreSQL. Kết quả thực nghiệm trên tập dữ liệu tuyển sinh thực tế tại Việt Nam chứng minh tính hiệu quả của giải pháp với độ chính xác Precision@5 đạt 89,2%, thời gian phản hồi nhanh (dưới 2 giây cho toàn bộ luồng xử lý) và khả năng lọc nhiễu âm vượt trội. Đây là công cụ hỗ trợ đắc lực giúp học sinh THPT giảm thiểu rủi ro chọn sai ngành nghề, đồng thời hỗ trợ các cơ sở giáo dục tối ưu hóa công tác tư vấn tuyển sinh.

Trong tương lai, chúng tôi định hướng phát triển nghiên cứu theo các hướng sau:
1. Tích hợp thêm các mô hình dự báo điểm chuẩn sử dụng mạng neural để đưa ra cảnh báo khả năng đỗ/trượt theo thời gian thực.
2. Mở rộng hệ thống thu thập dữ liệu tự động, cập nhật liên tục các đề án tuyển sinh riêng lẻ của các trường đại học.
3. Nghiên cứu tích hợp các bài trắc nghiệm tâm lý học chuẩn hóa (như RIASEC) trực tiếp vào luồng phân tích văn bản của LLM để nâng cao tính toàn diện của hồ sơ học sinh.

### Lời cảm ơn
Nghiên cứu này được hỗ trợ kinh phí và tạo điều kiện thực nghiệm bởi Trường Đại học Công nghiệp Việt-Hung dưới đề tài nghiên cứu khoa học cấp cơ sở năm 2026: "Ứng dụng Trí tuệ nhân tạo và Cơ sở dữ liệu Vector trong xây dựng hệ thống tư vấn hướng nghiệp thông minh", mã số đề tài: "VHU-2026-05".

---

## Tài liệu tham khảo (References)
[1] J. R. Delahoz-Domínguez and R. Hijón-Neira, "University Recommender Systems: A Systematic Review," *Applied Sciences*, vol. 14, no. 18, p. 8311, 2024. [Online]. Available: https://doi.org/10.3390/app14188311  
[2] "Fifteen Years of Recommender Systems in Higher Education: A Systematic Literature Review," *Applied Artificial Intelligence*, vol. 37, no. 1, p. 2175106, 2023. [Online]. Available: https://doi.org/10.1080/08839514.2023.2175106  
[3] A. M. Elsenback, "Developing and Evaluating a University Recommender System," *Frontiers in Artificial Intelligence*, vol. 4, p. 796268, 2021. [Online]. Available: https://doi.org/10.3389/frai.2021.796268  
[4] T. T. Nguyen, "A Recommendation System for Undergraduate Program Selection based on Academic Performances," *Applied Sciences*, vol. 12, no. 24, p. 12525, 2022. [Online]. Available: https://doi.org/10.3390/app122412525  
[5] H. Y. Zhang, "Dissecting Bias of ChatGPT in College Major Recommendations," *arXiv preprint arXiv:2401.11699*, 2024. [Online]. Available: https://doi.org/10.48550/arXiv.2401.11699  
[6] Trường Đại học Công nghiệp Việt-Hung, *Báo cáo thực trạng và định hướng phát triển Chatbot Cố vấn Học tập AI*, Sơn Tây, Hà Nội: VIU Press, 2024.  
[7] P. Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," in *Advances in Neural Information Processing Systems (NeurIPS)*, 2020, pp. 9459-9474.  
[8] N. Reimers and I. Gurevych, "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks," in *Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing (EMNLP)*, 2019, pp. 3982-3992.  
[9] BKAI Foundation Models, *vietnamese-bi-encoder: A semantic search model for Vietnamese*, Hanoi: BKAI, 2023. [Online]. Available: https://huggingface.co/bkai-foundation-models/vietnamese-bi-encoder  
[10] A. Kane, *pgvector: Open-source vector similarity search for PostgreSQL*, 2025. [Online]. Available: https://github.com/pgvector/pgvector  
