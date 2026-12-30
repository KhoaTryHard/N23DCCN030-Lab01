# Bài thực hành 01 – Client-Server Form Validation

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

So sánh thời gian phản hồi khi kiểm tra dữ liệu đăng ký tại server (A) và tại trình duyệt trước khi gửi (B). Đo ảnh hưởng của độ trễ khứ hồi (RTT) với email sai định dạng, email hợp lệ và email đã đăng ký.

## 3. Cách thực hiện

Proxy nằm giữa client và server để mô phỏng RTT. Với A, mỗi lần gửi form đều đi qua proxy. Với B, JavaScript có thể báo lỗi định dạng ngay tại máy. Server vẫn kiểm tra lại mọi yêu cầu nhận được và quyết định email có trùng hay không.

[Sơ đồ và giao diện HTTP](ARCHITECTURE.md) · [Số liệu mẫu](reports/demo-5/benchmark.csv)

## 4. Hướng dẫn cài đặt và chạy chương trình

Cài Python 3.12, uv và Node.js 20 trở lên. Mở PowerShell tại thư mục gốc của bài.

```powershell
uv sync --frozen --python 3.12
uv run --frozen python -m latency_lab.web
```

Mở <http://127.0.0.1:3000/>, chọn email sai rồi lần lượt thử A và B. Dừng bằng Ctrl+C trước khi đo bằng CLI. Dùng thư mục kết quả mới cho mỗi lần đo.

```powershell
uv run --frozen python -m latency_lab.demo --iterations 5 --output-dir reports/check
```

## 5. Kết quả thực hiện

Ở RTT 1.000 ms, cùng một email sai làm A gửi một POST và nhận 422, còn B báo lỗi tại chỗ với 0 POST. Trong 120 lượt đo, có 100 yêu cầu đăng ký. Cả hai chế độ đều nhận 201 khi tạo mới và 409 khi email trùng.

![A – server trả 422](screenshots/server.png)

![B – trình duyệt phát hiện lỗi](screenshots/client.png)

![Số đo trên bốn mức RTT](screenshots/benchmark.png)

## 6. Kiểm thử

```powershell
uv run --frozen pytest -q
```

78/78 kiểm thử đạt. Ca bỏ qua JavaScript gửi trực tiếp dữ liệu sai đến API và kiểm tra server từ chối đăng ký.
