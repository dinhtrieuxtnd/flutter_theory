# Lý Thuyết Clean Architecture - Domain Layer

## 📚 Mục Lục
1. [Giới Thiệu Clean Architecture](#1-giới-thiệu-clean-architecture)
2. [Dependency Rule - Nguyên Tắc Cốt Lõi](#2-dependency-rule---nguyên-tắc-cốt-lõi)
3. [Các Tầng Trong Clean Architecture](#3-các-tầng-trong-clean-architecture)
4. [Domain Layer Chi Tiết](#4-domain-layer-chi-tiết)
5. [Entities - Đối Tượng Nghiệp Vụ](#5-entities---đối-tượng-nghiệp-vụ)
6. [Use Cases - Business Logic](#6-use-cases---business-logic)
7. [Repository Pattern](#7-repository-pattern)
8. [So Sánh Với Các Kiến Trúc Khác](#8-so-sánh-với-các-kiến-trúc-khác)
9. [Ưu Điểm và Nhược Điểm](#9-ưu-điểm-và-nhược-điểm)
10. [Best Practices](#10-best-practices)

---

## 1. Giới Thiệu Clean Architecture

### 1.1. Clean Architecture Là Gì?

**Clean Architecture** là một kiến trúc phần mềm được đề xuất bởi **Robert C. Martin (Uncle Bob)** nhằm tạo ra các hệ thống:
- ✅ **Độc lập với Framework**: Không bị ràng buộc bởi Flutter, React, hay bất kỳ framework nào
- ✅ **Có thể kiểm thử dễ dàng**: Business logic có thể test mà không cần UI, Database, hay Web Server
- ✅ **Độc lập với UI**: UI có thể thay đổi mà không ảnh hưởng đến business logic
- ✅ **Độc lập với Database**: Có thể đổi từ SQL sang NoSQL mà không ảnh hưởng business rules
- ✅ **Độc lập với bất kỳ agent bên ngoài nào**: Business rules không biết gì về thế giới bên ngoài

### 1.2. Tại Sao Cần Clean Architecture?

#### ❌ Vấn Đề Khi KHÔNG Dùng Clean Architecture

```dart
// ❌ Code xấu: UI, Business Logic, và Data mixing lẫn nhau
class LoginPage extends StatefulWidget {
  @override
  _LoginPageState createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  final _auth = FirebaseAuth.instance; // Phụ thuộc trực tiếp vào Firebase
  
  Future<void> _login() async {
    try {
      // Business logic lẫn với Firebase code
      final user = await _auth.signInWithEmailAndPassword(
        email: _emailController.text,
        password: _passwordController.text,
      );
      
      // Validation ở UI layer
      if (_emailController.text.isEmpty) {
        showDialog(...); // UI logic lẫn với business logic
      }
      
      // Lưu vào SharedPreferences trực tiếp
      final prefs = await SharedPreferences.getInstance();
      prefs.setString('userId', user.user!.uid);
      
    } catch (e) {
      // Error handling lẫn với UI
      showDialog(...);
    }
  }
}
```

**Hậu quả:**
- 🚫 Không thể test business logic mà không cần Flutter
- 🚫 Không thể đổi từ Firebase sang REST API dễ dàng
- 🚫 Code khó đọc, khó maintain
- 🚫 Không thể tái sử dụng logic cho Web, Desktop

#### ✅ Với Clean Architecture

```dart
// ✅ Domain Layer - Pure Dart
class SignInUseCase {
  final UserRepository _repository;
  SignInUseCase(this._repository);
  
  Future<User> call(String email, String password) {
    // Chỉ chứa business logic
    if (email.isEmpty || password.isEmpty) {
      throw ValidationException('Email/Password required');
    }
    return _repository.signIn(email, password);
  }
}

// ✅ Presentation Layer - ViewModel
class LoginViewModel extends ChangeNotifier {
  final SignInUseCase _signInUseCase;
  
  Future<void> login(String email, String password) async {
    try {
      final user = await _signInUseCase(email, password);
      // Update state
    } catch (e) {
      // Handle error
    }
  }
}

// ✅ UI chỉ gọi ViewModel
class LoginPage extends StatelessWidget {
  Widget build(BuildContext context) {
    return Consumer<LoginViewModel>(
      builder: (context, viewModel, child) {
        return ElevatedButton(
          onPressed: () => viewModel.login(email, password),
        );
      },
    );
  }
}
```

**Lợi ích:**
- ✅ Test business logic độc lập (không cần Flutter)
- ✅ Đổi implementation dễ dàng (Firebase → REST API)
- ✅ Code rõ ràng, dễ maintain
- ✅ Tái sử dụng được cho nhiều platform

---

## 2. Dependency Rule - Nguyên Tắc Cốt Lõi

### 2.1. The Dependency Rule

> **"Source code dependencies must point only inward, toward higher-level policies."**
> 
> *Các phụ thuộc trong source code chỉ được hướng vào trong, về phía các policies cấp cao hơn.*

### 2.2. Biểu Đồ Clean Architecture

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  ┌───────────────────────────────────────────┐    │
│  │                                           │    │
│  │  ┌─────────────────────────────────┐     │    │
│  │  │                                 │     │    │
│  │  │  ┌───────────────────────┐     │     │    │
│  │  │  │                       │     │     │    │
│  │  │  │    ENTITIES           │     │     │    │
│  │  │  │   (Business Objects)  │     │     │    │
│  │  │  │                       │     │     │    │
│  │  │  └───────────────────────┘     │     │    │
│  │  │                                 │     │    │
│  │  │    USE CASES                    │     │    │
│  │  │   (Business Rules)              │     │    │
│  │  │                                 │     │    │
│  │  └─────────────────────────────────┘     │    │
│  │              DOMAIN                      │    │
│  │                                           │    │
│  │    INTERFACE ADAPTERS                     │    │
│  │   (Controllers, Gateways, Presenters)     │    │
│  │                                           │    │
│  └───────────────────────────────────────────┘    │
│                  DATA                             │
│                                                     │
│    FRAMEWORKS & DRIVERS                            │
│   (UI, Database, Web, Devices, External)          │
│                                                     │
└─────────────────────────────────────────────────────┘

        ←←←←← DEPENDENCY DIRECTION ←←←←←
```

### 2.3. Quy Tắc Chi Tiết

#### Rule 1: Vòng Trong Không Biết Về Vòng Ngoài
```dart
// ✅ ĐÚNG: Domain không phụ thuộc vào Data hay Presentation
class UserEntity {
  final String id;
  final String name;
  // Pure Dart - không import Flutter, không import Data layer
}

// ❌ SAI: Domain import Flutter
import 'package:flutter/material.dart'; // ❌ KHÔNG ĐƯỢC PHÉP!

class UserEntity {
  final String id;
  final String name;
}
```

#### Rule 2: Outer Layer Phụ Thuộc Vào Inner Layer
```dart
// ✅ ĐÚNG: Data layer implement interface từ Domain
// Domain Layer
abstract class UserRepository {
  Future<User> getUser(String id);
}

// Data Layer - implement interface từ Domain
class UserRepositoryImpl implements UserRepository {
  final FirebaseAuth _auth;
  
  @override
  Future<User> getUser(String id) {
    // Implementation với Firebase
  }
}
```

#### Rule 3: Data Flow Across Boundaries
```dart
// Domain Layer định nghĩa Entity
class UserEntity {
  final String id;
  final String email;
}

// Data Layer có Model riêng cho JSON
class UserModel {
  final String id;
  final String email;
  
  // Convert từ JSON
  factory UserModel.fromJson(Map<String, dynamic> json) => UserModel(
    id: json['id'],
    email: json['email'],
  );
  
  // Convert sang Entity (Domain)
  UserEntity toEntity() => UserEntity(
    id: id,
    email: email,
  );
}
```

---

## 3. Các Tầng Trong Clean Architecture

### 3.1. Tổng Quan 3 Tầng Chính

```
┌─────────────────────────────────────────────────┐
│           PRESENTATION LAYER                    │
│  (UI, ViewModels, State Management)             │
│                                                 │
│  • Widgets                                      │
│  • Pages/Screens                                │
│  • ViewModels/BLoCs/Controllers                 │
│  • State Management (Provider, Riverpod, etc)   │
└─────────────────────────────────────────────────┘
                      ↓ depends on
┌─────────────────────────────────────────────────┐
│              DOMAIN LAYER                       │
│       (Pure Business Logic)                     │
│                                                 │
│  • Entities                                     │
│  • Use Cases                                    │
│  • Repository Interfaces                        │
└─────────────────────────────────────────────────┘
                      ↑ implemented by
┌─────────────────────────────────────────────────┐
│               DATA LAYER                        │
│  (Data Sources & Repository Implementation)     │
│                                                 │
│  • Repository Implementations                   │
│  • Models (DTO)                                 │
│  • Data Sources (Remote, Local)                 │
│  • APIs, Database, SharedPreferences            │
└─────────────────────────────────────────────────┘
```

### 3.2. Chi Tiết Từng Tầng

#### 🎨 Presentation Layer
**Trách nhiệm:**
- Hiển thị UI
- Nhận input từ user
- Gọi Use Cases thông qua ViewModel/BLoC
- Quản lý state

**Công nghệ:**
- Flutter Widgets
- Provider, BLoC, Riverpod, GetX
- Navigation

**Ví dụ:**
```dart
class LoginPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<LoginBloc, LoginState>(
      builder: (context, state) {
        // UI based on state
      },
    );
  }
}
```

#### 💼 Domain Layer (Tầng Trọng Tâm)
**Trách nhiệm:**
- Chứa business logic cốt lõi
- Định nghĩa entities
- Định nghĩa use cases
- Định nghĩa repository interfaces

**Đặc điểm:**
- **Pure Dart** (không import Flutter)
- Không phụ thuộc vào bất kỳ layer nào
- Dễ test nhất

**Ví dụ:**
```dart
// Entity
class User {
  final String id;
  final String email;
}

// Repository Interface
abstract class UserRepository {
  Future<User> getUser(String id);
}

// Use Case
class GetUserUseCase {
  final UserRepository repository;
  Future<User> call(String id) => repository.getUser(id);
}
```

#### 💾 Data Layer
**Trách nhiệm:**
- Implement repository interfaces
- Quản lý data sources (API, Database)
- Convert giữa Model (JSON) và Entity

**Công nghệ:**
- HTTP, Dio (REST API)
- Firebase, Supabase
- SQLite, Hive, SharedPreferences

**Ví dụ:**
```dart
class UserRepositoryImpl implements UserRepository {
  final UserRemoteDataSource remoteDataSource;
  final UserLocalDataSource localDataSource;
  
  @override
  Future<User> getUser(String id) async {
    try {
      final userModel = await remoteDataSource.getUser(id);
      await localDataSource.cacheUser(userModel);
      return userModel.toEntity();
    } catch (e) {
      final cachedModel = await localDataSource.getCachedUser(id);
      return cachedModel.toEntity();
    }
  }
}
```

---

## 4. Domain Layer Chi Tiết

### 4.1. Tại Sao Domain Layer Quan Trọng Nhất?

Domain Layer là **trái tim** của ứng dụng vì:
1. ✅ **Chứa business logic cốt lõi** - Lý do tồn tại của app
2. ✅ **Độc lập hoàn toàn** - Không phụ thuộc gì
3. ✅ **Dễ test nhất** - Pure Dart, không cần mock phức tạp
4. ✅ **Ổn định nhất** - Ít thay đổi nhất
5. ✅ **Tái sử dụng cao** - Dùng cho Web, Desktop, Mobile

### 4.2. Cấu Trúc Thư Mục Domain Layer

```
lib/domain/
├── entities/
│   ├── user_entity.dart
│   ├── product_entity.dart
│   └── order_entity.dart
│
├── repositories/
│   ├── user_repository.dart
│   ├── product_repository.dart
│   └── order_repository.dart
│
├── usecases/
│   ├── user/
│   │   ├── sign_in_user_usecase.dart
│   │   ├── sign_out_user_usecase.dart
│   │   └── get_user_info_usecase.dart
│   ├── product/
│   │   ├── get_products_usecase.dart
│   │   └── search_products_usecase.dart
│   └── order/
│       ├── create_order_usecase.dart
│       └── get_orders_usecase.dart
│
└── failures/
    └── failures.dart
```

### 4.3. 3 Thành Phần Chính

#### 📦 Entities
- Đối tượng nghiệp vụ cốt lõi
- Chứa business rules đơn giản nhất
- Không phụ thuộc gì

#### 🔌 Repository Interfaces
- Định nghĩa "hợp đồng" với Data Layer
- Abstract classes
- Không có implementation

#### ⚙️ Use Cases
- Orchestrate data flow
- Thực hiện business logic cụ thể
- Mỗi use case = 1 hành động

---

## 5. Entities - Đối Tượng Nghiệp Vụ

### 5.1. Entity Là Gì?

**Entity** là đối tượng đại diện cho các **khái niệm nghiệp vụ cốt lõi** trong hệ thống.

### 5.2. Đặc Điểm Entity

✅ **Pure Dart Object**

Entity **không được** import Flutter, Firebase, Dio hay bất kỳ thư viện ngoài nào. Lý do:
- **Độc lập hoàn toàn**: Domain Layer là tầng trong cùng, không được phụ thuộc vào bất kỳ layer nào bên ngoài
- **Tái sử dụng**: Cùng một Entity dùng được cho cả Mobile, Web, Desktop — vì nó chỉ là Dart thuần
- **Dễ test**: Không cần khởi động Flutter engine hay mock bất kỳ thứ gì để test Entity

```dart
class Product {
  final String id;
  final String name;
  final double price;
  
  const Product({
    required this.id,
    required this.name,
    required this.price,
  });
}
```

✅ **Immutable (Không thay đổi)**

Tất cả các field đều là `final` nên **không thể thay đổi trực tiếp** sau khi tạo. Lý do:
- **An toàn**: Không ai vô tình thay đổi dữ liệu từ nơi khác trong code
- **Dễ debug**: Object không bị thay đổi giữa chừng, dễ trace lỗi hơn
- **Phù hợp với state management**: BLoC/Provider so sánh object cũ vs mới để quyết định re-render — immutable giúp việc so sánh đó chính xác

Vì field là `final` nên khi cần "thay đổi", ta dùng `copyWith` để **tạo object mới** với giá trị được cập nhật, giữ nguyên các field không đổi:

```dart
class User {
  final String id;
  final String name;
  
  const User({required this.id, required this.name});
  
  // Dùng copyWith thay vì modify
  User copyWith({String? id, String? name}) {
    return User(
      id: id ?? this.id,   // Nếu không truyền id mới → giữ nguyên this.id
      name: name ?? this.name,
    );
  }
}

// Usage
final user = User(id: '1', name: 'Alice');
final updated = user.copyWith(name: 'Bob'); // user vẫn nguyên, updated là object mới
```

✅ **Business Rules**

Entity không chỉ là nơi chứa dữ liệu — nó còn chứa **các quy tắc nghiệp vụ đơn giản nhất** gắn liền với chính đối tượng đó. Lý do đặt logic ở đây thay vì ở Use Case hay UI:
- **Gắn liền với dữ liệu**: Logic như "tính tổng tiền" hay "có thể hủy không" là bản chất của `Order`, nên đặt trong `Order` là hợp lý nhất
- **Tái sử dụng**: Mọi nơi dùng `Order` đều có thể gọi `order.totalAmount` mà không cần viết lại logic
- **Dễ test**: Test trực tiếp trên Entity, không cần setup Use Case hay Repository

```dart
class Order {
  final String id;
  final List<OrderItem> items;
  final OrderStatus status;
  
  // Business rule: Tính tổng tiền
  double get totalAmount {
    return items.fold(0, (sum, item) => sum + item.price * item.quantity);
  }
  
  // Business rule: Kiểm tra có thể hủy không
  bool get canCancel {
    return status == OrderStatus.pending || status == OrderStatus.confirmed;
  }
}
```

### 5.3. Entity vs Model

| Aspect | Entity (Domain) | Model (Data) |
|--------|----------------|--------------|
| **Location** | Domain Layer | Data Layer |
| **Purpose** | Business logic | Data transfer |
| **Dependencies** | None | JSON, Database |
| **Serialization** | No | Yes (toJson, fromJson) |
| **Example** | `UserEntity` | `UserModel` |

```dart
// ✅ Entity (Domain Layer)
class UserEntity {
  final String id;
  final String email;
  final String name;
  
  const UserEntity({
    required this.id,
    required this.email,
    required this.name,
  });
  
  // Chỉ có business logic
  bool get isEmailVerified => email.endsWith('@company.com');
}

// ✅ Model (Data Layer)
class UserModel {
  final String id;
  final String email;
  final String name;
  
  // JSON serialization
  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id: json['user_id'],
      email: json['email_address'],
      name: json['full_name'],
    );
  }
  
  Map<String, dynamic> toJson() {
    return {
      'user_id': id,
      'email_address': email,
      'full_name': name,
    };
  }
  
  // Convert to Entity
  UserEntity toEntity() {
    return UserEntity(id: id, email: email, name: name);
  }
}
```

---

## 6. Use Cases - Business Logic

### 6.1. Use Case Là Gì?

**Use Case** (hay **Interactor**) là một class thực hiện **một hành động nghiệp vụ cụ thể**.

### 6.2. Nguyên Tắc Use Case

#### ✅ Single Responsibility
Mỗi Use Case chỉ làm **một việc duy nhất**.

```dart
// ✅ ĐÚNG: Mỗi use case một nhiệm vụ
class SignInUserUseCase { ... }
class SignOutUserUseCase { ... }
class GetUserInfoUseCase { ... }

// ❌ SAI: Use case làm nhiều việc
class UserUseCase {
  Future<User> signIn() { ... }
  Future<void> signOut() { ... }
  Future<User> getInfo() { ... }
}
```

#### ✅ Dependency Injection
Repository được inject qua constructor.

```dart
class GetProductsUseCase {
  final ProductRepository _repository;
  
  GetProductsUseCase(this._repository); // ✅ Inject qua constructor
  
  Future<List<Product>> call() {
    return _repository.getProducts();
  }
}
```

#### ✅ Call Method
Sử dụng `call()` method để execute.

**Tại sao đặt tên là `call`?**

Trong Dart, khi một class định nghĩa method tên là `call`, instance của class đó có thể được **gọi như một function** — đây là tính năng **callable class**:

```dart
final useCase = CreateOrderUseCase(repository);

// Hai cách sau là TƯƠNG ĐƯƠNG:
final order = await useCase.call(params);  // explicit
final order = await useCase(params);        // shorthand — gọi như function
```

Lý do dùng `call` trong Use Cases:
- **Cú pháp gọn hơn**: `await signInUseCase(params)` thay vì `await signInUseCase.execute(params)`
- **Nhất quán**: Tất cả Use Cases đều dùng chung một convention, không cần nhớ tên method khác nhau
- **Use Case = một hành động duy nhất**: Class chỉ có một mục đích → có đúng một "điểm vào" → `call` phản ánh điều đó tự nhiên

```dart
class CreateOrderUseCase {
  final OrderRepository _repository;
  
  CreateOrderUseCase(this._repository);
  
  Future<Order> call(CreateOrderParams params) async {
    // Validation
    if (params.items.isEmpty) {
      throw ValidationException('Order must have items');
    }
    
    // Business logic
    final order = Order(
      id: generateId(),
      items: params.items,
      createdAt: DateTime.now(),
    );
    
    return _repository.createOrder(order);
  }
}

// Usage
final order = await createOrderUseCase(params); // Gọi như function
```

### 6.3. Parameters Pattern

Khi Use Case cần nhiều tham số, dùng **Parameters class**.

```dart
// ✅ ĐÚNG: Dùng Parameters class
class SignInParams {
  final String email;
  final String password;
  
  const SignInParams({
    required this.email,
    required this.password,
  });
}

class SignInUserUseCase {
  final UserRepository _repository;
  
  SignInUserUseCase(this._repository);
  
  Future<User> call(SignInParams params) async {
    // Validation
    if (params.email.isEmpty) {
      throw ValidationException('Email required');
    }
    
    // Execute
    return _repository.signIn(
      email: params.email,
      password: params.password,
    );
  }
}

// Usage
final user = await signInUseCase(
  SignInParams(email: 'test@example.com', password: '123456'),
);
```

**Lợi ích:**
- ✅ Dễ mở rộng (thêm parameter mới không phá vỡ API)
- ✅ Code rõ ràng hơn
- ✅ Dễ test hơn

### 6.4. Use Case với Business Logic Phức Tạp

```dart
class ProcessPaymentUseCase {
  final PaymentRepository _paymentRepository;
  final OrderRepository _orderRepository;
  final NotificationRepository _notificationRepository;
  
  ProcessPaymentUseCase(
    this._paymentRepository,
    this._orderRepository,
    this._notificationRepository,
  );
  
  Future<PaymentResult> call(ProcessPaymentParams params) async {
    // 1. Validate
    if (params.amount <= 0) {
      throw ValidationException('Invalid amount');
    }
    
    // 2. Check order exists
    final order = await _orderRepository.getOrder(params.orderId);
    if (order.status != OrderStatus.pending) {
      throw BusinessException('Order cannot be paid');
    }
    
    // 3. Process payment
    final payment = await _paymentRepository.processPayment(
      orderId: params.orderId,
      amount: params.amount,
      method: params.method,
    );
    
    // 4. Update order
    if (payment.isSuccessful) {
      await _orderRepository.updateOrder(
        order.copyWith(status: OrderStatus.paid),
      );
      
      // 5. Send notification
      await _notificationRepository.sendNotification(
        userId: order.userId,
        message: 'Payment successful for order ${order.id}',
      );
    }
    
    return PaymentResult(
      payment: payment,
      order: order,
    );
  }
}
```

---

## 7. Repository Pattern

### 7.1. Repository Pattern Là Gì?

**Repository Pattern** là một pattern tách biệt **business logic** khỏi **data access logic**.

### 7.2. Tại Sao Cần Repository?

#### ❌ Không Có Repository
```dart
class GetUserUseCase {
  Future<User> call(String userId) async {
    // Use case phải biết về Firebase
    final firestore = FirebaseFirestore.instance;
    final doc = await firestore.collection('users').doc(userId).get();
    return User.fromJson(doc.data()!);
  }
}
```

**Vấn đề:**
- Use Case phụ thuộc vào Firebase
- Không thể test mà không có Firebase
- Không thể đổi sang REST API dễ dàng

#### ✅ Có Repository
```dart
// Domain Layer - Interface
abstract class UserRepository {
  Future<User> getUser(String userId);
}

// Use Case chỉ phụ thuộc interface
class GetUserUseCase {
  final UserRepository _repository;
  
  GetUserUseCase(this._repository);
  
  Future<User> call(String userId) {
    return _repository.getUser(userId);
  }
}

// Data Layer - Implementation với Firebase
class UserRepositoryImpl implements UserRepository {
  final FirebaseFirestore _firestore;
  
  @override
  Future<User> getUser(String userId) async {
    final doc = await _firestore.collection('users').doc(userId).get();
    return UserModel.fromJson(doc.data()!).toEntity();
  }
}

// Data Layer - Implementation với REST API
class UserRepositoryRestImpl implements UserRepository {
  final Dio _dio;
  
  @override
  Future<User> getUser(String userId) async {
    final response = await _dio.get('/users/$userId');
    return UserModel.fromJson(response.data).toEntity();
  }
}
```

**Lợi ích:**
- ✅ Use Case không biết về data source
- ✅ Dễ test (mock repository)
- ✅ Dễ đổi implementation

### 7.3. Repository Interface Best Practices

```dart
abstract class ProductRepository {
  /// Get all products
  /// 
  /// Returns list of products sorted by creation date
  /// Throws [NetworkException] if network fails
  /// Throws [ServerException] if server returns error
  Future<List<Product>> getProducts();
  
  /// Get product by ID
  /// 
  /// [id] Product unique identifier
  /// Returns [Product] if found
  /// Throws [NotFoundException] if product not found
  Future<Product> getProductById(String id);
  
  /// Search products by keyword
  /// 
  /// [keyword] Search term
  /// [limit] Maximum number of results (default: 20)
  /// Returns list of matching products
  Future<List<Product>> searchProducts({
    required String keyword,
    int limit = 20,
  });
  
  /// Create new product
  /// 
  /// [product] Product to create
  /// Returns created product with generated ID
  Future<Product> createProduct(Product product);
  
  /// Update existing product
  /// 
  /// [product] Product with updated data
  /// Returns updated product
  /// Throws [NotFoundException] if product not found
  Future<Product> updateProduct(Product product);
  
  /// Delete product
  /// 
  /// [id] Product ID to delete
  /// Returns true if deleted successfully
  /// Throws [NotFoundException] if product not found
  Future<bool> deleteProduct(String id);
  
  /// Watch products (realtime updates)
  /// 
  /// Returns stream of product list
  Stream<List<Product>> watchProducts();
}
```

---

## 8. So Sánh Với Các Kiến Trúc Khác

### 8.1. Clean Architecture vs MVC

| Aspect | MVC | Clean Architecture |
|--------|-----|-------------------|
| **Layers** | 3 (Model-View-Controller) | 3+ (Domain-Data-Presentation) |
| **Testability** | Khó (Controller phụ thuộc UI) | Dễ (Domain độc lập) |
| **Business Logic** | Trong Controller/Model | Trong Use Cases |
| **Dependency** | Phụ thuộc lẫn nhau | Dependency Rule rõ ràng |
| **Framework** | Phụ thuộc framework | Độc lập framework |

### 8.2. Clean Architecture vs MVVM

| Aspect | MVVM | Clean Architecture |
|--------|------|-------------------|
| **Layers** | 3 (Model-View-ViewModel) | 3+ với Domain riêng |
| **Business Logic** | Trong ViewModel | Trong Use Cases |
| **Testability** | Tốt | Rất tốt |
| **Complexity** | Trung bình | Cao |
| **Best For** | App vừa/nhỏ | App lớn/phức tạp |

### 8.3. Clean Architecture vs BLoC

**Lưu ý:** BLoC là **State Management**, không phải Architecture!

```dart
// BLoC + Clean Architecture
class LoginBloc extends Bloc<LoginEvent, LoginState> {
  final SignInUserUseCase _signInUseCase; // ✅ Dùng Use Case
  
  LoginBloc(this._signInUseCase) : super(LoginInitial()) {
    on<LoginSubmitted>(_onLoginSubmitted);
  }
  
  Future<void> _onLoginSubmitted(
    LoginSubmitted event,
    Emitter<LoginState> emit,
  ) async {
    emit(LoginLoading());
    try {
      final user = await _signInUseCase(
        SignInParams(email: event.email, password: event.password),
      );
      emit(LoginSuccess(user));
    } catch (e) {
      emit(LoginFailure(e.toString()));
    }
  }
}
```

---

## 9. Ưu Điểm và Nhược Điểm

### 9.1. Ưu Điểm ✅

#### 1. **Testability - Dễ Kiểm Thử**
```dart
// Test Use Case không cần Flutter, Firebase, etc.
test('should return user when sign in successful', () async {
  // Arrange
  final mockRepo = MockUserRepository();
  final useCase = SignInUserUseCase(mockRepo);
  when(mockRepo.signIn(any, any)).thenAnswer((_) async => testUser);
  
  // Act
  final result = await useCase(params);
  
  // Assert
  expect(result, testUser);
});
```

#### 2. **Independence - Độc Lập**
- Đổi từ Firebase → REST API: Chỉ sửa Data Layer
- Đổi từ Provider → BLoC: Chỉ sửa Presentation Layer
- Đổi từ Flutter → Web: Domain Layer không đổi

#### 3. **Maintainability - Dễ Bảo Trì**
- Code rõ ràng, có cấu trúc
- Mỗi tầng có trách nhiệm riêng
- Dễ tìm bug

#### 4. **Scalability - Dễ Mở Rộng**
- Thêm feature mới không ảnh hưởng code cũ
- Nhiều developer làm việc parallel
- Tái sử dụng code cao

#### 5. **Reusability - Tái Sử Dụng**
```dart
// Domain Layer dùng cho cả Mobile, Web, Desktop
// Chỉ cần implement Data Layer khác nhau
class UserRepositoryMobileImpl implements UserRepository { ... }
class UserRepositoryWebImpl implements UserRepository { ... }
class UserRepositoryDesktopImpl implements UserRepository { ... }
```

### 9.2. Nhược Điểm ❌

#### 1. **Complexity - Phức Tạp**
- Nhiều layer, nhiều file
- Learning curve cao
- Overkill cho app đơn giản

#### 2. **Development Time - Tốn Thời Gian**
- Phải tạo nhiều file (Entity, Model, Repository, Use Case)
- Setup ban đầu lâu
- Cần hiểu rõ architecture

#### 3. **Boilerplate Code**
```dart
// Phải viết nhiều code tương tự
class GetUserUseCase {
  final UserRepository repository;
  Future<User> call(String id) => repository.getUser(id);
}

class GetProductUseCase {
  final ProductRepository repository;
  Future<Product> call(String id) => repository.getProduct(id);
}
```

### 9.3. Khi Nào Nên Dùng?

#### ✅ Nên Dùng Clean Architecture Khi:
- App lớn, phức tạp
- Team nhiều người
- Cần maintain lâu dài
- Cần support nhiều platform
- Business logic phức tạp
- Cần test coverage cao

#### ❌ Không Nên Dùng Khi:
- App đơn giản, CRUD cơ bản
- Prototype, MVP nhanh
- Team nhỏ (1-2 người)
- Deadline gấp
- App ít thay đổi

---

## 10. Best Practices

### 10.1. Domain Layer Best Practices

#### ✅ DO: Keep Domain Pure
```dart
// ✅ ĐÚNG
class UserEntity {
  final String id;
  final String name;
}

// ❌ SAI: Import Flutter
import 'package:flutter/material.dart';
class UserEntity {
  final String id;
  final String name;
  final Color favoriteColor; // ❌
}
```

#### ✅ DO: One Use Case, One Responsibility
```dart
// ✅ ĐÚNG
class SignInUserUseCase { ... }
class SignOutUserUseCase { ... }

// ❌ SAI
class UserAuthUseCase {
  Future<User> signIn() { ... }
  Future<void> signOut() { ... }
}
```

#### ✅ DO: Use Meaningful Names
```dart
// ✅ ĐÚNG
class GetUserByIdUseCase { ... }
class CreateOrderUseCase { ... }
class ValidateEmailUseCase { ... }

// ❌ SAI
class UserUC { ... }
class OrderCase { ... }
class EmailUseCase { ... }
```

#### ✅ DO: Handle Errors Properly
```dart
class GetUserUseCase {
  Future<User> call(String id) async {
    if (id.isEmpty) {
      throw ValidationException('User ID cannot be empty');
    }
    
    try {
      return await _repository.getUser(id);
    } on NetworkException {
      throw NetworkException('No internet connection');
    } on ServerException {
      throw ServerException('Server error');
    }
  }
}
```

### 10.2. Testing Best Practices

#### ✅ DO: Test All Use Cases
```dart
void main() {
  late SignInUserUseCase useCase;
  late MockUserRepository mockRepository;
  
  setUp(() {
    mockRepository = MockUserRepository();
    useCase = SignInUserUseCase(mockRepository);
  });
  
  group('SignInUserUseCase', () {
    test('should call repository with correct params', () async {
      // Test implementation
    });
    
    test('should throw error when email is empty', () async {
      // Test implementation
    });
    
    test('should throw error when password is empty', () async {
      // Test implementation
    });
  });
}
```

### 10.3. Folder Structure Best Practices

```
lib/
├── core/
│   ├── error/
│   │   ├── exceptions.dart
│   │   └── failures.dart
│   ├── usecases/
│   │   └── usecase.dart (base class)
│   └── utils/
│       └── validators.dart
│
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
│
├── data/
│   ├── models/
│   ├── repositories/
│   └── datasources/
│       ├── remote/
│       └── local/
│
├── presentation/
│   ├── blocs/ (hoặc providers/)
│   ├── pages/
│   └── widgets/
│
└── injection_container.dart (Dependency Injection)
```

---

## 📚 Tài Liệu Tham Khảo

### Sách & Bài Viết
1. **Clean Architecture** - Robert C. Martin (Uncle Bob)
2. **The Clean Code Blog** - https://blog.cleancoder.com
3. **Flutter Clean Architecture** - Reso Coder
4. **Domain-Driven Design** - Eric Evans

### Video Tutorials
1. **Reso Coder - Flutter TDD Clean Architecture**
2. **Flutter Explained - Clean Architecture Series**

### GitHub Repositories
1. **flutter-clean-architecture-example** - Best practices
2. **flutter-tdd-clean-architecture** - With testing

---

## 💡 Tóm Tắt Quan Trọng

### 3 Điều Cần Nhớ Về Clean Architecture:
1. **Dependency Rule**: Inner layers không phụ thuộc outer layers
2. **Domain Layer**: Pure Dart, chứa business logic cốt lõi
3. **Use Cases**: Mỗi use case một responsibility duy nhất

### 3 Lợi Ích Lớn Nhất:
1. **Testable**: Dễ test business logic
2. **Independent**: Độc lập framework & tools
3. **Maintainable**: Dễ bảo trì và mở rộng

### 3 Thành Phần Domain Layer:
1. **Entities**: Business objects
2. **Repository Interfaces**: Contracts với Data Layer
3. **Use Cases**: Business logic execution

---

*Tài liệu này được tạo cho Buổi 11 - Advanced Cross-Platform Development*
*Ngày cập nhật: 10/02/2026*

**Happy Coding! 🚀**
