# Buổi 9 – Lý Thuyết: State Management với BLoC/Cubit (Enterprise Standard)

> **Môn học:** Advanced Cross-Platform Development  
> **Buổi:** 09  
> **Chủ đề:** BLoC / Cubit – Quản lý State theo chuẩn Enterprise  
> **Nhóm thuyết trình:** Nhóm 8

---

## Mục Lục

1. [Ôn Tập Nhanh: Tại Sao Cần State Management?](#1-ôn-tập-nhanh)
2. [Giới Thiệu BLoC Pattern](#2-giới-thiệu-bloc-pattern)
3. [Streams – Nền Tảng Của BLoC](#3-streams)
4. [Cubit – Phiên Bản Đơn Giản Hóa](#4-cubit)
5. [BLoC – Phiên Bản Đầy Đủ](#5-bloc)
6. [Các Widget Tương Tác: BlocProvider, BlocBuilder, BlocListener, BlocConsumer](#6-widget)
7. [So Sánh BLoC và Riverpod](#7-so-sánh-bloc-và-riverpod)
8. [Kiến Trúc Dự Án Enterprise với BLoC](#8-kiến-trúc-dự-án-enterprise-với-bloc)
9. [Tóm Tắt & Checklist](#9-tóm-tắt)

---

## 1. Ôn Tập Nhanh: Tại Sao Cần State Management?

Khi ứng dụng ngày càng phức tạp, dữ liệu (state) cần được chia sẻ giữa nhiều widget ở các tầng khác nhau. Nếu không có chiến lược quản lý state rõ ràng:

- **`setState()`** → Chỉ phù hợp cho state _cục bộ_ trong một widget.
- **Prop drilling** → Truyền data qua nhiều lớp widget → khó bảo trì.
- **Các giải pháp đã học:** Provider/ChangeNotifier (Buổi 07), Riverpod (Buổi 08).

**BLoC** là bước tiến tiếp theo, đặc biệt phổ biến trong các dự án **Enterprise** (quy mô lớn, nhiều người, cần kiểm thử chặt chẽ).

---

## 2. Giới Thiệu BLoC Pattern

### 2.1 BLoC là gì?

**BLoC** viết tắt của **Business Logic Component**, được google giới thiệu tại Google I/O 2018.

> **Triết lý cốt lõi:** Tách biệt hoàn toàn **Business Logic** khỏi **UI**. UI chỉ được phép:
> - **Gửi Events** vào BLoC.
> - **Nhận States** từ BLoC để render.

```
UI Layer                BLoC Layer              Data Layer
┌──────────┐  Events   ┌──────────┐  Queries  ┌──────────┐
│  Widget  │ ────────► │   BLoC   │ ─────────►│ Reposit. │
│          │  States   │          │  Results  │          │
│          │ ◄──────── │          │ ◄─────────│          │
└──────────┘           └──────────┘           └──────────┘
```

### 2.2 Lợi ích của BLoC

| Lợi ích | Giải thích |
|---|---|
| **Tách biệt rõ ràng** | UI không chứa business logic, dễ đọc và bảo trì |
| **Testability cao** | BLoC/Cubit không phụ thuộc UI → dễ viết Unit Test |
| **Predictable State** | State luôn là kết quả tất định của Events |
| **Scalable** | Phù hợp dự án lớn, nhiều developer cùng làm |
| **Reactive** | Dựa trên Streams → tự động cập nhật UI khi State thay đổi |

### 2.3 Cài Đặt Package

Thêm vào `pubspec.yaml`:

```yaml
dependencies:
  flutter_bloc: ^8.1.6
  bloc: ^8.1.4
  equatable: ^2.0.5  # Hỗ trợ so sánh State dễ dàng
```

Chạy:
```bash
flutter pub get
```

---

## 3. Streams – Nền Tảng Của BLoC

### 3.1 Stream là gì?

**Stream** là một chuỗi dữ liệu bất đồng bộ (asynchronous sequence of data). Hãy tưởng tượng Stream như một đường ống nước:
- **Source** (nguồn): nơi phát ra dữ liệu.
- **Sink** (đích): nơi nhận dữ liệu.
- **Subscriber** (người đăng ký nghe): nhận và xử lý dữ liệu khi có.

```dart
// Ví dụ đơn giản về Stream
Stream<int> countStream(int max) async* {
  for (int i = 0; i < max; i++) {
    yield i;           // Phát ra giá trị
    await Future.delayed(Duration(seconds: 1));
  }
}

// Lắng nghe Stream
void main() {
  countStream(5).listen((value) {
    print('Received: $value'); // In ra 0, 1, 2, 3, 4
  });
}
```

### 3.2 StreamController

```dart
import 'dart:async';

// Tạo StreamController
final controller = StreamController<String>();

// Lắng nghe
controller.stream.listen((data) {
  print('Got: $data');
});

// Phát dữ liệu
controller.sink.add('Hello');
controller.sink.add('World');

// Đóng khi xong
controller.close();
```

### 3.3 BLoC Sử Dụng Streams Như Thế Nào?

BLoC về cơ bản là một **StreamController** đặc biệt:
- **Input Stream (Events):** Widget gửi Events vào.
- **Output Stream (States):** Widget lắng nghe States từ đây để rebuild UI.

Thư viện `flutter_bloc` đã đóng gói toàn bộ cơ chế này, giúp code ngắn gọn và an toàn hơn.

---

## 4. Cubit – Phiên Bản Đơn Giản Hóa

### 4.1 Cubit là gì?

**Cubit** là phiên bản đơn giản hóa của BLoC. Thay vì dùng Events, Cubit cho phép gọi trực tiếp các **phương thức (methods)** để phát ra State mới.

```
Cubit:  UI ──[gọi hàm]──► Cubit ──[emit state]──► UI
BLoC:   UI ──[gửi event]──► BLoC ──[emit state]──► UI
```

### 4.2 Cấu trúc Cubit

```dart
// 1. Định nghĩa State
class CounterState {
  final int count;
  const CounterState(this.count);
}

// 2. Tạo Cubit
import 'package:flutter_bloc/flutter_bloc.dart';

class CounterCubit extends Cubit<CounterState> {
  // Khởi tạo với state ban đầu
  CounterCubit() : super(const CounterState(0));

  // Các phương thức thay đổi state
  void increment() => emit(CounterState(state.count + 1));
  void decrement() => emit(CounterState(state.count - 1));
  void reset() => emit(const CounterState(0));
}
```

### 4.3 Sử Dụng Equatable để Tối Ưu

Khi dùng class thông thường, Dart so sánh objects theo **tham chiếu** (reference). Điều này có thể khiến BlocBuilder rebuild dù State không thay đổi về giá trị. Dùng **Equatable** để so sánh theo **giá trị** (value):

```dart
import 'package:equatable/equatable.dart';

// State với Equatable
class CounterState extends Equatable {
  final int count;
  const CounterState(this.count);

  @override
  List<Object?> get props => [count]; // So sánh dựa trên 'count'
}
```

### 4.4 Quản Lý Vòng Đời Cubit

```dart
// Tạo và giải phóng thủ công
final cubit = CounterCubit();
cubit.increment();
print(cubit.state.count); // 1
cubit.close(); // Giải phóng tài nguyên (quan trọng!)
```

---

## 5. BLoC – Phiên Bản Đầy Đủ

### 5.1 Khi Nào Dùng BLoC Thay Vì Cubit?

| Tiêu chí | Cubit | BLoC |
|---|---|---|
| Độ phức tạp | Thấp | Cao hơn |
| Cách kích hoạt | Gọi hàm trực tiếp | Gửi Event |
| Traceability | Khó trace từng thay đổi | Dễ trace (mỗi Event → Log) |
| Testing | Dễ | Dễ hơn (test từng Event) |
| Use case | Forms đơn giản, toggle, counter | Auth flow, pagination, complex business logic |

**Nguyên tắc:** Bắt đầu với Cubit. Chuyển sang BLoC khi cần trace Events hoặc logic phức tạp.

### 5.2 Cấu Trúc BLoC: Events

```dart
import 'package:equatable/equatable.dart';

// Base Event (abstract)
abstract class AuthEvent extends Equatable {
  @override
  List<Object?> get props => [];
}

// Các Event cụ thể
class LoginRequested extends AuthEvent {
  final String email;
  final String password;

  const LoginRequested({required this.email, required this.password});

  @override
  List<Object?> get props => [email, password];
}

class LogoutRequested extends AuthEvent {}
```

### 5.3 Cấu Trúc BLoC: States

```dart
// Base State (abstract)
abstract class AuthState extends Equatable {
  @override
  List<Object?> get props => [];
}

// Các State cụ thể
class AuthInitial extends AuthState {}

class AuthLoading extends AuthState {}

class AuthSuccess extends AuthState {
  final String username;
  const AuthSuccess(this.username);

  @override
  List<Object?> get props => [username];
}

class AuthFailure extends AuthState {
  final String errorMessage;
  const AuthFailure(this.errorMessage);

  @override
  List<Object?> get props => [errorMessage];
}
```

### 5.4 Cấu Trúc BLoC: Logic

```dart
import 'package:flutter_bloc/flutter_bloc.dart';

class AuthBloc extends Bloc<AuthEvent, AuthState> {
  AuthBloc() : super(AuthInitial()) {
    // Đăng ký handler cho từng Event
    on<LoginRequested>(_onLoginRequested);
    on<LogoutRequested>(_onLogoutRequested);
  }

  // Handler cho LoginRequested event
  Future<void> _onLoginRequested(
    LoginRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading()); // Phát State Loading

    try {
      // Giả lập gọi API (thay bằng logic thực)
      await Future.delayed(const Duration(seconds: 2));

      if (event.email == 'admin@test.com' && event.password == '123456') {
        emit(AuthSuccess(event.email)); // Phát State thành công
      } else {
        emit(const AuthFailure('Email hoặc mật khẩu không đúng'));
      }
    } catch (e) {
      emit(AuthFailure(e.toString())); // Phát State lỗi
    }
  }

  Future<void> _onLogoutRequested(
    LogoutRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthInitial()); // Reset về trạng thái ban đầu
  }
}
```

### 5.5 Luồng Hoạt Động Đầy Đủ

```
User nhấn nút "Đăng nhập"
         │
         ▼
UI gửi Event: context.read<AuthBloc>().add(LoginRequested(...))
         │
         ▼
AuthBloc nhận Event → _onLoginRequested() được gọi
         │
         ▼
emit(AuthLoading()) → UI nhận State → Hiện CircularProgressIndicator
         │
         ▼  [Gọi API / validate...]
         │
    ┌────┴────┐
    ▼         ▼
Thành công   Thất bại
    │             │
emit(AuthSuccess)  emit(AuthFailure)
    │             │
UI hiển thị   UI hiển thị
HomePage      Thông báo lỗi
```

---

## 6. Các Widget Tương Tác

### 6.1 BlocProvider

`BlocProvider` cung cấp một BLoC/Cubit instance cho widget tree bên dưới (sử dụng InheritedWidget). Tương tự `ChangeNotifierProvider` trong Provider.

```dart
// Cung cấp một BLoC cho widget tree
BlocProvider(
  create: (context) => AuthBloc(),
  child: MyApp(),
)

// Cung cấp nhiều BLoC cùng lúc
MultiBlocProvider(
  providers: [
    BlocProvider(create: (context) => AuthBloc()),
    BlocProvider(create: (context) => CounterCubit()),
  ],
  child: MyApp(),
)
```

**Truy cập BLoC từ widget con:**

```dart
// Cách 1: context.read() - CHỈ để gửi Events/gọi hàm, KHÔNG rebuild UI
context.read<AuthBloc>().add(LoginRequested(...));

// Cách 2: context.watch() - Lắng nghe và rebuild UI khi State thay đổi
final state = context.watch<CounterCubit>().state;
```

### 6.2 BlocBuilder

`BlocBuilder` lắng nghe State và **rebuild UI** khi State thay đổi.

```dart
BlocBuilder<AuthBloc, AuthState>(
  // Tùy chọn: chỉ rebuild khi điều kiện thỏa mãn
  buildWhen: (previous, current) => previous != current,
  builder: (context, state) {
    if (state is AuthLoading) {
      return const CircularProgressIndicator();
    }
    if (state is AuthSuccess) {
      return Text('Xin chào, ${state.username}!');
    }
    if (state is AuthFailure) {
      return Text('Lỗi: ${state.errorMessage}',
          style: const TextStyle(color: Colors.red));
    }
    // AuthInitial
    return const LoginForm();
  },
)
```

### 6.3 BlocListener

`BlocListener` lắng nghe State nhưng **KHÔNG rebuild UI**. Dùng để thực hiện các **side effects** (tác vụ phụ) như:
- Hiển thị Snackbar / Dialog
- Điều hướng (Navigation)
- Phát âm thanh

```dart
BlocListener<AuthBloc, AuthState>(
  // Tùy chọn: chỉ trigger khi điều kiện thỏa mãn
  listenWhen: (previous, current) => current is AuthFailure,
  listener: (context, state) {
    if (state is AuthFailure) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text(state.errorMessage),
          backgroundColor: Colors.red,
        ),
      );
    }
    if (state is AuthSuccess) {
      Navigator.pushReplacementNamed(context, '/home');
    }
  },
  child: LoginForm(),
)
```

### 6.4 BlocConsumer

`BlocConsumer` kết hợp cả `BlocBuilder` và `BlocListener`.

```dart
BlocConsumer<AuthBloc, AuthState>(
  listenWhen: (previous, current) =>
      current is AuthSuccess || current is AuthFailure,
  listener: (context, state) {
    // Side effects: navigation, snackbar...
    if (state is AuthSuccess) {
      Navigator.pushReplacementNamed(context, '/home');
    }
    if (state is AuthFailure) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.errorMessage)),
      );
    }
  },
  buildWhen: (previous, current) =>
      current is AuthLoading || current is AuthInitial,
  builder: (context, state) {
    // Rebuild UI
    if (state is AuthLoading) {
      return const CircularProgressIndicator();
    }
    return const LoginForm();
  },
)
```

### 6.5 Tóm Tắt So Sánh Các Widget

| Widget | Rebuild UI | Side Effects | Khi nào dùng |
|---|---|---|---|
| `BlocBuilder` | ✅ | ❌ | Hiển thị UI theo State |
| `BlocListener` | ❌ | ✅ | Snackbar, Navigation, Dialog |
| `BlocConsumer` | ✅ | ✅ | Kết hợp cả hai |
| `context.watch()` | ✅ | ❌ | Đơn giản trong `build()` |
| `context.read()` | ❌ | ✅ | Gửi Event, gọi hàm |

---

## 7. So Sánh BLoC và Riverpod

| Tiêu chí | BLoC/Cubit | Riverpod |
|---|---|---|
| **Triết lý** | Event-driven, reactive | Function-driven, declarative |
| **Cú pháp** | Nhiều boilerplate hơn | Ngắn gọn hơn |
| **Testability** | Rất cao (BlocTest) | Cao (ProviderContainer) |
| **Learning Curve** | Cao hơn | Vừa phải |
| **Phổ biến trong** | Dự án lớn, Ngân hàng, Fintech | Startup, dự án vừa |
| **Code Generation** | Không bắt buộc | Riverpod Generator hỗ trợ |
| **DevTools** | BLoC Observer, Logging | Riverpod DevTools |
| **Community** | Rất lớn | Đang phát triển nhanh |

### Khi nào chọn BLoC?
- Dự án **Enterprise** quy mô lớn, nhiều developer cùng làm.
- Cần **audit trail** rõ ràng (trace từng Event được gửi).
- Team đã quen với BLoC hoặc Redux pattern.
- Cần viết **Unit Test** chặt chẽ cho business logic.

### Khi nào chọn Riverpod?
- Dự án **vừa và nhỏ**, cần phát triển nhanh.
- Muốn code **ngắn gọn** hơn, ít boilerplate.
- Team đã quen với Hooks hoặc functional programming.

---

## 8. Kiến Trúc Dự Án Enterprise với BLoC

Cấu trúc thư mục được khuyến nghị:

```
lib/
├── main.dart
├── app.dart                    # MaterialApp, route, MultiBlocProvider
├── core/
│   ├── constants/
│   ├── errors/
│   └── utils/
├── data/
│   ├── models/                 # Data classes (User, Product...)
│   ├── repositories/           # Abstract + Implementation
│   └── datasources/            # API calls, Local DB
├── domain/
│   ├── entities/               # Business objects
│   └── usecases/               # Business rules
└── presentation/
    ├── auth/
    │   ├── bloc/               # auth_bloc.dart, auth_event.dart, auth_state.dart
    │   │   ├── auth_bloc.dart
    │   │   ├── auth_event.dart
    │   │   └── auth_state.dart
    │   └── screens/
    │       └── login_screen.dart
    └── home/
        ├── cubit/              # simple_cubit.dart
        └── screens/
```

### BlocObserver – Logging Toàn Cục

```dart
// Theo dõi MỌI thay đổi State trong toàn bộ ứng dụng
class AppBlocObserver extends BlocObserver {
  @override
  void onChange(BlocBase bloc, Change change) {
    super.onChange(bloc, change);
    print('[${bloc.runtimeType}] ${change}');
  }

  @override
  void onEvent(Bloc bloc, Object? event) {
    super.onEvent(bloc, event);
    print('[${bloc.runtimeType}] Event: $event');
  }

  @override
  void onError(BlocBase bloc, Object error, StackTrace stackTrace) {
    print('[${bloc.runtimeType}] Error: $error');
    super.onError(bloc, error, stackTrace);
  }
}

// Đăng ký trong main.dart
void main() {
  Bloc.observer = AppBlocObserver();
  runApp(const MyApp());
}
```

---

## 9. Tóm Tắt & Checklist

### Các khái niệm cốt lõi cần nắm

- [ ] **Stream** là gì và tại sao BLoC dùng Streams.
- [ ] **Cubit** = BLoC đơn giản hóa, dùng hàm để `emit` State mới.
- [ ] **BLoC** = dùng **Events** để kích hoạt logic → `emit` State mới.
- [ ] **BlocProvider** = cung cấp BLoC/Cubit cho widget tree.
- [ ] **BlocBuilder** = rebuild UI khi State thay đổi.
- [ ] **BlocListener** = thực hiện side effects (không rebuild UI).
- [ ] **BlocConsumer** = kết hợp Builder + Listener.
- [ ] **Equatable** = so sánh State theo giá trị, tránh rebuild thừa.
- [ ] **BlocObserver** = logging toàn cục, hữu ích khi debug.

### Luồng Cubit

```
1. Tạo class State (nên extend Equatable)
2. Tạo Cubit extends Cubit<State>
3. Định nghĩa các hàm (increment, load, submit...)
4. Trong hàm: gọi emit(NewState(...))
5. Cung cấp Cubit qua BlocProvider
6. Gọi context.read<MyCubit>().someMethod() từ UI
7. Dùng BlocBuilder để rebuild UI theo State
```

### Luồng BLoC

```
1. Tạo class Events (abstract + các subclass)
2. Tạo class States (abstract + các subclass)
3. Tạo BLoC extends Bloc<Event, State>
4. Đăng ký handlers: on<MyEvent>(_onMyEvent)
5. Trong handler: emit(NewState(...))
6. Cung cấp BLoC qua BlocProvider
7. Gửi Event từ UI: context.read<MyBloc>().add(MyEvent())
8. Dùng BlocBuilder/BlocListener để phản ứng với State
```

---

## Tài Liệu Tham Khảo

| # | Tên | Link |
|---|---|---|
| [1] | BLoC Library – Official Docs | https://bloclibrary.dev |
| [2] | Cubit vs BLoC | https://bloclibrary.dev/#/cubit_vs_bloc |
| [3] | flutter_bloc package | https://pub.dev/packages/flutter_bloc |
| [4] | equatable package | https://pub.dev/packages/equatable |
| [5] | Effective BLoC Pattern | https://medium.com/flutter-community |

---

*Tài liệu được tạo cho Buổi 09 – Khóa Advanced Cross-Platform Development*  
*Cập nhật: 2026*
