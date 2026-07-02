# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp án lựa chọn

**Chọn phương án B.**

---

## Lý do lựa chọn phương án B

Phương án B là phương án tối ưu nhất vì đáp ứng đầy đủ cấu trúc 5 thành phần của một Prompt chất lượng, giúp AI hiểu đúng yêu cầu và sinh mã nguồn chính xác.

### 1. Vai trò (Role)

* Chỉ định AI đóng vai **Senior Java Developer**.
* AI sẽ ưu tiên các nguyên tắc lập trình tốt, Clean Code và xử lý ngoại lệ đúng chuẩn.

### 2. Mục tiêu (Goal)

* Yêu cầu rõ ràng: viết class **PaymentValidator**.
* Chức năng cụ thể: kiểm tra tính hợp lệ số thẻ tín dụng bằng **thuật toán Luhn**.

### 3. Ngữ cảnh (Context)

* Đưa ra bối cảnh thực tế:

  * Hệ thống **E-commerce**.
  * Validate thẻ trước khi gọi API thanh toán.
* Giúp AI sinh code phù hợp với nghiệp vụ dự án.

### 4. Ràng buộc (Constraints)

Prompt quy định đầy đủ các yêu cầu kỹ thuật:

* Sử dụng **Java 17**.
* Bắt buộc triển khai **thuật toán Luhn**.
* Nếu chuỗi rỗng hoặc chứa ký tự chữ thì ném **IllegalArgumentException**.
* Hạn chế AI tự suy diễn hoặc bỏ sót xử lý dữ liệu biên.

### 5. Định dạng đầu ra (Output Format)

* Chỉ trả về **mã nguồn Java**.
* Đặt trong **một code block**.
* Không kèm giải thích.

Nhờ đó kết quả dễ sao chép trực tiếp vào dự án và giảm nội dung dư thừa.

---

# Phân tích phương án A

**Prompt:**

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

### Nhược điểm

* Không chỉ định vai trò của AI.
* Không có ngữ cảnh dự án.
* Không quy định phiên bản Java.
* Không yêu cầu xử lý dữ liệu lỗi.
* Không yêu cầu ném ngoại lệ.
* "Code ngắn gọn" khiến AI có xu hướng lược bỏ kiểm tra dữ liệu.

### Rủi ro

* Không kiểm tra chuỗi rỗng.
* Không kiểm tra ký tự không hợp lệ.
* Có thể dùng cách cài đặt không đúng chuẩn dự án.
* Dễ phát sinh lỗi khi tích hợp.

---

# Phân tích phương án C

**Prompt:**

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

### Nhược điểm

* Prompt chứa quá nhiều yêu cầu không liên quan.
* Trộn nhiều nhiệm vụ:

  * Validate thẻ.
  * Thiết kế Database.
  * JDBC.
  * Hướng dẫn cài đặt.

### Rủi ro

* AI dễ bị lệch trọng tâm.
* Sinh nhiều nội dung không cần thiết.
* Tăng khả năng **hallucination** khi tự thiết kế cơ sở dữ liệu hoặc quy trình lưu trữ.
* Mất nhiều token và khó tái sử dụng kết quả.

---

# Kết luận

* **Đáp án đúng: Phương án B.**
* Phương án B đầy đủ **5 thành phần của Prompt** gồm:

  * Vai trò (Role)
  * Mục tiêu (Goal)
  * Ngữ cảnh (Context)
  * Ràng buộc (Constraints)
  * Định dạng đầu ra (Output Format)

Nhờ đó AI sinh mã nguồn chính xác, đúng nghiệp vụ, đúng công nghệ và hạn chế tối đa sai lệch ngữ cảnh hoặc hiện tượng hallucination.
