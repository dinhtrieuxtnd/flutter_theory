# Buổi 6 - Lý Thuyết: Database Cục Bộ (SQLite / Hive / Isar)

---

## 📚 Mục Lục

1. [Giới thiệu về Local Database](#1-giới-thiệu-về-local-database)
2. [Shared Preferences vs Database](#2-shared-preferences-vs-database)
3. [SQLite (sqflite)](#3-sqlite-sqflite)
4. [Hive](#4-hive)
5. [Isar Database](#5-isar-database)
6. [So sánh tổng hợp: SQLite vs Hive vs Isar](#6-so-sánh-tổng-hợp-sqlite-vs-hive-vs-isar)
7. [CRUD với Isar - Chi tiết](#7-crud-với-isar---chi-tiết)
8. [Isar Queries & Indexes](#8-isar-queries--indexes)
9. [Isar Links (Quan hệ dữ liệu)](#9-isar-links-quan-hệ-dữ-liệu)
10. [Reactive Queries (Watchers)](#10-reactive-queries-watchers)
11. [Khi nào chọn Database nào?](#11-khi-nào-chọn-database-nào)
12. [Tổng kết](#12-tổng-kết)

---

## 1. Giới thiệu về Local Database

### 1.1 Tại sao cần Local Database?

Trong phát triển ứng dụng di động, dữ liệu cần được lưu trữ cục bộ (trên thiết bị) trong nhiều trường hợp:

| Kịch bản | Giải thích |
|-----------|-----------|
| **Offline-first** | Ứng dụng cần hoạt động khi không có internet |
| **Cache dữ liệu** | Giảm số lần gọi API, tăng tốc độ tải |
| **Dữ liệu phức tạp** | Lưu trữ danh sách, quan hệ giữa các entity |
| **Tìm kiếm & lọc** | Query dữ liệu nhanh mà không cần gọi server |
| **Bảo mật** | Dữ liệu nhạy cảm (token, thông tin cá nhân) lưu tại chỗ |

### 1.2 Local Storage trong Flutter - Tổng quan

```
┌─────────────────────────────────────────────────────────────────┐
│                   Local Storage trong Flutter                    │
│                                                                 │
│  ┌─────────────────────┐  ┌──────────────────────────────────┐  │
│  │  Shared Preferences │  │        Database                  │  │
│  │  (Key-Value đơn giản)│  │                                  │  │
│  │                     │  │  ┌────────┐ ┌─────┐ ┌──────┐    │  │
│  │  • Settings         │  │  │ SQLite │ │Hive │ │ Isar │    │  │
│  │  • Theme mode       │  │  │ (SQL)  │ │(K-V)│ │(NoSQL)│   │  │
│  │  • Token            │  │  └────────┘ └─────┘ └──────┘    │  │
│  │  • Language         │  │                                  │  │
│  └─────────────────────┘  └──────────────────────────────────┘  │
│                                                                 │
│  Đơn giản ◄──────────────────────────────────────► Phức tạp     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Shared Preferences vs Database

### 2.1 Khi nào dùng Shared Preferences?

**Shared Preferences** phù hợp cho dữ liệu **đơn giản, nhỏ gọn, dạng key-value**:

```dart
// ✅ PHÙ HỢP - Shared Preferences
await prefs.setBool('isDarkMode', true);        // Cấu hình giao diện
await prefs.setString('language', 'vi');         // Ngôn ngữ
await prefs.setString('token', 'abc123');        // Token đăng nhập
await prefs.setInt('loginCount', 5);             // Đếm số lần đăng nhập
```

### 2.2 Khi nào cần Database?

**Database** cần thiết khi dữ liệu **phức tạp, có quan hệ, cần truy vấn**:

```dart
// ❌ KHÔNG PHÙ HỢP với Shared Preferences
// → Cần dùng Database

// Danh sách công việc (To-do list)
// Danh bạ liên hệ  
// Lịch sử chat messages
// Sản phẩm trong giỏ hàng
// Ghi chú với nhiều trường dữ liệu
```

### 2.3 Bảng so sánh nhanh

| Tiêu chí | Shared Preferences | Database |
|----------|-------------------|----------|
| **Kiểu dữ liệu** | String, int, bool, double, List\<String\> | Object phức tạp, quan hệ |
| **Số lượng bản ghi** | Ít (< 100) | Nhiều (hàng nghìn+) |
| **Truy vấn** | Chỉ get theo key | Search, filter, sort, join |
| **Cấu trúc** | Flat (phẳng) | Structured (có schema) |
| **Use case** | Settings, token, flags | Danh sách, lịch sử, cache |
| **Tốc độ** | Rất nhanh cho đọc đơn | Nhanh cho truy vấn phức tạp |

> 💡 **Quy tắc:** Nếu dữ liệu của bạn có thể biểu diễn bằng một `Map<String, dynamic>` đơn giản → dùng Shared Preferences. Nếu cần `List<Object>` với tìm kiếm/lọc → dùng Database.

---

## 3. SQLite (sqflite)

### 3.1 SQLite là gì?

**SQLite** là cơ sở dữ liệu **quan hệ (SQL)** nhẹ nhất thế giới, chạy trực tiếp trên thiết bị mà không cần server riêng. Trong Flutter, chúng ta sử dụng package `sqflite`.

### 3.2 Đặc điểm chính

| Đặc điểm | Mô tả |
|-----------|--------|
| **Loại** | SQL - Cơ sở dữ liệu quan hệ |
| **Lưu trữ** | Tables (bảng) với rows (dòng) và columns (cột) |
| **Truy vấn** | SQL (SELECT, INSERT, UPDATE, DELETE, JOIN) |
| **Ưu điểm** | Quan hệ dữ liệu mạnh, ACID compliance, trưởng thành |
| **Nhược điểm** | Cần viết raw SQL, boilerplate code nhiều |
| **Platform** | Android, iOS, Desktop |
| **Package** | `sqflite` |

### 3.3 Ví dụ CRUD cơ bản với sqflite

```dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';

class DatabaseHelper {
  static Database? _database;

  // Khởi tạo database
  Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await _initDB();
    return _database!;
  }

  Future<Database> _initDB() async {
    String path = join(await getDatabasesPath(), 'todo.db');
    return await openDatabase(
      path,
      version: 1,
      onCreate: (db, version) async {
        await db.execute('''
          CREATE TABLE todos (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            description TEXT,
            isCompleted INTEGER DEFAULT 0
          )
        ''');
      },
    );
  }

  // CREATE - Thêm todo mới
  Future<int> insertTodo(Map<String, dynamic> todo) async {
    final db = await database;
    return await db.insert('todos', todo);
  }

  // READ - Đọc tất cả todos
  Future<List<Map<String, dynamic>>> getAllTodos() async {
    final db = await database;
    return await db.query('todos');
  }

  // UPDATE - Cập nhật todo
  Future<int> updateTodo(int id, Map<String, dynamic> todo) async {
    final db = await database;
    return await db.update('todos', todo, where: 'id = ?', whereArgs: [id]);
  }

  // DELETE - Xóa todo
  Future<int> deleteTodo(int id) async {
    final db = await database;
    return await db.delete('todos', where: 'id = ?', whereArgs: [id]);
  }
}
```

### 3.4 Ưu và nhược điểm

**✅ Ưu điểm:**
- Hỗ trợ quan hệ dữ liệu phức tạp (JOIN, Foreign Key)
- ACID compliance (tính toàn vẹn dữ liệu)
- Trưởng thành, cộng đồng lớn, tài liệu phong phú
- Phù hợp khi đã quen với SQL

**❌ Nhược điểm:**
- Cần viết raw SQL → dễ lỗi cú pháp
- Boilerplate code nhiều (tạo bảng, map Object ↔ Map)
- Chậm hơn so với Hive/Isar cho các thao tác đơn giản
- Không hỗ trợ Web

---

## 4. Hive

### 4.1 Hive là gì?

**Hive** là cơ sở dữ liệu **NoSQL dạng Key-Value**, viết hoàn toàn bằng Dart, cực kỳ nhanh và đơn giản. Dữ liệu được lưu trong các **Box** (tương tự bảng).

### 4.2 Đặc điểm chính

| Đặc điểm | Mô tả |
|-----------|--------|
| **Loại** | NoSQL - Key-Value Store |
| **Lưu trữ** | Box (hộp) chứa các cặp key-value |
| **Truy vấn** | Chỉ Get/Put theo key, không có query phức tạp |
| **Ưu điểm** | Cực nhanh, đơn giản, hỗ trợ Web |
| **Nhược điểm** | Không có truy vấn phức tạp, giới hạn với dữ liệu lớn |
| **Platform** | Android, iOS, Web, Desktop |
| **Package** | `hive`, `hive_flutter` |

### 4.3 Ví dụ cơ bản với Hive

```dart
import 'package:hive_flutter/hive_flutter.dart';

// 1. Khởi tạo Hive
await Hive.initFlutter();

// 2. Mở Box
var box = await Hive.openBox('settings');

// 3. CRUD Operations

// CREATE / UPDATE - Put dữ liệu
await box.put('username', 'Nguyễn Văn A');
await box.put('age', 22);
await box.put('isDarkMode', true);

// READ - Get dữ liệu
String name = box.get('username');        // 'Nguyễn Văn A'
int age = box.get('age', defaultValue: 0); // 22

// DELETE - Xóa dữ liệu
await box.delete('age');

// Đóng Box khi không dùng
await box.close();
```

### 4.4 Hive với Custom Object (TypeAdapter)

```dart
import 'package:hive/hive.dart';

part 'todo.g.dart'; // Generated file

@HiveType(typeId: 0)
class Todo extends HiveObject {
  @HiveField(0)
  late String title;

  @HiveField(1)
  late String? description;

  @HiveField(2)
  late bool isCompleted;
}

// Cần chạy: flutter pub run build_runner build
```

### 4.5 Ưu và nhược điểm

**✅ Ưu điểm:**
- Cực kỳ nhanh (đọc/ghi)
- API đơn giản, learning curve thấp
- Hỗ trợ Web và tất cả platform
- Lightweight, schema-less
- Hỗ trợ mã hóa (encryption)

**❌ Nhược điểm:**
- **Không có truy vấn phức tạp** (không filter, sort, search)
- Chỉ phù hợp dữ liệu đơn giản
- Chậm khi dữ liệu lớn và phức tạp
- Không hỗ trợ quan hệ dữ liệu (relationships)

---

## 5. Isar Database

### 5.1 Isar là gì?

**Isar** là cơ sở dữ liệu **NoSQL hướng đối tượng (Object-Oriented)**, được thiết kế riêng cho Flutter. Isar kết hợp **tốc độ của Hive** với **khả năng truy vấn mạnh mẽ** gần giống SQL, và được coi là sự kế thừa và phát triển từ Hive (cùng tác giả).

> 🌟 **Isar = Tốc độ của Hive + Truy vấn mạnh mẽ + Type Safety**

### 5.2 Đặc điểm chính

| Đặc điểm | Mô tả |
|-----------|--------|
| **Loại** | NoSQL - Object-Oriented Database |
| **Lưu trữ** | Collection (tương đương Table) chứa các Object |
| **Truy vấn** | Fluent API mạnh mẽ: filter, sort, index, full-text search |
| **Ưu điểm** | Cực nhanh, type-safe, reactive, auto migration |
| **Nhược điểm** | Mới hơn, community nhỏ hơn SQLite |
| **Platform** | Android, iOS, macOS, Windows, Linux |
| **Package** | `isar`, `isar_flutter_libs`, `isar_generator` |

### 5.3 Kiến trúc Isar

```
┌─────────────────────────────────────────────────────┐
│                  Isar Database                       │
│                                                     │
│  ┌───────────────────┐  ┌───────────────────┐       │
│  │  Collection: Todo │  │ Collection: Tag   │       │
│  │  ┌─────────────┐  │  │  ┌─────────────┐  │      │
│  │  │ Object 1    │  │  │  │ Object 1    │  │      │
│  │  │ • id: 1     │  │  │  │ • id: 1     │  │      │
│  │  │ • title     │  │  │  │ • name      │  │      │
│  │  │ • isDone    │  │  │  └─────────────┘  │      │
│  │  └─────────────┘  │  │  ┌─────────────┐  │      │
│  │  ┌─────────────┐  │  │  │ Object 2    │  │      │
│  │  │ Object 2    │  │  │  └─────────────┘  │      │
│  │  └─────────────┘  │  └───────────────────┘      │
│  └───────────────────┘                              │
│                                                     │
│  ┌───────────────────────────────────────────┐      │
│  │  Features:                                 │      │
│  │  • Indexes (Composite, Multi-entry)       │      │
│  │  • Links (One-to-One, One-to-Many)        │      │
│  │  • Reactive Watchers                       │      │
│  │  • ACID Transactions                       │      │
│  │  • Full-text Search                        │      │
│  └───────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────┘
```

### 5.4 Các khái niệm cốt lõi

| Khái niệm | Tương đương SQL | Giải thích |
|-----------|-----------------|-----------|
| **Collection** | Table | Tập hợp các Object cùng loại |
| **Object** | Row | Một bản ghi dữ liệu |
| **Property** | Column | Thuộc tính của Object |
| **Id** | Primary Key | Định danh duy nhất (auto-increment) |
| **Index** | Index | Tăng tốc truy vấn |
| **Link** | Foreign Key / JOIN | Quan hệ giữa các Collection |
| **Query** | SELECT | Truy vấn dữ liệu |
| **Transaction** | Transaction | Đảm bảo tính toàn vẹn dữ liệu |

### 5.5 Cài đặt Isar

Thêm vào `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  isar: ^3.1.0+1
  isar_flutter_libs: ^3.1.0+1
  path_provider: ^2.1.0

dev_dependencies:
  isar_generator: ^3.1.0+1
  build_runner: ^2.4.0
```

Chạy lệnh cài đặt:

```bash
flutter pub get
```

### 5.6 Định nghĩa Collection (Model)

```dart
import 'package:isar/isar.dart';

part 'todo.g.dart'; // File sẽ được tạo tự động

@collection
class Todo {
  Id id = Isar.autoIncrement; // Id tự động tăng

  late String title;

  String? description; // Nullable - có thể null

  bool isCompleted = false;

  DateTime createdAt = DateTime.now();
}
```

> ⚠️ **Quan trọng:** Sau khi định nghĩa Collection, phải chạy lệnh build_runner để tạo file `.g.dart`:
> ```bash
> dart run build_runner build
> ```

### 5.7 Khởi tạo Isar

```dart
import 'package:isar/isar.dart';
import 'package:path_provider/path_provider.dart';
import 'models/todo.dart';

Future<Isar> initIsar() async {
  final dir = await getApplicationDocumentsDirectory();
  
  return await Isar.open(
    [TodoSchema], // Danh sách Schema của các Collection
    directory: dir.path,
  );
}
```

---

## 6. So sánh tổng hợp: SQLite vs Hive vs Isar

### 6.1 Bảng so sánh chi tiết

| Tiêu chí | SQLite (sqflite) | Hive | Isar |
|----------|-----------------|------|------|
| **Kiểu DB** | SQL (Quan hệ) | NoSQL (Key-Value) | NoSQL (Object-Oriented) |
| **Tốc độ đọc** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Tốc độ ghi** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Truy vấn phức tạp** | ⭐⭐⭐⭐⭐ (SQL) | ⭐ (Chỉ key) | ⭐⭐⭐⭐ (Fluent API) |
| **Quan hệ dữ liệu** | ⭐⭐⭐⭐⭐ (JOIN, FK) | ❌ | ⭐⭐⭐⭐ (Links) |
| **Type Safety** | ❌ (Raw SQL) | ⭐⭐ (Adapter) | ⭐⭐⭐⭐⭐ (Build-time) |
| **Learning Curve** | Trung bình (cần SQL) | Thấp | Thấp - Trung bình |
| **Boilerplate** | Nhiều | Ít | Ít (Code gen) |
| **Reactive** | ❌ | ⭐⭐ (ValueListenable) | ⭐⭐⭐⭐⭐ (Watchers) |
| **Full-text Search** | Giới hạn | ❌ | ✅ Có sẵn |
| **Web Support** | ❌ | ✅ | ❌ |
| **Encryption** | ✅ | ✅ | ❌ |
| **Package size** | Nhỏ | Nhỏ | ~1-1.5 MB |
| **Maturity** | Rất trưởng thành | Trưởng thành | Mới hơn |

### 6.2 Biểu đồ so sánh trực quan

```
Tốc độ:     SQLite ████████░░   Hive ██████████   Isar ██████████
Truy vấn:   SQLite ██████████   Hive ██░░░░░░░░   Isar ████████░░
Type-safe:  SQLite ████░░░░░░   Hive ████░░░░░░   Isar ██████████
Dễ học:     SQLite ██████░░░░   Hive ██████████   Isar ████████░░
Reactive:   SQLite ██░░░░░░░░   Hive ████░░░░░░   Isar ██████████
```

---

## 7. CRUD với Isar - Chi tiết

### 7.1 CREATE (Thêm dữ liệu)

```dart
// Thêm MỘT object
Future<void> addTodo(Isar isar, String title, String? description) async {
  final todo = Todo()
    ..title = title
    ..description = description
    ..isCompleted = false
    ..createdAt = DateTime.now();

  await isar.writeTxn(() async {
    await isar.todos.put(todo); // put() = insert hoặc update
  });

  print('Đã thêm todo: ${todo.title} (id: ${todo.id})');
}

// Thêm NHIỀU object cùng lúc
Future<void> addMultipleTodos(Isar isar, List<Todo> todos) async {
  await isar.writeTxn(() async {
    await isar.todos.putAll(todos); // Thêm hàng loạt
  });
}
```

> ⚠️ **Quan trọng:** Mọi thao tác **ghi** (insert, update, delete) đều phải nằm trong `writeTxn()` để đảm bảo tính toàn vẹn dữ liệu (ACID Transaction).

### 7.2 READ (Đọc dữ liệu)

```dart
// Đọc theo ID
Future<Todo?> getTodoById(Isar isar, int id) async {
  return await isar.todos.get(id);
}

// Đọc TẤT CẢ
Future<List<Todo>> getAllTodos(Isar isar) async {
  return await isar.todos.where().findAll();
}

// Đọc với điều kiện (Filter)
Future<List<Todo>> getCompletedTodos(Isar isar) async {
  return await isar.todos
      .filter()
      .isCompletedEqualTo(true) // Lọc các todo đã hoàn thành
      .findAll();
}

// Đọc với sắp xếp (Sort)
Future<List<Todo>> getTodosSortedByDate(Isar isar) async {
  return await isar.todos
      .where()
      .sortByCreatedAtDesc() // Sắp xếp mới nhất trước
      .findAll();
}

// Đếm số lượng
Future<int> countTodos(Isar isar) async {
  return await isar.todos.count();
}
```

### 7.3 UPDATE (Cập nhật dữ liệu)

```dart
// Cập nhật todo
Future<void> updateTodo(Isar isar, int id, {String? title, bool? isCompleted}) async {
  await isar.writeTxn(() async {
    final todo = await isar.todos.get(id);
    if (todo != null) {
      if (title != null) todo.title = title;
      if (isCompleted != null) todo.isCompleted = isCompleted;
      await isar.todos.put(todo); // put() với id đã có = update
    }
  });
}

// Toggle trạng thái hoàn thành
Future<void> toggleTodoStatus(Isar isar, int id) async {
  await isar.writeTxn(() async {
    final todo = await isar.todos.get(id);
    if (todo != null) {
      todo.isCompleted = !todo.isCompleted;
      await isar.todos.put(todo);
    }
  });
}
```

### 7.4 DELETE (Xóa dữ liệu)

```dart
// Xóa theo ID
Future<bool> deleteTodo(Isar isar, int id) async {
  bool success = false;
  await isar.writeTxn(() async {
    success = await isar.todos.delete(id);
  });
  return success;
}

// Xóa nhiều theo ID
Future<int> deleteMultipleTodos(Isar isar, List<int> ids) async {
  int count = 0;
  await isar.writeTxn(() async {
    count = await isar.todos.deleteAll(ids);
  });
  return count;
}

// Xóa tất cả
Future<void> clearAllTodos(Isar isar) async {
  await isar.writeTxn(() async {
    await isar.todos.clear();
  });
}
```

### 7.5 Tóm tắt CRUD

```
┌────────────────────────────────────────────────────────┐
│                    CRUD với Isar                        │
│                                                        │
│  CREATE:  isar.writeTxn(() => isar.todos.put(todo))    │
│  READ:    isar.todos.where().findAll()                 │
│           isar.todos.filter().isCompletedEqualTo(true) │
│           isar.todos.get(id)                           │
│  UPDATE:  isar.writeTxn(() => isar.todos.put(todo))    │
│           (put() với object có id = update)             │
│  DELETE:  isar.writeTxn(() => isar.todos.delete(id))   │
│                                                        │
│  ⚠️ Ghi nhớ: Mọi thao tác GHI phải trong writeTxn()  │
└────────────────────────────────────────────────────────┘
```

---

## 8. Isar Queries & Indexes

### 8.1 Where Clauses (Truy vấn nhanh với Index)

```dart
// Tìm todo theo title (cần đánh Index)
@collection
class Todo {
  Id id = Isar.autoIncrement;

  @Index() // Đánh index để tìm kiếm nhanh hơn
  late String title;

  @Index() // Index cho trường isCompleted
  bool isCompleted = false;

  @Index() // Index cho sắp xếp theo ngày
  DateTime createdAt = DateTime.now();
}
```

### 8.2 Filter - Lọc dữ liệu

Isar cung cấp **Fluent API** (API chuỗi) rất trực quan:

```dart
// Lọc theo nhiều điều kiện
Future<List<Todo>> searchTodos(Isar isar, String keyword) async {
  return await isar.todos
      .filter()
      .titleContains(keyword, caseSensitive: false)  // Tìm theo tiêu đề
      .and()
      .isCompletedEqualTo(false)                     // Chưa hoàn thành
      .sortByCreatedAtDesc()                          // Mới nhất trước
      .findAll();
}

// Lọc với OR
Future<List<Todo>> getImportantTodos(Isar isar) async {
  return await isar.todos
      .filter()
      .titleContains('quan trọng', caseSensitive: false)
      .or()
      .titleContains('gấp', caseSensitive: false)
      .findAll();
}

// Lọc theo khoảng thời gian
Future<List<Todo>> getTodosThisWeek(Isar isar) async {
  final now = DateTime.now();
  final weekAgo = now.subtract(Duration(days: 7));
  
  return await isar.todos
      .filter()
      .createdAtBetween(weekAgo, now)
      .findAll();
}
```

### 8.3 Các loại Filter có sẵn

| Kiểu dữ liệu | Các filter có sẵn |
|--------------|-------------------|
| **String** | `equalTo`, `contains`, `startsWith`, `endsWith`, `matches` (regex), `isEmpty` |
| **int/double** | `equalTo`, `greaterThan`, `lessThan`, `between` |
| **bool** | `equalTo` |
| **DateTime** | `equalTo`, `greaterThan`, `lessThan`, `between` |
| **List** | `elementEqualTo`, `lengthEqualTo`, `isEmpty` |

### 8.4 Composite Index (Index kết hợp)

```dart
@collection
class Todo {
  Id id = Isar.autoIncrement;

  late String title;
  bool isCompleted = false;
  DateTime createdAt = DateTime.now();

  // Index kết hợp: tìm kiếm nhanh theo isCompleted + createdAt
  @Index(composite: [CompositeIndex('createdAt')])
  bool get isCompletedIndex => isCompleted;
}
```

---

## 9. Isar Links (Quan hệ dữ liệu)

### 9.1 IsarLink - Quan hệ One-to-One / Many-to-One

```dart
@collection
class Todo {
  Id id = Isar.autoIncrement;
  late String title;
  
  // Quan hệ Many-to-One: Nhiều Todo thuộc 1 Category
  final category = IsarLink<Category>();
}

@collection
class Category {
  Id id = Isar.autoIncrement;
  late String name;
  late String color;
  
  // Quan hệ ngược (backlink)
  @Backlink(to: 'category')
  final todos = IsarLinks<Todo>();
}
```

### 9.2 IsarLinks - Quan hệ Many-to-Many

```dart
@collection
class Todo {
  Id id = Isar.autoIncrement;
  late String title;
  
  // Quan hệ Many-to-Many: Mỗi Todo có nhiều Tag, mỗi Tag có nhiều Todo
  final tags = IsarLinks<Tag>();
}

@collection
class Tag {
  Id id = Isar.autoIncrement;
  late String name;
  
  @Backlink(to: 'tags')
  final todos = IsarLinks<Todo>();
}
```

### 9.3 Sử dụng Links

```dart
// Gán category cho todo
Future<void> setTodoCategory(Isar isar, int todoId, int categoryId) async {
  await isar.writeTxn(() async {
    final todo = await isar.todos.get(todoId);
    final category = await isar.categorys.get(categoryId);
    
    if (todo != null && category != null) {
      todo.category.value = category;
      await todo.category.save();
    }
  });
}

// Lấy tất cả todo của một category
Future<List<Todo>> getTodosByCategory(Isar isar, int categoryId) async {
  final category = await isar.categorys.get(categoryId);
  if (category != null) {
    await category.todos.load(); // Load các todo liên quan
    return category.todos.toList();
  }
  return [];
}
```

---

## 10. Reactive Queries (Watchers)

### 10.1 Tại sao cần Reactive?

Trong ứng dụng Flutter, khi dữ liệu trong database thay đổi, giao diện cần được cập nhật tự động. Isar hỗ trợ **Reactive Queries** thông qua `watch()`.

### 10.2 Watch Collection

```dart
// Lắng nghe MỌI thay đổi trong collection
Stream<void> watchTodos(Isar isar) {
  return isar.todos.watchLazy();
}

// Lắng nghe thay đổi và nhận dữ liệu mới
Stream<List<Todo>> watchAllTodos(Isar isar) {
  return isar.todos
      .where()
      .watch(fireImmediately: true); // Phát dữ liệu ngay lập tức
}

// Lắng nghe chỉ các todo chưa hoàn thành
Stream<List<Todo>> watchPendingTodos(Isar isar) {
  return isar.todos
      .filter()
      .isCompletedEqualTo(false)
      .watch(fireImmediately: true);
}
```

### 10.3 Sử dụng với StreamBuilder

```dart
StreamBuilder<List<Todo>>(
  stream: isar.todos.where().watch(fireImmediately: true),
  builder: (context, snapshot) {
    if (!snapshot.hasData) {
      return CircularProgressIndicator();
    }
    
    final todos = snapshot.data!;
    return ListView.builder(
      itemCount: todos.length,
      itemBuilder: (context, index) {
        return ListTile(
          title: Text(todos[index].title),
          trailing: Checkbox(
            value: todos[index].isCompleted,
            onChanged: (_) => toggleTodoStatus(isar, todos[index].id),
          ),
        );
      },
    );
  },
)
```

> 💡 **Ưu điểm lớn:** Khi dữ liệu thay đổi (thêm/sửa/xóa), `StreamBuilder` tự động rebuild UI mà **không cần gọi `setState()`** thủ công.

---

## 11. Khi nào chọn Database nào?

### 11.1 Sơ đồ quyết định

```
                    Bắt đầu
                      │
              ┌───────▼───────┐
              │ Dữ liệu đơn  │
              │ giản? (key-   │ ──── CÓ ──→ Shared Preferences
              │ value, ít)    │
              └───────┬───────┘
                      │ KHÔNG
              ┌───────▼───────┐
              │  Cần hỗ trợ  │
              │   Web?       │ ──── CÓ ──→ Hive
              └───────┬───────┘
                      │ KHÔNG
              ┌───────▼───────┐
              │ Cần quan hệ  │
              │ dữ liệu phức │
              │ tạp (JOIN)?  │ ──── CÓ ──→ SQLite (sqflite)
              └───────┬───────┘
                      │ KHÔNG
              ┌───────▼───────┐
              │ Cần truy vấn │
              │ mạnh + tốc   │
              │ độ cao?      │ ──── CÓ ──→ Isar ⭐ (Khuyến nghị)
              └───────┬───────┘
                      │ KHÔNG
                      ▼
               Hive (đơn giản nhất)
```

### 11.2 Tóm tắt theo use case

| Use Case | Giải pháp khuyến nghị |
|----------|----------------------|
| Lưu settings, theme, token | **Shared Preferences** |
| Cache dữ liệu đơn giản | **Hive** |
| Ứng dụng cần Web support | **Hive** |
| Dữ liệu có quan hệ phức tạp (ERP, CRM) | **SQLite** |
| App cần migration chuyên nghiệp | **SQLite** (hoặc Drift/Floor) |
| To-do list, ghi chú, bookmark | **Isar** ⭐ |
| Chat app (offline messages) | **Isar** ⭐ |
| E-commerce (giỏ hàng, lịch sử) | **Isar** ⭐ |
| Ứng dụng cần reactive UI | **Isar** ⭐ |

---

## 12. Tổng kết

### 12.1 Kiến thức cốt lõi cần nhớ

1. **Shared Preferences** = Key-Value đơn giản (settings, token)
2. **SQLite** = SQL quan hệ, trưởng thành, cần viết SQL
3. **Hive** = NoSQL Key-Value, cực nhanh, đơn giản, hỗ trợ Web
4. **Isar** = NoSQL Object-Oriented, nhanh + truy vấn mạnh, **khuyến nghị cho Flutter**

### 12.2 Quy trình sử dụng Isar

```
1. Thêm dependencies (isar, isar_flutter_libs, isar_generator, build_runner)
         │
2. Định nghĩa Collection (@collection class)
         │
3. Chạy build_runner (dart run build_runner build)
         │
4. Khởi tạo Isar (Isar.open([...Schema], directory: path))
         │
5. Thực hiện CRUD (trong writeTxn() cho ghi, query cho đọc)
         │
6. Sử dụng watch() cho reactive UI
```

### 12.3 Những lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|---------|
| `MissingPluginException` | Chưa thêm `isar_flutter_libs` | Thêm vào dependencies |
| `SchemaError` | Chưa chạy `build_runner` | Chạy `dart run build_runner build` |
| `WriteTxn not opened` | Ghi dữ liệu ngoài `writeTxn()` | Bọc trong `isar.writeTxn(() async {...})` |
| `Isar already open` | Mở Isar nhiều lần | Dùng Singleton pattern |
| File `.g.dart` không tìm thấy | Thiếu `part 'file.g.dart'` | Thêm directive `part` |

---

> 📖 **Tài liệu tham khảo:**
> - [Isar Database Documentation](https://isar.dev/)
> - [Flutter Persistence Guide](https://docs.flutter.dev/data-and-backend/storage)
> - [sqflite Package](https://pub.dev/packages/sqflite)
> - [Hive Package](https://pub.dev/packages/hive)
