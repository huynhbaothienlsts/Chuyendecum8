# Giáo viên ứng dụng AI có chủ đích

Website tài liệu đồng hành cho chuyên đề của Trường THCS và THPT Đinh Thiện Lý, ngày 19/01/2027 tại Phòng 516. Người trình bày và điều phối: Huỳnh Bảo Thiên.

## Chạy thử

Mở `index.html` bằng trình duyệt hoặc chạy một máy chủ tĩnh trong thư mục repo. Website không cần build, backend hay API key. Có thể đặt cả repo dưới một thư mục con vì các liên kết nội bộ dùng đường dẫn tương đối.

## Triển khai

Đưa toàn bộ repo lên GitHub, bật GitHub Pages từ nhánh triển khai và xác nhận URL thực tế trước khi in poster/tạo QR. Tệp `.nojekyll` đã có sẵn. Không công khai khi chưa rà soát các tài liệu được phép chia sẻ.

## Bốn URL để tạo QR sau khi xác nhận domain

Thay `<url-github-pages>` bằng URL đã được GitHub Pages xác nhận:

- `<url-github-pages>/tram/01-hoc-lieu/`
- `<url-github-pages>/tram/02-classflow/`
- `<url-github-pages>/tram/03-phan-hoi/`
- `<url-github-pages>/tram/04-cong-tac-chuyen-mon/`

Chưa tạo QR dựa trên địa chỉ dự đoán. Hiện repo không có đường dẫn `goc/...` cũ; nếu xuất hiện QR cũ, thêm trang chuyển tiếp tĩnh tại đúng địa chỉ cũ, nêu rõ liên kết sang trang mới.

## Tài liệu còn thiếu

- Slide tổng quan, poster PDF và phiếu A4: chờ bổ sung.
- Mã demo ClassFlow: chỉ thêm sau khi cô Hân xác nhận được phép chia sẻ.
- Rule/Skill/Automation: chỉ thêm tệp được phép chia sẻ và đã kiểm tra phiên bản.
- URL triển khai chính thức của Python Journey 10: chưa xác minh, nên website chỉ liên kết repo và có ví dụ thay thế.

## An toàn và quyền riêng tư

Không nhập dữ liệu học sinh, thông tin xác thực, mã lớp thật hoặc PIN. Ghi chú trải nghiệm chỉ lưu trên thiết bị hiện tại bằng `localStorage` và có nút xóa tại trang Tài nguyên.
