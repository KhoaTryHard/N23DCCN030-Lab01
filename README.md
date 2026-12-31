# Bài thực hành 01 – Client-Server Form Validation

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 01 – The Illusion of One: An Overview of Distributed Systems**

Nguồn đề: slide 21 của bài giảng và dòng Lecture 01 trong bảng Group 1 - Attendance Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Client-Server Form-Validation Split Layout |
| Language / Stack | Architecture / Web (JS + HTTP) |
| Architecture & Core Technical Task | Design a client-server split architecture offloading input validation to the client to hide WAN latency. |
| Key Deliverables | Architecture diagram, latency-hiding rationale, client/server interface split. |
| Grading Rubric | • Architecture & Latency-Hiding Rationale (40%): Clear justification of client-side validation to minimize synchronous RTTs.<br>• Client-Server Split & Interface Design (35%): Well-defined boundary between client validation and server authoritative checks.<br>• Edge-Case & Security Considerations (25%): Addresses server-side re-validation to prevent client tampering. |

Nội dung trên slide:

> **Practical Lab: Architecting Latency Hiding**
>
> **The Mission:** Design and implement a client-server split layout to intentionally hide WAN latency, sustaining The Illusion of One.
>
> **Task 1:** Build a server-side registration form. Observe the round-trip latency penalty upon submitting faulty data.
>
> **Task 2:** Ship code to the client (JavaScript) to validate data formatting locally before transmission.
>
> **Task 3:** Measure and map the performance delta. Document which of Peter Deutsch's 8 False Assumptions your local validation mitigates.

### Yêu cầu bằng tiếng Việt

Thiết kế và cài đặt bố cục client-server để che độ trễ của mạng diện rộng.

1. Xây dựng form đăng ký kiểm tra dữ liệu tại server. Quan sát thời gian khứ hồi phải chờ khi gửi dữ liệu sai.
2. Chuyển mã JavaScript xuống client để kiểm tra định dạng tại chỗ trước khi gửi.
3. Đo và so sánh chênh lệch hiệu năng. Nêu việc kiểm tra tại client giảm tác động của giả định sai nào trong 8 giả định của Peter Deutsch.

Sản phẩm cần nộp gồm sơ đồ kiến trúc, lý do che độ trễ và ranh giới giao tiếp client/server. Server vẫn phải kiểm tra lại dữ liệu để chống sửa đổi từ client.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Task 1: form kiểm tra tại server | [server.py](latency_lab/server.py), [ảnh chế độ A](screenshots/server.png) |
| Task 2: gửi JavaScript xuống client | [validation.mjs](shared/validation.mjs), [app.js](web/app.js), [ảnh chế độ B](screenshots/client.png) |
| Task 3: đo chênh lệch, 8 giả định sai | [analysis.md](reports/demo-5/analysis.md), [benchmark.csv](reports/demo-5/benchmark.csv) |
| Sơ đồ kiến trúc, giao diện client/server | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Server kiểm tra lại dữ liệu | [test_server.py](test/test_server.py) |

## 3. Cách thực hiện

Proxy nằm giữa client và server để mô phỏng thời gian khứ hồi (RTT). Với chế độ A, mỗi lần gửi form đều đi qua proxy. Với chế độ B, JavaScript tải từ server báo lỗi định dạng ngay tại máy. Server vẫn kiểm tra lại mọi yêu cầu nhận được và quyết định email có trùng hay không.

```text
Trình duyệt / Node.js  ──POST JSON──►  Proxy :3000  ──►  API :3001
  A: gửi mọi lần nhập                  chờ RTT/2         kiểm tra lại,
  B: chỉ gửi khi đúng định dạng        mỗi chiều         trả 201 / 409 / 422
```

[Kiến trúc và giao diện HTTP](ARCHITECTURE.md) · [Báo cáo PDF](report/BaoCao_Lab01_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Cài Python 3.12, [uv](https://docs.astral.sh/uv/) và Node.js 20 trở lên. Mở PowerShell tại thư mục gốc của bài.

```powershell
uv sync --frozen --python 3.12
uv run --frozen python -m latency_lab.web
```

Mở <http://127.0.0.1:3000/>, chọn mẫu **Email sai** rồi lần lượt thử A và B. Dừng bằng Ctrl+C trước khi đo bằng CLI.

```powershell
uv run --frozen python -m latency_lab.demo --iterations 5 --output-dir reports/check
```

## 5. Kết quả thực hiện

Thử trên form ở RTT 1.000 ms với cùng một email sai: A gửi một POST, nhận 422 sau 1.005,2 ms. B báo lỗi tại chỗ sau 1,1 ms và không gửi POST nào.

![Chế độ A: server trả 422](screenshots/server.png)

![Chế độ B: trình duyệt phát hiện lỗi](screenshots/client.png)

Benchmark chạy 120 lượt và gửi 100 yêu cầu đăng ký. Bảng dưới là trung vị của 5 lượt với email sai định dạng.

| RTT (ms) | A – server (ms) | B – client (ms) |
|---:|---:|---:|
| 0 | 5,025 | 0,026 |
| 200 | 204,672 | 0,007 |
| 500 | 501,225 | 0,006 |
| 1.000 | 998,601 | 0,004 |

Với email hợp lệ (201) và email trùng (409), A và B mất thời gian gần như nhau vì cả hai đều phải hỏi server.

![Số đo trên bốn mức RTT](screenshots/benchmark.png)

Kiểm tra tại client giảm tác động của ba giả định sai: *Latency is zero*, *Bandwidth is infinite* và *Transport cost is zero*. Năm giả định còn lại chưa được giải quyết, xem [bảng phân tích](reports/demo-5/analysis.md).

## 6. Kiểm thử

```powershell
uv run --frozen pytest -q
```

78/78 kiểm thử đạt. Có ca bỏ qua JavaScript, gửi thẳng dữ liệu sai kèm cờ `valid=true` tới API và xác nhận server vẫn từ chối.
