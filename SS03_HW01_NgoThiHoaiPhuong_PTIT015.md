**Lựa chọn:****Phương án B**

**Lý do:**
Antigravity có khả năng index toàn bộ dự án và phân tích luồng xử lý xuyên suốt giữa Controller, Service, Repository và Security Filter. Nhờ đó AI hiểu được toàn bộ Checkout Flow và có thể tự động tổng hợp thành tài liệu SRS đầy đủ (Pre-conditions, Main Flow, Exceptions). Đây là cách khai thác đúng sức mạnh của công cụ học trong Session 10: phân tích codebase ở quy mô dự án thay vì từng file riêng lẻ.

**Rủi ro của Phương án A:**

* Chỉ phân tích từng file hoặc từng đoạn code riêng lẻ.
* Dễ bị thất thoát ngữ cảnh (context loss) giữa các tầng của hệ thống.
* Người dùng phải tự ghép các thông tin lại thành luồng nghiệp vụ hoàn chỉnh.
* Dễ bỏ sót logic quan trọng.

**Rủi ro của Phương án C:**

* AI chỉ nhìn thấy các file được copy vào.
* Nếu thiếu file liên quan thì tài liệu sẽ không đầy đủ hoặc sai lệch.
* Context window có giới hạn, không phù hợp với dự án lớn.
* AI không thể tự truy vết toàn bộ dependency và luồng xử lý của hệ thống.
