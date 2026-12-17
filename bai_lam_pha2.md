# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:Phạm Lê Hoàng**
- **Lớp:KS25_cntt5**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Germini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://share.gemini.google/DacmCan3P7Bh**

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
(2 passed in 0.02s)

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("BH-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có BH-111, máy đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng BH-111, BH-222, BH-333; máy cuối rời hàng, sau đó thêm BH-444
   roi_hang trả True; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm BH-444: to_list() = ['BH-111', 'BH-222', 'BH-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng BH-111, BH-222; gọi roi_hang("BH-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False

### b) Phân tích độ phức tạp của `roi_hang`

- **Bước 1 (tìm node có giá trị `value`):** O(n) — trong trường hợp xấu nhất (`value` nằm ở cuối hàng hoặc không có trong hàng), thuật toán phải duyệt tuần tự qua toàn bộ n node.
- **Bước 2 (gỡ node khi đã biết node đứng trước):** O(1) — chỉ cần cập nhật lại một số lượng hằng số các liên kết (`next`, `head`, `tail`) và giảm `_size` đi 1.
- **Nếu đổi sang danh sách liên kết đôi:** Độ phức tạp của cả `roi_hang` **không giảm** (vẫn là O(n)), vì bước tìm kiếm node theo giá trị `value` vẫn phải duyệt tuyến tính qua tối đa n node trong trường hợp xấu nhất, trong khi bước gỡ node vốn đã là O(1)
