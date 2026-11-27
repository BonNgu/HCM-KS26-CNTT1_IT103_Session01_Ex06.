# Bài tập: Rà soát & chuẩn hóa Prompt C.R.A.F.T cho UX Writing

## Bước 1: Rà soát phát hiện lỗi

### Bảng lỗi thành phần C.R.A.F.T trong 3 Prompt

| Prompt | Thành phần thiếu / yếu |
|---|---|
| **P1** | Thiếu gần hết: không có Context, không có Role, không có Format (giới hạn ký tự), không có Tone. Chỉ có Action rất chung chung. |
| **P2** | Có đủ 5 thành phần nhưng Format ("Ngắn gọn") quá mơ hồ, không có con số ký tự cụ thể. Context cũng thiếu thông tin nghiệp vụ (mốc ưu đãi, quy tắc tính tiền). |
| **P3** | Thiếu Role (không nói rõ AI đóng vai gì, ví dụ UX Copywriter). Context gộp chung với quy tắc nghiệp vụ nên hơi rối. |

### Bảng lỗi trong 3 bản nháp AI

| Bản nháp | Lỗi phát hiện |
|---|---|
| **D1** | Tính sai số tiền cần mua thêm: AI ghi **26.000đ**, nhưng đúng phải là **36.000đ** (100.000đ − 64.000đ = 36.000đ). |
| **D2** | Vượt giới hạn ký tự: câu dài **43 ký tự**, trong khi giới hạn nút CTA là **20 ký tự** → vượt **23 ký tự**. |
| **D3** | Vi phạm nhiều heuristic: (1) đổ lỗi cho người dùng ("vì bạn đặt quá muộn"), (2) dùng mã lỗi kỹ thuật vô nghĩa với người dùng ("Lỗi 503"), (3) không có lối ra / gợi ý hành động tiếp theo cho khách. |

## Bước 2: Chuẩn hóa Prompt và viết lại nội dung

### Viết lại P1 (đủ 5 thành phần C.R.A.F.T)

> **Context:** Màn hình giỏ hàng ứng dụng đặt đồ ăn, quán khách chọn vừa đóng cửa trước khi khách kịp đặt món.
> **Role:** Bạn là UX Writer chuyên viết nội dung lỗi thân thiện với người dùng.
> **Action:** Viết thông báo báo quán đã đóng cửa và gợi ý khách tìm quán tương tự.
> **Format:** Tối đa 60 ký tự, không dùng mã lỗi kỹ thuật.
> **Tone:** Nhẹ nhàng, rõ ràng, không đổ lỗi cho người dùng.

### Sửa lại D1 (điền đúng số tiền 36.000đ)

> "Mua thêm 36.000đ để giảm ngay 15.000đ phí giao hàng"

Số ký tự: **51 ký tự** (≤ 60 ký tự).

### Sửa lại D2 (≤ 20 ký tự, có hành động + tổng tiền)

> "Thanh toán 80.000đ"

Số ký tự: **18 ký tự** (≤ 20 ký tự).

### Sửa lại D3 (ngôn ngữ tự nhiên, không đổ lỗi, có gợi ý)

> "Quán đã đóng cửa. Xem gợi ý quán tương tự nhé?"

Số ký tự: **46 ký tự** (≤ 60 ký tự).
