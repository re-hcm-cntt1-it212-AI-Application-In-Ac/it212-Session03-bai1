# BÀI 1: Phân tích & Lựa chọn Prompt

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tốt nhất vì áp dụng đầy đủ nhất cấu trúc 5 thành phần cốt lõi của một prompt hiệu quả: **Role - Goal - Context - Constraint - Format**.

---

## 2. Phân tích vì sao phương án B tối ưu nhất

### Role - Vai trò

Phương án B có nêu rõ vai trò:

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

Vai trò này giúp AI hiểu rằng câu trả lời cần có góc nhìn của một lập trình viên Java chuyên nghiệp, từ đó sinh mã nguồn theo hướng rõ ràng, chuẩn OOP và phù hợp với thực tế phát triển phần mềm.

### Goal - Mục tiêu

Phương án B xác định rõ nhiệm vụ:

> "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

Mục tiêu cụ thể giúp AI biết chính xác cần tạo ra thành phần nào trong hệ thống, không chỉ viết một đoạn code rời rạc mà là một class dịch vụ có chức năng đăng ký người dùng.

### Context - Ngữ cảnh

Phương án B cung cấp đầy đủ bối cảnh kỹ thuật:

> "Dự án sử dụng Spring Boot 3.x và Java 17."

Thông tin này rất quan trọng vì Java 17 và Spring Boot 3.x có cách tổ chức code, dependency, annotation và chuẩn lập trình hiện đại hơn. Nhờ có ngữ cảnh, AI có thể sinh mã phù hợp với môi trường dự án.

### Constraint - Ràng buộc

Phương án B nêu rõ các ràng buộc nghiệp vụ:

> "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."

Đây là phần rất quan trọng vì nó đảm bảo AI không bỏ sót logic nghiệp vụ bắt buộc. Nếu thiếu ràng buộc này, AI có thể tự suy đoán cách kiểm tra email hoặc quên mã hóa mật khẩu trước khi lưu.

### Format - Định dạng đầu ra

Phương án B yêu cầu rõ định dạng kết quả:

> "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

Điều này giúp phản hồi của AI dễ đọc, dễ nộp bài và đúng yêu cầu đề bài. AI không chỉ sinh code mà còn giải thích bằng chú thích tiếng Việt ở từng bước logic.

---

## 3. Vì sao phương án A chưa tốt?

Phương án A:

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Phương án A có nêu được mục tiêu tổng quát là viết code xử lý đăng ký tài khoản và có nhắc đến mã hóa mật khẩu, kiểm tra email. Tuy nhiên, prompt này chưa đạt chuẩn vì thiếu nhiều thành phần quan trọng.

### Thiếu Role

Phương án A không yêu cầu AI đóng vai trò cụ thể, ví dụ như Java Developer chuyên nghiệp hoặc Spring Boot Developer. Vì vậy, AI có thể trả lời theo hướng đơn giản, chưa chắc đảm bảo chuẩn cấu trúc OOP hoặc chuẩn service layer.

### Goal chưa cụ thể

Prompt chỉ nói "viết code Java Spring Boot xử lý đăng ký tài khoản", nhưng không nói rõ cần viết **class UserService** hay hàm **registerUser**. Điều này có thể khiến AI sinh code không đúng phạm vi mong muốn.

### Context chưa đầy đủ

Phương án A không nêu dự án dùng **Java 17** và **Spring Boot 3.x**. Khi thiếu bối cảnh kỹ thuật, AI có thể sinh code theo phong cách cũ hoặc không phù hợp với phiên bản hiện tại.

### Constraint chưa chính xác

Phương án A chỉ nói kiểm tra email đã tồn tại, nhưng không chỉ rõ phải dùng:

> `userRepository.existsByEmail(email)`

Ngoài ra, prompt cũng không yêu cầu nếu email trùng thì phải ném:

> `DuplicateEmailException`

Vì vậy, AI có thể tự tạo cách xử lý khác như trả về `false`, trả về chuỗi thông báo lỗi hoặc ném exception không đúng tên.

### Format chưa rõ ràng

Phương án A không yêu cầu đầu ra là khối mã Java có chú thích tiếng Việt ở từng bước. Do đó, phản hồi có thể thiếu chú thích, khó theo dõi và không đúng định dạng mong muốn.

---

## 4. Vì sao phương án C chưa tốt?

Phương án C:

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Phương án C tốt hơn A ở chỗ có nhắc đến dự án Spring Boot, có yêu cầu tạo hàm đăng ký và có nêu exception `DuplicateEmailException`. Tuy nhiên, prompt này vẫn chưa đầy đủ.

### Thiếu Role

Phương án C không nêu vai trò cho AI. Điều này làm giảm khả năng AI trả lời theo chuẩn chuyên nghiệp của một lập trình viên Java/Spring Boot.

### Goal còn chung chung

Prompt chỉ yêu cầu "tạo hàm đăng ký tài khoản", nhưng không nói rõ cần viết trong class nào, ví dụ **UserService**, cũng không nêu tên hàm là **registerUser**. AI có thể chỉ sinh một phương thức đơn lẻ thay vì một service class hoàn chỉnh.

### Context chưa đầy đủ

Phương án C chỉ nói "dự án Spring Boot", nhưng không nêu rõ **Spring Boot 3.x** và **Java 17**. Vì vậy, AI có thể sinh code không tối ưu hoặc không đúng với nền tảng kỹ thuật của đề bài.

### Constraint còn thiếu

Phương án C có yêu cầu check trùng email và ném `DuplicateEmailException`, nhưng chưa chỉ rõ phải kiểm tra bằng:

> `userRepository.existsByEmail(email)`

Ngoài ra, phương án C cũng thiếu yêu cầu quan trọng:

> Mật khẩu phải được mã hóa bằng `PasswordEncoder` trước khi lưu vào cơ sở dữ liệu.

Đây là thiếu sót nghiêm trọng vì nếu AI không mã hóa mật khẩu, hệ thống sẽ vi phạm nguyên tắc bảo mật.

### Format chưa đạt yêu cầu

Phương án C chỉ nói "định dạng là code Java", nhưng không yêu cầu mã nguồn sạch, chuẩn OOP và có chú thích tiếng Việt ở từng bước logic. Do đó, phản hồi có thể ngắn, thiếu giải thích và chưa đúng yêu cầu đề bài.

---

## 5. Kết luận

Trong ba phương án, **phương án B là lựa chọn tối ưu nhất** vì có đầy đủ 5 thành phần cốt lõi của prompt hiệu quả:

- **Role:** Java Developer chuyên nghiệp.
- **Goal:** Viết class `UserService` xử lý đăng ký tài khoản `registerUser`.
- **Context:** Dự án sử dụng Java 17 và Spring Boot 3.x.
- **Constraint:** Kiểm tra email bằng `userRepository.existsByEmail(email)`, mã hóa mật khẩu bằng `PasswordEncoder`, ném `DuplicateEmailException` khi email trùng.
- **Format:** Trả về mã nguồn Java có chú thích tiếng Việt rõ ràng.

Nhờ đó, phương án B giúp AI hiểu đúng yêu cầu ngay từ đầu, giảm nguy cơ sinh mã sai, thiếu logic hoặc không đúng định dạng.