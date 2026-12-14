# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả khi hợp lệ | Trường hợp dữ liệu sai |
|---|---|---|---|
| Xem hàng đợi | Không có | In các yêu cầu theo thứ tự FIFO và tổng số yêu cầu đang chờ | Hàng đợi rỗng: hiển thị thông báo phù hợp |
| Gửi yêu cầu | Số điện thoại (`str`), số tiền (`str`) | Tạo mã `YCxxxxx`, thêm yêu cầu vào cuối hàng đợi và thông báo đã nhận | Số điện thoại không đúng 10 chữ số hoặc không bắt đầu bằng `0`; số tiền không phải số nguyên hoặc ngoài khoảng 1.000–50.000.000 |
| Xử lý yêu cầu | Số lượng `k` (`str`) | Lấy tối đa `k` yêu cầu ở đầu hàng đợi theo FIFO | `k` không phải số nguyên dương; hàng đợi rỗng |
| Đo ba cách cài đặt | Không có; kích thước lần lượt 20.000, 40.000, 80.000 | In thời gian lấy hết phần tử bằng `list.pop(0)`, `LinkedQueue` và `deque.popleft()` | Không áp dụng |
| Thoát | Lựa chọn menu `5` | Kết thúc chương trình | Lựa chọn ngoài phạm vi 1–5: thông báo lỗi và cho chọn lại |

## 2. Luồng chương trình

1. Khởi tạo hàng đợi thanh toán mẫu bằng `make_queue()`.
2. Hiển thị menu gồm 5 chức năng.
3. Nhận lựa chọn của người dùng.
4. Nếu chọn xem hàng đợi, duyệt các yêu cầu theo thứ tự đang chờ và in số lượng.
5. Nếu chọn gửi yêu cầu:
   - Nhận số điện thoại và số tiền.
   - Kiểm tra số điện thoại có đúng 10 chữ số và bắt đầu bằng `0`.
   - Kiểm tra số tiền là số nguyên trong khoảng 1.000 đến 50.000.000.
   - Nếu hợp lệ, tạo mã yêu cầu tiếp theo và thêm vào cuối deque.
6. Nếu chọn xử lý:
   - Kiểm tra `k` là số nguyên dương.
   - Lấy tối đa `k` yêu cầu từ đầu hàng đợi bằng `popleft()`.
   - Nếu `k` lớn hơn số yêu cầu đang chờ thì xử lý hết số yêu cầu hiện có.
7. Nếu chọn đo, tạo sẵn ba hàng đợi có cùng dữ liệu trước khi bắt đầu tính giờ; chỉ đo thời gian lấy hết phần tử.
8. Nếu chọn thoát, kết thúc chương trình. Nếu lựa chọn không hợp lệ, thông báo lỗi và quay lại menu.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---:|---:|
| `list.pop(0)` | O(n) | O(n²) |
| `LinkedQueue.dequeue` | O(1) | O(n) |
| `deque.popleft` | O(1) | O(n) |

Giải thích:

- `list.pop(0)` phải dịch chuyển các phần tử còn lại về đầu danh sách sau mỗi lần lấy. Vì vậy, lấy một phần tử ở đầu có chi phí O(n), lấy hết n phần tử có tổng chi phí O(n²).
- `LinkedQueue.dequeue` cập nhật con trỏ đầu hàng đợi nên lấy một phần tử có chi phí O(1). Lấy hết n phần tử có chi phí O(n).
- `deque.popleft` lấy phần tử ở đầu deque với chi phí O(1). Lấy hết n phần tử có chi phí O(n).

### Kết quả đo trên máy thực hiện

Phiên bản Python: ........................................  
CPU / máy đo: ..............................................

| n | `list.pop(0)` (ms) | `LinkedQueue` (ms) | `deque.popleft` (ms) |
|---:|---:|---:|---:|
| 20.000 | ........ | ........ | ........ |
| 40.000 | ........ | ........ | ........ |
| 80.000 | ........ | ........ | ........ |

Nhận xét khi tăng gấp đôi n:

- `list.pop(0)`: ........................................
- `LinkedQueue`: ........................................
- `deque.popleft`: ......................................

*Điền số đo thực tế sau khi chạy chức năng 4 trên máy của mình; không sử dụng số liệu mẫu trong README thay cho kết quả đo.*

## 4. Bộ nhớ

Đo bộ nhớ của list và deque chứa 80.000 phần tử bằng `sys.getsizeof()` trên máy thực hiện.

| Cấu trúc | Số phần tử | Bộ nhớ (byte) |
|---|---:|---:|
| list | 80.000 | ........ |
| deque | 80.000 | ........ |

Nhận xét:

- Kết quả phụ thuộc phiên bản Python và môi trường chạy.
- `sys.getsizeof()` đo kích thước đối tượng container, không cộng toàn bộ kích thước của các đối tượng phần tử được tham chiếu.
- `LinkedQueue` cần thêm đối tượng node và các liên kết `next` cho từng phần tử, vì vậy thường có chi phí bộ nhớ trên mỗi phần tử lớn hơn cấu trúc lưu trữ dạng khối như list hoặc deque.

## 5. Kết luận

`list.pop(0)` dễ sử dụng nhưng không phù hợp khi thường xuyên lấy phần tử ở đầu với số lượng lớn vì mỗi lần lấy phải dịch chuyển các phần tử còn lại.

`LinkedQueue` tự cài đặt có thao tác thêm cuối và lấy đầu O(1) nếu quản lý đúng `head` và `tail`. Tuy nhiên, việc cài đặt và bảo trì phức tạp hơn, đồng thời mỗi node cần thêm bộ nhớ cho liên kết.

`collections.deque` hỗ trợ thêm và lấy phần tử ở hai đầu hiệu quả, API đơn giản và ít phải tự quản lý con trỏ. Vì yêu cầu hệ thống MoMo xử lý nhiều yêu cầu theo FIFO, chọn `deque` làm cấu trúc hàng đợi chính là phù hợp.

**Lưu ý:** Hoàn thiện các ô kết quả đo và thông tin máy bằng kết quả thực tế trước khi nộp.
