# Buổi 10 – Lý Thuyết: Kiến Trúc MVC và MVVM trong Flutter

> **Môn học:** Advanced Cross-Platform Development  
> **Buổi:** 10  
> **Chủ đề:** Kiến trúc MVC và MVVM – Tổ chức code chuyên nghiệp  
> **Nhóm thuyết trình:** Nhóm 9

---

## Mục Lục

1. [Tại Sao Cần Kiến Trúc Phần Mềm?](#1-tại-sao-cần-kiến-trúc-phần-mềm)
2. [Nguyên Tắc Separation of Concerns](#2-nguyên-tắc-separation-of-concerns)
3. [MVC – Model-View-Controller](#3-mvc)
4. [MVVM – Model-View-ViewModel](#4-mvvm)
5. [So Sánh MVC và MVVM](#5-so-sánh-mvc-và-mvvm)
6. [Khuyến Nghị Chính Thức Của Flutter](#6-khuyến-nghị-chính-thức-của-flutter)
7. [Cấu Trúc Thư Mục MVVM trong Flutter](#7-cấu-trúc-thư-mục-mvvm)
8. [ViewModel Trong Flutter](#8-viewmodel-trong-flutter)
9. [Data Layer: Repository Pattern](#9-data-layer-repository-pattern)
10. [MVVM Là Nền Tảng Cho Clean Architecture](#10-mvvm-là-nền-tảng-cho-clean-architecture)
11. [Tóm Tắt & Checklist](#11-tóm-tắt--checklist)

---

## 1. Tại Sao Cần Kiến Trúc Phần Mềm?

Khi ứng dụng phát triển lớn hơn, việc viết tất cả code trong một file hoặc một widget sẽ gây ra nhiều vấn đề:

| Vấn đề | Mô tả |
|---|---|
| **Code khó đọc** | Hàng nghìn dòng code trong một file → không ai muốn đọc |
| **Khó bảo trì** | Sửa một chỗ → ảnh hưởng nhiều chỗ khác |
| **Khó mở rộng** | Thêm tính năng mới đòi hỏi viết lại code cũ |
| **Khó kiểm thử** | UI và logic trộn lẫn → không thể viết Unit Test |
| **Khó làm việc nhóm** | Nhiều developer sửa cùng file → conflict liên tục |

### Kiến trúc phần mềm giải quyết điều này bằng cách:

- **Phân tách trách nhiệm** (Separation of Concerns)
- **Giảm sự phụ thuộc** giữa các thành phần
- **Tăng khả năng tái sử dụng** code
- **Dễ dàng viết test** cho từng phần

> 💡 **Ghi nhớ:** Kiến trúc KHÔNG phải là về công nghệ cụ thể, mà là về **cách tổ chức code** để dự án dễ bảo trì và mở rộng theo thời gian.

---

## 2. Nguyên Tắc Separation of Concerns

### 2.1 Định nghĩa

**Separation of Concerns (SoC)** – Phân tách Mối quan tâm – là nguyên tắc thiết kế phần mềm trong đó mỗi phần (module/class/file) chỉ chịu trách nhiệm cho **một mối quan tâm duy nhất**.

### 2.2 Áp dụng trong Flutter

Trong một ứng dụng Flutter, ta có thể chia thành 3 tầng chính:

```
┌─────────────────────────────────────────┐
│           PRESENTATION LAYER            │
│  (UI/Widgets - Chỉ hiển thị giao diện) │
├─────────────────────────────────────────┤
│           BUSINESS LOGIC LAYER          │
│  (Xử lý logic, chuyển đổi dữ liệu)    │
├─────────────────────────────────────────┤
│              DATA LAYER                 │
│  (API, Database, Local Storage)         │
└─────────────────────────────────────────┘
```

### 2.3 Ví dụ: Code KHÔNG tuân theo SoC (❌ Sai)

```dart
// ❌ Widget làm quá nhiều việc: UI + Logic + Data
class ProductScreen extends StatefulWidget {
  @override
  _ProductScreenState createState() => _ProductScreenState();
}

class _ProductScreenState extends State<ProductScreen> {
  List<Product> products = [];
  bool isLoading = false;

  @override
  void initState() {
    super.initState();
    _loadProducts(); // Widget gọi trực tiếp API
  }

  Future<void> _loadProducts() async {
    setState(() => isLoading = true);
    
    // ❌ Gọi API trực tiếp trong Widget
    final response = await http.get(Uri.parse('https://api.example.com/products'));
    
    // ❌ Parse JSON trực tiếp trong Widget
    final data = jsonDecode(response.body) as List;
    
    // ❌ Business logic nằm trong Widget
    products = data
        .map((json) => Product.fromJson(json))
        .where((p) => p.price > 0 && p.isActive)
        .toList()
      ..sort((a, b) => b.createdAt.compareTo(a.createdAt));
    
    setState(() => isLoading = false);
  }

  @override
  Widget build(BuildContext context) {
    // UI code...
  }
}
```

### 2.4 Ví dụ: Code tuân theo SoC (✅ Đúng)

```dart
// ✅ Data Layer - Chỉ chịu trách nhiệm gọi API
class ProductApiService {
  Future<List<Product>> fetchProducts() async {
    final response = await http.get(Uri.parse('https://api.example.com/products'));
    final data = jsonDecode(response.body) as List;
    return data.map((json) => Product.fromJson(json)).toList();
  }
}

// ✅ Repository - Chịu trách nhiệm xử lý business logic
class ProductRepository {
  final ProductApiService _apiService;
  ProductRepository(this._apiService);

  Future<List<Product>> getActiveProducts() async {
    final products = await _apiService.fetchProducts();
    return products
        .where((p) => p.price > 0 && p.isActive)
        .toList()
      ..sort((a, b) => b.createdAt.compareTo(a.createdAt));
  }
}

// ✅ ViewModel - Quản lý state cho UI
class ProductViewModel extends ChangeNotifier {
  final ProductRepository _repository;
  List<Product> products = [];
  bool isLoading = false;

  ProductViewModel(this._repository);

  Future<void> loadProducts() async {
    isLoading = true;
    notifyListeners();
    products = await _repository.getActiveProducts();
    isLoading = false;
    notifyListeners();
  }
}

// ✅ View - Chỉ hiển thị UI
class ProductScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final vm = context.watch<ProductViewModel>();
    // Chỉ hiển thị dữ liệu, không có logic
  }
}
```

---

## 3. MVC – Model-View-Controller

### 3.1 Khái niệm

**MVC** (Model-View-Controller) là một trong những mẫu kiến trúc lâu đời nhất, được phát triển từ những năm 1970. Sinh viên đã được tiếp cận MVC trong ASP.NET Core.

```
┌──────────┐      ┌──────────────┐      ┌──────────┐
│   View   │ ◄──► │  Controller  │ ◄──► │  Model   │
│  (Giao   │      │  (Điều phối, │      │  (Dữ     │
│   diện)  │      │  xử lý logic)│      │   liệu)  │
└──────────┘      └──────────────┘      └──────────┘
```

### 3.2 Ba thành phần

| Thành phần | Trách nhiệm | Ví dụ trong Flutter |
|---|---|---|
| **Model** | Chứa dữ liệu và business logic | Các class data: `User`, `Product` |
| **View** | Hiển thị giao diện người dùng | Widgets: `Scaffold`, `ListView`, `Text` |
| **Controller** | Nhận input từ View, xử lý và cập nhật Model | Các class xử lý logic |

### 3.3 Luồng hoạt động của MVC

```
1. User tương tác với View (nhấn nút, nhập text...)
        │
        ▼
2. View gửi thông tin đến Controller
        │
        ▼
3. Controller xử lý logic, cập nhật Model
        │
        ▼
4. Model thay đổi → thông báo cho View
        │
        ▼
5. View cập nhật giao diện theo dữ liệu mới
```

### 3.4 Ví dụ MVC trong Flutter

```dart
// ====== MODEL ======
class TodoModel {
  final String id;
  final String title;
  bool isCompleted;

  TodoModel({
    required this.id,
    required this.title,
    this.isCompleted = false,
  });
}

// ====== CONTROLLER ======
class TodoController {
  final List<TodoModel> _todos = [];

  List<TodoModel> get todos => List.unmodifiable(_todos);

  void addTodo(String title) {
    _todos.add(TodoModel(
      id: DateTime.now().toString(),
      title: title,
    ));
  }

  void toggleTodo(String id) {
    final todo = _todos.firstWhere((t) => t.id == id);
    todo.isCompleted = !todo.isCompleted;
  }

  void removeTodo(String id) {
    _todos.removeWhere((t) => t.id == id);
  }

  int get completedCount => _todos.where((t) => t.isCompleted).length;
  int get totalCount => _todos.length;
}

// ====== VIEW ======
class TodoView extends StatefulWidget {
  @override
  _TodoViewState createState() => _TodoViewState();
}

class _TodoViewState extends State<TodoView> {
  final controller = TodoController();
  final textController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Todo MVC')),
      body: ListView.builder(
        itemCount: controller.todos.length,
        itemBuilder: (context, index) {
          final todo = controller.todos[index];
          return ListTile(
            title: Text(todo.title),
            leading: Checkbox(
              value: todo.isCompleted,
              onChanged: (_) {
                setState(() => controller.toggleTodo(todo.id));
              },
            ),
            trailing: IconButton(
              icon: Icon(Icons.delete),
              onPressed: () {
                setState(() => controller.removeTodo(todo.id));
              },
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            controller.addTodo(textController.text);
            textController.clear();
          });
        },
        child: Icon(Icons.add),
      ),
    );
  }
}
```

### 3.5 Nhược điểm của MVC trong Flutter

| Nhược điểm | Giải thích |
|---|---|
| **Massive Controller** | Controller dễ trở nên cồng kềnh khi feature phức tạp – chứa quá nhiều logic |
| **Tight Coupling** | View và Controller phụ thuộc chặt chẽ vào nhau |
| **Khó Test** | Controller thường phụ thuộc vào View context → khó viết Unit Test |
| **setState() thủ công** | Phải gọi `setState()` thủ công trong View → dễ quên, dễ lỗi |
| **Không reactive** | Không tự động phản ứng khi dữ liệu thay đổi |
| **Không rõ ràng** | Ranh giới giữa Controller và View trong Flutter không rõ ràng vì Widget vừa là View vừa xử lý input |

> ⚠️ **Kết luận:** MVC hoạt động tốt trong Web (ASP.NET, Spring), nhưng **không phù hợp lắm** với Flutter do cơ chế reactive của framework.

---

## 4. MVVM – Model-View-ViewModel

### 4.1 Khái niệm

**MVVM** (Model-View-ViewModel) được Microsoft giới thiệu năm 2005. Đây là kiến trúc được **Flutter chính thức khuyến nghị** sử dụng.

```
┌──────────┐              ┌──────────────┐              ┌──────────┐
│   View   │  observes    │  ViewModel   │    uses      │  Model   │
│  (UI /   │ ◄─────────── │  (UI Logic,  │ ────────────►│ (Data,   │
│  Widgets)│  data binding │  State Mgmt) │              │  Repos)  │
└──────────┘              └──────────────┘              └──────────┘
     │                          ▲
     │      user actions        │
     └──────────────────────────┘
```

### 4.2 Ba thành phần

| Thành phần | Trách nhiệm | Ví dụ trong Flutter |
|---|---|---|
| **Model** | Data Layer: Request data, cache, CRUD | `Repository`, `ApiService`, `DatabaseHelper`, Data classes |
| **View** | Hiển thị UI, nhận tương tác từ user | Widgets: `Scaffold`, `ListView`, `Form` |
| **ViewModel** | Chứa UI State và logic chuyển đổi data → UI state | `ChangeNotifier`, `StateNotifier`, `Cubit`, `Bloc` |

### 4.3 Đặc điểm quan trọng của MVVM

1. **Data Binding / Observation:** View **quan sát** (observe) ViewModel. Khi ViewModel thay đổi state, View tự động cập nhật.
2. **Không biết nhau:** ViewModel **KHÔNG biết** View tồn tại. ViewModel chỉ cung cấp state, không gọi ngược lại View.
3. **Testable:** ViewModel có thể test độc lập mà không cần UI.

```dart
// ViewModel KHÔNG import bất kỳ flutter/material nào
// ViewModel KHÔNG biết View nào đang dùng nó
class ProductViewModel extends ChangeNotifier {
  // Chỉ quản lý state và logic
  List<Product> _products = [];
  bool _isLoading = false;
  String? _errorMessage;
  
  // Getters cho View đọc
  List<Product> get products => _products;
  bool get isLoading => _isLoading;
  String? get errorMessage => _errorMessage;
  
  // Methods cho View gọi
  Future<void> loadProducts() async { ... }
}
```

### 4.4 Luồng hoạt động của MVVM

```
1. User tương tác với View (nhấn nút "Tải sản phẩm")
         │
         ▼
2. View gọi method trong ViewModel:
   viewModel.loadProducts()
         │
         ▼
3. ViewModel gọi Repository (Model layer) để lấy dữ liệu:
   repository.getProducts()
         │
         ▼
4. Repository trả dữ liệu về ViewModel
         │
         ▼
5. ViewModel xử lý dữ liệu, cập nhật State:
   _products = data; _isLoading = false; notifyListeners();
         │
         ▼
6. View tự động nhận State mới → rebuild UI
   (Nhờ Observer pattern / data binding)
```

### 4.5 MVVM với ChangeNotifier (Provider)

```dart
// ====== MODEL (Data Layer) ======

// Data class
class Product {
  final String id;
  final String name;
  final double price;
  final String imageUrl;

  const Product({
    required this.id,
    required this.name,
    required this.price,
    required this.imageUrl,
  });

  factory Product.fromJson(Map<String, dynamic> json) {
    return Product(
      id: json['id'],
      name: json['name'],
      price: (json['price'] as num).toDouble(),
      imageUrl: json['imageUrl'] ?? '',
    );
  }
}

// Repository
class ProductRepository {
  Future<List<Product>> fetchProducts() async {
    // Giả lập API call
    await Future.delayed(const Duration(seconds: 1));
    return [
      Product(id: '1', name: 'iPhone 15', price: 999, imageUrl: ''),
      Product(id: '2', name: 'MacBook Pro', price: 2499, imageUrl: ''),
      Product(id: '3', name: 'AirPods Pro', price: 249, imageUrl: ''),
    ];
  }

  Future<Product> fetchProductById(String id) async {
    final products = await fetchProducts();
    return products.firstWhere((p) => p.id == id);
  }
}

// ====== VIEWMODEL ======
class ProductViewModel extends ChangeNotifier {
  final ProductRepository _repository;

  // State
  List<Product> _products = [];
  Product? _selectedProduct;
  bool _isLoading = false;
  String? _errorMessage;

  // Constructor - inject dependency
  ProductViewModel({ProductRepository? repository})
      : _repository = repository ?? ProductRepository();

  // Getters (View đọc state từ đây)
  List<Product> get products => _products;
  Product? get selectedProduct => _selectedProduct;
  bool get isLoading => _isLoading;
  String? get errorMessage => _errorMessage;
  bool get hasError => _errorMessage != null;

  // Computed properties (chuyển đổi data thành UI-friendly)
  int get productCount => _products.length;
  double get totalValue => _products.fold(0, (sum, p) => sum + p.price);
  String get totalValueFormatted => '\$${totalValue.toStringAsFixed(2)}';

  // ---- Actions (View gọi các method này) ----

  Future<void> loadProducts() async {
    _isLoading = true;
    _errorMessage = null;
    notifyListeners(); // Thông báo View: đang loading

    try {
      _products = await _repository.fetchProducts();
    } catch (e) {
      _errorMessage = 'Không thể tải sản phẩm: ${e.toString()}';
    } finally {
      _isLoading = false;
      notifyListeners(); // Thông báo View: đã xong
    }
  }

  Future<void> selectProduct(String id) async {
    _isLoading = true;
    notifyListeners();

    try {
      _selectedProduct = await _repository.fetchProductById(id);
    } catch (e) {
      _errorMessage = 'Không tìm thấy sản phẩm';
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }

  void clearError() {
    _errorMessage = null;
    notifyListeners();
  }
}

// ====== VIEW ======
class ProductListView extends StatelessWidget {
  const ProductListView({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Sản phẩm – MVVM')),
      body: Consumer<ProductViewModel>(
        builder: (context, viewModel, child) {
          // Loading state
          if (viewModel.isLoading) {
            return const Center(child: CircularProgressIndicator());
          }

          // Error state
          if (viewModel.hasError) {
            return Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Text(viewModel.errorMessage!),
                  ElevatedButton(
                    onPressed: () => viewModel.loadProducts(),
                    child: const Text('Thử lại'),
                  ),
                ],
              ),
            );
          }

          // Success state
          return Column(
            children: [
              // Header: computed properties từ ViewModel
              Padding(
                padding: const EdgeInsets.all(16),
                child: Text(
                  '${viewModel.productCount} sản phẩm • Tổng: ${viewModel.totalValueFormatted}',
                ),
              ),
              // Product list
              Expanded(
                child: ListView.builder(
                  itemCount: viewModel.products.length,
                  itemBuilder: (context, index) {
                    final product = viewModel.products[index];
                    return ListTile(
                      title: Text(product.name),
                      subtitle: Text('\$${product.price}'),
                      onTap: () => viewModel.selectProduct(product.id),
                    );
                  },
                ),
              ),
            ],
          );
        },
      ),
    );
  }
}
```

### 4.6 MVVM với Riverpod

```dart
// ====== VIEWMODEL với Riverpod ======

// State class
class ProductState {
  final List<Product> products;
  final bool isLoading;
  final String? errorMessage;

  const ProductState({
    this.products = const [],
    this.isLoading = false,
    this.errorMessage,
  });

  ProductState copyWith({
    List<Product>? products,
    bool? isLoading,
    String? errorMessage,
  }) {
    return ProductState(
      products: products ?? this.products,
      isLoading: isLoading ?? this.isLoading,
      errorMessage: errorMessage,
    );
  }
}

// ViewModel dùng StateNotifier
class ProductViewModel extends StateNotifier<ProductState> {
  final ProductRepository _repository;

  ProductViewModel(this._repository) : super(const ProductState());

  Future<void> loadProducts() async {
    state = state.copyWith(isLoading: true, errorMessage: null);
    try {
      final products = await _repository.fetchProducts();
      state = state.copyWith(products: products, isLoading: false);
    } catch (e) {
      state = state.copyWith(
        isLoading: false,
        errorMessage: e.toString(),
      );
    }
  }
}

// Provider
final productRepositoryProvider = Provider((ref) => ProductRepository());

final productViewModelProvider =
    StateNotifierProvider<ProductViewModel, ProductState>((ref) {
  final repository = ref.read(productRepositoryProvider);
  return ProductViewModel(repository);
});

// View
class ProductListView extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(productViewModelProvider);
    final viewModel = ref.read(productViewModelProvider.notifier);
    
    // Build UI based on state...
  }
}
```

### 4.7 MVVM với BLoC/Cubit

```dart
// ====== VIEWMODEL dùng Cubit ======

// BLoC/Cubit đóng vai trò ViewModel
class ProductCubit extends Cubit<ProductState> {
  final ProductRepository _repository;

  ProductCubit(this._repository) : super(const ProductState());

  Future<void> loadProducts() async {
    emit(state.copyWith(isLoading: true, errorMessage: null));
    try {
      final products = await _repository.fetchProducts();
      emit(state.copyWith(products: products, isLoading: false));
    } catch (e) {
      emit(state.copyWith(isLoading: false, errorMessage: e.toString()));
    }
  }
}

// View với BlocBuilder
class ProductListView extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<ProductCubit, ProductState>(
      builder: (context, state) {
        // Build UI based on state...
      },
    );
  }
}
```

---

## 5. So Sánh MVC và MVVM

### 5.1 Bảng so sánh chi tiết

| Tiêu chí | MVC | MVVM |
|---|---|---|
| **Năm ra đời** | 1979 | 2005 |
| **Tầng trung gian** | Controller | ViewModel |
| **Chiều giao tiếp** | View ↔ Controller ↔ Model | View → ViewModel → Model |
| **Data Binding** | Không có (thủ công) | Có (tự động qua Observer) |
| **View biết Controller?** | ✅ Có | ✅ Có (gọi method) |
| **Controller/VM biết View?** | ✅ Có (MVC truyền thống) | ❌ Không (chỉ cung cấp State) |
| **Testability** | Trung bình | Cao |
| **Phù hợp với Flutter** | ❌ Không tối ưu | ✅ Rất phù hợp |
| **Reactive** | Không | Có (nhờ Observer pattern) |
| **Scalability** | Trung bình | Cao |

### 5.2 So sánh trực quan

```
MVC:
┌────┐     ┌────────────┐     ┌───────┐
│View│ ←──►│ Controller │ ←──►│ Model │
└────┘     └────────────┘     └───────┘
           ↑ Massive!
           │ Quá tải logic

MVVM:
┌────┐ observes ┌───────────┐  uses  ┌───────┐
│View│ ◄─────── │ ViewModel │ ──────►│ Model │
└────┘          └───────────┘        └───────┘
  │    actions     ▲
  └────────────────┘
  Tách biệt rõ ràng, dễ test
```

### 5.3 Khi nào dùng cái nào?

| Tình huống | Khuyên dùng |
|---|---|
| Ứng dụng Flutter mới | MVVM |
| Prototype nhanh, rất đơn giản | MVC (hoặc không cần kiến trúc) |
| Dự án lớn, nhiều developer | MVVM |
| Cần viết Unit Test | MVVM |
| Đã quen MVC từ Web | Chuyển sang MVVM khi làm Flutter |

---

## 6. Khuyến Nghị Chính Thức Của Flutter

### 6.1 Flutter Architecture Guide

Flutter chính thức khuyến nghị sử dụng MVVM (hoặc các biến thể của nó) trong tài liệu [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide).

Các nguyên tắc cốt lõi:

1. **Separation of Concerns** – Mỗi class chỉ làm một việc
2. **Drive UI from data** – UI được điều khiển bởi data (reactive)
3. **Single Source of Truth** – Mỗi loại data chỉ có một nguồn duy nhất
4. **Unidirectional Data Flow** – Dữ liệu đi một chiều: Data → ViewModel → View

### 6.2 Kiến trúc khuyến nghị bởi Flutter

```
┌─────────────────────────────────────────────────┐
│                   UI LAYER                       │
│   ┌────────┐         ┌──────────────┐           │
│   │  View  │ ◄────── │  ViewModel   │           │
│   │(Widget)│ action  │(ChangeNotifier│           │
│   └────────┘ ──────► │ / Cubit)     │           │
│                      └──────┬───────┘           │
├─────────────────────────────┼───────────────────┤
│                   DATA LAYER│                    │
│                      ┌──────▼───────┐           │
│                      │  Repository  │           │
│                      └──────┬───────┘           │
│                 ┌───────────┼───────────┐       │
│          ┌──────▼──┐  ┌─────▼────┐            │
│          │   API   │  │  Local   │              │
│          │ Service │  │   DB     │              │
│          └─────────┘  └──────────┘              │
└─────────────────────────────────────────────────┘
```

### 6.3 Vai trò từng tầng

| Tầng | Class | Trách nhiệm |
|---|---|---|
| **UI Layer** | View (Widget) | Hiển thị UI, nhận user input |
| **UI Layer** | ViewModel | Giữ UI State, cung cấp methods cho View gọi |
| **Data Layer** | Repository | Là "cửa ngõ" duy nhất để truy cập data |
| **Data Layer** | Service/DataSource | Gọi API, đọc/ghi database |

---

## 7. Cấu Trúc Thư Mục MVVM trong Flutter

### 7.1 Cấu trúc theo Feature (Khuyến nghị)

```
lib/
├── main.dart
├── app.dart
├── core/                        # Code dùng chung
│   ├── constants/
│   │   └── api_constants.dart
│   ├── theme/
│   │   └── app_theme.dart
│   └── utils/
│       └── validators.dart
├── data/                        # DATA LAYER
│   ├── models/                  # Data classes
│   │   ├── product.dart
│   │   └── user.dart
│   ├── repositories/            # Repository implementations
│   │   ├── product_repository.dart
│   │   └── user_repository.dart
│   └── services/                # API / Local DB
│       ├── api_service.dart
│       └── database_service.dart
└── features/                    # UI LAYER (theo feature)
    ├── product/
    │   ├── viewmodels/
    │   │   └── product_viewmodel.dart
    │   └── views/
    │       ├── product_list_view.dart
    │       └── product_detail_view.dart
    ├── cart/
    │   ├── viewmodels/
    │   │   └── cart_viewmodel.dart
    │   └── views/
    │       └── cart_view.dart
    └── auth/
        ├── viewmodels/
        │   └── auth_viewmodel.dart
        └── views/
            ├── login_view.dart
            └── register_view.dart
```

### 7.2 Quy tắc đặt tên

| Loại | Convention | Ví dụ |
|---|---|---|
| **Model** | `snake_case.dart` | `product.dart`, `user.dart` |
| **ViewModel** | `feature_viewmodel.dart` | `product_viewmodel.dart` |
| **View** | `feature_action_view.dart` | `product_list_view.dart` |
| **Repository** | `feature_repository.dart` | `product_repository.dart` |
| **Service** | `feature_service.dart` | `api_service.dart` |

---

## 8. ViewModel Trong Flutter

### 8.1 ViewModel làm gì?

ViewModel **chuyển đổi** dữ liệu thô (raw data) thành **UI State** mà View có thể hiển thị trực tiếp.

```dart
// Raw data từ API
class ProductApiResponse {
  final String name;
  final int priceInCents;      // 99900 (cents)
  final String createdAt;      // "2024-01-15T10:30:00Z"
  final bool isAvailable;
  final int stockCount;
}

// ViewModel chuyển đổi thành UI-friendly state
class ProductViewModel extends ChangeNotifier {
  // UI State
  String get displayPrice => '\$${(product.priceInCents / 100).toStringAsFixed(2)}';
  String get formattedDate => DateFormat('dd/MM/yyyy').format(DateTime.parse(product.createdAt));
  String get availabilityText => product.isAvailable ? 'Còn hàng' : 'Hết hàng';
  Color get availabilityColor => product.isAvailable ? Colors.green : Colors.red;
  String get stockText => 'Còn ${product.stockCount} sản phẩm';
  bool get canAddToCart => product.isAvailable && product.stockCount > 0;
}
```

### 8.2 ViewModel KHÔNG nên làm gì

| ❌ Không nên | ✅ Nên |
|---|---|
| Import `flutter/material.dart` | Chỉ import `foundation.dart` (cho ChangeNotifier) |
| Trực tiếp gọi `Navigator` | Trả về state, View tự xử lý navigation |
| Hiển thị `Dialog`/`Snackbar` | Cung cấp `errorMessage`, View tự hiển thị |
| Giữ reference đến `BuildContext` | Không phụ thuộc vào Flutter UI framework |
| Gọi trực tiếp API | Gọi thông qua Repository |

### 8.3 Các loại State trong ViewModel

```dart
// Cách 1: Multiple fields
class ProductViewModel extends ChangeNotifier {
  List<Product> _products = [];
  bool _isLoading = false;
  String? _error;
  // ...
}

// Cách 2: Sealed class (Khuyến nghị cho trường hợp phức tạp)
sealed class ProductUiState {}

class ProductInitial extends ProductUiState {}
class ProductLoading extends ProductUiState {}
class ProductLoaded extends ProductUiState {
  final List<Product> products;
  ProductLoaded(this.products);
}
class ProductError extends ProductUiState {
  final String message;
  ProductError(this.message);
}
```

---

## 9. Data Layer: Repository Pattern

### 9.1 Repository là gì?

**Repository** là tầng trung gian giữa ViewModel và Data Source (API, Database). Repository giúp:

- **Trừu tượng hóa** nguồn dữ liệu (ViewModel không cần biết data đến từ API hay local DB).
- **Cache** dữ liệu khi cần.
- **Kết hợp** nhiều nguồn dữ liệu (API + Cache).

### 9.2 Cấu trúc Repository

```dart
// Abstract Repository (định nghĩa giao diện)
abstract class ProductRepository {
  Future<List<Product>> getProducts();
  Future<Product> getProductById(String id);
  Future<void> addProduct(Product product);
  Future<void> deleteProduct(String id);
}

// Concrete Repository (triển khai cụ thể)
class ProductRepositoryImpl implements ProductRepository {
  final ApiService _apiService;
  final DatabaseService _dbService;
  
  // Cache
  List<Product>? _cachedProducts;

  ProductRepositoryImpl(this._apiService, this._dbService);

  @override
  Future<List<Product>> getProducts() async {
    // Kiểm tra cache trước
    if (_cachedProducts != null) return _cachedProducts!;
    
    try {
      // Thử lấy từ API
      final products = await _apiService.fetchProducts();
      _cachedProducts = products;
      // Lưu vào local DB để dùng offline
      await _dbService.saveProducts(products);
      return products;
    } catch (e) {
      // Fallback: đọc từ local DB
      return await _dbService.getProducts();
    }
  }
}
```

### 9.3 Luồng dữ liệu đầy đủ

```
View                ViewModel              Repository           Service
  │                    │                      │                    │
  │ onTap "Load"       │                      │                    │
  ├───────────────────►│                      │                    │
  │                    │  getProducts()       │                    │
  │                    ├─────────────────────►│                    │
  │                    │                      │ fetchProducts()    │
  │                    │                      ├───────────────────►│
  │                    │                      │                    │ HTTP GET
  │                    │                      │  List<Product>     │
  │                    │                      │◄───────────────────┤
  │                    │  List<Product>       │                    │
  │                    │◄─────────────────────┤                    │
  │  notifyListeners() │                      │                    │
  │◄───────────────────┤                      │                    │
  │  rebuild UI        │                      │                    │
```

---

## 10. MVVM Là Nền Tảng Cho Clean Architecture

### 10.1 Từ MVVM đến Clean Architecture

MVVM là bước đệm quan trọng. Clean Architecture mở rộng MVVM bằng cách thêm:

- **Domain Layer** (Use Cases / Interactors)
- **Dependency Injection** rõ ràng hơn
- **Dependency Rule** (tầng trong không phụ thuộc tầng ngoài)

```
Clean Architecture = MVVM + Domain Layer + Dependency Inversion

┌─────────────────────────────────────────┐
│            PRESENTATION                  │
│    (View + ViewModel) ← Same as MVVM    │
├─────────────────────────────────────────┤
│              DOMAIN (Mới!)              │
│    (Use Cases, Entities, Abstractions)  │
├─────────────────────────────────────────┤
│               DATA                       │
│    (Repository Impl + Data Sources)     │
└─────────────────────────────────────────┘
```

### 10.2 Lộ trình học tập

```
setState() → Provider → Riverpod/BLoC → MVVM → Clean Architecture
   (đơn giản)                            (bây giờ)    (Buổi tiếp theo)
```

> 💡 **Tip:** Nắm vững MVVM trước khi học Clean Architecture. Nếu bạn hiểu rõ 3 tầng (View – ViewModel – Model) thì Clean Architecture chỉ là thêm 1 tầng nữa (Domain).

---

## 11. Tóm Tắt & Checklist

### Các khái niệm cốt lõi cần nắm

- [ ] **Separation of Concerns** là gì và tại sao quan trọng.
- [ ] **MVC** gồm 3 thành phần: Model, View, Controller.
- [ ] **Nhược điểm MVC** trong Flutter: Massive Controller, tight coupling, khó test.
- [ ] **MVVM** gồm 3 thành phần: Model, View, ViewModel.
- [ ] **ViewModel** chuyển đổi raw data → UI State.
- [ ] **Data Binding/Observer Pattern** giúp View tự động cập nhật khi ViewModel thay đổi.
- [ ] **ViewModel không biết View** – đây là điểm khác biệt lớn nhất so với MVC.
- [ ] **Repository Pattern** giúp trừu tượng hóa nguồn dữ liệu.
- [ ] **Flutter khuyến nghị MVVM** làm kiến trúc chính.
- [ ] **MVVM là nền tảng** cho Clean Architecture.

### ViewModel có thể triển khai bằng

| Cách triển khai | Package |
|---|---|
| `ChangeNotifier` | `provider` |
| `StateNotifier` | `riverpod` |
| `Cubit` / `Bloc` | `flutter_bloc` |
| `Notifier` | `riverpod` (Riverpod 2.0+) |

### Cấu trúc MVVM cần nhớ

```
lib/
├── data/           ← Model Layer (Repository, Service, Data class)
│   ├── models/
│   ├── repositories/
│   └── services/
└── features/       ← UI Layer (View + ViewModel)
    └── feature_x/
        ├── viewmodels/
        └── views/
```

---

## Tài Liệu Tham Khảo

| # | Tên | Link |
|---|---|---|
| [1] | Guide to app architecture (Flutter) | https://docs.flutter.dev/app-architecture/guide |
| [2] | MVVM Design Pattern | https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel |
| [3] | Flutter App Architecture with Riverpod | https://codewithandrea.com/articles/flutter-app-architecture-riverpod-introduction/ |
| [4] | MVC vs MVVM | https://www.geeksforgeeks.org/difference-between-mvc-and-mvvm-architecture-pattern-in-android/ |
| [5] | Separation of Concerns | https://en.wikipedia.org/wiki/Separation_of_concerns |

---

*Tài liệu được tạo cho Buổi 10 – Khóa Advanced Cross-Platform Development*  
*Cập nhật: 2026*
