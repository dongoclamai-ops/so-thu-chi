# SỔ THU CHI 365 V2.0
## GitHub Pages
Sao lưu JSON từ V1.0. Giải nén, tải các tệp gốc lên cùng repository, giữ nguyên URL để bảo toàn localStorage. Bật Pages main / root. Mở Safari, thêm vào màn hình chính. Nếu còn bản cũ, đóng và mở lại sau khi service worker cập nhật.
## Google Sheets riêng tư
1. Tạo bảng tính Google Sheets riêng tư, không chia sẻ công khai. Mở Tiện ích mở rộng > Apps Script.
2. Dán google-apps-script/Code.gs vào Code.gs. Tạo tệp HTML tên Index, dán toàn bộ Index.html. Lưu.
3. Chọn hàm setup, chạy và cấp quyền bảng tính. Không sửa tab STC365_SYNC.
4. Triển khai > Tùy chọn triển khai mới > Ứng dụng web. Thực thi với tư cách tôi; Ai có quyền truy cập: CHỈ MÌNH TÔI. Nếu không có tùy chọn này, không triển khai. Không chọn bất kỳ ai. Sao chép URL /exec.
5. Trên GitHub app, Cài đặt > Google Sheets, nhập URL và mở bản đồng bộ. Đăng nhập đúng tài khoản Google trên Safari. Đọc từ Sheets trước; nếu trống, nhập JSON đã sao lưu rồi gửi lên Sheets. Trên thiết bị khác mở cùng URL và đọc từ Sheets.
6. Mỗi lần sửa, gửi thủ công. Trước khi chỉnh trên thiết bị khác, đọc bản mới. Nếu xung đột, sao lưu JSON cả hai bản và đối chiếu thủ công; không tự gộp.
## Giới hạn
Bản Apps Script là trang riêng, không có service worker/PWA offline được bảo đảm. Bản GitHub vẫn hoạt động offline sau khi cache thành công. Dữ liệu đồng bộ là JSON chia đoạn trong tab riêng, chưa có mỗi giao dịch một dòng. Không mã hóa riêng, không kết nối ngân hàng/Gmail. Không đưa JSON sao lưu lên GitHub. Không chia sẻ URL cùng quyền truy cập bảng tính. Không dùng tài khoản Google của người khác.
