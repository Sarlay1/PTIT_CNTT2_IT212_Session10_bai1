# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án được lựa chọn

**Phương án B**: Khởi tạo workspace trong Antigravity (version 1.23+), index toàn bộ thư mục Guai-api và yêu cầu AI phân tích toàn bộ luồng xử lý để sinh tài liệu SRS.

---

# Lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì tận dụng được khả năng phân tích toàn bộ mã nguồn của Antigravity, phù hợp với các dự án Java có quy mô lớn và nhiều lớp xử lý.

### Ưu điểm

* AI có thể index toàn bộ project nên hiểu được mối quan hệ giữa Controller, Service, Repository và Security Filter.
* Theo dõi được luồng xử lý xuyên suốt từ API Endpoint đến tầng truy cập dữ liệu thay vì chỉ xem từng file riêng lẻ.
* Có khả năng phân tích các lời gọi hàm (method call), Dependency Injection và quan hệ giữa các thành phần trong hệ thống.
* Giảm thời gian đọc mã nguồn thủ công khi nghiệp vụ nằm rải rác ở nhiều package.
* Có thể sinh tài liệu SRS với cấu trúc rõ ràng như:

    * Pre-conditions
    * Main Flow
    * Alternative Flow
    * Exception Flow
* Hạn chế việc bỏ sót các bước xử lý hoặc điều kiện bảo mật trong quá trình phân tích.

### Liên hệ với nội dung Session 10

Session 10 tập trung vào việc sử dụng AI có khả năng làm việc trên **toàn bộ Codebase** thay vì chỉ xử lý từng đoạn mã riêng lẻ.

Antigravity phát huy đúng thế mạnh này thông qua:

* Index toàn bộ source code.
* Hiểu ngữ cảnh xuyên nhiều file.
* Theo dõi luồng gọi hàm.
* Phân tích kiến trúc hệ thống.
* Sinh tài liệu từ mã nguồn với độ chính xác cao hơn.

---

# Phân tích phương án A

**Phương án A:** Mở từng file trong VSCode và sử dụng GitHub Copilot Chat để giải thích từng đoạn mã.

## Ưu điểm

* Dễ sử dụng.
* Phù hợp khi cần giải thích nhanh một class hoặc một phương thức nhỏ.
* Tích hợp trực tiếp trong môi trường phát triển.

## Hạn chế

* Chỉ hiểu ngữ cảnh của file hoặc đoạn mã đang mở.
* Người dùng phải tự xác định file nào liên quan đến nghiệp vụ.
* Khó theo dõi luồng xử lý xuyên qua nhiều tầng của ứng dụng.
* Phải tự tổng hợp thông tin từ nhiều câu trả lời khác nhau.

### Rủi ro về Context Loss

Đây là nhược điểm lớn nhất.

Khi AI chỉ nhìn thấy từng file riêng lẻ:

* Không biết Controller gọi Service nào.
* Không biết Service sử dụng Repository nào.
* Không biết JWT Filter tham gia vào quá trình xác thực ở đâu.
* Không nhìn thấy toàn bộ Checkout Flow.

Do đó tài liệu SRS có thể thiếu các bước xử lý quan trọng hoặc mô tả sai nghiệp vụ.

---

# Phân tích phương án C

**Phương án C:** Sao chép nội dung của nhiều file và dán vào ChatGPT hoặc Gemini để yêu cầu sinh tài liệu.

## Ưu điểm

* Không cần cài đặt công cụ.
* Có thể tận dụng khả năng tổng hợp và diễn đạt của mô hình ngôn ngữ lớn.

## Hạn chế

* Người dùng phải tự xác định và sao chép đúng các file liên quan.
* Dễ bỏ sót mã nguồn quan trọng.
* Không có khả năng tự khám phá các quan hệ trong toàn bộ project.
* Nếu số lượng mã nguồn lớn sẽ vượt giới hạn ngữ cảnh của mô hình.

### Rủi ro về Context Loss

Đây là phương án có nguy cơ thất thoát ngữ cảnh cao nhất.

Nếu thiếu một trong các file như:

* Controller
* Service
* Repository
* JWT Security Filter
* Utility

AI sẽ không thể tái hiện đầy đủ luồng nghiệp vụ.

Ngoài ra, khi số lượng mã nguồn lớn, mô hình có thể phải cắt bớt ngữ cảnh, dẫn đến việc phân tích không đầy đủ hoặc sai lệch.

---
