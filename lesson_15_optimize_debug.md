# Lý Thuyết Buổi 15 - Tối ưu Hiệu Năng và Debugging

## Mục Lục

1. [Tổng Quan Về Hiệu Năng Flutter](#1-tổng-quan-về-hiệu-năng-flutter)
2. [Flutter Rendering Pipeline](#2-flutter-rendering-pipeline)
3. [Flutter DevTools](#3-flutter-devtools)
4. [Tối Ưu Hóa Rebuild](#4-tối-ưu-hóa-rebuild)
5. [Tối Ưu Hóa Build/Layout](#5-tối-ưu-hóa-buildlayout)
6. [Tối Ưu Hóa Memory](#6-tối-ưu-hóa-memory)
7. [Debugging Trong Flutter](#7-debugging-trong-flutter)
8. [Best Practices](#8-best-practices)
9. [Tổng Kết](#9-tổng-kết)

---

## 1. Tổng Quan Về Hiệu Năng Flutter

### 1.1. Tại Sao Hiệu Năng Quan Trọng?

Hiệu năng là yếu tố quyết định trải nghiệm người dùng (UX):

| Yếu tố | Tác động |
|--------|----------|
| **FPS (Frames Per Second)** | App mượt mà khi duy trì 60 FPS (hoặc 120 FPS trên thiết bị 120Hz) |
| **Thời gian khởi động** | Người dùng kỳ vọng app khởi động trong < 2 giây |
| **Thời gian phản hồi** | Mỗi thao tác chạm cần phản hồi trong < 100ms |
| **Bộ nhớ** | App chiếm quá nhiều RAM dễ bị hệ điều hành kill |

### 1.2. Mục Tiêu Hiệu Năng Mặc Định Của Flutter

Flutter được thiết kế để chạy ở **60 FPS** (hoặc **120 FPS** trên thiết bị hỗ trợ):

- **60 FPS:** Mỗi frame có ~16.6ms để render
- **120 FPS:** Mỗi frame có ~8.3ms để render

```dart
// Kiểm tra FPS trong quá trình phát triển
import 'package:flutter/material.dart';

class PerformanceOverlayWidget extends StatelessWidget {
  const PerformanceOverlayWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      // Bật Performance Overlay
      showPerformanceOverlay: true,
      home: MyHomePage(),
    );
  }
}
```

### 1.3. Khi Nào Cần Quan Tâm Đến Hiệu Năng?

- **List/Grid** với nhiều item (100+)
- **Animation** phức tạp
- **Image** có kích thước lớn
- **Network request** thường xuyên
- **State thay đổi** liên tục (real-time data)

---

## 2. Flutter Rendering Pipeline

### 2.1. Kiến Trúc Rendering

Flutter render một frame qua 3 giai đoạn chính:

```
Build → Layout → Paint
```

| Giai đoạn | Mô tả | Công cụ kiểm tra |
|-----------|-------|------------------|
| **Build** | Xây dựng Widget Tree | Widget Inspector |
| **Layout** | Tính toán kích thước và vị trí | Performance Overlay |
| **Paint** | Vẽ lên màn hình | Performance Overlay |

### 2.2. Widget Tree, Element Tree, Render Tree

```
Widget Tree      Element Tree       Render Tree
(Configuration)  (Instance)         (Layout/Paint)
     │               │                  │
  Container       ContainerElement    RenderBox
     │               │                  │
    Text           Text.Element       RenderParagraph
     │               │                  │
   Column          Column.Element     RenderFlex
```

- **Widget:** Cấu hình (immutable), được tạo mới mỗi lần rebuild
- **Element:** Instance của Widget, giữ reference đến State
- **RenderObject:** Xử lý layout và paint thực tế

### 2.3. Khi Nào Widget Bị Rebuild?

```dart
class CounterWidget extends StatefulWidget {
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _increment() {
    setState(() {
      _counter++; // → Gọi build() → Rebuild toàn bộ Widget Tree bên dưới
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Counter: $_counter'),  // Phần cần rebuild
        const SizedBox(height: 20),
        const Icon(Icons.star, size: 50),  // ❌ Cũng bị rebuild dù không thay đổi
        const Text('Static text'),  // ❌ Cũng bị rebuild dù không thay đổi
      ],
    );
  }
}
```

> **Vấn đề:** `setState` rebuild toàn bộ widget con, kể cả những phần không thay đổi.

---

## 3. Flutter DevTools

### 3.1. Giới Thiệu DevTools

**Flutter DevTools** là bộ công cụ debug và profile dành cho Flutter, chạy trên trình duyệt.

### 3.2. Cách Mở DevTools

```bash
# Cách 1: Từ terminal (trong khi app đang chạy)
flutter pub global activate devtools
flutter pub global run devtools

# Cách 2: Từ VS Code
# Mở Command Palette (Ctrl+Shift+P) → "Dart: Open DevTools"

# Cách 3: Từ command line với app đang chạy
flutter run --debug  # Sau đó bấm 'd' để mở DevTools
flutter run --profile  # Chạy ở chế độ Profile để đo hiệu năng thật
```

### 3.3. Các Tab Chính Trong DevTools

| Tab | Mục đích | Khi nào dùng |
|-----|----------|-------------|
| **Flutter Inspector** | Xem Widget Tree, kiểm tra layout | Thiết kế UI, debug layout |
| **Performance** | Đo FPS, phân tích frame | App bị giật, lag |
| **CPU Profiler** | Phân tích CPU usage | Tìm method chậm |
| **Memory** | Kiểm tra memory usage, rò rỉ | App dùng nhiều RAM |
| **Network** | Xem network requests | Debug API calls |
| **Debugger** | Debug code | Debug logic |
| **Logging** | Xem log từ app | Debug tổng quát |

### 3.4. Sử Dụng Performance View

Performance View cho phép kiểm tra từng frame:

```
┌─────────────────────────────────────────────────────────┐
│  Performance View                                        │
│                                                          │
│  FPS: 58.2  │  ████████████████████████████████████░░░  │
│                                                          │
│  Frame Timeline:                                         │
│  ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐    │
│  │██│██│██│██│██│██│██│██│██│██│██│██│██│██│██│██│    │
│  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │█ │█ │    │
│  └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘    │
│  ██ = Build  ██ = Layout  ██ = Paint                    │
└─────────────────────────────────────────────────────────┘
```

```dart
// Cách bật Performance Overlay trên thiết bị
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      showPerformanceOverlay: true, // Hiện FPS trên màn hình
      home: const HomePage(),
    );
  }
}
```

### 3.5. Sử Dụng Widget Inspector

Widget Inspector giúp visualize Widget Tree:

```dart
// Trong VS Code, mở Widget Inspector bằng cách:
// 1. Mở DevTools → Flutter Inspector
// 2. Click "Select Widget Mode" 
// 3. Click vào widget trên thiết bị → Xem thông tin

// Hoặc sử dụng code:
import 'package:flutter/rendering.dart';

void inspectWidget(BuildContext context) {
  // Bật chế độ debug cho layout
  debugPaintSizeEnabled = true;    // Vẽ viền quanh các widget
  debugPaintBaselinesEnabled = true; // Vẽ baseline cho text
  debugPaintPointersEnabled = true;  // Vẽ điểm touch
}
```

### 3.6. Sử Dụng Memory View

Kiểm tra memory usage và phát hiện memory leak:

```dart
// Giám sát memory trong code
import 'dart:developer';

void logMemoryUsage() {
  // Lấy thông tin memory từ Dart VM
  final info = ProcessInfo.currentRss / 1024 / 1024; // MB
  debugPrint('Current memory usage: ${info.toStringAsFixed(2)} MB');
}

// Kiểm tra số lượng instance của một class
int instanceCount = 0;

class MyService {
  MyService() {
    instanceCount++;
    debugPrint('MyService instances: $instanceCount');
  }
  
  void dispose() {
    instanceCount--;
  }
}
```

---

## 4. Tối Ưu Hóa Rebuild

### 4.1. Sử Dụng `const` Widget

**Vấn đề:** Mỗi lần `setState` được gọi, `build()` tạo lại toàn bộ widget con.

**Giải pháp:** Dùng `const` để Flutter biết widget không thay đổi và tái sử dụng.

```dart
// ❌ KHÔNG tối ưu - Mỗi rebuild đều tạo widget mới
@override
Widget build(BuildContext context) {
  return Column(
    children: [
      Text('Counter: $_counter'),
      SizedBox(height: 20),       // Tạo mới mỗi lần
      Icon(Icons.star, size: 50), // Tạo mới mỗi lần
      Text('Static text'),        // Tạo mới mỗi lần
    ],
  );
}

// ✅ Tối ưu - Dùng const cho widget không thay đổi
@override
Widget build(BuildContext context) {
  return Column(
    children: [
      Text('Counter: $_counter'), // Cần rebuild
      const SizedBox(height: 20),       // const → không rebuild
      const Icon(Icons.star, size: 50), // const → không rebuild
      const Text('Static text'),        // const → không rebuild
    ],
  );
}
```

### 4.2. Tách Biệt Widget

**Nguyên tắc:** Tách phần UI thay đổi thành widget riêng để giảm phạm vi rebuild.

```dart
// ❌ KHÔNG tối ưu - Toàn bộ màn hình rebuild khi counter thay đổi
class BadCounterScreen extends StatefulWidget {
  @override
  State<BadCounterScreen> createState() => _BadCounterScreenState();
}

class _BadCounterScreenState extends State<BadCounterScreen> {
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          // Phần này KHÔNG thay đổi nhưng vẫn rebuild
          const HeaderSection(),
          
          // Phần này CẦN thay đổi
          Text('Counter: $_counter', style: const TextStyle(fontSize: 40)),
          ElevatedButton(
            onPressed: () => setState(() => _counter++),
            child: const Text('Increment'),
          ),
          
          // Phần này KHÔNG thay đổi nhưng vẫn rebuild
          const FooterSection(),
        ],
      ),
    );
  }
}

// ✅ TỐI ƯU - Tách counter thành widget riêng
class GoodCounterScreen extends StatefulWidget {
  @override
  State<GoodCounterScreen> createState() => _GoodCounterScreenState();
}

class _GoodCounterScreenState extends State<GoodCounterScreen> {
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          const HeaderSection(),          // Không rebuild
          CounterDisplay(counter: _counter), // Widget riêng
          CounterButton(
            onPressed: () => setState(() => _counter++),
          ), // Widget riêng
          const FooterSection(),          // Không rebuild
        ],
      ),
    );
  }
}

// Widget con dạng StatelessWidget - dễ tối ưu
class CounterDisplay extends StatelessWidget {
  final int counter;
  
  const CounterDisplay({super.key, required this.counter});

  @override
  Widget build(BuildContext context) {
    return Text('Counter: $counter', style: const TextStyle(fontSize: 40));
  }
}
```

### 4.3. Sử Dụng `ValueListenableBuilder`

Khi chỉ một phần nhỏ UI thay đổi, dùng `ValueListenableBuilder` thay vì `setState`:

```dart
// ✅ Dùng ValueListenableBuilder để rebuild cục bộ
class OptimizedScreen extends StatefulWidget {
  @override
  State<OptimizedScreen> createState() => _OptimizedScreenState();
}

class _OptimizedScreenState extends State<OptimizedScreen> {
  final ValueNotifier<int> _counter = ValueNotifier<int>(0);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          const HeaderSection(),
          
          // Chỉ phần này rebuild khi counter thay đổi
          ValueListenableBuilder<int>(
            valueListenable: _counter,
            builder: (context, value, child) {
              return Text('Counter: $value',
                  style: const TextStyle(fontSize: 40));
            },
          ),
          
          ElevatedButton(
            onPressed: () => _counter.value++,
            child: const Text('Increment'),
          ),
          
          const FooterSection(),
        ],
      ),
    );
  }
}
```

### 4.4. Sử Dụng `Selector` (Provider) / `ref.watch` Chính Xác (Riverpod)

**Với Provider:**

```dart
// ❌ KHÔNG tối ưu - Watch toàn bộ provider
final countProvider = StateProvider<int>((ref) => 0);

// Mọi thay đổi ở countProvider đều rebuild Consumer
Consumer(builder: (context, ref, _) {
  final count = ref.watch(countProvider);
  return Text('$count');
});

// ✅ TỐI ƯU - Chỉ rebuild khi giá trị cụ thể thay đổi
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Chỉ rebuild khi count thay đổi
    final count = ref.watch(countProvider);
    
    // Widget con dùng const không rebuild
    return Column(
      children: [
        Text('Count: $count'),
        const StaticWidget(), // Không rebuild
      ],
    );
  }
}
```

### 4.5. Sử Dụng `RepaintBoundary`

Khi có animation hoặc phần UI riêng biệt, dùng `RepaintBoundary`:

```dart
// ✅ RepaintBoundary - Cô lập phần cần repaint
RepaintBoundary(
  child: CustomPaint(
    painter: MyPainter(),
    child: const SizedBox(width: 100, height: 100),
  ),
)
```

---

## 5. Tối Ưu Hóa Build/Layout

### 5.1. Sử Dụng ListView.builder (Lazy Loading)

**Vấn đề:** `ListView(children: [...])` tạo tất cả item cùng lúc, dù chưa hiển thị.

```dart
// ❌ KHÔNG tối ưu - Tạo 10000 widget ngay lập tức
ListView(
  children: List.generate(10000, (index) => ListTile(
    title: Text('Item $index'),
  )),
)

// ✅ TỐI ƯU - Lazy loading, chỉ tạo widget khi cần hiển thị
ListView.builder(
  itemCount: 10000,
  itemBuilder: (context, index) => ListTile(
    title: Text('Item $index'),
  ),
)
```

### 5.2. Sử Dụng `GridView.builder`

```dart
// ✅ Tối ưu cho GridView
GridView.builder(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
  ),
  itemCount: 1000,
  itemBuilder: (context, index) => Card(
    child: Center(child: Text('Item $index')),
  ),
)
```

### 5.3. Sử Dụng `const` Trong List Item

```dart
// ✅ Tối ưu list item
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return const Padding(    // const Padding
      padding: EdgeInsets.all(8.0),  // const EdgeInsets
      child: ListTile(
        leading: Icon(Icons.star),  // const Icon
        title: Text('Item'),        // Có thể không const nếu dùng item[index]
      ),
    );
  },
)
```

### 5.4. Tránh Lỗi Layout - RenderFlex Overflowed

```dart
// ❌ Lỗi: RenderFlex overflowed
Row(
  children: [
    Text('A very long text that will overflow the screen...'),
    Icon(Icons.star),
  ],
)

// ✅ Sửa: Dùng Flexible/Expanded hoặc SingleChildScrollView
Row(
  children: [
    Flexible(  // Cho phép text xuống dòng
      child: Text(
        'A very long text that will overflow the screen...',
        overflow: TextOverflow.ellipsis,  // Thêm "..." nếu quá dài
      ),
    ),
    const Icon(Icons.star),
  ],
)

// ✅ Hoặc dùng Wrap thay vì Row
Wrap(
  children: [
    const Text('A very long text...'),
    const Icon(Icons.star),
  ],
)
```

### 5.5. Tối Ưu Hóa Image

```dart
// ❌ KHÔNG tối ưu - Load ảnh với kích thước gốc
Image.asset('assets/large_image.jpg') // Có thể load ảnh 4000x3000 pixels

// ✅ TỐI ƯU - Cache và resize ảnh
Image.asset(
  'assets/large_image.jpg',
  cacheWidth: 200,   // Resize xuống 200px width
  cacheHeight: 150,  // Resize xuống 150px height
)

// ✅ Sử dụng cached_network_image cho ảnh từ network
// Thêm dependency: cached_network_image: ^3.3.0
CachedNetworkImage(
  imageUrl: 'https://example.com/large_image.jpg',
  placeholder: (context, url) => const CircularProgressIndicator(),
  errorWidget: (context, url, error) => const Icon(Icons.error),
)
```

### 5.6. Sử Dụng `AnimatedBuilder` / `AnimatedWidget`

Khi tạo animation, dùng các widget tối ưu:

```dart
// ✅ Tối ưu với AnimatedBuilder
AnimatedBuilder(
  animation: controller,
  builder: (context, child) {
    return Transform.rotate(
      angle: controller.value * 2 * pi,
      child: child, // child không rebuild
    );
  },
  child: const Icon(Icons.refresh, size: 50),
)
```

---

## 6. Tối Ưu Hóa Memory

### 6.1. Dispose Đúng Cách

```dart
class MyScreen extends StatefulWidget {
  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen> {
  late final AnimationController _controller;
  StreamSubscription? _subscription;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this, duration: ...);
    _subscription = someStream.listen((event) { ... });
  }

  @override
  void dispose() {
    _controller.dispose();      // Giải phóng AnimationController
    _subscription?.cancel();    // Hủy Stream subscription
    super.dispose();
  }
}
```

### 6.2. Tránh Memory Leak Với Stream

```dart
// ❌ KHÔNG tối ưu - Stream không được hủy
class LeakyWidget extends StatefulWidget {
  @override
  State<LeakyWidget> createState() => _LeakyWidgetState();
}

class _LeakyWidgetState extends State<LeakyWidget> {
  @override
  void initState() {
    super.initState();
    // Stream subscription không được lưu → không thể hủy
    someStream.listen((data) {
      setState(() { /* ... */ });
    });
  }
  
  // Không có dispose → memory leak!
}

// ✅ TỐI ƯU - Hủy stream trong dispose
class SafeWidget extends StatefulWidget {
  @override
  State<SafeWidget> createState() => _SafeWidgetState();
}

class _SafeWidgetState extends State<SafeWidget> {
  StreamSubscription? _subscription;

  @override
  void initState() {
    super.initState();
    _subscription = someStream.listen((data) {
      if (mounted) setState(() { /* ... */ });
    });
  }

  @override
  void dispose() {
    _subscription?.cancel();
    super.dispose();
  }
}
```

### 6.3. Kiểm Tra Memory Leak

```dart
// Sử dụng Dart DevTools Memory View để kiểm tra:
// 1. Chụp snapshot memory
// 2. Điều hướng vào màn hình cần test
// 3. Quay lại màn hình trước
// 4. Chụp snapshot thứ 2
// 5. So sánh: Nếu có object không được GC → memory leak

// Hoặc dùng code:
import 'package:flutter/foundation.dart';

void checkMemory() {
  // Chụp memory allocation
  final allocation = ProcessInfo.currentRss;
  debugPrint('Memory: ${allocation / 1024 / 1024} MB');
}
```

---

## 7. Debugging Trong Flutter

### 7.1. Print vs debugPrint

```dart
// ❌ Sử dụng print() - Có thể bị Android logcat cắt bớt
print('Debug message: $_counter');

// ✅ Sử dụng debugPrint() - Tự động xử lý log dài
debugPrint('Debug message: $_counter');

// ✅ debugPrint với custom wrap
debugPrint('Long message...', wrapWidth: 1024);
```

### 7.2. Sử Dụng `debugPrint` Hiệu Quả

```dart
// Log có cấu trúc
debugPrint('═══════════════════════════════');
debugPrint('  🏠 HomeScreen.build() called');
debugPrint('  📊 Counter: $_counter');
debugPrint('  👤 User: ${user.name}');
debugPrint('═══════════════════════════════');

// Log với runtimeType
debugPrint('[${runtimeType}] build() started');

// Log lifecycle
debugPrint('🟢 $runtimeType mounted');
debugPrint('🔴 $runtimeType disposed');
```

### 7.3. Sử Dụng `FlutterError`

```dart
// Cấu hình xử lý lỗi toàn cục
void main() {
  FlutterError.onError = (FlutterErrorDetails details) {
    FlutterError.presentError(details);
    debugPrint('🔥 Flutter Error: ${details.exception}');
    debugPrint('📋 Stack trace: ${details.stack}');
  };
  
  runApp(const MyApp());
}
```

### 7.4. Sử Dụng `debugDumpApp` và `debugDumpRenderTree`

```dart
import 'package:flutter/rendering.dart';
import 'package:flutter/material.dart';

void debugDump() {
  // Dump toàn bộ Widget Tree ra console
  debugDumpApp();
  
  // Dump toàn bộ Render Tree ra console
  debugDumpRenderTree();
  
  // Dump layer tree
  debugDumpLayerTree();
}
```

### 7.5. Sử Dụng Breakpoint Và Debugger

```dart
// Thêm debugger breakpoint trong code
void calculateTotal() {
  // debugger sẽ dừng ở đây khi chạy debug mode
  debugger(when: _counter > 10); // Chỉ dừng khi counter > 10
  
  final total = _counter * 2;
  debugPrint('Total: $total');
}
```

### 7.6. Debug Mode Flags

```dart
import 'package:flutter/rendering.dart';

void enableDebugFlags() {
  // Vẽ viền đỏ quanh widget bị overflow
  debugPaintSizeEnabled = true;
  
  // Vẽ baseline cho text
  debugPaintBaselinesEnabled = true;
  
  // Highlight điểm touch
  debugPaintPointersEnabled = true;
  
  // Hiện FPS
  debugRepaintRainbowEnabled = true; // Đổi màu mỗi lần repaint
}
```

---

## 8. Best Practices

### 8.1. Checklist Tối Ưu Hiệu Năng

| Kiểm tra | Mô tả | Mức độ |
|----------|-------|--------|
| ☐ Sử dụng `const` cho widget không thay đổi | Giảm rebuild | 🔥 Cao |
| ☐ Tách widget thành phần nhỏ | Giảm phạm vi rebuild | 🔥 Cao |
| ☐ Dùng `ListView.builder` thay vì `ListView()` | Lazy loading | 🔥 Cao |
| ☐ Dùng `ValueListenableBuilder` cho state nhỏ | Rebuild cục bộ | ⚡ Trung bình |
| ☐ Dispose controller, stream subscription | Tránh memory leak | 🔥 Cao |
| ☐ Resize ảnh với `cacheWidth`/`cacheHeight` | Giảm memory | ⚡ Trung bình |
| ☐ Sử dụng `RepaintBoundary` | Cô lập repaint | ⚡ Trung bình |
| ☐ Tránh tạo object mới trong build | Giảm GC | 📋 Thấp |
| ☐ Sử dụng `Selector`/`ref.watch` chính xác | Giảm rebuild | 🔥 Cao |

### 8.2. Công Cụ Debugging

| Công cụ | Mục đích | Cách dùng |
|---------|----------|-----------|
| `debugPrint()` | Log có kiểm soát | Thay thế `print()` |
| `debugDumpApp()` | Xem Widget Tree | Gọi trong code |
| `debugDumpRenderTree()` | Xem Render Tree | Gọi trong code |
| `debugger()` | Breakpoint tạm thời | Gọi trong code |
| `Performance Overlay` | Xem FPS realtime | Bật trong MaterialApp |
| `DevTools` | Profile toàn diện | Mở từ VS Code/Terminal |

### 8.3. Lưu Ý Khi Debug

1. **Chạy ở chế độ Profile** khi đo hiệu năng:
   ```bash
   flutter run --profile
   ```

2. **Tắt debug flags** trước khi release:
   ```bash
   flutter build apk --release
   flutter build ios --release
   ```

3. **Kiểm tra trên thiết bị thật** - Giả lập không phản ánh đúng hiệu năng.

4. **Benchmark trước và sau** khi tối ưu để biết cải thiện bao nhiêu

---

## 9. Tổng Kết

### 9.1. Những Điều Quan Trọng Nhất

1. **Hiểu rendering pipeline:** Build → Layout → Paint
2. **Luôn dùng `const`** cho widget không thay đổi
3. **Tách widget** để giảm phạm vi rebuild
4. **Sử dụng DevTools** thường xuyên để kiểm tra hiệu năng
5. **Dispose đúng cách** để tránh memory leak

---

## 10. Isolate và `compute()` - Tác Vụ Nặng Trên Background

### 10.1. Vấn đề: Main Isolate bị Block

Dart chạy trên **một thread duy nhất (main isolate)**. Nếu thực hiện tác vụ nặng (parse JSON lớn, mã hóa, xử lý ảnh) trên main isolate → UI bị **freeze** (đóng băng).

```dart
// ❌ KHÔNG tối ưu - Block main thread
Future<void> processLargeData() async {
  final data = await api.fetchLargeJson(); // OK - async không block
  
  // ❌ Đây block main isolate - UI freeze!
  final result = parseAndProcessJson(data); // Nặng: 500ms CPU
  
  setState(() => _result = result);
}
```

### 10.2. Giải pháp: `compute()`

`compute()` chạy một **top-level function** trên background isolate:

```dart
// Hàm phải là top-level hoặc static (không capture closure)
List<Todo> parseTodos(String jsonString) {
  final jsonList = json.decode(jsonString) as List<dynamic>;
  return jsonList.map((j) => Todo.fromJson(j)).toList();
}

// ✅ Dùng compute() để không block UI
Future<void> fetchAndParseTodos() async {
  final jsonString = await http.get('https://api.example.com/todos')
      .then((r) => r.body);
  
  // Chạy parseTodos trên background isolate - UI không bị freeze
  final todos = await compute(parseTodos, jsonString);
  
  setState(() => _todos = todos);
}
```

### 10.3. Giải pháp: `Isolate.run()` (Dart 2.19+)

```dart
// Dart 2.19+ - Ngắn gọn hơn, hỗ trợ closure
Future<void> processData() async {
  final result = await Isolate.run(() {
    // Chạy trên isolate mới
    return heavyComputation(someData);
  });
  setState(() => _result = result);
}
```

### 10.4. Khi nào dùng Isolate/compute?

| Tác vụ | Block UI? | Dùng compute/Isolate? |
|--------|-----------|----------------------|
| `await http.get(...)` | Không (async) | Không cần |
| Parse JSON nhỏ (< 1000 items) | Rất ít | Không cần |
| Parse JSON lớn (10000+ items) | Có | ✅ Nên dùng |
| Mã hóa / giải mã dữ liệu | Có | ✅ Nên dùng |
| Xử lý ảnh (resize, filter) | Có | ✅ Nên dùng |
| Thuật toán phức tạp (sort lớn) | Có | ✅ Nên dùng |

---

## 11. Lazy Loading & Pagination

### 11.1. Vấn đề với List không có Pagination

Khi fetch 10,000 items cùng lúc từ API → tốn RAM, chờ lâu, UX kém.

### 11.2. Infinite Scroll với `ListView.builder`

```dart
class PaginatedTodoList extends StatefulWidget {
  @override
  State<PaginatedTodoList> createState() => _PaginatedTodoListState();
}

class _PaginatedTodoListState extends State<PaginatedTodoList> {
  final List<Todo> _todos = [];
  final ScrollController _scrollController = ScrollController();
  bool _isLoading = false;
  bool _hasMore = true;
  int _page = 1;
  static const _pageSize = 20;

  @override
  void initState() {
    super.initState();
    _loadMore();

    // Nghe scroll: khi gần cuối → load thêm
    _scrollController.addListener(() {
      final position = _scrollController.position;
      if (position.pixels >= position.maxScrollExtent - 200 &&
          !_isLoading &&
          _hasMore) {
        _loadMore();
      }
    });
  }

  Future<void> _loadMore() async {
    if (_isLoading) return;
    setState(() => _isLoading = true);

    final newTodos = await api.getTodos(page: _page, limit: _pageSize);

    setState(() {
      _todos.addAll(newTodos);
      _page++;
      _isLoading = false;
      _hasMore = newTodos.length == _pageSize;
    });
  }

  @override
  void dispose() {
    _scrollController.dispose(); // ⭐ Luôn dispose
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      controller: _scrollController,
      itemCount: _todos.length + (_isLoading ? 1 : 0),
      itemBuilder: (context, index) {
        if (index == _todos.length) {
          // Loading indicator ở cuối list
          return const Center(child: CircularProgressIndicator());
        }
        return TodoItemWidget(todo: _todos[index]);
      },
    );
  }
}
```

---

## 12. Sliver - Tối Ưu Scrolling Phức Tạp

### 12.1. Khi nào cần Sliver?

Dùng **Sliver** khi cần:
- AppBar thu nhỏ/mở rộng khi scroll (collapsible)
- Kết hợp nhiều loại layout trong cùng một scroll view
- Header sticky, grid và list trong cùng scroll

### 12.2. Ví dụ `CustomScrollView` với Slivers

```dart
CustomScrollView(
  slivers: [
    // AppBar thu nhỏ khi scroll
    const SliverAppBar(
      expandedHeight: 200.0,
      floating: false,
      pinned: true,
      flexibleSpace: FlexibleSpaceBar(
        title: Text('My App'),
        background: Image.asset('assets/header.jpg', fit: BoxFit.cover),
      ),
    ),

    // Header cố định
    SliverToBoxAdapter(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Text('Danh sách Todo', style: Theme.of(context).textTheme.headlineSmall),
      ),
    ),

    // Grid section
    SliverGrid(
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        childAspectRatio: 3,
      ),
      delegate: SliverChildBuilderDelegate(
        (context, index) => CategoryCard(category: categories[index]),
        childCount: categories.length,
      ),
    ),

    // Divider
    const SliverToBoxAdapter(child: Divider()),

    // Lazy list
    SliverList(
      delegate: SliverChildBuilderDelegate(
        (context, index) => TodoItemWidget(todo: todos[index]),
        childCount: todos.length,
      ),
    ),

    // Loading indicator cuối
    const SliverToBoxAdapter(
      child: Center(child: CircularProgressIndicator()),
    ),
  ],
)
```

### 12.3. `SliverList` vs `ListView.builder`

| | `ListView.builder` | `SliverList` |
|---|---|---|
| Dùng độc lập | ✅ | ❌ (cần `CustomScrollView`) |
| Kết hợp với Sliver khác | ❌ | ✅ |
| Lazy loading | ✅ | ✅ |
| Collapsible AppBar | ❌ | ✅ |

---

## 13. Tối Ưu State Management (BLoC)

### 13.1. `buildWhen` - Giới Hạn Khi Rebuild

Mặc định `BlocBuilder` rebuild mỗi khi state thay đổi. Dùng `buildWhen` để chỉ rebuild khi cần:

```dart
BlocBuilder<TodoBloc, TodoState>(
  // Chỉ rebuild khi chuyển từ Loading → Loaded (không rebuild khi Error)
  buildWhen: (previous, current) {
    return current is TodoLoaded || current is TodoLoading;
  },
  builder: (context, state) {
    if (state is TodoLoading) return const CircularProgressIndicator();
    if (state is TodoLoaded) return TodoListView(todos: state.todos);
    return const SizedBox.shrink(); // Không rebuild khi Error
  },
)
```

### 13.2. `listenWhen` - Giới Hạn Side Effects

```dart
BlocListener<TodoBloc, TodoState>(
  // Chỉ show SnackBar khi có lỗi
  listenWhen: (previous, current) => current is TodoError,
  listener: (context, state) {
    if (state is TodoError) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message)),
      );
    }
  },
  child: const TodoListView(),
)
```

### 13.3. `select` Trong Riverpod - Watch Một Phần State

```dart
// ❌ Watch toàn bộ state → rebuild cả khi chỉ 1 field thay đổi
final allTodos = ref.watch(todoNotifierProvider);

// ✅ Chỉ watch số lượng todos → chỉ rebuild khi count thay đổi
final todoCount = ref.watch(
  todoNotifierProvider.select((state) => state.length),
);

// ✅ Watch nhiều field cụ thể
final isLoading = ref.watch(
  todoNotifierProvider.select((asyncValue) => asyncValue.isLoading),
);
```

---

## 14. Static Analysis - Phát Hiện Vấn Đề Sớm

### 14.1. `flutter analyze` và `flutter_lints`

```yaml
# pubspec.yaml
dev_dependencies:
  flutter_lints: ^4.0.0
```

```yaml
# analysis_options.yaml
include: package:flutter_lints/flutter.yaml

linter:
  rules:
    # Performance rules
    - prefer_const_constructors        # Dùng const khi có thể
    - prefer_const_declarations        # Dùng const cho literals
    - prefer_const_literals_to_create_immutables  # Const collections
    - avoid_unnecessary_containers     # Tránh Container không cần thiết
    - sized_box_for_whitespace         # Dùng SizedBox thay vì Container trống

    # Code quality
    - prefer_final_fields              # Field không đổi thì final
    - unnecessary_this                 # Bỏ this. khi không cần
    - require_trailing_commas          # Trailing comma để format đẹp
```

```bash
# Chạy analyze
flutter analyze

# Tìm và sửa tự động các vấn đề đơn giản
dart fix --apply
```

### 14.2. Các Warning Thường Gặp Và Cách Sửa

```dart
// ⚠️ avoid_unnecessary_containers
// ❌ Container không cần thiết
Container(child: Text('Hello'))
// ✅ Dùng trực tiếp
Text('Hello')

// ⚠️ sized_box_for_whitespace
// ❌
Container(width: 20, height: 20)
// ✅
const SizedBox(width: 20, height: 20)

// ⚠️ prefer_const_constructors
// ❌
Icon(Icons.star)
// ✅
const Icon(Icons.star)
```

---

## 15. Checklist & Câu Hỏi Ôn Tập

### 15.1. Checklist Tối Ưu Hiệu Năng

- [ ] Sử dụng `const` cho widget không có tham số động
- [ ] Tách widget thành phần nhỏ để giảm phạm vi rebuild
- [ ] Dùng `ListView.builder` thay vì `ListView(children: [...])`
- [ ] Dispose `AnimationController`, `TextEditingController`, `StreamSubscription` trong `dispose()`
- [ ] Kiểm tra memory leak bằng DevTools Memory tab
- [ ] Dùng `compute()` hoặc `Isolate.run()` cho tác vụ CPU nặng
- [ ] Implement pagination thay vì load tất cả dữ liệu một lần
- [ ] Dùng `buildWhen`/`listenWhen` trong BLoC để giảm rebuild không cần thiết
- [ ] Chạy `flutter analyze` và sửa các warning
- [ ] Đo hiệu năng ở chế độ `--profile`, không phải `--debug`

### 15.2. Câu Hỏi Ôn Tập

**Câu 1:** `print()` khác `debugPrint()` thế nào? Tại sao nên dùng `debugPrint()`?

> *Trả lời:* `print()` ghi trực tiếp ra stdout, trên Android bị logcat cắt bớt nếu dài hơn 1000 ký tự. `debugPrint()` tự động **throttle** (giới hạn tốc độ) để tránh bị cắt, và chỉ hoạt động ở debug mode — ở release mode nó là no-op (không làm gì), nên không ảnh hưởng hiệu năng production.

**Câu 2:** Khi nào nên dùng `ListView.builder` thay vì `ListView(children: [...])`?

> *Trả lời:* Khi số lượng item **không cố định hoặc nhiều hơn ~20**. `ListView(children: [...])` tạo **tất cả widget ngay lập tức** dù chưa hiển thị. `ListView.builder` chỉ tạo widget khi cần hiển thị trên màn hình (lazy loading), giúp giảm memory và thời gian build đáng kể với danh sách dài.

**Câu 3:** Làm thế nào để kiểm tra FPS của ứng dụng Flutter?

> *Trả lời:* Có 3 cách: (1) Bật `showPerformanceOverlay: true` trong `MaterialApp` để xem FPS bar trực tiếp trên màn hình. (2) Mở **Flutter DevTools → Performance tab** để xem chi tiết từng frame (Build/Layout/Paint time). (3) Chạy `flutter run --profile` để đo hiệu năng thực tế (không dùng `--debug` vì debug mode chậm hơn nhiều).

**Câu 4:** `const` giúp tối ưu hiệu năng như thế nào trong Flutter?

> *Trả lời:* Flutter **tái sử dụng** widget `const` thay vì tạo mới mỗi lần `build()` được gọi. Khi `setState` hoặc rebuild xảy ra, Flutter so sánh object reference — nếu là cùng `const` instance → **bỏ qua rebuild**. Điều này đặc biệt có lợi khi widget `const` nằm bên cạnh widget có thay đổi.

**Câu 5:** `compute()` giải quyết vấn đề gì? Khi nào dùng?

> *Trả lời:* `compute()` chạy một top-level function trên **background isolate** riêng biệt, tránh block main isolate (UI thread). Dùng khi: (1) Parse JSON lớn (10,000+ items), (2) Mã hóa/giải mã dữ liệu, (3) Xử lý ảnh nặng, (4) Thuật toán tính toán tốn CPU. *Không cần* dùng cho các tác vụ I/O async (network, file) vì chúng không block main thread.

**Câu 6:** `buildWhen` trong BLoC giúp gì? Cho ví dụ thực tế.

> *Trả lời:* `buildWhen` là callback trả về `bool` quyết định **có rebuild widget hay không** khi state thay đổi. Ví dụ: BLoC có nhiều state (Loading, Loaded, Error, Refreshing) nhưng một widget chỉ quan tâm đến Loaded và Loading — dùng `buildWhen: (prev, curr) => curr is TodoLoaded || curr is TodoLoading` để tránh rebuild khi state là Error hoặc Refreshing.

---

*Tài liệu được biên soạn cho Buổi 15 - Tối Ưu Hiệu Năng và Debugging trong Flutter*

### Tài Liệu Tham Khảo

| Ref | Tên Tài Liệu | Nguồn |
|-----|--------------|-------|
| [1] | Flutter DevTools Documentation | [https://docs.flutter.dev/tools/devtools](https://docs.flutter.dev/tools/devtools) |
| [2] | Performance best practices | [https://docs.flutter.dev/perf/rendering/best-practices](https://docs.flutter.dev/perf/rendering/best-practices) |
| [3] | Debugging Flutter apps | [https://docs.flutter.dev/testing/debugging](https://docs.flutter.dev/testing/debugging) |
| [4] | Flutter Performance Guide | [https://docs.flutter.dev/perf](https://docs.flutter.dev/perf) |
| [5] | Common Flutter errors | [https://docs.flutter.dev/testing/common-errors](https://docs.flutter.dev/testing/common-errors) |
| [6] | Dart Isolates | [https://dart.dev/language/concurrency](https://dart.dev/language/concurrency) |
| [7] | flutter_lints | [https://pub.dev/packages/flutter_lints](https://pub.dev/packages/flutter_lints) |
