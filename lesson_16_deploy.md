# Lý Thuyết Buổi 16 - Triển Khai Ứng Dụng Flutter (Deployment)

## Mục Lục

1. [Tổng Quan Về Deployment](#1-tổng-quan-về-deployment)
2. [Build Modes - Các Chế Độ Build](#2-build-modes---các-chế-độ-build)
3. [Cấu Hình Ứng Dụng Trước Khi Deploy](#3-cấu-hình-ứng-dụng-trước-khi-deploy)
4. [Android Deployment](#4-android-deployment)
5. [iOS Deployment](#5-ios-deployment)
6. [Tối Ưu Hóa Kích Thước Ứng Dụng](#6-tối-ưu-hóa-kích-thước-ứng-dụng)
7. [CI/CD - Tự Động Hóa Build và Deploy](#7-cicd---tự-động-hóa-build-và-deploy)
8. [Các Lỗi Thường Gặp Và Cách Xử Lý](#8-các-lỗi-thường-gặp-và-cách-xử-lý)
9. [Checklist & Câu Hỏi Ôn Tập](#9-checklist--câu-hỏi-ôn-tập)

---

## 1. Tổng Quan Về Deployment

### 1.1. Deployment Là Gì?

**Deployment** (triển khai) là quá trình **chuyển đổi code thành ứng dụng đã ký số** và phân phối đến tay người dùng thông qua các store (Google Play, App Store) hoặc phân phối trực tiếp.

```
Code (Debug)  →  Build (Release)  →  Sign (Ký số)  →  Distribute (Phân phối)
    │                  │                  │                    │
 flutter run    flutter build         KeyStore /           Google Play /
                apk/appbundle      Apple Certificate        App Store
```

### 1.2. Tại Sao Deployment Quan Trọng?

| Vấn đề | Nếu Không Làm Đúng |
|--------|-------------------|
| **Ký số sai** | App Store từ chối, người dùng không cài được |
| **Build sai chế độ** | App chạy chậm, có debug logs, to hơn cần thiết |
| **Kích thước quá lớn** | Người dùng uninstall, tỷ lệ cài đặt thấp |
| **Thiếu permission** | App crash ở tính năng cụ thể |
| **Version code sai** | Không thể cập nhật qua store |

### 1.3. Quy Trình Tổng Quát

```
1. Chuẩn bị ứng dụng
   ├── Cập nhật version (pubspec.yaml)
   ├── Cấu hình app ID, app name
   ├── Cấu hình permissions
   └── Kiểm tra icon, splash screen

2. Build Release
   ├── Android: flutter build appbundle
   └── iOS: flutter build ipa

3. Ký số (Signing)
   ├── Android: KeyStore + build.gradle
   └── iOS: Certificates + Provisioning Profile

4. Phân phối
   ├── Google Play Console (Android)
   └── App Store Connect (iOS)
```

---

## 2. Build Modes - Các Chế Độ Build

### 2.1. Ba Chế Độ Build

Flutter có 3 chế độ build với mục đích khác nhau:

| Chế độ | Lệnh | Mục đích | Tốc độ | Kích thước | Debug Info |
|--------|------|----------|--------|------------|------------|
| **Debug** | `flutter run` | Phát triển, hot reload | Chậm | To | ✅ Có |
| **Profile** | `flutter run --profile` | Đo hiệu năng | Trung bình | Trung bình | Một phần |
| **Release** | `flutter build` | Phân phối người dùng | Nhanh nhất | Nhỏ nhất | ❌ Không |

### 2.2. Debug Mode

```bash
# Chạy debug (mặc định)
flutter run

# Hoặc chỉ định rõ
flutter run --debug
```

**Đặc điểm:**
- Hot reload ✅
- DevTools ✅
- Assert statements ✅
- Chạy chậm hơn release ~2-3x
- Kích thước lớn hơn release ~2-4x

### 2.3. Profile Mode

```bash
# Chạy profile mode (cần thiết bị thật hoặc emulator)
flutter run --profile
```

**Đặc điểm:**
- Gần giống release về hiệu năng
- Vẫn cho phép DevTools kết nối
- Dùng để đo FPS, memory chính xác
- **KHÔNG dùng hot reload**

### 2.4. Release Mode

```bash
# Build APK release
flutter build apk --release

# Build App Bundle release (khuyến nghị cho Play Store)
flutter build appbundle --release

# Build iOS release
flutter build ipa --release
```

**Đặc điểm:**
- Không có debug symbols
- Code được obfuscate (làm rối) nếu cấu hình
- Kích thước nhỏ nhất
- Hiệu năng tốt nhất
- **Phải ký số trước khi phân phối**

---

## 3. Cấu Hình Ứng Dụng Trước Khi Deploy

### 3.1. Cập Nhật Version Trong `pubspec.yaml`

```yaml
# pubspec.yaml
name: my_todo_app
description: Clean Architecture Todo App

# Version format: major.minor.patch+buildNumber
# Ví dụ: 1.2.3+10
#   - 1.2.3 → version name (hiển thị cho người dùng)
#   - 10    → version code (số nguyên, phải tăng dần mỗi lần upload)
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'
```

> **Quy tắc:** `version code` (số sau `+`) phải **tăng đơn điệu** mỗi lần upload lên store. Không thể upload version code nhỏ hơn hoặc bằng version đã có.

### 3.2. Cấu Hình App ID

**Android** (`android/app/build.gradle`):
```groovy
android {
    defaultConfig {
        applicationId "com.company.myapp"  // Phải unique toàn cầu
        minSdkVersion 21
        targetSdkVersion 34
        versionCode 1       // Tăng dần mỗi lần release
        versionName "1.0.0" // Version hiển thị cho người dùng
    }
}
```

**iOS** (`ios/Runner/Info.plist`):
```xml
<key>CFBundleIdentifier</key>
<string>com.company.myapp</string>

<key>CFBundleShortVersionString</key>
<string>1.0.0</string>  <!-- Version name -->

<key>CFBundleVersion</key>
<string>1</string>  <!-- Build number -->
```

### 3.3. Cấu Hình App Name và Icon

```yaml
# pubspec.yaml
flutter:
  # Cấu hình icon (dùng package flutter_launcher_icons)
  # Cấu hình splash screen (dùng package flutter_native_splash)
```

```bash
# Tạo icon tự động với flutter_launcher_icons
dart run flutter_launcher_icons

# Tạo splash screen với flutter_native_splash
dart run flutter_native_splash:create
```

### 3.4. Cấu Hình Permissions

**Android** (`android/app/src/main/AndroidManifest.xml`):
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Chỉ khai báo permission thực sự cần dùng -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <!-- Xóa permissions không cần dùng để tránh bị từ chối review -->
    
    <application
        android:label="My App"
        android:icon="@mipmap/ic_launcher"
        android:name="${applicationName}">
        ...
    </application>
</manifest>
```

**iOS** (`ios/Runner/Info.plist`):
```xml
<!-- Phải có description cho mỗi permission -->
<key>NSCameraUsageDescription</key>
<string>App cần camera để chụp ảnh profile</string>

<key>NSLocationWhenInUseUsageDescription</key>
<string>App cần vị trí để hiển thị bản đồ gần bạn</string>
```

---

## 4. Android Deployment

### 4.1. APK vs AAB

| | **APK** (Android Package) | **AAB** (Android App Bundle) |
|---|---|---|
| **Định dạng** | File cài đặt trực tiếp | Gói tối ưu cho Play Store |
| **Kích thước** | Lớn hơn (chứa tất cả ABI) | Nhỏ hơn (Play Store tối ưu theo thiết bị) |
| **Cài đặt trực tiếp** | ✅ Có | ❌ Không (qua Play Store) |
| **Khuyến nghị** | Test, sideload | ✅ Upload lên Google Play |
| **Tiết kiệm kích thước** | — | ~20-40% nhỏ hơn APK |

```bash
# Build APK (để test hoặc sideload)
flutter build apk --release

# Build APK tách theo ABI (nhỏ hơn nhưng nhiều file)
flutter build apk --split-per-abi --release
# → build/app/outputs/flutter-apk/
#   app-armeabi-v7a-release.apk  (32-bit ARM)
#   app-arm64-v8a-release.apk    (64-bit ARM) ← Phổ biến nhất
#   app-x86_64-release.apk       (64-bit x86)

# Build AAB (để upload lên Google Play)
flutter build appbundle --release
# → build/app/outputs/bundle/release/app-release.aab
```

### 4.2. Tạo KeyStore (Ký Số Android)

**KeyStore** là file chứa **private key** dùng để ký ứng dụng. Chỉ tạo **một lần** và giữ **cẩn thận** — mất KeyStore = không thể cập nhật app trên Play Store.

```bash
# Tạo KeyStore (chạy một lần duy nhất)
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -storetype JKS \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias upload

# Điền các thông tin được hỏi:
# - Keystore password: (nhập mật khẩu mạnh)
# - Key alias password: (nhập mật khẩu)
# - Tên, tổ chức, địa chỉ, quốc gia: (tùy ý)
```

> ⚠️ **CẢNH BÁO:** Sao lưu file `.jks` và mật khẩu ở nơi **an toàn**. Nếu mất, bạn phải publish app với package name mới (tức là app mới hoàn toàn).

### 4.3. Cấu Hình Signing Trong Gradle

```
# Bước 1: Tạo file android/key.properties (KHÔNG commit vào git!)
storePassword=<keystore-password>
keyPassword=<key-password>
keyAlias=upload
storeFile=<đường-dẫn-tuyệt-đối>/upload-keystore.jks
```

```
# Thêm vào .gitignore
android/key.properties
*.jks
*.keystore
```

```groovy
// android/app/build.gradle - Đọc key.properties
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    // ...

    // Khai báo cấu hình signing
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }

    buildTypes {
        release {
            // Dùng signing config release thay vì debug
            signingConfig signingConfigs.release

            // Tối ưu hóa
            minifyEnabled true      // Loại bỏ code không dùng
            shrinkResources true    // Loại bỏ resources không dùng
        }
    }
}
```

### 4.4. Build và Verify

```bash
# Build AAB đã ký số
flutter build appbundle --release

# Kiểm tra file đầu ra
ls -lh build/app/outputs/bundle/release/app-release.aab

# Kiểm tra thông tin ký số (tùy chọn)
keytool -printcert -jarfile build/app/outputs/bundle/release/app-release.aab
```

### 4.5. Upload Lên Google Play

```
1. Đăng nhập Google Play Console: https://play.google.com/console
2. Tạo ứng dụng mới (nếu lần đầu)
3. Chọn: Production / Internal testing / Closed testing
4. Tạo Release mới
5. Upload file .aab
6. Điền Release notes (ghi chú thay đổi)
7. Submit for review
```

---

## 5. iOS Deployment

> 📌 **Lưu ý:** Deploy iOS yêu cầu **máy Mac** + tài khoản **Apple Developer** ($99/năm). Phần này giới thiệu quy trình tổng quan.

### 5.1. Điều Kiện Cần Có

| Yêu cầu | Chi tiết |
|---------|---------|
| **Máy Mac** | macOS 13+ |
| **Xcode** | Version mới nhất từ App Store |
| **Apple Developer Account** | $99/năm tại developer.apple.com |
| **Bundle ID** | Đã đăng ký tại App Store Connect |
| **Certificates** | Distribution Certificate |
| **Provisioning Profile** | App Store Distribution Profile |

### 5.2. Cấu Hình Xcode

```bash
# Mở project iOS trong Xcode
open ios/Runner.xcworkspace  # Dùng .xcworkspace, KHÔNG dùng .xcodeproj!
```

Trong Xcode:
1. Chọn **Runner** target
2. **Signing & Capabilities** tab
3. Chọn **Team** (Apple Developer Account)
4. Đặt **Bundle Identifier** (vd: `com.company.myapp`)
5. Xcode sẽ tự tạo Provisioning Profile

### 5.3. Build IPA

```bash
# Build cho iOS (cần Xcode trên Mac)
flutter build ipa --release

# Hoặc build không cần signing (để test)
flutter build ios --release --no-codesign

# File đầu ra:
# build/ios/ipa/MyApp.ipa
```

### 5.4. Upload Lên App Store Connect

```bash
# Cách 1: Dùng Xcode Organizer
# Product → Archive → Distribute App → App Store Connect

# Cách 2: Dùng xcrun altool (command line)
xcrun altool --upload-app \
  --type ios \
  --file "build/ios/ipa/MyApp.ipa" \
  --username "apple@example.com" \
  --password "@keychain:altool"

# Cách 3: Dùng Transporter app (Mac App Store - miễn phí)
```

---

## 6. Tối Ưu Hóa Kích Thước Ứng Dụng

### 6.1. Tại Sao Kích Thước Quan Trọng?

- App > 100MB: Người dùng chỉ tải được qua WiFi (Android)
- App lớn → tỷ lệ uninstall cao hơn
- App Store: App > 150MB cần approval đặc biệt (iOS)

### 6.2. Kiểm Tra Kích Thước

```bash
# Phân tích kích thước chi tiết
flutter build apk --analyze-size
# → Tạo file phân tích, mở bằng DevTools

# Hoặc
flutter build appbundle --analyze-size
```

Output mẫu:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  flutter (Dart AOT + JIT)          22.5 MB (47%)
  assets                             12.0 MB (25%)
  res                                 8.0 MB (17%)
  lib (native code)                   5.5 MB (11%)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Total                              48.0 MB
```

### 6.3. Kỹ Thuật Tối Ưu

#### A. Build tách theo ABI

```bash
# Thay vì 1 APK chứa tất cả (~50MB)
flutter build apk --release

# Tạo APK riêng cho từng ABI (~15-20MB mỗi file)
flutter build apk --split-per-abi --release
```

#### B. Tối ưu trong `build.gradle`

```groovy
android {
    buildTypes {
        release {
            minifyEnabled true      // R8/ProGuard: loại bỏ code không dùng
            shrinkResources true    // Loại bỏ resources không dùng
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'),
                          'proguard-rules.pro'
        }
    }
}
```

#### C. Tối ưu Assets

```bash
# Nén ảnh trước khi thêm vào project
# Tool gợi ý: TinyPNG, ImageOptim, pngquant

# Dùng WebP thay vì PNG/JPEG (nhỏ hơn ~25-34%)
# Dùng SVG/vector drawable cho icon thay vì bitmap
```

```yaml
# pubspec.yaml - Chỉ include assets thực sự cần dùng
flutter:
  assets:
    - assets/images/     # Không include cả thư mục nếu có nhiều ảnh không dùng
    - assets/images/logo.png  # Chỉ include ảnh cụ thể
```

#### D. Xóa Font Không Dùng

```yaml
# pubspec.yaml - Chỉ include font weight thực sự cần
flutter:
  fonts:
    - family: Roboto
      fonts:
        - asset: fonts/Roboto-Regular.ttf        # Weight 400
        - asset: fonts/Roboto-Bold.ttf           # Weight 700
        # Bỏ Light, Thin, Black nếu không dùng
```

#### E. Code Obfuscation

```bash
# Làm rối code (khó reverse engineering)
flutter build appbundle --release \
  --obfuscate \
  --split-debug-info=./debug-info/
# → Lưu file debug-info để decode stack trace sau này
```

#### F. Dùng AAB Thay Vì APK

```
APK thông thường:    ~50 MB (chứa tất cả ngôn ngữ, density, ABI)
AAB qua Play Store:  ~15 MB (Play Store chỉ gửi code cần thiết cho thiết bị)
```

### 6.4. Bảng Tóm Tắt Các Kỹ Thuật

| Kỹ thuật | Tiết kiệm | Độ khó |
|----------|-----------|--------|
| AAB thay vì APK | ~40-60% | Thấp |
| Split per ABI | ~30-40% | Thấp |
| minifyEnabled | ~5-15% | Thấp |
| Nén ảnh | ~10-30% | Thấp |
| Xóa font thừa | ~1-5% | Thấp |
| Obfuscation | 0% (bảo mật) | Trung bình |

---

## 7. CI/CD - Tự Động Hóa Build và Deploy

### 7.1. CI/CD Là Gì?

**CI (Continuous Integration):** Tự động build và test mỗi khi có code mới.  
**CD (Continuous Delivery/Deployment):** Tự động deploy lên store khi build thành công.

```
Developer push code
      │
      ▼
CI Server (GitHub Actions / Fastlane)
      ├─ Install Flutter
      ├─ flutter pub get
      ├─ flutter analyze
      ├─ flutter test
      ├─ flutter build appbundle --release
      └─ Upload to Play Store / TestFlight
```

### 7.2. GitHub Actions - Ví Dụ Build Android

```yaml
# .github/workflows/build_android.yml
name: Build Android Release

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 1. Checkout code
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. Cài đặt Java (Gradle cần)
      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      # 3. Cài đặt Flutter
      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'

      # 4. Cài đặt dependencies
      - name: Install dependencies
        run: flutter pub get

      # 5. Analyze và test
      - name: Analyze code
        run: flutter analyze

      - name: Run tests
        run: flutter test

      # 6. Build APK Release (để test)
      - name: Build APK
        run: flutter build apk --release

      # 7. Upload artifact
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: release-apk
          path: build/app/outputs/flutter-apk/app-release.apk
```

### 7.3. GitHub Actions - Build AAB Với Signing

```yaml
# .github/workflows/deploy_playstore.yml
name: Deploy to Play Store

on:
  push:
    tags:
      - 'v*'  # Trigger khi push tag như v1.0.0

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'

      - run: flutter pub get
      - run: flutter test

      # Tạo key.properties từ GitHub Secrets
      - name: Create key.properties
        run: |
          echo "storePassword=${{ secrets.STORE_PASSWORD }}" >> android/key.properties
          echo "keyPassword=${{ secrets.KEY_PASSWORD }}" >> android/key.properties
          echo "keyAlias=${{ secrets.KEY_ALIAS }}" >> android/key.properties
          echo "storeFile=upload-keystore.jks" >> android/key.properties

      # Giải mã KeyStore từ base64 secret
      - name: Decode KeyStore
        run: |
          echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 --decode > android/app/upload-keystore.jks

      # Build AAB đã ký
      - name: Build App Bundle
        run: flutter build appbundle --release

      # Upload lên Play Store (dùng r0adkll/upload-google-play action)
      - name: Upload to Play Store
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.SERVICE_ACCOUNT_JSON }}
          packageName: com.company.myapp
          releaseFiles: build/app/outputs/bundle/release/app-release.aab
          track: internal  # internal / alpha / beta / production
```

### 7.4. Cấu Hình GitHub Secrets

Để bảo mật KeyStore và credentials, lưu trong **GitHub Secrets**:

```
Repository → Settings → Secrets and variables → Actions → New repository secret

Cần thêm:
- STORE_PASSWORD      → mật khẩu keystore
- KEY_PASSWORD        → mật khẩu key alias
- KEY_ALIAS          → tên alias (vd: "upload")
- KEYSTORE_BASE64    → KeyStore file encode thành base64
- SERVICE_ACCOUNT_JSON → Service account JSON từ Google Play API
```

```bash
# Encode keystore thành base64 để lưu vào secret
base64 -i upload-keystore.jks | pbcopy  # macOS - copy vào clipboard
base64 upload-keystore.jks              # Linux
```

### 7.5. Fastlane (Tùy Chọn Nâng Cao)

**Fastlane** là công cụ automation chuyên dụng cho mobile, hỗ trợ cả Android và iOS:

```ruby
# Fastfile
default_platform(:android)

platform :android do
  desc "Build và upload lên Play Store Internal Track"
  lane :deploy do
    # Tăng version code tự động
    increment_version_code(
      gradle_file_path: "android/app/build.gradle"
    )

    # Build AAB
    gradle(
      task: "bundle",
      build_type: "Release",
      project_dir: "android/"
    )

    # Upload lên Play Store
    upload_to_play_store(
      track: "internal",
      aab: "build/app/outputs/bundle/release/app-release.aab"
    )

    # Thông báo Slack
    slack(
      message: "✅ New Android build deployed to Internal Track!"
    )
  end
end
```

---

## 8. Các Lỗi Thường Gặp Và Cách Xử Lý

### 8.1. Lỗi Android

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|----------|
| `Gradle build failed` | Gradle version không tương thích | Cập nhật `gradle-wrapper.properties` |
| `AAPT: error: resource not found` | Resource bị thiếu hoặc sai tên | Kiểm tra `AndroidManifest.xml` và `res/` |
| `minSdkVersion too low` | API level thấp hơn yêu cầu của dependency | Tăng `minSdkVersion` trong `build.gradle` |
| `Keystore was tampered` | File JKS bị hỏng hoặc mật khẩu sai | Kiểm tra lại `key.properties` |
| `Duplicate class` | Hai dependency có cùng class | Thêm exclude rule trong `build.gradle` |
| `MultiDex required` | App quá lớn, vượt 65k method limit | Bật `multiDexEnabled true` |

```groovy
// Sửa lỗi MultiDex
android {
    defaultConfig {
        multiDexEnabled true
    }
}

dependencies {
    implementation 'androidx.multidex:multidex:2.0.1'
}
```

### 8.2. Lỗi iOS

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|----------|
| `No provisioning profile` | Chưa cấu hình trong Xcode | Signing & Capabilities → chọn Team |
| `Code signing error` | Certificate hết hạn | Revoke và tạo lại certificate |
| `ITMS-90078` | Missing required icons | Thêm đủ icon sizes trong Assets.xcassets |
| `Pods not installed` | CocoaPods chưa install | Chạy `cd ios && pod install` |
| `Swift version mismatch` | Plugin dùng Swift version cũ | Cập nhật `Podfile` SWIFT_VERSION |

```bash
# Sửa lỗi CocoaPods
cd ios
pod deintegrate  # Xóa pods cũ
pod install      # Cài lại
cd ..
flutter clean
flutter pub get
```

### 8.3. Lỗi Flutter Build Chung

```bash
# Dọn dẹp build cache
flutter clean
flutter pub get

# Kiểm tra dependencies conflict
flutter pub deps

# Kiểm tra lỗi code
flutter analyze

# Build với verbose để xem chi tiết lỗi
flutter build apk --release -v
```

---

## 9. Checklist & Câu Hỏi Ôn Tập

### 9.1. Checklist Trước Khi Deploy

**Chung:**
- [ ] Cập nhật `version` trong `pubspec.yaml` (tăng version code)
- [ ] Kiểm tra `applicationId` / `Bundle ID` đúng
- [ ] Chạy `flutter analyze` không có error
- [ ] Chạy `flutter test` tất cả pass
- [ ] Kiểm tra icon và splash screen đúng trên thiết bị thật
- [ ] Kiểm tra permissions chỉ có những gì thực sự dùng
- [ ] Test ứng dụng ở chế độ `--release` trên thiết bị thật

**Android:**
- [ ] KeyStore được lưu backup an toàn
- [ ] `key.properties` được thêm vào `.gitignore`
- [ ] Cấu hình signing trong `build.gradle` đúng
- [ ] Build thành công: `flutter build appbundle --release`
- [ ] File `.aab` được ký đúng (verify bằng `keytool`)

**iOS:**
- [ ] Xcode được cập nhật phiên bản mới nhất
- [ ] Certificate và Provisioning Profile còn hạn
- [ ] `pod install` đã chạy thành công
- [ ] Build thành công trong Xcode

### 9.2. Câu Hỏi Ôn Tập

**Câu 1:** Sự khác nhau giữa APK và AAB là gì? Khi nào dùng cái nào?

> *Trả lời:* **APK** (Android Package) là file cài đặt hoàn chỉnh, chứa code cho tất cả CPU architectures (ABI) và resources → kích thước lớn nhưng cài trực tiếp được. **AAB** (Android App Bundle) là định dạng publish, Google Play tự động tối ưu và chỉ gửi code phù hợp với thiết bị cụ thể → nhỏ hơn 40-60%. **Dùng APK:** để test, sideload, phân phối nội bộ. **Dùng AAB:** upload lên Google Play Store.

**Câu 2:** Tại sao không nên commit file `key.properties` và `.jks` vào git?

> *Trả lời:* File `key.properties` chứa **mật khẩu KeyStore** dạng plain text. File `.jks` chứa **private key** dùng để ký ứng dụng. Nếu bị lộ, kẻ xấu có thể ký ứng dụng giả mạo với identity của bạn, chiếm quyền kiểm soát app trên Play Store. Phải thêm cả hai vào `.gitignore` và dùng **environment variables** hoặc **GitHub Secrets** trong CI/CD.

**Câu 3:** `flutter build apk --split-per-abi` khác `flutter build apk` thế nào?

> *Trả lời:* `flutter build apk` tạo **một APK duy nhất** chứa native code cho tất cả CPU architectures (armeabi-v7a, arm64-v8a, x86_64) → kích thước ~50MB+. `--split-per-abi` tạo **3 APK riêng**, mỗi cái chỉ chứa code cho 1 architecture → mỗi file ~15-20MB, nhỏ hơn nhưng phải phân phối đúng file cho đúng thiết bị. Giải pháp tốt nhất là dùng **AAB** vì Play Store tự động xử lý điều này.

**Câu 4:** Tại sao cần tăng `versionCode` (số sau `+` trong pubspec.yaml) mỗi lần release?

> *Trả lời:* Google Play và App Store dùng `versionCode` (Android) / `buildNumber` (iOS) để xác định **thứ tự** các bản release. Hệ thống **từ chối** upload bản build có version code ≤ version code đã tồn tại. Đây là cách store biết build nào là mới nhất để cập nhật cho người dùng. `versionName` (vd: 1.2.3) chỉ là thông tin hiển thị cho người dùng, không có ràng buộc kỹ thuật.

**Câu 5:** CI/CD giúp ích gì trong quy trình deploy? Kể tên ít nhất 3 lợi ích.

> *Trả lời:*
> 1. **Tự động hóa:** Không cần build thủ công, mỗi lần push code → tự động build và test, tiết kiệm thời gian.
> 2. **Phát hiện lỗi sớm:** Mọi commit đều được test → bug được phát hiện ngay, không tích lũy đến lúc release.
> 3. **Nhất quán:** Build trên môi trường CI giống nhau mỗi lần → không có lỗi "chạy được trên máy tôi" (works on my machine).
> 4. **Bảo mật:** KeyStore và credentials chỉ lưu trong Secrets, không lộ trong code.
> 5. **Audit trail:** Mọi build đều có log rõ ràng, biết ai build lúc nào với code nào.

---

### Tài Liệu Tham Khảo

| Ref | Tên Tài Liệu | Nguồn |
|-----|--------------|-------|
| [1] | Build and release an Android app | https://docs.flutter.dev/deployment/android |
| [2] | Build and release an iOS app | https://docs.flutter.dev/deployment/ios |
| [3] | Optimizing app size | https://docs.flutter.dev/perf/app-size |
| [4] | GitHub Actions for Flutter | https://github.com/subosito/flutter-action |
| [5] | Fastlane Documentation | https://fastlane.tools |
| [6] | Google Play Upload Action | https://github.com/r0adkll/upload-google-play |
| [7] | Android App Bundle | https://developer.android.com/guide/app-bundle |

---

*Tài liệu được biên soạn cho Buổi 16 - Triển Khai Ứng Dụng Flutter (Deployment)*
