
## Câu 1:

**Trả lời:** **Đúng**. Trong REST, URI đại diện cho một tài nguyên (resource), do đó nên sử dụng danh từ để gọi tên tài nguyên đó thay vì hành động.



| Loại | Ví dụ |
|------|-------|
| ✅ Đúng 1 | `GET /students` – Lấy danh sách sinh viên |
| ✅ Đúng 2 | `POST /students` – Thêm sinh viên mới |
| ❌ Sai 1 | `GET /getStudents` – Dùng động từ trong URL |
| ❌ Sai 2 | `POST /createStudent` – Dùng động từ trong URL |

---

## Câu 2:

| Method | Mục đích chính | Có body không? (thường) |
|--------|---------------|------------------------|
| GET    | Lấy dữ liệu   | Không                  |
| POST   | Tạo mới tài nguyên | Có                     |
| PUT    | Cập nhật toàn bộ tài nguyên | Có                     |
| PATCH  | Cập nhật một phần tài nguyên | Có                     |
| DELETE | Xóa tài nguyên | Thường không           |

---

## Câu 3:
  - **Trả lời:** Sản phẩm sẽ bị ghi đè hoàn toàn: `{ "id": 1, "name": "Bút mực", "price": null }` (trường price bị mất vì không được gửi lên).
  - **Trả lời:** Sản phẩm chỉ cập nhật trường được gửi lên: `{ "id": 1, "name": "Bút mực", "price": 5000 }` (giữ nguyên các trường khác).
- Giải thích sự khác biệt.
  - **Trả lời:** `PUT` được dùng để thay thế toàn bộ một tài nguyên (Replace), trong khi `PATCH` được dùng để cập nhật một phần của tài nguyên (Partial Update).

---

## Câu 4:

| Mã  | Ý nghĩa | Tình huống ví dụ |
|-----|---------|-----------------|
| 200 | OK      | GET thành công danh sách sinh viên. |
| 201 | Created | POST thành công tạo sinh viên mới. |
| 204 | No Content | DELETE thành công một sinh viên, nhưng không cần trả về dữ liệu. |
| 400 | Bad Request | Client gửi dữ liệu sai định dạng (VD: thiếu trường bắt buộc). |
| 404 | Not Found | GET thông tin một sinh viên với ID không tồn tại trong DB. |
| 500 | Internal Server Error | Server gặp lỗi logic code hoặc mất kết nối DB. |

