# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

| k | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Doanh thu ngày k | | 42 | 38 | 51 | 60 | 75 | 80 | 47 | 39 | 55 | 63 |
| `prefix[k]` | 0 | 42 | 80 | 131 | 191 | 266 | 346 | 393 | 432 | 487 | 550 |

Với "ngày 3 đến 5", mã hiện tại tính `prefix[5] - prefix[3]` = 266 - 131 = **135**.

`prefix[3]` đã gồm cả ngày 3, nên phép trừ bỏ mất ngày này. Thực chất chỉ cộng **ngày 4 và ngày 5**: 60 + 75 = 135. Đúng phải là 51 + 60 + 75 = **186**.

## 2. Đổi ngày sang vị trí

Ngày d nằm ở vị trí `d - 1`. Đoạn `revenue[lo:hi]` tính vị trí `lo` và không tính vị trí `hi`:

- `lo` là vị trí của ngày đầu: `first_day - 1`.
- `hi` là vị trí ngay sau ngày cuối: `(last_day - 1) + 1 = last_day`.

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (`lo = 2`, `hi = 5`) | `prefix[5] - prefix[2]` = 266 - 80 = 186 |
| ngày first_day đến last_day | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

Số ngày trong đoạn là `hi - lo = last_day - first_day + 1`, đúng với khoảng gồm cả hai đầu.

## 3. Khoảng một ngày

Khi `first_day == last_day`, mã hiện tại lấy một phần tử trừ chính nó, ví dụ ngày 7: `prefix[7] - prefix[7]` = 393 - 393 = 0. Kết quả **luôn là 0**, bất kể doanh thu.

Sau khi sửa:

- Ngày 7: `prefix[7] - prefix[6]` = 393 - 346 = 47.
- `period_total(prefix, 1, 1)` = `prefix[1] - prefix[0]` = 42 - 0 = **42**.

## 4. Không truy cập ngoài mảng

`prefix` có n + 1 phần tử, chỉ số hợp lệ từ 0 đến n. Từ `1 <= first_day <= last_day <= n` suy ra:

- `last_day` nằm trong đoạn từ 1 đến n.
- `first_day - 1` nằm trong đoạn từ 0 đến n - 1.

Cả hai đều hợp lệ, và không có chỉ số âm (Python không báo lỗi với chỉ số âm mà lặng lẽ đọc từ cuối list).

Khi `first_day = 1`, phần tử được dùng là **`prefix[0] = 0`**, tổng của 0 ngày đầu. Nhờ phần tử này, công thức dùng chung cho cả ngày 1, không cần `if` riêng.

## 5. Vì sao chậm

Dòng gây chậm là `prefix = build_prefix(revenue)` nằm **trong** vòng lặp của `answer_all`: mỗi câu hỏi lại dựng mảng từ đầu.

| n = q = 20.000 | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Số lần dựng mảng | 20.000 | 1 |
| Phép cộng doanh thu | 20.000 × 20.000 = **400 triệu** | **20.000** |
| Phép trừ hai phần tử `prefix` | 20.000 | 20.000 |
| Thời gian trên máy của em | khoảng 12 giây (ước lượng từ 500 câu hỏi) | khoảng 0,01 giây |

Cách sửa là đưa dòng dựng mảng ra trước vòng lặp.

## 6. Khi dữ liệu thay đổi

Mảng cộng dồn là bản tính sẵn, **không tự cập nhật** khi `revenue` đổi. Nếu sửa doanh thu ngày d sau khi đã dựng:

- Các phần tử từ `prefix[d]` đến `prefix[n]` đều lỗi thời.
- Câu hỏi có khoảng **chứa ngày d** vẫn trả tổng cũ, mà không có báo lỗi nào.
- Câu hỏi có khoảng không chứa ngày d vẫn đúng, vì hai phần tử đem trừ hoặc cùng chưa gồm ngày d, hoặc cùng gồm giá trị cũ của nó.

Muốn đúng phải dựng lại (ít nhất từ vị trí d), tốn O(n) xấu nhất. Vì vậy mảng cộng dồn hợp với dữ liệu ít thay đổi và nhiều câu hỏi. Ở đây `answer_all` dựng lại một lần trong mỗi lần gọi, nên lần gọi sau khi sửa doanh thu sẽ dùng số mới.

## 7. Độ phức tạp trước và sau khi sửa

Với n ngày và q câu hỏi:

| | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Dựng mảng cộng dồn | O(n) cho mỗi câu hỏi | O(n) một lần |
| Mỗi phép trừ | O(1) | O(1) |
| **Tổng thời gian** | **O(n · q)** | **O(n + q)** |
| Bộ nhớ | O(n + q) | O(n + q): O(n) cho `prefix`, O(q) cho các dòng trả lời |

## 8. Bộ dữ liệu thử

Dùng mười ngày mẫu `[42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`.

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `(1, 1)` | 42 | `Ngày 1 đến 1: 42 triệu đồng` (mã cũ: 0) |
| Một ngày cuối: `(10, 10)` | 63 | `Ngày 10 đến 10: 63 triệu đồng` (mã cũ: 0) |
| Cả kỳ: `(1, 10)` | 42 + 38 + 51 + 60 + 75 + 80 + 47 + 39 + 55 + 63 = 550 | `Ngày 1 đến 10: 550 triệu đồng` (mã cũ: 508) |
| Hai ngày liền nhau: `(6, 7)` | 80 + 47 = 127 | `Ngày 6 đến 7: 127 triệu đồng` (mã cũ: 47) |
| Danh sách câu hỏi rỗng: `[]` | `[]` | `[]` (mã cũ: `[]`) |

Chạy `python doanh_thu_ngay.py` sau khi sửa:

```
Ngày 1 đến 10: 550 triệu đồng
Ngày 3 đến 5: 186 triệu đồng
Ngày 7 đến 7: 47 triệu đồng
Ngày 1 đến 1: 42 triệu đồng
Ngày 10 đến 10: 63 triệu đồng
```

Chạy `pytest -q`: `5 passed` (mã cũ: `4 failed, 1 passed`).
