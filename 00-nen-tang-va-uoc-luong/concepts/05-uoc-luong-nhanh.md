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

Các số dưới đây là **mốc gần đúng để so sánh các chặng xử lý**, từ truy cập bộ nhớ đến gọi qua mạng. Độ trễ thực tế phụ thuộc vào phần cứng, lượng dữ liệu và đường truyền. [Jeff Dean – Numbers Everyone Should Know](https://pt.slideshare.net/slideshow/dean-keynoteladis2009jeffdean/6010344)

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

Giả sử học sinh mở **danh sách trò chơi**. Màn hình cần tên trò chơi, tên tác giả và ảnh bìa. Vị trí lưu dữ liệu và số lượt gọi qua mạng đều ảnh hưởng đến thời gian tải.

### 5.3.1. RAM và cache cho dữ liệu đọc thường xuyên

Nếu backend đã lưu danh sách trong **RAM của chính tiến trình**, nó có thể đọc tại chỗ. Nếu phải hỏi database, nó cần thêm một lượt gọi qua mạng, thời gian chạy truy vấn và có thể phải đọc ổ đĩa nếu các trang dữ liệu chưa nằm trong bộ nhớ đệm của database. Đó cũng là lý do database hưởng lợi khi phần chỉ mục hay dùng nằm vừa trong RAM.

Một lần truy cập RAM trong bảng mất khoảng **100 ns** (`0,0001 ms`), còn một lượt mạng khứ hồi trong cùng trung tâm dữ liệu khoảng **0,5 ms**. Đây là số đo của từng thao tác. Nếu backend dùng **Redis trên máy khác**, vẫn có một lượt gọi qua mạng. Cache có thể giúp khi trả được dữ liệu và tránh bước truy vấn database tốn thời gian hơn.

### 5.3.2. N+1 khi tải tên tác giả

Giả sử có **100 trò chơi**. Backend gọi database **1 lần** lấy danh sách, rồi lần lượt gọi thêm **1 lần cho mỗi trò chơi** để lấy tên tác giả. Đó là **N+1**, với `N = 100`, tổng cộng **101 lượt gọi nối tiếp**.

| Cách lấy dữ liệu | Số lượt gọi nối tiếp | Thời gian riêng cho các lượt mạng, giả sử 0,5 ms/lượt |
| --- | ---: | ---: |
| Lấy danh sách rồi truy vấn tác giả trong vòng lặp | 101 | `101 × 0,5 = 50,5 ms` |
| Lấy danh sách rồi gộp các mã tác giả vào một truy vấn `WHERE id IN (...)` | 2 | `2 × 0,5 = 1 ms` |

Hai số trong bảng chỉ tính phần mạng. Tổng thời gian phản hồi còn phụ thuộc vào thời gian database chạy truy vấn, lượng dữ liệu trả về và các bước xử lý khác. Nếu phải giữ các truy vấn riêng và driver có hỗ trợ, *pipelining* có thể giảm số lượt phải chờ phản hồi trước khi gửi truy vấn tiếp theo.

**Ví dụ SQL với ba trò chơi.** Giả sử có hai bảng `games(id, title, author_id)` và `authors(id, name)`. Cả hai cách đều bắt đầu bằng một lượt gọi để lấy danh sách trò chơi.

```sql
SELECT id, title, author_id
FROM games
ORDER BY id;
```

Giả sử ba hàng trả về có `author_id` lần lượt là `7`, `9`, `7`. Trò đầu và trò cuối có cùng tác giả.

**Cách 1. Truy vấn tác giả trong vòng lặp.** Backend duyệt từng trò chơi và gửi riêng từng câu `SELECT` dưới đây.

```sql
-- Trò chơi thứ nhất
SELECT id, name FROM authors WHERE id = 7;

-- Trò chơi thứ hai
SELECT id, name FROM authors WHERE id = 9;

-- Trò chơi thứ ba
SELECT id, name FROM authors WHERE id = 7;
```

Tác giả `7` được truy vấn hai lần. Tính cả lượt lấy danh sách, cách này cần **4 lượt gọi database** (`1 + 3`).

**Cách 2. Gộp các mã tác giả bằng `WHERE id IN (...)`.** Backend gom `[7, 9, 7]`, bỏ mã trùng còn `[7, 9]`, rồi lấy cả hai tác giả trong một lượt gọi.

```sql
SELECT id, name
FROM authors
WHERE id IN (7, 9);
```

`IN (7, 9)` lấy các tác giả có `id = 7` hoặc `id = 9`. Backend dùng `author_id` của từng trò chơi để tra tên trong kết quả đã lấy. Hai trò có mã `7` dùng chung kết quả. Tính cả lượt lấy danh sách, cách này cần **2 lượt gọi database** (`1 + 1`).

### 5.3.3. CDN cho ảnh bìa

Giả sử học sinh ở Việt Nam và ảnh bìa gốc nằm trên máy chủ ở xa. Nếu ảnh đã có trong **cache của CDN gần học sinh**, app có thể tải ảnh từ đó và tránh lượt đi đến máy chủ gốc cho lần tải này. Nếu CDN chưa có ảnh trong cache, CDN có thể phải lấy ảnh từ máy chủ gốc trước khi phục vụ.

Ảnh bìa và API danh sách là các request riêng. CDN có thể rút ngắn đường đi của ảnh, trong khi API vẫn phải chờ nếu backend gọi database ở khu vực xa. Khi đo thực tế, xem riêng thời gian tải ảnh, số lượt gọi database và thời lượng từng chặng của API để biết phần nào làm màn hình tải chậm.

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
