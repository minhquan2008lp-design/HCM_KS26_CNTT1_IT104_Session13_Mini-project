# Lựa chọn kỹ thuật và lý do

Mức AI: AI-2. Mã trang và CSS được tạo với sự hỗ trợ của AI, sau đó đối chiếu với bản bàn giao thiết kế và kiểm tra lại các điểm ngắt, số cột cùng kích thước vùng chạm.

## 1. Cách dựng lưới dự án và kỹ năng theo từng dòng

Mình dùng Flexbox, `flex-wrap: wrap` và đặt kích thước cơ sở theo phần trăm để script của môn có thể ước lượng số thẻ: dự án dùng 100%, 48%, 23%; kỹ năng dùng 47%, 31%, 15% tương ứng các mốc điện thoại, tablet, desktop. Một cách khác là CSS Grid, nhưng bài yêu cầu dùng Flexbox. Lý do chọn phần trăm là thẻ co giãn theo vùng chứa mà vẫn giữ đúng số cột sau khi tính khoảng cách 24px hoặc 12px. Kiểm tra ở 390, 768, 1024 và 1280px cho dự án 1, 2, 4, 4 thẻ và kỹ năng 2, 3, 6, 6 thẻ mỗi hàng.

## 2. Cách đặt điểm ngắt và thứ tự viết

Mình viết quy tắc gốc cho điện thoại, sau đó đặt hai media query `min-width: 768px` và `min-width: 1024px`, đúng thứ tự trong bản bàn giao. Có thể đặt điểm ngắt theo tên thiết bị, nhưng tên máy không phản ánh chính xác bề rộng vùng nội dung. Lý do chọn các mốc này là bố cục chuyển từ cột dọc sang hàng ngang ở tablet, rồi tăng số cột và chia khu vực liên hệ ở desktop. Kiểm tra lần lượt tại 390px, 768px và 1280px; container có phần nội dung 358px, 704px và 1088px tương ứng.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Mình dùng `.container` rộng 100%, `max-width: 1152px`, lề tự động và padding ngang 16px; từ 768px padding thành 32px. Có thể đặt chiều rộng từng section riêng, nhưng dùng chung container giúp các tiêu đề và lưới thẳng hàng. Lý do là nền section vẫn phủ toàn màn hình trong khi nội dung được giới hạn và căn giữa. Ở 390px vùng nội dung là 358px, ở 768px là 704px, và ở 1280px là 1088px; ảnh đặt `max-width: 100%` và `height: auto` để giữ tỷ lệ, các kích thước này cũng được kiểm lại bằng trình duyệt ở 320–1400px.
