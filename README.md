# Bước 1: Tìm 3 điểm chưa hợp lý trên giao diện giỏ hàng
## 1. Gộp ngầm phụ phí vào cước giao hàng: Mức 28000 đã cộng sẵn 10000 phụ phí vào cước gốc 18000 mà không tách dòng, đồng thời chưa áp dụng ưu đãi giảm 15000 cho đơn từ 100000 Vi phạm #1 — (không minh bạch trạng thái hệ thống và cách tính chi phí).
## 2. Thiếu giải thích cho khoản phụ thu lúc 12h20p: Không có dòng chú thích nào giải thích lý do phát sinh thêm 10k vì đặt trong khung giờ cao điểm Vi phạm #10 — (thiếu trợ giúp và giải thích thông tin cần thiết khi người dùng ra quyết định).
## 3. Dùng thuật ngữ tiếng Anh :"Transaction Record", "Proceed" Vi phạm #2 — (không khớp với ngôn ngữ quen thuộc của người dùng Việt).
# Bước 2: Bảng hóa đơn minh bạch và Việt hóa giao diện
### Tiêu đề khối hóa đơn
Transaction Record -> Chi tiết thanh toán
### Bảng hóa đơn chi tiết
| Dòng hiển thị | Điều kiện áp dụng | Giá trị |
| --- | --- | --- |
| Bún chả x2 | 55.000đ × 2 phần | 110k |
| Phí giao hàng | Cước giao hàng cơ bản | 18k |
| Phụ phí giờ cao điểm | 11:00–13:00 / 18:00–20:00 (đặt lúc 12:20) | +10k |
| Ưu đãi | giảm nếu đơn > 100k | -15k |
| Tổng | - | 123k |
### Nút bấm ở đáy màn hình
Proceed -> Đặt đơn
# Bước 3: Phân loại nhanh UI và UX
1. Đổi màu nút Đặt đơn từ xám sang cam: Thuộc UI vì can thiệp trực tiếp vào phần nhìn, màu sắc và trạng thái thị giác của thành phần giao diện.
2. Rút ngắn các bước thanh toán từ 4 bước xuống 2 bước: Thuộc UX vì tối ưu luồng thao tác, giảm ma sát và tiết kiệm thời gian hoàn tất mục tiêu cho người dùng.
