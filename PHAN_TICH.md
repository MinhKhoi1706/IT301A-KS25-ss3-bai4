# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | 1 chuỗi lựa chọn phụ `sub_choice` (`"1"` hoặc `"2"`) | - Chọn `1`: in từng dòng `<stt>. <mã> \| <tên> \| <doanh số> triệu` theo thứ tự bảng.<br>- Chọn `2`: in theo thứ tự doanh số giảm dần, bằng nhau giữ thứ tự bảng (`NV02` trước `NV04`), không làm đổi bảng gốc. | - Bẫy 1 (bằng doanh số): giữ nguyên thứ tự trong bảng gốc.<br>- Bẫy 3 (bảng rỗng): in ngay `Chưa có nhân viên nào.` trước khi hỏi menu phụ.<br>- Bẫy 4 (menu phụ sai): in `Lựa chọn không hợp lệ.` và quay lại menu chính. |
| 2 (2 thao tác) | - Chọn `1`: `code` (`str`), `amount_text` (`str` số nguyên dương)<br>- Chọn `2`: `code` (`str`) | - Chọn `1`: cộng thêm doanh số, in `Đã cập nhật: <mã> \| <tên> \| <doanh số mới> triệu`.<br>- Chọn `2`: xóa khỏi danh sách, in `Đã xóa <MÃ> - <tên>. Còn <k> nhân viên.` | - Bẫy 2 (mã không tồn tại): `Lỗi: Không có nhân viên <MÃ>` (bảng giữ nguyên).<br>- Bẫy 2 (doanh số `0`, `-5`, `2.5`, chữ): `Lỗi: Doanh số phải là số nguyên dương` (bảng giữ nguyên).<br>- Bẫy 4 (menu phụ sai): `Lựa chọn không hợp lệ.` |
| 3 | Không nhập thêm (đọc danh sách `staff` hiện tại) | In 2 dòng:<br>`Cao nhất: <mã> \| <tên> \| <doanh số> triệu`<br>`Thấp nhất: <mã> \| <tên> \| <doanh số> triệu` | - Bẫy 1 (bằng nhau): lấy nhân viên đứng trước trong bảng.<br>- Bẫy 3 (bảng rỗng): in `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | - Chọn `1`: `threshold_text` (`str` số nguyên dương)<br>- Chọn `2`: không nhập thêm | - Chọn `1`: `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.` (tính cả trường hợp `>=`).<br>- Chọn `2`: `Doanh số trung bình: <trung bình 1 chữ số thập phân dùng dấu phẩy> triệu.` | - Bẫy 2 (ngưỡng KPI sai như `"ba"`, `"0"`, `"-1"`): `Lỗi: Ngưỡng KPI phải là số nguyên dương`.<br>- Bẫy 3 (bảng rỗng): in ngay `Chưa có nhân viên nào.`, không chia cho 0.<br>- Bẫy 4 (menu phụ sai): `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | `choice` (`str`) ở menu chính; `sub_choice` (`str`) ở menu phụ | Menu chính nhập `1`..`4` mở chức năng tương ứng; nhập `5` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát. | - Bẫy 4 menu chính (`6`, `abc`, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại.<br>- Bẫy 4 menu phụ (`7`, `abc`, rỗng): `Lựa chọn không hợp lệ.` và quay về menu chính. |

## 2. Luồng chương trình

```text
Bắt đầu
1. Khởi tạo staff = make_staff() (bản sao của SAMPLE_STAFF)
2. Lặp vô hạn:
   2.1. In menu chính (1..5)
   2.2. Đọc lựa chọn choice (bỏ khoảng trắng hai đầu)
   2.3. Trong khi choice không thuộc {"1", "2", "3", "4", "5"}:
        - In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
        - Đọc lại choice
   2.4. Điều phối theo choice:
        - "1": Nếu staff rỗng -> in "Chưa có nhân viên nào.". Ngược lại hỏi cách xem:
               "1" -> in staff; "2" -> in ranking(staff); khác -> "Lựa chọn không hợp lệ."
        - "2": Hỏi thao tác:
               "1" -> đọc mã, doanh số cộng thêm -> gọi add_sales trong try/except ValueError
               "2" -> đọc mã -> gọi remove_staff trong try/except ValueError
               khác -> "Lựa chọn không hợp lệ."
        - "3": Gọi best_and_worst(staff); nếu None -> in "Chưa có nhân viên nào.",
               ngược lại in dòng Cao nhất và Thấp nhất.
        - "4": Nếu staff rỗng -> in "Chưa có nhân viên nào.". Ngược lại hỏi loại thống kê:
               "1" -> đọc ngưỡng KPI -> gọi count_kpi trong try/except ValueError
               "2" -> gọi average_sales -> định dạng 1 chữ số thập phân với dấu phẩy
               khác -> "Lựa chọn không hợp lệ."
        - "5": In "Đã chốt bảng doanh số. Tạm biệt!" và thoát vòng lặp.
Kết thúc
```

## 3. Xếp hạng: sort() hay sorted()

- `list.sort()`: sắp xếp **tại chỗ** (in-place), làm thay đổi trực tiếp thứ tự phần tử trong danh sách gốc `staff` và trả về `None`; bộ nhớ phụ dùng cho Timsort là $O(n)$ (trong trường hợp xấu nhất cho mảng con tạm). Nếu muốn giữ bảng gốc khi dùng `sort()`, phải tự sao chép `staff[:]` trước rồi mới `sort()`.
- `sorted(staff, key=..., reverse=True)`: tạo và trả về một **danh sách mới**, giữ nguyên hoàn toàn thứ tự của danh sách gốc `staff`; sử dụng thuật toán **Timsort ổn định** nên các nhân viên có cùng doanh số vẫn giữ nguyên thứ tự trước-sau như trong bảng gốc (ngay cả khi `reverse=True`); bộ nhớ phụ là $O(n)$ cho danh sách kết quả mới.
- **Lựa chọn**: Chọn `sorted()` vì bảng gốc dùng để chấm công nên không được phép làm biến đổi thứ tự, đồng thời `sorted()` ngắn gọn, an toàn và đảm bảo tính ổn định (equal keys giữ nguyên thứ tự gốc).

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | $O(n)$ — chỉ duyệt qua $n - 1$ phần tử còn lại một lần duy nhất, thực hiện tối đa $2(n - 1)$ phép so sánh; chạy nhanh ngay cả với hàng trăm nghìn nhân viên. | $O(1)$ — chỉ dùng thêm 2 biến tham chiếu (`best_member`, `worst_member`) và biến lặp, không tạo danh sách mới. |
| Sắp xếp rồi lấy đầu, cuối | $O(n \log n)$ — chậm hơn nhiều khi $n$ lớn; ngoài ra nếu sắp xếp không chú ý dễ làm sai điều kiện giữ người đứng trước khi bằng nhau hoặc làm đổi bảng gốc. | $O(n)$ — cần tạo bản sao / bộ nhớ phụ cho thuật toán sắp xếp (Timsort). |
