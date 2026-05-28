# [Bài tập 2]: Thiết kế REST API hệ thống mượn sách

**I. Mục tiêu**

Thiết kế các endpoint RESTful cho chức năng quản lý **Sách** (Book) và **Thẻ mượn** (Loan).
- Mỗi sách gồm: `id`, `title`, `author`, `year`, `quantity`.
- Mỗi thẻ mượn gồm: `id`, `bookId`, `borrowerName`, `borrowDate`, `returnDate`.

**II. Yêu cầu**

Lập bảng thiết kế theo mẫu dưới đây (ít nhất 8 dòng):

| Chức năng | Method | URL | Query params (nếu có) | Status thành công | Status lỗi (ví dụ) |
| :--- | :---: | :--- | :--- | :---: | :--- |
| Lấy danh sách sách (có phân trang & lọc theo tác giả) | **GET** | `/books` | `?page=1&limit=10&author=...` | 200 OK | 400 (sai tham số) |
| Thêm sách mới | **POST** | `/books` | | 201 Created | 400 (thiếu dữ liệu bắt buộc) |
| Lấy thông tin chi tiết một cuốn sách | **GET** | `/books/{id}` | | 200 OK | 404 (không tìm thấy sách) |
| Cập nhật số lượng sách (chỉ 1 trường) | **PATCH** | `/books/{id}` | | 200 OK | 404 (không tìm thấy sách), 400 (sai định dạng số lượng) |
| Xóa sách | **DELETE** | `/books/{id}` | | 204 No Content | 404 (không tìm thấy sách) |
| Lấy danh sách thẻ mượn của một sách (sub-resource) | **GET** | `/books/{id}/loans` | `?status=returned` | 200 OK | 404 (không tìm thấy sách) |
| Tạo thẻ mượn mới | **POST** | `/loans` | | 201 Created | 400 (thiếu dữ liệu), 404 (không tìm thấy sách), 409 (sách đã hết) |
| Lấy thông tin một thẻ mượn | **GET** | `/loans/{id}` | | 200 OK | 404 (không tìm thấy thẻ mượn) |
| Trả sách (cập nhật ngày trả) | **PATCH** | `/loans/{id}` | | 200 OK | 404 (không tìm thấy thẻ mượn), 400 (thẻ đã trả) |
