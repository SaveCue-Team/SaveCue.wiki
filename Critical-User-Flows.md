_**Critical User Flows**_

## Flow 1 — Lưu qua Share
```mermaid
flowchart TD
 A[Đang xem nội dung trong ứng dụng nguồn] --> B[Nhấn Share]
 B --> C{SaveCue nhận được URL/file hợp lệ?}
 C -->|Không| D[Thông báo lỗi và hướng dẫn dán URL thủ công]
 D --> E[Nhập URL nếu có]
 C -->|Có| F[Hiển thị thông tin; alias/tag tùy chọn]
 E --> F
 F --> G{Người dùng xác nhận?}
 G -->|Không| H[Hủy, không lưu]
 G -->|Có| I[Lưu cục bộ với trạng thái Chưa xem]
 I --> J[Hiển thị trong danh sách]
```

## Flow 2 — Nhắc xem lại
```mermaid
flowchart TD
 A[Đến lịch người dùng chọn] --> B{Đã bật nhắc và có quyền?}
 B -->|Không| Z[Không gửi]
 B -->|Có| C{Có nội dung chưa xem/đang xem?}
 C -->|Không| Z
 C -->|Có| D[Gửi thông báo]
 D --> E{Người dùng mở?}
 E -->|Không| F[Giữ nguyên trạng thái]
 E -->|Có| G[Hiện nội dung được nhắc]
 G --> H[Mở nguồn]
 H --> I{Mở thành công?}
 I -->|Không| K[Báo link/file không truy cập được]
 I -->|Có| J[Người dùng cập nhật trạng thái]
```

## Flow 3 — Tìm lại
```mermaid
flowchart TD
 A[Mở danh sách] --> B[Nhập từ khóa hoặc lọc]
 B --> C{Có kết quả?}
 C -->|Không| D[Trạng thái rỗng; sửa truy vấn]
 D --> B
 C -->|Có| E[Chọn mục] --> F[Mở nguồn hoặc sửa metadata]
```
