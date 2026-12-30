
# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms` | `rooms`: list các tuple `(str, int)` | List mới sắp xếp tăng dần theo giá, cùng giá theo mã phòng | List rỗng trả `[]`; không làm thay đổi list gốc |
| `find_pair` | `sorted_rooms`: list tuple `(str, int)` đã sắp xếp; `budget`: int | `((lo, hi), steps)` nếu tìm thấy hai phòng có tổng giá bằng ngân sách | Không tìm thấy trả `(None, steps)`; list rỗng hoặc một phòng trả `(None, 0)` |
| `pair_rooms` | `rooms`: list tuple; `budget`: int | Chuỗi thông báo chứa hai phòng và số bước tìm kiếm | Không có cặp trả chuỗi `không ghép được`; list rỗng trả 0 bước |
| `pair_many` | `rooms`: list tuple; `budgets`: list int | List chuỗi kết quả theo thứ tự ngân sách | Ngân sách rỗng trả `[]`; phòng rỗng trả kết quả không ghép được, 0 bước |

**Lưu ý:**
- Hai phòng phải khác nhau, tức `lo < hi`.
- Hai phòng có thể cùng giá nhưng phải có mã phòng riêng biệt.
- `sort_rooms()` không được thay đổi list ban đầu.
- `pair_many()` chỉ được gọi `sort_rooms()` đúng một lần.

## 2. Giải thuật find_pair và lưu đồ

### 2.1. Ý tưởng

Sử dụng thuật toán hai con trỏ trên danh sách phòng đã sắp xếp tăng dần theo giá.

- `lo`: con trỏ trái, bắt đầu từ vị trí 0.
- `hi`: con trỏ phải, bắt đầu từ vị trí cuối danh sách.
- `steps`: đếm số lần tính tổng giá hai phòng.

Mỗi vòng lặp thực hiện:

1. Kiểm tra `lo < hi`.
2. Tăng `steps` lên 1.
3. Tính tổng giá hai phòng.
4. So sánh tổng với ngân sách:
   - Nếu bằng: trả về vị trí hai phòng.
   - Nếu lớn hơn: giảm `hi` đi 1.
   - Nếu nhỏ hơn: tăng `lo` lên 1.
5. Nếu hai con trỏ gặp nhau mà chưa tìm được cặp, trả về `None`.

### 2.2. Mã giả

```text
B1: Khởi tạo lo = 0.
B2: Khởi tạo hi = len(sorted_rooms) - 1.
B3: Khởi tạo steps = 0.

B4: Trong khi lo < hi:
    B5: Tăng steps lên 1.
    B6: Tính tổng giá hai phòng tại lo và hi.

    B7: Nếu tổng == budget:
        Trả về (lo, hi), steps.

    B8: Nếu tổng > budget:
        Giảm hi đi 1.

    B9: Ngược lại:
        Tăng lo lên 1.

B10: Trả về None, steps.
```

### 2.3. Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["lo = 0<br/>hi = n - 1<br/>steps = 0"]
    B --> C{"lo < hi?"}
    C -- Không --> D["Trả về None, steps"]
    C -- Có --> E["steps += 1"]
    E --> F["total = giá[lo] + giá[hi]"]
    F --> G{"total == budget?"}
    G -- Có --> H["Trả về (lo, hi), steps"]
    G -- Không --> I{"total > budget?"}
    I -- Có --> J["hi -= 1"]
    I -- Không --> K["lo += 1"]
    J --> C
    K --> C
```

## 3. Chạy tay ngân sách 1310

Danh sách phòng ban đầu:

```python
rooms = [
    ("P101", 700),
    ("P102", 450),
    ("P203", 950),
    ("P204", 610),
    ("P305", 520),
    ("P306", 890),
    ("P407", 780)
]
```

Sau khi sắp xếp tăng dần theo giá:

| Vị trí | Mã phòng | Giá |
|---:|---|---:|
| 0 | P102 | 450 |
| 1 | P305 | 520 |
| 2 | P204 | 610 |
| 3 | P101 | 700 |
| 4 | P407 | 780 |
| 5 | P306 | 890 |
| 6 | P203 | 950 |

Ngân sách cần tìm: **1310**.

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | 1400 > 1310 | `hi -= 1` |
| 2 | 0 | 5 | 450 + 890 = 1340 | 1340 > 1310 | `hi -= 1` |
| 3 | 0 | 4 | 450 + 780 = 1230 | 1230 < 1310 | `lo += 1` |
| 4 | 1 | 4 | 520 + 780 = 1300 | 1300 < 1310 | `lo += 1` |
| 5 | 2 | 4 | 610 + 780 = 1390 | 1390 > 1310 | `hi -= 1` |
| 6 | 2 | 3 | 610 + 700 = 1310 | 1310 = 1310 | Tìm thấy |

Kết quả:

```text
Ngân sách 1310: P204 (610) + P101 (700), 6 bước
```

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

### 4.1. Khi tổng lớn hơn ngân sách

Danh sách đã được sắp xếp tăng dần theo giá:

a0 <= a1 <= ... <= a(n-1)

Nếu:

a[lo] + a[hi] > budget

Thì a[lo] là phòng rẻ nhất còn lại.

Với mọi phòng khác còn lại:

a[i] >= a[lo]

Do đó:

a[i] + a[hi] >= a[lo] + a[hi] > budget

Như vậy, phòng đắt nhất hiện tại không thể ghép với bất kỳ phòng nào còn lại.

Ta bỏ phòng đó bằng:

```python
hi -= 1
```

### 4.2. Khi tổng nhỏ hơn ngân sách

Nếu:

a[lo] + a[hi] < budget

Thì a[hi] là phòng đắt nhất còn lại.

Với mọi phòng khác còn lại:

a[j] <= a[hi]

Do đó:

a[lo] + a[j] <= a[lo] + a[hi] < budget

Như vậy, phòng rẻ nhất hiện tại không thể ghép với bất kỳ phòng nào còn lại.

Ta bỏ phòng đó bằng:

```python
lo += 1
```

**Điều kiện quan trọng:** Hai lập luận trên chỉ đúng khi danh sách đã được sắp xếp tăng dần theo giá. Nếu chưa xếp, hai đầu không nhất thiết là phòng rẻ nhất và đắt nhất.

### 4.3. Ví dụ ba phòng chưa xếp cho kết quả sai

Dữ liệu:

```python
rooms = [
    ("A", 10),
    ("B", 3),
    ("C", 7)
]

budget = 10
```

Cặp đúng:

```text
B (3) + C (7) = 10
```

Nếu chạy hai con trỏ trực tiếp trên danh sách chưa xếp:

| Bước | lo | hi | Tổng | Hành động |
|---:|---:|---:|---:|---|
| 1 | 0 | 2 | 10 + 7 = 17 | `hi -= 1` |
| 2 | 0 | 1 | 10 + 3 = 13 | `hi -= 1` |

Hai con trỏ gặp nhau và thuật toán trả về `None`.

Kết quả sai vì thực tế có cặp B và C.

Sau khi sắp xếp:

```text
B (3), C (7), A (10)
```

Thuật toán tìm được cặp B và C ngay ở bước đầu.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| 7 phòng ban đầu, ngân sách 1310 | P204 (610) + P101 (700), 6 bước | Chưa chạy thực tế |
| 7 phòng ban đầu, ngân sách 1400 | P102 (450) + P203 (950), 1 bước | Chưa chạy thực tế |
| 7 phòng ban đầu, ngân sách 1040 | Không ghép được, 6 bước | Chưa chạy thực tế |
| 7 phòng ban đầu, ngân sách 2000 | Không ghép được, 6 bước | Chưa chạy thực tế |
| Hai phòng P501 và P502 cùng giá 700, ngân sách 1400 | P501 (700) + P502 (700), 1 bước | Chưa chạy thực tế |
| Một phòng P501 giá 700, ngân sách 1400 | Không ghép được, 0 bước | Chưa chạy thực tế |
| List phòng rỗng, ngân sách 1400 | Không ghép được, 0 bước | Chưa chạy thực tế |
| Ba phòng A(10), B(3), C(7), ngân sách 10 | B(3) + C(7), 1 bước sau khi sắp xếp | Chưa chạy thực tế |

**Lệnh kiểm thử:**

```bash
python ghep_phong_doan.py
pytest -q
```

Kết quả mong đợi của bộ test:

```text
6 passed
```

## 6. Độ phức tạp

Gọi:

- `n`: số lượng phòng.
- `q`: số lượng ngân sách.

### 6.1. Độ phức tạp từng hàm

| Hàm | Thời gian | Bộ nhớ phụ | Giải thích |
|---|---|---|---|
| `sort_rooms` | O(n log n) | O(n) | Tạo list mới và sắp xếp |
| `find_pair` | O(n) | O(1) | Mỗi bước dịch một con trỏ |
| `pair_rooms` | O(n log n) | O(n) | Sắp xếp rồi tìm kiếm |
| `pair_many` | O(n log n + qn) | O(n + q) | Sắp xếp một lần, tìm kiếm q ngân sách |

### 6.2. So sánh phương pháp

| Phương pháp | Độ phức tạp | Nhận xét |
|---|---|---|
| Xếp một lần, hai con trỏ | O(n log n + qn) | Nhanh, phù hợp nhiều ngân sách |
| Xếp lại trong từng yêu cầu | O(qn log n) | Lặp lại việc sắp xếp |
| Vét cạn hai vòng lặp | O(qn²) | Kiểm tra từng cặp phòng |

Với 20.000 phòng và 100 ngân sách:

- Giải pháp hai con trỏ: sắp xếp một lần, tối đa 1.999.900 lượt tính tổng.
- Xếp lại từng yêu cầu: phải sắp xếp 100 lần.
- Vét cạn: có thể phải kiểm tra 19.999.000.000 cặp.

### 6.3. Kết luận

Sử dụng `sorted()` kết hợp thuật toán hai con trỏ giúp giảm thời gian xử lý nhiều ngân sách.

Độ phức tạp tổng thể:

O(n log n + qn)

Giải pháp đáp ứng các yêu cầu:

- Không thay đổi danh sách phòng ban đầu.
- Chỉ sắp xếp một lần trong `pair_many()`.
- Không sử dụng `dict`, `set` hoặc vòng lặp lồng nhau.
- Hai phòng luôn có vị trí khác nhau.
- Đếm chính xác số lần tính tổng.
- Phù hợp với dữ liệu lớn 20.000 phòng và 100 ngân sách.
