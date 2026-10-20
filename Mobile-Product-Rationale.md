_**Mobile Product Rationale**_

- **Tác vụ:** người dùng gặp nội dung ngay trong ứng dụng trên điện thoại, nên Android Sharesheet cho phép chuyển URL/ảnh/file tới SaveCue mà không sao chép thủ công.
- **Ngữ cảnh:** thao tác lưu ngắn, tìm lại khi di chuyển, nhắc theo thời điểm người dùng chọn.
- **Khả năng nền tảng:** `ACTION_SEND`/`ACTION_SEND_MULTIPLE`, lưu cục bộ, notification, mở URL bằng Intent.
- **Ràng buộc:** nguồn có thể không cung cấp tiêu đề/URL đầy đủ; URI file cần quyền truy cập; notification có thể bị chặn hoặc hoãn; liên kết riêng tư có thể hết hạn; dữ liệu local-only không đồng bộ.
- **Giải pháp thay thế:** website hữu ích cho quản lý đa thiết bị; extension tiện trên desktop nhưng không bao phủ ứng dụng mạng xã hội; ứng dụng ghi chú và Save tích hợp giảm thao tác hơn.

**Quyết định:** Android là lựa chọn hợp lý để kiểm chứng luồng Share trong bối cảnh dùng điện thoại, không phải vì môn học yêu cầu mobile. Cần kiểm thử các ứng dụng nguồn thực tế trước khi khẳng định khả năng tích hợp.
