# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2. AI hỗ trợ tạo cấu trúc HTML và CSS cho trang theo bản bàn giao; mình đã đối chiếu nội dung, class bắt buộc và các quy tắc responsive.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc semantic cho header, hero, kỹ năng, dự án, liên hệ và footer | Giữ | Đúng thứ tự vùng và dùng các thẻ có ý nghĩa; biểu mẫu có label liên kết với ô nhập. | Đối chiếu index.html với sáu vùng trong bản bàn giao; mỗi label trỏ tới id tương ứng. |
| Quy tắc flex-basis của lưới kỹ năng và dự án | Sửa | Điều chỉnh công thức phần trăm theo số gap thực tế để mỗi hàng đủ số thẻ thiết kế yêu cầu. | 390px: 2 kỹ năng và 1 dự án mỗi hàng; 768px: 3 kỹ năng và 2 dự án; 1024px trở lên: 6 kỹ năng và 4 dự án. |
| Kích thước container, ảnh và ô nhập | Giữ | Dùng giới hạn container, ảnh tự co theo chiều rộng và min-width để bảo vệ bố cục hẹp. | CSS đặt max-width 1152px, padding 16/32px, ảnh width 100% và textarea tối thiểu 160px. |

## Câu lệnh đã gửi AI

“làm” — yêu cầu dựng trang portfolio theo tệp index.html được cung cấp và bản bàn giao thiết kế trong workspace.
