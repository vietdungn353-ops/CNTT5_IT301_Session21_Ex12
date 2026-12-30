# Phân tích và thiết kế: báo cáo doanh thu theo tuần và so với kỳ trước

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `period_total` | `prefix: list[int]`, `first_day: int`, `last_day: int` | `int` (tổng doanh thu từ `first_day` đến hết `last_day`) | Bẫy 1 (ngày 2 đến 2): trả `revenue[1]`. Bẫy 2 (`first_day > last_day`, `first_day < 1`, `last_day > n`, hoặc sổ rỗng `n = 0`): ném `ValueError("khoảng ngày không hợp lệ")`. |
| `week_totals` | `prefix: list[int]` | `list[int]` (tổng doanh thu từng tuần 7 ngày kể từ ngày 1) | Bẫy 3 (tuần cuối thiếu ngày): tuần cuối lấy đến hết ngày `n` (ví dụ 16 ngày trả `[393, 458, 102]`). Sổ rỗng (`prefix = [0]`): trả `[]`. |
| `growth` | `prefix: list[int]`, `first_day: int`, `last_day: int` | `tuple[int, int, int]` gồm `(tổng kỳ này, tổng kỳ liền trước, chênh lệch)` | Bẫy 2 (khoảng sai): ném `ValueError("khoảng ngày không hợp lệ")`. Bẫy 4 (kỳ trước chạm/vượt đầu sổ, `prev_first < 1`): trả `(tổng kỳ này, None, None)`. Nếu `prev_first == 1` (vừa khít): trả đủ 3 số nguyên. |
| `period_line` | `prefix: list[int]`, `first_day: int`, `last_day: int` | `str` dạng `Ngày {a} đến {b}: {cur} triệu, kỳ trước {prev}, chênh {diff:+d}` | Bẫy 2 (khoảng sai): trả `Ngày {a} đến {b}: khoảng ngày không hợp lệ` (không dừng chương trình). Bẫy 4 (thiếu kỳ trước): trả `Ngày {a} đến {b}: {cur} triệu, chưa đủ dữ liệu kỳ trước`. |
| `report` | `revenue: list[int]`, `periods: list[tuple[int, int]]` | `list[str]` (dòng đầu tổng từng tuần nối bằng ` \| `, sau đó mỗi kỳ một dòng) | Bẫy 3 (sổ rỗng): dòng đầu là `"Chưa có doanh thu"`, các kỳ vẫn xử lý bình thường. Bẫy 2 (một kỳ sai): chỉ dòng đó báo lỗi, các kỳ khác vẫn in đúng. Bẫy 5 (100.000 ngày, 100.000 kỳ): chạy xong trong 2 giây. |

## 2. Đổi ngày trên lịch sang phép trừ trên prefix

Gọi $n = \text{len}(\text{revenue}) = \text{len}(\text{prefix}) - 1$.

| Cần tính | Đoạn `revenue[lo:hi]` | Phép trừ | Điều kiện |
|---|---|---|---|
| kỳ `first_day` đến `last_day` | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` | `1 <= first_day <= last_day <= n` |
| tuần thứ `w` ($w \ge 1$) | `revenue[7*(w - 1) : min(7*w, n)]` | `prefix[min(7*w, n)] - prefix[7*(w - 1)]` | `1 <= 7*(w - 1) + 1 <= n` |
| kỳ liền trước | Với $L = \text{last\_day} - \text{first\_day} + 1$: `revenue[first_day - L - 1 : first_day - 1]` | `prefix[first_day - 1] - prefix[first_day - L - 1]` | `first_day - L >= 1` (tức `2 * first_day - last_day - 1 >= 1`) |

## 3. Mảng cộng dồn của 16 ngày và ba kỳ chạy tay

Dữ liệu mẫu 16 ngày:
`revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63, 70, 88, 91, 52, 44, 58]`

Mảng cộng dồn `prefix` (độ dài 17, `prefix[0] = 0`):

| Chỉ số `k` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `revenue[k-1]` | - | 42 | 38 | 51 | 60 | 75 | 80 | 47 | 39 | 55 | 63 | 70 | 88 | 91 | 52 | 44 | 58 |
| `prefix[k]` | 0 | 42 | 80 | 131 | 191 | 266 | 346 | 393 | 432 | 487 | 550 | 620 | 708 | 799 | 851 | 895 | 953 |

Chạy tay ba kỳ:
1. **Ngày 8 đến 14** ($L = 14 - 8 + 1 = 7$ ngày):
   - Kỳ này: `prefix[14] - prefix[7] = 851 - 393 = 458`.
   - Kỳ trước: `prev_first = 8 - 7 = 1 >= 1`, `prev_last = 7` $\Rightarrow$ `prefix[7] - prefix[0] = 393 - 0 = 393`.
   - Chênh lệch: `458 - 393 = +65`.
   - Kết quả: `Ngày 8 đến 14: 458 triệu, kỳ trước 393, chênh +65`.

2. **Ngày 15 đến 16** ($L = 16 - 15 + 1 = 2$ ngày):
   - Kỳ này: `prefix[16] - prefix[14] = 953 - 851 = 102`.
   - Kỳ trước: `prev_first = 15 - 2 = 13 >= 1`, `prev_last = 14` $\Rightarrow$ `prefix[14] - prefix[12] = 851 - 708 = 143`.
   - Chênh lệch: `102 - 143 = -41`.
   - Kết quả: `Ngày 15 đến 16: 102 triệu, kỳ trước 143, chênh -41`.

3. **Ngày 3 đến 5** ($L = 5 - 3 + 1 = 3$ ngày):
   - Kỳ này: `prefix[5] - prefix[2] = 266 - 80 = 186`.
   - Kỳ trước: `prev_first = 3 - 3 = 0 < 1` $\Rightarrow$ không nằm trọn trong sổ.
   - Kết quả: `Ngày 3 đến 5: 186 triệu, chưa đủ dữ liệu kỳ trước`.

## 4. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `period_total(prefix, 2, 2)` (Bẫy 1) | `38` | `38` |
| `period_line(prefix, 5, 3)` (Bẫy 2) | `Ngày 5 đến 3: khoảng ngày không hợp lệ` | `Ngày 5 đến 3: khoảng ngày không hợp lệ` |
| `period_line(prefix, 10, 17)` (Bẫy 2) | `Ngày 10 đến 17: khoảng ngày không hợp lệ` | `Ngày 10 đến 17: khoảng ngày không hợp lệ` |
| `period_line(prefix, 0, 4)` (Bẫy 2) | `Ngày 0 đến 4: khoảng ngày không hợp lệ` | `Ngày 0 đến 4: khoảng ngày không hợp lệ` |
| `week_totals(prefix)` với 16 ngày (Bẫy 3) | `[393, 458, 102]` | `[393, 458, 102]` |
| `report([], [(1, 1)])` (Bẫy 3) | `['Chưa có doanh thu', 'Ngày 1 đến 1: khoảng ngày không hợp lệ']` | `['Chưa có doanh thu', 'Ngày 1 đến 1: khoảng ngày không hợp lệ']` |
| `growth(prefix, 9, 16)` (Bẫy 4 - vừa khít) | `(521, 432, 89)` | `(521, 432, 89)` |
| `growth(prefix, 3, 5)` (Bẫy 4 - thiếu ngày) | `(186, None, None)` | `(186, None, None)` |
| 100.000 ngày, 100.000 kỳ (Bẫy 5) | Xong trong 2 giây, trả 100.001 dòng | Đạt (`test_100000_ngay_100000_ky_trong_2_giay` xanh) |

## 5. Độ phức tạp

- **Dùng mảng cộng dồn (`report`)**:
  - Dựng `prefix` một lần: $O(n)$.
  - Tính `week_totals`: $\lceil n / 7 \rceil$ lần gọi `period_total`, mỗi lần $O(1)$ $\Rightarrow O(n)$.
  - Xử lý $q$ kỳ: mỗi kỳ gọi `growth` gồm tối đa 2 phép trừ trên `prefix` $\Rightarrow O(q)$.
  - **Tổng thời gian**: $O(n + q)$. Với $n = 100.000, q = 100.000$, chỉ tốn vài trăm nghìn phép toán cơ bản, chạy nhanh hơn nhiều so với giới hạn 2 giây.
  - **Bộ nhớ**: $O(n + q)$ (mảng `prefix` dài $n + 1$ và danh sách kết quả gồm $q + 1$ dòng).

- **So với cách cộng lại từ đầu cho từng kỳ**:
  - Mỗi kỳ dài tối đa $n$ ngày phải duyệt lại vòng lặp $\Rightarrow$ tổng thời gian $O(n \times q)$.
  - Với $n = 100.000, q = 100.000$, số phép cộng có thể lên tới $10^{10}$ phép toán, gây quá thời gian (timeout) nghiêm trọng.
