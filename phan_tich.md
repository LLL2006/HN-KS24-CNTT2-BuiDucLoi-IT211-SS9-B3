# Tại sao Parameterized Logging tối ưu hơn dùng dấu +

- Khi dùng dấu + để nối chuỗi, Java sẽ thực hiện cộng chuỗi ngay cả khi level log hiện tại không được bật, gây lãng phí CPU và bộ nhớ.

- Parameterized Logging với {} sẽ trì hoãn việc ghép chuỗi cho đến khi log level thực sự cần ghi ra.

- Cú pháp {} giúp code ngắn gọn, dễ đọc và tránh lỗi copy-paste khi xử lý log trong nhiều class lớn.