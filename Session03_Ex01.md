# Bài tập 1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## Câu 1: 
Web Service là một công cụ mạnh mẽ giúp các hệ thống độc lập "giao tiếp" và "tích hợp" với nhau một cách chuẩn hóa, làm giảm sự phức tạp và tăng cường khả năng tái sử dụng.

**Ví dụ thực tế:**
- **Dịch vụ thời tiết:** Ứng dụng trên điện thoại gửi yêu cầu đến Web Service của trung tâm khí tượng và nhận về dữ liệu thời tiết dạng JSON/XML để hiển thị.
- **Thanh toán trực tuyến:** Website thương mại điện tử gọi Web Service của cổng thanh toán (ví dụ: PayPal, VNPay) để xử lý giao dịch.

## Câu 2: 

| Tiêu chí | SOAP | REST |
|----------|------|------|
| Giao thức truyền tải | HTTP, SMTP, TCP, UDP, JMS,… | Chủ yếu là HTTP/HTTPS |
| Định dạng dữ liệu chính | XML (bắt buộc) | JSON, XML, HTML, Plain Text, … (phổ biến nhất là JSON) |
| Trạng thái (stateful/stateless) | Có thể hỗ trợ cả stateful và stateless (thông qua WS-ReliableMessaging, WS-Session,…) | Stateless (mỗi yêu cầu độc lập, không lưu ngữ cảnh giữa các request) |
| Tính dễ dàng triển khai | Phức tạp hơn (cần WSDL, SOAP envelope, các chuẩn WS-* bổ sung) | Đơn giản, dễ triển khai (chỉ cần các phương thức HTTP: GET, POST, PUT, DELETE) |

## Câu 3: 
XML:
```
<?xml version="1.0" encoding="UTF-8"?>
<sinhvien>
  <maso>SV001</maso>
  <hoten>Nguyễn Văn A</hoten>
  <diem>
    <diem_so>8.5</diem_so>
    <diem_so>7.0</diem_so>
    <diem_so>9.0</diem_so>
  </diem>
</sinhvien>
```
## Câu 4:
1. Nhẹ hơn, dung lượng nhỏ hơn: JSON ít ký tự thừa (không có thẻ đóng/mở, ít cú pháp hơn XML). Điều này giúp giảm băng thông mạng và thời gian truyền tải, đặc biệt hữu ích với ứng dụng di động hoặc IoT.
2. Xử lý nhanh hơn trên JavaScript / lập trình Web: JSON là một tập con của JavaScript, có thể được parse trực tiếp bằng JSON.parse() mà không cần thư viện DOM phức tạp như XML (XML DOM). Trên nhiều ngôn ngữ khác (Python, Java, C#), xử lý JSON cũng đơn giản và hiệu suất cao hơn.
