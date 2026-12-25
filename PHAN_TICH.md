# Phân tích và thiết kế: lịch giao đơn Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem đơn của hai kho | Lựa chọn `"1"` (str) | In `Kho A (Quận 1):`, `Kho B (Thủ Đức):` kèm các dòng `<stt>. <giờ> \| <mã>` | Một kho rỗng (Bẫy 2): vẫn in tiêu đề kho bình thường, không báo lỗi. |
| 2. Thêm đơn vào một kho | Lựa chọn `"2"` (str); kho `A`/`B` (str), mã đơn (str), giờ giao `HH:MM` (str) | `Đã thêm <MÃ> vào kho <A/B>` và thêm `(giờ, mã)` vào cuối kho | Kho sai: `Lỗi: Kho phải là A hoặc B`. Mã sai dạng (`LC101`, `LX1010`, `LC10a0`, `""`): `Lỗi: Mã đơn phải có dạng LC và 4 chữ số`. Mã trùng ở cùng kho hoặc kho kia (Bẫy 4): `Lỗi: Mã đơn đã có: <MÃ>`. Giờ sai dạng/ngoài `06:00`–`22:00`: `Lỗi: Giờ giao phải có dạng HH:MM từ 06:00 đến 22:00`. Giờ sớm hơn đơn cuối của kho (Bẫy 4): `Lỗi: Giờ giao không được sớm hơn đơn cuối của kho (<giờ>)`. |
| 3. Xem lịch giao chung | Lựa chọn `"3"` (str) | In các đơn đã trộn theo thứ tự giờ tăng dần và dòng `Tổng <n> đơn, <c> phép so sánh` | Cùng giờ (Bẫy 1): đơn kho A (`LC1003`) luôn trước đơn kho B (`LC1004`). Một kho rỗng (Bẫy 2): trả list mới đúng bằng kho kia, `0` phép so sánh. Không sửa hai kho gốc (Bẫy 3). 100.000 đơn mỗi kho (Bẫy 5): trộn tuyến tính xong trong 2 giây, không dùng `sort()`/`sorted()`. |
| 4. Xem k đơn sớm nhất | Lựa chọn `"4"` (str); số `k` (str -> int) | In `k` đơn đầu tiên của lịch giao chung | `k` ngoài `1`–`<n>`, âm, `0`, chữ hoặc rỗng: `Lỗi: Số đơn phải từ 1 đến <n>`. |
| 5. Thoát | Lựa chọn `"5"` (str) | `Đang có <n> đơn. Tạm biệt!` và kết thúc vòng lặp | Nhập lựa chọn ngoài `1`–`5` hoặc chữ: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu. |

## 2. Luồng chương trình

```text
Khởi tạo store_a, store_b = make_sources()
Lặp vô hạn:
    Gọi show_menu()
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Xét choice:
        "1": In "Kho A (Quận 1):", show_rows(store_a), "Kho B (Thủ Đức):", show_rows(store_b)
        "2": Đọc store_name (bỏ khoảng trắng, viết hoa)
             Nếu store_name không thuộc ("A", "B"): in "Lỗi: Kho phải là A hoặc B", tiếp tục vòng lặp
             Đọc code, time_text; xác định (target, other)
             Gọi add_order(target, other, code, time_text):
                 Thành công -> in "Đã thêm <MÃ> vào kho <store_name>"
                 Lỗi ValueError -> in "Lỗi: <thông báo>"
        "3": Gọi merged, comparisons = merge_orders(store_a, store_b)
             Gọi show_rows(merged)
             In "Tổng <len(merged)> đơn, <comparisons> phép so sánh"
        "4": Đọc k_text
             Gọi earliest(store_a, store_b, k_text):
                 Thành công -> show_rows(rows)
                 Lỗi ValueError -> in "Lỗi: <thông báo>"
        "5": In "Đang có <len(store_a) + len(store_b)> đơn. Tạm biệt!" và thoát vòng lặp
        Khác: In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."