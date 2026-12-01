# Bài 3: Latency, Throughput, Percentile (`p50`/`p99`), SLA/SLO & "Số 9"

[← Bài 2: Load Balancer, Proxy & CDN](./02-load-balancer-proxy-cdn.md) · [Mục lục Concepts](./README.md) · [Bài 4: CAP & PACELC →](./04-cap-va-pacelc.md)

---

## 3.1. Latency vs Response Time vs Throughput & Điểm bão hòa

- **Latency (độ trễ)** là thời gian trôi qua giữa hai mốc của phép đo. Có thể đo một chặng, như từ lúc client gửi request đến lúc server nhận được request, hoặc đo đầu cuối, từ lúc client gửi request đến lúc nhận đủ response.
- **Response time (thời gian phản hồi)** trong bài này được đo ở client, từ lúc gửi request đến lúc nhận byte cuối cùng của response. Khi đo latency với cùng hai mốc đó, hai thuật ngữ chỉ cùng một khoảng thời gian.
- **Throughput (Thông lượng):** Lượng công việc hệ thống hoàn thành trong 1 đơn vị thời gian: **QPS** (*Queries Per Second*), **RPS** (*Requests Per Second*), hoặc **MB/s**.

**Ví dụ.** App gửi request lấy danh sách trò chơi. Giả sử request đi qua các bước sau.

| Khoảng thời gian đo | Thời lượng |
| --- | ---: |
| Client gửi request → server nhận được request | 40 ms |
| Server nhận request → bắt đầu xử lý (chờ trong hàng đợi) | 60 ms |
| Server bắt đầu xử lý → có response để gửi | 100 ms |
| Server bắt đầu gửi response → client nhận byte cuối cùng | 40 ms |

**Latency mạng chiều đi là 40 ms.** Ở mốc này server vừa nhận request và app vẫn đang chờ. **Response time là 240 ms** (`40 + 60 + 100 + 40`), cũng là **latency đầu cuối** của request.

Khi đọc dashboard, hãy xem chỉ số bắt đầu và kết thúc ở đâu. Ví dụ, nếu cả hai chỉ số bắt đầu lúc client gửi request, `latency` dừng ở byte đầu tiên và `response time` dừng ở byte cuối cùng, thì chênh lệch là thời gian từ lúc client nhận byte đầu tiên đến lúc nhận byte cuối cùng.

**Mối quan hệ sống còn khi tăng tải (Little's Law & Điểm bão hòa):**
- Khi số người dùng đồng thời (concurrency) còn thấp: tăng tải → **Throughput tăng đều** và **Latency giữ ổn định**.
- Khi chạm ngưỡng bão hòa tài nguyên (CPU 100%, DB connection pool đầy 100/100, hoặc khóa dòng dữ liệu): request mới bị kẹt trong hàng đợi chờ (**Queueing Time tăng vọt**), CPU tốn nhiều thời gian đảo ngữ cảnh (**Context Switching**) → **Throughput chững lại hoặc tụt xuống**, còn **Latency dựng đứng theo đường cong chữ J (Hockey-stick curve)**!

---

## 3.2. Tại sao phải nhìn Percentile (`p50`, `p95`, `p99`) thay vì Trung bình (`avg`)?

Độ trễ web thường có **phân phối lệch phải với đuôi dài** (*right-skewed distribution with a long tail*). Phần lớn request hoàn tất nhanh, còn một số ít mất nhiều thời gian hơn.

![Trong 100 request minh họa, 95 mất 10 ms và 4 mất 40 ms ở phía trái, còn 1 mất 2.000 ms nằm xa về phía phải.](../images/latency-right-skew.png)

Biểu đồ dùng dữ liệu giả định của 100 lần gọi API lấy danh sách trò chơi. Trục ngang là thời gian app chờ nhận đủ phản hồi, trục dọc là số request. Có **99 request hoàn tất trong 40 ms**, tập trung sát bên trái. Request mất **2.000 ms** nằm xa về bên phải. Chữ “dài” chỉ khoảng cách trên trục thời gian, nên ngay cả một request rất chậm cũng có thể làm đuôi kéo ra xa.

- **`p50` (Median):** 50% số request nhanh hơn giá trị này — đại diện cho trải nghiệm "thông thường".
- **`p95`:** 95% số request nhanh hơn mốc này (5% chậm nhất nằm phía trên).
- **`p99`:** 99% số request nhanh hơn mốc này — phản ánh trực diện nhóm **1% chậm nhất**.

**3 lý do thực tế buộc phải đo theo `p99` (DDIA Ch.1):**
1. **Trung bình (`avg`) che giấu thảm họa:** Giả sử 99 request mất **10 ms**, 1 request dính DB lock mất **2,010 ms** → `avg` = **30 ms** (nhìn báo cáo rất đẹp!), nhưng `p99` = **2,010 ms** (1% người dùng đang chờ hơn 2 giây!).
2. **Những khách hàng giá trị nhất hay rơi vào `p99`:** Khách VIP mua nhiều nhất ở TechStore có giỏ hàng nặng nhất, lịch sử đơn hàng dài nhất, nên các câu query của họ chính là những câu chậm nhất nằm ở `p99`!
3. **Hiệu ứng khuếch đại Tail Latency (*Tail at Scale*):** Một trang chi tiết sản phẩm thường gọi **song song 20 API/microservice con** (giá, tồn kho, khuyến mãi, đánh giá, gợi ý...). Trang web chỉ render xong khi **API chậm nhất** trong 20 lời gọi trả về! Nếu mỗi API con có `1%` xác suất chậm (`> p99`), thì xác suất người dùng bị dính chậm khi mở trang là:
   $$P(\text{ít nhất 1 call chậm}) = 1 - 0.99^{20} \approx \mathbf{18.2\%}$$
   *(Gần 1/5 lượt tải trang bị chậm — `p99` của từng service con bị khuếch đại thành `~p82` ở đầu người dùng! Để giảm hiệu ứng này, các hệ lớn dùng **Hedged Requests**: quá `p95` ms chưa thấy hồi âm thì gửi thêm bản sao sang replica khác).*

---

## 3.3. SLI, SLO, SLA, Error Budget & Bảng "Số 9"

### 3.3.1. SLI, SLO và SLA qua cùng một API

Tiếp tục ví dụ app tải danh sách trò chơi. Trong một kỳ 30 ngày, app ghi nhận **10.000 request** thuộc phạm vi đo. Trong đó, **9.994 request** nhận phản hồi thành công và **6 request** gặp lỗi hoặc hết thời gian chờ.

| Thuật ngữ | Câu hỏi cần trả lời | Ví dụ với API danh sách trò chơi |
| --- | --- | --- |
| **SLI** (*Service Level Indicator*) | Mình đo điều gì, và kết quả là bao nhiêu? | Đo tỷ lệ request thành công ở phía app. Trong kỳ này, SLI đo được là `9.994 / 10.000 = 99,94%`. |
| **SLO** (*Service Level Objective*) | Đội kỹ thuật đặt mục tiêu bao nhiêu cho chỉ số đó? | Ít nhất **99,9%** request thành công trong kỳ 30 ngày. Kết quả **99,94%** đạt mục tiêu. |
| **SLA** (*Service Level Agreement*) | Mình đã thỏa thuận gì với khách hàng và xử lý thế nào nếu hụt mức cam kết? | Giả sử thỏa thuận cam kết ít nhất **99,5%** request thành công với cùng cách đo và kỳ đánh giá. Nếu thấp hơn mức đó, khách hàng có thể được giảm phí theo điều khoản. |

Giả sử kỳ sau đo được **99,8%**. Đội kỹ thuật đã hụt SLO **99,9%**, nhưng vẫn đạt mức cam kết **99,5%** trong SLA. Trong ví dụ này, đặt SLO cao hơn SLA giúp đội có thời gian xử lý vấn đề trước khi chạm ngưỡng cam kết với khách hàng. [Google SRE Workbook – Implementing SLOs](https://sre.google/workbook/implementing-slos/)

Đội cũng có thể đặt SLO riêng cho tốc độ, chẳng hạn **ít nhất 95% request nhận phản hồi thành công trong 250 ms**, đo từ app. Một request thành công sau **500 ms** vẫn đạt tiêu chí thành công ở bảng trên nhưng hụt tiêu chí tốc độ. Mỗi SLO có ngân sách lỗi riêng theo tiêu chí của nó. [Google SRE Workbook – Example SLO Document](https://sre.google/workbook/slo-document/)

### 3.3.2. Error Budget còn bao nhiêu?

**Error Budget (ngân sách lỗi)** là số lần hoặc thời lượng dịch vụ có thể không đạt tiêu chí đo mà vẫn đạt SLO trong kỳ.

Chữ **“ngân sách”** ở đây chỉ **phần dư mà mục tiêu cho phép**, tính bằng số request lỗi trong ví dụ này. Trong **10.000 request**, SLO **99,9%** yêu cầu ít nhất **9.990 request thành công**. Chênh lệch `10.000 − 9.990 = 10` chính là ngân sách lỗi. Nói **“đã dùng 6”** nghĩa là đã xảy ra 6 lỗi. **“Còn 4”** nghĩa là còn có thể có thêm tối đa 4 lỗi mà vẫn đạt mục tiêu, với tổng số request của kỳ là 10.000.

Tính theo tỷ lệ cũng cho cùng kết quả. Với SLO **99,9%** request thành công, tỷ lệ request được phép thất bại là `100% − 99,9% = 0,1%`.

- API có **10.000 request**, nên ngân sách của kỳ là `10.000 × 0,1% = 10 request` thất bại.
- Đã có **6 request** thất bại, tức đã dùng **60%** ngân sách. Với tổng số request của kỳ này, còn dư **4 request** so với ngưỡng.
- Nếu có **đúng 10 request** thất bại trên cùng tổng số 10.000, ngân sách đã dùng hết và SLI vẫn vừa đạt **99,9%**. Từ **11 request** thất bại trở đi, SLI thấp hơn mục tiêu.

Khi ngân sách gần cạn hoặc đã vượt, đội có thể ưu tiên xử lý nguyên nhân lỗi hoặc hoãn một bản phát hành có rủi ro, tùy chính sách đã thống nhất. [Google SRE Workbook – Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/)

### 3.3.3. Cách đọc bảng Availability “số 9”

**Availability (tính sẵn sàng)** cho biết người dùng có sử dụng được dịch vụ khi cần hay không. Ví dụ, nếu học sinh mở được danh sách trò chơi thì tính năng đó đang sẵn sàng. Nếu API bị sự cố và danh sách không tải được, tính năng đó không sẵn sàng dù app vẫn mở được.

Bảng dưới đo **availability theo thời gian**. Giả sử theo dõi tính năng trong **100 phút**. Học sinh có thể tải danh sách trong **99 phút**, còn **1 phút** tính năng bị gián đoạn. Availability trong kỳ là `99 / 100 = 99%`. Phút gián đoạn đó được gọi là **downtime**.

| Mục tiêu availability | Downtime / năm (365 ngày) | Downtime / kỳ 30 ngày | Downtime / ngày |
| --- | ---: | ---: | ---: |
| **99% (2 số 9)** | 3,65 ngày | 7,2 giờ | 14,4 phút |
| **99,9% (3 số 9)** | 8,76 giờ | 43,2 phút | 1,44 phút |
| **99,95%** | 4,38 giờ | 21,6 phút | 43,2 giây |
| **99,99% (4 số 9)** | 52,56 phút | 4,32 phút | 8,64 giây |
| **99,999% (5 số 9)** | ≈ 5,26 phút | 25,92 giây | 0,864 giây |

Giả sử SLO của tính năng là **99,9% trong 30 ngày**. Cách đọc bảng như sau.

1. **Chọn dòng theo mục tiêu.** Tìm dòng **99,9%**. Con số này có ba chữ số 9 nên gọi là **“ba số 9”**.
2. **Chọn cột theo kỳ đo.** Ở cột **“Downtime / kỳ 30 ngày”**, ô giao với dòng 99,9% ghi **43,2 phút**, tức **43 phút 12 giây**. Đây là tổng downtime tối đa của cả kỳ.
3. **Cộng các lần gián đoạn trong kỳ.** Nếu tính năng ngừng **15 phút** vào tuần đầu và **20 phút** vào tuần sau, tổng là **35 phút**, nên vẫn đạt SLO. Nếu có thêm một lần ngừng **10 phút**, tổng lên **45 phút** và kỳ đó hụt SLO.

**Công thức tổng quát khi đo theo thời gian**

`Downtime = Tổng thời gian của kỳ đo × (1 − Availability)`

- Đổi **availability** từ phần trăm sang số thập phân trước khi trừ. Chẳng hạn, `99,9% = 0,999`, nên phần thời gian gián đoạn là `1 − 0,999 = 0,001 = 0,1%`.
- Chọn đơn vị cho **tổng thời gian của kỳ đo**. Nếu nhập theo phút thì downtime trả về theo phút. Nếu nhập theo giây thì kết quả theo giây.
- Nếu dùng **availability mục tiêu**, kết quả là **downtime tối đa được phép** trong kỳ. Nếu dùng **availability thực tế**, kết quả là **downtime thực tế** và có thể xấp xỉ nếu tỷ lệ đã được làm tròn.

Ví dụ, với mục tiêu **99,9% trong 30 ngày**, kỳ đo có `30 × 24 × 60 = 43.200 phút`. Downtime tối đa là `43.200 × (1 − 0,999) = 43,2 phút`, tức **43 phút 12 giây**. Đây là ngân sách lỗi của SLO này, tính bằng thời gian gián đoạn.

Nếu nâng mục tiêu lên **99,99%** (“bốn số 9”), ngân sách trong 30 ngày giảm còn **4,32 phút**, tức chỉ bằng một phần mười. Cùng một sự cố **5 phút**, nếu đó là lần gián đoạn duy nhất trong kỳ, thì vẫn đạt mục tiêu **99,9%** nhưng hụt mục tiêu **99,99%**.

Hai mục tiêu cùng ghi **99,9%** có thể dùng hai đơn vị khác nhau. Khi đo theo **request**, ví dụ ở trên cho phép 10 request thất bại trên 10.000 request. Khi đo theo **thời gian**, bảng cho phép 43,2 phút downtime trong 30 ngày. Số request lỗi trong một phút còn phụ thuộc vào lượng truy cập và số người bị ảnh hưởng vào phút đó. [Google SRE – Measuring Reliability](https://sre.google/resources/practices-and-processes/measuring-reliability/)

### 3.3.4. Availability của hệ thống nhiều thành phần

Các phép tính dưới đây giả sử trạng thái hoạt động của các thành phần độc lập với nhau.

- **Phụ thuộc nối tiếp.** Hệ thống chỉ hoạt động khi cả Web App và Database cùng hoạt động.
  $$A_{\text{total}} = A_{\text{app}} \times A_{\text{db}}$$
  Ví dụ, Web App và Database mỗi bên có availability **99,9%**. Availability tổng là `0,999 × 0,999 = 99,8001%`.
- **Dự phòng song song.** Nếu một trong hai instance hoạt động là đủ phục vụ, hệ thống chỉ ngừng khi cả hai cùng ngừng.
  $$A_{\text{parallel}} = 1 - (1 - A)^2$$
  Ví dụ, mỗi instance có availability **99,9%**. Xác suất cả hai cùng ngừng tại một thời điểm là `0,001 × 0,001 = 0,000001`, nên availability tổng là **99,9999%** theo giả định trên.
