# LT Web — Master Guide for Claude

> **Quy tắc số 1**: Đọc toàn bộ file này trước khi làm bất cứ việc gì.  
> File này là điểm vào duy nhất — mọi skill, chỉ mục, bảo mật đều được liên kết từ đây.

---

## PHẦN 1 — KHI NHẬN YÊU CẦU TÍNH NĂNG

### Giao thức tự động (thực hiện theo thứ tự)

```
BƯỚC 0 — ĐỌC SPEC (luôn làm trước tiên nếu có)
    │
    ├── docs/spec/INTAKE.md              ← bản đồ toàn bộ spec
    ├── docs/spec/requirements/features.md  ← scope & acceptance criteria
    ├── docs/spec/data/schema.md         ← data model
    ├── docs/spec/data/api.md            ← API contract
    ├── docs/spec/design/theme.md        ← màu, font, spacing
    ├── docs/spec/design/screens.md      ← layout từng màn hình
    ├── docs/spec/design/components.md   ← component specs
    └── docs/spec/assets/MANIFEST.md     ← tài nguyên cần import

BƯỚC A — Phân loại yêu cầu
    │
    ├── Tính năng mới (chưa tồn tại)?
    │       → Đọc: docs/skills/new-feature.md
    │
    ├── Sửa tính năng đã có?
    │       → Đọc: docs/INDEX.md → tìm tên → cột Trace → docs/features/<tên>.md
    │
    └── Chỉ FE (screen/UI) hay cả BE + FE?
            → Chỉ FE: docs/skills/fe-feature-flow.md
            → Cả hai: docs/skills/new-feature.md (có cả BE + FE checklist)

BƯỚC B — Đọc skill tương ứng theo lớp cần làm
    Xem bảng "Skill nào cho việc gì" ở Phần 3

BƯỚC C — Trước khi viết code BE → Chạy security checklist
    → docs/skills/security-checklist.md

BƯỚC D — Sau khi xong → Đồng bộ chỉ mục
    → docs/skills/index-sync.md
    → Cập nhật: docs/INDEX.md + docs/features/<tên>.md
```

---

## PHẦN 2 — BẢN ĐỒ TOÀN BỘ FILE DỰ ÁN

### Backend (BE)

```
backend/
├── server.js                              ← Entry point: authenticate DB, sync models, listen port
├── .env                                   ← PORT, DB_*, JWT_SECRET, JWT_EXPIRES_IN
├── Dockerfile                             ← Build image Node.js 18 alpine
├── package.json                           ← dependencies: express, sequelize, mysql2, bcryptjs, jsonwebtoken, express-validator
│
└── src/
    ├── app.js                             ← Express app: cors, morgan, json, routes, error middleware
    │
    ├── config/
    │   └── database.js                    ← Sequelize instance (mysql dialect, pool config)
    │
    ├── models/
    │   ├── index.js                       ← Load models + khai báo associations + export
    │   ├── user.model.js                  ← Table: users | hooks: bcrypt hash | toJSON strip password
    │   └── product.model.js               ← Table: products | FK: user_id
    │
    ├── controllers/
    │   ├── auth.controller.js             ← register, login, getMe, changePassword
    │   ├── user.controller.js             ← getAll, getById, updateProfile, deleteUser
    │   └── product.controller.js          ← getAll(paginate+search), getById, create, update, remove, getMyProducts
    │
    ├── routers/
    │   ├── index.js                       ← Tổng hợp: /auth, /users, /products
    │   ├── auth.router.js                 ← POST register/login, GET me, PATCH change-password
    │   ├── user.router.js                 ← GET /, GET /:id, PATCH /me, DELETE /:id
    │   └── product.router.js              ← GET /, GET /my, GET /:id, POST /, PUT /:id, DELETE /:id
    │
    └── middlewares/
        ├── auth.middleware.js             ← protect(JWT verify + load user), adminOnly(role check)
        ├── validate.middleware.js         ← validate(rules[]): chạy express-validator, trả 422
        └── error.middleware.js            ← Global error handler: log + trả JSON chuẩn
```

### Frontend (FE)

```
mobile/
├── App.js                                 ← Root: SafeAreaProvider > AuthProvider > StatusBar > AppNavigator
├── app.json                               ← Expo config: name, slug, bundleIdentifier, orientation
├── babel.config.js                        ← babel-preset-expo + module-resolver aliases
├── package.json                           ← main: node_modules/expo/AppEntry.js | scripts: expo start/android/ios
├── .env                                   ← Ghi chú URL (tham chiếu, không dùng trực tiếp)
│
└── src/
    ├── api/
    │   ├── client.js                      ← Axios: baseURL từ env.js, interceptor gắn token, chuẩn hóa lỗi
    │   ├── auth.api.js                    ← registerApi, loginApi, getMeApi, changePasswordApi
    │   └── product.api.js                 ← getProductsApi, getProductByIdApi, getMyProductsApi, createProductApi, updateProductApi, deleteProductApi
    │
    ├── screens/
    │   ├── LoginScreen.js                 ← Form đăng nhập (validate + Alert + loading)
    │   ├── RegisterScreen.js              ← Form đăng ký (4 field + confirm password)
    │   ├── HomeScreen.js                  ← FlatList sản phẩm: search, phân trang, pull-to-refresh
    │   ├── ProductDetailScreen.js         ← Chi tiết SP: image, price, owner, nút sửa/xóa (nếu là chủ)
    │   ├── ProductFormScreen.js           ← Form tạo/sửa SP (route.params.product null=tạo, object=sửa)
    │   └── ProfileScreen.js              ← Thông tin user, đổi mật khẩu toggle, nút đăng xuất
    │
    ├── components/
    │   ├── Button.js                      ← Props: title, onPress, loading, variant(primary|outline), style
    │   ├── Input.js                       ← Props: label, value, onChangeText, placeholder, error, secureTextEntry, keyboardType
    │   └── ProductCard.js                 ← Props: item(Product), onPress | Hiển thị: image, name, price, stock
    │
    ├── navigation/
    │   └── index.js                       ← AuthStack(Login,Register) | AppStack(Main+Detail+Form) | HomeTabs(Home,Profile)
    │
    ├── store/
    │   └── AuthContext.js                 ← useReducer: SET_AUTH/LOGOUT/SET_LOADING | login, register, logout, refreshUser
    │
    ├── hooks/
    │   └── useAuth.js                     ← re-export useAuth từ AuthContext
    │
    └── utils/
        ├── storage.js                     ← AsyncStorage: saveToken/getToken/removeToken, saveUser/getUser/removeUser, clearAuth
        └── env.js                         ← API_BASE_URL: auto-detect từ Constants.expoConfig.hostUri (Expo)
```

### Docker & Docs

```
docker-compose.yml                         ← services: db(MySQL 8.0) + backend(Node.js) + healthcheck + volume
MO_TA_KY_THUAT.md                         ← Mô tả kỹ thuật tổng thể dự án (nằm ở root)
CLAUDE.md                                  ← File này — master guide (nằm ở root)
docs/
├── INDEX.md                               ← Bảng 14 endpoint BE + bảng FE Screens + bảng State + skill links
├── SKILLS.md                              ← Cổng vào skill: "tình huống → đọc skill nào"
├── features/
│   ├── auth.md                            ← Trace: 4 endpoint auth + chuỗi file + bảo mật
│   ├── user.md                            ← Trace: 4 endpoint user + schema User
│   └── product.md                         ← Trace: 6 endpoint product + associations + schema Product
└── skills/
    ├── new-feature.md                     ← Quy trình 8 bước BE + FE + sync
    ├── fe-feature-flow.md                 ← Sơ đồ 6 lớp FE + checklist + ví dụ
    ├── fe-architecture.md                 ← Cấu trúc, quy ước, design system, aliases
    ├── fe-screen.md                       ← Template 3 loại screen + patterns bắt buộc
    ├── fe-navigation.md                   ← Thêm route/tab + truyền params + auth guard
    ├── fe-api.md                          ← Template api file + cách gọi + xử lý lỗi
    ├── fe-state.md                        ← useState vs Context + AsyncStorage + template Context mới
    ├── fe-components.md                   ← Component library + template + form validation + StyleSheet
    ├── expo-dev.md                        ← Expo Go + debug tools + API URL + build EAS
    ├── security-checklist.md              ← 10 điểm bảo mật + template + case studies
    └── index-sync.md                      ← Checklist 5 bước đồng bộ sau khi thêm tính năng
```

---

## PHẦN 3 — SKILL NÀO CHO VIỆC GÌ

| Tôi muốn... | Đọc file này |
|---|---|
| Thêm tính năng mới (BE + FE) | `docs/skills/new-feature.md` |
| Hiểu luồng FE tổng thể | `docs/skills/fe-feature-flow.md` |
| Hiểu kiến trúc + design system FE | `docs/skills/fe-architecture.md` |
| Tạo Screen mới | `docs/skills/fe-screen.md` |
| Thêm route/tab navigation | `docs/skills/fe-navigation.md` |
| Thêm API call | `docs/skills/fe-api.md` |
| Quản lý state / lưu local | `docs/skills/fe-state.md` |
| Tạo component / form | `docs/skills/fe-components.md` |
| Chạy Expo / debug | `docs/skills/expo-dev.md` |
| Kiểm tra bảo mật endpoint | `docs/skills/security-checklist.md` |
| Đồng bộ chỉ mục sau khi xong | `docs/skills/index-sync.md` |
| Xem trace tính năng đã có | `docs/INDEX.md` → `docs/features/<tên>.md` |

---

## PHẦN 4 — CHUỖI FILE THEO LỚP

### BE — 6 lớp xử lý request

```
HTTP Request
    [1] Router      backend/src/routers/<tên>.router.js
         │  validate(rules) → validate.middleware.js  [422 nếu sai]
         ↓
    [2] Middleware   auth.middleware.js
         │  protect → jwt.verify → User.findByPk    [401 nếu thiếu token]
         │  adminOnly → req.user.role === 'admin'   [403 nếu không phải admin]
         ↓
    [3] Controller  backend/src/controllers/<tên>.controller.js
         │  try { ... } catch (error) { next(error) }
         ↓
    [4] Model       backend/src/models/<tên>.model.js
         │  Sequelize: findAll, findByPk, create, update, destroy
         ↓
    [5] Security    → docs/skills/security-checklist.md (10 điểm)
         │  user_id từ req.user.id, ownership check, password strip
         ↓
    [6] Service     bcryptjs / jsonwebtoken / sequelize Op
         ↓
    Response: { success, data, message, meta? }
    Error → error.middleware.js → { success: false, message }
```

### FE — 6 lớp build tính năng

```
Yêu cầu tính năng
    [L1] Navigation   mobile/src/navigation/index.js
          │  Đăng ký Screen vào Stack/Tab
          ↓
    [L2] Screen       mobile/src/screens/<Tên>Screen.js
          │  useState(loading/error/data/form) + useEffect + Alert
          ↓
    [L3] State        mobile/src/store/<Tên>Context.js  (hoặc local useState)
          │  useAuth() cho user info | Context mới cho shared state
          ↓
    [L4] API Layer    mobile/src/api/<tên>.api.js → client.js → env.js → BE
          │  Hàm: get<Tên>sApi, create<Tên>Api, update<Tên>Api, delete<Tên>Api
          ↓
    [L5] Components   mobile/src/components/<Tên>.js
          │  Button(variant), Input(label+error), Card(item+onPress)
          ↓
    [L6] Style        StyleSheet.create({}) theo design system
          │  Màu: #2563EB primary | #111827 text | #F9FAFB bg | #EF4444 error
```

---

## PHẦN 5 — CHECKLIST BẮT BUỘC

### Trước khi viết code BE
```
[ ] Đọc docs/INDEX.md — tính năng đã có chưa?
[ ] Đọc docs/features/<tên>.md nếu đã có (hiểu chuỗi file)
[ ] Điền template security-checklist.md cho từng endpoint mới
[ ] Xác định: public / protected / admin-only
[ ] Xác định: cần model mới? cần association mới?
```

### Trước khi viết code FE
```
[ ] Đọc docs/skills/fe-feature-flow.md (6 lớp)
[ ] Xác định: cần bao nhiêu Screen? (List / Detail / Form)
[ ] Xác định: dùng local state hay Context?
[ ] Tạo file api/<tên>.api.js trước khi viết screen
[ ] Dùng design system: màu, spacing, font từ fe-architecture.md
[ ] Dùng component có sẵn: Button, Input, Card
```

### Sau khi xong (bắt buộc)
```
[ ] docs/INDEX.md — cập nhật bảng BE endpoints
[ ] docs/INDEX.md — cập nhật bảng FE Screens
[ ] docs/features/<tên>.md — tạo hoặc cập nhật trace file
[ ] Chạy đủ checklist: docs/skills/index-sync.md
```

---

## PHẦN 6 — CÁC FILE CẦN CẬP NHẬT KHI THÊM TÍNH NĂNG

### BE — File cần tạo mới
| Loại | Đường dẫn |
|---|---|
| Model | `backend/src/models/<tên>.model.js` |
| Đăng ký model | `backend/src/models/index.js` ← thêm require + association + export |
| Controller | `backend/src/controllers/<tên>.controller.js` |
| Router | `backend/src/routers/<tên>.router.js` |
| Đăng ký router | `backend/src/routers/index.js` ← thêm `router.use('/<tên>', ...)` |

### FE — File cần tạo mới
| Loại | Đường dẫn |
|---|---|
| API file | `mobile/src/api/<tên>.api.js` |
| Screen(s) | `mobile/src/screens/<Tên>Screen.js` |
| Component (nếu cần) | `mobile/src/components/<Tên>.js` |
| Context (nếu cần) | `mobile/src/store/<Tên>Context.js` |

### FE — File cần cập nhật
| File | Việc cần làm |
|---|---|
| `mobile/src/navigation/index.js` | Import + thêm Stack.Screen hoặc Tab.Screen |
| `mobile/App.js` | Nếu có Context mới: wrap thêm Provider |

### Docs — File luôn phải cập nhật
| File | Việc cần làm |
|---|---|
| `docs/INDEX.md` | Thêm dòng vào bảng BE + bảng FE Screens |
| `docs/features/<tên>.md` | Tạo mới (dùng template trong new-feature.md) hoặc cập nhật |

---

## PHẦN 7 — THÔNG TIN KỸ THUẬT NHANH

### Stack kỹ thuật
| Layer | Công nghệ |
|---|---|
| BE Runtime | Node.js 18 |
| BE Framework | Express.js |
| ORM | Sequelize 6 (MySQL dialect) |
| DB | MySQL 8.0 (Docker) |
| Auth | JWT (jsonwebtoken) + bcryptjs |
| Validation BE | express-validator |
| FE Framework | React Native 0.73 |
| FE Dev Tool | Expo SDK 50 (Expo Go) |
| FE Navigation | React Navigation 6 (Stack + Tab) |
| FE HTTP | Axios + interceptors |
| FE Storage | AsyncStorage |
| FE State | Context API + useReducer |
| Container | Docker Compose |

### Khởi chạy
```bash
# BE + DB
docker compose up --build

# FE (mobile/)
npm install
npm start              # Expo dev server
npm run android        # Android emulator
npm run ios            # iOS simulator

# Cài package FE mới — LUÔN dùng expo install
npx expo install <package>
```

### Biến môi trường BE (.env)
```
PORT=3000
DB_HOST=db  DB_PORT=3306  DB_NAME=lt_web  DB_USER=appuser  DB_PASSWORD=apppassword
JWT_SECRET=...  JWT_EXPIRES_IN=7d  NODE_ENV=development
```

### Response chuẩn BE
```json
{ "success": true,  "data": {...},  "message": "OK",  "meta": { "total":0,"page":1,"limit":10,"totalPages":1 } }
{ "success": false, "message": "Mô tả lỗi" }
```

### Design System FE (màu chuẩn)
```
Primary:   #2563EB   Text dark:  #111827   Background: #F9FAFB
Error:     #EF4444   Text light: #6B7280   Card bg:    #FFFFFF
Border:    #D1D5DB   Placeholder:#9CA3AF   Tab active: #2563EB
```
