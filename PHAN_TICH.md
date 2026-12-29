# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700`:

| `j` | `amounts[j]` | `seen` lúc tra (sau `seen.append`) | `need` (`700 - amounts[j]`) | Có trong `seen`? |
|---|---|---|---|---|
| `0` | `900` | `[900]` | `-200` | Không |
| `1` | `350` | `[900, 350]` | `350` | **Có** (tại `seen.index(350) == 1`) $\rightarrow$ trả **`((1, 1), 2)`** |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** `seen.append(amounts[j])` đặt ở dòng 8 (**trước** bước tính `need` và tra `if need in seen:`).
- **Trái với giải thuật:** Trái với thứ tự **Bước B3–B5** (*tra trước, ghi sau*: chỉ đưa `amounts[j]` vào `seen` ở **Bước B5**, sau khi đã kiểm tra `need` trong **Bước B4**). Khi ghi trước rồi mới tra, phần tử đang xét tự nhìn thấy chính mình khi `2 * amounts[j] == transfer`.
- **Vì sao khoản `1500` và `1600` không lộ ra lỗi này:** Trong sổ không có phần tử nào bằng đúng một nửa của `1500` (`750`) hay của `1600` (`800`), nên không phần tử nào tự khớp với chính nó dù đã bị thêm vào `seen` trước khi tra.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Khi dùng `seen` là một `list` và đặt `seen.append(amounts[j])` trước `need in seen`, mỗi lần kiểm tra `in` trên `list` Python phải duyệt tuần tự từng phần tử trong `seen` từ đầu đến cuối.
- Với sổ **60.000 đơn** không có cặp khớp, ở bước `j` (`0..59.999`) danh sách `seen` có `j + 1` phần tử nên tổng số phép so sánh khi chạy `need in seen` là:
  $$1 + 2 + 3 + \dots + 60.000 = \frac{60.000 \times 60.001}{2} = \mathbf{1.800.030.000}\text{ phép so}$$
  *(gần 1,8 tỷ phép so; ngay cả khi ghi sau vẫn là $\frac{n(n-1)}{2}$).*
- Vì vậy dù chỉ có một vòng `for`, bên trong vòng lặp lại gọi thao tác `in` (và `index`) tốn $O(n)$ trên `list`, khiến tổng thời gian vẫn là **$O(n^2)$**.

## 4. Ghi gì vào từ điển

- Phải ghi **`seen[amounts[j]] = j`** (ánh xạ **số tiền $\rightarrow$ chỉ số vị trí** trong sổ `amounts`) thay vì chỉ lưu mỗi số tiền (như `set`), vì đầu ra yêu cầu trả về **cặp chỉ số `(i, j)`** để kế toán biết đúng vị trí đơn hàng trong sổ gốc cần đánh dấu đã thu. Nếu chỉ lưu số tiền thì khi tra ra `need`, hàm không biết được chỉ số `i` để trả về.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Với `seen = {}`, `need` tra trước khi gán `seen[amounts[j]] = j`:
- `j = 0`: `amounts[0] = 900`, `need = -200` không có trong `{}` $\rightarrow$ `seen = {900: 0}`.
- `j = 1`: `amounts[1] = 350`, `need = 350` không có trong `{900: 0}` $\rightarrow$ `seen = {900: 0, 350: 1}`.
- `j = 2`: `amounts[2] = 1250`, `need = -550` không có $\rightarrow$ `seen[1250] = 2`.
- `j = 3`: `amounts[3] = 600`, `need = 100` không có $\rightarrow$ `seen[600] = 3`.
- `j = 4`: `amounts[4] = 350`, `need = 350` **có trong `seen`** (`seen[350] == 1`) $\rightarrow$ hàm dừng tại **`j = 4`** và trả về **`((1, 4), 5)`**.

## 6. Sổ có nhiều đơn cùng số tiền

- Với sổ có hai đơn cùng `350` ở vị trí `1` và `4` (`transfer = 700`): tại **`j = 4`**, **`seen[350]` đang là `1`** (vị trí của đơn `350` đầu tiên được lưu ở vòng `j = 1`), nên hàm trả về `((1, 4), 5)`.
- Nếu sổ có **ba đơn `350`** (ví dụ ở các vị trí `i1 < i2 < i3`) với `transfer = 700`: hàm luôn dừng ngay khi gặp đơn `350` **thứ hai** (`j = i2`), vì lúc đó `350` đã có sẵn trong `seen` với giá trị `i1` $\rightarrow$ hàm trả về cặp hai đơn đầu tiên **`(i1, i2)`** (không cần xét tới đơn thứ ba `i3`). *(Nếu có 2 đơn `350` ở trước mà `transfer != 700` rồi mới gặp cặp khớp sau đó với `350`, `seen[350]` giữ vị trí `350` gần nhất trước đó).*

## 7. Độ phức tạp, so với hai con trỏ

- **Độ phức tạp sau khi sửa:**
  - **Thời gian:** Trung bình **$O(n)$** (mỗi phần tử chỉ duyệt qua một lượt, mỗi lần tra và ghi vào `dict` mất trung bình $O(1)$).
  - **Bộ nhớ phụ:** **$O(n)$** để lưu tối đa $n$ cặp khóa–giá trị trong từ điển `seen`.
- **Vì sao không xếp sổ rồi dùng hai con trỏ:**
  1. Bài toán kế toán đòi hỏi giữ **đúng vị trí gốc trong sổ** chưa sắp xếp; nếu `sort` trực tiếp trên `amounts` sẽ làm mất vị trí ban đầu (muốn giữ vị trí phải tạo mảng phụ `(số tiền, vị trí)` và tốn $O(n \log n)$).
  2. Cách bảng băm chỉ duyệt đúng **một lượt $O(n)$** nhanh hơn về tiệm cận và giữ nguyên hoàn toàn thứ tự sổ gốc `amounts`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `find_two_deposits([], 1500)` | `(None, 0)` | `(None, 0)` |
| Một đơn: `find_two_deposits([900], 1800)` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng tiền: `find_two_deposits([900, 900], 1800)` | `((0, 1), 2)` | `((0, 1), 2)` |
| Chuyển = 2× 1 đơn duy nhất: `find_two_deposits(AMOUNTS, 1800)` | `(None, 6)` | `(None, 6)` |
| Không có cặp: `find_two_deposits(AMOUNTS, 100)` | `(None, 6)` | `(None, 6)` |
