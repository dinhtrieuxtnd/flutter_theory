# Lý Thuyết Buổi 14 - Testing Trong Flutter (Unit, Widget, Integration)

## Mục Lục

1. [Tổng Quan Về Testing Trong Flutter](#1-tổng-quan-về-testing-trong-flutter)
2. [Unit Test](#2-unit-test)
3. [Widget Test](#3-widget-test)
4. [Integration Test](#4-integration-test)
5. [Mocking và Faking](#5-mocking-và-faking)
6. [Mocktail - Thư Viện Mocking Hiện Đại](#6-mocktail---thư-viện-mocking-hiện-đại)
7. [Test Cho Clean Architecture](#7-test-cho-clean-architecture)
8. [Code Coverage](#8-code-coverage)
9. [Best Practices](#9-best-practices)
10. [Tổng Kết](#10-tổng-kết)

---

## 1. Tổng Quan Về Testing Trong Flutter

### 1.1. Tại Sao Cần Testing?

Testing là một phần **không thể thiếu** trong phát triển phần mềm chuyên nghiệp:

| Lợi ích | Mô tả |
|---------|-------|
| **Phát hiện lỗi sớm** | Bug được tìm thấy ngay khi viết code, không phải sau khi deploy |
| **Tự tin refactor** | Có test bảo vệ, bạn có thể thay đổi code mà không sợ vỡ chức năng cũ |
| **Tài liệu sống** | Test case mô tả cách code hoạt động, dễ hiểu hơn comment |
| **Thiết kế tốt hơn** | Code dễ test thường có kiến trúc tốt (DI, tách biệt) |
| **Giảm chi phí bảo trì** | Sửa bug sớm rẻ hơn sửa bug sau khi release rất nhiều lần |

### 1.2. Kim Tự Tháp Testing (Testing Pyramid)

```
          ╱‾‾‾‾‾‾‾╲
         ╱   E2E    ╲          Ít test nhất, chậm nhất, đắt nhất
        ╱─────────────╲
       ╱  Integration  ╲       Trung bình
      ╱─────────────────╲
     ╱    Widget Tests    ╲     Nhiều hơn, nhanh hơn
    ╱───────────────────────╲
   ╱      Unit Tests         ╲  Nhiều nhất, nhanh nhất, rẻ nhất
  ╱───────────────────────────╲
```

> **Nguyên tắc:** Viết nhiều Unit Test, ít Integration Test, và rất ít E2E Test.

### 1.3. Ba Loại Test Trong Flutter

| Loại Test | Mục đích | Phạm vi | Thời gian chạy | Thư mục |
|-----------|----------|---------|----------------|---------|
| **Unit Test** | Kiểm tra một hàm/một lớp đơn lẻ | Hàm, Class, Use Case | Vài ms | `test/` |
| **Widget Test** | Kiểm tra một Widget/màn hình | Widget, Màn hình, Tương tác UI | Vài giây | `test/` |
| **Integration Test** | Kiểm tra toàn bộ ứng dụng | Toàn bộ app trên thiết bị | Vài phút | `integration_test/` |

### 1.4. Cấu Trúc Một Test Case (AAA Pattern)

Mọi test case đều tuân theo mẫu **AAA**:

```
Arrange   → Chuẩn bị dữ liệu, mock, dependency
Act       → Thực thi hành động cần test
Assert    → Kiểm tra kết quả
```

```dart
test('should return list of todos when repository returns data', () async {
  // Arrange - Chuẩn bị
  final mockRepository = MockTodoRepository();
  final useCase = GetTodos(mockRepository);
  final expectedTodos = [Todo(id: '1', title: 'Test')];

  when(mockRepository.getTodos()).thenAnswer((_) async => expectedTodos);

  // Act - Thực thi
  final result = await useCase();

  // Assert - Kiểm tra
  expect(result, equals(expectedTodos));
  verify(mockRepository.getTodos()).called(1);
});
```

---

## 2. Unit Test

### 2.1. Unit Test Là Gì?

**Unit Test** kiểm tra **một đơn vị code nhỏ nhất** (một hàm, một method, một class) một cách **độc lập**, không phụ thuộc vào các thành phần khác như API, Database, UI.

### 2.2. Đặc Điểm Của Unit Test Tốt

| Tiêu chí | Mô tả |
|----------|-------|
| **Fast** | Chạy trong mili-giây |
| **Isolated** | Không phụ thuộc vào mạng, DB, file system |
| **Repeatable** | Kết quả giống nhau mỗi lần chạy |
| **Self-validating** | Tự động pass/fail, không cần con người kiểm tra |
| **Timely** | Viết cùng lúc hoặc trước code (TDD) |

### 2.3. Cấu Trúc File Test

```
test/
├── domain/
│   ├── entities/
│   │   └── todo_test.dart
│   └── usecases/
│       ├── get_todos_test.dart
│       ├── create_todo_test.dart
│       └── delete_todo_test.dart
├── data/
│   ├── models/
│   │   └── todo_model_test.dart
│   └── repositories/
│       └── todo_repository_impl_test.dart
└── helpers/
    └── test_helpers.dart
```

### 2.4. Test Entity

```dart
// test/domain/entities/todo_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/domain/entities/todo.dart';

void main() {
  group('Todo Entity', () {
    test('should create Todo with given values', () {
      // Arrange & Act
      final todo = Todo(
        id: '1',
        title: 'Learn Flutter',
        description: 'Complete the course',
        isCompleted: false,
      );

      // Assert
      expect(todo.id, equals('1'));
      expect(todo.title, equals('Learn Flutter'));
      expect(todo.description, equals('Complete the course'));
      expect(todo.isCompleted, isFalse);
    });

    test('copyWith should create a copy with updated values', () {
      // Arrange
      final todo = Todo(
        id: '1',
        title: 'Learn Flutter',
        description: 'Complete the course',
        isCompleted: false,
      );

      // Act
      final updated = todo.copyWith(isCompleted: true, title: 'Learn Dart');

      // Assert
      expect(updated.isCompleted, isTrue);
      expect(updated.title, equals('Learn Dart'));
      expect(updated.id, equals('1')); // unchanged
      expect(updated.description, equals('Complete the course')); // unchanged
    });

    test('two Todos with same id should be equal', () {
      // Arrange
      final todo1 = Todo(id: '1', title: 'A', description: 'Desc A');
      final todo2 = Todo(id: '1', title: 'B', description: 'Desc B');

      // Assert
      expect(todo1, equals(todo2)); // equals dựa trên id
    });
  });
}
```

### 2.5. Test Use Case Với Mock Repository

```dart
// test/domain/usecases/get_todos_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:my_app/domain/entities/todo.dart';
import 'package:my_app/domain/repositories/todo_repository.dart';
import 'package:my_app/domain/usecases/get_todos.dart';

// Tạo Mock Repository
class MockTodoRepository extends Mock implements TodoRepository {}

void main() {
  late MockTodoRepository mockRepository;
  late GetTodos useCase;

  setUp(() {
    mockRepository = MockTodoRepository();
    useCase = GetTodos(mockRepository);
  });

  final testTodos = [
    Todo(id: '1', title: 'Task 1', description: 'Desc 1'),
    Todo(id: '2', title: 'Task 2', description: 'Desc 2'),
  ];

  test('should return list of todos from repository', () async {
    // Arrange
    when(() => mockRepository.getTodos()).thenAnswer((_) async => testTodos);

    // Act
    final result = await useCase();

    // Assert
    expect(result, equals(testTodos));
    verify(() => mockRepository.getTodos()).called(1);
    verifyNoMoreInteractions(mockRepository);
  });

  test('should return empty list when repository returns empty', () async {
    // Arrange
    when(() => mockRepository.getTodos()).thenAnswer((_) async => []);

    // Act
    final result = await useCase();

    // Assert
    expect(result, isEmpty);
    verify(() => mockRepository.getTodos()).called(1);
  });

  test('should throw exception when repository throws', () async {
    // Arrange
    when(() => mockRepository.getTodos()).thenThrow(Exception('Network error'));

    // Act & Assert
    expect(() => useCase(), throwsA(isA<Exception>()));
    verify(() => mockRepository.getTodos()).called(1);
  });
}
```

### 2.6. Test Model (fromJson / toJson / toEntity)

```dart
// test/data/models/todo_model_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/data/models/todo_model.dart';
import 'package:my_app/domain/entities/todo.dart';

void main() {
  group('TodoModel', () {
    final testJson = {
      'id': '1',
      'title': 'Test Todo',
      'description': 'Test Description',
      'isCompleted': false,
    };

    test('fromJson should create TodoModel from JSON', () {
      // Act
      final model = TodoModel.fromJson(testJson);

      // Assert
      expect(model.id, equals('1'));
      expect(model.title, equals('Test Todo'));
      expect(model.isCompleted, isFalse);
    });

    test('toJson should convert TodoModel to JSON', () {
      // Arrange
      final model = TodoModel(
        id: '1',
        title: 'Test Todo',
        description: 'Test Description',
        isCompleted: false,
      );

      // Act
      final json = model.toJson();

      // Assert
      expect(json, equals(testJson));
    });

    test('toEntity should convert to domain Todo', () {
      // Arrange
      final model = TodoModel(
        id: '1',
        title: 'Test Todo',
        description: 'Test Description',
        isCompleted: false,
      );

      // Act
      final entity = model.toEntity();

      // Assert
      expect(entity, isA<Todo>());
      expect(entity.id, equals('1'));
      expect(entity.title, equals('Test Todo'));
    });

    test('fromEntity should create TodoModel from domain Todo', () {
      // Arrange
      final entity = Todo(
        id: '1',
        title: 'Test Todo',
        description: 'Test Description',
        isCompleted: true,
      );

      // Act
      final model = TodoModel.fromEntity(entity);

      // Assert
      expect(model.id, equals('1'));
      expect(model.isCompleted, isTrue);
    });
  });
}
```

### 2.7. Các Matcher Thường Dùng

```dart
// So sánh giá trị
expect(result, equals(expectedValue));
expect(result, isNot(equals(badValue)));

// Kiểu dữ liệu
expect(result, isA<String>());
expect(result, isA<Todo>());

// Boolean
expect(flag, isTrue);
expect(flag, isFalse);

// Null
expect(value, isNull);
expect(value, isNotNull);

// List
expect(list, isEmpty);
expect(list, isNotEmpty);
expect(list, hasLength(3));
expect(list, contains('item'));
expect(list, containsAll(['a', 'b']));

// Exception
expect(() => function(), throwsA(isA<Exception>()));
expect(() => function(), throwsException);

// String
expect(text, contains('flutter'));
expect(text, startsWith('Hello'));
expect(text, endsWith('World'));

// Number
expect(price, greaterThan(0));
expect(price, lessThan(100));
expect(price, inInclusiveRange(10, 50));
```

### 2.8. setUp và tearDown

```dart
void main() {
  late MockTodoRepository mockRepository;
  late GetTodos useCase;

  // Chạy TRƯỚC mỗi test case
  setUp(() {
    mockRepository = MockTodoRepository();
    useCase = GetTodos(mockRepository);
  });

  // Chạy SAU mỗi test case
  tearDown(() {
    // Dọn dẹp nếu cần (không cần close mock với mocktail)
  });

  // Chạy MỘT LẦN trước tất cả test
  setUpAll(() {
    // Đăng ký fallback values, init shared resources
  });

  // Chạy MỘT LẦN sau tất cả test
  tearDownAll(() {
    // Giải phóng shared resources
  });

  test('example test', () {
    // ...
  });
}
```

---

## 3. Widget Test

### 3.1. Widget Test Là Gì?

**Widget Test** kiểm tra một Widget hoặc một màn hình UI: render đúng không, tương tác (tap, scroll, nhập text) có hoạt động không, state có thay đổi đúng không.

### 3.2. Các Hàm Quan Trọng

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('counter increments when button is tapped', (WidgetTester tester) async {
    // pumpWidget: Render widget vào môi trường test
    await tester.pumpWidget(MyApp());

    // pump: Build/render lại widget tree (dùng sau setState)
    await tester.pump();

    // pumpAndSettle: Đợi tất cả animation hoàn thành
    await tester.pumpAndSettle();
  });
}
```

### 3.3. Tìm Kiếm Widget (Finders)

```dart
// Tìm theo loại Widget
find.byType(ElevatedButton);
find.byType(TextField);
find.byType(ListTile);

// Tìm theo text hiển thị
find.text('Login');
find.text('Welcome back');

// Tìm theo Key
find.byKey(const Key('email_field'));
find.byKey(const Key('submit_button'));

// Tìm theo icon
find.byIcon(Icons.add);
find.byIcon(Icons.delete);

// Tìm widget con (descendant)
find.descendant(
  of: find.byType(ListTile),
  matching: find.text('Item 1'),
);

// Tìm widget cha (ancestor)
find.ancestor(
  of: find.text('Hello'),
  matching: find.byType(Card),
);

// Tìm theo predicate (điều kiện tùy chỉnh)
find.byWidgetPredicate(
  (widget) => widget is TextField && widget.obscureText == true,
);
```

### 3.4. Tương Tác Với Widget

```dart
// Tap (nhấn)
await tester.tap(find.byType(ElevatedButton));
await tester.pump(); // Rebuild sau tap

// Nhập text
await tester.enterText(find.byType(TextField), 'Hello World');
await tester.pump();

// Scroll (cuộn)
await tester.scrollUntilVisible(
  find.text('Item 50'),
  200.0, // delta scroll
);
await tester.pump();

// Drag (kéo)
await tester.drag(find.byType(Dismissible), const Offset(-500, 0));
await tester.pumpAndSettle();

// Long press (nhấn giữ)
await tester.longPress(find.byType(ListTile));
await tester.pump();

// Fling (vuốt nhanh)
await tester.fling(find.byType(ListView), const Offset(0, -200), 1000);
await tester.pumpAndSettle();
```

### 3.5. Ví Dụ Widget Test Cơ Bản

```dart
// test/presentation/pages/todo_page_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:my_app/presentation/pages/todo_page.dart';

void main() {
  testWidgets('should display list of todos', (WidgetTester tester) async {
    // Arrange
    await tester.pumpWidget(
      const MaterialApp(
        home: TodoPage(),
      ),
    );

    // Assert - Kiểm tra widget tồn tại
    expect(find.text('My Todos'), findsOneWidget);
    expect(find.byType(ListView), findsOneWidget);
  });

  testWidgets('should add todo when FAB is tapped', (WidgetTester tester) async {
    // Arrange
    await tester.pumpWidget(
      const MaterialApp(
        home: TodoPage(),
      ),
    );

    // Ban đầu không có todo nào
    expect(find.byType(ListTile), findsNothing);

    // Act - Nhấn FloatingActionButton
    await tester.tap(find.byType(FloatingActionButton));
    await tester.pumpAndSettle();

    // Nhập title vào dialog
    await tester.enterText(find.byType(TextField), 'New Task');
    await tester.tap(find.text('Add'));
    await tester.pumpAndSettle();

    // Assert - Kiểm tra todo mới xuất hiện
    expect(find.text('New Task'), findsOneWidget);
  });

  testWidgets('should delete todo when swiped', (WidgetTester tester) async {
    // Arrange
    await tester.pumpWidget(
      const MaterialApp(
        home: TodoPage(),
      ),
    );

    // Thêm một todo
    await tester.tap(find.byType(FloatingActionButton));
    await tester.pumpAndSettle();
    await tester.enterText(find.byType(TextField), 'Task to delete');
    await tester.tap(find.text('Add'));
    await tester.pumpAndSettle();

    // Act - Vuốt để xóa
    await tester.drag(find.byType(Dismissible), const Offset(-500, 0));
    await tester.pumpAndSettle();

    // Assert
    expect(find.text('Task to delete'), findsNothing);
  });
}
```

### 3.6. Widget Test Với Dependency Injection

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:get_it/get_it.dart';

class MockTodoBloc extends Mock implements TodoBloc {}

void main() {
  late MockTodoBloc mockBloc;
  final getIt = GetIt.instance;

  setUp(() async {
    mockBloc = MockTodoBloc();
    await getIt.reset();
    getIt.registerFactory<TodoBloc>(() => mockBloc);
  });

  testWidgets('should show loading indicator when state is loading', (tester) async {
    // Arrange
    when(() => mockBloc.state).thenReturn(TodoLoading());

    await tester.pumpWidget(
      const MaterialApp(
        home: TodoPage(),
      ),
    );

    // Assert
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
  });

  testWidgets('should show todos when state is loaded', (tester) async {
    // Arrange
    final todos = [
      Todo(id: '1', title: 'Task 1', description: 'Desc 1'),
    ];
    when(() => mockBloc.state).thenReturn(TodoLoaded(todos: todos));

    await tester.pumpWidget(
      const MaterialApp(
        home: TodoPage(),
      ),
    );

    // Assert
    expect(find.text('Task 1'), findsOneWidget);
  });
}
```

---

## 4. Integration Test

### 4.1. Integration Test Là Gì?

**Integration Test** kiểm tra **toàn bộ** ứng dụng chạy trên **thiết bị thật hoặc emulator**, mô phỏng hành vi người dùng thực tế từ đầu đến cuối (End-to-End).

### 4.2. So Sánh Với Unit Test Và Widget Test

| Đặc điểm | Unit Test | Widget Test | Integration Test |
|----------|-----------|-------------|------------------|
| **Tốc độ** | Rất nhanh (ms) | Nhanh (vài giây) | Chậm (vài phút) |
| **Môi trường** | Không cần UI | Virtual UI | Thiết bị thật / Emulator |
| **Phạm vi** | 1 hàm / 1 class | 1 Widget / 1 màn hình | Toàn bộ app |
| **Độ tin cậy** | Cao | Trung bình | Thấp (flaky) |
| **Số lượng** | Nhiều | Vừa phải | Ít |

### 4.3. Cài Đặt Và Sử Dụng

```yaml
# pubspec.yaml
dev_dependencies:
  integration_test:
    sdk: flutter
```

```dart
// integration_test/app_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('end-to-end: user can login and see todos', (tester) async {
    // Arrange
    app.main();
    await tester.pumpAndSettle();

    // Act - Nhập email và password
    await tester.enterText(find.byKey(const Key('email_field')), 'test@example.com');
    await tester.enterText(find.byKey(const Key('password_field')), 'password123');
    await tester.tap(find.byKey(const Key('login_button')));
    await tester.pumpAndSettle();

    // Assert - Kiểm tra đã chuyển đến màn hình todos
    expect(find.text('My Todos'), findsOneWidget);
  });
}
```

Chạy Integration Test:
```bash
flutter test integration_test/app_test.dart
```

---

## 5. Mocking và Faking

### 5.1. Khái Niệm

| Khái niệm | Mô tả | Khi nào dùng |
|-----------|-------|--------------|
| **Mock** | Đối tượng giả lập có thể kiểm soát hành vi (return value, throw exception) và **verify** tương tác | Unit Test Use Case, Bloc |
| **Fake** | Đối tượng giả lập có hành vi đơn giản (in-memory list thay vì database thật) | Integration Test, Development |
| **Stub** | Đối tượng giả lập chỉ trả về giá trị cố định, không verify tương tác | Cần dữ liệu mẫu nhanh |

### 5.2. So Sánh Mock vs Fake

```dart
// MOCK - Kiểm soát hành vi + Verify tương tác
class MockTodoRepository extends Mock implements TodoRepository {}

final mockRepo = MockTodoRepository();
when(() => mockRepo.getTodos()).thenAnswer((_) async => [todo1, todo2]);
verify(() => mockRepo.getTodos()).called(1);

// FAKE - Hành vi đơn giản, không verify
class FakeTodoRepository implements TodoRepository {
  final List<Todo> _todos = [];

  @override
  Future<List<Todo>> getTodos() async => _todos;

  @override
  Future<void> createTodo(Todo todo) async {
    _todos.add(todo);
  }
  // ...
}
```

---

## 6. Mocktail - Thư Viện Mocking Hiện Đại

### 6.1. Tại Sao Chọn Mocktail?

| Tiêu chí | Mocktail | Mockito |
|----------|----------|---------|
| **Null safety** | Hỗ trợ tốt | Cần code generation |
| **Code generation** | Không cần | Cần build_runner |
| **Cú pháp** | `when(() => obj.method())` | `when(obj.method())` |
| **Mock class** | `extends Mock implements Interface` | `@GenerateMocks([...])` |

### 6.2. Cài Đặt

```yaml
dev_dependencies:
  mocktail: ^1.0.3
```

### 6.3. Cách Sử Dụng Cơ Bản

#### Bước 1: Tạo Mock Class

```dart
import 'package:mocktail/mocktail.dart';

// Mock một interface/abstract class
class MockTodoRepository extends Mock implements TodoRepository {}

// Mock một class cụ thể (nếu cần)
class MockTodoBloc extends Mock implements TodoBloc {}
```

#### Bước 2: Stub Hành Vi (when/then)

```dart
// Stub phương thức không tham số
when(() => mockRepo.getTodos()).thenAnswer((_) async => [todo1, todo2]);

// Stub phương thức có tham số
when(() => mockRepo.getTodoById('1')).thenAnswer((_) async => todo1);

// Stub phương thức void
when(() => mockRepo.createTodo(any())).thenAnswer((_) async {});

// Throw exception
when(() => mockRepo.getTodos()).thenThrow(Exception('Network error'));

// Stub getter
when(() => mockRepo.isConnected).thenReturn(true);
```

#### Bước 3: Verify Tương Tác

```dart
// Verify số lần gọi
verify(() => mockRepo.getTodos()).called(1);
verify(() => mockRepo.createTodo(any())).called(2);

// Verify không có tương tác nào khác
verifyNoMoreInteractions(mockRepo);

// Verify không bao giờ được gọi
verifyNever(() => mockRepo.deleteTodo(any()));
```

#### Bước 4: Matchers (Argument Matchers)

```dart
// any() - Chấp nhận bất kỳ giá trị nào
when(() => mockRepo.createTodo(any())).thenAnswer((_) async {});

// any<T>() - Chỉ định kiểu cụ thể
when(() => mockRepo.createTodo(any<Todo>())).thenAnswer((_) async {});

// anyThat(predicate) - Điều kiện tùy chỉnh
when(() => mockRepo.createTodo(
  anyThat(hasTodoTitle('Learn Flutter'))
)).thenAnswer((_) async {});

// captureAny - Bắt giá trị thực tế để kiểm tra sau
final captured = verify(() => mockRepo.createTodo(captureAny())).captured;
expect((captured.first as Todo).title, equals('Learn Flutter'));
```

---

## 7. Test Cho Clean Architecture

### 7.1. Tại Sao Clean Architecture Giúp Test Dễ Dàng?

```
┌──────────────────┐
│   Presentation   │  ← Widget Test (dùng Mock Bloc)
├──────────────────┤
│     Domain       │  ← Unit Test (dùng Mock Repository)
│  (Abstract)      │
├──────────────────┤
│      Data        │  ← Unit Test (dùng Mock/Fake Data Source)
└──────────────────┘
```

**Nguyên lý cốt lõi:** Vì tầng Domain chỉ phụ thuộc vào abstraction (interface) nên ta dễ dàng thay thế implementation thật bằng mock.

### 7.2. Test Strategy Theo Tầng

| Tầng | Test Gì? | Mock Gì? | Loại Test |
|------|----------|----------|-----------|
| **Domain - Entity** | Constructor, copyWith, equality | Không cần mock | Unit |
| **Domain - Use Case** | Business logic, xử lý lỗi | Mock Repository | Unit |
| **Data - Model** | fromJson, toJson, toEntity | Không cần mock | Unit |
| **Data - Repository Impl** | Gọi đúng DataSource, mapping | Mock DataSource | Unit |
| **Data - DataSource** | Gọi API/DB đúng cách | Mock HTTP Client | Unit |
| **Presentation - Widget** | UI render, tương tác người dùng | Mock Bloc/ViewModel | Widget |
| **Presentation - Bloc** | State transitions, event handling | Mock Repository/UseCase | Unit |

### 7.3. Ví Dụ Test Đầy Đủ Cho Một Use Case

```dart
// domain/usecases/update_todo.dart
class UpdateTodo {
  final TodoRepository repository;

  UpdateTodo(this.repository);

  Future<Todo> call(Todo todo) async {
    if (todo.title.trim().isEmpty) {
      throw ArgumentError('Title cannot be empty');
    }
    return await repository.updateTodo(todo);
  }
}
```

```dart
// test/domain/usecases/update_todo_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockTodoRepository extends Mock implements TodoRepository {}

void main() {
  late MockTodoRepository mockRepo;
  late UpdateTodo useCase;

  setUp(() {
    mockRepo = MockTodoRepository();
    useCase = UpdateTodo(mockRepo);
  });

  final testTodo = Todo(id: '1', title: 'Updated Title', description: 'Desc');

  test('should call repository.updateTodo with correct todo', () async {
    // Arrange
    when(() => mockRepo.updateTodo(testTodo))
        .thenAnswer((_) async => testTodo);

    // Act
    final result = await useCase(testTodo);

    // Assert
    expect(result, equals(testTodo));
    verify(() => mockRepo.updateTodo(testTodo)).called(1);
  });

  test('should throw ArgumentError when title is empty', () async {
    // Arrange
    final invalidTodo = Todo(id: '1', title: '', description: 'Desc');

    // Act & Assert
    expect(
      () => useCase(invalidTodo),
      throwsA(isA<ArgumentError>()),
    );
    verifyNever(() => mockRepo.updateTodo(any()));
  });

  test('should throw ArgumentError when title is only whitespace', () async {
    // Arrange
    final invalidTodo = Todo(id: '1', title: '   ', description: 'Desc');

    // Act & Assert
    expect(
      () => useCase(invalidTodo),
      throwsA(isA<ArgumentError>()),
    );
  });

  test('should propagate repository exception', () async {
    // Arrange
    when(() => mockRepo.updateTodo(testTodo))
        .thenThrow(Exception('Database error'));

    // Act & Assert
    expect(
      () => useCase(testTodo),
      throwsA(isA<Exception>()),
    );
  });
}
```

---

## 8. Code Coverage

### 8.1. Code Coverage Là Gì?

**Code Coverage** đo lường tỷ lệ phần trăm code được thực thi khi chạy test:

| Loại Coverage | Mô tả |
|---------------|-------|
| **Line Coverage** | % số dòng code được chạy qua |
| **Branch Coverage** | % số nhánh if/else, switch được kiểm tra |
| **Function Coverage** | % số hàm được gọi ít nhất 1 lần |

### 8.2. Chạy Test Với Coverage

```bash
# Chạy tất cả test và tạo coverage report
flutter test --coverage

# Xem report dạng HTML (cần cài lcov)
# Windows:
# Tải lcov từ: https://github.com/linux-test-project/lcov

# macOS:
brew install lcov
genhtml coverage/lcov.info -o coverage/html

# Mở coverage/html/index.html để xem
```

### 8.3. Mục Tiêu Coverage

> **Không nên** ám ảnh với 100% coverage. Tập trung vào **chất lượng test**, không phải số lượng.

| Mức Coverage | Đánh giá |
|--------------|----------|
| < 50% | Cần cải thiện gấp |
| 50-70% | Ở mức cơ bản |
| 70-85% | **Tốt** (khuyến nghị) |
| 85-95% | Rất tốt |
| > 95% | Có thể đang lãng phí thời gian |

### 8.4. Những Gì Nên Và Không Nên Test

| NÊN Test | KHÔNG NÊN Test |
|----------|----------------|
| Business logic (Use Case) | Code generated tự động |
| Data transformation (Model) | Third-party library code |
| State transitions (Bloc) | Simple getter/setter |
| Edge cases và error handling | UI bố cục thuần (màu sắc, font) |
| Validation logic | Configuration files |

---

## 9. Best Practices

### 9.1. Nguyên Tắc Viết Test

1. **Mỗi test chỉ kiểm tra MỘT thứ:** Tránh test quá nhiều logic trong một test case.
2. **Tên test mô tả rõ ràng:** Đọc tên test là hiểu test kiểm tra gì.
3. **Tuân thủ AAA:** Arrange → Act → Assert.
4. **Không phụ thuộc thứ tự chạy:** Mỗi test phải độc lập với các test khác.
5. **Dùng setUp/tearDown:** Khởi tạo và dọn dẹp đúng cách.
6. **Test cả edge cases:** Không chỉ test happy path, phải test lỗi, null, empty.

### 9.2. F.I.R.S.T Nguyên Tắc

| Chữ | Nguyên tắc | Mô tả |
|-----|-----------|-------|
| **F** | Fast | Test phải chạy nhanh |
| **I** | Independent | Test không phụ thuộc lẫn nhau |
| **R** | Repeatable | Kết quả không đổi giữa các lần chạy |
| **S** | Self-validating | Tự pass/fail, không cần kiểm tra thủ công |
| **T** | Timely | Viết test sớm (cùng lúc hoặc trước code) |

### 9.3. Các Lỗi Thường Gặp

| Lỗi | Nguyên nhân | Cách khắc phục |
|-----|-------------|----------------|
| `Null check operator used on a null value` | Widget dùng `GetIt.I<T>()` nhưng chưa register mock | Dùng `getIt.registerFactory<T>(() => mock)` trong setUp |
| `No element` khi find widget | Widget chưa render kịp | Thêm `await tester.pumpAndSettle()` |
| `emit called after handler completed` | Bloc emit trong async callback | Dùng `await result.fold(...)` |
| Mock không hoạt động | Dùng sai thư viện mock | Mocktail: `when(() => obj.method())` (có arrow function) |
| Test pass nhưng code sai | Test viết không đủ edge cases | Thêm test cho null, empty, error |

### 9.4. CI/CD Integration

```yaml
# .github/workflows/flutter_test.yml
name: Flutter Test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: subosito/flutter-action@v2
      - run: flutter pub get
      - run: flutter test --coverage
      - run: flutter test integration_test
```

---

## 10. Tổng Kết

### Kiến Thức Trọng Tâm

| STT | Nội dung |
|-----|----------|
| 1 | **Unit Test** kiểm tra một hàm/lớp đơn lẻ, KHÔNG phụ thuộc API/DB/UI |
| 2 | **Widget Test** kiểm tra Widget/màn hình UI với tương tác người dùng |
| 3 | **Integration Test** kiểm tra toàn bộ app trên thiết bị thật/ảo |
| 4 | **Mocktail** là thư viện mocking hiện đại, không cần code generation |
| 5 | **Mock** giả lập hành vi + verify, **Fake** là implementation đơn giản |
| 6 | Clean Architecture giúp test dễ dàng vì Business Logic không phụ thuộc framework |
| 7 | Tuân thủ **AAA Pattern** (Arrange → Act → Assert) |
| 8 | Hướng tới **70-85% Code Coverage**, tập trung chất lượng hơn số lượng |
| 9 | Dùng **when/thenAnswer** để stub, **verify** để kiểm tra tương tác |
| 10 | **F.I.R.S.T** - Fast, Independent, Repeatable, Self-validating, Timely |

### Tài Liệu Tham Khảo

| Ref | Tên | Link |
|-----|-----|------|
| [1] | Testing Flutter apps | https://docs.flutter.dev/testing |
| [2] | Introduction to Unit Testing | https://docs.flutter.dev/testing/unit-tests |
| [3] | Mocktail Documentation | https://pub.dev/packages/mocktail |
| [4] | Flutter Testing Cookbook | https://docs.flutter.dev/cookbook/testing |
| [5] | Clean Architecture by Uncle Bob | https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html |

---

## 11. Test BLoC Với `bloc_test`

### 11.1. Tại sao cần `bloc_test`?

Khi test BLoC thông thường, bạn phải tự subscribe stream và thu thập states. Package **`bloc_test`** cung cấp hàm `blocTest()` giúp viết test BLoC gọn gàng và dễ đọc hơn nhiều.

```yaml
# pubspec.yaml
dev_dependencies:
  bloc_test: ^9.1.0
  mocktail: ^1.0.3
```

### 11.2. Cú Pháp `blocTest`

```dart
blocTest<BlocType, StateType>(
  'Mô tả test',
  build: () => BlocType(),         // Tạo BLoC cần test
  act: (bloc) => bloc.add(event),  // Dispatch event
  expect: () => [State1(), State2()], // Danh sách states kỳ vọng theo thứ tự
  verify: (bloc) {},               // Tùy chọn: kiểm tra thêm sau khi test
);
```

### 11.3. Ví Dụ Test TodoBloc

```dart
// test/presentation/bloc/todo_bloc_test.dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:my_app/domain/entities/todo.dart';
import 'package:my_app/domain/usecases/get_todos_usecase.dart';
import 'package:my_app/domain/usecases/create_todo_usecase.dart';
import 'package:my_app/domain/usecases/delete_todo_usecase.dart';
import 'package:my_app/domain/usecases/update_todo_usecase.dart';
import 'package:my_app/presentation/bloc/todo/todo_bloc.dart';
import 'package:my_app/presentation/bloc/todo/todo_event.dart';
import 'package:my_app/presentation/bloc/todo/todo_state.dart';

// Mock Use Cases
class MockGetTodosUseCase extends Mock implements GetTodosUseCase {}
class MockCreateTodoUseCase extends Mock implements CreateTodoUseCase {}
class MockDeleteTodoUseCase extends Mock implements DeleteTodoUseCase {}
class MockUpdateTodoUseCase extends Mock implements UpdateTodoUseCase {}

void main() {
  late MockGetTodosUseCase mockGetTodos;
  late MockCreateTodoUseCase mockCreateTodo;
  late MockDeleteTodoUseCase mockDeleteTodo;
  late MockUpdateTodoUseCase mockUpdateTodo;

  // Dữ liệu test
  final testTodos = [
    Todo(id: '1', title: 'Task 1', isCompleted: false),
    Todo(id: '2', title: 'Task 2', isCompleted: true),
  ];

  setUp(() {
    mockGetTodos = MockGetTodosUseCase();
    mockCreateTodo = MockCreateTodoUseCase();
    mockDeleteTodo = MockDeleteTodoUseCase();
    mockUpdateTodo = MockUpdateTodoUseCase();
  });

  // Helper: tạo Bloc với mock
  TodoBloc buildBloc() => TodoBloc(
    getTodosUseCase: mockGetTodos,
    createTodoUseCase: mockCreateTodo,
    deleteTodoUseCase: mockDeleteTodo,
    updateTodoUseCase: mockUpdateTodo,
  );

  group('TodoBloc - GetTodosEvent', () {
    blocTest<TodoBloc, TodoState>(
      'emits [TodoLoading, TodoLoaded] khi lấy todos thành công',
      build: buildBloc,
      setUp: () {
        // Stub use case trả về danh sách todos
        when(() => mockGetTodos.execute())
            .thenAnswer((_) async => testTodos);
      },
      act: (bloc) => bloc.add(GetTodosEvent()),
      expect: () => [
        TodoLoading(),           // State 1: loading
        TodoLoaded(testTodos),   // State 2: loaded với dữ liệu
      ],
      verify: (_) {
        verify(() => mockGetTodos.execute()).called(1);
        verifyNoMoreInteractions(mockGetTodos);
      },
    );

    blocTest<TodoBloc, TodoState>(
      'emits [TodoLoading, TodoError] khi use case throw exception',
      build: buildBloc,
      setUp: () {
        when(() => mockGetTodos.execute())
            .thenThrow(Exception('Network error'));
      },
      act: (bloc) => bloc.add(GetTodosEvent()),
      expect: () => [
        TodoLoading(),
        isA<TodoError>(), // Chỉ check kiểu, không check message
      ],
    );

    blocTest<TodoBloc, TodoState>(
      'emits [TodoLoading, TodoLoaded([])] khi không có todos nào',
      build: buildBloc,
      setUp: () {
        when(() => mockGetTodos.execute()).thenAnswer((_) async => []);
      },
      act: (bloc) => bloc.add(GetTodosEvent()),
      expect: () => [
        TodoLoading(),
        const TodoLoaded([]),
      ],
    );
  });

  group('TodoBloc - CreateTodoEvent', () {
    blocTest<TodoBloc, TodoState>(
      'gọi createTodoUseCase và tải lại danh sách sau khi tạo thành công',
      build: buildBloc,
      setUp: () {
        when(() => mockCreateTodo.execute(any())).thenAnswer((_) async {});
        when(() => mockGetTodos.execute()).thenAnswer((_) async => testTodos);
      },
      act: (bloc) => bloc.add(CreateTodoEvent('New Task')),
      expect: () => [
        TodoLoading(),
        TodoLoaded(testTodos),
      ],
      verify: (_) {
        verify(() => mockCreateTodo.execute(any())).called(1);
        verify(() => mockGetTodos.execute()).called(1);
      },
    );
  });

  group('TodoBloc - DeleteTodoEvent', () {
    blocTest<TodoBloc, TodoState>(
      'gọi deleteTodoUseCase và tải lại danh sách',
      build: buildBloc,
      setUp: () {
        when(() => mockDeleteTodo.execute('1')).thenAnswer((_) async {});
        when(() => mockGetTodos.execute())
            .thenAnswer((_) async => [testTodos[1]]); // Chỉ còn item thứ 2
      },
      act: (bloc) => bloc.add(DeleteTodoEvent('1')),
      expect: () => [
        TodoLoading(),
        TodoLoaded([testTodos[1]]),
      ],
      verify: (_) {
        verify(() => mockDeleteTodo.execute('1')).called(1);
      },
    );
  });
}
```

### 11.4. Kiểm Tra State Với Matcher

```dart
blocTest<TodoBloc, TodoState>(
  'kiểm tra TodoError chứa đúng message lỗi',
  build: buildBloc,
  setUp: () {
    when(() => mockGetTodos.execute())
        .thenThrow(Exception('Server down'));
  },
  act: (bloc) => bloc.add(GetTodosEvent()),
  expect: () => [
    TodoLoading(),
    predicate<TodoState>(
      (state) => state is TodoError && state.message.contains('Server down'),
      'TodoError với message chứa "Server down"',
    ),
  ],
);
```

---

## 12. Test Repository Implementation

Repository Impl là cầu nối giữa Domain và Data — cần test rằng:
- Gọi đúng DataSource
- Chuyển đổi Model → Entity đúng
- Xử lý lỗi đúng cách

```dart
// test/data/repositories/todo_repository_impl_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:my_app/core/error/exceptions.dart';
import 'package:my_app/data/datasources/remote/todo_remote_datasource.dart';
import 'package:my_app/data/models/todo_model.dart';
import 'package:my_app/data/repositories/todo_repository_impl.dart';
import 'package:my_app/domain/entities/todo.dart';

class MockTodoRemoteDataSource extends Mock implements TodoRemoteDataSource {}

void main() {
  late MockTodoRemoteDataSource mockRemoteDataSource;
  late TodoRepositoryImpl repository;

  final testModels = [
    TodoModel(id: '1', title: 'Task 1', isCompleted: false),
    TodoModel(id: '2', title: 'Task 2', isCompleted: true),
  ];

  final testEntities = [
    Todo(id: '1', title: 'Task 1', isCompleted: false),
    Todo(id: '2', title: 'Task 2', isCompleted: true),
  ];

  setUp(() {
    mockRemoteDataSource = MockTodoRemoteDataSource();
    repository = TodoRepositoryImpl(remoteDataSource: mockRemoteDataSource);
  });

  group('TodoRepositoryImpl - getTodos', () {
    test('nên trả về List<Todo> khi DataSource thành công', () async {
      // Arrange
      when(() => mockRemoteDataSource.getTodos())
          .thenAnswer((_) async => testModels);

      // Act
      final result = await repository.getTodos();

      // Assert
      expect(result, equals(testEntities));
      verify(() => mockRemoteDataSource.getTodos()).called(1);
    });

    test('nên throw ServerFailure khi DataSource throw ServerException', () async {
      // Arrange
      when(() => mockRemoteDataSource.getTodos())
          .thenThrow(const ServerException('Server error'));

      // Act & Assert
      expect(
        () => repository.getTodos(),
        throwsA(isA<ServerException>()),
      );
    });
  });

  group('TodoRepositoryImpl - createTodo', () {
    final newTodo = Todo(id: '3', title: 'New Task', isCompleted: false);
    final newModel = TodoModel(id: '3', title: 'New Task', isCompleted: false);

    test('nên gọi DataSource với TodoModel đã chuyển đổi', () async {
      // Arrange
      when(() => mockRemoteDataSource.createTodo(any())).thenAnswer((_) async {});

      // Act
      await repository.createTodo(newTodo);

      // Assert: verify DataSource được gọi với Model tương ứng
      final captured = verify(
        () => mockRemoteDataSource.createTodo(captureAny()),
      ).captured;
      expect((captured.first as TodoModel).id, equals('3'));
      expect((captured.first as TodoModel).title, equals('New Task'));
    });
  });
}
```

---

## 13. registerFallbackValue Trong Mocktail

Khi mock một method có tham số là **custom type** (không phải Dart built-in), Mocktail cần biết giá trị "mẫu" để dùng với `any()`. Nếu không đăng ký, test sẽ lỗi.

```dart
// Lỗi: "type 'Null' is not a subtype of type 'Todo'"
when(() => mockRepo.createTodo(any())).thenAnswer((_) async {});
// ❌ Mocktail không biết dùng gì làm fallback cho kiểu Todo
```

**Giải pháp:** Dùng `registerFallbackValue` trong `setUpAll`:

```dart
// Tạo Fake class (không cần logic, chỉ để làm fallback)
class FakeTodo extends Fake implements Todo {}
class FakeTodoModel extends Fake implements TodoModel {}

void main() {
  setUpAll(() {
    // Đăng ký fallback cho các custom type
    registerFallbackValue(FakeTodo());
    registerFallbackValue(FakeTodoModel());
  });

  // Bây giờ any() hoạt động với kiểu Todo và TodoModel
  test('example', () async {
    when(() => mockRepo.createTodo(any())).thenAnswer((_) async {});
    // ✅ Hoạt động bình thường
  });
}
```

> **Quy tắc:** Bất kỳ custom class nào xuất hiện trong tham số của `any()`, `captureAny()`, hay matchers khác đều cần `registerFallbackValue`.

---

## 14. Test Với Either (fpdart/dartz)

Nếu Repository và UseCase trả về `Either<Failure, T>` (như học ở Lesson 12), cần điều chỉnh cách test:

```dart
// domain/usecases/get_todos_usecase.dart - trả về Either
class GetTodosUseCase {
  final TodoRepository repository;
  GetTodosUseCase({required this.repository});

  Future<Either<Failure, List<Todo>>> execute() => repository.getTodos();
}
```

```dart
// test/domain/usecases/get_todos_test.dart - test với Either
import 'package:fpdart/fpdart.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockTodoRepository extends Mock implements TodoRepository {}

void main() {
  late MockTodoRepository mockRepo;
  late GetTodosUseCase useCase;

  final testTodos = [Todo(id: '1', title: 'Task 1', isCompleted: false)];

  setUp(() {
    mockRepo = MockTodoRepository();
    useCase = GetTodosUseCase(repository: mockRepo);
  });

  test('nên trả về Right(todos) khi repository thành công', () async {
    // Arrange - mock trả về Right
    when(() => mockRepo.getTodos())
        .thenAnswer((_) async => Right(testTodos));

    // Act
    final result = await useCase.execute();

    // Assert
    expect(result.isRight(), isTrue);
    result.fold(
      (_) => fail('Không nên trả về Left'),
      (todos) => expect(todos, equals(testTodos)),
    );
  });

  test('nên trả về Left(ServerFailure) khi repository thất bại', () async {
    // Arrange - mock trả về Left
    const failure = ServerFailure('Network error');
    when(() => mockRepo.getTodos())
        .thenAnswer((_) async => const Left(failure));

    // Act
    final result = await useCase.execute();

    // Assert
    expect(result.isLeft(), isTrue);
    result.fold(
      (f) => expect(f, isA<ServerFailure>()),
      (_) => fail('Không nên trả về Right'),
    );
  });
}
```

```dart
// Test BLoC với Either
blocTest<TodoBloc, TodoState>(
  'emits [TodoLoading, TodoLoaded] khi use case trả về Right',
  build: buildBloc,
  setUp: () {
    when(() => mockGetTodos.execute())
        .thenAnswer((_) async => Right(testTodos));
  },
  act: (bloc) => bloc.add(GetTodosEvent()),
  expect: () => [TodoLoading(), TodoLoaded(testTodos)],
);

blocTest<TodoBloc, TodoState>(
  'emits [TodoLoading, TodoError] khi use case trả về Left',
  build: buildBloc,
  setUp: () {
    when(() => mockGetTodos.execute())
        .thenAnswer((_) async => const Left(ServerFailure('Error')));
  },
  act: (bloc) => bloc.add(GetTodosEvent()),
  expect: () => [
    TodoLoading(),
    const TodoError('Error'),
  ],
);
```

---

## 15. Checklist & Câu Hỏi Ôn Tập

### 15.1. Checklist kiến thức cần nắm

- [ ] Giải thích được Kim Tự Tháp Testing và khi nào dùng loại test nào
- [ ] Viết được Unit Test theo AAA Pattern
- [ ] Biết dùng `group()`, `setUp()`, `tearDown()` để tổ chức test
- [ ] Sử dụng được các Matcher phổ biến (`equals`, `isA`, `throwsA`, `isEmpty`...)
- [ ] Biết tạo Mock bằng Mocktail và dùng `when/thenAnswer/verify`
- [ ] Hiểu khi nào dùng Mock vs Fake
- [ ] Biết `registerFallbackValue` khi Mocktail báo lỗi với custom type
- [ ] Viết được Widget Test với `testWidgets`, `find`, `tester.tap/enterText/pumpAndSettle`
- [ ] Viết được BLoC Test với `blocTest` package
- [ ] (Nâng cao) Test được Repository Impl với mock DataSource

### 15.2. Câu Hỏi Ôn Tập

**Câu 1:** Sự khác biệt giữa Mock và Fake là gì? Khi nào dùng cái nào?

> *Trả lời:* **Mock** là đối tượng giả lập có thể kiểm soát hoàn toàn hành vi và `verify` số lần gọi — dùng trong Unit Test để kiểm tra logic nghiệp vụ. **Fake** là implementation đơn giản thực sự có behavior (ví dụ: in-memory List thay vì DB) nhưng không có khả năng verify — dùng trong Integration Test hoặc khi cần đối tượng thực hành xử lý dữ liệu.

**Câu 2:** Tại sao phải gọi `await tester.pumpAndSettle()` sau khi tap button trong Widget Test?

> *Trả lời:* `pumpAndSettle()` rebuild widget tree và **đợi tất cả animation, async operations hoàn thành**. Nếu dùng `pump()` (rebuild một frame) mà có animation hoặc async như `showDialog`, widget có thể chưa render xong, khiến `expect` thất bại. `pumpAndSettle` = gọi `pump()` nhiều lần cho đến khi không còn gì pending.

**Câu 3:** `blocTest` hoạt động như thế nào? Tại sao nó tốt hơn tự test BLoC?

> *Trả lời:* `blocTest` tự động: (1) gọi `build()` tạo BLoC, (2) gọi `act()` dispatch event, (3) thu thập tất cả states phát ra, (4) so sánh với `expect()`, (5) gọi `verify()` nếu có. Nếu tự làm, phải subscribe stream và quản lý async/await phức tạp. `blocTest` giúp test đọc rõ hơn và xử lý đúng lifecycle của BLoC.

**Câu 4:** Khi nào cần dùng `registerFallbackValue` trong Mocktail?

> *Trả lời:* Khi dùng `any()` hoặc `captureAny()` với một **custom class** (không phải primitive type). Mocktail cần biết giá trị mẫu (fallback) cho kiểu đó để hoạt động. Tạo `class FakeX extends Fake implements X {}` rồi gọi `registerFallbackValue(FakeX())` trong `setUpAll`.

**Câu 5:** Theo Testing Pyramid, tại sao nên viết nhiều Unit Test hơn Integration Test?

> *Trả lời:* Unit Test: nhanh (ms), rẻ, dễ debug, chạy độc lập. Integration Test: chậm (phút), tốn tài nguyên, dễ bị "flaky" (kết quả không nhất quán do mạng, timing...). Nhiều Unit Test → phát hiện lỗi sớm, rẻ. Ít Integration Test → đảm bảo luồng chính hoạt động nhưng không lãng phí. Đây là nguyên lý của Testing Pyramid.

---

*Tài liệu được biên soạn cho Buổi 14 - Testing Trong Flutter (Unit, Widget, Integration)*
