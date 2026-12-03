# Bài 6: Framework 4 Bước Trong System Design (Alex Xu Ch.3)

[← Bài 5: Ước lượng nhanh](./05-uoc-luong-nhanh.md) · [Mục lục Concepts](./README.md) · [Bài 7: JWT & Bảo mật →](./07-jwt-stateless-auth.md)

---

Đây là khung sườn chuẩn 45 phút từ sách **Alex Xu Vol.1 (Ch.3)** giúp buổi phỏng vấn có cấu trúc rõ ràng, biến bạn từ người "trả lời đề thi" thành **người đồng nghiệp đang cùng thảo luận thiết kế kiến trúc**.

```mermaid
flowchart LR
    B1["Bước 1: Hiểu bài toán & Phạm vi (3–10 phút)"]
    B2["Bước 2: High-Level Design & Đồng thuận (10–15 phút)"]
    B3["Bước 3: Design Deep Dive (10–25 phút)"]
    B4["Bước 4: Wrap-up & Tổng kết (3–5 phút)"]

    B1 --> B2 --> B3 --> B4
```

## Bước 1: Hiểu bài toán & Làm rõ phạm vi (3–10 phút)
**Mục tiêu:** Tuyệt đối **không** lao vào vẽ ngay khi vừa nghe đề (*"Thiết kế YouTube"*, *"Thiết kế TechStore"*), vì đề bài System Design cố tình rất mơ hồ!
- **Hỏi làm rõ Functional Requirements:** Tập trung vào 3–4 tính năng cốt lõi nhất trong 45 phút (vd với URL Shortener: chỉ làm *rút gọn link* và *chuyển hướng + đếm click*, bỏ qua phần quản lý team/thanh toán gói VIP nếu interviewer không yêu cầu).
- **Hỏi làm rõ Non-Functional Requirements:** Quy mô DAU? Tỷ lệ Read:Write? Độ trễ `p99` kỳ vọng? Ưu tiên Strong Consistency (như thanh toán) hay Availability/Eventual Consistency (như News Feed)? Thời gian lưu trữ (retention)?
- **Thực hiện Back-of-the-envelope Estimation:** Nhẩm nhanh QPS, Peak QPS, Storage 5 năm, Bandwidth để lấy căn cứ chọn công nghệ ở Bước 2 & 3.

### Ví dụ app học tập — Chốt việc cần làm

Đề bài là **thiết kế app để giáo viên giao trò chơi cho lớp, học sinh chơi và nộp bài, giáo viên xem kết quả**. Giả sử lớp học, tài khoản và trò chơi đã có sẵn.

- **Chức năng chính.** Giáo viên chọn một trò có sẵn để giao cho lớp. Học sinh mở bài được giao, chơi rồi nộp. Giáo viên mở trang kết quả để xem ai đã nộp và điểm từng học sinh.
- **Yêu cầu cần làm rõ.** Có bao nhiêu lớp chơi cùng lúc? Giáo viên cần thấy điểm ngay sau khi học sinh nộp hay có thể chờ vài giây? Kết quả cần lưu bao lâu? Trong ví dụ này, giả sử giáo viên cần thấy kết quả khi tải lại trang sau khi bài nộp đã được lưu.
- **Ước lượng ban đầu.** Dùng lại mốc giả định **580 request/giây lúc cao điểm** từ [Bài 5](./05-uoc-luong-nhanh.md). Đây là tải API chung. Khi tính sức chịu tải của database, cần biết trong đó có bao nhiêu lượt ghi bài nộp và bao nhiêu lượt đọc kết quả.

## Bước 2: Đề xuất High-Level Design & Đạt đồng thuận (10–15 phút)
**Mục tiêu:** Dựng được "khung xương" toàn bộ hệ thống chạy thông từ đầu đến cuối và thống nhất hướng đi với interviewer trước khi đào sâu.
- **Định nghĩa API Contract chính:** Nêu ngắn gọn method, endpoint, input/output (vd `POST /api/v1/urls`, `GET /{shortCode}`).
- **Vẽ sơ đồ kiến trúc tổng quan & luồng dữ liệu chính:** Client → DNS/CDN → Load Balancer → App Services → Cache / DB / Message Queue. Chạy thử bằng miệng 1 luồng ghi và 1 luồng đọc xuyên qua sơ đồ.
- **Đề xuất Data Model / Schema sơ bộ:** Nêu tên các bảng chính, kiểu DB (RDBMS vs NoSQL vs Object Storage) và lý do sơ bộ.
- **Check-in với interviewer:** *"Khung kiến trúc tổng thể như vậy ổn chưa ạ, em xin phép đi sâu vào phần X và Y nhé?"* — giúp tránh đi lệch hướng kỳ vọng của người hỏi!

### Ví dụ app học tập — Đi qua luồng ghi và luồng đọc

Kiến trúc ban đầu là **app → backend API → database quan hệ**. Bảng `assignments` liên kết lớp với trò chơi. Bảng `submissions` gắn kết quả với bài được giao, học sinh và lượt chơi.

| Người dùng làm gì? | API ví dụ | Backend xử lý gì? |
| --- | --- | --- |
| Giáo viên giao một trò cho lớp | `POST /classes/{classId}/assignments` | Nhận mã trò chơi, lưu bài được giao và trả mã bài. |
| Học sinh mở danh sách bài của lớp | `GET /classes/{classId}/assignments` | Đọc các bài được giao và thông tin trò chơi để học sinh chọn bài. |
| Học sinh nộp bài sau khi chơi | `POST /assignments/{assignmentId}/submissions` | Nhận mã lượt chơi và câu trả lời, chấm điểm, lưu kết quả và trả điểm. |
| Giáo viên xem cả lớp làm bài thế nào | `GET /assignments/{assignmentId}/results` | Đọc danh sách học sinh của lớp và ghép với kết quả để hiện trạng thái đã nộp và điểm. |

Chạy thử bằng lời. Học sinh bấm **Nộp bài**, backend ghi kết quả vào `submissions`. Giáo viên tải lại trang kết quả, backend đọc lại dữ liệu đã lưu. Khi đã thống nhất luồng này, có thể chọn phần nộp bài để đi sâu.

## Bước 3: Design Deep Dive (10–25 phút)
**Mục tiêu:** Đây là phần phân loại trình độ Junior vs Mid/Senior. Tập trung giải quyết **2–3 điểm khó nhất hoặc nút thắt cổ chai** của riêng bài toán đó (thay vì nói dàn trải những thứ cơ bản như login!).
- Ví dụ theo từng bài:
  - *URL Shortener:* Cách sinh mã không trùng (Base62 + Snowflake vs Hash), `301` vs `302`, Cache link viral.
  - *TechStore Flash Sale:* Tồn kho chống bán âm (Atomic update / Redis Lua), chống Cache Stampede, tách gửi mail/cập nhật thống kê sang Kafka.
  - *News Feed:* Xử lý **Celebrity Problem** bằng Hybrid Fan-out.
- **Quy tắc vàng khi Deep Dive:** Đừng chỉ gọi tên công nghệ (*"Em dùng Kafka", "Em dùng Cassandra"*). Luôn trình bày theo mẫu: **Vấn đề → 2 Phương án (A vs B) → Chọn A vì lý do gì → Trade-off (mất gì) & Cách giảm thiểu**.

### Ví dụ app học tập — Nộp lại khi Wi-Fi chập chờn

Học sinh bấm **Nộp bài**. Backend đã lưu điểm, nhưng app mất kết nối trước khi nhận phản hồi nên gửi lại. Làm sao để trang kết quả vẫn chỉ có **một bản ghi cho lượt chơi đó**?

- **Phương án A.** Mỗi request nộp bài tạo một bản ghi. Cách này đơn giản, nhưng hai lần gửi của cùng lượt chơi có thể tạo hai kết quả.
- **Phương án B.** App giữ một `attempt_id` cho mỗi lượt chơi và gửi lại cùng mã khi thử lại. Database chỉ cho lưu một kết quả cho cùng bài được giao, học sinh và `attempt_id`. Nếu lượt chơi đã có kết quả, backend trả lại điểm đã lưu.

Chọn **B** để tránh ghi trùng khi app gửi lại, kể cả khi hai request đến gần như cùng lúc. Đổi lại, app phải giữ mã lượt chơi đến khi nộp xong và backend phải xử lý trường hợp kết quả đã tồn tại. Học sinh bắt đầu **một lượt chơi mới** thì dùng một mã mới.

## Bước 4: Wrap-up & Tổng kết (3–5 phút)
**Mục tiêu:** Tự chủ động đánh giá lại thiết kế của chính mình thay vì đợi bị bắt lỗi.
- **Chỉ ra Bottleneck còn sót & Cách xử lý nếu Scale tiếp 10x:** Ví dụ hiện tại DB Primary chưa shard, nếu traffic ghi tăng gấp 10 lần thì sẽ shard theo `user_id`.
- **Xử lý lỗi (Failure Modes):** Nếu 1 server chết, 1 Datacenter mất điện, hoặc Cache sập thì hệ thống xuống cấp êm dịu (Graceful Degradation) như thế nào?
- **Observability (Vận hành thực tế):** Theo dõi những metric nào (`p99` latency, error rate `5xx`, cache hit ratio, Kafka consumer lag, DB connection pool) và đặt cảnh báo (Alerting) ra sao.

### Ví dụ app học tập — Xem lại sự cố, cách đo và giới hạn

- **Một backend ngừng lúc cả trường đang chơi.** Theo ví dụ dự phòng `N+1` ở Bài 5, chạy 4 instance để khi mất 1 vẫn còn 3. Với giả định mỗi instance chịu được 200 request/giây, ba instance còn lại có công suất ước tính **600 request/giây** nếu bộ cân bằng tải chuyển request sang các instance còn chạy và database chung theo kịp.
- **Nhiều lớp nộp bài cùng lúc.** Database có thể trở thành nút thắt dù backend còn công suất. Theo dõi `p99` của API nộp bài, tỷ lệ nộp lỗi và thời gian ghi database để biết chậm ở đâu.
- **Tải tăng gấp 10.** Kiểm thử lại cả luồng nộp bài và luồng giáo viên xem kết quả để tìm phần chạm giới hạn trước. Nếu phần tổng hợp thống kê làm trang kết quả tải chậm, có thể tính trước số liệu tổng hợp và chấp nhận chúng cập nhật trễ một chút. Điểm từng lần nộp vẫn có thể đọc từ kết quả đã lưu để đáp ứng yêu cầu ở bước 1.

## Bảng tóm tắt nhanh

| Bước | Thời gian | Việc cần làm | Sai lầm hay mắc |
| :--- | :---: | :--- | :--- |
| **1. Làm rõ yêu cầu** | 3–10p | Chốt MVP, Non-functional, ước lượng QPS/Storage | Im lặng cắm đầu vẽ ngay; ôm đồm quá nhiều tính năng phụ |
| **2. High-Level Design** | 10–15p | API chính, Schema DB sơ bộ, Sơ đồ tổng & luồng Read/Write | Chưa thống nhất khung đã sa đà vào thuật toán chi tiết |
| **3. Design Deep Dive** | 10–25p | Đào sâu 2–3 nút thắt khó nhất, nêu rõ **Trade-offs** | Kể tên buzzword (*Kafka, Redis*) mà không giải thích *vì sao* |
| **4. Wrap-up** | 3–5p | Phản biện bottleneck còn lại, Failure cases, Monitoring, Scale 10x | Kết thúc cụt ngủn ngay khi vừa vẽ xong |
