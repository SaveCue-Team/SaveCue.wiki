# Usability Testing & Design Iteration
 
## 1. Kế hoạch test
 
- **Mục tiêu:** xem người dùng mới có tự lưu, tìm lại, đổi trạng thái và đặt nhắc nhở cho nội dung trong SaveCue mà không cần hướng dẫn hay không.
- **Prototype:** [Figma prototype SaveCue](https://www.figma.com/proto/1a8jXkhGYoBfuAB9cUsvlf/SaveCue?node-id=58-488&t=Qw4LSt3JWOQEAXW9-0&scaling=scale-down&content-scaling=fixed&page-id=10%3A161&starting-point-node-id=58%3A477&show-proto-sidebar=1)
- **Hình thức:** người test dùng prototype trên điện thoại và nói ra suy nghĩ trong lúc làm (think-aloud), khoảng 15–20 phút mỗi người. Một thành viên đọc task, một thành viên ghi chép. Chỉ gợi ý khi người test bị kẹt quá lâu.
- **Người tham gia:** 3 sinh viên ngoài nhóm có thói quen lưu nội dung để xem sau. Ký hiệu là P1, P2, P3.
- **Quyền riêng tư:** không ghi tên thật, không quay mặt; xin phép trước khi ghi âm hoặc quay màn hình.
## 2. Task
 
| Task | Tình huống đọc cho người test | Thành công khi |
| --- | --- | --- |
| T1 – Lưu | "Bạn thấy một video nấu ăn trên YouTube và muốn xem cuối tuần. Hãy lưu vào SaveCue, đặt tên dễ nhớ và gắn nhãn 'Nấu ăn'." | Lưu qua nút Chia sẻ, có tên thay thế và tag |
| T2 – Tìm lại | "Tuần trước bạn có lưu một bài viết về cách viết CV. Hãy tìm lại nó." | Mở đúng bài bằng tìm kiếm hoặc tag |
| T3 – Đánh dấu đã xem | "Bạn đọc xong bài CV rồi. Hãy đánh dấu để nó không còn trong danh sách cần xem." | Bài chuyển sang "Đã xem" |
| T4 – Đặt nhắc nhở | "Bạn muốn được nhắc xem video nấu ăn đã lưu vào tối thứ Bảy này. Hãy đặt nhắc nhở cho nó." | Đặt được nhắc nhở đúng nội dung và đúng thời gian |
| T5 – Thêm bookmark trong app | "Bạn vừa copy link một bài báo hay. Hãy thêm nó vào SaveCue ngay trong ứng dụng, không dùng nút Chia sẻ của app khác." | Thêm được liên kết từ màn hình SaveCue và lưu thành công |
 
## 3. Kết quả
 
### Tổng hợp theo task
 
| Task | Tự làm được | Có trợ giúp | Không làm được | Thời gian (P1 / P2 / P3) |
| --- | --- | --- | --- | --- |
| T1 – Lưu | 3/3 | 0/3 | 0/3 | 5s / 3s / 10s |
| T2 – Tìm lại | 3/3 | 0/3 | 0/3 | 10s / 5s / 10s |
| **T3 – Đánh dấu đã xem** | **0/3** | **1/3** | **2/3** | – / 15s / – |
| T4 – Đặt nhắc nhở | 3/3 | 0/3 | 0/3 | 8s / 10s / 3s |
| T5 – Thêm bookmark trong app | 3/3 | 0/3 | 0/3 | 15s / 14s / 12s |
 
**Phát hiện chính:** T1, T2, T4 và T5 được cả 3 người tự hoàn thành trong khoảng 3–15 giây. **T3 (đổi trạng thái) là điểm nghẽn lớn nhất:** không người nào tự làm được, 2/3 không hoàn thành và người còn lại phải có trợ giúp.
 
### Chi tiết quan sát
 
| Người test | Task | Kết quả | Thời gian | Khó khăn / ghi chú | Người test nói gì |
| --- | --- | --- | --- | --- | --- |
| P1 | T1 | Tự làm được | 5s | Nhanh, quen thuộc | |
| P1 | T2 | Tự làm được | 10s | Giống thói quen thường ngày | |
| P1 | T3 | Không làm được | – | Không thấy chỗ bấm | "Vị trí nút xem chi tiết để đổi trạng thái không rõ ràng" |
| P1 | T4 | Tự làm được | 8s | Đơn giản | |
| P1 | T5 | Tự làm được | 15s | Có thể làm được | |
| P2 | T1 | Tự làm được | 3s | Đơn giản | |
| P2 | T2 | Tự làm được | 5s | Thấy màn hình quá nhiều chữ | Muốn bỏ dòng tiêu đề "giữ lại hay, xem lại sau" và dòng footer "6 bookmark. 4 chưa xem xong…"; muốn 3 thẻ Chưa xem / Đang xem / Đã xem vừa thống kê vừa là nút lọc |
| P2 | T3 | Có trợ giúp | 15s | Làm được sau khi được gợi ý | "Muốn có nút chuyển trạng thái ngay bên ngoài thẻ, không phải bấm vào nút '…'" |
| P2 | T4 | Tự làm được | 10s | Làm được | |
| P2 | T5 | Tự làm được | 14s | Làm được | |
| P3 | T1 | Tự làm được | 10s | Làm được | "Ít phải thao tác" |
| P3 | T2 | Tự làm được | 10s | Làm được | Muốn có tìm kiếm nâng cao (ẩn mặc định) |
| P3 | T3 | Không làm được | – | Không thấy chỗ bấm | "Không hiện rõ bấm ở đâu, bấm như thế nào" |
| P3 | T4 | Tự làm được | 3s | Đơn giản | |
| P3 | T5 | Tự làm được | 12s | Dễ | |
 
### Phản hồi sau test
 
| Người test | Chỗ khó nhất | Muốn thay đổi |
| --- | --- | --- |
| P1 | Đổi trạng thái | Nút xem chi tiết rõ ràng hơn, có chỗ đổi nhanh sang "Đã xem" |
| P2 | Đổi trạng thái | Giao diện thuận tiện hơn |
| P3 | Giao diện chung | Thêm dark mode |
 
## 4. Phân tích vấn đề
 
| # | Vấn đề | Task | Số người gặp | Bằng chứng | Hướng xử lý |
| --- | --- | --- | --- | --- | --- |
| U1 | Khó thấy chỗ xem chi tiết và đổi trạng thái; chức năng nằm sau nút "…" | T3 | 3/3 (2 không làm được, 1 cần trợ giúp) | P1, P3 không làm được; P2 cần trợ giúp. P1: "Vị trí nút xem chi tiết để đổi trạng thái không rõ ràng". P3: "Không hiện rõ bấm ở đâu, bấm như thế nào" | **Đã sửa (C1)** |
| U2 | Màn hình danh sách nhiều chữ thừa; bộ đếm trạng thái không dùng để lọc được | T2 | 1/3 | P2 muốn bỏ tiêu đề và footer, dùng 3 thẻ trạng thái làm bộ lọc | Đề xuất cho vòng sau |
| U3 | Mong muốn có dark mode | Chung | 1/3 | Phản hồi của P3 | Đề xuất (sở thích, không phải lỗi usability) |
| U4 | Tìm kiếm nâng cao | Chung | 1/3 | Đề xuất của P3 | Đề xuất cho vòng sau |
 
**Rủi ro của thiết kế mới (chưa quan sát được trong test):** nút "Đã xem" nhanh ở màn hình ngoài có thể làm người dùng lỡ tay đánh dấu nhầm những nội dung quan trọng. Hướng xử lý dự kiến: thêm bước xác nhận hoặc cho phép hoàn tác đối với nội dung được đánh dấu quan trọng.
 
## 5. Cải tiến thiết kế
 
### C1 – Đổi trạng thái nhanh ngay trên thẻ (giải quyết U1)
 
| | Nội dung |
| --- | --- |
| Vấn đề | Cả 3 người không tự đổi được trạng thái ở T3 vì chức năng nằm sau nút "…" và nút xem chi tiết không dễ thấy |
| Trước | ![Trước](https://lh3.googleusercontent.com/d/1tWJm6bO-yPWxdfgjFmyVqOfJ7D3wGswc) *Đổi trạng thái phải bấm "…" → chọn trạng thái* |
| Sau | ![Sau](https://lh3.googleusercontent.com/d/12OyyQzbKEoIkSvh0rpalisPq9i-XObiu) *Nút xem chi tiết rõ hơn; thêm nút chuyển trạng thái nhanh ngay trên thẻ ở màn hình danh sách* |
| Lý do | Đưa thao tác hay dùng nhất ra ngoài, giảm số bước, theo nguyên tắc "Recognition rather than recall" và "Flexibility and efficiency of use". Đúng với đề xuất của P1 và P2 |
 
## 6. Kết luận
 
- Luồng lưu qua nút Chia sẻ (T1), tìm lại (T2), đặt nhắc nhở (T4) và thêm bookmark ngay trong app (T5) hoạt động tốt: cả 3 người tự hoàn thành mà không cần hướng dẫn.
- Quản lý trạng thái (T3) là điểm yếu lớn nhất của prototype ban đầu: không ai tự đổi được trạng thái. Cải tiến C1 đưa thao tác này ra ngay trên thẻ để giải quyết vấn đề.
- Các đề xuất còn lại (giảm chữ thừa, dùng thẻ trạng thái làm bộ lọc, dark mode, tìm kiếm nâng cao) đến từ 1 người mỗi đề xuất. Nhóm ghi nhận cho các vòng thiết kế sau.
