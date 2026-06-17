# Buổi 5 - Lý Thuyết: Xử Lý Bất Đồng Bộ (Asynchronous) & Streams

---

## 📚 Mục Lục

1. [Giới thiệu về Lập trình Bất đồng bộ](#1-giới-thiệu-về-lập-trình-bất-đồng-bộ)
2. [Event Loop trong Dart](#2-event-loop-trong-dart)
3. [Future](#3-future)
4. [Async / Await](#4-async--await)
5. [Stream](#5-stream)
6. [FutureBuilder](#6-futurebuilder)
7. [StreamBuilder](#7-streambuilder)
8. [Error Handling trong Async](#8-error-handling-trong-async)
9. [Isolates (Nâng cao)](#9-isolates-nâng-cao)
10. [Tổng kết & So sánh](#10-tổng-kết--so-sánh)

---

## 1. Giới thiệu về Lập trình Bất đồng bộ

### 1.1 Đồng bộ (Synchronous) vs Bất đồng bộ (Asynchronous)

**Đồng bộ (Synchronous):**
- Các tác vụ được thực hiện **tuần tự**, từng cái một.
- Tác vụ sau phải **chờ** tác vụ trước hoàn thành mới bắt đầu.
- **Vấn đề:** Nếu một tác vụ tốn nhiều thời gian (gọi API, đọc file, truy vấn database), toàn bộ ứng dụng sẽ bị **đơ (freeze/block)**.

```dart
// Ví dụ đồng bộ - UI sẽ bị đơ
void fetchData() {
  print('Bắt đầu tải dữ liệu...');
  // Giả sử việc tải mất 5 giây
  var data = heavyComputation(); // Block tại đây
  print('Dữ liệu: $data');
  print('Tiếp tục công việc khác');
}
```

**Bất đồng bộ (Asynchronous):**
- Các tác vụ tốn thời gian được thực hiện **nền (background)**.
- Chương trình **không bị chặn**, tiếp tục thực hiện các tác vụ khác.
- Khi tác vụ nền hoàn thành, kết quả được **trả về qua callback** hoặc **await**.

```dart
// Ví dụ bất đồng bộ - UI mượt mà
Future<void> fetchData() async {
  print('Bắt đầu tải dữ liệu...');
  var data = await fetchFromAPI(); // Không block, chờ kết quả
  print('Dữ liệu: $data');
  print('Tiếp tục công việc khác');
}
```

### 1.2 Tại sao cần Async trong Mobile App?

Trong ứng dụng di động, **Main Thread (UI Thread)** chịu trách nhiệm:
- Vẽ giao diện (rendering UI)
- Xử lý tương tác người dùng (touch, scroll, tap)
- Chạy animations

> ⚠️ **Quy tắc vàng:** KHÔNG BAO GIỜ thực hiện tác vụ nặng trên Main Thread. Nếu Main Thread bị block > 16ms (60fps), người dùng sẽ cảm nhận được sự giật lag.

**Các tác vụ cần xử lý bất đồng bộ:**
| Tác vụ | Thời gian ước tính |
|--------|-------------------|
| Gọi API (HTTP request) | 100ms - vài giây |
| Đọc/ghi file | 10ms - 100ms |
| Truy vấn Database | 10ms - 500ms |
| Xử lý ảnh/video | 100ms - vài giây |
| Geolocation | 100ms - vài giây |

---

## 2. Event Loop trong Dart

### 2.1 Dart là ngôn ngữ Single-Threaded

Dart chạy trên **một thread duy nhất** (tương tự JavaScript). Vậy làm sao Dart có thể xử lý bất đồng bộ?

Câu trả lời: **Event Loop**.

### 2.2 Cơ chế hoạt động của Event Loop

```
┌─────────────────────────────────────┐
│           Event Loop                │
│                                     │
│  ┌─────────────────────────────┐    │
│  │    Microtask Queue          │    │  ← Ưu tiên cao nhất
│  │  (scheduleMicrotask, then)  │    │
│  └─────────────────────────────┘    │
│                                     │
│  ┌─────────────────────────────┐    │
│  │    Event Queue              │    │  ← Ưu tiên thấp hơn
│  │  (I/O, Timer, UI events,   │    │
│  │   Future callbacks)         │    │
│  └─────────────────────────────┘    │
│                                     │
└─────────────────────────────────────┘
```

**Quy trình hoạt động:**
1. Dart chạy hàm `main()` đầu tiên (Synchronous code).
2. Sau khi `main()` hoàn thành, Event Loop bắt đầu.
3. Event Loop kiểm tra **Microtask Queue** trước → xử lý hết.
4. Sau đó kiểm tra **Event Queue** → xử lý từng event.
5. Lặp lại bước 3-4 liên tục.

### 2.3 Ví dụ minh họa Event Loop

```dart
void main() {
  print('1. Main start');

  Future(() => print('4. Future (Event Queue)'));

  scheduleMicrotask(() => print('3. Microtask'));

  print('2. Main end');
}

// Output:
// 1. Main start
// 2. Main end
// 3. Microtask       ← Microtask được xử lý trước
// 4. Future           ← Event Queue được xử lý sau
```

---

## 3. Future

### 3.1 Future là gì?

`Future<T>` đại diện cho **một giá trị sẽ có trong tương lai**. Nó tương đương với `Promise` trong JavaScript.

**Ba trạng thái của Future:**

```
┌──────────┐     ┌──────────────┐     ┌──────────────────┐
│ Uncompleted │ ──→ │ Completed    │ hoặc │ Completed        │
│ (Pending)   │     │ with value   │     │ with error       │
└──────────┘     └──────────────┘     └──────────────────┘
```

- **Uncompleted (Pending):** Future đang chờ kết quả.
- **Completed with value:** Future hoàn thành thành công, trả về giá trị.
- **Completed with error:** Future hoàn thành với lỗi.

### 3.2 Tạo Future

```dart
// Cách 1: Hàm trả về Future
Future<String> fetchUserName() {
  return Future.delayed(
    Duration(seconds: 2),
    () => 'Nguyễn Văn A',
  );
}

// Cách 2: Future.value() - trả về giá trị ngay lập tức (wrapped trong Future)
Future<int> getAge() {
  return Future.value(25);
}

// Cách 3: Future.error() - trả về lỗi
Future<String> fetchError() {
  return Future.error('Không thể kết nối server');
}
```

### 3.3 Sử dụng Future với `.then()`, `.catchError()`, `.whenComplete()`

```dart
void main() {
  print('Bắt đầu...');

  fetchUserName()
      .then((name) {
        print('Tên: $name');              // Xử lý khi thành công
      })
      .catchError((error) {
        print('Lỗi: $error');             // Xử lý khi lỗi
      })
      .whenComplete(() {
        print('Hoàn tất (dù lỗi hay thành công)'); // Luôn chạy
      });

  print('Đang chờ kết quả...');
}

// Output:
// Bắt đầu...
// Đang chờ kết quả...    ← Không bị block!
// (sau 2 giây)
// Tên: Nguyễn Văn A
// Hoàn tất (dù lỗi hay thành công)
```

### 3.4 Chaining Futures (Xâu chuỗi)

```dart
Future<void> processOrder() {
  return validateOrder()
      .then((_) => calculateTotal())
      .then((total) => processPayment(total))
      .then((_) => sendConfirmation())
      .catchError((error) => handleError(error));
}
```

### 3.5 Xử lý nhiều Future đồng thời

```dart
// Future.wait - Chờ TẤT CẢ hoàn thành
Future<void> loadAllData() async {
  final results = await Future.wait([
    fetchUsers(),
    fetchProducts(),
    fetchOrders(),
  ]);
  // results[0] = users, results[1] = products, results[2] = orders
}

// Future.any - Lấy kết quả của Future NHANH NHẤT
Future<String> fetchFromFastestServer() {
  return Future.any([
    fetchFromServer1(),
    fetchFromServer2(),
    fetchFromServer3(),
  ]);
}
```

---

## 4. Async / Await

### 4.1 Cú pháp Async/Await

`async` và `await` là **syntactic sugar** giúp viết code bất đồng bộ trông giống code đồng bộ, dễ đọc và dễ bảo trì hơn.

```dart
// Quy tắc:
// 1. Đánh dấu hàm với `async` → hàm tự động trả về Future
// 2. Dùng `await` trước biểu thức Future → chờ kết quả
// 3. `await` CHỈ dùng trong hàm `async`

Future<String> getUserInfo() async {
  final name = await fetchUserName();     // Chờ lấy tên
  final age = await fetchUserAge();       // Chờ lấy tuổi
  return '$name - $age tuổi';
}
```

### 4.2 So sánh `.then()` vs `async/await`

```dart
// Cách 1: Dùng .then() - Chain callbacks
void loadData_then() {
  fetchUser()
      .then((user) => fetchPosts(user.id))
      .then((posts) => fetchComments(posts.first.id))
      .then((comments) {
        print('Comments: $comments');
      })
      .catchError((e) => print('Error: $e'));
}

// Cách 2: Dùng async/await - Đọc như code đồng bộ
Future<void> loadData_async() async {
  try {
    final user = await fetchUser();
    final posts = await fetchPosts(user.id);
    final comments = await fetchComments(posts.first.id);
    print('Comments: $comments');
  } catch (e) {
    print('Error: $e');
  }
}
```

> 💡 **Khuyến nghị:** Dùng `async/await` cho hầu hết các trường hợp vì code dễ đọc hơn. Dùng `.then()` khi cần chain đơn giản hoặc trong callback ngắn.

### 4.3 Lưu ý quan trọng

```dart
// ❌ SAI: Await tuần tự khi không cần thiết
Future<void> loadDataSlow() async {
  final users = await fetchUsers();       // 2 giây
  final products = await fetchProducts(); // 2 giây
  // Tổng: 4 giây (chạy tuần tự)
}

// ✅ ĐÚNG: Chạy song song khi các Future độc lập
Future<void> loadDataFast() async {
  final results = await Future.wait([
    fetchUsers(),
    fetchProducts(),
  ]);
  // Tổng: 2 giây (chạy song song)
}
```

---

## 5. Stream

### 5.1 Stream là gì?

Nếu `Future` đại diện cho **MỘT giá trị trong tương lai**, thì `Stream` đại diện cho **NHIỀU giá trị theo thời gian**.

```
Future<T>  →  Trả về 1 giá trị duy nhất
Stream<T>  →  Trả về nhiều giá trị liên tục theo thời gian

Timeline:
Future:  ──────────────────●  (1 giá trị)

Stream:  ──●────●────●────●────●──→  (nhiều giá trị, liên tục)
```

**Ví dụ thực tế của Stream:**
- Dữ liệu cảm biến (GPS, accelerometer)
- Chat messages (tin nhắn real-time)
- Stock prices (giá cổ phiếu)
- Download progress (tiến trình tải)
- WebSocket data
- Bộ đếm thời gian (Timer)

### 5.2 Tạo Stream

```dart
// Cách 1: Stream.periodic - Phát dữ liệu theo chu kỳ
Stream<int> countStream() {
  return Stream.periodic(
    Duration(seconds: 1),
    (count) => count, // 0, 1, 2, 3, ...
  );
}

// Cách 2: async* và yield - Tạo stream tùy chỉnh
Stream<int> numberStream() async* {
  for (int i = 1; i <= 5; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i; // Phát ra giá trị i
  }
}

// Cách 3: StreamController - Điều khiển stream thủ công
StreamController<String> controller = StreamController<String>();

// Thêm dữ liệu vào stream
controller.sink.add('Hello');
controller.sink.add('World');

// Đóng stream khi không dùng nữa
controller.close();
```

### 5.3 Lắng nghe Stream (Subscribe)

```dart
// Cách 1: listen()
final subscription = numberStream().listen(
  (data) => print('Data: $data'),         // onData
  onError: (error) => print('Error: $error'), // onError
  onDone: () => print('Stream đã kết thúc'),  // onDone
  cancelOnError: false,                        // Tiếp tục nghe dù có lỗi
);

// Hủy subscription (QUAN TRỌNG!)
subscription.cancel();

// Cách 2: await for (trong hàm async)
Future<void> processStream() async {
  await for (var value in numberStream()) {
    print('Received: $value');
  }
  print('Stream hoàn tất');
}
```

### 5.4 Single-subscription Stream vs Broadcast Stream

| Đặc điểm | Single-subscription | Broadcast |
|-----------|-------------------|-----------|
| Số listener | **Chỉ 1** listener | **Nhiều** listener |
| Dữ liệu | Giữ lại cho đến khi có listener | Phát cho tất cả listener hiện tại |
| Use case | Đọc file, HTTP response | UI events, WebSocket |
| Tạo | `StreamController()` | `StreamController.broadcast()` |

```dart
// Single-subscription Stream
final singleController = StreamController<int>();
singleController.stream.listen((data) => print('Listener 1: $data'));
// singleController.stream.listen(...); // ❌ LỖI! Chỉ 1 listener

// Broadcast Stream
final broadcastController = StreamController<int>.broadcast();
broadcastController.stream.listen((data) => print('Listener 1: $data'));
broadcastController.stream.listen((data) => print('Listener 2: $data')); // ✅ OK

// Chuyển đổi Single → Broadcast
final broadcastStream = singleController.stream.asBroadcastStream();
```

### 5.5 Stream Transformations (Biến đổi Stream)

```dart
Stream<int> numbers = Stream.fromIterable([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

// map - Biến đổi từng phần tử
numbers.map((n) => n * 2);
// Output: 2, 4, 6, 8, 10, 12, 14, 16, 18, 20

// where - Lọc phần tử
numbers.where((n) => n % 2 == 0);
// Output: 2, 4, 6, 8, 10

// take - Lấy N phần tử đầu tiên
numbers.take(3);
// Output: 1, 2, 3

// skip - Bỏ qua N phần tử đầu tiên
numbers.skip(7);
// Output: 8, 9, 10

// distinct - Loại bỏ trùng lặp
Stream.fromIterable([1, 1, 2, 2, 3]).distinct();
// Output: 1, 2, 3

// expand - Mở rộng mỗi phần tử thành nhiều phần tử
numbers.expand((n) => [n, n * 10]);
// Output: 1, 10, 2, 20, 3, 30, ...
```

### 5.6 Memory Leak & Hủy StreamSubscription

> ⚠️ **QUAN TRỌNG:** Luôn hủy `StreamSubscription` khi không còn cần thiết để tránh **rò rỉ bộ nhớ (Memory Leak)**.

```dart
class MyWidget extends StatefulWidget {
  @override
  _MyWidgetState createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  late StreamSubscription<int> _subscription;

  @override
  void initState() {
    super.initState();
    _subscription = myStream.listen((data) {
      setState(() {
        // Cập nhật UI
      });
    });
  }

  @override
  void dispose() {
    _subscription.cancel(); // ✅ HỦY subscription khi widget bị hủy
    super.dispose();
  }

  // ...
}
```

---

## 6. FutureBuilder

### 6.1 FutureBuilder là gì?

`FutureBuilder` là một widget giúp **xây dựng UI dựa trên trạng thái của một Future**. Nó tự động quản lý 3 trạng thái: **Loading**, **Data**, **Error**.

### 6.2 Cấu trúc FutureBuilder

```dart
FutureBuilder<T>(
  future: myFuture,           // Future cần theo dõi
  initialData: defaultValue,  // Giá trị ban đầu (tùy chọn)
  builder: (BuildContext context, AsyncSnapshot<T> snapshot) {
    // Xây dựng UI dựa trên snapshot
  },
)
```

### 6.3 AsyncSnapshot - 3 trạng thái

`AsyncSnapshot` chứa thông tin về trạng thái hiện tại của Future:

```dart
FutureBuilder<String>(
  future: fetchUserName(),
  builder: (context, snapshot) {
    // Trạng thái 1: Đang tải (Loading)
    if (snapshot.connectionState == ConnectionState.waiting) {
      return CircularProgressIndicator();
    }

    // Trạng thái 2: Có lỗi (Error)
    if (snapshot.hasError) {
      return Text('Lỗi: ${snapshot.error}');
    }

    // Trạng thái 3: Có dữ liệu (Data)
    if (snapshot.hasData) {
      return Text('Xin chào, ${snapshot.data}!');
    }

    // Mặc định
    return Text('Không có dữ liệu');
  },
)
```

### 6.4 ConnectionState

| Trạng thái | Ý nghĩa |
|-----------|---------|
| `ConnectionState.none` | Chưa kết nối đến Future nào |
| `ConnectionState.waiting` | Đang chờ Future hoàn thành |
| `ConnectionState.active` | Stream đang hoạt động (chỉ cho StreamBuilder) |
| `ConnectionState.done` | Future đã hoàn thành |

### 6.5 Ví dụ thực tế: Hiển thị danh sách từ API

```dart
class UserListScreen extends StatelessWidget {
  final Future<List<User>> _usersFuture = ApiService().fetchUsers();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Danh sách người dùng')),
      body: FutureBuilder<List<User>>(
        future: _usersFuture,
        builder: (context, snapshot) {
          // Loading state
          if (snapshot.connectionState == ConnectionState.waiting) {
            return Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  CircularProgressIndicator(),
                  SizedBox(height: 16),
                  Text('Đang tải dữ liệu...'),
                ],
              ),
            );
          }

          // Error state
          if (snapshot.hasError) {
            return Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Icon(Icons.error_outline, size: 60, color: Colors.red),
                  SizedBox(height: 16),
                  Text('Đã xảy ra lỗi: ${snapshot.error}'),
                  ElevatedButton(
                    onPressed: () {
                      // Retry logic
                    },
                    child: Text('Thử lại'),
                  ),
                ],
              ),
            );
          }

          // Success state
          final users = snapshot.data!;
          if (users.isEmpty) {
            return Center(child: Text('Không có người dùng'));
          }

          return ListView.builder(
            itemCount: users.length,
            itemBuilder: (context, index) {
              final user = users[index];
              return ListTile(
                leading: CircleAvatar(child: Text(user.name[0])),
                title: Text(user.name),
                subtitle: Text(user.email),
              );
            },
          );
        },
      ),
    );
  }
}
```

> ⚠️ **Lưu ý quan trọng:** Không tạo Future bên trong phương thức `build()`. Điều này sẽ khiến Future bị tạo lại mỗi lần widget rebuild, gây ra vòng lặp vô hạn.

```dart
// ❌ SAI: Tạo Future trong build()
@override
Widget build(BuildContext context) {
  return FutureBuilder(
    future: fetchData(), // Tạo mới mỗi lần build!
    builder: ...
  );
}

// ✅ ĐÚNG: Tạo Future một lần trong initState() hoặc biến instance
late final Future<Data> _dataFuture;

@override
void initState() {
  super.initState();
  _dataFuture = fetchData();
}

@override
Widget build(BuildContext context) {
  return FutureBuilder(
    future: _dataFuture, // Sử dụng Future đã tạo
    builder: ...
  );
}
```

---

## 7. StreamBuilder

### 7.1 StreamBuilder là gì?

`StreamBuilder` là widget tương tự `FutureBuilder`, nhưng thay vì theo dõi một `Future` (1 giá trị), nó theo dõi một `Stream` (nhiều giá trị liên tục).

### 7.2 Cấu trúc StreamBuilder

```dart
StreamBuilder<T>(
  stream: myStream,            // Stream cần theo dõi
  initialData: defaultValue,   // Giá trị ban đầu (tùy chọn)
  builder: (BuildContext context, AsyncSnapshot<T> snapshot) {
    // Xây dựng UI dựa trên snapshot
  },
)
```

### 7.3 Ví dụ: Đồng hồ đếm ngược

```dart
class CountdownTimer extends StatelessWidget {
  Stream<int> countdownStream(int start) async* {
    for (int i = start; i >= 0; i--) {
      yield i;
      await Future.delayed(Duration(seconds: 1));
    }
  }

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<int>(
      stream: countdownStream(10),
      initialData: 10,
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.done) {
          return Text(
            'Hết giờ! 🎉',
            style: TextStyle(fontSize: 48, color: Colors.red),
          );
        }

        return Text(
          '${snapshot.data}',
          style: TextStyle(fontSize: 72, fontWeight: FontWeight.bold),
        );
      },
    );
  }
}
```

### 7.4 Ví dụ: Giá cổ phiếu giả lập (Real-time)

```dart
class StockPriceWidget extends StatefulWidget {
  @override
  _StockPriceWidgetState createState() => _StockPriceWidgetState();
}

class _StockPriceWidgetState extends State<StockPriceWidget> {
  late Stream<double> _priceStream;

  Stream<double> _generateStockPrice() async* {
    double price = 150.0;
    final random = Random();
    while (true) {
      await Future.delayed(Duration(seconds: 1));
      // Giá thay đổi ngẫu nhiên ±5%
      price += (random.nextDouble() - 0.5) * 15;
      yield double.parse(price.toStringAsFixed(2));
    }
  }

  @override
  void initState() {
    super.initState();
    _priceStream = _generateStockPrice();
  }

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<double>(
      stream: _priceStream,
      initialData: 150.0,
      builder: (context, snapshot) {
        final price = snapshot.data!;
        final color = price >= 150 ? Colors.green : Colors.red;
        final icon = price >= 150 ? Icons.arrow_upward : Icons.arrow_downward;

        return Card(
          child: ListTile(
            leading: Icon(icon, color: color, size: 32),
            title: Text('AAPL'),
            subtitle: Text(
              '\$${price.toStringAsFixed(2)}',
              style: TextStyle(
                fontSize: 24,
                fontWeight: FontWeight.bold,
                color: color,
              ),
            ),
          ),
        );
      },
    );
  }
}
```

---

## 8. Error Handling trong Async

### 8.1 Try-Catch-Finally với Async/Await

```dart
Future<void> fetchData() async {
  try {
    final response = await http.get(Uri.parse('https://api.example.com/data'));

    if (response.statusCode == 200) {
      final data = jsonDecode(response.body);
      print('Success: $data');
    } else {
      throw HttpException('Server trả về lỗi: ${response.statusCode}');
    }
  } on SocketException {
    // Lỗi mạng (không có internet)
    print('Không có kết nối mạng');
  } on HttpException catch (e) {
    // Lỗi HTTP
    print('Lỗi HTTP: ${e.message}');
  } on FormatException {
    // Lỗi parse JSON
    print('Dữ liệu không hợp lệ');
  } catch (e) {
    // Bắt tất cả lỗi khác
    print('Lỗi không xác định: $e');
  } finally {
    // Luôn chạy (dọn dẹp tài nguyên)
    print('Request hoàn tất');
  }
}
```

### 8.2 Error Handling trong Stream

```dart
// Trong StreamController
final controller = StreamController<int>();
controller.sink.addError('Lỗi xảy ra!'); // Phát lỗi vào stream

// Trong async*
Stream<int> myStream() async* {
  for (int i = 0; i < 5; i++) {
    if (i == 3) {
      throw Exception('Lỗi tại i = 3');
    }
    yield i;
  }
}

// Xử lý lỗi khi listen
myStream().listen(
  (data) => print('Data: $data'),
  onError: (error) => print('Error: $error'),
  cancelOnError: false, // false = tiếp tục nghe, true = dừng
);

// Sử dụng handleError transform
myStream()
    .handleError((error) => print('Handled: $error'))
    .listen((data) => print('Data: $data'));
```

---

## 9. Isolates (Nâng cao)

### 9.1 Khi nào cần Isolates?

`async/await` giúp xử lý **I/O-bound tasks** (chờ network, file). Nhưng với **CPU-bound tasks** (xử lý ảnh, mã hóa, tính toán nặng), Event Loop vẫn bị block.

**Giải pháp:** Dùng `Isolate` - một thread riêng biệt có bộ nhớ riêng.

### 9.2 Sử dụng `compute()` (cách đơn giản nhất)

```dart
import 'package:flutter/foundation.dart';

// Hàm xử lý nặng (phải là top-level hoặc static)
List<int> heavySort(List<int> data) {
  data.sort(); // Giả sử danh sách rất lớn
  return data;
}

// Gọi trên Isolate riêng
Future<void> processData() async {
  final bigList = List.generate(1000000, (i) => Random().nextInt(1000000));
  final sorted = await compute(heavySort, bigList);
  print('Sorted ${sorted.length} items');
}
```

---

## 10. Tổng kết & So sánh

### Future vs Stream

| Tiêu chí | Future | Stream |
|----------|--------|--------|
| Số giá trị | **1** giá trị duy nhất | **Nhiều** giá trị liên tục |
| Hoàn thành | Tự động hoàn thành sau 1 lần | Có thể chạy mãi |
| Widget hỗ trợ | `FutureBuilder` | `StreamBuilder` |
| Use case | API call, đọc file | Real-time data, timer, WebSocket |
| Hủy | Không cần | **Phải hủy** StreamSubscription |

### FutureBuilder vs StreamBuilder

| Tiêu chí | FutureBuilder | StreamBuilder |
|----------|--------------|---------------|
| Dữ liệu | Nhận **1 lần** | Nhận **liên tục** |
| Rebuild | **1-2 lần** (loading → done) | **Nhiều lần** (mỗi khi có data mới) |
| ConnectionState | `waiting` → `done` | `waiting` → `active` → `done` |
| Lưu ý | Không tạo Future trong `build()` | Không tạo Stream trong `build()` |

### Sơ đồ quyết định

```
Bạn cần lấy bao nhiêu giá trị?
│
├── 1 giá trị duy nhất
│   ├── Xử lý I/O (API, file) → Future + async/await
│   └── Xử lý CPU nặng → Isolate + compute()
│
└── Nhiều giá trị liên tục
    ├── Dữ liệu có thời hạn → Stream (async* + yield)
    └── Dữ liệu real-time → StreamController + StreamBuilder
```

---

## 📖 Tài Liệu Tham Khảo

| # | Tài liệu | Link |
|---|----------|------|
| 1 | Asynchronous programming: Futures, async, await | [dart.dev](https://dart.dev/codelabs/async-await) |
| 2 | Streams in Dart | [dart.dev](https://dart.dev/tutorials/language/streams) |
| 3 | FutureBuilder class | [api.flutter.dev](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html) |
| 4 | StreamBuilder class | [api.flutter.dev](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html) |
| 5 | Dart Event Loop | [dart.dev](https://dart.dev/articles/archive/event-loop) |
| 6 | Isolates and Event Loops | [dart.dev](https://dart.dev/language/concurrency) |
