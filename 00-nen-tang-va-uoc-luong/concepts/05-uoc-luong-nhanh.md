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

**Quy đổi thời gian**

- **1 ngày** có `24 × 60 × 60 = 86.400 giây`. Có thể nhẩm thành **100.000 giây** khi chỉ cần ước lượng nhanh.
- **30 ngày** có `30 × 86.400 = 2.592.000 giây`, khoảng **2,59 triệu giây**.
- **1 năm 365 ngày** có `365 × 86.400 = 31.536.000 giây`, khoảng **31,5 triệu giây**. Mốc này dùng 86.400 giây/ngày. Nếu dùng số nhẩm 100.000 giây/ngày thì phép nhân cho 36,5 triệu giây.

Các ví dụ sau dùng cùng một app học tập. Học sinh xem danh sách trò chơi, vào chơi và lưu kết quả. Số liệu và công suất trong ví dụ đều là giả định. Các đơn vị dung lượng `kB`, `MB` và `GB` dùng hệ thập phân như mục 5.2.

### 5.4.1. Average QPS — Trung bình app nhận bao nhiêu request mỗi giây?

`Tải trung bình = (DAU × số request trung bình mỗi người mỗi ngày) ÷ số giây trong ngày`

App có **1 triệu người dùng hoạt động mỗi ngày** (`DAU`), mỗi người gửi trung bình **10 request/ngày**. Tổng là **10 triệu request/ngày**, tương đương `10.000.000 ÷ 86.400 ≈ 116 request/giây` tính trên cả ngày. Nếu dùng số nhẩm 100.000 giây thì ra khoảng **100 request/giây**.

**Bẫy đơn vị.** Ví dụ đang đếm request đến API nên dùng **request/giây (RPS)**. Một request tải danh sách có thể tạo nhiều truy vấn SQL như mục 5.3.2, nên số truy vấn database mỗi giây có thể khác.

### 5.4.2. Peak QPS — Lúc đông nhất app cần chịu bao nhiêu request?

`Tải cao điểm ước tính = tải trung bình × hệ số cao điểm`

Giả sử nhiều lớp cùng vào chơi lúc 8 giờ sáng và tải cao điểm gấp **5 lần** trung bình. Khi đó `116 × 5 ≈ 580 request/giây`.

**Bẫy khi chọn hệ số.** Các mốc `2–3×` hoặc `5–10×` chỉ là giả định ban đầu. Khi có số liệu, hãy xem tải theo từng giây hoặc từng phút vào giờ cao điểm. Trung bình cả ngày có thể che mất những khoảng rất đông.

### 5.4.3. Storage — Lưu kết quả chơi một năm tốn bao nhiêu chỗ?

`Dung lượng dữ liệu = bản ghi mới/ngày × kích thước mỗi bản ghi × số ngày lưu`

Mỗi ngày app lưu **100.000 kết quả**, mỗi kết quả **2 kB**. Giữ dữ liệu trong **365 ngày** thì cần `100.000 × 2 kB × 365 = 73 GB` cho một bản sao. Nếu có **1 primary và 2 replica** lưu cùng dữ liệu, tổng cộng khoảng `73 × 3 = 219 GB` cho ba bản sao.

**Bẫy khi đếm.** Dùng số bản ghi **mới** mỗi ngày. Một request đọc danh sách có thể không tạo bản ghi kết quả nào. Khi tính dung lượng ổ đĩa thực tế, còn cần tính chỉ mục, log và khoảng trống vận hành.

### 5.4.4. Bandwidth — Mỗi giây API gửi bao nhiêu dữ liệu?

`Băng thông gửi ra = số phản hồi/giây × kích thước trung bình mỗi phản hồi`

Giả sử ở cao điểm API gửi **580 phản hồi/giây**, trung bình **20 kB/phản hồi**. Nhân hai số rồi đổi đơn vị được `11.600 kB/s = 11,6 MB/s = 92,8 Mbps`.

**Bẫy đơn vị.** **B** là byte, **b** là bit. `1 MB/s = 8 Mbps`. Ví dụ chỉ tính phần dữ liệu trong phản hồi API. Nếu tính băng thông cho ảnh bìa, dùng số lượt tải ảnh và kích thước ảnh riêng.

### 5.4.5. Cache Size — Cần bao nhiêu RAM cho các trò chơi được mở nhiều?

`Dung lượng dữ liệu cache ≈ số mục khác nhau cần lưu × kích thước trung bình mỗi mục`

Giả sử danh mục có **10.000 trò chơi**, trong đó **2.000 trò phổ biến nhất** chiếm khoảng **80% lượt mở chi tiết**. Nếu mỗi mục cache chiếm trung bình **20 kB**, phần dữ liệu cache cần khoảng `2.000 × 20 kB = 40 MB`.

**Bẫy khi đếm.** Một trò được mở 1.000 lần vẫn chỉ chiếm một mục cache trong ví dụ này. Quy tắc **80/20** giúp chọn giả định ban đầu. Nếu số liệu cho thấy cần 4.000 trò để bao phủ lượng truy cập mong muốn, hãy tính theo 4.000 mục. Cache thực tế còn có chi phí quản lý các mục.

### 5.4.6. Số server — Cần bao nhiêu instance backend?

`Số instance phục vụ = làm tròn lên(tải cao điểm ÷ công suất một instance)`

Một **instance** là một bản backend đang chạy và có thể nhận request. Giả sử kiểm thử tải cho thấy mỗi instance xử lý được **200 request/giây** mà vẫn đạt mục tiêu độ trễ. Với cao điểm **580 request/giây**, cần `làm tròn lên(580 ÷ 200) = 3 instance` để phục vụ.

| Số instance ban đầu | Số instance còn lại khi mất một | Công suất backend còn lại | Chịu được 580 request/giây? |
| ---: | ---: | ---: | --- |
| 3 | 2 | `2 × 200 = 400 request/giây` | Không đủ |
| 4 | 3 | `3 × 200 = 600 request/giây` | Đủ theo giả định |

Đó là **dự phòng N+1**. **N = 3** là số instance tối thiểu cần để phục vụ tải cao điểm. Chạy thêm **1 instance** giúp vẫn còn đủ 3 khi một instance ngừng. Cả bốn có thể phục vụ bình thường. Nếu bộ cân bằng tải chia đều **580 request/giây**, mỗi instance nhận **145 request/giây** khi cả bốn còn chạy và khoảng **193 request/giây** khi chỉ còn ba. Cả hai đều dưới mức **200 request/giây mỗi instance**.

**Điều kiện về database chung.** Sau khi một instance ngừng, lượng request đến app vẫn có thể là **580 request/giây**. Các instance còn lại vẫn gửi truy vấn đến cùng database. Nếu database bị quá tải, backend sẽ phải chờ truy vấn dù còn đủ công suất xử lý ở tầng backend. Mức **600 request/giây** là công suất backend ước tính khi tải được chia đều và database cùng các thành phần dùng chung theo kịp tải.

**Bẫy khi chia.** Cả tải cao điểm và công suất mỗi instance phải dùng cùng đơn vị và cùng loại lưu lượng. Làm tròn lên số instance cần phục vụ trước, rồi cộng số instance dự phòng theo số sự cố muốn chịu được.

> **Mẹo kiểm tra tự nhiên:** Sau khi tính xong, luôn dừng lại tự hỏi 3 câu: *Con số Storage này 1 DB gánh nổi không? Read QPS cao gấp bao nhiêu lần Write QPS để quyết định cần Cache/Replica không? Bandwidth lớn thế có cần CDN không?* (Xem bài giải mẫu chi tiết từng bước cho **TechStore 1M user** ở [Lab 0.1](../02-thuc-hanh-techstore.md)).
