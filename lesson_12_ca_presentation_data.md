# Lý Thuyết - Buổi 12: Clean Architecture - Tầng Data & Presentation

---

## I. Ôn Lại Kiến Trúc Tổng Thể (Overview)

Trong Clean Architecture, toàn bộ ứng dụng được chia làm **3 tầng** chính với quy tắc phụ thuộc một chiều (Dependency Rule):

```
┌────────────────────────────────────────────┐
│         Tầng Presentation (UI)             │  ← BLoC / Riverpod / Widget
├────────────────────────────────────────────┤
│          Tầng Domain (Nghiệp Vụ)           │  ← Entities, Use Cases, Repository Interfaces
├────────────────────────────────────────────┤
│           Tầng Data (Dữ liệu)              │  ← Models, Data Sources, Repository Impl
└────────────────────────────────────────────┘
```

> **Dependency Rule:** Tầng ngoài (Data, Presentation) phụ thuộc vào Tầng trong (Domain). Tầng Domain **không** phụ thuộc vào bất kỳ tầng nào.

---

## II. Tầng Data (Data Layer)

Tầng Data chịu trách nhiệm **triển khai chi tiết kỹ thuật**: gọi API, truy vấn cơ sở dữ liệu, đọc file, v.v.

### 2.1. Cấu trúc thư mục gợi ý

```
lib/
└── data/
    ├── models/
    │   ├── todo_model.dart
    │   └── user_model.dart
    ├── datasources/
    │   ├── remote/
    │   │   └── todo_remote_datasource.dart
    │   └── local/
    │       └── todo_local_datasource.dart
    └── repositories/
        └── todo_repository_impl.dart
```

---

### 2.2. Models (Data Models)

**Model** là đối tượng dùng để ánh xạ (map) dữ liệu từ nguồn bên ngoài (JSON từ API, row từ DB) vào các đối tượng Dart. Model **khác** với Entity:

| Tiêu chí       | **Entity** (Domain)                  | **Model** (Data)                     |
|----------------|---------------------------------------|---------------------------------------|
| Vị trí         | `domain/entities/`                    | `data/models/`                        |
| Mục đích       | Biểu diễn dữ liệu nghiệp vụ thuần túy | Ánh xạ dữ liệu từ API / DB            |
| Phụ thuộc      | Không phụ thuộc gì                    | Phụ thuộc vào Entity để chuyển đổi   |
| Phương thức    | Thuần logic nghiệp vụ                 | `fromJson()`, `toJson()`, `toEntity()`|

#### Ví dụ: `TodoModel`

```dart
// domain/entities/todo.dart
class Todo {
  final String id;
  final String title;
  final bool isCompleted;

  const Todo({
    required this.id,
    required this.title,
    required this.isCompleted,
  });
}
```

```dart
// data/models/todo_model.dart
import '../../domain/entities/todo.dart';

class TodoModel {
  final String id;
  final String title;
  final bool isCompleted;

  const TodoModel({
    required this.id,
    required this.title,
    required this.isCompleted,
  });

  // Tạo TodoModel từ JSON (dữ liệu trả về từ API)
  factory TodoModel.fromJson(Map<String, dynamic> json) {
    return TodoModel(
      id: json['id'] as String,
      title: json['title'] as String,
      isCompleted: json['isCompleted'] as bool,
    );
  }

  // Chuyển TodoModel sang JSON (để gửi lên API)
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'title': title,
      'isCompleted': isCompleted,
    };
  }

  // ⭐ Hàm quan trọng: Chuyển đổi Model → Entity (Domain)
  Todo toEntity() {
    return Todo(id: id, title: title, isCompleted: isCompleted);
  }

  // Tạo TodoModel từ Entity (để lưu vào DB)
  factory TodoModel.fromEntity(Todo entity) {
    return TodoModel(
      id: entity.id,
      title: entity.title,
      isCompleted: entity.isCompleted,
    );
  }
}
```

> **Lý do tách biệt Model và Entity:** Tầng Domain không nên biết về cấu trúc JSON hay DB schema. Nếu API thay đổi cấu trúc JSON, chỉ cần sửa `Model`, không ảnh hưởng đến nghiệp vụ.

---

### 2.3. Data Sources

**Data Source** là lớp chứa logic tương tác trực tiếp với nguồn dữ liệu. Có hai loại:

- **RemoteDataSource:** Giao tiếp với REST API, GraphQL, WebSocket, v.v.
- **LocalDataSource:** Giao tiếp với SQLite, Hive, Isar, SharedPreferences, v.v.

#### Abstract class (Interface)

```dart
// data/datasources/remote/todo_remote_datasource.dart
abstract class TodoRemoteDataSource {
  Future<List<TodoModel>> getTodos();
  Future<TodoModel> getTodoById(String id);
  Future<void> createTodo(TodoModel todo);
  Future<void> updateTodo(TodoModel todo);
  Future<void> deleteTodo(String id);
}
```

#### Triển khai với Mock (giả lập, không cần API thật)

```dart
// data/datasources/remote/todo_remote_datasource_mock_impl.dart
import 'package:uuid/uuid.dart';

class TodoRemoteDataSourceMockImpl implements TodoRemoteDataSource {
  // Dữ liệu giả lập trong bộ nhớ
  final List<TodoModel> _mockDatabase = [
    TodoModel(id: '1', title: 'Học Clean Architecture', isCompleted: false),
    TodoModel(id: '2', title: 'Làm bài tập buổi 12', isCompleted: false),
    TodoModel(id: '3', title: 'Review code nhóm', isCompleted: true),
  ];

  @override
  Future<List<TodoModel>> getTodos() async {
    // Giả lập độ trễ mạng
    await Future.delayed(const Duration(milliseconds: 500));
    return List.from(_mockDatabase);
  }

  @override
  Future<TodoModel> getTodoById(String id) async {
    await Future.delayed(const Duration(milliseconds: 200));
    return _mockDatabase.firstWhere((todo) => todo.id == id);
  }

  @override
  Future<void> createTodo(TodoModel todo) async {
    await Future.delayed(const Duration(milliseconds: 300));
    _mockDatabase.add(todo);
  }

  @override
  Future<void> updateTodo(TodoModel todo) async {
    await Future.delayed(const Duration(milliseconds: 300));
    final index = _mockDatabase.indexWhere((t) => t.id == todo.id);
    if (index != -1) _mockDatabase[index] = todo;
  }

  @override
  Future<void> deleteTodo(String id) async {
    await Future.delayed(const Duration(milliseconds: 300));
    _mockDatabase.removeWhere((t) => t.id == id);
  }
}
```

#### Triển khai với HTTP thật (Dio)

```dart
// data/datasources/remote/todo_remote_datasource_impl.dart
import 'package:dio/dio.dart';

class TodoRemoteDataSourceImpl implements TodoRemoteDataSource {
  final Dio _dio;
  static const String _baseUrl = 'https://api.example.com';

  TodoRemoteDataSourceImpl({required Dio dio}) : _dio = dio;

  @override
  Future<List<TodoModel>> getTodos() async {
    final response = await _dio.get('$_baseUrl/todos');
    final List<dynamic> data = response.data;
    return data.map((json) => TodoModel.fromJson(json)).toList();
  }

  @override
  Future<void> createTodo(TodoModel todo) async {
    await _dio.post('$_baseUrl/todos', data: todo.toJson());
  }

  // ... các phương thức còn lại
}
```

---

### 2.4. Repository Implementation

**Repository Implementation** là lớp triển khai **Repository Interface** được định nghĩa trong Tầng Domain. Đây là cầu nối giữa Tầng Domain và Tầng Data:

```
Repository Interface (Domain) ← triển khai --- Repository Impl (Data)
                                                     ↓ sử dụng
                                              Data Sources (Remote/Local)
```

```dart
// domain/repositories/todo_repository.dart (interface - nằm ở Domain)
import '../entities/todo.dart';

abstract class TodoRepository {
  Future<List<Todo>> getTodos();
  Future<void> createTodo(Todo todo);
  Future<void> updateTodo(Todo todo);
  Future<void> deleteTodo(String id);
}
```

```dart
// data/repositories/todo_repository_impl.dart
import '../../domain/entities/todo.dart';
import '../../domain/repositories/todo_repository.dart';
import '../datasources/remote/todo_remote_datasource.dart';
import '../models/todo_model.dart';

class TodoRepositoryImpl implements TodoRepository {
  final TodoRemoteDataSource remoteDataSource;

  TodoRepositoryImpl({required this.remoteDataSource});

  @override
  Future<List<Todo>> getTodos() async {
    // 1. Lấy dữ liệu từ Data Source (dạng Model)
    final todoModels = await remoteDataSource.getTodos();
    // 2. Chuyển đổi Model → Entity và trả về cho Domain
    return todoModels.map((model) => model.toEntity()).toList();
  }

  @override
  Future<void> createTodo(Todo todo) async {
    // 1. Chuyển đổi Entity → Model
    final todoModel = TodoModel.fromEntity(todo);
    // 2. Gọi Data Source
    await remoteDataSource.createTodo(todoModel);
  }

  @override
  Future<void> updateTodo(Todo todo) async {
    final todoModel = TodoModel.fromEntity(todo);
    await remoteDataSource.updateTodo(todoModel);
  }

  @override
  Future<void> deleteTodo(String id) async {
    await remoteDataSource.deleteTodo(id);
  }
}
```

> **Lý do Repository Impl nằm ở Tầng Data:** Nó biết về chi tiết kỹ thuật (Model, Data Source). Tuy nhiên, nó **tuân theo** Interface của Domain, tức là Domain vẫn là "ông chủ".

---

## III. Tầng Presentation (Presentation Layer)

Tầng Presentation chịu trách nhiệm **hiển thị giao diện** và **quản lý trạng thái (State)** của UI. Nó kết nối với Tầng Domain thông qua **Use Cases**.

### 3.1. Vai trò của BLoC / Riverpod

```
Widget (View)
    │ dispatch Event
    ▼
BLoC / Cubit / Notifier
    │ gọi Use Case
    ▼
Use Case (Domain)
    │ gọi Repository Interface
    ▼
Repository Impl (Data)
    │ gọi Data Source
    ▼
API / Database
```

### 3.2. Ví dụ với BLoC

#### State

```dart
// presentation/bloc/todo/todo_state.dart
import '../../../domain/entities/todo.dart';

abstract class TodoState {}

class TodoInitial extends TodoState {}

class TodoLoading extends TodoState {}

class TodoLoaded extends TodoState {
  final List<Todo> todos;
  TodoLoaded(this.todos);
}

class TodoError extends TodoState {
  final String message;
  TodoError(this.message);
}
```

#### Event

```dart
// presentation/bloc/todo/todo_event.dart
abstract class TodoEvent {}

class GetTodosEvent extends TodoEvent {}

class CreateTodoEvent extends TodoEvent {
  final String title;
  CreateTodoEvent(this.title);
}

class DeleteTodoEvent extends TodoEvent {
  final String id;
  DeleteTodoEvent(this.id);
}

class ToggleTodoEvent extends TodoEvent {
  final String id;
  final bool currentStatus;
  ToggleTodoEvent(this.id, this.currentStatus);
}
```

#### BLoC

```dart
// presentation/bloc/todo/todo_bloc.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:uuid/uuid.dart';
import '../../../domain/entities/todo.dart';
import '../../../domain/usecases/get_todos_usecase.dart';
import '../../../domain/usecases/create_todo_usecase.dart';
import '../../../domain/usecases/delete_todo_usecase.dart';
import '../../../domain/usecases/update_todo_usecase.dart';
import 'todo_event.dart';
import 'todo_state.dart';

class TodoBloc extends Bloc<TodoEvent, TodoState> {
  final GetTodosUseCase getTodosUseCase;
  final CreateTodoUseCase createTodoUseCase;
  final DeleteTodoUseCase deleteTodoUseCase;
  final UpdateTodoUseCase updateTodoUseCase;

  TodoBloc({
    required this.getTodosUseCase,
    required this.createTodoUseCase,
    required this.deleteTodoUseCase,
    required this.updateTodoUseCase,
  }) : super(TodoInitial()) {
    on<GetTodosEvent>(_onGetTodos);
    on<CreateTodoEvent>(_onCreateTodo);
    on<DeleteTodoEvent>(_onDeleteTodo);
    on<ToggleTodoEvent>(_onToggleTodo);
  }

  Future<void> _onGetTodos(
    GetTodosEvent event,
    Emitter<TodoState> emit,
  ) async {
    emit(TodoLoading());
    try {
      // ⭐ BLoC gọi Use Case, không gọi trực tiếp Repository
      final todos = await getTodosUseCase.execute();
      emit(TodoLoaded(todos));
    } catch (e) {
      emit(TodoError('Không thể tải danh sách: $e'));
    }
  }

  Future<void> _onCreateTodo(
    CreateTodoEvent event,
    Emitter<TodoState> emit,
  ) async {
    try {
      final newTodo = Todo(
        id: const Uuid().v4(),
        title: event.title,
        isCompleted: false,
      );
      await createTodoUseCase.execute(newTodo);
      add(GetTodosEvent()); // Tải lại danh sách
    } catch (e) {
      emit(TodoError('Không thể tạo task: $e'));
    }
  }

  Future<void> _onDeleteTodo(
    DeleteTodoEvent event,
    Emitter<TodoState> emit,
  ) async {
    try {
      await deleteTodoUseCase.execute(event.id);
      add(GetTodosEvent());
    } catch (e) {
      emit(TodoError('Không thể xóa task: $e'));
    }
  }

  Future<void> _onToggleTodo(
    ToggleTodoEvent event,
    Emitter<TodoState> emit,
  ) async {
    if (state is! TodoLoaded) return;
    try {
      final currentTodos = (state as TodoLoaded).todos;
      final todo = currentTodos.firstWhere((t) => t.id == event.id);
      final updatedTodo = Todo(
        id: todo.id,
        title: todo.title,
        isCompleted: !event.currentStatus,
      );
      await updateTodoUseCase.execute(updatedTodo);
      add(GetTodosEvent());
    } catch (e) {
      emit(TodoError('Không thể cập nhật task: $e'));
    }
  }
}
```

### 3.3. Ví dụ với Riverpod

```dart
// presentation/providers/todo_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../../domain/entities/todo.dart';
import '../../../domain/usecases/get_todos_usecase.dart';

// Provider cho Use Case
final getTodosUseCaseProvider = Provider<GetTodosUseCase>((ref) {
  // Inject dependency
  final repository = ref.read(todoRepositoryProvider);
  return GetTodosUseCase(repository: repository);
});

// AsyncNotifier cho danh sách Todo
class TodoNotifier extends AsyncNotifier<List<Todo>> {
  @override
  Future<List<Todo>> build() async {
    return _fetchTodos();
  }

  Future<List<Todo>> _fetchTodos() async {
    final useCase = ref.read(getTodosUseCaseProvider);
    return useCase.execute();
  }

  Future<void> refresh() async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(_fetchTodos);
  }
}

final todoNotifierProvider =
    AsyncNotifierProvider<TodoNotifier, List<Todo>>(TodoNotifier.new);
```

---

### 3.4. Widget / View

```dart
// presentation/pages/todo/todo_page.dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import '../../bloc/todo/todo_bloc.dart';
import '../../bloc/todo/todo_event.dart';
import '../../bloc/todo/todo_state.dart';
import '../../widgets/todo_item_widget.dart';

class TodoPage extends StatelessWidget {
  const TodoPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('To-do List')),
      body: BlocBuilder<TodoBloc, TodoState>(
        builder: (context, state) {
          if (state is TodoLoading) {
            return const Center(child: CircularProgressIndicator());
          }
          if (state is TodoError) {
            return Center(child: Text('Lỗi: ${state.message}'));
          }
          if (state is TodoLoaded) {
            if (state.todos.isEmpty) {
              return const Center(child: Text('Chưa có task nào.'));
            }
            return ListView.builder(
              itemCount: state.todos.length,
              itemBuilder: (context, index) {
                final todo = state.todos[index];
                return TodoItemWidget(
                  todo: todo,
                  onToggle: () => context.read<TodoBloc>().add(
                    ToggleTodoEvent(todo.id, todo.isCompleted),
                  ),
                  onDelete: () => context.read<TodoBloc>().add(
                    DeleteTodoEvent(todo.id),
                  ),
                );
              },
            );
          }
          return const SizedBox.shrink();
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showAddTaskDialog(context),
        child: const Icon(Icons.add),
      ),
    );
  }

  void _showAddTaskDialog(BuildContext context) {
    final controller = TextEditingController();
    showDialog(
      context: context,
      builder: (_) => AlertDialog(
        title: const Text('Thêm Task Mới'),
        content: TextField(
          controller: controller,
          decoration: const InputDecoration(hintText: 'Nhập tên task...'),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Hủy'),
          ),
          ElevatedButton(
            onPressed: () {
              final title = controller.text.trim();
              if (title.isNotEmpty) {
                context.read<TodoBloc>().add(CreateTodoEvent(title));
                Navigator.pop(context);
              }
            },
            child: const Text('Thêm'),
          ),
        ],
      ),
    );
  }
}
```

---

## IV. Dependency Injection (DI) - Kết nối các tầng

Để kết nối các tầng lại với nhau, ứng dụng cần một cơ chế **cung cấp (inject) dependencies** từ bên ngoài thay vì để mỗi class tự tạo ra dependencies của mình. Đây là khái niệm **Dependency Injection**.

Trong lesson 12 này, ta chỉ cần biết ở mức **đủ để chạy được ứng dụng**:

```dart
// injection_container.dart
import 'package:get_it/get_it.dart';

final sl = GetIt.instance;

Future<void> setupDependencies() async {
  // DATA LAYER: Đăng ký Data Source và Repository
  sl.registerLazySingleton<TodoRemoteDataSource>(
    () => TodoRemoteDataSourceMockImpl(),
  );
  sl.registerLazySingleton<TodoRepository>(
    () => TodoRepositoryImpl(remoteDataSource: sl()),
  );

  // DOMAIN LAYER: Đăng ký Use Cases
  sl.registerFactory(() => GetTodosUseCase(repository: sl()));
  sl.registerFactory(() => CreateTodoUseCase(repository: sl()));
  sl.registerFactory(() => DeleteTodoUseCase(repository: sl()));
  sl.registerFactory(() => UpdateTodoUseCase(repository: sl()));

  // PRESENTATION LAYER: Đăng ký BLoC
  sl.registerFactory(
    () => TodoBloc(
      getTodosUseCase: sl(),
      createTodoUseCase: sl(),
      deleteTodoUseCase: sl(),
      updateTodoUseCase: sl(),
    ),
  );
}
```

```dart
// main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await setupDependencies();
  runApp(const MyApp());
}
```

> 📌 **Chi tiết về Dependency Injection** (các loại registration, Service Locator Pattern, so sánh GetIt vs Riverpod DI...) sẽ được học kỹ hơn ở **Buổi 13 - DI & Service Locator**.

---

## V. Luồng Dữ Liệu End-to-End

```
[Người dùng bấm nút "Load"]
         │
         ▼
[TodoPage] → dispatch GetTodosEvent
         │
         ▼
[TodoBloc._onGetTodos] → emit TodoLoading
         │ gọi
         ▼
[GetTodosUseCase.execute()]
         │ gọi
         ▼
[TodoRepository Interface] ← triển khai bởi → [TodoRepositoryImpl]
         │
         ▼
[TodoRemoteDataSource.getTodos()] → trả về List<TodoModel>
         │
         ▼
[TodoRepositoryImpl] → chuyển đổi Model → Entity → trả về List<Todo>
         │
         ▼
[GetTodosUseCase] → trả về List<Todo>
         │
         ▼
[TodoBloc._onGetTodos] → emit TodoLoaded(todos)
         │
         ▼
[TodoPage / BlocBuilder] → rebuild UI với danh sách mới
```

---

## VI. Tổng Kết - So Sánh 3 Tầng

| Tầng            | Trách nhiệm                      | Thành phần chính                                     | Phụ thuộc       |
|-----------------|----------------------------------|------------------------------------------------------|-----------------|
| **Domain**      | Quy tắc nghiệp vụ                | Entities, Repository Interfaces, Use Cases           | Không ai cả     |
| **Data**        | Triển khai kỹ thuật dữ liệu      | Models, Data Sources, Repository Implementations     | Domain          |
| **Presentation**| Giao diện & Quản lý trạng thái   | Widgets, BLoC/Cubit/Notifier, Pages                 | Domain          |

> **Nguyên tắc vàng:** Thay đổi API format → chỉ sửa Model. Thay đổi nghiệp vụ → chỉ sửa Use Case. Thay đổi giao diện → chỉ sửa Widget. Các tầng **độc lập** nhau.

---

## VII. Cấu Trúc Thư Mục Đầy Đủ (Full Project Structure)

Cấu trúc chuẩn của một dự án Flutter theo Clean Architecture:

```
lib/
├── main.dart
├── injection_container.dart          ← Cấu hình DI toàn bộ app
│
├── core/                             ← Dùng chung toàn app
│   ├── error/
│   │   ├── failures.dart             ← Định nghĩa các loại lỗi nghiệp vụ
│   │   └── exceptions.dart           ← Định nghĩa các exception kỹ thuật
│   ├── usecases/
│   │   └── usecase.dart              ← Abstract class UseCase gốc
│   └── constants/
│       └── app_constants.dart
│
├── domain/                           ← Tầng Domain (thuần Dart, không phụ thuộc gì)
│   ├── entities/
│   │   └── todo.dart
│   ├── repositories/
│   │   └── todo_repository.dart      ← Interface (abstract class)
│   └── usecases/
│       ├── get_todos_usecase.dart
│       ├── create_todo_usecase.dart
│       ├── update_todo_usecase.dart
│       └── delete_todo_usecase.dart
│
├── data/                             ← Tầng Data
│   ├── models/
│   │   └── todo_model.dart
│   ├── datasources/
│   │   ├── remote/
│   │   │   ├── todo_remote_datasource.dart          ← abstract class
│   │   │   ├── todo_remote_datasource_impl.dart     ← Dio thật
│   │   │   └── todo_remote_datasource_mock_impl.dart← Mock
│   │   └── local/
│   │       ├── todo_local_datasource.dart           ← abstract class
│   │       └── todo_local_datasource_impl.dart      ← SharedPrefs / Hive
│   └── repositories/
│       └── todo_repository_impl.dart
│
└── presentation/                     ← Tầng Presentation
    ├── bloc/
    │   └── todo/
    │       ├── todo_bloc.dart
    │       ├── todo_event.dart
    │       └── todo_state.dart
    ├── providers/                    ← Nếu dùng Riverpod
    │   └── todo_provider.dart
    ├── pages/
    │   └── todo/
    │       └── todo_page.dart
    └── widgets/
        └── todo_item_widget.dart
```

---

## VIII. Error Handling - Xử Lý Lỗi Đúng Chuẩn

### 8.1. Vấn đề với `try/catch` thông thường

Khi dùng `throw Exception(...)` và `try/catch`, tầng Domain buộc phải biết về các loại exception kỹ thuật (NetworkException, ServerException...) — **vi phạm Dependency Rule**.

### 8.2. Giải pháp: Dùng `Either` (package `fpdart` hoặc `dartz`)

`Either<Failure, Success>` là một kiểu trả về có thể là **lỗi (Left)** hoặc **thành công (Right)**, giúp xử lý lỗi một cách tường minh mà không cần exception.

```dart
// core/error/failures.dart
abstract class Failure {
  final String message;
  const Failure(this.message);
}

class NetworkFailure extends Failure {
  const NetworkFailure(super.message);
}

class ServerFailure extends Failure {
  const ServerFailure(super.message);
}

class CacheFailure extends Failure {
  const CacheFailure(super.message);
}
```

```dart
// core/error/exceptions.dart (dành cho Tầng Data dùng nội bộ)
class ServerException implements Exception {
  final String message;
  const ServerException(this.message);
}

class NetworkException implements Exception {
  final String message;
  const NetworkException(this.message);
}

class CacheException implements Exception {
  final String message;
  const CacheException(this.message);
}
```

```dart
// domain/repositories/todo_repository.dart (cập nhật với Either)
import 'package:fpdart/fpdart.dart';
import '../../core/error/failures.dart';
import '../entities/todo.dart';

abstract class TodoRepository {
  Future<Either<Failure, List<Todo>>> getTodos();
  Future<Either<Failure, void>> createTodo(Todo todo);
  Future<Either<Failure, void>> updateTodo(Todo todo);
  Future<Either<Failure, void>> deleteTodo(String id);
}
```

```dart
// data/repositories/todo_repository_impl.dart (cập nhật với Either)
import 'package:fpdart/fpdart.dart';
import '../../core/error/exceptions.dart';
import '../../core/error/failures.dart';

class TodoRepositoryImpl implements TodoRepository {
  final TodoRemoteDataSource remoteDataSource;

  TodoRepositoryImpl({required this.remoteDataSource});

  @override
  Future<Either<Failure, List<Todo>>> getTodos() async {
    try {
      final models = await remoteDataSource.getTodos();
      final todos = models.map((m) => m.toEntity()).toList();
      return Right(todos);       // ✅ Thành công
    } on ServerException catch (e) {
      return Left(ServerFailure(e.message));   // ❌ Lỗi
    } on NetworkException catch (e) {
      return Left(NetworkFailure(e.message));
    }
  }

  @override
  Future<Either<Failure, void>> createTodo(Todo todo) async {
    try {
      await remoteDataSource.createTodo(TodoModel.fromEntity(todo));
      return const Right(null);
    } on ServerException catch (e) {
      return Left(ServerFailure(e.message));
    }
  }

  // ... updateTodo, deleteTodo tương tự
}
```

```dart
// domain/usecases/get_todos_usecase.dart (cập nhật với Either)
import 'package:fpdart/fpdart.dart';
import '../../core/error/failures.dart';
import '../entities/todo.dart';
import '../repositories/todo_repository.dart';

class GetTodosUseCase {
  final TodoRepository repository;
  GetTodosUseCase({required this.repository});

  Future<Either<Failure, List<Todo>>> execute() {
    return repository.getTodos();
  }
}
```

```dart
// presentation/bloc/todo/todo_bloc.dart (xử lý Either)
Future<void> _onGetTodos(
  GetTodosEvent event,
  Emitter<TodoState> emit,
) async {
  emit(TodoLoading());
  final result = await getTodosUseCase.execute();
  result.fold(
    (failure) => emit(TodoError(failure.message)),  // Left → Error
    (todos)   => emit(TodoLoaded(todos)),            // Right → Loaded
  );
}
```

> **Lợi ích của `Either`:** Xử lý lỗi tường minh, không bị bỏ sót exception, Domain không phụ thuộc vào exception kỹ thuật của Tầng Data.

---

## IX. Local Data Source - Ví Dụ Thực Tế

### 9.1. Dùng SharedPreferences (lưu JSON đơn giản)

```dart
// data/datasources/local/todo_local_datasource.dart
abstract class TodoLocalDataSource {
  Future<List<TodoModel>> getCachedTodos();
  Future<void> cacheTodos(List<TodoModel> todos);
  Future<void> clearCache();
}
```

```dart
// data/datasources/local/todo_local_datasource_impl.dart
import 'dart:convert';
import 'package:shared_preferences/shared_preferences.dart';
import '../../models/todo_model.dart';
import '../../../core/error/exceptions.dart';

class TodoLocalDataSourceImpl implements TodoLocalDataSource {
  final SharedPreferences sharedPreferences;
  static const _cachedTodosKey = 'CACHED_TODOS';

  TodoLocalDataSourceImpl({required this.sharedPreferences});

  @override
  Future<List<TodoModel>> getCachedTodos() {
    final jsonString = sharedPreferences.getString(_cachedTodosKey);
    if (jsonString != null) {
      final List<dynamic> jsonList = json.decode(jsonString);
      return Future.value(jsonList.map((j) => TodoModel.fromJson(j)).toList());
    } else {
      throw const CacheException('Không có dữ liệu cache');
    }
  }

  @override
  Future<void> cacheTodos(List<TodoModel> todos) {
    final jsonString = json.encode(todos.map((t) => t.toJson()).toList());
    return sharedPreferences.setString(_cachedTodosKey, jsonString).then((_) {});
  }

  @override
  Future<void> clearCache() async {
    await sharedPreferences.remove(_cachedTodosKey);
  }
}
```

### 9.2. Cache Strategy - Chiến lược Cache

**Remote First (ưu tiên mạng):** Luôn lấy từ mạng, cache chỉ là backup khi offline.

```dart
// data/repositories/todo_repository_impl.dart (có cả local + remote)
class TodoRepositoryImpl implements TodoRepository {
  final TodoRemoteDataSource remoteDataSource;
  final TodoLocalDataSource localDataSource;

  TodoRepositoryImpl({
    required this.remoteDataSource,
    required this.localDataSource,
  });

  @override
  Future<Either<Failure, List<Todo>>> getTodos() async {
    try {
      // 1. Thử lấy từ remote trước
      final models = await remoteDataSource.getTodos();
      // 2. Cache lại dữ liệu mới nhất
      await localDataSource.cacheTodos(models);
      return Right(models.map((m) => m.toEntity()).toList());
    } on NetworkException {
      // 3. Nếu mất mạng → dùng cache
      try {
        final cachedModels = await localDataSource.getCachedTodos();
        return Right(cachedModels.map((m) => m.toEntity()).toList());
      } on CacheException catch (e) {
        return Left(CacheFailure(e.message));
      }
    } on ServerException catch (e) {
      return Left(ServerFailure(e.message));
    }
  }
}
```

---

## X. Best Practices với Equatable

### 10.1. Tại sao cần Equatable?

BLoC chỉ rebuild UI khi **State thay đổi**. Nếu không dùng `Equatable`, Dart so sánh theo tham chiếu (reference), nên hai object giống nhau nhưng khác instance vẫn bị coi là khác → UI rebuild dư thừa hoặc không rebuild khi cần.

```yaml
# pubspec.yaml
dependencies:
  equatable: ^2.0.5
```

```dart
// domain/entities/todo.dart - dùng Equatable
import 'package:equatable/equatable.dart';

class Todo extends Equatable {
  final String id;
  final String title;
  final bool isCompleted;

  const Todo({
    required this.id,
    required this.title,
    required this.isCompleted,
  });

  @override
  List<Object?> get props => [id, title, isCompleted]; // ⭐ So sánh theo giá trị

  // Tạo bản sao với một số field thay đổi
  Todo copyWith({String? id, String? title, bool? isCompleted}) {
    return Todo(
      id: id ?? this.id,
      title: title ?? this.title,
      isCompleted: isCompleted ?? this.isCompleted,
    );
  }
}
```

```dart
// presentation/bloc/todo/todo_state.dart - dùng Equatable
import 'package:equatable/equatable.dart';
import '../../../domain/entities/todo.dart';

abstract class TodoState extends Equatable {
  const TodoState();
  @override
  List<Object?> get props => [];
}

class TodoInitial extends TodoState {
  const TodoInitial();
}

class TodoLoading extends TodoState {
  const TodoLoading();
}

class TodoLoaded extends TodoState {
  final List<Todo> todos;
  const TodoLoaded(this.todos);

  @override
  List<Object?> get props => [todos]; // BLoC so sánh bằng danh sách todos
}

class TodoError extends TodoState {
  final String message;
  const TodoError(this.message);

  @override
  List<Object?> get props => [message];
}
```

```dart
// presentation/bloc/todo/todo_event.dart - dùng Equatable
import 'package:equatable/equatable.dart';

abstract class TodoEvent extends Equatable {
  const TodoEvent();
  @override
  List<Object?> get props => [];
}

class GetTodosEvent extends TodoEvent {
  const GetTodosEvent();
}

class CreateTodoEvent extends TodoEvent {
  final String title;
  const CreateTodoEvent(this.title);
  @override
  List<Object?> get props => [title];
}

class DeleteTodoEvent extends TodoEvent {
  final String id;
  const DeleteTodoEvent(this.id);
  @override
  List<Object?> get props => [id];
}

class ToggleTodoEvent extends TodoEvent {
  final String id;
  final bool currentStatus;
  const ToggleTodoEvent(this.id, this.currentStatus);
  @override
  List<Object?> get props => [id, currentStatus];
}
```

---

## XI. Các Widget BLoC Trong Tầng Presentation

Tầng Presentation dùng 3 widget chính để phản ứng với State từ BLoC:

### 11.1. BlocListener vs BlocBuilder vs BlocConsumer

| Widget            | Dùng khi nào?                                                          |
|-------------------|------------------------------------------------------------------------|
| `BlocBuilder`     | Cần **rebuild UI** khi state thay đổi                                  |
| `BlocListener`    | Cần **side effect** (SnackBar, Navigation...) khi state thay đổi, không rebuild UI |
| `BlocConsumer`    | Cần **cả hai**: rebuild UI + side effect                               |

```dart
// BlocBuilder - chỉ rebuild UI
BlocBuilder<TodoBloc, TodoState>(
  builder: (context, state) {
    if (state is TodoLoading) return const CircularProgressIndicator();
    if (state is TodoLoaded) return _buildTodoList(state.todos);
    if (state is TodoError) return Text('Lỗi: ${state.message}');
    return const SizedBox.shrink();
  },
)
```

```dart
// BlocListener - chỉ side effect, không rebuild
BlocListener<TodoBloc, TodoState>(
  listener: (context, state) {
    if (state is TodoError) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message), backgroundColor: Colors.red),
      );
    }
  },
  child: const TodoListWidget(),
)
```

```dart
// BlocConsumer - kết hợp cả hai
BlocConsumer<TodoBloc, TodoState>(
  listener: (context, state) {
    // Side effect: hiện thông báo lỗi
    if (state is TodoError) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message), backgroundColor: Colors.red),
      );
    }
  },
  builder: (context, state) {
    // Rebuild UI
    if (state is TodoLoading) return const CircularProgressIndicator();
    if (state is TodoLoaded) return _buildTodoList(state.todos);
    return const SizedBox.shrink();
  },
)
```

### 11.2. Cung cấp BLoC vào Widget Tree

```dart
// Dùng BlocProvider để cung cấp BLoC cho widget con
BlocProvider(
  create: (context) => TodoBloc(
    getTodosUseCase: sl(),   // lấy từ DI
    createTodoUseCase: sl(),
    deleteTodoUseCase: sl(),
    updateTodoUseCase: sl(),
  )..add(const GetTodosEvent()), // tự động load khi khởi tạo
  child: const TodoPage(),
)
```

> 📌 **Cách tổ chức BlocProvider toàn app** với `MultiBlocProvider` và kết hợp `get_it` sẽ được trình bày chi tiết ở **Buổi 13 - DI & Service Locator**.

---

## XII. Riverpod - Ví Dụ Đầy Đủ CRUD

```dart
// presentation/providers/todo_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:uuid/uuid.dart';
import '../../domain/entities/todo.dart';
import '../../domain/usecases/get_todos_usecase.dart';
import '../../domain/usecases/create_todo_usecase.dart';
import '../../domain/usecases/update_todo_usecase.dart';
import '../../domain/usecases/delete_todo_usecase.dart';
import '../di/riverpod_providers.dart'; // providers cho repository, use cases

// ─── Use Case Providers ─────────────────────────────────────────
final getTodosUseCaseProvider = Provider<GetTodosUseCase>((ref) {
  return GetTodosUseCase(repository: ref.read(todoRepositoryProvider));
});

final createTodoUseCaseProvider = Provider<CreateTodoUseCase>((ref) {
  return CreateTodoUseCase(repository: ref.read(todoRepositoryProvider));
});

final updateTodoUseCaseProvider = Provider<UpdateTodoUseCase>((ref) {
  return UpdateTodoUseCase(repository: ref.read(todoRepositoryProvider));
});

final deleteTodoUseCaseProvider = Provider<DeleteTodoUseCase>((ref) {
  return DeleteTodoUseCase(repository: ref.read(todoRepositoryProvider));
});

// ─── Todo Notifier (thay thế BLoC) ──────────────────────────────
class TodoNotifier extends AsyncNotifier<List<Todo>> {
  @override
  Future<List<Todo>> build() => _fetchTodos();

  Future<List<Todo>> _fetchTodos() async {
    final result = await ref.read(getTodosUseCaseProvider).execute();
    // Nếu dùng Either:
    return result.fold(
      (failure) => throw Exception(failure.message),
      (todos) => todos,
    );
  }

  Future<void> createTodo(String title) async {
    final newTodo = Todo(
      id: const Uuid().v4(),
      title: title,
      isCompleted: false,
    );
    await ref.read(createTodoUseCaseProvider).execute(newTodo);
    ref.invalidateSelf(); // Tải lại danh sách
  }

  Future<void> toggleTodo(Todo todo) async {
    final updated = todo.copyWith(isCompleted: !todo.isCompleted);
    await ref.read(updateTodoUseCaseProvider).execute(updated);
    ref.invalidateSelf();
  }

  Future<void> deleteTodo(String id) async {
    await ref.read(deleteTodoUseCaseProvider).execute(id);
    ref.invalidateSelf();
  }
}

final todoNotifierProvider =
    AsyncNotifierProvider<TodoNotifier, List<Todo>>(TodoNotifier.new);
```

```dart
// Widget dùng Riverpod
class TodoPageRiverpod extends ConsumerWidget {
  const TodoPageRiverpod({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final todoAsync = ref.watch(todoNotifierProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Todo - Riverpod')),
      body: todoAsync.when(
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (err, _) => Center(child: Text('Lỗi: $err')),
        data: (todos) => ListView.builder(
          itemCount: todos.length,
          itemBuilder: (context, index) {
            final todo = todos[index];
            return CheckboxListTile(
              title: Text(todo.title),
              value: todo.isCompleted,
              onChanged: (_) =>
                  ref.read(todoNotifierProvider.notifier).toggleTodo(todo),
              secondary: IconButton(
                icon: const Icon(Icons.delete, color: Colors.red),
                onPressed: () =>
                    ref.read(todoNotifierProvider.notifier).deleteTodo(todo.id),
              ),
            );
          },
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showAddDialog(context, ref),
        child: const Icon(Icons.add),
      ),
    );
  }

  void _showAddDialog(BuildContext context, WidgetRef ref) {
    final controller = TextEditingController();
    showDialog(
      context: context,
      builder: (_) => AlertDialog(
        title: const Text('Thêm Task'),
        content: TextField(controller: controller),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Hủy'),
          ),
          ElevatedButton(
            onPressed: () {
              final title = controller.text.trim();
              if (title.isNotEmpty) {
                ref.read(todoNotifierProvider.notifier).createTodo(title);
                Navigator.pop(context);
              }
            },
            child: const Text('Thêm'),
          ),
        ],
      ),
    );
  }
}
```

---

## XIII. Tổng Kết & Câu Hỏi Ôn Tập

### 13.1. Checklist kiến thức cần nắm

- [ ] Phân biệt được **Entity** và **Model**, biết khi nào cần `toEntity()` / `fromEntity()`
- [ ] Hiểu vai trò của **Repository Interface** (Domain) vs **Repository Impl** (Data)
- [ ] Biết tạo **Abstract DataSource** và ít nhất 1 implementation (Mock hoặc Dio)
- [ ] Hiểu tại sao BLoC gọi **Use Case**, không gọi trực tiếp Repository
- [ ] Hiểu sự khác nhau giữa `BlocBuilder`, `BlocListener`, `BlocConsumer`
- [ ] Biết dùng `Equatable` trong State và Event
- [ ] Hiểu cơ bản về Dependency Injection để kết nối các tầng (chi tiết ở Buổi 13)
- [ ] (Nâng cao) Hiểu `Either<Failure, Success>` cho error handling

### 13.2. Câu hỏi ôn tập

**Câu 1:** Tại sao không để `TodoPage` (Widget) gọi thẳng `TodoRepository` mà phải qua BLoC và Use Case?

> *Trả lời:* Vi phạm Separation of Concerns. Widget chỉ nên xử lý giao diện. BLoC quản lý state. Use Case chứa logic nghiệp vụ. Nếu Widget gọi thẳng Repository, khi thay đổi giao diện sẽ ảnh hưởng logic, khó test và bảo trì.

**Câu 2:** `TodoModel.fromJson()` và `TodoModel.toEntity()` có gì khác nhau?

> *Trả lời:* `fromJson()` chuyển dữ liệu thô (JSON từ API) → TodoModel. `toEntity()` chuyển TodoModel → Todo (Entity Domain) để tầng nghiệp vụ sử dụng mà không cần biết về JSON.

**Câu 3:** Tại sao Repository **Interface** nằm ở Domain nhưng Repository **Impl** nằm ở Data?

> *Trả lời:* Interface thuộc Domain vì Domain định nghĩa **hợp đồng** (contract) các thao tác cần thiết. Impl thuộc Data vì nó biết chi tiết kỹ thuật (Dio, SQLite...). Nhờ vậy, Domain không phụ thuộc vào kỹ thuật cụ thể — đây là ứng dụng của **Dependency Inversion Principle**.

**Câu 4:** Nếu muốn chuyển từ dùng API giả (Mock) sang API thật, cần sửa những file nào?

> *Trả lời:* Chỉ cần sửa **`injection_container.dart`** — thay `TodoRemoteDataSourceMockImpl()` bằng `TodoRemoteDataSourceImpl(dio: sl())`. Không cần sửa Domain, Use Case, BLoC, hay Widget nào cả.

**Câu 5:** `Either<Failure, List<Todo>>` khác gì so với `throw Exception(...)`?

> *Trả lời:* `Either` buộc caller phải xử lý cả trường hợp thành công và thất bại (`fold`), không thể bỏ sót. `throw Exception` có thể không được bắt gây crash app. Ngoài ra, `Either` không làm lộ exception kỹ thuật từ Tầng Data lên Tầng Domain.

---

*Tài liệu được biên soạn cho Buổi 12 - Clean Architecture: Data Layer & Presentation Layer*
