# Bài 5: Ước Lượng Nhanh (Back-of-the-Envelope Estimation)

[← Bài 4: CAP & PACELC](./04-cap-va-pacelc.md) · [Mục lục Concepts](./README.md) · [Bài 6: Framework 4 bước →](./06-framework-4-buoc.md)

---

## 5.1. Tại sao cần ước lượng & Triết lý "Con số tròn"

Trong System Design, không ai bắt bạn tính chính xác từng megabyte như làm kế toán. Mục đích của ước lượng trong 3–5 phút đầu là **xác định bậc độ lớn (Order of Magnitude)** để ra quyết định kiến trúc:
- Hệ thống chịu `50 QPS` hay `50,000 QPS`? (1 con Postgres chịu nổi hay phải thêm Redis/Sharding?)
- Dữ liệu 5 năm nặng `50 GB` (1 ổ SSD dư sức) hay `50 TB` / `5 PB` (bắt buộc Shard hoặc dùng Object Storage S3)?
- Băng thông hết `10 Mbps` hay `10 Gbps` (cần CDN gấp)?

**Khi nào nên dùng số tròn?** Dùng số dễ nhẩm, chẳng hạn một lũy thừa của 10, khi chỉ cần biết quy mô và sai số chưa làm đổi quyết định. Ghi rõ số nào đã làm tròn. Khi kết quả sát ngưỡng đang dùng để ra quyết định, hãy tính lại với số chính xác hơn và kiểm tra các giả định đầu vào.

Giả sử API tải danh sách trò chơi nhận **10 triệu request/ngày**, và tải cao điểm được ước tính bằng **5 lần** tải trung bình.

| Cách tính | Tải trung bình | Tải cao điểm ước tính |
| --- | ---: | ---: |
| Nhẩm với **100.000 giây/ngày** | `10.000.000 ÷ 100.000 = 100 request/giây` | **500 request/giây** |
| Tính với **86.400 giây/ngày** | `10.000.000 ÷ 86.400 ≈ 116 request/giây` | **Khoảng 580 request/giây** |

Cả hai kết quả đều cho thấy tải cao điểm ở mức **vài trăm request/giây**. Nhưng nếu một cấu hình đã được đo là chịu được **550 request/giây** trong điều kiện tương đương, số nhẩm **500** nằm dưới ngưỡng còn số **580** nằm trên ngưỡng. Khi đó cách làm tròn có thể đổi quyết định về cấu hình.

**580 request/giây vẫn là số ước lượng.** Dùng đúng số giây trong ngày làm phép tính chính xác hơn, còn kết quả vẫn dựa trên giả định cao điểm gấp **5 lần** trung bình. Để ra quyết định triển khai, dùng số liệu lưu lượng thực tế để kiểm tra giả định cao điểm, rồi kiểm thử tải để đo sức chịu tải của cấu hình.

---

## 5.2. Bảng quy đổi lũy thừa của 2 (Powers of 2)

**Mốc để tính nhẩm là `2¹⁰ = 1.024 ≈ 1.000`.** Mỗi khi tăng số mũ thêm 10, giá trị được nhân với 1.024, tức khoảng 1.000 lần. Vì vậy, `2²⁰ = 2¹⁰ × 2¹⁰` là khoảng 1 triệu, còn `2³⁰ = 2²⁰ × 2¹⁰` là khoảng 1 tỷ.

| Đơn vị nhị phân (lũy thừa của 2) | Đơn vị thập phân (lũy thừa của 10) | Ví dụ về quy mô |
| --- | --- | --- |
| **1 KiB** = `2¹⁰` byte = 1.024 byte | **1 kB** = `10³` byte = 1.000 byte | Một bản ghi người dùng hoặc đơn hàng dạng JSON |
| **1 MiB** = `2²⁰` byte = 1.048.576 byte | **1 MB** = `10⁶` byte = 1 triệu byte | Một ảnh sản phẩm chất lượng cao |
| **1 GiB** = `2³⁰` byte = 1.073.741.824 byte | **1 GB** = `10⁹` byte = 1 tỷ byte | Một video HD ngắn hoặc khoảng 1 triệu bản ghi nhỏ |
| **1 TiB** = `2⁴⁰` byte | **1 TB** = `10¹²` byte = 1 nghìn tỷ byte | Dung lượng một ổ cứng máy chủ |
| **1 PiB** = `2⁵⁰` byte | **1 PB** = `10¹⁵` byte = 1 triệu tỷ byte | Kho ảnh hoặc video của một dịch vụ lớn |

Ký hiệu thập phân chuẩn của kilobyte là **kB**. Bạn cũng có thể gặp cách viết **KB** trong giao diện hoặc tài liệu. Khi cần tính chính xác, hãy kiểm tra số byte mà công cụ dùng. Các ký hiệu **KiB**, **MiB** và **GiB** chỉ đơn vị nhị phân. [NIST – Tiền tố nhị phân](https://physics.nist.gov/cuu/Units/binary.html)

**Ví dụ lưu 1 triệu bản ghi trò chơi.** Giả sử mỗi bản ghi chiếm **1 KiB**.

- **Tính nhẩm.** `1.000.000 × 1.000 ≈ 1 tỷ byte`, tức khoảng **1 GB**.
- **Tính theo số byte.** `1.000.000 × 1.024 = 1.024.000.000 byte`, tức **1,024 GB**.

Khi chỉ cần biết quy mô lưu trữ, **khoảng 1 GB** là đủ để ước lượng. Nếu ổ đĩa còn trống đúng **1 GB**, riêng dữ liệu bản ghi đã lớn hơn dung lượng còn trống.

---

## 5.3. Số liệu độ trễ kinh điển & Ý nghĩa kiến trúc

*(Từ bài chia sẻ kinh điển của Jeff Dean — Google; giúp bạn biết cái gì nhanh, cái gì chậm)*:

![Latency Numbers You Should Know](../images/latency-numbers.jpg)
*Nguồn: [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) (CC BY-NC-ND 4.0)*

- **Đọc L1/L2 cache CPU:** `~1–4 ns`
- **Đọc RAM:** `~100 ns` *(cực nhanh!)*
- **Đọc 1 MB tuần tự từ RAM:** `~3–250 µs`
- **Đọc ngẫu nhiên SSD:** `~16–150 µs` (`~0.1 ms`)
- **Đọc 1 MB tuần tự từ SSD:** `~1 ms` *(trên NVMe hiện đại nhanh hơn nữa)*
- **Disk seek (HDD cơ học):** `~10 ms` *(chậm hơn truy cập RAM tới **100,000 lần**!)*
- **Gửi packet trong cùng Data Center (1 round-trip):** `~0.5 ms`
- **Mạng liên lục địa (Mỹ ↔ Châu Âu / Châu Á):** `~100–150 ms`

**3 bài học rút ra từ bảng số liệu trên:**
1. **RAM nhanh hơn đĩa cứng hàng trăm đến hàng trăm nghìn lần** → Dữ liệu nóng phải đưa lên **Redis Cache**; thuật toán DB phải ưu tiên ghi tuần tự (**WAL / LSM-Tree**) hoặc giữ B-Tree index vừa RAM!
2. **Tránh N+1 Network Call trong vòng lặp:** Một lời gọi mạng nội bộ mất `0.5ms`, nếu bạn viết vòng lặp gọi DB `1,000` lần cho 1 request thì riêng tiền mạng đã mất `500ms`! Hãy gộp thành 1 câu `WHERE id IN (...)` hoặc Pipeline!
3. **Mạng liên lục địa rất chậm (`~150ms`)** → Bắt buộc đặt **CDN** cho static assets và **Multi-region** nếu phục vụ toàn cầu.

---

## 5.4. Bộ 6 công thức vàng & Lưu ý bẫy đơn vị

**Làm tròn thời gian:**
- $1\text{ ngày} = 86,400\text{ s} \approx \mathbf{10^5\text{ s}}$
- $1\text{ tháng} \approx 30 \times 10^5 = \mathbf{3 \times 10^6\text{ s}}$ (chính xác `~2.59M`)
- $1\text{ năm} \approx 365 \times 10^5 \approx \mathbf{3.15 \times 10^7\text{ s}}$

**6 công thức chuẩn:**
1. **Average QPS:**
   $$\text{Avg QPS} = \frac{\text{DAU} \times \text{Số request trung bình / user / ngày}}{10^5 \text{ (hoặc } 86,400\text{)}}$$
2. **Peak QPS:**
   $$\text{Peak QPS} \approx \text{Avg QPS} \times (2 \text{ đến } 3)$$
   *(Nếu đề có tính chất đột biến mạnh như Flash Sale 11.11 TechStore hoặc tin nóng Breaking News, chọn hệ số peak **5x–10x**).*
3. **Storage:**
   $$\text{Storage} = \text{Số bản ghi mới/ngày} \times \text{Kích thước 1 bản ghi} \times 365 \times \text{Số năm}$$
   *(Đừng quên nhân thêm hệ số Replication $\times 3$ nếu muốn tính tổng dung lượng ổ đĩa thực tế trên cụm 1 Primary + 2 Replica!)*
4. **Bandwidth (Băng thông):**
   $$\text{Bandwidth (MB/s)} = \text{QPS} \times \text{Kích thước payload trung bình (MB)}$$
   *(**Cảnh báo bẫy đơn vị:** Dung lượng file đo bằng **Byte (MB/s)**, còn tốc độ đường mạng nhà mạng/Cloud đo bằng **bit (Mbps)** → luôn nhớ **$1\text{ MB/s} = 8\text{ Mbps}$**!)*
5. **Cache Size (Quy tắc 80/20):**
   Trong đa số hệ thống đọc nhiều, **20% dữ liệu nóng chiếm 80% lượng truy cập** → ước lượng RAM Cache bằng `20% × Tổng dữ liệu truy cập trong ngày` (hoặc `20% × Hot Catalog`).
6. **Số lượng Server:**
   $$\text{Số server} = \left\lceil \frac{\text{Peak QPS}}{\text{Throughput 1 instance}} \right\rceil + \text{Dự phòng HA (N+1 hoặc N+2)}$$

> **Mẹo kiểm tra tự nhiên:** Sau khi tính xong, luôn dừng lại tự hỏi 3 câu: *Con số Storage này 1 DB gánh nổi không? Read QPS cao gấp bao nhiêu lần Write QPS để quyết định cần Cache/Replica không? Bandwidth lớn thế có cần CDN không?* (Xem bài giải mẫu chi tiết từng bước cho **TechStore 1M user** ở [Lab 0.1](../02-thuc-hanh-techstore.md)).
