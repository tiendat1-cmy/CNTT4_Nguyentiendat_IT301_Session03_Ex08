# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay valid_chars("@B") và valid_chars("A@")

**Chạy tay `valid_chars("@B")` (mã hiện tại):**

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | "@B" | `'@' in LETTERS + DIGITS` là `False` → gọi `valid_chars("B")` → `False or True` = `True` |
| 2 | "B" | `'B' in LETTERS + DIGITS` là `True` → ngắn mạch `or`, trả về `True` ngay |

**Chạy tay `valid_chars("A@")` (mã hiện tại):**

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | "A@" | `'A' in LETTERS + DIGITS` là `True` → ngắn mạch `or`, trả về `True` ngay (không kiểm tra `'@'`) |

Hàm hiện tại đang kiểm tra: dùng toán tử `or` (nghĩa là chỉ cần **ít nhất một** ký tự hợp lệ là trả về `True`); hơn nữa vì trường hợp cơ sở `code == ""` trả về `True`, nên ngay cả chuỗi toàn ký tự lạ (như `"@@@"`) cũng đi tới `""` và trả về `True` — tức hàm hiện tại **luôn trả về `True` với mọi chuỗi**.

Phần ghép đúng: đổi `or` thành `and` để kiểm tra **mọi** ký tự đều hợp lệ:
```python
return code[0] in LETTERS + DIGITS and valid_chars(code[1:])
```

## 2. Cơ sở của valid_chars

- Với phần ghép đã sửa (`and`), trường hợp cơ sở `if code == "": return True` là **đúng**, vì `True` là phần tử đơn vị của phép `and` (`x and True == x`), và chuỗi rỗng không chứa ký tự nào vi phạm quy định.
- Nếu đổi cơ sở thành `return False`, thì ở bước cuối cùng của đệ quy khi cắt tới `""` luôn trả về `False`. Do `x and False == False`, kết quả truyền ngược lên chuỗi `and` sẽ làm **mọi mã (kể cả mã hợp lệ) đều trả về `False`**.

## 3. Chạy tay count_digit_chars("MOMO100")

| Lời gọi | Chuỗi | Ký tự đầu (`code[0]`) | Kiểm tra `code[0] in "123456789"` | Giá trị trả về khi quay lên |
|---|---|---|---|---|
| 1 | `"MOMO100"` | `'M'` | `False` | `1` |
| 2 | `"OMO100"` | `'O'` | `False` | `1` |
| 3 | `"MO100"` | `'M'` | `False` | `1` |
| 4 | `"O100"` | `'O'` | `False` | `1` |
| 5 | `"100"` | `'1'` | `True` (`1 + ...`) | `1 + 0 = 1` |
| 6 | `"00"` | `'0'` | `False` | `0` |
| 7 | `"0"` | `'0'` | `False` | `0` |
| 8 | `""` | *(rỗng)* | *(cơ sở)* | `0` |

- **Vì sao ra 1**: Vì điều kiện đang viết `code[0] in "123456789"`, bỏ sót chữ số `'0'`, nên hai chữ số `'0'` trong `"MOMO100"` không được đếm (chỉ đếm duy nhất `'1'`).
- **Cách sửa**: Thay `"123456789"` bằng hằng số `DIGITS` (`"0123456789"`) đã khai báo ở đầu tệp: `if code[0] in DIGITS:`.

## 4. Điều kiện độ dài; độ dài biên

- **Chỗ viết sai trong `is_valid_code`**: Viết `len(code) > 6 and len(code) <= 10`, thiếu dấu bằng ở cận dưới `6` nên loại nhầm các mã dài đúng 6 ký tự (như `"MOMO10"`, `"AB1234"`).
- **Cách sửa**: Đổi `len(code) > 6` thành `len(code) >= 6` (hoặc `6 <= len(code) <= 10`).
- **Các độ dài biên cần thử**:
  - Dài **5** ký tự (ngay dưới biên dưới → không hợp lệ, vd `"AB123"`).
  - Dài **6** ký tự (đúng biên dưới → hợp lệ, vd `"AB1234"`).
  - Dài **10** ký tự (đúng biên trên → hợp lệ, vd `"ABCDEFGH12"`).
  - Dài **11** ký tự (ngay trên biên trên → không hợp lệ, vd `"ABCDEFGHI12"`).

## 5. is_valid_code("") và thứ tự điều kiện

- **Vì sao `is_valid_code("")` không báo `IndexError`**: Python dùng cơ chế **đánh giá ngắn mạch (short-circuit)** cho toán tử `and` từ trái sang phải. Với `code = ""`, điều kiện đầu tiên `len(code) >= 6` (hoặc `> 6`) là `False`, nên Python dừng ngay lập tức và trả về `False` mà không thực thi biểu thức `code[0] in LETTERS`.
- **Nếu đổi thứ tự điều kiện** (đưa `code[0] in LETTERS` lên trước điều kiện kiểm tra độ dài): khi gọi `is_valid_code("")`, Python sẽ truy cập `""[0]` trước và văng lỗi `IndexError: string index out of range`.

## 6. Bảng thử

| Mã | Mã hiện tại | Mong đợi | Quy định liên quan |
|---|---|---|---|
| `"MOMO2024"` | hợp lệ | hợp lệ | Đủ cả 4 quy định (dài 8, đầu `'M'`, ký tự hợp lệ, 4 chữ số) |
| `"MOMO@24"` | hợp lệ | không hợp lệ | Quy định 3 (chứa `'@'`, lỗi `or` trong `valid_chars`) |
| `"MOMO10"` | không hợp lệ | hợp lệ | Quy định 1 (dài đúng 6, lỗi `> 6`) và Quy định 4 (chữ số `'0'`, lỗi thiếu `'0'`) |
| `"AB1234"` | không hợp lệ | hợp lệ | Quy định 1 (dài đúng 6, lỗi `> 6`) |
| `"MOMO100"` | không hợp lệ | hợp lệ | Quy định 4 (có 3 chữ số gồm hai số `'0'`, lỗi thiếu `'0'` trong `count_digit_chars`) |
| `"1MOMO23"` | không hợp lệ | không hợp lệ | Quy định 2 (bắt đầu bằng chữ số `'1'`, không phải chữ in hoa A-Z) |
| `"MOMOVN"` | không hợp lệ | không hợp lệ | Quy định 4 (có 0 chữ số, cần ít nhất 2 chữ số) |
| `""` | không hợp lệ | không hợp lệ | Quy định 1 (độ dài 0 < 6; ngắn mạch tránh `IndexError`) |
| `"AB123"` (biên 5) | không hợp lệ | không hợp lệ | Quy định 1 (biên dưới - 1: dài 5 < 6) |
| `"AB1234"` (biên 6) | không hợp lệ | hợp lệ | Quy định 1 (đúng biên dưới: dài 6, lỗi `> 6`) |
| `"ABCDEFGH12"` (biên 10) | hợp lệ | hợp lệ | Quy định 1 (đúng biên trên: dài 10) |
| `"ABCDEFGHI12"` (biên 11) | không hợp lệ | không hợp lệ | Quy định 1 (biên trên + 1: dài 11 > 10) |
