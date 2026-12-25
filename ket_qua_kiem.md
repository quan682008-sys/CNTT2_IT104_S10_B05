# Phiếu kết quả kiểm

Họ tên: Nguyen Minh Quan (điền họ tên của bạn)
Lớp: CNTT2 (điền lớp của bạn)
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ... (điền phiên bản trình duyệt bạn mở kiểm tra)

| Việc kiểm | Kết quả bạn thấy |
| ----- | ----- |
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | ... (tải lên https://validator.w3.org/nu/ để xác nhận) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | ... (tải lên https://jigsaw.w3.org/css-validator/ để xác nhận) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); chân trang 2 cột mỗi dòng (2 dòng); không có thanh cuộn ngang *(kiểm tra lại trong DevTools F12)* |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | `159px` (tính từ `(390 - 24 - 24 - 24) / 2 = 159 px`; kiểm tra lại trong DevTools F12) |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Vẫn màu trắng (`#ffffff`). Bộ chọn `.footer-col h2` có độ ưu tiên **(0, 1, 1)** (1 lớp + 1 thẻ), lớn hơn `h2` trong quy tắc `h1, h2, h3` có độ ưu tiên **(0, 0, 1)** (0 lớp + 1 thẻ), nên `.footer-col h2` luôn thắng dù đứng trước trong tệp CSS. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Đổi sang màu xanh mưa (`#1f5f8b`). Lúc này cả hai bộ chọn `h2` đều có độ ưu tiên **(0, 0, 1)** (0 lớp + 1 thẻ). Khi bằng độ ưu tiên, quy tắc viết **sau** (`h1, h2, h3` ở bên dưới) sẽ thắng và ghi đè quy tắc viết trước. |