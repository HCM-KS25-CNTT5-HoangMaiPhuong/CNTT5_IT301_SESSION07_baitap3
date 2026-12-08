# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

Mỗi đơn trong danh sách `orders` có dạng `[ma_don: str, trang_thai: str, so_tien: int]`, trong đó `trang_thai` là `"MOI"` hoặc `"HUY"`. Danh sách khởi tạo từ `make_orders()` gồm 9 đơn mẫu.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo / hành vi trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** (`show_orders`) | Không cần nhập thêm (chọn `1`: `str`) | In từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` (ví dụ `1. PC1001 \| MOI \| 120.000đ`), cuối cùng in `Tổng: <n> đơn` | **Bẫy 3 (danh sách rỗng):** in `Chưa có đơn nào.`<br>**Bẫy 3 (1 đơn):** in đúng 1 dòng đơn và `Tổng: 1 đơn` |
| **2. Nhận đơn** (`add_order`) | Chọn `2` (`str`); `Mã đơn` (`str`, tự `strip()` và viết hoa); `Số tiền` (`str`, chuyển sang `int`) | Thêm `[<MÃ>, "MOI", <tiền>]` vào cuối danh sách; in `Đã nhận đơn <MÃ> (<tiền>).` | **Bẫy 5 (mã đơn sai dạng, không phải `PC` + 4 chữ số):** in `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>**Bẫy 5 (số tiền không phải số nguyên dương: `<= 0`, chữ, rỗng, số thực):** in `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** (`cancel_order`) | Chọn `3` (`str`); `Mã đơn` (`str`, tự `strip()` và viết hoa) | Chuyển mọi đơn trùng mã đang `"MOI"` sang `"HUY"`; in `Đã hủy <k> đơn.` | **Bẫy 5 (mã không tồn tại hoặc mọi đơn mã đó đã `"HUY"`):** in `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4.1. Bỏ đơn hủy** (`compact` + `drop_cancelled`) | Chọn `4` (`str`), rồi chọn `1` (`str`) | Xóa tại chỗ mọi đơn `"HUY"`; in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` | **Bẫy 1 (giữ thứ tự):** các đơn `"MOI"` còn lại giữ nguyên thứ tự nhận ban đầu.<br>**Bẫy 3 (rỗng / không có đơn hủy):** không lỗi, in `Đã bỏ 0 đơn hủy. Còn <n> đơn.`<br>**Bẫy 4 (200.000 đơn, 100.000 đơn hủy):** dồn 1 lượt tại chỗ, xong trong `< 2` giây. |
| **4.2. Gộp đơn trùng liền nhau** (`merge_duplicates`) | Chọn `4` (`str`), rồi chọn `2` (`str`) | Gộp tại chỗ các đơn cùng mã đứng sát nhau (giữ đơn đầu nhóm); in `Đã gộp <k> đơn trùng. Còn <n> đơn.` | **Bẫy 2 (không liền nhau, vd `A, B, A`):** không gộp, giữ nguyên `A, B, A`, in `Đã gộp 0 đơn trùng. Còn 3 đơn.`<br>**Bẫy 3 (rỗng hoặc 1 đơn):** không lỗi, trả về `0`.<br>**Bẫy 4 (danh sách lớn):** xử lý 1 lượt tại chỗ trong $O(n)$. |
| **4.3. Đảo thứ tự** (`reverse_in_place`) | Chọn `4` (`str`), rồi chọn `3` (`str`) | Đảo ngược danh sách tại chỗ bằng 2 chỉ số từ 2 đầu; in `Đã đảo thứ tự danh sách.` | **Bẫy 3 (rỗng hoặc 1 đơn):** không lỗi, danh sách giữ nguyên; vẫn in `Đã đảo thứ tự danh sách.` |
| **4.x. Menu phụ nhập sai** | Chọn `4` (`str`), rồi nhập khác `1`/`2`/`3` (vd `9`, `a`) | — | **Bẫy 5 (menu phụ sai):** in `Lựa chọn không hợp lệ.` và quay lại menu chính, không dừng chương trình. |
| **5. Thoát** | Chọn `5` (`str`) | In `Đã chốt danh sách đơn. Tạm biệt!` và kết thúc vòng lặp | — |
| **Menu chính nhập sai** | Nhập khác `1`–`5` (vd `x`, `0`, rỗng) | — | **Bẫy 5 (menu chính sai):** in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại menu, không dừng chương trình. |

---

## 2. Luồng chương trình

```text
BẮT ĐẦU main():
    orders = make_orders()      # Khởi tạo 9 đơn mẫu

    LẶP VÔ HẠN:
        Hiển thị menu chính (show_menu)
        Đọc choice = input("Chọn chức năng (1-5): ").strip()
        (Nếu gặp EOFError thì thoát vòng lặp)

        NẾU choice == "1":
            Gọi show_orders(orders)
                - Nếu orders rỗng -> in "Chưa có đơn nào."
                - Ngược lại -> duyệt từng đơn in "<i>. <mã> | <trạng thái> | <tiền>",
                               rồi in "Tổng: <n> đơn"

        HOẶC NẾU choice == "2":
            Đọc code, amount_text
            Thử gọi new_order = add_order(orders, code, amount_text):
                - Chuẩn hóa code = strip().upper(); kiểm tra "PC" + 4 chữ số ASCII
                - Ép kiểu amount_text sang int và kiểm tra > 0
                - Sai -> ném ValueError với thông báo tương ứng
                - Đúng -> append [code, "MOI", amount] vào orders, in xác nhận
            Bắt ValueError as error -> in "Lỗi: " + str(error)

        HOẶC NẾU choice == "3":
            Đọc code
            Thử gọi cancelled_count = cancel_order(orders, code):
                - Chuẩn hóa code = strip().upper()
                - Duyệt orders: mọi đơn có mã == code và trạng thái == "MOI" đổi thành "HUY", tăng đếm
                - Nếu đếm == 0 -> ném ValueError("Không có đơn <MÃ> đang chờ")
                - In "Đã hủy <cancelled_count> đơn."
            Bắt ValueError as error -> in "Lỗi: " + str(error)

        HOẶC NẾU choice == "4":
            Gọi clean_menu(orders):
                - In menu phụ: "1. Bỏ đơn hủy  2. Gộp đơn trùng liền nhau  3. Đảo thứ tự"
                - Đọc action = input("Chọn thao tác: ").strip()
                - Nếu "1": removed = drop_cancelled(orders)
                           in "Đã bỏ <removed> đơn hủy. Còn <len> đơn."
                - Nếu "2": merged = merge_duplicates(orders)
                           in "Đã gộp <merged> đơn trùng. Còn <len> đơn."
                - Nếu "3": reverse_in_place(orders)
                           in "Đã đảo thứ tự danh sách."
                - Khác:    in "Lựa chọn không hợp lệ."

        HOẶC NẾU choice == "5":
            In "Đã chốt danh sách đơn. Tạm biệt!"
            DỪNG vòng lặp

        NGƯỢC LẠI:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
KẾT THÚC
```

**Tóm tắt thuật toán tại chỗ trong `don_thuoc.py`:**
- `compact(orders)`: Dùng 2 chỉ số `read_idx` (duyệt `0..n-1`) và `write_idx` (bắt đầu từ `0`). Khi gặp đơn `"MOI"`, nếu `read_idx != write_idx` thì hoán đổi `orders[write_idx]` và `orders[read_idx]` (tăng `assign_count` thêm 2), sau đó tăng `write_idx` thêm 1. Trả về `(write_idx, assign_count)`.
- `drop_cancelled(orders)`: Gọi `kept_count, _ = compact(orders)`, tính `removed_count = len(orders) - kept_count`, cắt phần đuôi một lần bằng `del orders[kept_count:]`, trả về `removed_count`.
- `merge_duplicates(orders)`: Nếu rỗng trả về `0`. Đặt `write_idx = 1`, duyệt `read_idx` từ `1..n-1`; nếu `orders[read_idx][0] != orders[write_idx - 1][0]` thì ghi `orders[write_idx] = orders[read_idx]` (khi `read_idx != write_idx`) và tăng `write_idx`. Cuối cùng cắt đuôi bằng `del orders[write_idx:]` và trả về số đơn đã bỏ.
- `reverse_in_place(orders)`: Đặt `left_idx = 0`, `right_idx = len(orders) - 1`; trong khi `left_idx < right_idx`, hoán đổi `orders[left_idx]` và `orders[right_idx]`, rồi `left_idx += 1`, `right_idx -= 1`.

---

## 3. Chạy tay compact

Danh sách 9 đơn mẫu ban đầu (`(H)` ký hiệu đơn có trạng thái `"HUY"`, các đơn còn lại là `"MOI"`):

`[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]`

Quy ước: Mỗi lần hoán đổi `orders[write_idx], orders[read_idx] = orders[read_idx], orders[write_idx]` (chỉ thực hiện khi `orders[read_idx][1] == "MOI"` và `read_idx != write_idx`) tính là **2 lần gán** phần tử vào list.

| Chỉ số đọc (`read_idx`) | Chỉ số ghi (`write_idx` sau bước) | Thao tác tại bước | Danh sách mã sau bước | Số lần gán (tích lũy) |
|---|---|---|---|---|
| Khởi tạo | `0` | Bắt đầu | `[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `0` |
| `0` (`PC1001`, MOI) | `1` | `read_idx == write_idx`, không cần gán, tăng `write_idx` | `[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `0` |
| `1` (`PC1002`, HUY) | `1` | Đơn HUY -> bỏ qua | `[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `0` |
| `2` (`PC1003`, MOI) | `2` | Đổi chỗ vị trí `1` và `2` (+2 gán), tăng `write_idx` | `[PC1001, PC1003, PC1002(H), PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `2` |
| `3` (`PC1003`, MOI) | `3` | Đổi chỗ vị trí `2` và `3` (+2 gán), tăng `write_idx` | `[PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `4` |
| `4` (`PC1004`, HUY) | `3` | Đơn HUY -> bỏ qua | `[PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `4` |
| `5` (`PC1005`, MOI) | `4` | Đổi chỗ vị trí `3` và `5` (+2 gán), tăng `write_idx` | `[PC1001, PC1003, PC1003, PC1005, PC1004(H), PC1002(H), PC1005, PC1005, PC1006]` | `6` |
| `6` (`PC1005`, MOI) | `5` | Đổi chỗ vị trí `4` và `6` (+2 gán), tăng `write_idx` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002(H), PC1004(H), PC1005, PC1006]` | `8` |
| `7` (`PC1005`, MOI) | `6` | Đổi chỗ vị trí `5` và `7` (+2 gán), tăng `write_idx` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004(H), PC1002(H), PC1006]` | `10` |
| `8` (`PC1006`, MOI) | `7` | Đổi chỗ vị trí `6` và `8` (+2 gán), tăng `write_idx` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002(H), PC1004(H)]` | `12` |

**Kết quả sau khi kết thúc `compact`:**
- Trả về `(7, 12)`: có **7** đơn `"MOI"` ở đầu danh sách (đúng thứ tự `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006`), **2** đơn `"HUY"` (`PC1002`, `PC1004`) được đẩy về cuối, tổng cộng **12** lần gán phần tử vào list.

---

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử danh sách có $n$ đơn, trong đó có $k$ đơn `"HUY"` cần bỏ (ví dụ ngày khuyến mãi $n = 200{,}000$, $k = 100{,}000$ đơn hủy xen kẽ).

| Cách | Số phần tử bị dịch / gán | Big-O |
|---|---|---|
| **`remove` trong vòng lặp** | Mỗi lần `remove` phải dò tìm từ đầu và dịch toàn bộ các phần tử đứng sau sang trái 1 vị trí. Với $k$ đơn hủy, tổng số lượt dịch cỡ $\approx \frac{k(2n - k)}{2}$ (trường hợp $n = 200{,}000, k = 100{,}000$ xen kẽ lên đến hàng **chục tỷ** phép dịch/so sánh). | Thời gian: $O(n \cdot k)$, trường hợp $k \approx n/2$ là $O(n^2)$<br>Bộ nhớ phụ: $O(1)$ |
| **Dồn tại chỗ (`compact` + `del orders[k:]`)** | Không dịch cả phần đuôi; chỉ duyệt 1 lượt và hoán đổi trực tiếp từng đơn `"MOI"` về đúng vị trí `write_idx`. Tổng số lần gán tối đa $2(n - k) \le 2n$ (với $n = 200{,}000, k = 100{,}000$ chỉ khoảng $\le 200{,}000$ lần gán). | Thời gian: $O(n)$<br>Bộ nhớ phụ: $O(1)$ |

### Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?

1. **Không phải dịch chuyển bất kỳ phần tử nào:** List trong Python là mảng động liên tiếp trong bộ nhớ. Xóa ở đầu hoặc giữa list tốn kém vì mọi phần tử phía sau vị trí xóa đều phải dịch trái. Ngược lại, `del orders[kept_count:]` chỉ cắt bỏ **đoạn đuôi** (từ vị trí `kept_count` đến hết list), phía sau không còn phần tử nào nên số phần tử phải dịch chuyển là **0**.
2. **Chỉ chạy đúng một lần sau vòng lặp:** Cắt đuôi chỉ giảm độ dài list và giảm bộ đếm tham chiếu của $n - \text{kept\_count}$ phần tử bị bỏ, tốn tổng cộng $O(n - \text{kept\_count}) \le O(n)$ cho toàn bộ thao tác (không bị nhân thêm hệ số $n$ như khi xóa bên trong vòng lặp).
3. **Giữ nguyên tổng độ phức tạp tuyến tính $O(n)$ và xử lý tại chỗ:** Tổng thời gian của `drop_cancelled` là $O(n)$ (dồn `compact`) $+ O(n - \text{kept\_count})$ (cắt đuôi) $= O(n)$, đồng thời sửa trực tiếp trên list `orders` mà không cấp phát list mới. Nhờ đó 200.000 đơn được dọn xong trong vài chục mili-giây, đáp ứng dễ dàng giới hạn 2 giây.
