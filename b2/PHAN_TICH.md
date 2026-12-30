# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Mã hiện tại chỉ cộng thêm phần tử mới mà không trừ phần tử cũ ra khỏi cửa sổ.

Ban đầu:

```python
total = sum(counts[:3])
total = 40 + 55 + 70 = 165
```

Bảng chạy tay:

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---:|---:|---:|
| 3 | 120 | 285 | 245 |
| 4 | 90 | 375 | 280 |
| 5 | 60 | 435 | 270 |
| 6 | 30 | 465 | 180 |
| 7 | 85 | 550 | 175 |

Tổng ban đầu là 165.

Mã hiện tại tạo ra các tổng:

```python
[165, 285, 375, 435, 465, 550]
```

Trong khi tổng đúng phải là:

```python
[165, 245, 280, 270, 180, 175]
```

## 2. Lỗi làm tổng chỉ tăng

Dòng gây lỗi:

```python
total += counts[i]
```

Dòng này chỉ cộng thêm lượt tìm kiếm của giờ mới mà không loại bỏ lượt tìm kiếm của giờ cũ.

Điều này trái với bước trượt cửa sổ của giải thuật: khi cửa sổ dịch sang phải một vị trí, phải thêm phần tử mới và trừ phần tử cũ.

Ở vòng `i = 3`:

- Phần tử mới: `counts[3] = 120`.
- Phần tử cũ cần loại bỏ: `counts[0] = 40`.

Công thức đúng:

```python
total = total + counts[i] - counts[i - k]
```

Tính cụ thể:

```python
165 + 120 - 40 = 245
```

## 3. Vì sao k = 8 vẫn đúng

Khi `k = 8`, cửa sổ có độ dài bằng toàn bộ danh sách.

Chỉ có một cửa sổ nên không cần trượt sang vị trí tiếp theo.

Tổng:

```python
40 + 55 + 70 + 120 + 90 + 60 + 30 + 85 = 550
```

Trung bình:

```python
550 / 8 = 68.75
```

Làm tròn một chữ số thập phân được `68.8`.

Kết quả vẫn đúng dù hàm có lỗi vì vòng lặp không chạy lần nào.

Điều này cho thấy cần chọn nhiều dữ liệu thử, bao gồm cả trường hợp phải trượt cửa sổ, không chỉ thử trường hợp có một cửa sổ.

## 4. k lớn hơn số giờ

Với `k = 9`, trong khi danh sách chỉ có 8 phần tử:

Mã hiện tại thực hiện:

```python
total = sum(counts[:9])
```

Do danh sách chỉ có 8 phần tử, `counts[:9]` vẫn trả về toàn bộ danh sách.

Sau đó:

```python
result = [550]
```

Hàm trả về:

```python
[550]
```

Trung bình:

```python
550 / 9 = 61.1
```

Đây là kết quả sai vì không có đủ 9 giờ liên tiếp.

Theo đặc tả, phải trả về:

```python
[]
```

Trả về danh sách rỗng hợp lý hơn báo lỗi vì `k > n` không phải phép tính không hợp lệ về kiểu dữ liệu hay phép toán. Chỉ đơn giản là không tồn tại cửa sổ nào thỏa mãn điều kiện.

## 5. k = 0

Khi `k = 0`, hàm `window_sums()` hiện tại tạo một tổng bằng 0 và trả về:

```python
[0]
```

Sau đó hàm `moving_average()` thực hiện:

```python
return [total / k for total in window_sums(counts, k)]
```

Do chia cho 0 nên phát sinh:

```python
ZeroDivisionError: division by zero
```

Nên kiểm tra `k` ngay đầu hàm `window_sums()`:

```python
if k <= 0:
    raise ValueError("k phải lớn hơn 0")
```

Việc kiểm tra sớm giúp phát hiện đầu vào không hợp lệ trước khi thực hiện phép tính và đưa ra thông báo dễ hiểu.

## 6. Chạy tay sau khi sửa (k = 3)

Công thức cập nhật:

```python
total = total + counts[i] - counts[i - k]
```

Ban đầu:

```python
total = 40 + 55 + 70 = 165
```

Bảng chạy tay:

| i | counts[i] | Phần tử bị trừ | Tổng sau vòng |
|---|---:|---:|---:|
| 3 | 120 | 40 | 245 |
| 4 | 90 | 55 | 280 |
| 5 | 60 | 70 | 270 |
| 6 | 30 | 120 | 180 |
| 7 | 85 | 90 | 175 |

Sáu tổng cửa sổ:

```python
[165, 245, 280, 270, 180, 175]
```

Sáu giá trị trung bình:

```python
[55.0, 81.7, 93.3, 90.0, 60.0, 58.3]
```

Trung bình cao nhất là `93.3`, tương ứng với cửa sổ ba giờ gồm:

- Giờ có chỉ số 2: 70 lượt.
- Giờ có chỉ số 3: 120 lượt.
- Giờ có chỉ số 4: 90 lượt.

Tổng cộng 280 lượt, trung bình:

```python
280 / 3 = 93.3
```

## 7. Số phép tính và độ phức tạp

Với 200.000 giờ và `k = 50.000`:

**Cách tính lại từ đầu:**

Số cửa sổ:

```python
200000 - 50000 + 1 = 150001
```

Mỗi cửa sổ cần khoảng 50.000 phép cộng.

Tổng số phép cộng:

```python
150001 * 50000 = 7.500.050.000
```

Khoảng 7,5 tỷ phép cộng.

Độ phức tạp thời gian: O(n × k).

**Cách dùng cửa sổ trượt:**

- Tính tổng cửa sổ đầu tiên: 49.999 phép cộng.
- Mỗi cửa sổ tiếp theo: 1 phép cộng và 1 phép trừ.
- Có 150.000 lần trượt.

Tổng số phép cộng và trừ:

```python
49999 + 150000 * 2 = 349999
```

Khoảng 350.000 phép tính.

Độ phức tạp thời gian: O(n).

Bộ nhớ phụ để lưu danh sách kết quả: O(n).

Cửa sổ trượt tiết kiệm rất nhiều phép tính khi dữ liệu lớn và có nhiều cửa sổ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `counts=[40,55,70,120,90,60,30,85], k=1` | `[40,55,70,120,90,60,30,85]` | `[40,55,70,120,90,60,30,85]` |
| `counts=[40,55,70,120,90,60,30,85], k=8` | `[550]` | `[550]` |
| `counts=[40,55,70,120,90,60,30,85], k=9` | `[]` | `[]` |
| `counts=[], k=1` | `[]` | `[]` |
| `counts=[40,55,70], k=0` | `ValueError: k phải lớn hơn 0` | `ValueError: k phải lớn hơn 0` |

Kết luận:

Lỗi chính nằm ở hàm `window_sums()`. Mã cũ chỉ cộng thêm phần tử mới mà không trừ phần tử cũ, khiến tổng cửa sổ tăng sai.

Sau khi sửa bằng công thức cửa sổ trượt, đồng thời kiểm tra hai trường hợp biên `k <= 0` và `k > len(counts)`, chương trình tính đúng các tổng và trung bình trượt.