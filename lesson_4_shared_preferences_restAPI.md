# Buổi 4 - Lý Thuyết: Xử Lý Dữ Liệu Cục Bộ & Tích Hợp REST API

---

## Mục Lục

1. [Phần 1: Lưu Trữ Dữ Liệu Cục Bộ (Shared Preferences)](#phần-1-lưu-trữ-dữ-liệu-cục-bộ-shared-preferences)
2. [Phần 2: HTTP Client trong Flutter (http & Dio)](#phần-2-http-client-trong-flutter-http--dio)
3. [Phần 3: JSON Serialization / Deserialization](#phần-3-json-serialization--deserialization)
4. [Phần 4: Lập Trình Bất Đồng Bộ (Asynchronous) với Future](#phần-4-lập-trình-bất-đồng-bộ-asynchronous-với-future)
5. [Phần 5: Xử Lý Lỗi Mạng & HTTP Status Codes](#phần-5-xử-lý-lỗi-mạng--http-status-codes)
6. [Tài Liệu Tham Khảo](#tài-liệu-tham-khảo)

---

## Phần 1: Lưu Trữ Dữ Liệu Cục Bộ (Shared Preferences)

### 1.1. Shared Preferences là gì?

**Shared Preferences** là một plugin Flutter cho phép lưu trữ dữ liệu đơn giản dưới dạng **key-value** trên thiết bị cục bộ. Dữ liệu được lưu trữ dưới dạng file trên ổ đĩa (disk) và tồn tại ngay cả khi ứng dụng bị đóng.

> **Lưu ý:** Shared Preferences **KHÔNG** phải là cơ sở dữ liệu. Nó chỉ phù hợp cho việc lưu trữ các dữ liệu nhỏ, đơn giản.

### 1.2. Các kiểu dữ liệu được hỗ trợ

| Kiểu dữ liệu | Phương thức lưu | Phương thức đọc |
|---|---|---|
| `int` | `setInt(key, value)` | `getInt(key)` |
| `double` | `setDouble(key, value)` | `getDouble(key)` |
| `bool` | `setBool(key, value)` | `getBool(key)` |
| `String` | `setString(key, value)` | `getString(key)` |
| `List<String>` | `setStringList(key, value)` | `getStringList(key)` |

### 1.3. Cách hoạt động

```
┌─────────────────────┐
│   Flutter App        │
│                     │
│  SharedPreferences  │──── Lưu ────▶ ┌──────────────┐
│  .setString(...)    │               │  File trên    │
│  .getString(...)    │◀── Đọc ────── │  ổ đĩa (Disk) │
│                     │               └──────────────┘
└─────────────────────┘
```

- **Android:** Dữ liệu được lưu trong `SharedPreferences` của Android (file XML).
- **iOS:** Dữ liệu được lưu trong `NSUserDefaults`.
- **Web:** Dữ liệu được lưu trong `localStorage`.

### 1.4. Cài đặt

Thêm dependency vào file `pubspec.yaml`:

```yaml
dependencies:
  shared_preferences: ^2.2.2
```

Chạy lệnh:

```bash
flutter pub get
```

### 1.5. Các thao tác cơ bản

#### a) Lưu dữ liệu

```dart
import 'package:shared_preferences/shared_preferences.dart';

Future<void> saveData() async {
  // Lấy instance của SharedPreferences
  final prefs = await SharedPreferences.getInstance();
  
  // Lưu các kiểu dữ liệu khác nhau
  await prefs.setString('username', 'NguyenVanA');
  await prefs.setInt('age', 22);
  await prefs.setBool('isDarkMode', true);
  await prefs.setDouble('gpa', 3.75);
  await prefs.setStringList('courses', ['Flutter', 'React Native', 'SwiftUI']);
}
```

#### b) Đọc dữ liệu

```dart
Future<void> readData() async {
  final prefs = await SharedPreferences.getInstance();
  
  // Đọc dữ liệu - trả về null nếu key không tồn tại
  String? username = prefs.getString('username');    // 'NguyenVanA'
  int? age = prefs.getInt('age');                     // 22
  bool? isDarkMode = prefs.getBool('isDarkMode');     // true
  double? gpa = prefs.getDouble('gpa');               // 3.75
  List<String>? courses = prefs.getStringList('courses');
  
  // Sử dụng giá trị mặc định nếu null
  String name = prefs.getString('username') ?? 'Guest';
  bool darkMode = prefs.getBool('isDarkMode') ?? false;
}
```

#### c) Xóa dữ liệu

```dart
Future<void> deleteData() async {
  final prefs = await SharedPreferences.getInstance();
  
  // Xóa một key cụ thể
  await prefs.remove('username');
  
  // Xóa toàn bộ dữ liệu
  await prefs.clear();
}
```

#### d) Kiểm tra key tồn tại

```dart
Future<void> checkKey() async {
  final prefs = await SharedPreferences.getInstance();
  
  bool exists = prefs.containsKey('username'); // true hoặc false
}
```

### 1.6. Giới hạn của Shared Preferences

| Ưu điểm | Nhược điểm |
|---|---|
| Đơn giản, dễ sử dụng | Chỉ lưu dữ liệu đơn giản (key-value) |
| Không cần cấu hình phức tạp | Không phù hợp cho dữ liệu lớn hoặc phức tạp |
| Tốc độ đọc/ghi nhanh | Không hỗ trợ truy vấn (query) |
| Dữ liệu tồn tại qua các phiên | Không an toàn cho dữ liệu nhạy cảm (mật khẩu, token) |

### 1.7. Khi nào nên dùng Shared Preferences?

✅ **Nên dùng:**
- Lưu cài đặt người dùng (theme, ngôn ngữ, font size)
- Lưu trạng thái đăng nhập (đã login hay chưa)
- Lưu flag "đã xem onboarding"
- Cache dữ liệu đơn giản

❌ **Không nên dùng:**
- Lưu danh sách lớn (sử dụng SQLite hoặc Hive)
- Lưu dữ liệu nhạy cảm (sử dụng flutter_secure_storage)
- Lưu dữ liệu có quan hệ phức tạp (sử dụng SQLite)

---

## Phần 2: HTTP Client trong Flutter (http & Dio)

### 2.1. Tổng quan về REST API

**REST API** (Representational State Transfer) là kiến trúc giao tiếp giữa Client (Flutter App) và Server (Backend).

```
┌──────────────┐                     ┌──────────────┐
│              │  HTTP Request       │              │
│  Flutter App │ ──────────────────▶ │  Backend     │
│  (Client)    │                     │  (Server)    │
│              │ ◀────────────────── │              │
│              │  HTTP Response      │              │
└──────────────┘                     └──────────────┘
```

#### Các HTTP Methods phổ biến

| Method | Mục đích | Ví dụ |
|---|---|---|
| **GET** | Lấy dữ liệu | Lấy danh sách bài viết |
| **POST** | Tạo mới dữ liệu | Thêm bài viết mới |
| **PUT** | Cập nhật toàn bộ | Cập nhật toàn bộ thông tin bài viết |
| **PATCH** | Cập nhật một phần | Cập nhật tiêu đề bài viết |
| **DELETE** | Xóa dữ liệu | Xóa một bài viết |

#### HTTP Status Codes thường gặp

| Code | Ý nghĩa | Mô tả |
|---|---|---|
| **200** | OK | Request thành công |
| **201** | Created | Tạo mới thành công |
| **204** | No Content | Xóa thành công |
| **400** | Bad Request | Request không hợp lệ |
| **401** | Unauthorized | Chưa xác thực |
| **403** | Forbidden | Không có quyền truy cập |
| **404** | Not Found | Không tìm thấy resource |
| **500** | Internal Server Error | Lỗi phía server |

### 2.2. Thư viện `http`

#### Cài đặt

```yaml
dependencies:
  http: ^1.1.0
```

#### Sử dụng cơ bản

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

// GET Request
Future<List<dynamic>> fetchPosts() async {
  final response = await http.get(
    Uri.parse('https://jsonplaceholder.typicode.com/posts'),
  );
  
  if (response.statusCode == 200) {
    return json.decode(response.body);
  } else {
    throw Exception('Failed to load posts: ${response.statusCode}');
  }
}

// POST Request
Future<Map<String, dynamic>> createPost(String title, String body) async {
  final response = await http.post(
    Uri.parse('https://jsonplaceholder.typicode.com/posts'),
    headers: {'Content-Type': 'application/json'},
    body: json.encode({
      'title': title,
      'body': body,
      'userId': 1,
    }),
  );
  
  if (response.statusCode == 201) {
    return json.decode(response.body);
  } else {
    throw Exception('Failed to create post');
  }
}
```

### 2.3. Thư viện Dio ⭐ (Khuyến nghị)

**Dio** là một HTTP client mạnh mẽ hơn `http`, cung cấp nhiều tính năng nâng cao phù hợp cho dự án lớn.

#### Cài đặt

```yaml
dependencies:
  dio: ^5.4.0
```

#### So sánh http vs Dio

| Tính năng | `http` | `Dio` |
|---|---|---|
| Đơn giản, nhẹ | ✅ | ❌ (nặng hơn) |
| Interceptors | ❌ | ✅ |
| Global Configuration | ❌ | ✅ |
| Cancel Request | ❌ | ✅ |
| Upload/Download Progress | ❌ | ✅ |
| FormData | ❌ | ✅ |
| Retry Request | ❌ | ✅ |
| Timeout Configuration | Hạn chế | ✅ |

#### Sử dụng Dio cơ bản

```dart
import 'package:dio/dio.dart';

// Khởi tạo Dio với cấu hình toàn cục
final dio = Dio(
  BaseOptions(
    baseUrl: 'https://jsonplaceholder.typicode.com',
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 10),
    headers: {
      'Content-Type': 'application/json',
      'Accept': 'application/json',
    },
  ),
);
```

#### GET Request với Dio

```dart
Future<List<dynamic>> fetchPosts() async {
  try {
    final response = await dio.get('/posts');
    
    // Dio tự động parse JSON nếu Content-Type là application/json
    return response.data; // Không cần json.decode()
  } on DioException catch (e) {
    throw Exception('Lỗi khi tải bài viết: ${e.message}');
  }
}

// GET với query parameters
Future<List<dynamic>> fetchUserPosts(int userId) async {
  try {
    final response = await dio.get(
      '/posts',
      queryParameters: {'userId': userId},
    );
    return response.data;
  } on DioException catch (e) {
    throw Exception('Lỗi: ${e.message}');
  }
}
```

#### POST Request với Dio

```dart
Future<Map<String, dynamic>> createPost({
  required String title,
  required String body,
  required int userId,
}) async {
  try {
    final response = await dio.post(
      '/posts',
      data: {
        'title': title,
        'body': body,
        'userId': userId,
      },
    );
    return response.data;
  } on DioException catch (e) {
    throw Exception('Lỗi khi tạo bài viết: ${e.message}');
  }
}
```

#### PUT & DELETE Request

```dart
// PUT - Cập nhật
Future<Map<String, dynamic>> updatePost(int id, String title) async {
  try {
    final response = await dio.put(
      '/posts/$id',
      data: {'title': title},
    );
    return response.data;
  } on DioException catch (e) {
    throw Exception('Lỗi: ${e.message}');
  }
}

// DELETE - Xóa
Future<void> deletePost(int id) async {
  try {
    await dio.delete('/posts/$id');
  } on DioException catch (e) {
    throw Exception('Lỗi: ${e.message}');
  }
}
```

### 2.4. Interceptors trong Dio

**Interceptor** cho phép bạn chặn (intercept) và xử lý request/response trước khi chúng được gửi đi hoặc trả về.

```
Request ──▶ [Interceptor] ──▶ Server
                                │
Response ◀── [Interceptor] ◀──┘
```

#### Ví dụ: Logging Interceptor

```dart
class LoggingInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    print('🔵 REQUEST[${options.method}] => URL: ${options.uri}');
    print('Headers: ${options.headers}');
    print('Data: ${options.data}');
    handler.next(options); // Tiếp tục gửi request
  }

  @override
  void onResponse(Response response, ResponseInterceptorHandler handler) {
    print('🟢 RESPONSE[${response.statusCode}] => URL: ${response.requestOptions.uri}');
    handler.next(response); // Tiếp tục trả về response
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    print('🔴 ERROR[${err.response?.statusCode}] => URL: ${err.requestOptions.uri}');
    print('Message: ${err.message}');
    handler.next(err); // Tiếp tục xử lý lỗi
  }
}

// Sử dụng
dio.interceptors.add(LoggingInterceptor());
```

#### Ví dụ: Authentication Interceptor

```dart
class AuthInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    // Tự động thêm token vào header mỗi request
    final token = getAccessToken(); // Lấy token từ storage
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    if (err.response?.statusCode == 401) {
      // Token hết hạn - thực hiện refresh token hoặc đăng xuất
      handleUnauthorized();
    }
    handler.next(err);
  }
}
```

### 2.5. Tổ chức Dio trong dự án thực tế

```dart
// lib/core/network/api_client.dart
class ApiClient {
  static final ApiClient _instance = ApiClient._internal();
  late final Dio _dio;

  factory ApiClient() => _instance;

  ApiClient._internal() {
    _dio = Dio(
      BaseOptions(
        baseUrl: 'https://api.example.com/v1',
        connectTimeout: const Duration(seconds: 15),
        receiveTimeout: const Duration(seconds: 15),
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json',
        },
      ),
    );

    // Thêm các interceptors
    _dio.interceptors.addAll([
      LoggingInterceptor(),
      AuthInterceptor(),
    ]);
  }

  Dio get dio => _dio;
}
```

---

## Phần 3: JSON Serialization / Deserialization

### 3.1. JSON là gì?

**JSON (JavaScript Object Notation)** là định dạng dữ liệu phổ biến nhất để trao đổi dữ liệu giữa Client và Server.

```json
{
  "id": 1,
  "title": "Bài viết đầu tiên",
  "body": "Nội dung bài viết...",
  "userId": 1,
  "tags": ["flutter", "dart"],
  "published": true
}
```

### 3.2. Quy trình xử lý JSON trong Flutter

```
Server ──(JSON String)──▶ json.decode() ──▶ Map<String, dynamic> ──▶ fromJson() ──▶ Dart Object
                                                                                        │
Server ◀──(JSON String)── json.encode() ◀── Map<String, dynamic> ◀── toJson()  ◀────────┘
```

### 3.3. Manual Serialization (Viết thủ công)

#### Bước 1: Định nghĩa Model

```dart
class Post {
  final int id;
  final String title;
  final String body;
  final int userId;

  Post({
    required this.id,
    required this.title,
    required this.body,
    required this.userId,
  });

  // Deserialization: JSON → Dart Object
  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      id: json['id'] as int,
      title: json['title'] as String,
      body: json['body'] as String,
      userId: json['userId'] as int,
    );
  }

  // Serialization: Dart Object → JSON
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'title': title,
      'body': body,
      'userId': userId,
    };
  }
}
```

#### Bước 2: Sử dụng Model

```dart
import 'dart:convert';

// Parse JSON string → Object
String jsonString = '{"id": 1, "title": "Hello", "body": "World", "userId": 1}';
Map<String, dynamic> jsonMap = json.decode(jsonString);
Post post = Post.fromJson(jsonMap);

// Parse danh sách JSON → List<Object>
String jsonListString = '[{"id": 1, ...}, {"id": 2, ...}]';
List<dynamic> jsonList = json.decode(jsonListString);
List<Post> posts = jsonList.map((json) => Post.fromJson(json)).toList();

// Object → JSON string
String output = json.encode(post.toJson());
```

#### Model phức tạp hơn (Nested JSON)

```dart
// JSON phức tạp
// {
//   "id": 1,
//   "name": "Nguyen Van A",
//   "address": {
//     "street": "123 ABC",
//     "city": "Ho Chi Minh"
//   },
//   "posts": [
//     {"id": 1, "title": "Post 1"},
//     {"id": 2, "title": "Post 2"}
//   ]
// }

class Address {
  final String street;
  final String city;

  Address({required this.street, required this.city});

  factory Address.fromJson(Map<String, dynamic> json) {
    return Address(
      street: json['street'] as String,
      city: json['city'] as String,
    );
  }

  Map<String, dynamic> toJson() => {
    'street': street,
    'city': city,
  };
}

class User {
  final int id;
  final String name;
  final Address address;           // Nested object
  final List<Post> posts;          // Nested list

  User({
    required this.id,
    required this.name,
    required this.address,
    required this.posts,
  });

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as int,
      name: json['name'] as String,
      address: Address.fromJson(json['address']),
      posts: (json['posts'] as List)
          .map((postJson) => Post.fromJson(postJson))
          .toList(),
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    'address': address.toJson(),
    'posts': posts.map((post) => post.toJson()).toList(),
  };
}
```

### 3.4. Automated Serialization (json_serializable) ⭐

Khi ứng dụng có nhiều Model phức tạp, việc viết thủ công `fromJson`/`toJson` rất tốn thời gian và dễ sai. **json_serializable** giúp tự động hóa quá trình này.

#### Cài đặt

```yaml
dependencies:
  json_annotation: ^4.8.1

dev_dependencies:
  build_runner: ^2.4.7
  json_serializable: ^6.7.1
```

#### Bước 1: Định nghĩa Model với Annotations

```dart
import 'package:json_annotation/json_annotation.dart';

// Dòng này kết nối file generated
part 'post.g.dart';

@JsonSerializable()
class Post {
  final int id;
  final String title;
  final String body;
  
  @JsonKey(name: 'user_id') // Mapping key khác tên
  final int userId;

  Post({
    required this.id,
    required this.title,
    required this.body,
    required this.userId,
  });

  // Khai báo factory - code sẽ được tự động generate
  factory Post.fromJson(Map<String, dynamic> json) => _$PostFromJson(json);
  Map<String, dynamic> toJson() => _$PostToJson(this);
}
```

#### Bước 2: Chạy Code Generator

```bash
# Chạy một lần
flutter pub run build_runner build

# Chạy và tự động cập nhật khi file thay đổi (watch mode)
flutter pub run build_runner watch

# Nếu bị xung đột file, dùng --delete-conflicting-outputs
flutter pub run build_runner build --delete-conflicting-outputs
```

Sau khi chạy, file `post.g.dart` sẽ được tự động tạo ra:

```dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'post.dart';

Post _$PostFromJson(Map<String, dynamic> json) => Post(
  id: json['id'] as int,
  title: json['title'] as String,
  body: json['body'] as String,
  userId: json['user_id'] as int,
);

Map<String, dynamic> _$PostToJson(Post instance) => <String, dynamic>{
  'id': instance.id,
  'title': instance.title,
  'body': instance.body,
  'user_id': instance.userId,
};
```

#### Các Annotation hữu ích

```dart
@JsonSerializable()
class Product {
  final int id;
  
  @JsonKey(name: 'product_name') // Đổi tên key
  final String name;
  
  @JsonKey(defaultValue: 0.0) // Giá trị mặc định
  final double price;
  
  @JsonKey(includeIfNull: false) // Không include nếu null
  final String? description;
  
  @JsonKey(fromJson: _dateFromJson, toJson: _dateToJson)
  final DateTime createdAt;
  
  @JsonKey(ignore: true) // Bỏ qua field này
  final String? localCache;

  Product({
    required this.id,
    required this.name,
    required this.price,
    this.description,
    required this.createdAt,
    this.localCache,
  });

  factory Product.fromJson(Map<String, dynamic> json) => _$ProductFromJson(json);
  Map<String, dynamic> toJson() => _$ProductToJson(this);

  static DateTime _dateFromJson(String date) => DateTime.parse(date);
  static String _dateToJson(DateTime date) => date.toIso8601String();
}
```

### 3.5. So sánh Manual vs Automated

| Tiêu chí | Manual | Automated (json_serializable) |
|---|---|---|
| Độ phức tạp cài đặt | Không cần setup | Cần thêm dependencies + build_runner |
| Tốc độ phát triển | Chậm khi model lớn | Nhanh, tự động generate |
| Khả năng sai sót | Cao (viết tay) | Thấp (tự động) |
| Nested JSON | Phải xử lý thủ công | Hỗ trợ tự động |
| Bảo trì | Khó (sửa model → sửa fromJson/toJson) | Dễ (chỉ cần re-generate) |
| Phù hợp với | Dự án nhỏ, ít model | Dự án lớn, nhiều model |

---

## Phần 4: Lập Trình Bất Đồng Bộ (Asynchronous) với Future

### 4.1. Tại sao cần bất đồng bộ?

Trong Flutter, UI chạy trên **main thread** (UI thread). Nếu thực hiện các tác vụ nặng (network request, đọc file) trên main thread, ứng dụng sẽ bị **đóng băng** (freeze), không phản hồi thao tác người dùng.

```
❌ Đồng bộ (Synchronous):
Main Thread: [UI] → [Network 3s đợi...] → [UI tiếp tục]
                     ↑ UI bị đóng băng!

✅ Bất đồng bộ (Asynchronous):
Main Thread: [UI] → [UI tiếp tục bình thường] → [Cập nhật UI]
Background:         [Network 3s...........] ──▶ Trả kết quả ↑
```

### 4.2. Future trong Dart

**`Future<T>`** đại diện cho một giá trị sẽ có trong tương lai. Một Future có 3 trạng thái:

```
┌──────────────┐     ┌──────────────┐
│   Uncompleted │────▶│  Completed   │
│   (Đang chờ)  │     │  with value  │ ← Thành công
└──────────────┘     └──────────────┘
       │
       │              ┌──────────────┐
       └─────────────▶│  Completed   │ ← Thất bại
                      │  with error  │
                      └──────────────┘
```

#### Sử dụng async/await

```dart
// Hàm trả về Future
Future<String> fetchUserName() async {
  // await: Đợi cho đến khi Future hoàn thành
  final response = await dio.get('/user/1');
  return response.data['name'];
}

// Gọi hàm
void loadUser() async {
  try {
    String name = await fetchUserName();
    print('User: $name');
  } catch (e) {
    print('Error: $e');
  }
}
```

#### Sử dụng .then() và .catchError()

```dart
fetchUserName()
  .then((name) => print('User: $name'))
  .catchError((error) => print('Error: $error'))
  .whenComplete(() => print('Done'));
```

### 4.3. FutureBuilder trong Flutter

**FutureBuilder** là widget giúp xây dựng UI dựa trên trạng thái của một Future.

```dart
class PostListScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return FutureBuilder<List<Post>>(
      future: fetchPosts(),
      builder: (context, snapshot) {
        // Đang loading
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const Center(child: CircularProgressIndicator());
        }
        
        // Có lỗi
        if (snapshot.hasError) {
          return Center(child: Text('Lỗi: ${snapshot.error}'));
        }
        
        // Có dữ liệu
        if (snapshot.hasData) {
          final posts = snapshot.data!;
          return ListView.builder(
            itemCount: posts.length,
            itemBuilder: (context, index) {
              return ListTile(
                title: Text(posts[index].title),
                subtitle: Text(posts[index].body),
              );
            },
          );
        }
        
        return const Center(child: Text('Không có dữ liệu'));
      },
    );
  }
}
```

### 4.4. So sánh với React Native / JavaScript

| Khái niệm | Flutter/Dart | React Native/JavaScript |
|---|---|---|
| Kiểu bất đồng bộ | `Future<T>` | `Promise<T>` |
| Chờ kết quả | `await` | `await` |
| Đánh dấu hàm async | `async` | `async` |
| Xử lý lỗi | `try/catch` | `try/catch` |
| Callback | `.then()` | `.then()` |
| Chạy song song | `Future.wait()` | `Promise.all()` |
| Widget hiển thị | `FutureBuilder` | `useEffect + useState` |

---

## Phần 5: Xử Lý Lỗi Mạng & HTTP Status Codes

### 5.1. Các loại lỗi mạng phổ biến

```dart
Future<List<Post>> fetchPostsSafe() async {
  try {
    final response = await dio.get('/posts');
    return (response.data as List).map((json) => Post.fromJson(json)).toList();
  } on DioException catch (e) {
    switch (e.type) {
      case DioExceptionType.connectionTimeout:
        throw Exception('Kết nối quá chậm. Vui lòng thử lại.');
      case DioExceptionType.sendTimeout:
        throw Exception('Gửi dữ liệu quá chậm.');
      case DioExceptionType.receiveTimeout:
        throw Exception('Nhận dữ liệu quá chậm.');
      case DioExceptionType.badResponse:
        _handleBadResponse(e.response!);
        break;
      case DioExceptionType.cancel:
        throw Exception('Request đã bị hủy.');
      case DioExceptionType.connectionError:
        throw Exception('Không có kết nối mạng.');
      default:
        throw Exception('Lỗi không xác định: ${e.message}');
    }
    throw Exception('Lỗi không xác định');
  }
}

void _handleBadResponse(Response response) {
  switch (response.statusCode) {
    case 400:
      throw Exception('Dữ liệu gửi không hợp lệ');
    case 401:
      throw Exception('Phiên đăng nhập đã hết hạn');
    case 403:
      throw Exception('Bạn không có quyền truy cập');
    case 404:
      throw Exception('Không tìm thấy dữ liệu');
    case 500:
      throw Exception('Lỗi máy chủ. Vui lòng thử lại sau');
    default:
      throw Exception('Lỗi: ${response.statusCode}');
  }
}
```

### 5.2. Retry Logic

```dart
class RetryInterceptor extends Interceptor {
  final int maxRetries;
  
  RetryInterceptor({this.maxRetries = 3});

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    if (_shouldRetry(err)) {
      for (int i = 0; i < maxRetries; i++) {
        try {
          print('⟳ Retry ${i + 1}/$maxRetries...');
          await Future.delayed(Duration(seconds: i + 1)); // Exponential backoff
          
          final response = await Dio().fetch(err.requestOptions);
          return handler.resolve(response);
        } catch (e) {
          if (i == maxRetries - 1) {
            return handler.next(err); // Hết lần retry
          }
        }
      }
    }
    handler.next(err);
  }

  bool _shouldRetry(DioException err) {
    return err.type == DioExceptionType.connectionTimeout ||
           err.type == DioExceptionType.connectionError ||
           (err.response?.statusCode ?? 0) >= 500;
  }
}
```

---

## Tài Liệu Tham Khảo

| # | Tên | Link |
|---|-----|------|
| 1 | Flutter - Fetch data from the internet | [docs.flutter.dev](https://docs.flutter.dev/cookbook/networking/fetch-data) |
| 2 | Flutter - JSON and serialization | [docs.flutter.dev](https://docs.flutter.dev/data-and-backend/json) |
| 3 | Dio - Pub.dev | [pub.dev/packages/dio](https://pub.dev/packages/dio) |
| 4 | shared_preferences - Pub.dev | [pub.dev/packages/shared_preferences](https://pub.dev/packages/shared_preferences) |
| 5 | json_serializable - Pub.dev | [pub.dev/packages/json_serializable](https://pub.dev/packages/json_serializable) |
| 6 | JSONPlaceholder - Free Fake API | [jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com/) |

---

> 📝 **Ghi chú:** Tài liệu này là kiến thức nền tảng cho Buổi 4. Sinh viên cần đọc kỹ và thực hành từng phần trước khi đến lớp.
