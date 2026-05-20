

| Chức năng | Method | URL | Query params (nếu có) | Status thành công | Status lỗi (ví dụ) |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Lấy danh sách sách (có phân trang & lọc theo tác giả) | **GET** | /books | ?page=1\&limit=10\&author=... | **200 OK** | 400 (sai tham số) |
| Lấy thông tin chi tiết một cuốn sách | **GET** | /books/{id} | Không | **200 OK** | 404 (không tìm thấy sách) |
| Thêm sách mới | **POST** | /books | Không | **201 Created** | 400 (thiếu trường bắt buộc) |
| Cập nhật số lượng sách (chỉ 1 trường) | **PATCH** | /books/{id} | Không | **200 OK** | 404 (không tìm thấy sách) |
| Xóa sách | **DELETE** | /books/{id} | Không | **204 No Content** | 404 (không tìm thấy sách) |
| Lấy danh sách thẻ mượn của một sách (sub-resource) | **GET** | /books/{id}/loans | Không | **200 OK** | 404 (không tìm thấy sách) |
| Tạo thẻ mượn mới | **POST** | /loans | Không | **201 Created** | 400 (sai bookId hoặc dữ liệu rỗng) |
| Trả sách (cập nhật ngày trả) | **PATCH** | /loans/{id}/return | Không | **200 OK** | 404 (không tìm thấy thẻ mượn) |

