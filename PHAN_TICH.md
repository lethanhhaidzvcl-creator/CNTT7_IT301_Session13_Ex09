# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_valid_code(code)` | `str` đã chuẩn hóa | `True` nếu có tiền tố `TX` và đúng 4 hoặc 5 chữ số ASCII; ngược lại `False` | Chuỗi rỗng, sai tiền tố, sai độ dài, chứa chữ/ký tự khác hoặc không phải chuỗi: `False` |
| `register(code, name)` | `code: str`, `name: str` | Chuỗi `Đã đăng ký TX1001: Nguyễn Văn An`; lưu tên và trạng thái ban đầu `Nghỉ` | Chuẩn hóa trước; mã sai trả `Mã không hợp lệ: ...`; mã đã có trả `Mã đã tồn tại: ...` và giữ nguyên tên cũ |
| `set_status(code, status)` | `code: str`, `status: str` | Chuỗi `TX1001: Sẵn sàng` (hoặc trạng thái hợp lệ khác); cập nhật trạng thái và bộ đếm | Trạng thái sai trả `Trạng thái không hợp lệ: ...` trước khi tra mã; mã không tồn tại/sai dạng trả `Không có tài xế ...`; không làm đổi bộ đếm |
| `lookup(code)` | `code: str` | Chuỗi `mã | tên | trạng thái` | Chuẩn hóa mã; mã sai hoặc không có trong bảng trả `Không có tài xế ...` |
| `count_available()` | Không có | Số nguyên không âm là số tài xế `Sẵn sàng` | Không duyệt bảng; luôn trả bộ đếm hiện tại trong O(1) |

`normalize` được giữ nguyên: bỏ khoảng trắng hai đầu và chuyển thành chữ hoa. Các phương thức chuẩn hóa mã trước khi kiểm tra hợp lệ hoặc tra bảng.

## 2. Chạy tay set_status của kịch bản

Hai tài xế được đăng ký ban đầu đều có trạng thái `Nghỉ`, nên bộ đếm bắt đầu bằng 0.

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---:|
| `TX1001 -> Sẵn sàng` | Sẵn sàng | Nghỉ | 1 |
| `TX1002 -> Sẵn sàng` | Sẵn sàng | Sẵn sàng | 2 |
| `TX1002 -> Đang chở khách` | Sẵn sàng | Đang chở khách | 1 |
| `TX1001 -> Sẵn sàng` lần nữa | Sẵn sàng | Đang chở khách | 1 |
| `TX9999 -> Nghỉ` (không tồn tại) | Sẵn sàng | Đang chở khách | 1 |
| `TX1001 -> Bay` (trạng thái sai) | Sẵn sàng | Đang chở khách | 1 |

## 3. Giá trị lưu trong HashTable

Mỗi khóa mã tài xế ánh xạ tới một list có cấu trúc `[name, status]`. Ví dụ sau khi đăng ký hai tài xế:

```text
HashTable
  "TX1001" -> ["Nguyễn Văn An", "Nghỉ"]
  "TX1002" -> ["Trần Thị Bình", "Nghỉ"]
```

List là đối tượng có thể thay đổi. `set_status` lấy list bằng `get` rồi cập nhật `driver[1]`, không cần gọi `put` lại. Không dùng `dict` hoặc `set` Python để lưu sổ tài xế. Bộ đếm `_available_count` được lưu riêng trong registry.

## 4. Vì sao count_available là O(1)

`count_available()` chỉ trả về thuộc tính số nguyên `_available_count`; không duyệt bucket hay từng tài xế. Nếu mỗi lần gọi đều duyệt 100.000 tài xế thì 100.000 lần gọi có thể cần tới 100.000 × 100.000 = 10.000.000.000 lượt kiểm tra trạng thái (O(qn), với q lần gọi và n tài xế). Bộ đếm được cập nhật ngay khi trạng thái thực sự chuyển vào/ra `Sẵn sàng`, nên mỗi lần đọc chỉ O(1).

## 5. Kiểm tra mã đã tồn tại

Trong `register`, sau khi chuẩn hóa và kiểm tra định dạng, dùng `self._table.get(normalized_code)`. HashTable tính bucket từ mã và tìm trong bucket tương ứng; chi phí tra cứu trung bình O(1) khi hàm băm phân bố hợp lý (trường hợp xấu nhất có thể O(n)). Phải chuẩn hóa trước khi kiểm tra vì `tx1001`, ` Tx1001 ` và `TX1001` phải trở thành cùng khóa `TX1001`; nếu không, cùng một người có thể được đăng ký nhiều lần.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Đăng ký `TX1001`, sau đó `lookup("TX1001")` | `Đã đăng ký TX1001: An`; `TX1001 | An | Nghỉ` | Khớp |
| Đăng ký `" tx1002 "` rồi tra `"Tx1002"` | `Đã đăng ký TX1002: Bình`; `TX1002 | Bình | Nghỉ` | Khớp |
| Đăng ký `TX1001` tên An, đăng ký lại `tx1001` tên Cường | Lần hai: `Mã đã tồn tại: TX1001`; tên vẫn là An | Khớp |
| Đăng ký `TX12A4`, `TX123`, `TX123456`, `AB1234` | Mỗi mã trả `Mã không hợp lệ: <mã đã chuẩn hóa>` | Khớp |
| Hai tài xế; đặt TX1001 sẵn sàng hai lần, TX1002 sẵn sàng rồi đang chở khách | Bộ đếm cuối bằng 1; đặt lại cùng trạng thái không tăng bộ đếm | Khớp |
| Đăng ký 100.000 mã, cho 50.000 tài xế sẵn sàng, gọi bộ đếm 100.000 lần | `count_available() == 50000`; tổng các kết quả bằng `5000000000`; hoàn thành dưới 3 giây | Khớp với 6/6 test |

## 7. Độ phức tạp

Gọi `n` là số tài xế đã đăng ký, `b` là số phần tử trong bucket được truy cập, `L` là độ dài mã (ở đây L rất nhỏ, tối đa 7).

| Hàm / phương thức | Thời gian trung bình | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize` | O(L) | O(L) cho chuỗi kết quả | Tạo chuỗi đã bỏ khoảng trắng và viết hoa |
| `is_valid_code` | O(L) | O(1) | Kiểm tra độ dài, tiền tố và chữ số |
| `register` | O(1) trung bình; O(n) khi resize/va chạm xấu | O(1) cho một bản ghi; resize tạm O(n) | Chuẩn hóa, kiểm tra định dạng, `get`, rồi `put`; HashTable tự mở rộng |
| `set_status` | O(1) trung bình; O(n) xấu nhất | O(1) | Tra một bucket, sửa list thông tin và cập nhật bộ đếm |
| `lookup` | O(1) trung bình; O(n) xấu nhất | O(1) | Tra cứu một khóa trong HashTable và tạo chuỗi kết quả |
| `count_available` | O(1) | O(1) | Chỉ đọc một thuộc tính số nguyên |
| `HashTable.put/get` | O(1) trung bình; O(n) xấu nhất | `put` có thể O(n) khi resize | Chaining; resize khi hệ số tải vượt 0,75 |
| `DriverRegistry` | O(n) tổng bộ nhớ lưu sổ | O(n) | Mỗi tài xế lưu một khóa và list `[name, status]`; ngoài ra chỉ có bộ đếm |

Bộ nhớ phụ của toàn bộ sổ là O(n) vì cần lưu thông tin của n tài xế. Đổi lại, tra cứu và đếm sẵn sàng trung bình O(1), đáp ứng yêu cầu điều phối đọc bộ đếm liên tục.
