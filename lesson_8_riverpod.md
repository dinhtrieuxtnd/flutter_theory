# Buổi 8 - Lý Thuyết: State Management với Riverpod (The Modern Way)

---

## 📚 Mục Lục

1. [Ôn tập Provider và hạn chế](#1-ôn-tập-provider-và-hạn-chế)
2. [Giới thiệu Riverpod](#2-giới-thiệu-riverpod)
3. [Cài đặt Riverpod](#3-cài-đặt-riverpod)
4. [Kiến trúc Riverpod](#4-kiến-trúc-riverpod)
5. [ProviderScope](#5-providerscope)
6. [Các loại Provider trong Riverpod](#6-các-loại-provider-trong-riverpod)
7. [Cơ chế Ref - Thay thế BuildContext](#7-cơ-chế-ref---thay-thế-buildcontext)
8. [ConsumerWidget và ConsumerStatefulWidget](#8-consumerwidget-và-consumerstatefulwidget)
9. [ref.watch() vs ref.read()](#9-refwatch-vs-refread)
10. [Notifier và AsyncNotifier](#10-notifier-và-asyncnotifier)
11. [Compile-time Safety](#11-compile-time-safety)
12. [So sánh Provider vs Riverpod](#12-so-sánh-provider-vs-riverpod)
13. [Best Practices & Anti-patterns](#13-best-practices--anti-patterns)
14. [Tổng kết](#14-tổng-kết)

---

## 1. Ôn tập Provider và hạn chế

### 1.1 Provider hoạt động như thế nào?

Ở Buổi 07, chúng ta đã học cách sử dụng **Provider** + **ChangeNotifier** để quản lý State. Provider hoạt động dựa trên **Widget Tree** và **BuildContext**:

```
              MyApp
                │
    ChangeNotifierProvider  ← Cung cấp State
                │
           HomePage
                │
        ┌───────┴───────┐
     Header          ProductList
        │                  │
     CartIcon          ProductCard
     (Consumer)            │
                      AddToCartButton
                      context.read<CartModel>()  ← Cần BuildContext!
```

### 1.2 Hạn chế của Provider

| Hạn chế | Giải thích | Ví dụ |
|---------|-----------|-------|
| **Phụ thuộc BuildContext** | Chỉ truy cập State được trong Widget (có context) | Không thể dùng trong Service, Repository |
| **Runtime errors** | Lỗi `ProviderNotFoundException` chỉ phát hiện khi chạy app | Quên đặt Provider phía trên → crash khi chạy |
| **Khó test** | Cần setup Widget Tree để test | Unit test phải wrap trong `ChangeNotifierProvider` |
| **Provider scope** | Provider bị giới hạn bởi Widget Tree | Khó chia sẻ State giữa các module độc lập |
| **Không hỗ trợ override tốt** | Khó override Provider cho testing | Mock data phức tạp |

### 1.3 Ví dụ vấn đề Runtime Error

```dart
// ❌ Lỗi chỉ phát hiện khi CHẠY APP (Runtime)
class SomeWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // Nếu quên đặt ChangeNotifierProvider phía trên → CRASH!
    final cart = context.watch<CartModel>(); // ProviderNotFoundException!
    return Text('${cart.totalQuantity}');
  }
}
```

### 1.4 Ví dụ vấn đề phụ thuộc BuildContext

```dart
// ❌ Không thể truy cập Provider bên ngoài Widget
class OrderService {
  // Không có BuildContext ở đây!
  // Làm sao lấy CartModel?
  
  void placeOrder() {
    // context.read<CartModel>() → KHÔNG CÓ context!
    // Provider.of<CartModel>(context) → KHÔNG CÓ context!
  }
}
```

> 🤔 **Câu hỏi:** Nếu bạn cần truy cập State từ một Service class (không phải Widget), bạn sẽ làm thế nào với Provider?
>
> → **Riverpod** giải quyết triệt để vấn đề này!

---

## 2. Giới thiệu Riverpod

### 2.1 Riverpod là gì?

**Riverpod** (đảo chữ cái của "Provider") là thư viện State Management thế hệ mới, được tạo bởi **Remi Rousselet** — cùng tác giả với Provider. Riverpod được thiết kế để giải quyết **tất cả hạn chế** của Provider.

> 🌟 **Riverpod = Provider + Compile-time Safety + No BuildContext + Better Testing**

### 2.2 Tại sao gọi là "The Modern Way"?

```
┌───────────────────────────────────────────────────────────────┐
│                 Riverpod - The Modern Way                      │
│                                                               │
│  1. Compile-time Safety: Phát hiện lỗi TRƯỚC khi chạy app    │
│  2. No BuildContext: Truy cập State ở BẤT KỲ ĐÂU            │
│  3. Independent: Không phụ thuộc Widget Tree                  │
│  4. Testable: Dễ dàng override và mock cho testing            │
│  5. Type-safe: An toàn kiểu dữ liệu hoàn toàn               │
│  6. Auto-dispose: Tự động giải phóng tài nguyên              │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 2.3 Đặc điểm nổi bật

| Đặc điểm | Provider (cũ) | Riverpod (mới) |
|-----------|--------------|----------------|
| **Context** | Cần BuildContext | ❌ Không cần |
| **Khai báo** | Trong Widget Tree | Global variable (top-level) |
| **Lỗi** | Runtime error | ✅ Compile-time error |
| **Testing** | Cần Widget Tree | ✅ Dễ dàng override |
| **Truy cập từ Service** | ❌ Không thể | ✅ Có thể (qua Ref) |
| **Auto-dispose** | Manual | ✅ Tự động |
| **Combine Providers** | ProxyProvider (phức tạp) | ✅ Đơn giản (ref.watch) |

---

## 3. Cài đặt Riverpod

### 3.1 Thêm dependency

Thêm vào `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.6.1
```

Chạy lệnh:

```bash
flutter pub get
```

### 3.2 Các package Riverpod

| Package | Khi nào dùng |
|---------|-------------|
| `riverpod` | Dart thuần (không Flutter) |
| `flutter_riverpod` | ⭐ Flutter app (phổ biến nhất) |
| `hooks_riverpod` | Flutter + flutter_hooks |
| `riverpod_annotation` + `riverpod_generator` | Code generation (nâng cao) |

> 💡 Trong khóa học này, chúng ta sẽ sử dụng **`flutter_riverpod`**.

### 3.3 Import

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
```

---

## 4. Kiến trúc Riverpod

### 4.1 Kiến trúc tổng quan

```
┌──────────────────────────────────────────────────────────────┐
│                   Riverpod Architecture                       │
│                                                              │
│  ┌────────────────────┐                                      │
│  │  Provider (Global)  │  ← Khai báo ở top-level (bên ngoài │
│  │                    │     Widget Tree)                      │
│  │  • Provider        │                                      │
│  │  • StateProvider   │                                      │
│  │  • NotifierProvider│                                      │
│  │  • FutureProvider  │                                      │
│  └────────┬───────────┘                                      │
│           │                                                  │
│           ▼                                                  │
│  ┌────────────────────┐     ┌──────────────────────┐         │
│  │   ProviderScope    │     │   ConsumerWidget      │         │
│  │   (Bọc toàn bộ    │────▶│   (Thay StatelessW.)  │         │
│  │    app ở main)     │     │                      │         │
│  │                    │     │   ref.watch() → Lắng  │         │
│  │   Lưu trữ State   │     │   ref.read() → Đọc 1x │         │
│  └────────────────────┘     └──────────────────────┘         │
│                                                              │
│  ✨ Không cần BuildContext! Dùng Ref thay thế!               │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 So sánh Flow: Provider vs Riverpod

**Provider (cũ):**
```
ChangeNotifier → ChangeNotifierProvider (trong Widget Tree) → Consumer/context.watch()
     ↑                     ↑                                          ↑
  Tạo class          Cần đặt trong         Cần BuildContext
                     Widget Tree
```

**Riverpod (mới):**
```
Global Provider Declaration → ProviderScope (bọc app) → ConsumerWidget + ref.watch()
         ↑                          ↑                           ↑
    Khai báo global          Chỉ cần 1 lần          Dùng Ref, không cần Context
    (top-level)              ở main()
```

---

## 5. ProviderScope

### 5.1 ProviderScope là gì?

**ProviderScope** là Widget đặc biệt của Riverpod, đóng vai trò là **container** lưu trữ State cho toàn bộ ứng dụng. Nó tương tự như `ChangeNotifierProvider` nhưng chỉ cần **khai báo 1 lần** ở `main()`.

### 5.2 Cách sử dụng

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(
    // ProviderScope bọc toàn bộ app
    const ProviderScope(
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Riverpod Demo',
      home: const HomePage(),
    );
  }
}
```

### 5.3 So sánh với Provider

```dart
// ===== PROVIDER (cũ) =====
// Phải liệt kê TẤT CẢ Provider ở đây
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => CartModel()),
        ChangeNotifierProvider(create: (_) => UserModel()),
        ChangeNotifierProvider(create: (_) => ThemeModel()),
        // Thêm provider nào → phải khai báo ở đây
      ],
      child: const MyApp(),
    ),
  );
}

// ===== RIVERPOD (mới) =====
// Chỉ cần ProviderScope, KHÔNG liệt kê Provider
void main() {
  runApp(
    const ProviderScope(
      child: MyApp(),  // Sạch sẽ! Provider khai báo ở top-level
    ),
  );
}
```

### 5.4 Lưu ý quan trọng

```
┌─────────────────────────────────────────────────────────────┐
│                Lưu ý về ProviderScope                        │
│                                                             │
│  1. PHẢI có ProviderScope bọc app → nếu không sẽ không     │
│     truy cập được bất kỳ Provider nào                       │
│                                                             │
│  2. Chỉ cần 1 ProviderScope ở main() (không cần nhiều)      │
│                                                             │
│  3. ProviderScope KHÔNG cần biết danh sách Provider         │
│     → Provider khai báo ở top-level, tự động đăng ký        │
│                                                             │
│  4. Có thể dùng ProviderScope lồng nhau để override         │
│     Provider cho testing hoặc tính năng đặc biệt            │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Các loại Provider trong Riverpod

### 6.1 Tổng quan

| Provider | Mô tả | Khi nào dùng |
|----------|--------|-------------|
| **Provider** | Giá trị cố định, read-only | Config, service, computed value |
| **StateProvider** | State đơn giản (int, bool, String...) | ⭐ Counter, toggle, filter |
| **NotifierProvider** | State phức tạp với logic | ⭐ CRUD, business logic |
| **AsyncNotifierProvider** | State phức tạp + async | API calls, database |
| **FutureProvider** | Kết quả Future (1 lần) | Fetch data lần đầu |
| **StreamProvider** | Giá trị từ Stream | Real-time, WebSocket |

### 6.2 Provider - Giá trị read-only

**Provider** cung cấp giá trị **không thay đổi** (immutable). Dùng cho config, instance service, hoặc computed value.

```dart
// Khai báo ở TOP-LEVEL (bên ngoài class)
final greetingProvider = Provider<String>((ref) {
  return 'Xin chào, Riverpod!';
});

// Sử dụng trong Widget
class GreetingWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final greeting = ref.watch(greetingProvider);
    return Text(greeting); // "Xin chào, Riverpod!"
  }
}
```

**Ví dụ thực tế - Cung cấp Service:**

```dart
// Provider cho API service
final apiServiceProvider = Provider<ApiService>((ref) {
  return ApiService(baseUrl: 'https://api.example.com');
});

// Provider computed: phụ thuộc Provider khác
final cartTotalProvider = Provider<double>((ref) {
  final cart = ref.watch(cartProvider);  // Lắng nghe cartProvider
  return cart.items.fold(0, (sum, item) => sum + item.totalPrice);
});
```

### 6.3 StateProvider - State đơn giản

**StateProvider** dùng cho State **đơn giản** như `int`, `bool`, `String`, `enum`. State có thể thay đổi từ bên ngoài.

```dart
// Khai báo
final counterProvider = StateProvider<int>((ref) => 0);

// Sử dụng trong Widget
class CounterWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);  // Lắng nghe

    return Column(
      children: [
        Text('Count: $count'),
        ElevatedButton(
          onPressed: () {
            // Cách 1: Gán trực tiếp
            ref.read(counterProvider.notifier).state++;

            // Cách 2: Dùng update
            ref.read(counterProvider.notifier).update((state) => state + 1);
          },
          child: Text('Tăng'),
        ),
      ],
    );
  }
}
```

**Ví dụ thực tế:**

```dart
// Filter cho danh sách todo
final filterProvider = StateProvider<String>((ref) => 'all');

// Dark mode toggle
final isDarkModeProvider = StateProvider<bool>((ref) => false);

// Giá trị search
final searchQueryProvider = StateProvider<String>((ref) => '');
```

### 6.4 FutureProvider - Dữ liệu bất đồng bộ

**FutureProvider** dùng khi cần fetch data **1 lần** (HTTP request, đọc file...).

```dart
// Khai báo
final userProvider = FutureProvider<User>((ref) async {
  final response = await http.get(Uri.parse('https://api.example.com/user'));
  return User.fromJson(jsonDecode(response.body));
});

// Sử dụng - xử lý loading/error/data
class UserWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userAsync = ref.watch(userProvider);

    return userAsync.when(
      loading: () => const CircularProgressIndicator(),
      error: (error, stack) => Text('Lỗi: $error'),
      data: (user) => Text('Xin chào, ${user.name}'),
    );
  }
}
```

### 6.5 Khi nào dùng Provider nào?

```
                        Bắt đầu
                          │
                 ┌────────▼────────┐
                 │ State có thay   │
                 │ đổi không?      │ ──── KHÔNG ──→ Provider
                 └────────┬────────┘
                          │ CÓ
                 ┌────────▼────────┐
                 │ State đơn giản? │
                 │ (int, bool...)  │ ──── CÓ ──→ StateProvider
                 └────────┬────────┘
                          │ KHÔNG
                 ┌────────▼────────┐
                 │ Cần async?      │
                 │ (API, DB...)    │ ──── CÓ ──→ AsyncNotifierProvider
                 └────────┬────────┘       hoặc FutureProvider (1 lần)
                          │ KHÔNG
                          ▼
                   NotifierProvider ⭐
                   (Phổ biến nhất)
```

---

## 7. Cơ chế Ref - Thay thế BuildContext

### 7.1 Ref là gì?

**Ref** (Reference) là cơ chế cốt lõi của Riverpod, cho phép bạn **truy cập Provider** mà **không cần BuildContext**. Ref có thể được sử dụng ở **bất kỳ đâu** — trong Widget, Service, Repository, hoặc bên trong Provider khác.

### 7.2 So sánh Context vs Ref

| Tiêu chí | BuildContext (Provider) | Ref (Riverpod) |
|----------|------------------------|----------------|
| **Phạm vi** | Chỉ trong Widget | Ở bất kỳ đâu |
| **Available khi** | Widget được mount | Luôn luôn |
| **Lỗi khi thiếu** | Runtime error | ✅ Compile-time error |
| **Trong Service** | ❌ Không có | ✅ Có |
| **Testing** | Cần Widget Tree | Chỉ cần ProviderContainer |

### 7.3 Các loại Ref

```
┌─────────────────────────────────────────────────────────────┐
│                    Các loại Ref trong Riverpod                │
│                                                             │
│  1. WidgetRef                                                │
│     → Dùng trong ConsumerWidget                              │
│     → Có thể watch(), read(), listen()                       │
│                                                             │
│  2. Ref (Provider Ref)                                       │
│     → Dùng bên trong Provider                                │
│     → Để Provider phụ thuộc Provider khác                    │
│                                                             │
│  3. ProviderContainer                                        │
│     → Dùng bên ngoài Widget Tree                             │
│     → Cho testing hoặc Service class                         │
└─────────────────────────────────────────────────────────────┘
```

### 7.4 Ví dụ: Truy cập Provider từ Service (Không cần Context!)

```dart
// Với Provider (cũ) → KHÔNG THỂ
class OrderService {
  void placeOrder() {
    // ❌ Không có context ở đây!
    // context.read<CartModel>().items; 
  }
}

// Với Riverpod (mới) → CÓ THỂ!
// Provider cho Service
final orderServiceProvider = Provider<OrderService>((ref) {
  return OrderService(ref);
});

class OrderService {
  final Ref _ref;
  
  OrderService(this._ref);  // Nhận Ref thay vì Context!

  void placeOrder() {
    // ✅ Truy cập Provider mà không cần Context!
    final cartItems = _ref.read(cartProvider).items;
    final user = _ref.read(userProvider);
    
    // Xử lý đặt hàng...
    print('Đặt hàng cho ${user.name} với ${cartItems.length} sản phẩm');
  }
}
```

---

## 8. ConsumerWidget và ConsumerStatefulWidget

### 8.1 ConsumerWidget (thay StatelessWidget)

**ConsumerWidget** là phiên bản Riverpod của `StatelessWidget`. Nó cung cấp `WidgetRef` trong `build()` để truy cập Provider.

```dart
// ===== Provider (cũ): StatelessWidget =====
class CartIcon extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // Cần BuildContext
    final cart = context.watch<CartModel>();
    return Text('${cart.totalQuantity}');
  }
}

// ===== Riverpod (mới): ConsumerWidget =====
class CartIcon extends ConsumerWidget {
  const CartIcon({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Dùng ref thay vì context
    final totalQuantity = ref.watch(cartProvider).totalQuantity;
    return Text('$totalQuantity');
  }
}
```

### 8.2 ConsumerStatefulWidget (thay StatefulWidget)

Khi cần sử dụng State cục bộ (Animation, TextEditingController...) kết hợp với Riverpod:

```dart
class SearchPage extends ConsumerStatefulWidget {
  const SearchPage({super.key});

  @override
  ConsumerState<SearchPage> createState() => _SearchPageState();
}

class _SearchPageState extends ConsumerState<SearchPage> {
  final _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    // ✅ Có thể dùng ref trong initState
    ref.read(searchProvider.notifier).loadInitialData();
  }

  @override
  Widget build(BuildContext context) {
    // ref có sẵn thông qua ConsumerState (không cần khai báo lại)
    final results = ref.watch(searchResultsProvider);

    return Column(
      children: [
        TextField(
          controller: _controller,
          onChanged: (query) {
            ref.read(searchQueryProvider.notifier).state = query;
          },
        ),
        Expanded(
          child: ListView.builder(
            itemCount: results.length,
            itemBuilder: (context, index) => Text(results[index]),
          ),
        ),
      ],
    );
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

### 8.3 Consumer Widget (inline)

Tương tự `Consumer` trong Provider, dùng khi chỉ muốn rebuild **một phần** của Widget Tree:

```dart
class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Shop'),
        actions: [
          // ✅ Chỉ phần này rebuild khi cart thay đổi
          Consumer(
            builder: (context, ref, child) {
              final count = ref.watch(cartProvider).totalQuantity;
              return Badge(
                label: Text('$count'),
                child: child!,
              );
            },
            child: const Icon(Icons.shopping_cart),
          ),
        ],
      ),
      body: const ProductList(), // Không bị rebuild
    );
  }
}
```

### 8.4 Bảng tóm tắt

| Widget Provider | Widget Riverpod | Khi nào dùng |
|----------------|----------------|-------------|
| `StatelessWidget` + `context.watch()` | **ConsumerWidget** + `ref.watch()` | Widget không có local state |
| `StatefulWidget` + `context.watch()` | **ConsumerStatefulWidget** + `ref` | Widget có local state (controller, animation) |
| `Consumer<T>` | **Consumer** (inline) | Giới hạn phạm vi rebuild |

---

## 9. ref.watch() vs ref.read()

### 9.1 ref.watch() — Lắng nghe thay đổi

`ref.watch()` lắng nghe Provider và **tự động rebuild Widget** khi giá trị thay đổi. Tương đương `context.watch()` trong Provider.

```dart
class CartScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ✅ Widget rebuild khi cartProvider thay đổi
    final cart = ref.watch(cartProvider);
    
    return Text('Tổng: ${cart.totalQuantity} sản phẩm');
  }
}
```

### 9.2 ref.read() — Đọc một lần

`ref.read()` đọc giá trị Provider **1 lần** mà không lắng nghe. Dùng trong **event handler** (onPressed, onTap...). Tương đương `context.read()`.

```dart
class AddToCartButton extends ConsumerWidget {
  final Product product;
  const AddToCartButton({super.key, required this.product});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return ElevatedButton(
      onPressed: () {
        // ✅ read() trong event handler
        ref.read(cartProvider.notifier).addProduct(product);
      },
      child: const Text('Thêm vào giỏ'),
    );
  }
}
```

### 9.3 ref.listen() — Lắng nghe side-effects

`ref.listen()` lắng nghe thay đổi nhưng **không rebuild Widget**. Dùng cho side-effects (show SnackBar, navigate...).

```dart
class CartScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Lắng nghe thay đổi để show SnackBar
    ref.listen(cartProvider, (previous, next) {
      if (next.items.isEmpty) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Giỏ hàng trống!')),
        );
      }
    });

    final cart = ref.watch(cartProvider);
    return Text('${cart.totalQuantity}');
  }
}
```

### 9.4 Bảng so sánh

| Method | Lắng nghe? | Rebuild Widget? | Dùng khi |
|--------|-----------|----------------|----------|
| `ref.watch()` | ✅ Có | ✅ Có | ⭐ Trong `build()` |
| `ref.read()` | ❌ Không | ❌ Không | ⭐ Trong event handler |
| `ref.listen()` | ✅ Có | ❌ Không | Side-effects (SnackBar, navigate) |

### 9.5 Quy tắc vàng

```
┌─────────────────────────────────────────────────────────────┐
│              Quy tắc vàng khi dùng Ref                       │
│                                                             │
│  📌 Trong build()  → ref.watch()                             │
│     Widget cần hiển thị data → PHẢI lắng nghe                │
│                                                             │
│  📌 Trong event    → ref.read()                              │
│     Chỉ cần gọi method → KHÔNG lắng nghe                    │
│                                                             │
│  📌 Side-effects   → ref.listen()                            │
│     Show SnackBar, navigate → lắng nghe nhưng không rebuild │
│                                                             │
│  ❌ KHÔNG dùng ref.read() trong build()                      │
│     → UI sẽ không tự cập nhật!                              │
│                                                             │
│  ❌ KHÔNG dùng ref.watch() trong event handler               │
│     → Gây lỗi hoặc behavior không mong muốn                │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Notifier và AsyncNotifier

### 10.1 Tại sao cần Notifier?

`StateProvider` chỉ phù hợp cho State **đơn giản** (int, bool...). Khi cần logic phức tạp hơn (CRUD, validation, business logic), sử dụng **Notifier** (thay thế ChangeNotifier).

### 10.2 Notifier - Quản lý State phức tạp

```dart
// ===== Khai báo Notifier =====
class CartNotifier extends Notifier<List<CartItem>> {
  @override
  List<CartItem> build() {
    // Giá trị khởi tạo (tương đương State ban đầu)
    return [];
  }

  void addProduct(Product product) {
    final existingIndex = state.indexWhere(
      (item) => item.product.id == product.id,
    );

    if (existingIndex >= 0) {
      // Tạo bản copy mới (immutable pattern)
      state = [
        for (int i = 0; i < state.length; i++)
          if (i == existingIndex)
            CartItem(
              product: state[i].product,
              quantity: state[i].quantity + 1,
            )
          else
            state[i],
      ];
    } else {
      state = [...state, CartItem(product: product)];
    }
  }

  void removeProduct(String productId) {
    state = state.where((item) => item.product.id != productId).toList();
  }

  void clearCart() {
    state = [];
  }

  // Tổng số lượng
  int get totalQuantity => state.fold(0, (sum, item) => sum + item.quantity);

  // Tổng giá
  double get totalPrice => state.fold(0.0, (sum, item) => sum + item.totalPrice);
}

// ===== Khai báo Provider (top-level) =====
final cartProvider = NotifierProvider<CartNotifier, List<CartItem>>(() {
  return CartNotifier();
});
```

### 10.3 So sánh ChangeNotifier vs Notifier

```dart
// ===== ChangeNotifier (Provider cũ) =====
class CartModel extends ChangeNotifier {
  final List<CartItem> _items = [];
  List<CartItem> get items => List.unmodifiable(_items);

  void addProduct(Product product) {
    _items.add(CartItem(product: product));
    notifyListeners();  // Phải gọi thủ công!
  }
}

// ===== Notifier (Riverpod mới) =====
class CartNotifier extends Notifier<List<CartItem>> {
  @override
  List<CartItem> build() => []; // Giá trị khởi tạo

  void addProduct(Product product) {
    state = [...state, CartItem(product: product)];
    // KHÔNG cần notifyListeners() → tự động khi gán state!
  }
}
```

| Tiêu chí | ChangeNotifier | Notifier |
|----------|---------------|---------|
| **Thông báo** | Gọi `notifyListeners()` thủ công | ✅ Tự động khi gán `state` |
| **Quên thông báo?** | ⚠️ UI không cập nhật | ✅ Không thể quên |
| **State pattern** | Mutable (thay đổi trực tiếp) | ✅ Immutable (tạo bản mới) |
| **Dispose** | Phải tự quản lý | ✅ Tự động |
| **Truy cập Provider khác** | Cần context | ✅ Dùng `ref` trong Notifier |

### 10.4 AsyncNotifier - Cho thao tác bất đồng bộ

```dart
class ProductListNotifier extends AsyncNotifier<List<Product>> {
  @override
  Future<List<Product>> build() async {
    // Tự động gọi khi khởi tạo
    return await _fetchProducts();
  }

  Future<List<Product>> _fetchProducts() async {
    final response = await http.get(
      Uri.parse('https://api.example.com/products'),
    );
    final List<dynamic> data = jsonDecode(response.body);
    return data.map((json) => Product.fromJson(json)).toList();
  }

  Future<void> refresh() async {
    state = const AsyncValue.loading();
    state = await AsyncValue.guard(() => _fetchProducts());
  }

  Future<void> addProduct(Product product) async {
    // Optimistic update
    state = AsyncValue.data([...state.value ?? [], product]);
    
    // Gọi API
    try {
      await http.post(
        Uri.parse('https://api.example.com/products'),
        body: jsonEncode(product.toJson()),
      );
    } catch (e) {
      // Rollback nếu lỗi
      state = AsyncValue.data(
        (state.value ?? []).where((p) => p.id != product.id).toList(),
      );
      state = AsyncValue.error(e, StackTrace.current);
    }
  }
}

// Khai báo Provider
final productListProvider =
    AsyncNotifierProvider<ProductListNotifier, List<Product>>(() {
  return ProductListNotifier();
});

// Sử dụng với AsyncValue.when()
class ProductListScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final productsAsync = ref.watch(productListProvider);

    return productsAsync.when(
      loading: () => const Center(child: CircularProgressIndicator()),
      error: (error, stack) => Center(child: Text('Lỗi: $error')),
      data: (products) => ListView.builder(
        itemCount: products.length,
        itemBuilder: (context, index) => Text(products[index].name),
      ),
    );
  }
}
```

---

## 11. Compile-time Safety

### 11.1 Compile-time Safety là gì?

**Compile-time Safety** nghĩa là Dart compiler (trình biên dịch) phát hiện lỗi **trước khi bạn chạy app**. Đây là một trong những ưu điểm lớn nhất của Riverpod so với Provider.

### 11.2 So sánh Error Detection

```dart
// ===== PROVIDER: Lỗi Runtime (chỉ phát hiện khi chạy app) =====

// Quên đặt ChangeNotifierProvider → App CRASH khi chạy!
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // ❌ ProviderNotFoundException → Runtime Error!
    final cart = context.watch<CartModel>(); 
    return Text('${cart.totalQuantity}');
  }
}
// Lỗi chỉ hiện khi navigate đến MyWidget → nguy hiểm!


// ===== RIVERPOD: Lỗi Compile-time (phát hiện ngay trong IDE) =====

// Nếu cartProvider chưa được khai báo → IDE báo lỗi ngay!
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ✅ Nếu cartProvider không tồn tại → IDE gạch đỏ ngay!
    final cart = ref.watch(cartProvider);
    return Text('${cart.totalQuantity}');
  }
}
```

### 11.3 Các trường hợp Compile-time Safety

| Trường hợp | Provider | Riverpod |
|-----------|---------|---------|
| Provider chưa khai báo | 🔴 Runtime error | ✅ IDE báo lỗi ngay |
| Sai kiểu dữ liệu | 🔴 Runtime error (có khi) | ✅ Compile error |
| Provider bị dispose | 🔴 Runtime error | ✅ Auto-dispose |
| Truy cập ngoài scope | 🔴 Runtime error | ✅ Không xảy ra |

### 11.4 Ví dụ trực quan

```dart
// ===== PROVIDER: Phát hiện lỗi ở bước nào? =====

// Bước 1: Viết code ← ❌ Không phát hiện lỗi
// Bước 2: Compile   ← ❌ Không phát hiện lỗi
// Bước 3: Chạy app  ← ❌ Không phát hiện lỗi (chưa navigate đến)
// Bước 4: Navigate đến Widget → 💥 CRASH! ProviderNotFoundException

// ===== RIVERPOD: Phát hiện lỗi ở bước nào? =====

// Bước 1: Viết code ← ✅ IDE gạch đỏ ngay! (nếu provider không tồn tại)
// DỪNG LẠI → Sửa lỗi trước khi compile
```

---

## 12. So sánh Provider vs Riverpod

### 12.1 Bảng so sánh chi tiết

| Tiêu chí | Provider | Riverpod |
|----------|---------|---------|
| **Tác giả** | Remi Rousselet | Remi Rousselet (cùng tác giả) |
| **Cần BuildContext** | ✅ Bắt buộc | ❌ Không cần |
| **Khai báo** | Trong Widget Tree | Top-level (global) |
| **Lỗi** | Runtime | ✅ Compile-time |
| **Testing** | Cần Widget Tree | ✅ ProviderContainer |
| **Auto-dispose** | Manual | ✅ Tự động |
| **Combine providers** | ProxyProvider (phức tạp) | ✅ ref.watch (đơn giản) |
| **Override** | Khó | ✅ Dễ dàng |
| **Learning curve** | ⭐ Thấp | ⭐⭐ Trung bình |
| **Flutter team recommend** | ✅ Có | ❌ Không chính thức |
| **Boilerplate** | Ít | Trung bình |
| **Scalability** | Trung bình | ✅ Cao |

### 12.2 So sánh Code: Shopping Cart

```dart
// ===== PROVIDER =====

// 1. Model (ChangeNotifier)
class CartModel extends ChangeNotifier {
  final List<CartItem> _items = [];
  List<CartItem> get items => List.unmodifiable(_items);
  
  void addProduct(Product p) {
    _items.add(CartItem(product: p));
    notifyListeners();  // ⚠️ Phải nhớ gọi!
  }
}

// 2. Setup (main.dart)
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CartModel(),
      child: const MyApp(),
    ),
  );
}

// 3. Sử dụng
class CartWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final cart = context.watch<CartModel>();  // Cần context
    return Text('${cart.totalQuantity}');
  }
}


// ===== RIVERPOD =====

// 1. Notifier 
class CartNotifier extends Notifier<List<CartItem>> {
  @override
  List<CartItem> build() => [];

  void addProduct(Product p) {
    state = [...state, CartItem(product: p)];
    // ✅ Tự động thông báo!
  }
}

final cartProvider = NotifierProvider<CartNotifier, List<CartItem>>(() {
  return CartNotifier();
});

// 2. Setup (main.dart) - Đơn giản hơn!
void main() {
  runApp(const ProviderScope(child: MyApp()));
}

// 3. Sử dụng
class CartWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final cart = ref.watch(cartProvider);  // Dùng ref
    return Text('${cart.length}');
  }
}
```

### 12.3 Khi nào chọn Riverpod?

```
Riverpod phù hợp khi:
  ✅ Ứng dụng lớn, phức tạp
  ✅ Cần truy cập State từ ngoài Widget (Service, Repository)
  ✅ Cần compile-time safety
  ✅ Cần testing tốt
  ✅ Team đã quen với Provider và muốn nâng cấp

Provider vẫn phù hợp khi:
  ✅ Ứng dụng nhỏ, đơn giản
  ✅ Team mới bắt đầu học Flutter
  ✅ Muốn giải pháp chính thức từ Flutter team
  ✅ Learning curve thấp
```

---

## 13. Best Practices & Anti-patterns

### 13.1 ✅ Best Practices

#### 1. Khai báo Provider ở top-level

```dart
// ✅ TỐT: Khai báo ở ngoài class (top-level)
final counterProvider = StateProvider<int>((ref) => 0);

class MyWidget extends ConsumerWidget { ... }
```

```dart
// ❌ SAI: Khai báo bên trong class
class MyWidget extends ConsumerWidget {
  final counterProvider = StateProvider<int>((ref) => 0); // ❌
}
```

#### 2. Dùng ref.watch() trong build, ref.read() trong event

```dart
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ✅ watch() trong build
    final count = ref.watch(counterProvider);

    return ElevatedButton(
      onPressed: () {
        // ✅ read() trong event
        ref.read(counterProvider.notifier).state++;
      },
      child: Text('Count: $count'),
    );
  }
}
```

#### 3. Sử dụng Immutable State trong Notifier

```dart
class CartNotifier extends Notifier<List<CartItem>> {
  @override
  List<CartItem> build() => [];

  void addProduct(Product product) {
    // ✅ TỐT: Tạo list mới (immutable)
    state = [...state, CartItem(product: product)];

    // ❌ SAI: Thay đổi trực tiếp (mutable)
    // state.add(CartItem(product: product)); // Không trigger rebuild!
  }
}
```

#### 4. Combine Providers thay vì God-Notifier

```dart
// ✅ TỐT: Tách nhỏ và combine
final cartProvider = NotifierProvider<CartNotifier, List<CartItem>>(...);
final userProvider = NotifierProvider<UserNotifier, User?>(...);

// Provider computed từ 2 provider khác
final orderSummaryProvider = Provider<String>((ref) {
  final cart = ref.watch(cartProvider);
  final user = ref.watch(userProvider);
  return '${user?.name ?? "Khách"} - ${cart.length} sản phẩm';
});
```

#### 5. Sử dụng .select() để tối ưu rebuild

```dart
// ✅ Chỉ rebuild khi totalQuantity thay đổi
final totalQuantity = ref.watch(
  cartProvider.select((items) => items.length),
);
```

### 13.2 ❌ Anti-patterns

#### 1. Dùng ref.read() trong build()

```dart
// ❌ SAI: UI không cập nhật khi State thay đổi!
@override
Widget build(BuildContext context, WidgetRef ref) {
  final count = ref.read(counterProvider); // ❌ Không lắng nghe!
  return Text('$count');  // Sẽ không tự cập nhật
}
```

#### 2. Mutate state trực tiếp

```dart
// ❌ SAI: Thay đổi State mà không gán lại
class CartNotifier extends Notifier<List<CartItem>> {
  void addProduct(Product p) {
    state.add(CartItem(product: p)); // ❌ Không trigger rebuild!
  }
}
```

#### 3. Tạo Provider bên trong Widget

```dart
// ❌ SAI: Provider tạo mới mỗi lần build
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ❌ Tạo provider mới mỗi lần build!
    final myProvider = StateProvider<int>((ref) => 0);
    return Text('${ref.watch(myProvider)}');
  }
}
```

---

## 14. Tổng kết

### 14.1 Kiến thức cốt lõi cần nhớ

1. **Riverpod** là phiên bản cải tiến của Provider, giải quyết vấn đề BuildContext-dependent
2. **ProviderScope** bọc app ở `main()`, lưu trữ State
3. **Provider (read-only)**, **StateProvider (đơn giản)**, **NotifierProvider (phức tạp)** — chọn đúng loại
4. **Ref** thay thế BuildContext, truy cập State ở bất kỳ đâu
5. **ConsumerWidget** thay StatelessWidget, **ConsumerStatefulWidget** thay StatefulWidget
6. **ref.watch()** trong build, **ref.read()** trong event, **ref.listen()** cho side-effects
7. **Compile-time Safety** phát hiện lỗi trước khi chạy app
8. **Immutable State** — luôn gán `state = newValue` thay vì mutate trực tiếp

### 14.2 Quy trình sử dụng Riverpod

```
1. Cài đặt: flutter pub add flutter_riverpod
         │
2. Bọc app: ProviderScope(child: MyApp())
         │
3. Khai báo Provider ở top-level:
   • Provider         → Read-only
   • StateProvider    → State đơn giản
   • NotifierProvider → State phức tạp
         │
4. Sử dụng trong Widget:
   • ConsumerWidget + ref.watch() / ref.read()
         │
5. Tối ưu:
   • .select() để giảm rebuild
   • ref.listen() cho side-effects
```

### 14.3 Những lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|----------|
| `Bad state: No ProviderScope found` | Quên bọc ProviderScope | Thêm `ProviderScope` ở `main()` |
| UI không cập nhật | Dùng `ref.read()` trong `build()` | Đổi sang `ref.watch()` |
| UI không cập nhật (Notifier) | Mutate state trực tiếp | Gán `state = newValue` (immutable) |
| Provider mất giá trị | Provider bị dispose tự động | Dùng `keepAlive` hoặc kiểm tra lifecycle |
| Lỗi compile khi khai báo NotifierProvider | Sai generic types | Kiểm tra `NotifierProvider<NotifierClass, StateType>` |

### 14.4 Checklist kiến thức

- [ ] Giải thích được hạn chế của Provider (BuildContext, Runtime error)
- [ ] Hiểu Riverpod giải quyết vấn đề gì
- [ ] Cài đặt và sử dụng `flutter_riverpod`
- [ ] Sử dụng ProviderScope
- [ ] Phân biệt Provider, StateProvider, NotifierProvider
- [ ] Hiểu cơ chế Ref và cách thay thế BuildContext
- [ ] Sử dụng ConsumerWidget
- [ ] Phân biệt `ref.watch()`, `ref.read()`, `ref.listen()`
- [ ] Viết Notifier cho State phức tạp
- [ ] Hiểu Compile-time Safety
- [ ] Áp dụng Best Practices, tránh Anti-patterns

---

> 📖 **Tài liệu tham khảo:**
> - [Riverpod Documentation - Getting Started](https://riverpod.dev/docs/getting_started)
> - [Why Riverpod? (So sánh với Provider)](https://riverpod.dev/docs/concepts/provider_vs_provider)
> - [StateProvider and Notifier](https://riverpod.dev/docs/providers/state_provider)
> - [Riverpod - All Providers](https://riverpod.dev/docs/concepts/providers)
> - [Flutter Riverpod Package](https://pub.dev/packages/flutter_riverpod)
