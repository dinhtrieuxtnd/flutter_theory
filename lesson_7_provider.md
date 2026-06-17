# Buổi 7 - Lý Thuyết: State Management với Provider/ChangeNotifier

---

## 📚 Mục Lục

1. [Giới thiệu về State Management](#1-giới-thiệu-về-state-management)
2. [Vấn đề Prop Drilling](#2-vấn-đề-prop-drilling)
3. [Giới thiệu Provider](#3-giới-thiệu-provider)
4. [ChangeNotifier](#4-changenotifier)
5. [ChangeNotifierProvider](#5-changenotifierprovider)
6. [Các cách truy cập State](#6-các-cách-truy-cập-state)
7. [Consumer Widget](#7-consumer-widget)
8. [Selector Widget](#8-selector-widget)
9. [So sánh Consumer vs Selector](#9-so-sánh-consumer-vs-selector)
10. [MultiProvider](#10-multiprovider)
11. [Best Practices & Anti-patterns](#11-best-practices--anti-patterns)
12. [So sánh với các giải pháp khác](#12-so-sánh-với-các-giải-pháp-khác)
13. [Tổng kết](#13-tổng-kết)

---

## 1. Giới thiệu về State Management

### 1.1 State là gì?

Trong Flutter, **State** là bất kỳ dữ liệu nào có thể thay đổi và ảnh hưởng đến giao diện người dùng.

| Loại State | Mô tả | Ví dụ |
|------------|--------|-------|
| **Ephemeral State** (State cục bộ) | State chỉ thuộc về 1 Widget duy nhất | Animation progress, tab hiện tại, form input |
| **App State** (State toàn cục) | State cần chia sẻ giữa nhiều Widget | User info, giỏ hàng, theme, ngôn ngữ |

### 1.2 setState() và giới hạn của nó

`setState()` là cách quản lý State đơn giản nhất trong Flutter:

```dart
class CounterWidget extends StatefulWidget {
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;

  void _increment() {
    setState(() {
      _count++; // Cập nhật state → Widget rebuild
    });
  }

  @override
  Widget build(BuildContext context) {
    return Text('Count: $_count');
  }
}
```

**✅ setState() phù hợp khi:**
- State chỉ dùng trong 1 Widget
- Không cần chia sẻ State với Widget khác
- Logic đơn giản

**❌ setState() KHÔNG phù hợp khi:**
- State cần chia sẻ giữa nhiều Widget ở **xa nhau** trong Widget Tree
- Ứng dụng có nhiều Widget phụ thuộc vào cùng một State
- Logic nghiệp vụ phức tạp

### 1.3 Tại sao cần State Management?

```
┌───────────────────────────────────────────────────────────────┐
│                    Vấn đề khi chỉ dùng setState()             │
│                                                               │
│  1. Prop Drilling: Truyền data qua nhiều tầng Widget          │
│  2. Rebuild không cần thiết: Toàn bộ Widget Tree rebuild      │
│  3. Khó maintain: Logic và UI trộn lẫn                        │
│  4. Khó test: Business logic gắn chặt với Widget              │
│  5. State ownership: Ai sở hữu và quản lý State?              │
│                                                               │
│  → Giải pháp: STATE MANAGEMENT                                │
└───────────────────────────────────────────────────────────────┘
```

---

## 2. Vấn đề Prop Drilling

### 2.1 Prop Drilling là gì?

**Prop Drilling** (hay "Threading") là tình trạng phải truyền dữ liệu qua nhiều tầng Widget trung gian, mặc dù các Widget trung gian đó **không cần** sử dụng dữ liệu đó.

### 2.2 Ví dụ minh họa

Giả sử bạn có cấu trúc Widget Tree như sau:

```
            MyApp
              │
         HomePage
              │
      ┌───────┴───────┐
   Header          ProductList
      │                  │
   CartIcon         ProductCard
                         │
                    AddToCartButton
```

**Không có State Management (Prop Drilling):**

```dart
// ❌ CÁCH TỆ: Prop Drilling
class MyApp extends StatefulWidget {
  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  List<Product> _cartItems = [];

  void _addToCart(Product product) {
    setState(() {
      _cartItems.add(product);
    });
  }

  @override
  Widget build(BuildContext context) {
    return HomePage(
      cartItems: _cartItems,            // Truyền xuống tầng 1
      onAddToCart: _addToCart,           // Truyền callback xuống
    );
  }
}

class HomePage extends StatelessWidget {
  final List<Product> cartItems;        // Không cần dùng, chỉ truyền tiếp
  final Function(Product) onAddToCart;  // Không cần dùng, chỉ truyền tiếp

  // ... truyền tiếp xuống Header, ProductList
}

class ProductList extends StatelessWidget {
  final Function(Product) onAddToCart;  // Không cần dùng, chỉ truyền tiếp

  // ... truyền tiếp xuống ProductCard
}

class ProductCard extends StatelessWidget {
  final Function(Product) onAddToCart;  // Không cần dùng, chỉ truyền tiếp

  // ... truyền tiếp xuống AddToCartButton
}

class AddToCartButton extends StatelessWidget {
  final Function(Product) onAddToCart;  // CUỐI CÙNG MỚI DÙNG!

  // ...
}
```

### 2.3 Vấn đề với Prop Drilling

| Vấn đề | Giải thích |
|---------|------------|
| **Code dài dòng** | Phải khai báo parameter ở mọi tầng trung gian |
| **Khó bảo trì** | Thêm 1 parameter mới → sửa tất cả Widget trên đường đi |
| **Khó đọc** | Không rõ Widget nào thực sự cần dữ liệu |
| **Rebuild thừa** | Widget trung gian rebuild dù không cần dữ liệu |
| **Coupling cao** | Widget bị ràng buộc chặt chẽ với nhau |

### 2.4 Giải pháp: Provider

Với **Provider**, Widget nào cần dữ liệu thì tự lấy, không cần truyền qua trung gian:

```
            MyApp
              │
    ChangeNotifierProvider  ← Cung cấp State (CartModel)
              │
         HomePage
              │
      ┌───────┴───────┐
   Header          ProductList
      │                  │
   CartIcon ←──────  ProductCard
   (Consumer)            │
                    AddToCartButton ← Tự truy cập CartModel
                    (Consumer)
```

---

## 3. Giới thiệu Provider

### 3.1 Provider là gì?

**Provider** là một thư viện State Management chính thức được Flutter team khuyến nghị. Nó là một wrapper xung quanh `InheritedWidget`, giúp việc quản lý và truy cập State trở nên đơn giản hơn.

> 🌟 **Provider = InheritedWidget + ChangeNotifier + Syntax Sugar**

### 3.2 Đặc điểm chính

| Đặc điểm | Mô tả |
|-----------|--------|
| **Đơn giản** | API dễ học, dễ sử dụng |
| **Chính thức** | Được Flutter team khuyến nghị |
| **Linh hoạt** | Hỗ trợ nhiều loại Provider khác nhau |
| **Hiệu suất** | Chỉ rebuild Widget cần thiết |
| **Testable** | Dễ viết unit test cho logic nghiệp vụ |
| **Composable** | Dễ kết hợp nhiều Provider |

### 3.3 Cài đặt Provider

Thêm vào `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.2
```

Chạy lệnh:

```bash
flutter pub get
```

### 3.4 Kiến trúc Provider

```
┌──────────────────────────────────────────────────────────┐
│                   Provider Architecture                  │
│                                                          │
│                             ┌────────────────────────┐   │
│  ┌────────────────────┐     │    Widget Tree         │   │
│  │   ChangeNotifier   │     │                        │   │
│  │   (Business Logic) │     │  ChangeNotifierProvider│   │
│  │                    │     │         │              │   │
│  │  • State (data)    │────>│    ┌────┴────┐         │   │
│  │  • Methods         │     │    │         │         │   │
│  │  • notifyListeners │     │ Consumer  Selector     │   │
│  │                    │     │ (rebuild) (rebuild     │   │
│  └────────────────────┘     │           có chọn lọc) │   │
│                             └────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

### 3.5 Các loại Provider

| Provider | Mô tả | Khi nào dùng |
|----------|--------|-------------|
| **Provider** | Cung cấp giá trị cố định | Data không thay đổi (config, service) |
| **ChangeNotifierProvider** | Cung cấp ChangeNotifier | ⭐ State có thay đổi (phổ biến nhất) |
| **FutureProvider** | Cung cấp kết quả Future | Data từ API, database (1 lần) |
| **StreamProvider** | Cung cấp giá trị từ Stream | Real-time data, WebSocket |
| **ProxyProvider** | Provider phụ thuộc Provider khác | Computed values, dependencies |
| **MultiProvider** | Kết hợp nhiều Provider | App phức tạp, nhiều State |

---

## 4. ChangeNotifier

### 4.1 ChangeNotifier là gì?

**ChangeNotifier** là một class mixin trong Flutter SDK (không phải từ Provider package) cung cấp cơ chế **thông báo thay đổi** cho các listener. Khi State thay đổi, gọi `notifyListeners()` để thông báo cho tất cả Widget đang lắng nghe.

### 4.2 Cấu trúc cơ bản

```dart
import 'package:flutter/foundation.dart';

class CounterModel extends ChangeNotifier {
  // =========== STATE ===========
  int _count = 0;

  // =========== GETTER ===========
  int get count => _count;

  // =========== METHODS ===========
  void increment() {
    _count++;
    notifyListeners(); // 🔔 Thông báo cho tất cả listener
  }

  void decrement() {
    _count--;
    notifyListeners(); // 🔔 Thông báo
  }

  void reset() {
    _count = 0;
    notifyListeners(); // 🔔 Thông báo
  }
}
```

### 4.3 Nguyên tắc quan trọng

```
┌─────────────────────────────────────────────────────────────┐
│              Quy tắc khi sử dụng ChangeNotifier              │
│                                                             │
│  1. State (biến) phải là PRIVATE (dùng underscore _)        │
│     → Không cho phép Widget thay đổi State trực tiếp        │
│                                                             │
│  2. Cung cấp GETTER để đọc State                            │
│     → Widget chỉ có thể đọc, không ghi trực tiếp           │
│                                                             │
│  3. Cung cấp METHODS để thay đổi State                      │
│     → Kiểm soát cách State được cập nhật                    │
│                                                             │
│  4. GỌI notifyListeners() sau MỌI thay đổi State           │
│     → Đảm bảo UI luôn đồng bộ với State                    │
│                                                             │
│  ⚠️ QUÊN notifyListeners() = UI KHÔNG CẬP NHẬT!            │
└─────────────────────────────────────────────────────────────┘
```

### 4.4 Ví dụ thực tế: Shopping Cart Model

```dart
import 'package:flutter/foundation.dart';

class Product {
  final String id;
  final String name;
  final double price;
  final String imageUrl;

  Product({
    required this.id,
    required this.name,
    required this.price,
    required this.imageUrl,
  });
}

class CartItem {
  final Product product;
  int quantity;

  CartItem({required this.product, this.quantity = 1});

  double get totalPrice => product.price * quantity;
}

class CartModel extends ChangeNotifier {
  // =========== STATE (Private) ===========
  final List<CartItem> _items = [];

  // =========== GETTERS ===========

  /// Danh sách các sản phẩm trong giỏ hàng (unmodifiable)
  List<CartItem> get items => List.unmodifiable(_items);

  /// Tổng số lượng sản phẩm
  int get totalQuantity {
    return _items.fold(0, (sum, item) => sum + item.quantity);
  }

  /// Tổng giá tiền
  double get totalPrice {
    return _items.fold(0.0, (sum, item) => sum + item.totalPrice);
  }

  /// Giỏ hàng có trống không?
  bool get isEmpty => _items.isEmpty;

  /// Số loại sản phẩm khác nhau
  int get itemCount => _items.length;

  // =========== METHODS ===========

  /// Thêm sản phẩm vào giỏ hàng
  void addProduct(Product product) {
    // Kiểm tra sản phẩm đã có trong giỏ chưa
    final existingIndex = _items.indexWhere(
      (item) => item.product.id == product.id,
    );

    if (existingIndex >= 0) {
      // Đã có → tăng số lượng
      _items[existingIndex].quantity++;
    } else {
      // Chưa có → thêm mới
      _items.add(CartItem(product: product));
    }

    notifyListeners(); // 🔔 Thông báo thay đổi
  }

  /// Xóa sản phẩm khỏi giỏ hàng
  void removeProduct(String productId) {
    _items.removeWhere((item) => item.product.id == productId);
    notifyListeners(); // 🔔 Thông báo thay đổi
  }

  /// Giảm số lượng sản phẩm
  void decreaseQuantity(String productId) {
    final index = _items.indexWhere(
      (item) => item.product.id == productId,
    );

    if (index >= 0) {
      if (_items[index].quantity > 1) {
        _items[index].quantity--;
      } else {
        _items.removeAt(index);
      }
      notifyListeners(); // 🔔 Thông báo thay đổi
    }
  }

  /// Xóa toàn bộ giỏ hàng
  void clearCart() {
    _items.clear();
    notifyListeners(); // 🔔 Thông báo thay đổi
  }
}
```

### 4.5 ChangeNotifier vs setState() so sánh

| Tiêu chí | setState() | ChangeNotifier |
|----------|-----------|----------------|
| **Vị trí logic** | Trong Widget | Tách riêng (Model class) |
| **Phạm vi** | 1 Widget duy nhất | Toàn bộ Widget Tree phía dưới |
| **Chia sẻ State** | ❌ Không thể | ✅ Dễ dàng |
| **Testing** | Khó (cần Widget test) | Dễ (unit test thông thường) |
| **Tái sử dụng** | Thấp | Cao |
| **Rebuild** | Toàn bộ Widget | Chỉ Widget lắng nghe |

---

## 5. ChangeNotifierProvider

### 5.1 ChangeNotifierProvider là gì?

**ChangeNotifierProvider** là Widget đặc biệt từ Provider package, có nhiệm vụ:
1. **Tạo** instance của ChangeNotifier
2. **Cung cấp** ChangeNotifier cho toàn bộ Widget Tree phía dưới
3. **Tự động dispose** ChangeNotifier khi Widget bị remove

### 5.2 Cách sử dụng

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    // Bọc app bằng ChangeNotifierProvider
    ChangeNotifierProvider(
      create: (context) => CartModel(), // Tạo instance
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Shopping Cart',
      home: const HomePage(),
    );
  }
}
```

### 5.3 Lưu ý quan trọng

```
┌─────────────────────────────────────────────────────────────┐
│           Lưu ý khi dùng ChangeNotifierProvider              │
│                                                             │
│  ✅ ĐÚNG: Dùng `create` parameter                           │
│     ChangeNotifierProvider(                                  │
│       create: (context) => CartModel(),                     │
│       child: MyApp(),                                       │
│     )                                                       │
│                                                             │
│  ❌ SAI: Tạo instance bên ngoài rồi truyền vào              │
│     final cart = CartModel();  // KHÔNG NÊN!                │
│     ChangeNotifierProvider.value(                           │
│       value: cart,  // Không tự động dispose!               │
│     )                                                       │
│                                                             │
│  📌 Ngoại lệ: Dùng `.value` khi instance đã tồn tại        │
│     (ví dụ: truyền vào một route mới)                       │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 Vị trí đặt Provider trong Widget Tree

Provider nên được đặt **phía trên** tất cả Widget cần truy cập State:

```dart
// Cách 1: Provider bọc toàn bộ app (phổ biến nhất)
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CartModel(),
      child: const MyApp(),
    ),
  );
}

// Cách 2: Provider bọc một phần app (scope nhỏ hơn)
class ShoppingPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => CartModel(),
      child: Scaffold(
        // CartModel chỉ available trong Scaffold này
        body: ProductList(),
      ),
    );
  }
}
```

---

## 6. Các cách truy cập State

### 6.1 Provider.of<T>(context)

Cách cơ bản nhất để truy cập State:

```dart
// Đọc State VÀ lắng nghe thay đổi (rebuild khi State thay đổi)
final cart = Provider.of<CartModel>(context);
Text('Tổng: ${cart.totalQuantity}'); // Widget này rebuild khi cart thay đổi

// Đọc State KHÔNG lắng nghe (không rebuild)
final cart = Provider.of<CartModel>(context, listen: false);
cart.addProduct(product); // Chỉ gọi method, không cần rebuild widget này
```

### 6.2 context.watch<T>() — Lắng nghe thay đổi

```dart
@override
Widget build(BuildContext context) {
  // ✅ Widget này rebuild khi CartModel thay đổi
  final cart = context.watch<CartModel>();

  return Text('Giỏ hàng: ${cart.totalQuantity} sản phẩm');
}
```

### 6.3 context.read<T>() — Không lắng nghe

```dart
// ✅ Dùng trong event handler (onPressed, onTap, ...)
ElevatedButton(
  onPressed: () {
    // read() = không lắng nghe, chỉ lấy giá trị 1 lần
    context.read<CartModel>().addProduct(product);
  },
  child: Text('Thêm vào giỏ'),
)

// ❌ KHÔNG dùng read() trong build()
@override
Widget build(BuildContext context) {
  // SAI! Dùng watch() thay vì read() trong build
  final cart = context.read<CartModel>(); // ❌
  return Text('${cart.totalQuantity}');   // Không tự cập nhật!
}
```

### 6.4 context.select<T, R>() — Lắng nghe có chọn lọc

```dart
@override
Widget build(BuildContext context) {
  // ✅ Chỉ rebuild khi totalPrice thay đổi
  // Không rebuild khi totalQuantity thay đổi
  final totalPrice = context.select<CartModel, double>(
    (cart) => cart.totalPrice,
  );

  return Text('Tổng tiền: ${totalPrice}đ');
}
```

### 6.5 Bảng tóm tắt các cách truy cập

| Cách | Lắng nghe? | Rebuild? | Dùng khi |
|------|-----------|----------|----------|
| `Provider.of(context)` | ✅ Có | ✅ Có | Đọc data trong `build()` |
| `Provider.of(context, listen: false)` | ❌ Không | ❌ Không | Gọi method trong event |
| `context.watch<T>()` | ✅ Có | ✅ Có | ⭐ Đọc data trong `build()` |
| `context.read<T>()` | ❌ Không | ❌ Không | ⭐ Gọi method trong event |
| `context.select<T, R>()` | ✅ Một phần | ✅ Có chọn lọc | ⭐ Tối ưu hiệu suất |

> 💡 **Quy tắc vàng:**
> - Trong `build()` → dùng `watch()` hoặc `select()`
> - Trong event handler (onPressed, onTap, ...) → dùng `read()`

---

## 7. Consumer Widget

### 7.1 Consumer là gì?

**Consumer** là Widget wrapper từ Provider package, giúp bạn **giới hạn phạm vi rebuild** thay vì rebuild toàn bộ Widget cha.

### 7.2 Cách sử dụng

```dart
class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Shopping Cart'),
        actions: [
          // ✅ Chỉ phần này rebuild khi cart thay đổi
          Consumer<CartModel>(
            builder: (context, cart, child) {
              return Badge(
                label: Text('${cart.totalQuantity}'),
                child: child!, // child không rebuild
              );
            },
            child: const Icon(Icons.shopping_cart), // Static, không rebuild
          ),
        ],
      ),
      body: const ProductListWidget(),
    );
  }
}
```

### 7.3 Tham số của Consumer builder

```dart
Consumer<CartModel>(
  builder: (BuildContext context, CartModel cart, Widget? child) {
    // context: BuildContext thông thường
    // cart: Instance của CartModel (State)
    // child: Widget static, không thay đổi (optimization)

    return Column(
      children: [
        Text('Có ${cart.totalQuantity} sản phẩm'),
        child!, // Phần không cần rebuild
      ],
    );
  },
  child: const ExpensiveWidget(), // Widget tốn tài nguyên → không rebuild
)
```

### 7.4 Khi nào dùng Consumer?

```dart
// ❌ KHÔNG NÊN: Toàn bộ Scaffold rebuild
@override
Widget build(BuildContext context) {
  final cart = context.watch<CartModel>();
  return Scaffold(
    appBar: AppBar(
      title: Text('Giỏ hàng: ${cart.totalQuantity}'), // Cần data
    ),
    body: ExpensiveProductList(), // KHÔNG cần data nhưng bị rebuild!
    bottomNavigationBar: BottomBar(), // KHÔNG cần data nhưng bị rebuild!
  );
}

// ✅ NÊN: Chỉ Consumer rebuild
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: Consumer<CartModel>(
        builder: (context, cart, _) {
          return Text('Giỏ hàng: ${cart.totalQuantity}');
          // Chỉ Text này rebuild!
        },
      ),
    ),
    body: ExpensiveProductList(), // Không rebuild ✅
    bottomNavigationBar: BottomBar(), // Không rebuild ✅
  );
}
```

### 7.5 Consumer2, Consumer3, ...

Khi cần truy cập nhiều Provider cùng lúc:

```dart
// Truy cập 2 Provider
Consumer2<CartModel, UserModel>(
  builder: (context, cart, user, child) {
    return Text('${user.name} có ${cart.totalQuantity} sản phẩm');
  },
)

// Truy cập 3 Provider
Consumer3<CartModel, UserModel, ThemeModel>(
  builder: (context, cart, user, theme, child) {
    return Container(
      color: theme.backgroundColor,
      child: Text('${user.name}: ${cart.totalQuantity}'),
    );
  },
)
```

---

## 8. Selector Widget

### 8.1 Selector là gì?

**Selector** là phiên bản nâng cao của Consumer, cho phép bạn **chọn lọc** chính xác phần nào của State cần lắng nghe. Widget chỉ rebuild khi **giá trị được chọn** thay đổi.

### 8.2 Cách sử dụng

```dart
// Chỉ rebuild khi totalPrice thay đổi
// KHÔNG rebuild khi totalQuantity hoặc items thay đổi
Selector<CartModel, double>(
  selector: (context, cart) => cart.totalPrice,  // Chọn phần cần lắng nghe
  builder: (context, totalPrice, child) {
    return Text(
      'Tổng tiền: ${totalPrice.toStringAsFixed(0)}đ',
      style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
    );
  },
)
```

### 8.3 Ví dụ so sánh trực tiếp

```dart
// ===== CONSUMER: Rebuild bất kỳ khi nào CartModel thay đổi =====
Consumer<CartModel>(
  builder: (context, cart, child) {
    print('Consumer rebuilt!'); // In mỗi lần cart thay đổi
    return Text('Tổng tiền: ${cart.totalPrice}đ');
  },
)

// ===== SELECTOR: Chỉ rebuild khi totalPrice thay đổi =====
Selector<CartModel, double>(
  selector: (context, cart) => cart.totalPrice,
  builder: (context, totalPrice, child) {
    print('Selector rebuilt!'); // Chỉ in khi totalPrice thay đổi
    return Text('Tổng tiền: ${totalPrice.toStringAsFixed(0)}đ');
  },
)
```

### 8.4 Selector với nhiều giá trị

Khi cần lắng nghe nhiều giá trị cùng lúc, dùng **Tuple** hoặc **Record** (Dart 3):

```dart
// Sử dụng Dart 3 Record
Selector<CartModel, (int, double)>(
  selector: (context, cart) => (cart.totalQuantity, cart.totalPrice),
  builder: (context, data, child) {
    final (quantity, price) = data;
    return Text('$quantity sản phẩm - ${price.toStringAsFixed(0)}đ');
  },
)
```

### 8.5 Khi nào dùng Selector?

| Tình huống | Dùng Consumer | Dùng Selector |
|-----------|---------------|---------------|
| Widget cần **tất cả** State | ✅ | ❌ Không cần |
| Widget chỉ cần **1 phần** State | ⚠️ Được nhưng lãng phí | ✅ Tối ưu |
| State thay đổi **ít thường xuyên** | ✅ | ✅ |
| State thay đổi **rất thường xuyên** | ⚠️ Rebuild nhiều | ✅ Giảm rebuild |
| Cần **tối ưu hiệu suất** | ❌ | ✅ |

---

## 9. So sánh Consumer vs Selector

### 9.1 Bảng so sánh chi tiết

| Tiêu chí | Consumer | Selector |
|----------|----------|----------|
| **Rebuild khi** | Bất kỳ thay đổi nào trong ChangeNotifier | Chỉ khi giá trị được chọn thay đổi |
| **Truy cập** | Toàn bộ ChangeNotifier object | Một phần cụ thể của State |
| **Hiệu suất** | Tốt cho Widget cần toàn bộ data | ⭐ Tốt nhất cho Widget cần 1 phần data |
| **Cú pháp** | Đơn giản hơn | Phức tạp hơn một chút |
| **Use case** | Hiển thị danh sách, chi tiết | Badge, counter, tổng tiền |

### 9.2 Ví dụ minh họa hiệu suất

```dart
class CartModel extends ChangeNotifier {
  List<CartItem> _items = [];
  
  int get totalQuantity => _items.fold(0, (sum, item) => sum + item.quantity);
  double get totalPrice => _items.fold(0, (sum, item) => sum + item.totalPrice);

  void addProduct(Product product) {
    // Khi thêm sản phẩm: totalQuantity VÀ totalPrice đều thay đổi
    _items.add(CartItem(product: product));
    notifyListeners();
  }

  void updateNote(String productId, String note) {
    // Khi sửa ghi chú: totalQuantity VÀ totalPrice KHÔNG thay đổi
    final item = _items.firstWhere((i) => i.product.id == productId);
    item.note = note;
    notifyListeners();
  }
}
```

Khi gọi `updateNote()`:

| Widget | Consumer | Selector |
|--------|----------|----------|
| Widget hiển thị totalQuantity | 🔴 Rebuild (lãng phí!) | 🟢 Không rebuild |
| Widget hiển thị totalPrice | 🔴 Rebuild (lãng phí!) | 🟢 Không rebuild |
| Widget hiển thị danh sách items | 🔴 Rebuild (cần thiết) | 🔴 Rebuild (cần thiết) |

### 9.3 Biểu đồ quyết định

```
                   Bắt đầu
                     │
            ┌────────▼────────┐
            │ Widget cần toàn │
            │ bộ State?       │ ──── CÓ ──→ Consumer
            └────────┬────────┘
                     │ KHÔNG
            ┌────────▼────────┐
            │ State thay đổi  │
            │ thường xuyên?   │ ──── CÓ ──→ Selector ⭐
            └────────┬────────┘
                     │ KHÔNG
            ┌────────▼────────┐
            │ Cần tối ưu      │
            │ hiệu suất?     │ ──── CÓ ──→ Selector ⭐
            └────────┬────────┘
                     │ KHÔNG
                     ▼
              Consumer (đơn giản hơn)
```

---

## 10. MultiProvider

### 10.1 Khi nào cần MultiProvider?

Trong ứng dụng thực tế, bạn thường có **nhiều ChangeNotifier** cho các phần khác nhau của app:

```dart
// ❌ CÁCH TỆ: Nest nhiều tầng Provider
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => UserModel(),
      child: ChangeNotifierProvider(
        create: (_) => CartModel(),
        child: ChangeNotifierProvider(
          create: (_) => ThemeModel(),
          child: ChangeNotifierProvider(
            create: (_) => NotificationModel(),
            child: const MyApp(),
            // 😵 Quá nhiều tầng!
          ),
        ),
      ),
    ),
  );
}
```

### 10.2 Sử dụng MultiProvider

```dart
// ✅ CÁCH TỐT: Dùng MultiProvider
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => UserModel()),
        ChangeNotifierProvider(create: (_) => CartModel()),
        ChangeNotifierProvider(create: (_) => ThemeModel()),
        ChangeNotifierProvider(create: (_) => NotificationModel()),
      ],
      child: const MyApp(),
    ),
  );
}
```

### 10.3 Truy cập nhiều Provider

```dart
@override
Widget build(BuildContext context) {
  final user = context.watch<UserModel>();
  final cart = context.watch<CartModel>();
  final theme = context.watch<ThemeModel>();

  return Container(
    color: theme.backgroundColor,
    child: Column(
      children: [
        Text('Xin chào, ${user.name}'),
        Text('Giỏ hàng: ${cart.totalQuantity} sản phẩm'),
      ],
    ),
  );
}
```

---

## 11. Best Practices & Anti-patterns

### 11.1 ✅ Best Practices

#### 1. Tách biệt Logic và UI

```dart
// ✅ TỐT: Logic nằm trong ChangeNotifier
class CartModel extends ChangeNotifier {
  void addProduct(Product product) {
    // Logic xử lý ở đây
    _items.add(CartItem(product: product));
    notifyListeners();
  }
}

// Widget chỉ gọi method
ElevatedButton(
  onPressed: () => context.read<CartModel>().addProduct(product),
  child: Text('Thêm'),
)
```

#### 2. Sử dụng read() trong event handlers

```dart
// ✅ TỐT
onPressed: () {
  context.read<CartModel>().addProduct(product);
}

// ❌ SAI: watch() trong event handler
onPressed: () {
  context.watch<CartModel>().addProduct(product); // ❌
}
```

#### 3. Dùng Selector khi chỉ cần 1 phần State

```dart
// ✅ TỐT: Chỉ rebuild khi itemCount thay đổi
Selector<CartModel, int>(
  selector: (_, cart) => cart.itemCount,
  builder: (_, count, __) => Text('$count items'),
)
```

#### 4. Sử dụng child parameter trong Consumer/Selector

```dart
// ✅ TỐT: ExpensiveWidget không rebuild
Consumer<CartModel>(
  builder: (context, cart, child) {
    return Column(
      children: [
        Text('${cart.totalQuantity}'),
        child!, // Không rebuild
      ],
    );
  },
  child: const ExpensiveWidget(), // Static widget
)
```

### 11.2 ❌ Anti-patterns (Không nên làm)

#### 1. Gọi notifyListeners() trong build()

```dart
// ❌ SAI: Gây infinite loop!
class BadModel extends ChangeNotifier {
  int get count {
    notifyListeners(); // ❌ KHÔNG BAO GIỜ làm điều này!
    return _count;
  }
}
```

#### 2. Đặt Provider quá sâu

```dart
// ❌ SAI: Provider đặt trong trang con → mất khi navigate đi
class DetailPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => CartModel(), // Mất khi pop trang này!
      child: ...,
    );
  }
}
```

#### 3. Lưu quá nhiều State trong 1 ChangeNotifier

```dart
// ❌ SAI: "God Model" - quá nhiều trách nhiệm
class AppModel extends ChangeNotifier {
  User? user;
  List<Product> products;
  List<CartItem> cart;
  ThemeMode theme;
  String language;
  // ... quá nhiều!
}

// ✅ TỐT: Tách thành nhiều Model nhỏ
class UserModel extends ChangeNotifier { /* ... */ }
class CartModel extends ChangeNotifier { /* ... */ }
class ThemeModel extends ChangeNotifier { /* ... */ }
```

#### 4. Expose mutable state

```dart
// ❌ SAI: Widget có thể thay đổi State trực tiếp
class CartModel extends ChangeNotifier {
  List<CartItem> items = []; // Public mutable list!
}

// Widget bên ngoài:
cart.items.add(item); // Thay đổi State mà không gọi notifyListeners!

// ✅ TỐT: Private state + unmodifiable getter
class CartModel extends ChangeNotifier {
  final List<CartItem> _items = [];
  List<CartItem> get items => List.unmodifiable(_items);
}
```

---

## 12. So sánh với các giải pháp khác

### 12.1 So sánh tổng quan

| Tiêu chí | setState | Provider | Riverpod | BLoC | GetX |
|----------|---------|----------|----------|------|------|
| **Độ phức tạp** | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| **Learning curve** | Rất thấp | Thấp | Trung bình | Cao | Thấp |
| **Boilerplate** | Ít | Ít | Trung bình | Nhiều | Rất ít |
| **Type safety** | ✅ | ⚠️ Runtime | ✅ Compile-time | ✅ | ⚠️ |
| **Testability** | Thấp | Tốt | Rất tốt | Rất tốt | Trung bình |
| **Scalability** | Thấp | Trung bình | Cao | Cao | Trung bình |
| **Flutter team** | ✅ | ✅ Khuyến nghị | ❌ | ❌ | ❌ |
| **Community** | - | Rất lớn | Đang lớn | Lớn | Lớn |

### 12.2 So sánh với React Native (Context API)

| Flutter Provider | React Native Context | Giải thích |
|-----------------|---------------------|------------|
| `ChangeNotifier` | Custom Hook / Reducer | Nơi chứa logic |
| `ChangeNotifierProvider` | `Context.Provider` | Cung cấp State |
| `Consumer` | `Context.Consumer` / `useContext` | Tiêu thụ State |
| `Selector` | `useMemo` + `useSelector` | Tối ưu rebuild |
| `notifyListeners()` | `setState` / `dispatch` | Trigger re-render |
| `context.read()` | `useRef` (không re-render) | Đọc không lắng nghe |
| `context.watch()` | `useContext` (re-render) | Đọc có lắng nghe |

### 12.3 Khi nào chọn Provider?

```
Provider phù hợp khi:
  ✅ Ứng dụng vừa và nhỏ
  ✅ Team mới bắt đầu với Flutter
  ✅ Cần giải pháp chính thức, stable
  ✅ Logic nghiệp vụ không quá phức tạp
  ✅ Muốn learning curve thấp

Provider KHÔNG phù hợp khi:
  ❌ Ứng dụng rất lớn, phức tạp (xem xét Riverpod/BLoC)
  ❌ Cần compile-time safety cho dependency injection
  ❌ State có nhiều async operations phức tạp
```

---

## 13. Tổng kết

### 13.1 Kiến thức cốt lõi cần nhớ

1. **State Management** giải quyết vấn đề chia sẻ State giữa các Widget
2. **Prop Drilling** là anti-pattern cần tránh bằng cách dùng Provider
3. **ChangeNotifier** chứa logic + state, gọi `notifyListeners()` khi thay đổi
4. **ChangeNotifierProvider** cung cấp ChangeNotifier cho Widget Tree
5. **Consumer** rebuild toàn bộ khi State thay đổi
6. **Selector** chỉ rebuild khi phần State được chọn thay đổi
7. **context.watch()** trong `build()`, **context.read()** trong event handler

### 13.2 Quy trình sử dụng Provider

```
1. Cài đặt: flutter pub add provider
         │
2. Tạo ChangeNotifier (Model class với state + methods)
         │
3. Bọc ChangeNotifierProvider ở đầu Widget Tree
         │
4. Truy cập State trong Widget:
   • build() → context.watch() hoặc Consumer/Selector
   • event  → context.read()
         │
5. Tối ưu: Dùng Selector thay Consumer khi chỉ cần 1 phần State
```

### 13.3 Những lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|----------|
| `ProviderNotFoundException` | Widget nằm ngoài Provider | Đặt Provider phía trên Widget cần dùng |
| UI không cập nhật | Quên gọi `notifyListeners()` | Thêm `notifyListeners()` sau mỗi thay đổi State |
| Infinite loop | Gọi `notifyListeners()` trong getter/build | Chỉ gọi trong method thay đổi State |
| State mất khi navigate | Provider đặt trong trang con | Đặt Provider ở `main()` hoặc phía trên MaterialApp |
| Rebuild quá nhiều | Dùng `watch()` thay vì `read()` trong event | Event handler dùng `context.read()` |

### 13.4 Checklist kiến thức

- [ ] Giải thích được vấn đề Prop Drilling
- [ ] Hiểu vai trò của ChangeNotifier và notifyListeners()
- [ ] Cài đặt và sử dụng Provider
- [ ] Phân biệt `context.watch()`, `context.read()`, `context.select()`
- [ ] Phân biệt Consumer và Selector
- [ ] Biết khi nào dùng Consumer, khi nào dùng Selector
- [ ] Sử dụng MultiProvider
- [ ] Tránh các anti-pattern phổ biến

---

> 📖 **Tài liệu tham khảo:**
> - [Simple app state management (Flutter Docs)](https://docs.flutter.dev/data-and-backend/state-mgmt/simple)
> - [Provider Package Documentation](https://pub.dev/packages/provider)
> - [Flutter State Management Guide](https://docs.flutter.dev/data-and-backend/state-mgmt)
> - [Provider Architecture - FilledStacks](https://www.filledstacks.com/post/flutter-provider-v3-architecture/)
