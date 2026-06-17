# Lý Thuyết Buổi 13 - Dependency Injection (DI) và Service Locator

## Mục Lục
1. [Giới Thiệu](#1-giới-thiệu)
2. [Dependency Injection Là Gì?](#2-dependency-injection-là-gì)
3. [Tại Sao Cần DI Trong Clean Architecture?](#3-tại-sao-cần-di-trong-clean-architecture)
4. [Dependency Inversion Principle (DIP)](#4-dependency-inversion-principle-dip)
5. [Service Locator Pattern](#5-service-locator-pattern)
6. [GetIt - Service Locator Cho Flutter](#6-getit---service-locator-cho-flutter)
7. [DI Với Riverpod](#7-di-với-riverpod)
8. [So Sánh Các Phương Pháp DI](#8-so-sánh-các-phương-pháp-di)
9. [Best Practices](#9-best-practices)

---

## 1. Giới Thiệu

**Dependency Injection (DI)** là một design pattern quan trọng trong phát triển phần mềm, đặc biệt khi áp dụng Clean Architecture. DI giúp quản lý các phụ thuộc (dependencies) giữa các thành phần trong ứng dụng một cách hiệu quả và linh hoạt.

### Vấn Đề Khi Không Có DI

```dart
// ❌ Bad Practice - Tight Coupling
class TodoBloc {
  // Tạo dependency trực tiếp
  final TodoRepository repository = TodoRepositoryImpl();
  
  void loadTodos() {
    final todos = repository.getTodos();
    // ...
  }
}
```

**Vấn đề:**
- Tight coupling (ràng buộc chặt chẽ) giữa TodoBloc và TodoRepositoryImpl
- Khó test vì không thể thay thế repository bằng mock
- Khó thay đổi implementation (ví dụ: từ API sang local database)
- Vi phạm Dependency Inversion Principle

---

## 2. Dependency Injection Là Gì?

**Dependency Injection** là kỹ thuật cung cấp các dependencies (phụ thuộc) cho một object từ bên ngoài thay vì để object tự tạo ra chúng.

### Các Loại Dependency Injection

#### 2.1. Constructor Injection (Khuyến khích)

```dart
// ✅ Good Practice - Constructor Injection
class TodoBloc {
  final TodoRepository repository;
  
  // Dependency được inject qua constructor
  TodoBloc(this.repository);
  
  void loadTodos() {
    final todos = repository.getTodos();
    // ...
  }
}
```

**Ưu điểm:**
- Dependencies rõ ràng và bắt buộc
- Dễ test
- Immutable sau khi khởi tạo

#### 2.2. Setter Injection

```dart
class TodoBloc {
  late TodoRepository repository;
  
  void setRepository(TodoRepository repo) {
    repository = repo;
  }
}
```

**Nhược điểm:**
- Dependencies có thể null
- Khó đảm bảo object được khởi tạo đầy đủ

#### 2.3. Interface/Method Injection

```dart
class TodoService {
  void processTodos(TodoRepository repository) {
    final todos = repository.getTodos();
    // ...
  }
}
```

---

## 3. Tại Sao Cần DI Trong Clean Architecture?

### 3.1. Tuân Thủ Dependency Rule

Clean Architecture yêu cầu dependencies phải hướng từ ngoài vào trong:

```
Presentation → Domain ← Data
```

```dart
// Domain Layer - Abstract
abstract class TodoRepository {
  Future<List<Todo>> getTodos();
}

// Data Layer - Implementation
class TodoRepositoryImpl implements TodoRepository {
  final TodoRemoteDataSource remoteDataSource;
  
  TodoRepositoryImpl(this.remoteDataSource);
  
  @override
  Future<List<Todo>> getTodos() async {
    return await remoteDataSource.fetchTodos();
  }
}

// Presentation Layer - Sử dụng abstraction
class TodoBloc {
  final TodoRepository repository; // Phụ thuộc vào abstraction
  
  TodoBloc(this.repository);
}
```

### 3.2. Tăng Khả Năng Test

```dart
// Test với mock repository
void main() {
  test('should load todos', () {
    // Arrange
    final mockRepository = MockTodoRepository();
    final bloc = TodoBloc(mockRepository);
    
    when(mockRepository.getTodos())
        .thenAnswer((_) async => [Todo(id: '1', title: 'Test')]);
    
    // Act
    bloc.loadTodos();
    
    // Assert
    verify(mockRepository.getTodos()).called(1);
  });
}
```

### 3.3. Dễ Dàng Thay Đổi Implementation

```dart
// Development - sử dụng fake data
final repository = FakeTodoRepository();

// Production - sử dụng API thật
final repository = TodoRepositoryImpl(
  remoteDataSource: TodoRemoteDataSourceImpl(),
);

// Testing - sử dụng mock
final repository = MockTodoRepository();
```

---

## 4. Dependency Inversion Principle (DIP)

DIP là nguyên tắc "D" trong SOLID principles:

> **"High-level modules should not depend on low-level modules. Both should depend on abstractions."**

### Giải Thích

```dart
// ❌ Vi phạm DIP
class OrderService {
  final MySQLDatabase database = MySQLDatabase(); // Depend on concrete
  
  void saveOrder(Order order) {
    database.insert(order);
  }
}

// ✅ Tuân thủ DIP
abstract class Database {
  void insert(dynamic data);
}

class MySQLDatabase implements Database {
  @override
  void insert(dynamic data) {
    // MySQL implementation
  }
}

class OrderService {
  final Database database; // Depend on abstraction
  
  OrderService(this.database);
  
  void saveOrder(Order order) {
    database.insert(order);
  }
}
```

### Trong Clean Architecture

```
┌─────────────────┐
│  Presentation   │ ──┐
└─────────────────┘   │
                      ├──→ ┌─────────────┐
┌─────────────────┐   │    │   Domain    │
│      Data       │ ──┘    │ (Abstract)  │
└─────────────────┘        └─────────────┘
```

Cả Presentation và Data đều phụ thuộc vào Domain (abstraction).

---

## 5. Service Locator Pattern

**Service Locator** là một design pattern cung cấp một registry trung tâm để lưu trữ và truy xuất các dependencies.

### Khái Niệm

```dart
// Service Locator
class ServiceLocator {
  static final Map<Type, dynamic> _services = {};
  
  static void register<T>(T service) {
    _services[T] = service;
  }
  
  static T get<T>() {
    return _services[T] as T;
  }
}

// Sử dụng
void main() {
  // Đăng ký
  ServiceLocator.register<TodoRepository>(TodoRepositoryImpl());
  
  // Truy xuất
  final repository = ServiceLocator.get<TodoRepository>();
}
```

### Ưu & Nhược Điểm

**Ưu điểm:**
- Đơn giản, dễ sử dụng
- Tập trung quản lý dependencies
- Giảm boilerplate code

**Nhược điểm:**
- Dependencies không rõ ràng (hidden dependencies)
- Khó trace bugs
- Runtime errors nếu quên đăng ký
- Vi phạm một số nguyên tắc SOLID

---

## 6. GetIt - Service Locator Cho Flutter

**GetIt** là thư viện Service Locator phổ biến nhất cho Flutter.

### 6.1. Cài Đặt

```yaml
dependencies:
  get_it: ^7.6.0
```

### 6.2. Các Loại Registration

#### Singleton

```dart
final getIt = GetIt.instance;

// Đăng ký singleton - tạo ngay
getIt.registerSingleton<TodoRepository>(TodoRepositoryImpl());

// Lazy Singleton - tạo khi cần
getIt.registerLazySingleton<TodoRepository>(
  () => TodoRepositoryImpl(),
);
```

#### Factory

```dart
// Tạo instance mới mỗi lần get
getIt.registerFactory<TodoBloc>(
  () => TodoBloc(getIt<TodoRepository>()),
);
```

### 6.3. Truy Xuất Dependencies

```dart
// Cách 1: Sử dụng getIt
final repository = getIt<TodoRepository>();

// Cách 2: Sử dụng get method
final repository = getIt.get<TodoRepository>();

// Cách 3: Call notation
final repository = getIt.call<TodoRepository>();
```

### 6.4. Async Registration

```dart
Future<void> setupLocator() async {
  // Đăng ký async dependency
  getIt.registerSingletonAsync<Database>(
    () async => await Database.initialize(),
  );
  
  // Chờ tất cả async registrations hoàn thành
  await getIt.allReady();
}
```

### 6.5. Named Instances

```dart
// Đăng ký với tên
getIt.registerSingleton<Database>(
  MySQLDatabase(),
  instanceName: 'mysql',
);

getIt.registerSingleton<Database>(
  PostgresDatabase(),
  instanceName: 'postgres',
);

// Truy xuất
final mysql = getIt<Database>(instanceName: 'mysql');
```

---

## 7. DI Với Riverpod

Riverpod là một framework quản lý state kiêm DI container.

### 7.1. Provider Là Dependencies

```dart
// Định nghĩa provider = Đăng ký dependency
final todoRepositoryProvider = Provider<TodoRepository>((ref) {
  return TodoRepositoryImpl(
    remoteDataSource: ref.watch(todoRemoteDataSourceProvider),
  );
});

// Sử dụng
class TodoScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final repository = ref.watch(todoRepositoryProvider);
    // ...
  }
}
```

### 7.2. Các Loại Provider

```dart
// Provider - Immutable dependency
final configProvider = Provider<Config>((ref) => Config());

// StateProvider - Mutable state
final counterProvider = StateProvider<int>((ref) => 0);

// FutureProvider - Async dependency
final userProvider = FutureProvider<User>((ref) async {
  return await fetchUser();
});

// StreamProvider - Stream dependency
final messagesProvider = StreamProvider<Message>((ref) {
  return messageStream();
});

// StateNotifierProvider - Complex state
final todoListProvider = StateNotifierProvider<TodoNotifier, List<Todo>>((ref) {
  return TodoNotifier(ref.watch(todoRepositoryProvider));
});
```

### 7.3. Dependency Injection Trong Riverpod

```dart
// Data Source
final todoRemoteDataSourceProvider = Provider<TodoRemoteDataSource>((ref) {
  return TodoRemoteDataSourceImpl();
});

// Repository (inject data source)
final todoRepositoryProvider = Provider<TodoRepository>((ref) {
  return TodoRepositoryImpl(
    remoteDataSource: ref.watch(todoRemoteDataSourceProvider),
  );
});

// Use Case (inject repository)
final getTodosUseCaseProvider = Provider<GetTodosUseCase>((ref) {
  return GetTodosUseCase(
    repository: ref.watch(todoRepositoryProvider),
  );
});

// BLoC/Notifier (inject use case)
final todoNotifierProvider = StateNotifierProvider<TodoNotifier, TodoState>((ref) {
  return TodoNotifier(
    getTodosUseCase: ref.watch(getTodosUseCaseProvider),
  );
});
```

---

## 8. So Sánh Các Phương Pháp DI

| Tiêu Chí | GetIt | Riverpod | Constructor Injection |
|----------|-------|----------|----------------------|
| **Độ phức tạp** | Thấp | Trung bình | Cao |
| **Type safety** | Runtime | Compile-time | Compile-time |
| **Dependencies rõ ràng** | ❌ Hidden | ✅ Explicit | ✅ Explicit |
| **Test** | Trung bình | Dễ | Dễ |
| **Boilerplate** | Ít | Trung bình | Nhiều |
| **Phù hợp** | App nhỏ, đơn giản | App vừa/lớn | App lớn, enterprise |

### 8.1. GetIt

**Khi nào dùng:**
- Dự án nhỏ, đơn giản
- Team mới làm quen với DI
- Cần setup nhanh

**Ví dụ:**
```dart
void main() {
  setupLocator();
  runApp(MyApp());
}

void setupLocator() {
  getIt.registerLazySingleton<TodoRepository>(() => TodoRepositoryImpl());
  getIt.registerFactory<TodoBloc>(() => TodoBloc(getIt()));
}
```

### 8.2. Riverpod

**Khi nào dùng:**
- Dự án vừa và lớn
- Cần quản lý state + DI
- Ưu tiên compile-time safety

**Ví dụ:**
```dart
final todoRepositoryProvider = Provider<TodoRepository>((ref) {
  return TodoRepositoryImpl();
});

final todoBlocProvider = StateNotifierProvider<TodoBloc, TodoState>((ref) {
  return TodoBloc(ref.watch(todoRepositoryProvider));
});
```

### 8.3. Pure Constructor Injection

**Khi nào dùng:**
- Enterprise applications
- Cần tách biệt hoàn toàn DI container
- Team có kinh nghiệm

**Ví dụ:**
```dart
class AppDependencies {
  final TodoRepository todoRepository;
  final UserRepository userRepository;
  
  AppDependencies({
    required this.todoRepository,
    required this.userRepository,
  });
  
  factory AppDependencies.create() {
    final todoRepo = TodoRepositoryImpl();
    final userRepo = UserRepositoryImpl();
    
    return AppDependencies(
      todoRepository: todoRepo,
      userRepository: userRepo,
    );
  }
}
```

---

## 9. Best Practices

### 9.1. Nguyên Tắc Chung

1. **Ưu tiên Constructor Injection**
   - Dependencies rõ ràng
   - Immutable
   - Dễ test

2. **Đăng ký tất cả dependencies ở một nơi**
   ```dart
   // di/service_locator.dart
   void setupDependencies() {
     // Data sources
     getIt.registerLazySingleton<TodoRemoteDataSource>(...);
     
     // Repositories
     getIt.registerLazySingleton<TodoRepository>(...);
     
     // Use cases
     getIt.registerLazySingleton<GetTodosUseCase>(...);
     
     // BLoCs
     getIt.registerFactory<TodoBloc>(...);
   }
   ```

3. **Phụ thuộc vào abstractions, không phải implementations**
   ```dart
   // ✅ Good
   final TodoRepository repository;
   
   // ❌ Bad
   final TodoRepositoryImpl repository;
   ```

### 9.2. Với GetIt

1. **Sử dụng Lazy Singleton cho services**
   ```dart
   getIt.registerLazySingleton<ApiService>(() => ApiService());
   ```

2. **Sử dụng Factory cho BLoCs/Controllers**
   ```dart
   getIt.registerFactory<TodoBloc>(() => TodoBloc(getIt()));
   ```

3. **Tổ chức theo layers**
   ```dart
   void setupDependencies() {
     _registerDataSources();
     _registerRepositories();
     _registerUseCases();
     _registerBlocs();
   }
   ```

### 9.3. Với Riverpod

1. **Tách providers theo layers**
   ```dart
   // data/providers.dart
   final todoRemoteDataSourceProvider = Provider<TodoRemoteDataSource>(...);
   
   // domain/providers.dart
   final todoRepositoryProvider = Provider<TodoRepository>(...);
   ```

2. **Sử dụng family cho parameterized providers**
   ```dart
   final todoProvider = FutureProvider.family<Todo, String>((ref, id) async {
     final repository = ref.watch(todoRepositoryProvider);
     return await repository.getTodoById(id);
   });
   ```

### 9.4. Testing

1. **Override dependencies trong test**
   ```dart
   // Với GetIt
   setUp(() {
     getIt.registerFactory<TodoRepository>(() => MockTodoRepository());
   });
   
   // Với Riverpod
   testWidgets('test', (tester) async {
     await tester.pumpWidget(
       ProviderScope(
         overrides: [
           todoRepositoryProvider.overrideWithValue(MockTodoRepository()),
         ],
         child: MyApp(),
       ),
     );
   });
   ```

---

## 10. Tổ Chức DI Theo Module

Khi ứng dụng lớn lên, file `injection_container.dart` sẽ rất dài. Cách tốt hơn là **tách theo tầng**:

```
lib/
└── di/
    ├── injection_container.dart   ← entry point, gọi các module
    ├── data_module.dart           ← đăng ký Data Layer
    ├── domain_module.dart         ← đăng ký Domain Layer
    └── presentation_module.dart   ← đăng ký Presentation Layer
```

```dart
// di/data_module.dart
void registerDataModule(GetIt sl) {
  // Data Sources
  sl.registerLazySingleton<TodoRemoteDataSource>(
    () => TodoRemoteDataSourceMockImpl(),
  );
  sl.registerLazySingleton<TodoLocalDataSource>(
    () => TodoLocalDataSourceImpl(sharedPreferences: sl()),
  );

  // Repositories
  sl.registerLazySingleton<TodoRepository>(
    () => TodoRepositoryImpl(
      remoteDataSource: sl(),
      localDataSource: sl(),
    ),
  );
}
```

```dart
// di/domain_module.dart
void registerDomainModule(GetIt sl) {
  sl.registerFactory(() => GetTodosUseCase(repository: sl()));
  sl.registerFactory(() => CreateTodoUseCase(repository: sl()));
  sl.registerFactory(() => UpdateTodoUseCase(repository: sl()));
  sl.registerFactory(() => DeleteTodoUseCase(repository: sl()));
}
```

```dart
// di/presentation_module.dart
void registerPresentationModule(GetIt sl) {
  sl.registerFactory(
    () => TodoBloc(
      getTodosUseCase: sl(),
      createTodoUseCase: sl(),
      updateTodoUseCase: sl(),
      deleteTodoUseCase: sl(),
    ),
  );
}
```

```dart
// di/injection_container.dart
final sl = GetIt.instance;

Future<void> setupDependencies() async {
  // Đăng ký external dependencies trước
  final sharedPreferences = await SharedPreferences.getInstance();
  sl.registerSingleton<SharedPreferences>(sharedPreferences);

  // Đăng ký theo thứ tự phụ thuộc: Data → Domain → Presentation
  registerDataModule(sl);
  registerDomainModule(sl);
  registerPresentationModule(sl);
}
```

---

## 11. registerFactoryParam - Factory Có Tham Số

Đôi khi một Factory cần tham số để tạo instance (ví dụ: ID, config):

```dart
// Đăng ký factory với 1 tham số
getIt.registerFactoryParam<TodoDetailBloc, String, void>(
  (todoId, _) => TodoDetailBloc(
    getTodoByIdUseCase: sl(),
    todoId: todoId,
  ),
);

// Sử dụng: truyền tham số khi get
final bloc = getIt<TodoDetailBloc>(param1: 'todo-123');
```

```dart
// Đăng ký factory với 2 tham số
getIt.registerFactoryParam<FilteredTodoBloc, String, bool>(
  (userId, showCompleted) => FilteredTodoBloc(
    userId: userId,
    showCompleted: showCompleted,
    repository: sl(),
  ),
);

// Sử dụng
final bloc = getIt<FilteredTodoBloc>(param1: 'user-1', param2: true);
```

---

## 12. injectable - Tự Động Generate DI Code

Package **`injectable`** kết hợp với **`get_it`** dùng **code generation** (annotation) để tự động tạo file đăng ký DI, giúp giảm boilerplate.

### 12.1. Cài đặt

```yaml
# pubspec.yaml
dependencies:
  get_it: ^7.6.0
  injectable: ^2.3.0

dev_dependencies:
  injectable_generator: ^2.4.0
  build_runner: ^2.4.0
```

### 12.2. Cách dùng

```dart
// di/injection.dart
import 'package:get_it/get_it.dart';
import 'package:injectable/injectable.dart';
import 'injection.config.dart'; // file được auto-generate

final getIt = GetIt.instance;

@InjectableInit()
Future<void> configureDependencies() => getIt.init();
```

```dart
// Đánh dấu class bằng annotation
@lazySingleton                           // → registerLazySingleton
class TodoRemoteDataSourceMockImpl implements TodoRemoteDataSource {
  // ...
}

@LazySingleton(as: TodoRepository)      // → registerLazySingleton với type
class TodoRepositoryImpl implements TodoRepository {
  final TodoRemoteDataSource remoteDataSource;
  TodoRepositoryImpl(this.remoteDataSource); // injectable tự inject
  // ...
}

@injectable                              // → registerFactory
class GetTodosUseCase {
  final TodoRepository repository;
  GetTodosUseCase(this.repository);
  // ...
}

@injectable
class TodoBloc extends Bloc<TodoEvent, TodoState> {
  final GetTodosUseCase getTodosUseCase;
  TodoBloc(this.getTodosUseCase) : super(TodoInitial()) { /* ... */ }
}
```

```bash
# Chạy code generation
dart run build_runner build --delete-conflicting-outputs
```

> **Kết quả:** `injectable` tự động tạo file `injection.config.dart` với toàn bộ logic đăng ký DI. Bạn chỉ cần thêm annotation, không cần viết tay.

---

## 13. ProviderScope & Setup Riverpod Trong main.dart

Với Riverpod, **`ProviderScope`** là container chứa toàn bộ providers, phải đặt ở root của widget tree:

```dart
// main.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(
    const ProviderScope( // ⭐ Bắt buộc - bọc toàn bộ app
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Clean Architecture App',
      home: const TodoPage(),
    );
  }
}
```

### Override Provider cho môi trường khác nhau

```dart
// Development
void main() {
  runApp(
    ProviderScope(
      overrides: [
        // Override data source để dùng mock
        todoRemoteDataSourceProvider.overrideWithValue(
          TodoRemoteDataSourceMockImpl(),
        ),
      ],
      child: const MyApp(),
    ),
  );
}

// Production
void main() {
  runApp(
    const ProviderScope(
      // Không override → dùng implementation thật
      child: MyApp(),
    ),
  );
}
```

---

## 14. Reset GetIt Trong Testing

Khi viết unit test, cần reset GetIt giữa các test để tránh state bị giữ lại:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:get_it/get_it.dart';
import 'package:mockito/mockito.dart';

final getIt = GetIt.instance;

// Mock class
class MockTodoRepository extends Mock implements TodoRepository {}

void main() {
  late MockTodoRepository mockRepository;
  late GetTodosUseCase useCase;

  setUp(() {
    // Reset toàn bộ GetIt trước mỗi test
    getIt.reset();

    // Đăng ký mock
    mockRepository = MockTodoRepository();
    getIt.registerSingleton<TodoRepository>(mockRepository);
    useCase = GetTodosUseCase(repository: getIt<TodoRepository>());
  });

  tearDown(() {
    getIt.reset(); // Dọn dẹp sau mỗi test
  });

  test('GetTodosUseCase should return list of todos', () async {
    // Arrange
    final todos = [Todo(id: '1', title: 'Test', isCompleted: false)];
    when(mockRepository.getTodos()).thenAnswer((_) async => Right(todos));

    // Act
    final result = await useCase.execute();

    // Assert
    expect(result.isRight(), true);
    result.fold(
      (_) => fail('Should not return failure'),
      (data) => expect(data, equals(todos)),
    );
  });
}
```

### Unregister một dependency cụ thể

```dart
// Bỏ đăng ký 1 dependency cụ thể
getIt.unregister<TodoRepository>();

// Đăng ký lại với implementation khác
getIt.registerSingleton<TodoRepository>(AnotherRepositoryImpl());
```

---

## 15. Ví Dụ End-to-End Đầy Đủ

Toàn bộ luồng DI từ `main.dart` đến Widget:

```
main.dart
  └─→ setupDependencies()        ← đăng ký tất cả vào GetIt
        ├─ DataModule             ← DataSource, Repository
        ├─ DomainModule           ← Use Cases
        └─ PresentationModule     ← BLoC
  └─→ MyApp
        └─→ BlocProvider(create: (_) => sl<TodoBloc>()..add(GetTodosEvent()))
              └─→ TodoPage
                    └─→ BlocBuilder<TodoBloc, TodoState>
                          └─→ TodoBloc
                                └─→ GetTodosUseCase     ← inject từ DI
                                      └─→ TodoRepository (interface)
                                            └─→ TodoRepositoryImpl  ← inject từ DI
                                                  └─→ TodoRemoteDataSource ← inject từ DI
```

```dart
// main.dart - entry point hoàn chỉnh
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'di/injection_container.dart' as di;
import 'presentation/bloc/todo/todo_bloc.dart';
import 'presentation/bloc/todo/todo_event.dart';
import 'presentation/pages/todo/todo_page.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // 1. Khởi tạo toàn bộ dependencies
  await di.setupDependencies();

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Todo Clean Architecture',
      home: BlocProvider(
        // 2. Lấy TodoBloc đã được inject đầy đủ từ GetIt
        create: (_) => di.sl<TodoBloc>()..add(const GetTodosEvent()),
        child: const TodoPage(),
      ),
    );
  }
}
```

> **Điểm mấu chốt:** `TodoPage` không biết gì về `TodoRepository`, `DataSource` hay `Dio`. Nó chỉ biết về `TodoBloc`. Mọi chi tiết kỹ thuật được "ẩn" sau tầng DI.

---

## Tổng Kết

Dependency Injection là một kỹ thuật quan trọng trong Clean Architecture, giúp:
- ✅ Tuân thủ Dependency Inversion Principle
- ✅ Tăng khả năng test (dễ dùng mock)
- ✅ Dễ dàng thay đổi implementation (chỉ sửa chỗ đăng ký)
- ✅ Giảm coupling giữa các thành phần

**Lựa chọn công cụ:**
- **GetIt:** Đơn giản, phù hợp cho dự án nhỏ/vừa, quen thuộc
- **injectable + GetIt:** GetIt nhưng tự động generate code, giảm boilerplate
- **Riverpod:** Mạnh mẽ, compile-time safe, quản lý state + DI, phù hợp dự án lớn

---

## 16. Checklist & Câu Hỏi Ôn Tập

### 16.1. Checklist kiến thức cần nắm

- [ ] Giải thích được tại sao cần Dependency Injection (không để class tự tạo dependencies)
- [ ] Phân biệt **Constructor Injection** vs **Setter Injection** vs **Interface Injection**
- [ ] Hiểu **Dependency Inversion Principle** - phụ thuộc vào abstraction, không phải implementation
- [ ] Biết sự khác nhau giữa `registerSingleton`, `registerLazySingleton`, `registerFactory`
- [ ] Biết tổ chức DI theo module (Data, Domain, Presentation)
- [ ] Biết cách reset GetIt trong unit test
- [ ] Hiểu vai trò của `ProviderScope` trong Riverpod
- [ ] (Nâng cao) Biết dùng `injectable` để auto-generate DI code

### 16.2. Câu hỏi ôn tập

**Câu 1:** Sự khác nhau giữa `registerSingleton`, `registerLazySingleton`, và `registerFactory` là gì?

> *Trả lời:*
> - `registerSingleton`: Tạo instance **ngay lập tức** khi đăng ký, luôn trả về cùng một instance.
> - `registerLazySingleton`: Tạo instance **lần đầu tiên được gọi**, sau đó luôn trả về instance đó.
> - `registerFactory`: Tạo **instance mới** mỗi lần được gọi, không cache lại.

**Câu 2:** Tại sao BLoC nên dùng `registerFactory` thay vì `registerLazySingleton`?

> *Trả lời:* BLoC quản lý state của một màn hình cụ thể. Nếu dùng `registerLazySingleton`, khi navigate đến màn hình mới, BLoC cũ (với state cũ) sẽ được tái sử dụng thay vì tạo mới. `registerFactory` đảm bảo mỗi lần tạo BLoC là một instance sạch với state ban đầu.

**Câu 3:** `ProviderScope` trong Riverpod tương đương với cái gì trong GetIt?

> *Trả lời:* `ProviderScope` tương đương với `injection_container.dart` + `GetIt.instance`. Nó là **container** chứa toàn bộ providers (dependencies). Khi override trong `ProviderScope`, tương đương với việc thay đổi implementation được đăng ký trong GetIt.

**Câu 4:** Tại sao cần gọi `getIt.reset()` trong test?

> *Trả lời:* GetIt là singleton toàn cục. Nếu không reset, các dependencies đã đăng ký từ test trước sẽ còn tồn tại, gây conflict hoặc làm test sau bị ảnh hưởng bởi state của test trước (test pollution). `reset()` đảm bảo mỗi test bắt đầu với trạng thái sạch.

**Câu 5:** Dependency Inversion Principle phát biểu điều gì và được thể hiện thế nào trong Clean Architecture?

> *Trả lời:* DIP phát biểu: "Module cấp cao không nên phụ thuộc vào module cấp thấp; cả hai nên phụ thuộc vào abstraction." Trong CA: `TodoBloc` (Presentation - cấp cao) không phụ thuộc vào `TodoRepositoryImpl` (Data - cấp thấp), mà cả hai đều phụ thuộc vào `TodoRepository` (interface - abstraction ở Domain). DI là công cụ để *thực thi* DIP tại runtime.

---

*Tài liệu được biên soạn cho Buổi 13 - Dependency Injection & Service Locator*
