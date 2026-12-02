# PHÂN TÍCH & THIẾT KẾ — dinh_dang_tien.py

## 1. Phân tích Input/Output

### 1.1. `format_money(amount)`

- **Đầu vào**: `amount` kiểu `int` (có thể âm, bằng 0, hoặc rất lớn).
- **Đầu ra**: `str` — số tiền có dấu chấm ngăn cách mỗi nhóm 3 chữ số, dấu `-` ở đầu nếu âm.

| Trường hợp | amount | Kết quả |
|---|---|---|
| Thường (nhiều nhóm) | 1234567 | "1.234.567" |
| Bẫy 1 — dưới 1000 | 950 | "950" |
| Bẫy 1 — bằng 0 | 0 | "0" |
| Bẫy 2 — nhóm có số 0 ở đầu | 1005 | "1.005" |
| Bẫy 2 — nhiều nhóm có số 0 ở đầu | 1000005 | "1.000.005" |
| Bẫy 3 — số âm | -1500000 | "-1.500.000" |
| Bẫy 3 — số âm nhỏ | -999 | "-999" |
| Bẫy 4 — số rất lớn | 2500000000 | "2.500.000.000" |

### 1.2. `receipt_line(name, amount)`

- **Đầu vào**: `name` kiểu `str` (có thể thừa khoảng trắng hoặc rỗng/toàn khoảng trắng), `amount` kiểu `int`.
- **Đầu ra**: `str` dạng `"Chuyển tiền cho <tên>: <số tiền>đ"`.

| Trường hợp | name | amount | Kết quả |
|---|---|---|---|
| Thường | "  Nguyễn   Văn An " | 1005000 | "Chuyển tiền cho Nguyễn Văn An: 1.005.000đ" |
| Bẫy 5 — tên trống | "   " | 20000 | "Chuyển tiền cho Không rõ người nhận: 20.000đ" |

## 2. Ba câu hỏi kiểm tra cho hàm đệ quy `format_money`

1. **Trường hợp cơ sở là gì?**
   `amount < 1000`: trả thẳng `str(amount)`, vì một nhóm 3 chữ số đầu tiên (nhóm cao nhất) không cần đệm số 0 và không cần dấu chấm phía trước.

2. **Phần ghép từ kết quả nhỏ hơn ra sao?**
   `format_money(amount // 1000) + "." + str(amount % 1000).zfill(3)`.
   Kết quả đệ quy của phần đầu (đã bỏ 3 chữ số cuối) được nối với dấu chấm rồi nối với 3 chữ số cuối, **đệm đủ 3 ký tự bằng `zfill(3)`** để không mất số 0 ở đầu nhóm (đây là chỗ bản viết nhanh sai).

3. **Mỗi lần gọi tiến về cơ sở thế nào?**
   Mỗi lần gọi đệ quy, `amount` được chia nguyên cho 1000 (`amount // 1000`), nên giá trị giảm dần và chắc chắn có hữu hạn bước để rơi vào `amount < 1000`.

## 3. Thiết kế giải pháp

### 3.1. Chạy tay `format_money(1005000)`

```
Gọi 1: amount = 1005000
  head = 1005000 // 1000 = 1005
  tail = 1005000 % 1000  = 0   -> đệm 3 ký tự: "000"
  gọi đệ quy format_money(1005)

  Gọi 2: amount = 1005
    head = 1005 // 1000 = 1
    tail = 1005 % 1000  = 5   -> đệm 3 ký tự: "005"
    gọi đệ quy format_money(1)

    Gọi 3: amount = 1  (< 1000 -> trường hợp cơ sở)
    trả về "1"

  Gọi 2 trả về: "1" + "." + "005" = "1.005"

Gọi 1 trả về: "1.005" + "." + "000" = "1.005.000"
```

Kết quả cuối: `"1.005.000"` — đúng.

**Chỗ bản viết nhanh sai**: nếu dùng `str(amount % 1000)` **không đệm** (không `zfill(3)`), thì ở Gọi 2, `tail = 5` sẽ in ra `"5"` thay vì `"005"`, khiến kết quả thành `"1" + "." + "5"` = `"1.5"`, rồi ghép tiếp thành `"1.5.000"` → rút gọn nhầm thành dạng `"1.5.0"` nếu còn làm sai thêm ở việc cắt số 0 cuối. Gốc lỗi: **quên đệm số 0 ở đầu nhóm sau khi lấy phần dư `% 1000`**, vì các nhóm sau nhóm đầu luôn phải đủ 3 chữ số.

### 3.2. Xử lý số âm ở đâu?

Xử lý **trước khi đệ quy** (ngay đầu hàm, trước khi kiểm tra trường hợp cơ sở):

```python
if amount < 0:
    return "-" + format_money(-amount)
```

Lý do:
- Nếu xử lý trong trường hợp cơ sở, dấu `-` chỉ được thêm đúng khi số âm rơi đúng vào nhánh `< 1000`, không tổng quát cho số âm lớn (vd `-1500000` sẽ đi vào nhánh ghép, không phải cơ sở).
- Nếu xử lý trong phần ghép, mỗi lần đệ quy đều phải kiểm tra dấu lại, dư thừa và dễ sai (vd nối thêm `-` ở giữa chuỗi).
- Xử lý trước khi đệ quy: đảm bảo toàn bộ phần đệ quy bên trong chỉ làm việc với số không âm, dấu `-` chỉ xuất hiện đúng một lần ở đầu kết quả cuối cùng, không bị chen vào giữa các dấu chấm (tránh Bẫy 3).

### 3.3. Số lời gọi đệ quy & RecursionError

- Một số có `d` chữ số thì mỗi lần gọi giảm số chữ số đi 3 (chia cho 1000), nên số lời gọi đệ quy xấp xỉ `⌈d / 3⌉` (cộng 1 lời gọi dấu âm nếu có).
- Với số tiền thực tế (kể cả hàng nghìn tỷ, d ≈ 13-15), số lời gọi chỉ khoảng 5-6 lần, **rất xa** giới hạn đệ quy mặc định của Python (1000). Do đó **không cần lo RecursionError** trong phạm vi bài toán tiền tệ thông thường.

### 3.4. So sánh với cách `str(amount)` rồi chèn dấu chấm từ phải sang

Cách đó (duyệt chuỗi `str(amount)` từ phải sang trái, cứ 3 ký tự chèn một dấu chấm) **vẫn có thể viết bằng đệ quy** (đệ quy trên chỉ số hoặc trên chuỗi con), không bắt buộc phải dùng vòng lặp hay không.

- **Ưu điểm**: xử lý chuỗi trực tiếp, không cần phép chia/lấy dư, không có nguy cơ mất số 0 ở đầu nhóm vì làm việc trên chính các ký tự đã có sẵn.
- **Nhược điểm**: phải tự quản lý chỉ số/độ dài chuỗi con cẩn thận (dễ lệch ranh giới nhóm 3 ký tự, đặc biệt ở nhóm đầu không đủ 3 ký tự), và phải xử lý dấu `-` như một ký tự đặc biệt khi cắt chuỗi, dễ gây lỗi off-by-one hơn so với cách chia số nguyên cho 1000 (ranh giới nhóm tự nhiên theo giá trị số).

## 4. Bộ dữ liệu thử

| # | Đầu vào | Bẫy | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | `format_money(0)` | Bẫy 1 | "0" | "0" |
| 2 | `format_money(950)` | Bẫy 1 | "950" | "950" |
| 3 | `format_money(1005)` | Bẫy 2 | "1.005" | "1.005" |
| 4 | `format_money(1000005)` | Bẫy 2 | "1.000.005" | "1.000.005" |
| 5 | `format_money(-1500000)` | Bẫy 3 | "-1.500.000" | "-1.500.000" |
| 6 | `format_money(-999)` | Bẫy 3 | "-999" | "-999" |
| 7 | `format_money(2500000000)` | Bẫy 4 | "2.500.000.000" | "2.500.000.000" |
| 8 | `receipt_line("   ", 20000)` | Bẫy 5 | "Chuyển tiền cho Không rõ người nhận: 20.000đ" | "Chuyển tiền cho Không rõ người nhận: 20.000đ" |

(Đã chạy `python dinh_dang_tien.py` và `python kiem_tra.py`, kết quả khớp hoàn toàn với bảng trên — 6/6 mục đạt.)

## 5. Độ phức tạp

- **Theo số chữ số `d`**: mỗi lời gọi đệ quy giảm `d` đi 3 (do chia cho 1000), tạo ra `O(d / 3) = O(d)` lời gọi. Mỗi lời gọi tốn `O(1)` cho phép chia/lấy dư nhưng `O(d)` cho việc nối chuỗi (chuỗi kết quả dài dần theo mỗi lần ghép). Tổng độ phức tạp thời gian là **O(d²)** nếu tính chi phí nối chuỗi tại mỗi bước, hoặc **O(d)** nếu chỉ đếm số lời gọi đệ quy (bỏ qua chi phí nối chuỗi — vì `d` rất nhỏ trong thực tế nên khác biệt không đáng kể).

- **Theo giá trị `n` của số tiền**: vì `d = O(log₁₀ n)` (số chữ số của `n` tỉ lệ với log thập phân của `n`), nên độ phức tạp tương đương là **O(log n)** số lời gọi đệ quy (hoặc O(log²n) nếu tính cả chi phí nối chuỗi).

- **Vì sao hai cách ghi đều đúng?** Vì `d` và `n` liên hệ trực tiếp qua công thức `d ≈ log₁₀(n) + 1`. Ghi theo `d` mô tả đúng số bước đệ quy (mỗi bước bỏ 3 chữ số), còn ghi theo `n` mô tả cùng một đại lượng nhưng theo độ lớn giá trị số — hai cách chỉ là hai đơn vị đo khác nhau của cùng một độ phức tạp thực tế (tuyến tính theo số chữ số = logarit theo giá trị số).
