# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Mảng giá từng đêm:

```python
nightly = [800, 800, 950, 1200, 1200, 800, 750]
```

Mảng cộng dồn của mã hiện tại:

```python
[800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Mảng cộng dồn đúng:

```python
[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Hai mảng khác nhau ở các điểm:

- Mảng hiện tại thiếu phần tử `0` ở đầu.
- Mảng hiện tại chỉ có 7 phần tử, trong khi mảng đúng có 8 phần tử.
- Do thiếu số 0, chỉ số của các tổng cộng dồn bị lệch một vị trí.
- `prefix[k]` của mảng đúng là tổng giá của k đêm đầu tiên.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Mã hiện tại sử dụng:

```python
return prefix[checkout] - prefix[checkin]
```

Nhưng do mảng cộng dồn thiếu số 0 ở đầu nên chỉ số bị lệch.

Với `checkin = 2`, `checkout = 5`:

```python
prefix[5] - prefix[2]
= 5750 - 2550
= 3200
```

Thực chất phép tính đang cộng giá các đêm có chỉ số 3, 4, 5:

```python
1200 + 1200 + 800 = 3200
```

Trong khi khách nhận ngày 2, trả ngày 5 phải trả tiền cho các đêm 2, 3, 4:

```python
950 + 1200 + 1200 = 3350
```

Nguyên nhân là mảng cộng dồn bị lệch chỉ số.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

Khi nhận ngày 0, trả ngày 7:

```python
stay_total(prefix, 0, 7)
```

Mảng hiện tại chỉ có 7 phần tử, chỉ số hợp lệ từ 0 đến 6.

Do đó truy cập `prefix[7]` gây lỗi:

```python
IndexError: list index out of range
```

Trong khi khách đặt cả tuần cần tính tổng 7 đêm.

Trường hợp nhận ngày 0, trả ngày 1:

```python
prefix[1] - prefix[0]
= 1600 - 800
= 800
```

Kết quả đúng là 800 do đêm 0 và đêm 1 đều có giá 800, nên việc lấy sai vị trí vẫn tình cờ cho ra kết quả đúng.

Nếu giá đêm 1 là 950 thì mảng cộng dồn hiện tại sẽ là:

```python
[800, 1750, 2950, 4150, 4950, 5750, 6500]
```

Kết quả nhận 0, trả 1 vẫn là:

```python
1750 - 800 = 950
```

Trong trường hợp này, kết quả lại đúng vì phép trừ đang lấy phần tử thứ nhất thay vì tổng 0 phần tử. Đây là ví dụ cho thấy không thể kết luận hàm đúng chỉ dựa vào một trường hợp kiểm thử.

## 4. Lỗi số đêm

Dòng gây lỗi:

```python
nights = checkout - checkin + 1
```

Công thức đúng:

```python
nights = checkout - checkin
```

Vì ngày trả phòng không được tính là một đêm lưu trú.

Khách nhận ngày 2, trả ngày 5 sẽ ở các đêm:

- Đêm 2
- Đêm 3
- Đêm 4

Tổng cộng là 3 đêm, không phải 4 đêm.

## 5. Chạy tay sau khi sửa

Mảng cộng dồn đúng:

```python
prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Trường hợp nhận 5, trả 6:

```python
stay_total(prefix, 5, 6)
= prefix[6] - prefix[5]
= 5750 - 4950
= 800
```

Trường hợp nhận 0, trả 7:

```python
stay_total(prefix, 0, 7)
= prefix[7] - prefix[0]
= 6500 - 0
= 6500
```

Cả hai trường hợp đều cho kết quả đúng.

## 6. 10.000 lượt báo giá trên 365 đêm

Trường hợp xấu nhất, mỗi lượt báo giá phải cộng lại toàn bộ 365 đêm:

```python
365 * 10000 = 3.650.000 phép cộng
```

Nếu dùng mảng cộng dồn:

- Xây dựng mảng cộng dồn một lần: 365 phép cộng.
- Mỗi lượt báo giá: 1 phép trừ.
- 10.000 lượt báo giá: 10.000 phép trừ.

Tổng cộng:

- 365 phép cộng khi xây dựng mảng.
- 10.000 phép trừ khi báo giá.

Như vậy, dùng mảng cộng dồn tiết kiệm rất nhiều phép tính khi có nhiều lượt báo giá.

## 7. Độ phức tạp

**Hàm build_prefix:**

- Duyệt qua n phần tử của danh sách giá từng đêm.
- Mỗi phần tử thực hiện một phép cộng.
- Độ phức tạp thời gian: O(n).
- Bộ nhớ phụ: O(n) để lưu mảng cộng dồn.

**Hàm stay_total:**

- Chỉ thực hiện hai lần truy cập mảng và một phép trừ.
- Độ phức tạp thời gian: O(1).
- Bộ nhớ phụ: O(1).

Mảng cộng dồn giúp tính tổng giá của bất kỳ đoạn lưu trú nào trong thời gian hằng số sau khi xây dựng.

## 8. Bộ dữ liệu thử

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| 0, 1 | 1 đêm, 800 nghìn đồng | 1 đêm, 800 nghìn đồng |
| 6, 7 | 1 đêm, 750 nghìn đồng | 1 đêm, 750 nghìn đồng |
| 0, 7 | 7 đêm, 6500 nghìn đồng | 7 đêm, 6500 nghìn đồng |
| 6, 7 | 1 đêm, 750 nghìn đồng | 1 đêm, 750 nghìn đồng |
| 2, 4 | 2 đêm, 2150 nghìn đồng | 2 đêm, 2150 nghìn đồng |

Kết luận: Lỗi xuất phát từ việc thiếu số 0 ở đầu mảng cộng dồn và công thức tính số đêm thừa 1. Sau khi sửa, hàm báo giá tính đúng số đêm và tổng tiền cho mọi đoạn lưu trú hợp lệ.