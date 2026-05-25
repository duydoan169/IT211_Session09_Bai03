- Khi dùng dấu + thì Java sẽ tính toán và ghép chuỗi trước,
dù sau đó log có được in ra hay không. 
Ví dụ nếu cấp độ log đang là ERROR thì các dòng INFO sẽ không in,
nhưng CPU vẫn tốn công ghép chuỗi vô ích.

- Khi dùng {} thì SLF4J chỉ ghép chuỗi khi thực sự cần in log ra,
nếu cấp độ log bị tắt thì không tốn tài nguyên gì cả.

- Trong hệ thống có hàng trăm class gọi log liên tục,
việc tiết kiệm này cộng dồn lại sẽ giúp hệ thống chạy nhanh hơn đáng kể.