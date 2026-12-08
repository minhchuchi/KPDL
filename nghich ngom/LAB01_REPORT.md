# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** ...  
**Lớp:** ...  
**Mã sinh viên:** ...  
**Dữ liệu:** `transactions_demo.csv`  
**Link mã nguồn (nếu có):** ...

---

## 1. Làm sạch và tạo giỏ hàng

- **Số dòng trước / sau làm sạch:** `152` dòng (`43` hóa đơn) / `149` dòng (`40` hóa đơn) — đã loại bỏ `3` dòng không hợp lệ (`C600041` là hóa đơn hủy, `600042` có `UnitPrice = 0.0`, và `600043` thuộc quốc gia `France` ngoài phạm vi `United Kingdom`).
- **Vì sao phải loại bỏ hóa đơn hủy và số lượng/đơn giá âm?**
  - Hóa đơn hủy (bắt đầu bằng `C`) và số lượng âm phản ánh việc trả hàng hoặc hủy đơn chứ không phải hành vi mua hàng thực tế; nếu giữ lại sẽ làm sai lệch tập sản phẩm trong giỏ hàng.
  - Đơn giá `<= 0` thường là hàng tặng, điều chỉnh kế toán hoặc dữ liệu lỗi, không đại diện cho giao dịch mua bán thông thường.
- **Kích thước ma trận basket (hóa đơn × sản phẩm):** `(40, 9)` (tỷ lệ ô có sản phẩm là `0.4111`).
- **5 hàng đầu của ma trận basket (`basket_bool.csv`):**

| InvoiceNo | Apples | Bread | Butter | Coffee | Cookies | Eggs | Milk | Rice | Tea |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 600001 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600002 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600003 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 600004 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 600005 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

- **Ý nghĩa của hàng, cột và giá trị 0/1:**
  - Mỗi **hàng** tương ứng với một hóa đơn (`InvoiceNo`).
  - Mỗi **cột** tương ứng với một sản phẩm (`Description`).
  - Giá trị **1** nghĩa là hóa đơn đó có mua sản phẩm tương ứng (bất kể số lượng mua là bao nhiêu); giá trị **0** nghĩa là không mua.
- **Xác nhận file đầu ra đã tạo:** Đã chạy tuần tự 3 notebook (`01` → `02` → `03`) và tạo đầy đủ `data/processed/cleaned_transactions.csv`, `data/processed/basket_bool.csv`, `data/processed/association_rules.csv`.

---

## 2. Năm luật kết hợp đáng chú ý

Lấy từ kết quả `association_rules.csv` với cấu hình mặc định (`MIN_SUPPORT = 0.10`, `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`):

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | `Cookies, Rice` | `Eggs` | 0.175 | 1.000 | 5.000 |
| 2 | `Rice, Tea` | `Eggs` | 0.200 | 1.000 | 5.000 |
| 3 | `Eggs` | `Rice, Tea` | 0.200 | 1.000 | 5.000 |
| 4 | `Eggs` | `Rice` | 0.200 | 1.000 | 4.000 |
| 5 | `Rice` | `Eggs` | 0.200 | 0.800 | 4.000 |

---

## 3. Thử thay đổi `min_support` và phân tích chỉ số

Thực nghiệm trên dữ liệu `transactions_demo.csv` với `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`:

| `min_support` | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

- **Nhận xét vì sao tăng `min_support` làm giảm số luật:** Ngưỡng `min_support` là tỷ lệ xuất hiện tối thiểu để một tập mục được coi là "phổ biến". Khi tăng `min_support` từ `0.10` lên `0.20`, các tập mục ít xuất hiện hơn (trong khoảng `[0.10, 0.20)`) bị loại bỏ. Vì luật kết hợp chỉ được sinh ra từ các tập mục phổ biến, số tập mục phổ biến giảm một nửa (từ 70 xuống 35) kéo theo số luật giảm mạnh (từ 211 xuống 84).
- **Ví dụ luật có `confidence` cao nhưng `lift` không hấp dẫn:**
  - Luật `Milk → Tea` có `support = 0.275`, `confidence = 0.846` (84.6% người mua sữa cũng mua trà), nhưng `lift = 1.058` (rất gần `1`).
  - **Giải thích:** Do `Tea` vốn là mặt hàng rất phổ biến trong bộ dữ liệu (xuất hiện ở 80% hóa đơn), nên xác suất một hóa đơn có `Tea` vốn đã cao sẵn bất kể có mua `Milk` hay không. Vì vậy, `confidence` cao chưa chắc phản ánh sự gắn kết thực sự; cần xem cả `lift` (mức độ đồng xuất hiện so với độc lập) và `support` (độ phổ biến của cặp sản phẩm) để tránh kết luận sai.

---

## 4. Diễn giải 2 luật

- **Luật 1 (`Rice, Tea → Eggs`, support = 0.200, confidence = 1.000, lift = 5.000):** Trong dữ liệu mẫu, 20% tổng số hóa đơn có cả 3 mặt hàng `Rice`, `Tea`, `Eggs`. Toàn bộ 100% hóa đơn đã mua `Rice` và `Tea` đều có thêm `Eggs` trong giỏ, với mức độ đồng xuất hiện cao gấp 5 lần so với trường hợp mua ngẫu nhiên độc lập. *(Lưu ý: đây chỉ là mối tương quan đồng xuất hiện trong giỏ hàng, không kết luận rằng việc mua gạo và trà là nguyên nhân khiến khách mua trứng).*
- **Luật 2 (`Eggs → Rice`, support = 0.200, confidence = 1.000, lift = 4.000):** Có 20% tổng số hóa đơn chứa cả `Eggs` và `Rice`. Trong các hóa đơn có `Eggs`, 100% đều có `Rice`, và xác suất mua kèm `Rice` khi có `Eggs` cao gấp 4 lần so với mức trung bình chung.

---

## 5. Đề xuất và giới hạn

- **Đề xuất một hành động bán lẻ:** Thiết kế combo hoặc chương trình giảm giá nhẹ khi mua kèm bộ sản phẩm **Trứng (`Eggs`) – Gạo (`Rice`)**, hoặc đặt kệ trưng bày gạo và trứng gần nhau (hay gợi ý mua thêm `Eggs` tại quầy/giỏ hàng online khi khách đã chọn `Rice` và `Tea`).
  - **Điều kiện áp dụng:** Áp dụng cho nhóm khách hàng mua sắm nhu yếu phẩm gia đình hàng ngày, với điều kiện phải xác nhận lại quy luật trên dữ liệu giao dịch thực tế của cửa hàng trước khi triển khai diện rộng.
- **Dựa vào luật nào và vì sao:** Dựa vào các luật `Eggs → Rice` (`support = 0.200`, `confidence = 1.000`, `lift = 4.000`) và `Rice, Tea → Eggs` (`support = 0.200`, `confidence = 1.000`, `lift = 5.000`), vì các luật này có cả `support` đủ lớn (20% giao dịch), `confidence` rất cao và `lift` vượt trội (> 1).
- **Một hạn chế của kết luận:** Dữ liệu `transactions_demo.csv` là **dữ liệu giả lập rất nhỏ** (chỉ 40 hóa đơn và 9 sản phẩm sau làm sạch), không đại diện cho hành vi mua sắm thực tế; đồng thời luật kết hợp chỉ phản ánh **sự đồng xuất hiện** chứ không chứng minh được **quan hệ nhân quả** và chưa xét đến yếu tố thời gian, mùa vụ hay phân khúc khách hàng.
