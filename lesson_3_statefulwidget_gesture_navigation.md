# Buổi 3 - Lý Thuyết: Tương Tác Người Dùng & Navigation

---

## Mục Lục

1. [Phần 1: Xử Lý Gestures (Tương Tác Người Dùng)](#phần-1-xử-lý-gestures-tương-tác-người-dùng)
2. [Phần 2: Form Input & Validation](#phần-2-form-input--validation)
3. [Phần 3: Navigation - Điều Hướng Màn Hình](#phần-3-navigation---điều-hướng-màn-hình)
4. [Phần 4: Custom Widgets](#phần-4-custom-widgets)
5. [Tài Liệu Tham Khảo](#tài-liệu-tham-khảo)

---

## Phần 1: Xử Lý Gestures (Tương Tác Người Dùng)

### 1.1. Gestures là gì?

**Gestures** (cử chỉ) là các hành động tương tác của người dùng với màn hình cảm ứng, bao gồm:

- **Tap:** Chạm nhanh vào màn hình
- **Double Tap:** Chạm 2 lần liên tiếp
- **Long Press:** Chạm và giữ
- **Drag:** Kéo ngón tay trên màn hình
- **Swipe:** Vuốt nhanh theo một hướng
- **Pinch:** Thu/phóng bằng 2 ngón tay

### 1.2. GestureDetector

`GestureDetector` là widget cơ bản để bắt và xử lý các sự kiện tương tác.

#### Cú pháp cơ bản:

```dart
GestureDetector(
  onTap: () {
    print('Đã chạm vào widget');
  },
  child: Container(
    width: 200,
    height: 100,
    color: Colors.blue,
    child: Center(child: Text('Chạm vào đây')),
  ),
)
```

#### Các callbacks phổ biến:

| Callback | Mô tả | Tham số |
|----------|-------|---------|
| `onTap` | Khi người dùng chạm nhanh | `void Function()` |
| `onDoubleTap` | Khi người dùng chạm 2 lần | `void Function()` |
| `onLongPress` | Khi người dùng chạm và giữ | `void Function()` |
| `onPanUpdate` | Khi người dùng kéo ngón tay | `void Function(DragUpdateDetails)` |
| `onPanStart` | Khi bắt đầu kéo | `void Function(DragStartDetails)` |
| `onPanEnd` | Khi kết thúc kéo | `void Function(DragEndDetails)` |
| `onVerticalDragUpdate` | Khi kéo theo chiều dọc | `void Function(DragUpdateDetails)` |
| `onHorizontalDragUpdate` | Khi kéo theo chiều ngang | `void Function(DragUpdateDetails)` |

#### Ví dụ: Xử lý kéo thả

```dart
class DraggableBox extends StatefulWidget {
  @override
  _DraggableBoxState createState() => _DraggableBoxState();
}

class _DraggableBoxState extends State<DraggableBox> {
  double _x = 0;
  double _y = 0;

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onPanUpdate: (details) {
        setState(() {
          _x += details.delta.dx;
          _y += details.delta.dy;
        });
      },
      child: Transform.translate(
        offset: Offset(_x, _y),
        child: Container(
          width: 100,
          height: 100,
          color: Colors.red,
        ),
      ),
    );
  }
}
```

### 1.3. InkWell

`InkWell` là widget kế thừa từ `GestureDetector` nhưng có thêm **Material Design ripple effect** (hiệu ứng gợn sóng).

#### So sánh GestureDetector vs InkWell:

| Tiêu chí | GestureDetector | InkWell |
|----------|-----------------|---------|
| Hiệu ứng ripple | ❌ Không có | ✅ Có |
| Material Design | ❌ Không tuân theo | ✅ Tuân theo |
| Khi nào dùng? | Widget tùy chỉnh, không cần hiệu ứng | Nút bấm, danh sách, thẻ Material |

#### Ví dụ InkWell:

```dart
InkWell(
  onTap: () {
    print('Đã nhấn nút');
  },
  splashColor: Colors.blue.withOpacity(0.3),
  borderRadius: BorderRadius.circular(10),
  child: Container(
    padding: EdgeInsets.all(16),
    child: Text('Nhấn để xem hiệu ứng'),
  ),
)
```

> **💡 Best Practice:** Sử dụng `InkWell` khi muốn có hiệu ứng ripple Material Design. Sử dụng `GestureDetector` khi cần xử lý gestures phức tạp (drag, scale, rotate).

### 1.4. Các Widget Tương Tác Khác

#### a) ElevatedButton, TextButton, OutlinedButton

```dart
ElevatedButton(
  onPressed: () {
    print('Button pressed');
  },
  child: Text('Elevated Button'),
)

TextButton(
  onPressed: () {},
  child: Text('Text Button'),
)

OutlinedButton(
  onPressed: () {},
  child: Text('Outlined Button'),
)
```

#### b) IconButton

```dart
IconButton(
  icon: Icon(Icons.favorite),
  color: Colors.red,
  onPressed: () {
    print('Icon tapped');
  },
)
```

#### c) FloatingActionButton

```dart
FloatingActionButton(
  onPressed: () {
    print('FAB pressed');
  },
  child: Icon(Icons.add),
)
```

---

## Phần 2: Form Input & Validation

### 2.1. TextFormField

`TextFormField` là widget để nhập dữ liệu văn bản, có tích hợp sẵn validation.

#### Cú pháp cơ bản:

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: 'Email',
    hintText: 'Nhập email của bạn',
    prefixIcon: Icon(Icons.email),
    border: OutlineInputBorder(),
  ),
  keyboardType: TextInputType.emailAddress,
  validator: (value) {
    if (value == null || value.isEmpty) {
      return 'Vui lòng nhập email';
    }
    return null;
  },
)
```

#### Các thuộc tính quan trọng:

| Thuộc tính | Mô tả | Ví dụ |
|------------|-------|-------|
| `decoration` | Giao diện của field | `InputDecoration(...)` |
| `keyboardType` | Loại bàn phím | `TextInputType.number` |
| `obscureText` | Ẩn text (dùng cho mật khẩu) | `true` |
| `maxLength` | Độ dài tối đa | `10` |
| `validator` | Hàm kiểm tra dữ liệu | `(value) => ...` |
| `onSaved` | Callback khi lưu form | `(value) => _email = value` |
| `controller` | TextEditingController | `_emailController` |

### 2.2. Form & GlobalKey

`Form` là widget container để quản lý nhiều `TextFormField` và thực hiện validation tập trung.

#### Cách sử dụng:

```dart
class MyForm extends StatefulWidget {
  @override
  _MyFormState createState() => _MyFormState();
}

class _MyFormState extends State<MyForm> {
  final _formKey = GlobalKey<FormState>();
  String _email = '';
  String _password = '';

  void _submitForm() {
    if (_formKey.currentState!.validate()) {
      _formKey.currentState!.save();
      print('Email: $_email, Password: $_password');
      // Xử lý đăng nhập
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            decoration: InputDecoration(labelText: 'Email'),
            validator: (value) {
              if (value == null || value.isEmpty) {
                return 'Vui lòng nhập email';
              }
              if (!value.contains('@')) {
                return 'Email không hợp lệ';
              }
              return null;
            },
            onSaved: (value) => _email = value!,
          ),
          TextFormField(
            decoration: InputDecoration(labelText: 'Mật khẩu'),
            obscureText: true,
            validator: (value) {
              if (value == null || value.isEmpty) {
                return 'Vui lòng nhập mật khẩu';
              }
              if (value.length < 6) {
                return 'Mật khẩu phải có ít nhất 6 ký tự';
              }
              return null;
            },
            onSaved: (value) => _password = value!,
          ),
          SizedBox(height: 20),
          ElevatedButton(
            onPressed: _submitForm,
            child: Text('Đăng nhập'),
          ),
        ],
      ),
    );
  }
}
```

### 2.3. GlobalKey là gì?

`GlobalKey` là khóa toàn cục dùng để truy cập **State** của một widget từ bên ngoài.

```
┌────────────────────────┐
│   Parent Widget         │
│                        │
│  final _formKey =      │
│    GlobalKey<FormState>│
│                        │
│  ┌──────────────────┐  │
│  │   Form Widget     │  │
│  │   key: _formKey   │  │
│  │                  │  │
│  │  ┌────────────┐  │  │
│  │  │ TextFormField│◀──┼─── _formKey.currentState!.validate()
│  │  └────────────┘  │  │
│  │  ┌────────────┐  │  │
│  │  │ TextFormField│  │  │
│  │  └────────────┘  │  │
│  └──────────────────┘  │
└────────────────────────┘
```

#### Các phương thức của FormState:

- `validate()`: Gọi tất cả `validator` của các TextFormField và trả về `true` nếu tất cả đều hợp lệ
- `save()`: Gọi tất cả `onSaved` của các TextFormField
- `reset()`: Đặt lại form về trạng thái ban đầu

### 2.4. TextEditingController

`TextEditingController` dùng để **đọc và kiểm soát** giá trị của TextField.

```dart
class ControllerExample extends StatefulWidget {
  @override
  _ControllerExampleState createState() => _ControllerExampleState();
}

class _ControllerExampleState extends State<ControllerExample> {
  final _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    // Lắng nghe sự thay đổi
    _controller.addListener(() {
      print('Giá trị hiện tại: ${_controller.text}');
    });
  }

  @override
  void dispose() {
    _controller.dispose(); // Quan trọng: Phải dispose
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextField(
          controller: _controller,
          decoration: InputDecoration(labelText: 'Nhập tên'),
        ),
        ElevatedButton(
          onPressed: () {
            print('Tên đã nhập: ${_controller.text}');
            _controller.clear(); // Xóa nội dung
          },
          child: Text('Lấy giá trị'),
        ),
      ],
    );
  }
}
```

> **⚠️ Lưu ý:** Phải gọi `dispose()` để giải phóng bộ nhớ.

### 2.5. Các Pattern Validation Phổ Biến

```dart
// Email
String? validateEmail(String? value) {
  if (value == null || value.isEmpty) {
    return 'Vui lòng nhập email';
  }
  final emailRegex = RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$');
  if (!emailRegex.hasMatch(value)) {
    return 'Email không hợp lệ';
  }
  return null;
}

// Số điện thoại (10 số)
String? validatePhone(String? value) {
  if (value == null || value.isEmpty) {
    return 'Vui lòng nhập số điện thoại';
  }
  final phoneRegex = RegExp(r'^[0-9]{10}$');
  if (!phoneRegex.hasMatch(value)) {
    return 'Số điện thoại phải có 10 chữ số';
  }
  return null;
}

// Mật khẩu mạnh
String? validatePassword(String? value) {
  if (value == null || value.isEmpty) {
    return 'Vui lòng nhập mật khẩu';
  }
  if (value.length < 8) {
    return 'Mật khẩu phải có ít nhất 8 ký tự';
  }
  if (!value.contains(RegExp(r'[A-Z]'))) {
    return 'Mật khẩu phải có ít nhất 1 chữ hoa';
  }
  if (!value.contains(RegExp(r'[0-9]'))) {
    return 'Mật khẩu phải có ít nhất 1 chữ số';
  }
  return null;
}
```

---

## Phần 3: Navigation - Điều Hướng Màn Hình

### 3.1. Tại sao cần Navigation?

Trong ứng dụng di động, người dùng thường **chuyển đổi giữa nhiều màn hình** (screens/pages). Navigation giúp:

- Tổ chức ứng dụng thành nhiều màn hình độc lập
- Quản lý lịch sử điều hướng (back stack)
- Truyền dữ liệu giữa các màn hình

### 3.2. Navigator 1.0 (Imperative Navigation)

#### a) Push - Chuyển đến màn hình mới

```dart
// Từ màn hình A
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => ScreenB(),
  ),
);
```

Minh họa:

```
Stack Navigation:
┌───────────────┐
│   Screen B    │ ← Màn hình hiện tại
├───────────────┤
│   Screen A    │
└───────────────┘
```

#### b) Pop - Quay lại màn hình trước

```dart
// Từ màn hình B
Navigator.pop(context);
```

Sau khi pop:

```
Stack Navigation:
┌───────────────┐
│   Screen A    │ ← Màn hình hiện tại
└───────────────┘
```

#### c) Truyền dữ liệu khi Push

```dart
// Màn hình A
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => ScreenB(
      username: 'NguyenVanA',
      age: 22,
    ),
  ),
);

// Màn hình B
class ScreenB extends StatelessWidget {
  final String username;
  final int age;

  const ScreenB({
    required this.username,
    required this.age,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Screen B')),
      body: Center(
        child: Text('Xin chào $username, $age tuổi'),
      ),
    );
  }
}
```

#### d) Nhận dữ liệu khi Pop

```dart
// Màn hình A - Gửi và nhận dữ liệu
final result = await Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => ScreenB(),
  ),
);

if (result != null) {
  print('Kết quả từ Screen B: $result');
}

// Màn hình B - Trả về dữ liệu
Navigator.pop(context, 'Đã hoàn thành');
```

#### e) pushReplacement - Thay thế màn hình hiện tại

```dart
Navigator.pushReplacement(
  context,
  MaterialPageRoute(
    builder: (context) => ScreenC(),
  ),
);
```

Sau khi pushReplacement:

```
Stack Navigation (TRƯỚC):        Stack Navigation (SAU):
┌───────────────┐              ┌───────────────┐
│   Screen B    │              │   Screen C    │
├───────────────┤              ├───────────────┤
│   Screen A    │              │   Screen A    │
└───────────────┘              └───────────────┘
                               (Screen B bị xóa)
```

> **💡 Use case:** Sau khi đăng nhập thành công, thay thế màn hình đăng nhập bằng màn hình chính (không cho phép quay lại).

#### f) pushNamedAndRemoveUntil - Xóa toàn bộ stack

```dart
Navigator.pushNamedAndRemoveUntil(
  context,
  '/home',
  (route) => false, // Xóa tất cả
);
```

### 3.3. Named Routes

Thay vì tạo `MaterialPageRoute` mỗi lần push, có thể định nghĩa routes tập trung.

#### Bước 1: Định nghĩa routes trong MaterialApp

```dart
MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => HomeScreen(),
    '/login': (context) => LoginScreen(),
    '/profile': (context) => ProfileScreen(),
    '/settings': (context) => SettingsScreen(),
  },
)
```

#### Bước 2: Sử dụng pushNamed

```dart
// Chuyển đến màn hình login
Navigator.pushNamed(context, '/login');

// Thay thế bằng màn hình profile
Navigator.pushReplacementNamed(context, '/profile');
```

#### Truyền dữ liệu với Named Routes

```dart
// Push với arguments
Navigator.pushNamed(
  context,
  '/profile',
  arguments: {
    'username': 'NguyenVanA',
    'age': 22,
  },
);

// Nhận arguments trong ProfileScreen
class ProfileScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final args = ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
    final username = args['username'];
    final age = args['age'];

    return Scaffold(
      appBar: AppBar(title: Text('Profile')),
      body: Center(child: Text('$username, $age tuổi')),
    );
  }
}
```

### 3.4. Navigator 2.0 (Declarative Navigation)

Navigator 2.0 sử dụng **declarative approach** (khai báo trạng thái) thay vì imperative (gọi lệnh).

#### Tại sao cần Navigator 2.0?

- **Deep linking:** Hỗ trợ mở ứng dụng từ URL
- **Web support:** URL trên web tương ứng với từng màn hình
- **State management:** Tích hợp tốt hơn với các state management patterns
- **Restore state:** Khôi phục trạng thái navigation khi ứng dụng bị kill

#### Khái niệm cơ bản:

```
Imperative (Navigator 1.0):
  Navigator.push(...) → Thay đổi UI

Declarative (Navigator 2.0):
  Thay đổi State → UI tự động cập nhật
```

### 3.5. GoRouter - Thư viện phổ biến cho Navigator 2.0

`GoRouter` là package giúp đơn giản hóa việc sử dụng Navigator 2.0.

#### Cài đặt:

```yaml
dependencies:
  go_router: ^17.2.1
```

#### Ví dụ cơ bản:

```dart
import 'package:go_router/go_router.dart';

final GoRouter _router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => HomeScreen(),
    ),
    GoRoute(
      path: '/login',
      builder: (context, state) => LoginScreen(),
    ),
    GoRoute(
      path: '/profile/:userId',
      builder: (context, state) {
        final userId = state.pathParameters['userId']!;
        return ProfileScreen(userId: userId);
      },
    ),
  ],
);

// Trong MaterialApp
MaterialApp.router(
  routerConfig: _router,
)
```

#### Sử dụng GoRouter:

```dart
// Push
context.push('/login');

// Replace
context.pushReplacement('/home');

// Pop
context.pop();

// Push với path parameters
context.push('/profile/123');

// Push với query parameters
context.push('/search?q=flutter');
```

#### Lợi ích của GoRouter:

- ✅ Syntax ngắn gọn hơn Navigator 1.0
- ✅ Hỗ trợ deep linking tự động
- ✅ Type-safe routing
- ✅ Hỗ trợ nested routes
- ✅ Redirect và guards (kiểm tra quyền truy cập)

---

## Phần 4: Custom Widgets

### 4.1. Tại sao cần Custom Widgets?

- **Tái sử dụng code:** Tránh lặp lại code
- **Dễ bảo trì:** Thay đổi một chỗ, áp dụng cho nhiều nơi
- **Tách biệt logic:** Mỗi widget có trách nhiệm riêng

### 4.2. Tạo StatelessWidget

```dart
class CustomButton extends StatelessWidget {
  final String text;
  final VoidCallback onPressed;
  final Color color;

  const CustomButton({
    Key? key,
    required this.text,
    required this.onPressed,
    this.color = Colors.blue,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed,
      style: ElevatedButton.styleFrom(
        backgroundColor: color,
        padding: EdgeInsets.symmetric(horizontal: 32, vertical: 16),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(10),
        ),
      ),
      child: Text(
        text,
        style: TextStyle(fontSize: 18),
      ),
    );
  }
}

// Sử dụng
CustomButton(
  text: 'Đăng nhập',
  onPressed: () {
    print('Button clicked');
  },
  color: Colors.green,
)
```

### 4.3. Tạo StatefulWidget

```dart
class CounterWidget extends StatefulWidget {
  final int initialValue;

  const CounterWidget({
    Key? key,
    this.initialValue = 0,
  }) : super(key: key);

  @override
  _CounterWidgetState createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  late int _counter;

  @override
  void initState() {
    super.initState();
    _counter = widget.initialValue;
  }

  void _increment() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Bộ đếm: $_counter', style: TextStyle(fontSize: 24)),
        SizedBox(height: 10),
        ElevatedButton(
          onPressed: _increment,
          child: Text('Tăng'),
        ),
      ],
    );
  }
}
```

### 4.4. Callback Pattern

Truyền hàm callback từ parent widget xuống child widget:

```dart
class ParentWidget extends StatefulWidget {
  @override
  _ParentWidgetState createState() => _ParentWidgetState();
}

class _ParentWidgetState extends State<ParentWidget> {
  String _message = '';

  void _updateMessage(String msg) {
    setState(() {
      _message = msg;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Message: $_message'),
        ChildWidget(onMessageChanged: _updateMessage),
      ],
    );
  }
}

class ChildWidget extends StatelessWidget {
  final Function(String) onMessageChanged;

  const ChildWidget({required this.onMessageChanged});

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () {
        onMessageChanged('Hello from Child!');
      },
      child: Text('Gửi message'),
    );
  }
}
```

---

## Tài Liệu Tham Khảo

| STT | Tài liệu | Link |
|-----|----------|------|
| 1 | Handling Taps and Gestures | https://docs.flutter.dev/ui/interactivity/gestures |
| 2 | Build a form with validation | https://docs.flutter.dev/cookbook/forms/validation |
| 3 | Navigation and routing | https://docs.flutter.dev/ui/navigation |
| 4 | GoRouter Documentation | https://pub.dev/packages/go_router |
| 5 | Material Design - Buttons | https://m3.material.io/components/buttons/overview |

---

**📌 Tóm Tắt:**

- **Gestures:** Sử dụng `GestureDetector` cho gestures tùy chỉnh, `InkWell` cho Material ripple effect
- **Forms:** Sử dụng `Form` + `GlobalKey` để validate tập trung, `TextEditingController` để kiểm soát input
- **Navigation:** Navigator 1.0 cho ứng dụng đơn giản, GoRouter cho ứng dụng phức tạp hoặc cần deep linking
- **Custom Widgets:** Tách code thành các widget nhỏ để tái sử dụng và dễ bảo trì
