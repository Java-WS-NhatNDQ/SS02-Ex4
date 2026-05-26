Phần 1 - Phân tích logic: Thực hiện phân tích kỹ lưỡng về ưu và nhược điểm của SOAP và REST trong ngữ cảnh cụ thể của công ty tài chính đã nêu. Dựa trên phân tích này, hãy đưa ra đề xuất rõ ràng về việc sử dụng SOAP hay REST cho từng mảng hệ thống (legacy core banking và microservices mới). Giải thích chi tiết các lý do đằng sau mỗi lựa chọn của bạn, tập trung vào các khía cạnh quan trọng như:

Hiệu suất: Giao thức nào tối ưu hơn cho yêu cầu về tốc độ và tài nguyên của từng hệ thống?
Bảo mật: Khả năng hỗ trợ và triển khai các tiêu chuẩn bảo mật của từng giao thức như thế nào?
Độ phức tạp: Mức độ phức tạp trong việc phát triển, triển khai và bảo trì của từng giao thức?
Khả năng phát triển: Tốc độ và sự linh hoạt trong việc phát triển các tính năng mới?
Khả năng tích hợp: Mức độ dễ dàng khi tích hợp với các hệ thống khác nhau?


---
* Sử dụng SOAP cho hệ thống legacy core banking: SOAP là lựa chọn tốt cho hệ thống legacy core 
banking vì nó cung cấp một giao thức mạnh mẽ và có khả năng hỗ trợ các tiêu chuẩn bảo mật như 
WS-Security. Hơn nữa, SOAP có thể dễ dàng tích hợp với các hệ thống cũ và hỗ trợ các tính năng 
phức tạp mà hệ thống core banking có thể yêu cầu. Tuy nhiên, cần lưu ý rằng SOAP có thể chậm
hơn và nặng hơn so với REST, do đó cần đảm bảo rằng hiệu suất của hệ thống không bị ảnh hưởng
quá nhiều.
*  Sử dụng REST cho microservices mới: REST là lựa chọn tốt cho các microservices mới vì nó 
nhẹ, nhanh và dễ phát triển. REST hỗ trợ nhiều định dạng dữ liệu khác nhau như JSON, giúp 
giảm thiểu độ phức tạp và tăng tốc độ truyền dữ liệu. Hơn nữa, REST dễ dàng tích hợp với các
hệ thống hiện đại và có thể phát triển nhanh chóng các tính năng mới. Tuy nhiên, cần đảm bảo
rằng các biện pháp bảo mật thích hợp được triển khai khi sử dụng REST, đặc biệt là khi xử 
lý dữ liệu nhạy cảm.

---
Phần 2 - Thực thi: Viết một báo cáo phân tích toàn diện (có thể trình bày dưới dạng gạch đầu dòng để tăng tính rõ ràng) về các lựa chọn kiến trúc bạn đã đề xuất. Báo cáo này cần phải:

Giải thích lý do cụ thể cho từng quyết định.
Đưa ra khuyến nghị rõ ràng và thuyết phục cho công ty.
Bao gồm một phần tổng hợp các khái niệm cốt lõi (Glossary) của SOAP và REST đã được trình bày trong tài liệu Lesson 02 để đảm bảo sự hiểu biết đồng nhất.

# Báo cáo Phân tích Kiến trúc: SOAP vs REST cho Hệ thống Tài chính
## Phân tích Ưu và Nhược điểm
### SOAP cho Hệ thống Legacy Core Banking
- **Ưu điểm**:
  - Hỗ trợ các tiêu chuẩn bảo mật như WS-Security, phù hợp với yêu cầu bảo mật cao của hệ thống tài chính.
  - Dễ dàng tích hợp với các hệ thống cũ, giúp bảo vệ đầu tư vào công nghệ hiện tại.
  - Hỗ trợ các tính năng phức tạp mà hệ thống core banking có thể yêu cầu, như giao dịch phức tạp và quản lý trạng thái.
- **Nhược điểm**:
  - Có thể chậm hơn và nặng hơn so với REST, ảnh hưởng đến hiệu suất của hệ thống nếu không được tối ưu hóa đúng cách.
  - Đòi hỏi nhiều tài nguyên hơn, có thể gây ra chi phí cao hơn cho việc triển khai và bảo trì.
- **Khuyến nghị**: Sử dụng SOAP cho hệ thống legacy core banking để đảm bảo tính bảo mật và khả năng tích hợp, đồng thời cần tối ưu hóa hiệu suất để giảm thiểu tác động tiêu cực.

### REST cho Microservices Mới
- **Ưu điểm**:
  - Nhẹ, nhanh và dễ phát triển, phù hợp với yêu cầu về tốc độ và sự linh hoạt của các microservices mới.
  - Hỗ trợ nhiều định dạng dữ liệu khác nhau như JSON, giúp giảm thiểu độ phức tạp và tăng tốc độ truyền dữ liệu.
  - Dễ dàng tích hợp với các hệ thống hiện đại và có thể phát triển nhanh chóng các tính năng mới.
- **Nhược điểm**:
  - Cần đảm bảo rằng các biện pháp bảo mật thích hợp được triển khai, đặc biệt là khi xử lý dữ liệu nhạy cảm, vì REST không có các tiêu chuẩn bảo mật tích hợp như SOAP.
- **Khuyến nghị**: Sử dụng REST cho các microservices mới để tận dụng lợi ích về hiệu suất và khả năng phát triển nhanh, đồng thời cần triển khai các biện pháp bảo mật thích hợp để bảo vệ dữ liệu nhạy cảm.
