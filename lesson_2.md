# Buổi 2 - Flutter Widgets & Layout

## Mục Tiêu Buổi Học

Sau khi hoàn thành buổi học này, bạn sẽ có khả năng:

- Phân biệt rõ ràng giữa Stateless Widget và Stateful Widget, biết khi nào nên sử dụng từng loại
- Áp dụng thành thạo các Widget Layout cơ bản (Row, Column, Container, Expanded) để xây dựng giao diện
- Hiểu nguyên lý hoạt động của Hot Reload và cách nó tăng tốc độ phát triển ứng dụng
- Tư duy về Widget - nhận thức rằng mọi thứ trong Flutter đều là Widget
- Tự tìm kiếm và học Widget mới từ Flutter Documentation

---

## Phần 1: Nền Tảng Cần Biết

### 1.1 Dart Cơ Bản

Trước khi đi sâu vào Flutter Widgets, bạn cần nắm vững một số kiến thức Dart:

- **Hàm (Functions)**: Cách khai báo hàm, tham số, giá trị trả về
- **Lớp (Classes)**: Khái niệm về class, constructor, phương thức (method)
- **Khai báo biến**: Hiểu về kiểu dữ liệu, final, const, các Collection như List, Map
- **Lambda/Anonymous Functions**: Cách viết hàm ngắn gọn sử dụng `=>`

**Ví dụ Dart cơ bản:**

```dart
// Hàm bình thường
int add(int a, int b) {
  return a + b;
}

// Hàm ngắn gọn (lambda)
int subtract(int a, int b) => a - b;

// Class cơ bản
class Person {
  String name;
  int age;
  
  Person(this.name, this.age);
  
  void introduce() {
    print('Tôi là $name, $age tuổi');
  }
}
```

### 1.2 Liên Hệ với HTML/CSS

Nếu bạn đã học web development, hãy tương đương hóa:

| Khái Niệm Web | Khái Niệm Flutter | Chức Năng |
|---------------|-------------------|-----------|
| `<div>` hoặc `<section>` | Container | Một khung/vùng chứa nội dung |
| CSS Flexbox `flex-direction: row` | Row | Sắp xếp các phần tử theo chiều ngang |
| CSS Flexbox `flex-direction: column` | Column | Sắp xếp các phần tử theo chiều dọc |
| CSS `padding`, `margin` | Padding, Margin | Khoảng cách bên trong/ngoài |
| CSS `justify-content: center` | mainAxisAlignment | Căn chỉnh theo trục chính |
| CSS `align-items: center` | crossAxisAlignment | Căn chỉnh theo trục phụ |

---

## Phần 2: Widget - Khối Xây Dựng Cơ Bản

### 2.1 "Everything is a Widget" - Triết Lý Cốt Lõi

Trong Flutter, mọi thứ bạn thấy trên màn hình đều là Widget. Một Widget là một thành phần giao diện có thể tái sử dụng. Ví dụ:

- **Text** để hiển thị chữ
- **Button** để xử lý tương tác
- **Image** để hiển thị hình ảnh
- **Container** để nhóm các Widget lại
- **Row/Column** để sắp xếp các Widget theo hàng hoặc cột

### 2.2 Cấu Trúc Cơ Bản của Một Widget

Mỗi Widget là một class thừa kế từ `Widget`. Widget có phương thức quan trọng nhất là `build()`, nó trả về một Widget khác hoặc cây Widget.

```dart
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text('Xin chào');
  }
}
```

**Giải thích:**

- `extends StatelessWidget`: Widget không có state (giải thích chi tiết ở phần 2.3)
- `build(BuildContext context)`: Phương thức vẽ lại giao diện
- `return`: Trả về một Widget được hiển thị

---

## Phần 3: StatelessWidget vs StatefulWidget

### 3.1 StatelessWidget - Widget Tĩnh

StatelessWidget là Widget mà không thay đổi trong suốt vòng đời của nó. Một khi được xây dựng, nó không thể cập nhật UI.

**Đặc điểm:**

- Không có state (trạng thái)
- `build()` chỉ được gọi một lần khi Widget được tạo
- Nhẹ, hiệu suất tốt
- Dùng cho nội dung tĩnh: tiêu đề, biểu tượng, văn bản không thay đổi

**Ví dụ StatelessWidget:**

```dart
class WelcomeCard extends StatelessWidget {
  final String userName;
  
  const WelcomeCard({required this.userName});
  
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.all(16),
      child: Text('Chào mừng, $userName!'),
    );
  }
}
```

### 3.2 StatefulWidget - Widget Động

StatefulWidget là Widget có khả năng thay đổi trạng thái nội bộ. Khi state thay đổi, nó có thể vẽ lại giao diện (rebuild).

**Đặc điểm:**

- Có state (trạng thái) lưu trữ trong class State
- Có phương thức `setState()` để thay đổi state và trigger rebuild
- Dùng cho nội dung động: nút bấm, biểu mẫu, bộ đếm

**Cấu Trúc StatefulWidget:**

StatefulWidget có hai class:

1. **StatefulWidget class** - định nghĩa Widget
2. **State class** - quản lý trạng thái và hiển thị

```dart
class CounterButton extends StatefulWidget {
  @override
  State<CounterButton> createState() => _CounterButtonState();
}

class _CounterButtonState extends State<CounterButton> {
  int count = 0;  // State
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Số lần bấm: $count'),
        ElevatedButton(
          onPressed: () {
            setState(() {
              count++;  // Thay đổi state
            });
          },
          child: Text('Bấm tôi'),
        ),
      ],
    );
  }
}
```

**Giải thích từng bước:**

1. `CounterButton extends StatefulWidget` - Định nghĩa Widget
2. `createState()` - Tạo object State
3. `_CounterButtonState extends State<CounterButton>` - Class quản lý state
4. `int count = 0` - Biến state
5. `setState()` - Thay đổi state và rebuild UI
6. `build()` - Vẽ UI dựa vào state hiện tại

### 3.3 Sơ Đồ Quyết Định: Sử Dụng Loại Widget Nào?

```
Nội dung có thay đổi không?
    |
    +-- KHÔNG (tĩnh) --> StatelessWidget
    |
    +-- CÓ (động)
         |
         +-- Thay đổi từ user interaction (click, input)? 
              --> StatefulWidget
         |
         +-- Thay đổi từ dữ liệu ngoài (API, Database)?
              --> StatefulWidget (sử dụng lifecycle methods)
```

---

## Phần 4: Widget Layout Cơ Bản

### 4.1 Container - Khung Chứa Cơ Bản

Container là Widget chứa một Widget con và cho phép bạn cấu hình kích thước, màu sắc, padding, margin, border, v.v.

```dart
Container(
  width: 200,
  height: 100,
  padding: EdgeInsets.all(16),  // Khoảng cách bên trong
  margin: EdgeInsets.all(8),     // Khoảng cách bên ngoài
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(8),
    border: Border.all(color: Colors.black, width: 2),
  ),
  child: Text('Nội dung bên trong'),
)
```

**Các thuộc tính quan trọng:**

- `width`, `height` - Kích thước
- `padding` - Khoảng cách từ nội dung đến viền
- `margin` - Khoảng cách bên ngoài
- `decoration` - Trang trí (màu, border, shadow)
- `child` - Widget bên trong

### 4.2 Row - Sắp Xếp Theo Hàng (Chiều Ngang)

Row sắp xếp các Widget con theo chiều ngang (trái sang phải).

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.center,  // Căn chỉnh theo chiều ngang
  crossAxisAlignment: CrossAxisAlignment.center, // Căn chỉnh theo chiều dọc
  children: [
    Text('Chữ A'),
    SizedBox(width: 16),  // Khoảng cách
    Text('Chữ B'),
    SizedBox(width: 16),
    Text('Chữ C'),
  ],
)
```

**Các giá trị mainAxisAlignment:**

- `MainAxisAlignment.start` - Căn trái
- `MainAxisAlignment.center` - Căn giữa
- `MainAxisAlignment.end` - Căn phải
- `MainAxisAlignment.spaceEvenly` - Chia khoảng cách đều nhau
- `MainAxisAlignment.spaceBetween` - Khoảng cách bằng nhau giữa các phần tử

**Các giá trị crossAxisAlignment:**

- `CrossAxisAlignment.start` - Căn trên
- `CrossAxisAlignment.center` - Căn giữa
- `CrossAxisAlignment.end` - Căn dưới
- `CrossAxisAlignment.stretch` - Co dãn để đầy đủ

### 4.3 Column - Sắp Xếp Theo Cột (Chiều Dọc)

Column sắp xếp các Widget con theo chiều dọc (trên xuống dưới). Cú pháp tương tự Row.

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,   // Căn chỉnh theo chiều dọc
  crossAxisAlignment: CrossAxisAlignment.center, // Căn chỉnh theo chiều ngang
  children: [
    Text('Dòng 1'),
    SizedBox(height: 16),  // Khoảng cách
    Text('Dòng 2'),
    SizedBox(height: 16),
    Text('Dòng 3'),
  ],
)
```

> **Lưu ý:** Trong Column, `mainAxisAlignment` kiểm soát căn chỉnh dọc, `crossAxisAlignment` kiểm soát căn chỉnh ngang (ngược lại với Row).

### 4.4 Expanded - Sử Dụng Không Gian Có Sẵn

Expanded cho phép một Widget con chiếm tất cả không gian còn lại trong Parent. Rất hữu ích khi bạn muốn Widget co dãn để lấp đầy không gian.

```dart
Row(
  children: [
    Container(
      width: 50,
      height: 50,
      color: Colors.red,
    ),
    Expanded(
      child: Container(
        color: Colors.blue,
        child: Text('Widget này chiếm hết không gian còn lại'),
      ),
    ),
    Container(
      width: 50,
      height: 50,
      color: Colors.green,
    ),
  ],
)
```

Với Expanded, widget xanh sẽ chiếm hết không gian nằm giữa hai khối màu đỏ và xanh lá.

Nếu có nhiều Expanded trong cùng một Row/Column, chúng sẽ chia đều không gian:

```dart
Row(
  children: [
    Expanded(
      child: Container(color: Colors.red, child: Text('25%')),
    ),
    Expanded(
      child: Container(color: Colors.blue, child: Text('25%')),
    ),
    Expanded(
      child: Container(color: Colors.green, child: Text('50%')),
      flex: 2,  // Chiếm 2 phần thay vì 1 phần
    ),
  ],
)
```

### 4.5 Padding & SizedBox

**Padding** thêm khoảng cách bên trong một Widget:

```dart
Padding(
  padding: EdgeInsets.all(16),  // Tất cả phía: 16
  // hoặc
  // padding: EdgeInsets.only(top: 16, bottom: 16),  // Riêng từng phía
  // hoặc
  // padding: EdgeInsets.symmetric(horizontal: 16, vertical: 8),
  child: Text('Văn bản có padding'),
)
```

**SizedBox** tạo một khoảng trắng với kích thước cụ thể:

```dart
Column(
  children: [
    Text('Dòng 1'),
    SizedBox(height: 20),  // Khoảng cách 20
    Text('Dòng 2'),
  ],
)
```

### 4.6 Center - Căn Giữa

Center căn giữa Widget con theo cả hai chiều:

```dart
Center(
  child: Text('Chữ này nằm giữa màn hình'),
)
```

---

## Phần 5: Hot Reload - Tăng Tốc Độ Phát Triển

### 5.1 Hot Reload là gì?

Hot Reload là tính năng cho phép bạn thấy ngay kết quả của thay đổi code mà không cần khởi động lại ứng dụng hoàn toàn.

**Quy trình:**

1. Sửa code
2. Nhấn `Ctrl+S` (hoặc Save file)
3. Flutter tự động reload - UI cập nhật trong vài milliseconds
4. Trạng thái ứng dụng thường được giữ lại

### 5.2 Cách Sử Dụng Hot Reload

- **Trong Android Studio / VS Code**: Nhấn `Ctrl+S` để lưu, hot reload sẽ chạy tự động
- **Trong Terminal**: Nhấn `r` để Hot Reload, `R` để Full Restart
- **Trong Flutter DevTools**: Nhấn nút Hot Reload

### 5.3 Hot Reload vs Hot Restart

| Tính Năng | Hot Reload | Hot Restart |
|-----------|------------|-------------|
| Tốc độ | Nhanh (< 1 giây) | Chậm (2-5 giây) |
| Giữ State | Có | Không |
| Sử Dụng | Thay đổi UI, logic thường | Thay đổi main(), khởi tạo |

---

## Phần 6: Bài Tập Thực Hành

### 6.1 Bài Tập 1: Xây Dựng Thẻ Thông Tin (Stateless)

Tạo một thẻ (card) hiển thị thông tin người dùng với StatelessWidget.

**Yêu cầu:**

- Hiển thị tên, email, số điện thoại
- Sử dụng Container để tạo viền và padding
- Sử dụng Column để sắp xếp thông tin theo chiều dọc
- Sử dụng Row để sắp xếp icon và text

**Code mẫu:**

```dart
class UserCard extends StatelessWidget {
  final String name;
  final String email;
  final String phone;
  
  const UserCard({
    required this.name,
    required this.email,
    required this.phone,
  });
  
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.all(16),
      margin: EdgeInsets.all(8),
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(8),
        border: Border.all(color: Colors.grey, width: 1),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            name,
            style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
          ),
          SizedBox(height: 8),
          Row(
            children: [
              Icon(Icons.email),
              SizedBox(width: 8),
              Text(email),
            ],
          ),
          SizedBox(height: 8),
          Row(
            children: [
              Icon(Icons.phone),
              SizedBox(width: 8),
              Text(phone),
            ],
          ),
        ],
      ),
    );
  }
}
```

### 6.2 Bài Tập 2: Bộ Đếm (Stateful)

Tạo một bộ đếm với nút tăng/giảm bằng StatefulWidget.

**Yêu cầu:**

- Hiển thị số lần bấm hiện tại
- Nút "Tăng" để tăng số
- Nút "Giảm" để giảm số
- Nút "Reset" để đặt lại về 0
- Sử dụng `setState()` để cập nhật UI

**Code mẫu:**

```dart
class Counter extends StatefulWidget {
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;
  
  void increment() {
    setState(() {
      count++;
    });
  }
  
  void decrement() {
    setState(() {
      count--;
    });
  }
  
  void reset() {
    setState(() {
      count = 0;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.all(16),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        crossAxisAlignment: CrossAxisAlignment.center,
        children: [
          Text(
            'Số lần bấm: $count',
            style: TextStyle(fontSize: 32, fontWeight: FontWeight.bold),
          ),
          SizedBox(height: 32),
          Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              ElevatedButton(
                onPressed: decrement,
                child: Text('Giảm'),
              ),
              SizedBox(width: 16),
              ElevatedButton(
                onPressed: increment,
                child: Text('Tăng'),
              ),
              SizedBox(width: 16),
              ElevatedButton(
                onPressed: reset,
                child: Text('Reset'),
              ),
            ],
          ),
        ],
      ),
    );
  }
}
```

### 6.3 Bài Tập 3: Dashboard Đơn Giản

Kết hợp các Widget Layout để tạo một dashboard.

**Yêu cầu:**

- Sử dụng Row/Column để sắp xếp các phần tử
- Sử dụng Expanded để tạo bố cục linh hoạt
- Sử dụng Container để tạo card
- Có ít nhất 4 card hiển thị thông tin khác nhau

**Gợi ý:**

```dart
class Dashboard extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // Header
        Container(
          padding: EdgeInsets.all(16),
          color: Colors.blue,
          child: Text(
            'Dashboard',
            style: TextStyle(color: Colors.white, fontSize: 24),
          ),
        ),
        // Content
        Expanded(
          child: Row(
            children: [
              Expanded(
                child: Column(
                  children: [
                    DashboardCard(title: 'Card 1', value: '100'),
                    DashboardCard(title: 'Card 2', value: '200'),
                  ],
                ),
              ),
              Expanded(
                child: Column(
                  children: [
                    DashboardCard(title: 'Card 3', value: '300'),
                    DashboardCard(title: 'Card 4', value: '400'),
                  ],
                ),
              ),
            ],
          ),
        ),
      ],
    );
  }
}

class DashboardCard extends StatelessWidget {
  final String title;
  final String value;
  
  const DashboardCard({required this.title, required this.value});
  
  @override
  Widget build(BuildContext context) {
    return Container(
      margin: EdgeInsets.all(8),
      padding: EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: Colors.grey[200],
        borderRadius: BorderRadius.circular(8),
      ),
      child: Column(
        children: [
          Text(title),
          SizedBox(height: 8),
          Text(value, style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
        ],
      ),
    );
  }
}
```

---

## Phần 7: Tư Duy Tự Học - Cách Tiếp Cận Widget Mới

Khi bạn gặp một Widget mới mà chưa biết, hãy làm theo 3 bước sau:

### 7.1 Bước 1: Tìm Hiểu Chức Năng Cơ Bản

**Câu hỏi:** Widget này làm gì? Vấn đề nào mà nó giải quyết?

*Ví dụ:* Stack Widget - Nó cho phép xếp các Widget lên nhau (overlay).

### 7.2 Bước 2: Xác Định Các Thuộc Tính Quan Trọng

**Câu hỏi:** Các thuộc tính quan trọng nhất là gì?

*Ví dụ:* Stack có `children` (danh sách Widget), `alignment` (vị trí căn chỉnh), `fit` (cách co dãn).

### 7.3 Bước 3: Xác Định Loại Widget

**Câu hỏi:** Nó là StatelessWidget hay StatefulWidget? Nó có `child` hay `children`?

*Ví dụ:* Stack là StatelessWidget (vì nó chỉ nhóm Widget), có `children`.

---

## Phần 8: Tài Liệu Tham Khảo

### 8.1 Tài Liệu Chính Thức Flutter

- [Introduction to Widgets](https://docs.flutter.dev/ui/widgets-intro)
- [State Management Fundamentals](https://docs.flutter.dev/data-and-backend/state-mgmt/intro)
- [Layout Widgets](https://docs.flutter.dev/ui/layout)
- [Widget Catalog](https://docs.flutter.dev/ui/widgets)

### 8.2 Tài Liệu Dart

- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Dart Collections](https://dart.dev/guides/libraries/library-tour#collections)

### 8.3 Mẹo Học Tập

- **Đọc Official Documentation trước** - Luôn bắt đầu từ doc chính thức
- **Luyện code thường xuyên** - Viết code là cách tốt nhất để học
- **Sử dụng Hot Reload** - Thử nghiệm nhanh các thay đổi
- **Tham khảo Flutter Widget Catalog** - Khám phá các Widget có sẵn
- **Đặt câu hỏi trong cộng đồng** - Stack Overflow, Flutter community forums

---

## Phần 9: Tóm Tắt Các Khái Niệm Chính

| Khái Niệm | Định Nghĩa | Khi Sử Dụng |
|-----------|------------|-------------|
| Widget | Khối xây dựng cơ bản trong Flutter | Mọi lúc - mọi thứ là Widget |
| StatelessWidget | Widget không thay đổi trạng thái | Nội dung tĩnh, hiệu suất cao |
| StatefulWidget | Widget có thể thay đổi trạng thái | Nội dung động, tương tác người dùng |
| build() | Phương thức vẽ UI | Luôn phải implement |
| setState() | Cập nhật state và rebuild UI | Thay đổi dữ liệu và UI đồng thời |
| Container | Khung chứa cơ bản | Trang trí, padding, margin |
| Row | Sắp xếp theo chiều ngang | Bố cục hàng ngang |
| Column | Sắp xếp theo chiều dọc | Bố cục hàng dọc |
| Expanded | Chiếm không gian còn lại | Bố cục linh hoạt |
| Hot Reload | Reload nhanh mà không khởi động lại | Tăng tốc độ phát triển |

---

## Phần 10: Bước Tiếp Theo

Sau khi bạn đã thành thạo các khái niệm ở buổi học này, hãy:

1. **Hoàn thành các bài tập thực hành** - Điều này rất quan trọng
2. **Xây dựng một giao diện Đăng nhập/Đăng ký** - Kết hợp tất cả các Widget Layout đã học
3. **Khám phá các Widget khác** - Lướt qua Flutter Widget Catalog
4. **Đọc về Navigation** - Chuẩn bị cho buổi tiếp theo

---

**Chúc bạn học tập hiệu quả!**