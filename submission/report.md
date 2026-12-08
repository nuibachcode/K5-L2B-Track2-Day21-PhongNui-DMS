# Báo cáo Day 21 · Nhóm g03

## Dữ liệu và kết quả trước/sau

Bộ nhãn bao phủ 3 clip tổng hợp, mỗi clip 480 frame ở 30 fps, và 12 ảnh landmark, trong đó có 3 ảnh LaPa. Hai lượt đều bao phủ 1.440 frame và 600 điểm landmark. Hồ sơ dùng ZIP chỉ chứa nhãn. Ảnh và video dùng để kiểm trên máy của nhóm.

| Kiểm tra tự động | Before | After |
|---|---:|---:|
| Blocker | 0 | 0 |
| Lỗi cấu trúc hoặc thuộc tính | 5 | 0 |
| Cờ cần duyệt | 4 | 4 |

Lượt đầu có 4 ảnh c2 với các skeleton chưa được gộp nhóm và một ảnh LaPa c1 có box mặt mang `role=passenger`. Trong lượt sau, 4 ảnh c2 có box mặt và 7 skeleton chung nhóm. Ảnh LaPa c1 có `role=driver`. Lượt kiểm lại xác nhận cả năm lỗi đã hết.

Theo ghi nhận của TV2, ảnh LaPa c2 dùng `hair` cho hai cụm lông mày và `sunglasses` cho hai cụm mắt. Video c2 có sự kiện nhìn điện thoại ở frame 99–128, đúng 30 frame. Bộ c2 sau sửa có 0 cờ tự động.

## Ca khó và đối chiếu overlap

- C1 frame 466–479 và c3 frame 472–479 kết thúc khi hai mắt đang nhắm. TV1 đã xem lại và xác nhận nhãn hiện tại phù hợp với hình ảnh. Hai đoạn được giữ ở trạng thái `pending` theo quy tắc sự kiện chạm biên clip.
- C3 frame 178 có mắt trái bị tay che. Ở frame 173 và 193, cùng mắt đó lộ rõ và mặt giữ tư thế gần như nguyên. TV1 đồng ý giữ `occluded` với lý do `hand` cho `p14`–`p21`. Ở frame 319, gọng kính nằm ngang `p10`, `p11` nhìn thấy, khẩu trang che `p12`–`p13`. TV1 đồng ý giữ các trạng thái tương ứng `occluded`, `visible` và `outside`. Hai cờ `VISIBILITY_MIN` vẫn hiện do số điểm nhìn thấy ít.
- Bản `c1-r2` do TV2 gán độc lập, bao phủ 480 frame và 150 điểm trên ba ảnh tổng hợp của c1. Hai bản khớp sự kiện nhắm mắt đủ điều kiện ở frame 18–33, có chênh lệch ở 54/480 frame trạng thái và 1/150 điểm. Đoạn frame 466–479 của bản overlap vẫn `pending` do clip kết thúc khi mắt đang nhắm.

### Kết luận phân xử c1 và c1-r2

| Vị trí | Kết quả đối chiếu hình ảnh | Kết luận của nhóm |
|---|---|---|
| Frame 18–33, 71–85, 238–240 và 466–479 | Hai mí khép nên hướng nhìn không quan sát được trong các đoạn này. | Giữ `gaze=unknown` và `phone_event=unknown` của bản c1. Đoạn 466–479 giữ lý do `partial_event`. |
| Frame 188–193 | Mắt trái theo ảnh nhắm, mắt phải mở. Cả hai bản đều ghi `eye=unknown` với lý do `asymmetric`. | Giữ `eyes_closed_event=unknown` của bản c1 theo quy tắc dùng `eye` tổng hợp làm bằng chứng. |
| Ảnh c1 frame 191, `p26` của `matphai` | Hai bản lệch 5,33 px theo trục ngang và 1,83 px theo trục dọc. TV1 kiểm lại ảnh trên CVAT và xác nhận điểm của bản c1 nằm ở vùng giao hai mí ngoài. | Giữ vị trí `p26` của bản c1. Báo cáo đồng thuận vẫn ghi chênh lệch tọa độ giữa hai bản độc lập. |

Ngày 08/12/2026, TV1 xác nhận đã chốt phân xử overlap với TV2. Sau khi kiểm lại ảnh `p26` trên CVAT, TV1 chốt giữ vị trí trong bản c1 và giữ hai cụm landmark c3 theo kết quả review.

## Quyết định và giới hạn

Mẫu QC ghi nhận 62 frame trạng thái, hai đoạn nhắm mắt chạm biên và 13 điểm landmark. Mẫu landmark gồm 12 điểm c3 đã được review trạng thái che khuất và `p26` c1 đã kiểm lại trên ảnh. Bản `before` cần **Rework (batch)** vì lỗi gộp nhóm lặp lại trên cả 4 ảnh c2. Bản `after` đạt **Release** cho mẫu QC đã duyệt, với 0/62 lỗi frame trạng thái, 0/13 lỗi landmark và 0/2 lỗi sự kiện được xác nhận trên mẫu. Số liệu đồng thuận giữa hai bản độc lập được báo riêng.

Hai ảnh LaPa c1 và c3 được khởi tạo bằng prelabel và được TV1 chỉnh tay trên CVAT. Đối chiếu bản xuất với prelabel cho thấy tọa độ của 12/50 điểm ở c1 và 22/50 điểm ở c3 vẫn trùng trong dung sai 0,02 px. Kết quả QC ở trên đánh giá mẫu đã kiểm. Quy định tự gán ảnh LaPa áp dụng riêng cho cách nhóm tạo nhãn.
