# InternGo

Ứng dụng Android hỗ trợ tìm việc thực tập và tuyển dụng dành cho ba vai trò: **Ứng viên**, **Nhà tuyển dụng** và **Quản trị viên**. Mobile dùng Flutter; backend cung cấp REST API và Socket.IO, lưu dữ liệu nghiệp vụ bằng PostgreSQL.

## Trạng thái xác minh

Kiểm tra trực tiếp ngày **28/11/2026** tại API được ghi trong [runbook Northflank](deployment/northflank.md):

**API base:** `https://p01--interngo-api--mljgq86n9fcx.code.run/api`

| Kiểm tra | Kết quả |
| --- | --- |
| `GET /api/health` | PASS, phản hồi đúng hợp đồng liveness |
| `GET /api/v1/health/ready` | PASS, phản hồi đúng hợp đồng readiness |
| `GET /api/v1/public/catalogs` | PASS, trả danh mục công khai |
| `GET /api/v1/jobs` | HTTP 500; danh sách việc làm cloud chưa đạt kiểm tra |

Hai lần chạy kiểm tra liên tiếp cho cùng kết quả trên; đây không phải cam kết uptime. Chưa xác minh đăng nhập, OTP email, file private, ứng tuyển, chat hoặc FCM bằng tài khoản thật trong lần cập nhật này. Health/readiness thành công chưa chứng minh toàn bộ nghiệp vụ hoạt động.

Tài liệu triển khai ghi Northflank là host chính, Supabase cung cấp PostgreSQL và private Storage; auto-deploy từ `main`. Cấu hình dashboard, gói tài nguyên và trạng thái auto-deploy chưa được đối chiếu trực tiếp. Manifest Render được giữ làm tham khảo legacy/rollback, không dùng URL Render cũ để thiết lập client mới.

## Chức năng và kiến trúc

| Vai trò | Phạm vi chức năng trong mã nguồn |
| --- | --- |
| Khách | Xem danh mục, tìm kiếm và xem tin tuyển dụng công khai |
| Ứng viên | Hồ sơ, kỹ năng, CV PDF, lưu việc, gợi ý việc, bộ lọc Job Alert, ứng tuyển, rút đơn, lịch phỏng vấn, chat và báo cáo tin |
| Nhà tuyển dụng | Công ty, yêu cầu xác minh công ty, quản lý tin, xử lý đơn, phỏng vấn/đánh giá, tìm ứng viên đang tìm việc, gửi lời mời và thống kê |
| Admin | Kiểm duyệt báo cáo/tin, khóa nhà tuyển dụng, chuyển quyền công ty, xác minh công ty, audit và quản lý quyền Admin theo capability |

Danh sách này mô tả mã nguồn, không thay thế nghiệm thu từng luồng trên cloud. Endpoint gợi ý dữ liệu CV hiện dò email/điện thoại/kỹ năng từ văn bản bằng regex; chưa trích xuất nội dung PDF. Job Alert hiện có API quản lý bộ lọc; không suy ra rằng mọi cảnh báo đã được tự động gửi.

```mermaid
flowchart LR
    App[Flutter Android] --> Auth[Firebase Authentication]
    App -->|HTTPS REST + Firebase ID token| API[Express API / Northflank]
    App <-->|Socket.IO| API
    API --> DB[(Supabase PostgreSQL)]
    API --> Storage[Private Storage]
    API --> Mail[Brevo email OTP]
    Worker[Scheduler / Outbox] --> DB
    Worker --> FCM[Firebase Cloud Messaging]
```

- Mobile: Riverpod, GoRouter, Dio; giao diện tiếng Việt, theme sáng/tối.
- Backend: Node.js, Express 5, TypeScript, Zod, Prisma 7 và Socket.IO.
- Firebase xác thực danh tính; backend kiểm tra role, trạng thái tài khoản, quyền sở hữu và capability từ database.
- Khi ứng tuyển, hệ thống lưu snapshot hồ sơ và bản PDF riêng. Sửa hồ sơ/CV sau đó không thay đổi snapshot đã nộp.
- File private được tải qua backend có kiểm tra quyền. Backend hỗ trợ adapter Supabase Storage và Firebase Storage; chọn bằng cấu hình server.
- Scheduler xử lý tin hết hạn/lịch chưa xác nhận. Outbox phục vụ gửi push có retry. Có thể chạy cùng API hoặc qua worker riêng theo cấu hình triển khai.

Quy tắc chi tiết: [business rules](docs/business/business-rules.md), [state machines](docs/business/state-machines.md), [phân quyền](docs/business/authorization-matrix.md). Các chính sách còn mở nằm trong [open items](docs/open-items.md).

## Cấu trúc repository

```text
HUIT_InterGo/
├── mobile/              # Flutter app, Android native PDF renderer, tests
├── backend/             # Express API, Prisma schema/migrations, worker, tests
├── config/              # Mẫu cấu hình mobile
├── scripts/             # Chạy/build Android, preflight, kiểm tra cloud
├── deployment/          # Northflank runbook, Render legacy manifest
├── database/            # Tài liệu và cấu hình database local
├── docs/                # Kiến trúc, nghiệp vụ, API, triển khai, kiểm thử
├── .knowns/             # Ngữ cảnh, tài liệu và task của Knowns
└── .github/workflows/   # CI backend và mobile
```

## Chuẩn bị môi trường

Các lệnh dưới đây chạy trong PowerShell tại thư mục gốc repo, trừ khi có `cd` riêng.

```powershell
git clone --branch main https://github.com/gibor06/HUIT_InterGo.git
cd HUIT_InterGo
```

Nếu đã có repo và không có thay đổi cần xử lý:

```powershell
git switch main
git pull --ff-only origin main
```

| Công cụ | Mốc cấu hình trong repo |
| --- | --- |
| Flutter | CI ghim `3.47.7` stable; Dart SDK phải thỏa `^3.13.2` trong `mobile/pubspec.yaml` |
| Node.js | Backend yêu cầu `>=24`; CI và Docker dùng `24.20.0` |
| Java | JDK 17 trong CI; Android Java/JVM target 17 |
| Android | Android Studio/SDK, platform-tools và điện thoại USB hoặc AVD |
| Git, PowerShell | Có trong môi trường chạy các lệnh Windows |

Đây là phiên bản khai báo trong repo; đối chiếu toolchain thực tế trước khi build:

```powershell
flutter --version
node --version
java -version
flutter doctor -v
flutter doctor --android-licenses
```

Máy chỉ chạy mobile với backend cloud không cần khởi động database, backend hoặc Firebase Emulator. Node.js vẫn cần cho script kiểm tra cấu hình release.

## Cấu hình mobile lần đầu

Clone repo không bao gồm các file cấu hình riêng và khóa ký. Chuẩn bị:

| File | Nguồn |
| --- | --- |
| `config/mobile.production.json` | Copy từ [mẫu client](config/mobile.production.example.json), điền API base và Firebase options |
| `mobile/android/app/src/production/google-services.json` | Firebase Console, Android app có package `vn.interngo.interngo_mobile` |
| `mobile/android/key.properties` | Copy từ [mẫu signing](mobile/android/key.properties.example), điền thông tin khóa được bàn giao |
| Keystore `.jks` | Khóa ký dự án, lưu ngoài Git |

Chỉ copy khi file đích chưa tồn tại:

```powershell
if (!(Test-Path config/mobile.production.json)) {
    Copy-Item config/mobile.production.example.json config/mobile.production.json
}
if (!(Test-Path mobile/android/key.properties)) {
    Copy-Item mobile/android/key.properties.example mobile/android/key.properties
}
```

Trong config client, đặt `APP_ENV` là `production`, `USE_FIREBASE_AUTH_EMULATOR` là `false` và `API_BASE_URL` là API base Northflank ở đầu README. Thay toàn bộ placeholder; lưu ý `/v1/jobs` đang lỗi trong lần xác minh trên.

Các trường phải khớp file native Firebase của cùng project/app:

| Trường client | Nguồn trong `google-services.json` |
| --- | --- |
| `FIREBASE_PROJECT_ID` | `project_info.project_id` |
| `FIREBASE_MESSAGING_SENDER_ID` | `project_info.project_number`, dạng chuỗi |
| `FIREBASE_APP_ID` | `client_info.mobilesdk_app_id` của client đúng package |
| `FIREBASE_API_KEY` | `api_key[].current_key` của client đó |
| `GOOGLE_SERVER_CLIENT_ID` | Web OAuth client, `oauth_client[].client_type: 3` |

Bật Email/Password và Google provider trong Firebase Authentication nếu dùng các luồng tương ứng. Đăng ký SHA-1/SHA-256 của chứng chỉ ký và tải lại native config khi cần. Firebase project phía mobile và backend phải khớp.

`key.properties` dùng đường dẫn keystore thật, ví dụ:

```properties
storeFile=C:/secure/interngo-upload.jks
storePassword=YOUR_KEYSTORE_PASSWORD
keyAlias=interngo
keyPassword=YOUR_KEY_PASSWORD
```

Giữ đúng khóa đã dùng để ký app hiện hành. Database URL, Firebase Admin JSON, Supabase server key, Brevo API key và OTP secret chỉ cấu hình ở server; không đưa vào client hay Git.

## Chạy và build Android

Kiểm tra cấu hình trước:

```powershell
.\scripts\build-release.ps1 -CheckOnly
flutter devices
```

Preflight kiểm tra cấu hình client/native và sự tồn tại của `key.properties`. Gradle kiểm tra keystore khi build thật. `-CheckOnly` không xác minh API cloud hoặc chứng minh APK build thành công.

Mở AVD trong Android Studio hoặc kết nối điện thoại đã bật USB debugging, chấp nhận quyền debug, rồi chạy:

```powershell
.\scripts\run-android.ps1 -DeviceId emulator-5554
# Hoặc wrapper nhận cùng tham số:
.\CHAY_DU_AN.bat -DeviceId emulator-5554
```

Thay `emulator-5554` bằng ID từ `flutter devices`. Script chạy **release**, flavor **production**, dùng `config/mobile.production.json`; không tự mở máy ảo và không có hot reload. Có thể truyền `-ConfigPath` để chọn file cấu hình khác.

Build artifact đã ký:

```powershell
.\scripts\build-release.ps1
.\scripts\build-release.ps1 -Format appbundle
```

APK được tách theo ABI trong `mobile/build/app/outputs/flutter-apk/`; AAB nằm dưới `mobile/build/app/outputs/bundle/`. Dùng đường dẫn artifact Flutter in ra sau khi build. Chọn ARM64 cho phần lớn điện thoại, x86_64 cho máy ảo tương ứng; AAB dùng cho quy trình phân phối qua store/bundletool.

Dừng app production trên thiết bị:

```powershell
.\scripts\stop-project.ps1 -DeviceId emulator-5554
# Nếu chỉ có một thiết bị và adb có trong PATH:
.\TAT_DU_AN.bat
```

Script dừng chỉ force-stop package `vn.interngo.interngo_mobile`. Nó không dừng server cloud, AVD hoặc giải phóng cổng backend/database/emulator local. Wrapper `TAT_DU_AN.bat` không chuyển tiếp tham số thiết bị.

## Tài khoản

Ứng viên và nhà tuyển dụng đăng ký trong app bằng Firebase identity thật. Role được lưu ở database và không đổi qua sửa hồ sơ. Admin đầu tiên được cấp bằng quy trình `db:bootstrap-admin`; tạo Admin tiếp theo cần capability phù hợp và được audit. Xem [runbook server](docs/deployment/server-release.md).

Cloud không tự tạo tài khoản demo khi API khởi động. Tài liệu demo/emulator cũ chỉ phục vụ môi trường local được cấu hình riêng.

## Backend và kiểm thử

Cài dependency và kiểm tra từ repo root:

```powershell
cd backend
npm ci
npm run build
npm test
npm run db:verify-migration
cd ..
```

Build sinh Prisma Client và biên dịch TypeScript. Migration verifier dùng PGlite để kiểm tra migration, không migrate database cloud. Test sử dụng các adapter/mock theo từng suite; kết quả test local không thay thế nghiệm thu provider thật.

Kiểm tra mobile:

```powershell
cd mobile
flutter pub get --enforce-lockfile
flutter analyze
flutter test --concurrency=2
cd ..
```

Kiểm tra preflight release bằng fixture:

```powershell
node --test scripts/release-config.test.mjs
```

[CI](.github/workflows/ci.yml) khai báo backend migration/build/test, Docker runtime build, Flutter analyze/test và compile APK debug flavor `development`. APK compile trong CI dùng placeholder; chưa phải APK production đã cấu hình/ký để sử dụng hệ thống thật.

Để chạy backend, operator chuẩn bị biến server theo [.env.example](.env.example) và [runbook server](docs/deployment/server-release.md). Production chỉ nhận environment được inject, không tự nạp `.env` gốc:

```powershell
cd backend
$env:NODE_ENV = 'production'
# Inject đầy đủ cấu hình server trước npm start.
npm start
```

`npm start` chạy `dist/server.js`. `npm run worker` chạy worker độc lập sau build. Chọn topology scheduler theo runbook; không bật thêm worker ngoài cấu hình đã thống nhất. Startup API không tự migrate, reset hoặc seed database. Thao tác migration/admin dùng quy trình operator riêng.

`NODE_ENV` điều khiển runtime; `APP_STAGE` điều khiển ràng buộc môi trường nghiệp vụ. Không tự đổi policy consent từ development sang production khi các mục trong [open items](docs/open-items.md) chưa được duyệt.

## Kiểm tra cloud và triển khai

```powershell
node scripts/verify-cloud.mjs https://p01--interngo-api--mljgq86n9fcx.code.run/api
```

Script kiểm tra lần lượt health, readiness, catalogs và jobs; dừng tại lỗi đầu tiên và trả exit code khác 0. Khi operator cấp `FIREBASE_ID_TOKEN` qua environment, script kiểm tra thêm `/api/v1/me` sau các bước công khai. Không có token thì phần auth còn chờ xác minh.

Docker build từ **repo root**:

```powershell
docker build --target runtime -f backend/Dockerfile .
```

Runtime image chạy bằng user `node`, port mặc định `10000`; health paths là `/api/health` và `/api/v1/health/ready`. Xem [Northflank](deployment/northflank.md) để cấu hình service, secrets và deploy. [Manifest Render](deployment/render-free.yaml) là tài liệu legacy/rollback.

Theo runbook, merge vào `main` có thể kích hoạt auto-deploy Northflank. Kiểm tra diff, CI và cấu hình service trước khi phát hành. API public hiện trả lỗi danh sách việc làm như ghi ở đầu README; cần xử lý/nghiệm thu trước khi coi hệ thống sẵn sàng.

## Lỗi thường gặp

| Hiện tượng | Kiểm tra |
| --- | --- |
| PowerShell chặn `.ps1` | Dùng wrapper `CHAY_DU_AN.bat` hoặc gọi `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-android.ps1 -DeviceId SERIAL` |
| Thiếu config / còn placeholder | Điền client config, native Firebase và khóa ký trước preflight |
| Native Firebase/client options không khớp | Đối chiếu project, app ID, API key, package production và Web OAuth client |
| Không có thiết bị / ADB unauthorized | Mở AVD hoặc kết nối USB, chấp nhận debug; kiểm tra `flutter devices` và `adb devices` |
| Nhiều thiết bị | Truyền `-DeviceId` cho script chạy/dừng |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | APK và app đã cài dùng khóa khác nhau; build bằng đúng chứng chỉ dự án |
| API 401 / 403 | Kiểm tra Firebase project, phiên đăng nhập, đăng ký account, trạng thái, role và quyền backend |
| API 500 tại danh sách việc làm | Operator kiểm tra log theo request ID, schema/migration và cấu hình backend; health PASS không loại trừ lỗi nghiệp vụ |
| Không nhận OTP | Kiểm tra sender/key/quota Brevo, phản hồi API và thư mục spam |
| App báo thiếu cấu hình | Build bằng script để truyền Dart defines; APK compile CI không có cấu hình sử dụng thật |
| Cổng local đang bị chiếm | Xác định và dừng đúng process local; script dừng app Android không giải phóng các cổng đó |

## Tài liệu liên quan

- [Kiến trúc hệ thống](docs/architecture/system-architecture.md), [backend](docs/architecture/backend-architecture.md), [mobile](docs/architecture/mobile-architecture.md)
- [OpenAPI](docs/api/openapi.yaml), [Realtime](docs/api/realtime.md), [mã lỗi](docs/api/error-codes.md)
- [Schema](docs/database/schema.md), [ERD](docs/database/erd.md)
- [Kế hoạch kiểm thử](docs/testing/test-plan.md), [test cases nghiệp vụ](docs/testing/business-cases.md)
- [Báo cáo luồng nghiệp vụ](docs/BAO_CAO_LUONG_NGHIEP_VU.md), [phân công 4 thành viên](PHAN_CHIA_CONG_VIEC.md)

Tài liệu local/emulator, demo accounts và hạ tầng cũ có thể phản ánh giai đoạn trước. Đối chiếu mã nguồn, cấu hình môi trường và bằng chứng chạy thực tế khi có khác biệt.

# InternGo_Mobile_App
