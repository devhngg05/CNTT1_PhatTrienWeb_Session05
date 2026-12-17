# Phiếu ghi kết quả kiểm

Họ tên: [Điền họ tên của bạn]
Lớp: [Điền lớp của bạn]
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Google Chrome 159.0.8154.60

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 mục đạt (`python kiem_tra.py 5`) |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Dừng ở ô Họ tên (`#ho-ten`), trình duyệt báo bắt buộc nhập (`Please fill out this field.`) |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Dừng ở ô Mật khẩu (`#mat-khau`), trình duyệt báo cần tối thiểu 8 ký tự (`Please lengthen this text to 8 characters or more (you are currently using 7 characters).`) |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///C:/dat-mua` (trình duyệt báo không tìm thấy tệp, thanh địa chỉ không chứa dữ liệu biểu mẫu nào) |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///C:/dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&so_luong=1&ngay_nhan=2026-12-05&thanh_toan=tien_mat&dich_vu=goi_qua&tinh_thanh=da_nang&ghi_chu=`. Có: mật khẩu `mat_khau=maytrang26` hiện rõ ngay trên thanh địa chỉ. Đã đổi lại `method="post"` sau khi kiểm. |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: `banner`, `navigation`, `main`, `complementary`, `contentinfo` |
| Ngăn Accessibility: tên của ô mật khẩu | `Mật khẩu` (vai trò `textbox`) |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không phải cuộn ngang ở cả hai kích thước (`scrollWidth` = 390 px ở 390 px; `scrollWidth` = 1280 px ở 1280 px), chữ đọc rõ ràng |

Một điều tôi phải sửa sau khi kiểm (nếu có): Đã kiểm tra và xác nhận `pattern="0[0-9]{9}"` nhận đúng 10 chữ số bắt đầu bằng 0 và giữ lại `method="post"` sau lần gửi thử 4.
