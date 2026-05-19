# Thiết kế RESTful API cho Quản lý Sách và Thẻ Mượn

| Chức năng | Method | URL | Query params (nếu có) | Status thành công | Status lỗi (ví dụ) |
|-----------|--------|-----|------------------------|-------------------|--------------------|
| Lấy danh sách sách (có phân trang & lọc theo tác giả) | GET | `/books` | `?page=1&limit=10&author=...` | 200 OK | 400 Bad Request (sai tham số) |
| Lấy chi tiết một cuốn sách | GET | `/books/{id}` | | 200 OK | 404 Not Found (không tìm thấy sách) |
| Thêm sách mới | POST | `/books` | | 201 Created | 400 Bad Request (thiếu tên sách) |
| Cập nhật số lượng sách (chỉ 1 trường) | PATCH | `/books/{id}` | | 200 OK | 404 Not Found (không tìm thấy sách) |
| Xóa sách | DELETE | `/books/{id}` | | 204 No Content | 404 Not Found (không tìm thấy sách để xóa) |
| Lấy danh sách thẻ mượn của một sách (sub-resource) | GET | `/books/{id}/borrow-cards` | `?status=active` | 200 OK | 404 Not Found (sách không tồn tại) |
| Tạo thẻ mượn mới | POST | `/borrow-cards` | | 201 Created | 400 Bad Request (người mượn không hợp lệ) |
| Trả sách (cập nhật ngày trả) | PATCH | `/borrow-cards/{cardId}/return` | | 200 OK | 400 Bad Request (thẻ đã được trả trước đó) |
