# Phiếu kết quả kiểm – Ô Mưa Phùn

**Họ tên:** Nguyễn Minh Quân  
**Lớp:** CNTT2  
**Bài:** IT104 – S10_B05  
**Trình duyệt và phiên bản:** Chưa xác nhận trên thiết bị.

| Việc kiểm | Kết quả |
| --- | --- |
| `python kiem_tra.py 5` | Đạt 81/81 mục. |
| W3C HTML – `index.html` | Chưa có số lỗi và cảnh báo. Trình kiểm tạm ngừng hoạt động. |
| W3C CSS – `css/style.css` | Chưa có số lỗi. Trình kiểm tạm ngừng hoạt động. |
| Bố cục ở 390 px | Theo CSS, dự kiến 1 thẻ mỗi dòng (8 dòng) và 2 cột chân trang mỗi dòng (2 dòng). Chưa kiểm tra cuộn ngang trên thiết bị. |
| Bề rộng một cột chân trang ở 390 px | 159 px theo phép tính (390 − 2 × 24 − 24) ÷ 2. Chưa đo trực tiếp. |
| (a) Đưa `.footer-col h2` lên đầu tệp | Tiêu đề vẫn màu trắng (`#ffffff`). Bộ chọn `.footer-col h2` có 1 lớp và 1 thẻ, độ ưu tiên (0, 1, 1). Bộ chọn `h2` trong nhóm `h1, h2, h3` có 0 lớp và 1 thẻ, độ ưu tiên (0, 0, 1). Quy tắc có độ ưu tiên cao hơn thắng dù đứng trước. |
| (b) Đổi bộ chọn ở đầu tệp thành `h2` | Tiêu đề chuyển sang xanh mưa (`#1f5f8b`). Hai bộ chọn cùng có 0 lớp và 1 thẻ, độ ưu tiên (0, 0, 1). Quy tắc `h1, h2, h3` đứng sau nên màu xanh được áp dụng. |

Ngày 25/12/2026, trang kiểm tra HTML chuyển đến [thông báo của W3C](https://status.w3.org/incidents/rldclvrkyfxb) về việc tạm dừng cả hai trình kiểm HTML và CSS.
