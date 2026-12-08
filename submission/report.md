# Day 21 DMS — báo cáo TV2 (chưa phải quyết định cuối của nhóm)

## Phần việc đã hoàn tất

- **c2 (task 80/81):** rà soát đủ 480 frame video và 4 ảnh landmark. Export cuối normalize thành 480 state frame, 1 event điện thoại đã xác nhận ở frame 99–128 (30 frame), 4 face box và 200 điểm landmark. Đã sửa nhóm/face UID trên task 81. Với ảnh LaPa, đặt `hair` cho hai cụm lông mày và `sunglasses` cho hai cụm mắt; giữ nguyên tọa độ outside. Export mới qua `check`: **0 flags**.
- **c1-r2 (task 82/83):** bản gán độc lập của TV2, không dựa trên nhãn c1 của TV1. Video 480 frame, 23 keyframe; landmark 3 ảnh, 3 face box, 21 skeleton parent và 150 điểm. `check` cuối: **0 blocker, 0 error, 1 review**. Event mắt nhắm frame 18–33 (16 frame) là `confirmed`; đoạn chạm cuối clip frame 466–479 (14 frame) có `review_reason=partial_event`, `can_review=true`, event `pending`, không tính positive. Flag `EVENT_DURATION` còn unresolved vì clip kết thúc khi mắt vẫn nhắm nên không biết đoạn đó kéo dài bao lâu ngoài clip. Unknown eye/asymmetric interval: frame 188–193.

## Bằng chứng và giới hạn

- Kết quả TV2 nằm trong `exports/tv2_c2_done`, `work/tv2_c2_done`, `reports/tv2_c2_done` và `exports/tv2_r2_final`, `work/tv2_r2_final`, `reports/tv2_r2_final`.
- `qc/review_log.csv` ghi quyết định cho các flag đã xem; `qc/qc_form.csv` đã cập nhật mục A6 của c2r sau khi kiểm tra lại.
- `accuracy=not_evaluated`; chưa có gold để tính độ chính xác. Metadata `by_annotator` của summary CLI vẫn là n/a dù `assignments.csv` ghi TV2.
- Đây là QC phần việc TV2. Chưa đưa ra quyết định Release/Hold/Rework cho cả nhóm.

## Còn chờ để hoàn tất bài nhóm

Cần TV1 gửi export trước/sau cho c1 và c3. Sau đó mới có thể ghép dữ liệu toàn nhóm, chạy QC/so sánh độc lập c1 với bản r2, xử lý bất đồng và tính quyết định cuối. Không điền số liệu nhóm trước khi nhận các export đó.
