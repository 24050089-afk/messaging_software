# IDEA → SPEC GENERATOR
## Cách dùng: Copy toàn bộ file này → paste vào Claude/ChatGPT → thêm ý tưởng vào cuối

---

## ═══ PHẦN 1: CONTEXT DỰ ÁN (KHÔNG SỬA) ═══

Tôi đang phát triển ứng dụng mobile tên **LT Web**.

### Tech Stack
| Layer | Công nghệ |
|---|---|
| Backend runtime | Node.js 18, Express.js |
| ORM + DB | Sequelize 6, MySQL 8.0 (Docker) |
| Auth | JWT (jsonwebtoken) + bcryptjs |
| Validation BE | express-validator |
| Frontend | React Native 0.81, Expo SDK 54 |
| Navigation | React Navigation 6 (Stack + Bottom Tabs) |
| HTTP | Axios + interceptors (auto-attach Bearer token) |
| Storage | AsyncStorage |
| State | Context API + hooks |
| Device | DeviceContext → useDevice() → safeTop, contentPaddingBottom |
| Responsive | dimensions.js → scale(), vs(), ms(), sp, fs, responsive() |

### Cấu trúc BE (6 lớp)
```
Request → Router → Middleware (auth/validate) → Controller → Model (Sequelize) → Response
```
- Mọi response: `{ success: true/false, data: {...}, message: "...", meta?: {total,page,limit,totalPages} }`
- Auth middleware: `protect` (JWT verify + load user) | `adminOnly` (role === 'admin')
- Validate middleware: express-validator → 422 nếu sai

### Cấu trúc FE (6 lớp)
```
Navigation → Screen → State/Context → API Layer → Components → StyleSheet
```
- API functions: `get<X>Api`, `create<X>Api`, `update<X>Api`, `delete<X>Api`
- API baseURL development: `http://<LAN_IP>:4000/api`

### Navigation hiện có
```
AuthStack: Login, Register, ForgotPassword
AppStack:  Main (HomeTabs) → HomeTabs: Chats, Friends, Profile
           Chat, NewChat
```

### Design System
```
PRIMARY    #087F8C   — nút chính, active, accent (light)
TEXT       #11181C   — tiêu đề, text quan trọng (light)
TEXT_SUB   #56656D   — label phụ, placeholder (light)
BG         #F3F6F8   — nền app (light)
SURFACE    #FFFFFF   — card, input, modal
BORDER     #CFDADF   — viền input, divider (light)
ERROR      #C9363E   — lỗi (light)

Font scale (moderate scaled): xs=11, sm=13, md=15, lg=17, xl=20, xxl=24, h2=28, h1=34
Spacing (scaled):              xs=4,  sm=8,  md=16, lg=24, xl=32, xxl=48
Border radius:                 sm=6, md=10, lg=14, xl=20, full=9999
Shadow:                        sm(elev 2), md(elev 4), lg(elev 8), xl(elev 12)
```

### Components có sẵn
| Component | Props chính |
|---|---|
| `Button` | title, onPress, loading, variant(primary\|outline), style |
| `Input` | label, value, onChangeText, placeholder, error, secureTextEntry, keyboardType, multiline |
| `Avatar` | user, size |
| `ChatListItem` | conversation, currentUserId, onPress |
| `MessageBubble` | message, mine, onLongPress |
| `UserListItem` | user, subtitle, actionTitle, onAction |

### Utilities có sẵn
| Utility | Import | Dùng |
|---|---|---|
| `scale(n)` | `../utils/dimensions` | padding, width, icon |
| `vs(n)` | `../utils/dimensions` | height, marginTop |
| `ms(n)` | `../utils/dimensions` | font size |
| `sp.md`, `fs.lg` | `../utils/dimensions` | preset spacing/font |
| `responsive({small,medium,large,xlarge})` | `../utils/dimensions` | value theo nhóm device |
| `useDevice()` | `../store/DeviceContext` | insets, device, layout |
| `useAuth()` | `../store/AuthContext` | user, token, login, logout |

### Data Models hiện có
**User**: id, name, email, password(bcrypt), avatar, role(user\|admin)
**Conversation**: id, type(private\|group), name, avatar, created_by
**Message**: id, conversation_id, sender_id, content, type, reply_to_id, edited, recalled
**Attachment**: id, message_id, file_url, file_type, size, thumbnail_url

### Quy tắc bắt buộc
1. Endpoint mới: khai báo rõ Public / Protected / Admin
2. Ownership check: `if (item.user_id !== req.user.id && req.user.role !== 'admin') return 403`
3. Screen không có navigator header → `paddingTop: layout.safeTop + 12`
4. FlatList/ScrollView → `contentContainerStyle: { paddingBottom: layout.contentPaddingBottom }`
5. Form → bọc `KeyboardAvoidingView behavior="padding"` + `ScrollView keyboardShouldPersistTaps="handled"`
6. Xóa/Đăng xuất → `Alert.alert('Xác nhận', 'Bạn có chắc?', [{style:'destructive', ...}])`
7. Cài package FE mới → dùng `npx expo install <package>` (không dùng npm install)
8. Route `/my` phải khai báo trước `/:id` trong router

---

## ═══ PHẦN 2: LỆNH GENERATE (KHÔNG SỬA) ═══

Dựa vào ý tưởng tôi đưa ra ở Phần 3, hãy generate đầy đủ **7 output** sau.
Output mỗi file trong 1 code block riêng với tiêu đề. Điền đầy đủ, không để trống.

---

### OUTPUT 1 — `docs/spec/requirements/features.md` (CHỈ PHẦN CẦN THÊM)

```markdown
## [Tên tính năng]

**Độ ưu tiên**: P0 | P1 | P2
**Scope**: BE only | FE only | BE + FE
**Status**: TODO

### Mô tả
[Ai làm gì → hệ thống phản hồi thế nào → kết quả]

### Acceptance Criteria
- [ ] [tiêu chí đo được, cụ thể]
- [ ] [tiêu chí 2]

### Ghi chú kỹ thuật
- [ràng buộc / edge case đặc biệt]
```

---

### OUTPUT 2 — `docs/spec/data/schema.md` (CHỈ BẢNG MỚI)

```markdown
## [tên_bảng]

**Model file**: `backend/src/models/<tên>.model.js`
**Mô tả**: [bảng này lưu gì]

| Cột | Kiểu Sequelize | Null | Default | Ghi chú |
|---|---|---|---|---|
| id | INTEGER, autoIncrement | NOT NULL | — | PK |
| [cột] | [DataTypes.X] | NULL/NOT NULL | — | [mô tả] |
| user_id | INTEGER | NOT NULL | — | FK → users.id nếu có |
| created_at | DATE | NOT NULL | — | timestamps: true |
| updated_at | DATE | NOT NULL | — | timestamps: true |

**Quan hệ**:
- `[bảng_này]` belongsTo `users` (foreignKey: 'user_id', as: 'owner') — nếu có
- `users` hasMany `[bảng_này]` (foreignKey: 'user_id') — phải thêm vào models/index.js

**Business rules**:
- [validate: giá trị không âm, v.v.]
- [ownership rule nếu có]
- [soft delete hay hard delete]
```

---

### OUTPUT 3 — `docs/spec/data/api.md` (CHỈ ENDPOINT MỚI)

```markdown
## [Tên hành động]

**Method + Path**: `[GET|POST|PUT|PATCH|DELETE] /api/[resource][/path]`
**Auth**: Public | Protected | Admin only
**Validate**: [field: rule] nếu có body

### Request Body (nếu có)
\```json
{ "field": "kiểu — bắt buộc hay không" }
\```

### Response 200
\```json
{ "success": true, "data": { ... }, "message": "..." }
\```
*(Nếu là list: thêm `"meta": { "total": 0, "page": 1, "limit": 10, "totalPages": 1 }`)*

### Response lỗi
| Status | Khi nào |
|---|---|
| 401 | Thiếu/sai token |
| 403 | Không có quyền / sai ownership |
| 404 | Không tìm thấy resource |
| 422 | Validation fail |
```

---

### OUTPUT 4 — `docs/spec/design/theme.md` (CHỈ TOKEN MỚI NẾU CÓ)

Nếu tính năng cần màu/font/spacing mới, thêm vào bảng tương ứng.
Nếu dùng design system hiện có thì ghi: `(Dùng design system hiện có, không thêm mới)`

---

### OUTPUT 5 — `docs/spec/design/screens.md` (CHỈ SCREEN MỚI)

```markdown
## [TênScreen]

**Route name** : `<RouteName>` trong `<AuthStack | AppStack | HomeTabs>`
**File**        : `src/screens/<Tên>Screen.js`
**Loại**        : List | Form | Detail | Mixed
**Header**      : Navigator mặc định | Custom (headerShown: false) | Không có
**Mockup**      : (nếu có: `assets/mockups/<tên>.png`)

### Layout (mô tả từ trên xuống, chi tiết từng khu vực)
1. [Khu vực 1 — vị trí, nội dung, style đặc biệt]
2. [Khu vực 2]
3. [...]

### Thành phần UI
- [ ] [Component cụ thể]: [vị trí + props quan trọng + hành vi]
- [ ] [Button / Input / Card]: [...]

### Tương tác
- Nhấn [X] → [navigate đến màn nào / gọi API nào / hành động gì]
- Submit form → validate → [tên API] → Alert thành công → [navigation action]
- Pull-to-refresh → [hành động] (nếu là List)

### State
- Loading: [hiện gì — spinner / skeleton]
- Error  : [hiện gì — Alert / inline error]
- Empty  : [hiện gì — text + icon gợi ý] (chỉ List)

### Dữ liệu cần
- API functions: [tên hàm api từ api/<tên>.api.js]
- Context: [useAuth() / useDevice() / Context mới nếu cần]
- Route params: [tên param và kiểu — nếu có]
```

---

### OUTPUT 6 — `docs/spec/design/components.md` (CHỈ COMPONENT MỚI NẾU CÓ)

```markdown
## [TênComponent]

**File**    : `src/components/<Tên>.js`
**Dùng ở** : [danh sách screen]

### Props
| Prop | Type | Required | Default | Mô tả |
|---|---|---|---|---|
| prop | type | ✓/— | — | mô tả |

### Variants / States
- `default`: [mô tả]
- `loading` / `disabled` / `error`: [mô tả nếu có]

### Ghi chú thiết kế
- [quy tắc đặc biệt]
```

Nếu không cần component mới: `(Dùng component hiện có trong docs/spec/design/components.md)`

---

### OUTPUT 7 — `docs/spec/assets/MANIFEST.md` (CHỈ TÀI NGUYÊN MỚI NẾU CÓ)

Liệt kê ảnh, icon, font mới cần thêm vào `mobile/assets/`.
Nếu không cần: `(Không cần asset mới)`

---

### OUTPUT 8 — TÓM TẮT IMPLEMENT (QUAN TRỌNG)

Sau 7 spec files, generate thêm 1 bảng tóm tắt:

```markdown
## Tóm tắt: File cần tạo mới & chỉnh sửa

### Tạo mới
| File | Mô tả |
|---|---|
| `backend/src/models/<tên>.model.js` | Model Sequelize |
| `backend/src/controllers/<tên>.controller.js` | Controller |
| `backend/src/routers/<tên>.router.js` | Router |
| `mobile/src/api/<tên>.api.js` | API functions |
| `mobile/src/screens/<Tên>Screen.js` | Screen |
| `mobile/src/components/<Tên>.js` | Component (nếu cần) |
| `mobile/src/store/<Tên>Context.js` | Context (nếu cần) |

### Chỉnh sửa
| File | Việc cần làm |
|---|---|
| `backend/src/models/index.js` | Thêm require + association |
| `backend/src/routers/index.js` | Thêm router.use('/...', ...) |
| `mobile/src/navigation/index.js` | Import + thêm Stack.Screen |
| `mobile/App.js` | Wrap Provider mới (nếu có) |
| `docs/INDEX.md` | Thêm endpoint + screen mới |
| `docs/features/<tên>.md` | Tạo trace file |

### Package cần cài (nếu có)
\```bash
npx expo install <package-name>
\```

### Thứ tự implement
1. Model → 2. Controller → 3. Router → 4. Test BE bằng curl
5. API file FE → 6. Screen → 7. Navigation → 8. Test trên app
```

---

## ═══ PHẦN 3: Ý TƯỞNG CỦA TÔI ═══

<!-- PASTE Ý TƯỞNG VÀO ĐÂY -->
<!-- Bạn có thể viết: -->
<!-- - Mô tả tính năng bằng lời tự nhiên -->
<!-- - Dán mockup text / wireframe ASCII -->
<!-- - Liệt kê yêu cầu dạng bullet -->
<!-- - Paste SQL schema hoặc API docs sẵn có -->
<!-- - Copy từ Figma / Notion / tài liệu bất kỳ -->

[Ý TƯỞNG CỦA BẠN]
