# BÀI 1: Phân tích & Lựa chọn

## Đáp án lựa chọn

**Phương án C**

## Phân tích chi tiết tại sao phương án đã chọn là tối ưu nhất

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc, tận dụng được khả năng quản lý ngữ cảnh của mỗi công cụ và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching), từ đó nâng cao năng suất lập trình.

Đối với việc viết tài liệu hướng dẫn API, Web Chat có khả năng xử lý ngôn ngữ tự nhiên và trình bày nội dung tốt, phù hợp để tạo tài liệu Markdown rõ ràng và dễ hiểu.

Đối với việc tái cấu trúc lớp Book, thay đổi này ảnh hưởng đến nhiều tệp như Book.java, BookService.java, BookController.java và BookRepository.java. Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có thể phân tích toàn bộ dự án, hiểu được mối quan hệ giữa các tệp và thực hiện các thay đổi đồng bộ. Điều này giúp tận dụng ngữ cảnh ở phạm vi toàn repository và giảm nguy cơ bỏ sót các phụ thuộc quan trọng.

Đối với việc sửa lỗi cú pháp nhỏ như thiếu dấu chấm phẩy hoặc khai báo sai kiểu dữ liệu tại một dòng cụ thể, Inline Code Assistant hoạt động trực tiếp trong IDE, đưa ra gợi ý tức thời mà không cần chuyển sang công cụ khác. Điều này giúp tiết kiệm thời gian và duy trì luồng làm việc liên tục.

Nhờ phân chia công cụ phù hợp với từng nhiệm vụ, phương án C giúp giảm số lần chuyển đổi ngữ cảnh, hạn chế thao tác sao chép thủ công và nâng cao hiệu quả làm việc của lập trình viên.

## Nhược điểm của phương án A

Phương án A sử dụng Web Chat cho cả ba tác vụ nên lập trình viên phải liên tục sao chép mã nguồn từ IDE sang trình duyệt và sao chép kết quả trở lại dự án. Việc chuyển đổi ngữ cảnh diễn ra thường xuyên làm mất thời gian và giảm sự tập trung.

Ngoài ra, Web Chat chỉ nhìn thấy những đoạn mã được cung cấp trong từng lần trao đổi, không nắm được toàn bộ cấu trúc dự án. Khi thực hiện refactor trên nhiều tệp, AI có thể bỏ sót các phụ thuộc liên quan, dẫn đến việc cập nhật không đồng bộ và dễ phát sinh lỗi.

## Nhược điểm của phương án B

Phương án B sử dụng Inline Code Assistant cho tất cả các tác vụ. Công cụ này rất hiệu quả trong việc gợi ý mã và sửa lỗi cục bộ, nhưng khả năng hiểu ngữ cảnh ở phạm vi toàn bộ dự án còn hạn chế.

Đối với tác vụ refactor lớp Book trên nhiều tệp liên quan, Inline Assistant có thể không nhận biết đầy đủ các phụ thuộc giữa các thành phần, làm tăng nguy cơ bỏ sót thay đổi cần thiết.

Bên cạnh đó, Inline Assistant cũng không phải là công cụ tối ưu cho việc soạn thảo tài liệu API, vì khả năng tổ chức nội dung và diễn đạt bằng ngôn ngữ tự nhiên không mạnh bằng Web Chat. Do đó, việc sử dụng một công cụ duy nhất cho mọi nhiệm vụ sẽ không khai thác được thế mạnh riêng của từng loại trợ lý AI.
