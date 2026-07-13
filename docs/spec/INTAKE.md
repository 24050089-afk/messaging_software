# SPEC INTAKE — Bỏ Nguyên Liệu Vào Đây

> File này là **bản đồ nạp nguyên liệu**.  
> Bạn có thông tin gì → xem bảng dưới → bỏ vào đúng file → yêu cầu AI đọc là xong.

---

## Bảng Định Tuyến Nhanh

| Bạn có... | Bỏ vào file |
|---|---|
| Màu sắc, font chữ, spacing, border radius, shadow | [`design/theme.md`](design/theme.md) |
| Mô tả màn hình (layout, thành phần, flow) | [`design/screens.md`](design/screens.md) |
| Mô tả component UI cần có | [`design/components.md`](design/components.md) |
| Schema CSDL (bảng, cột, kiểu dữ liệu, quan hệ) | [`data/schema.md`](data/schema.md) |
| API contract (endpoint, request, response) | [`data/api.md`](data/api.md) |
| Danh sách tính năng cần build | [`requirements/features.md`](requirements/features.md) |
| Quy tắc UX (animation, gesture, loading...) | [`requirements/ux.md`](requirements/ux.md) |
| Ảnh, icon, font cần dùng | [`assets/MANIFEST.md`](assets/MANIFEST.md) |
| File ảnh/icon/font thực tế | Thư mục `mobile/assets/` |

---

## Quy Trình Làm Việc

```
1. Bạn có yêu cầu / tài nguyên
        ↓
2. Bỏ vào file đúng theo bảng trên
        ↓
3. Nói với AI: "đọc spec rồi làm [tính năng X]"
        ↓
4. AI đọc spec → tự hiểu context → implement đúng
```

---

## Định Dạng Nạp Liệu

### Bạn có thể bỏ vào dạng:
- **Văn bản mô tả tự nhiên** — "Nút chính màu xanh dương, bo góc 12px"
- **Bảng** — schema, API, color tokens
- **List** — danh sách tính năng, thành phần
- **Ảnh screenshot / mockup** — đặt vào `assets/mockups/` và ghi đường dẫn vào `design/screens.md`
- **Copy từ Figma** — paste text inspection của Figma thẳng vào `design/theme.md`
- **SQL dump / ERD** — paste vào `data/schema.md`
- **Postman collection / Swagger** — paste endpoint list vào `data/api.md`

### AI sẽ đọc theo thứ tự:
```
1. requirements/features.md   ← hiểu scope
2. data/schema.md             ← hiểu data model
3. data/api.md                ← hiểu contract BE-FE
4. design/theme.md            ← áp dụng đúng design system
5. design/screens.md          ← biết layout từng màn hình
6. design/components.md       ← biết component nào cần build
7. assets/MANIFEST.md         ← biết tài nguyên nào cần import
```

---

## Ví Dụ Nhanh

> "Tôi muốn thêm tính năng Giỏ Hàng"

Bạn cần bỏ vào:
1. `requirements/features.md` → thêm dòng: "Giỏ hàng: thêm/xóa/cập nhật SP, tổng tiền, checkout"
2. `data/schema.md` → thêm bảng mới nếu tính năng thực sự cần lưu trữ
3. `design/screens.md` → thêm màn hình mới với mô tả layout
4. (Nếu có mockup) → đặt ảnh vào `assets/mockups/<ten-screen>.png`

Sau đó nói: **"đọc spec rồi làm tính năng Giỏ Hàng"** — AI đọc đủ 4 file trên và implement.
