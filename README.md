# FruitSliceApp

Ứng dụng Android bán trái cây cắt sẵn. Khách hàng có thể tìm kiếm không dấu, lọc danh mục, đặt hàng và cập nhật hồ sơ cá nhân.

## Công nghệ sử dụng

| Công nghệ | Vai trò |
| --- | --- |
| Java, Android SDK, XML | Giao diện và nghiệp vụ trên ứng dụng Android |
| Retrofit, Gson | Gọi API danh sách sản phẩm và chuyển JSON thành đối tượng Java |
| Node.js, REST API | Backend quản lý sản phẩm, tài khoản, cửa hàng và đơn hàng |
| Firebase Authentication | Đăng ký và đăng nhập khách hàng bằng email và mật khẩu |
| Google Maps SDK, Location Services | Hiển thị bản đồ và hỗ trợ chọn địa chỉ |
| Cloudinary, Glide | Tải ảnh đại diện lên Cloudinary và hiển thị ảnh trong app |
| SharedPreferences, JSON | Lưu dữ liệu cục bộ trong app. Backend dùng `db.json` |
| Gradle | Quản lý thư viện và build APK |

## 1. Chuẩn bị

Cài Git, Node.js kèm npm và Android Studio. Trong SDK Manager, cài Android SDK Platform 34. Chọn JDK 17 cho Gradle.

```powershell
git clone https://github.com/tai3042006/FruitSliceApp.git
cd FruitSliceApp
```

Repo riêng tư nên tài khoản GitHub dùng để clone cần có quyền truy cập. Tải `google-services.json` từ dự án Firebase được backend sử dụng, cho ứng dụng Android có package `com.example.foodappproject`, rồi đặt vào `app/google-services.json`.

Nếu dùng bản đồ và tải ảnh đại diện, thêm các dòng sau vào `local.properties` ở thư mục gốc, giữ nguyên dòng `sdk.dir` do Android Studio tạo.

```properties
MAPS_API_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_UPLOAD_PRESET=
```

Có thể cấp các giá trị này trong CI qua biến môi trường có tiền tố `ORG_GRADLE_PROJECT_`. Secret phía máy chủ như `AUTH_SESSION_SECRET` được cấu hình trong môi trường chạy Node.js.

## 2. Chạy backend bằng Terminal

Trong thư mục gốc của project, mở PowerShell hoặc Terminal của VS Code/Antigravity.

```powershell
cd backend-api
npm.cmd ci
npm.cmd start
```

Giữ terminal mở khi dùng app. Kiểm tra `http://localhost:3000/api/health` và `http://localhost:3000/api/fruits` trên máy tính.

## 3. Chạy ứng dụng Android

1. Trong Android Studio, chọn **Open** và mở thư mục `FruitSliceApp` vừa clone. Chờ Gradle Sync.
2. Chọn cấu hình **app**, rồi chọn điện thoại hoặc tạo máy ảo trong **Device Manager**.
3. Chọn địa chỉ API theo thiết bị bên dưới, sau đó bấm **Run ▶**.

| Thiết bị | Cấu hình |
| --- | --- |
| Android Emulator | Mặc định app gọi `http://10.0.2.2:3000/api`. |
| Điện thoại cùng Wi-Fi với máy tính | Thêm `FRESHCUT_API_URL=http://<IPv4-máy-tính>:3000/api` vào `local.properties`, thay phần trong dấu `<>` bằng IPv4 thực tế. Build và cài lại khi IP thay đổi. |
| Điện thoại kết nối ADB | Khi để trống `FRESHCUT_API_URL`, chạy `adb reverse tcp:3000 tcp:3000` để app dùng `http://127.0.0.1:3000/api` qua kết nối ADB. |

Có thể build APK từ thư mục gốc bằng `.\gradlew.bat :app:assembleDebug`. APK nằm tại `app/build/outputs/apk/debug/app-debug.apk`.

## 4. REST API chính

| Endpoint | Chức năng |
| --- | --- |
| `GET /api/health` | Kiểm tra trạng thái backend |
| `POST /api/auth/login` | Đăng nhập bằng tài khoản lưu ở backend |
| `POST /api/auth/provider` và `POST /api/auth/firebase` | Xác định phương thức đăng nhập và xác thực phiên Firebase |
| `PUT /api/auth/password` | Đổi mật khẩu tài khoản do backend quản lý |
| `GET /api/fruits` | Lấy danh sách sản phẩm |
| `POST /api/fruits`, `PUT /api/fruits/:id`, `DELETE /api/fruits/:id` | Thêm, sửa, xóa sản phẩm |
| `GET /api/orders` và `POST /api/orders` | Đọc danh sách và tạo đơn |
| `PUT /api/orders/:id/status` và `DELETE /api/orders/:id` | Đổi trạng thái hoặc xóa đơn |
| `GET /api/store` và `PUT /api/store` | Đọc và cập nhật cấu hình cửa hàng |

## 5. Tài khoản dùng khi chạy thử

Khách hàng có thể đăng ký trên màn hình **Đăng ký tài khoản mua hàng** với Firebase Email/Password. Để thử luồng quản trị hoặc tài khoản demo cũ, dùng tài khoản đã được thiết lập trong dữ liệu backend của môi trường chạy thử.

**Admin mẫu cho backend chạy cục bộ**

- Email: `admin@fruit.vn`
- Mật khẩu mặc định: `admin123`

Thông tin trên áp dụng cho dữ liệu mẫu. Nếu mật khẩu đã được đổi trong backend đang chạy, dùng mật khẩu hiện tại.

## 6. Đổi mã QR thanh toán

1. Thay ảnh tĩnh [qr_payment.png](app/src/main/res/drawable/qr_payment.png) bằng ảnh QR mới, giữ nguyên tên file.
2. Trong [cart_activity.java](app/src/main/java/com/example/foodappproject/cart_activity.java), cập nhật tên chủ tài khoản, số tài khoản và tên ngân hàng ở phần hiển thị QR và thông báo xác nhận giao dịch. Trường số điện thoại khách hàng là cấu hình riêng.
3. Trong [server.js](backend-api/server.js), cập nhật thông tin người nhận trong hàm `renderAdminAndMbBankPortalHtml` để trang quản trị hiển thị cùng tài khoản.
4. Khởi động lại backend, build và cài lại APK. Quét thử QR bằng app ngân hàng để đối chiếu tên người nhận và số tài khoản trước khi chuyển tiền.

QR hiện là ảnh tĩnh. Trang quản trị xác nhận giao dịch thủ công.
