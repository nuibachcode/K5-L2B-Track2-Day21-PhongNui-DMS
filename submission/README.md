# Bài lab DMS ngày 21 · Nhóm g03

Nhóm đã phân xử overlap và chốt giữ `p26` ở vị trí hiện tại sau khi xem lại ảnh. Quyết định QC của bản `after` là **Release** cho mẫu đã duyệt. Báo cáo ghi cách TV1 dùng prelabel ban đầu rồi chỉnh hai ảnh LaPa trên CVAT. Xem [báo cáo](report.md), [quyết định QC](qc/qc_summary.json) và [phiếu review](qc/review_log.csv).

## Phiên bản

- CVAT Community 2.75.0 theo thông tin môi trường Windows trong `TEST_RESULTS.md`. TV2 ghi nhận CVAT Community 2.83.0 trên máy của mình. Định dạng ZIP xuất là CVAT XML 1.1.
- Bộ công cụ `dms_lab` 1.1.0, guideline `dms-lab-v1.1` và Python 3.13.2 cho lượt QC tổng hợp.

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| TV1 | Phụ trách nhãn c1 và c3 trên CVAT, sửa thuộc tính vai trò ở ảnh LaPa c1, rà hai đoạn cuối clip và tập hợp ZIP để chạy QC. |
| TV2 | Phụ trách nhãn c2 và bộ gán độc lập c1-r2, sửa group và thuộc tính nhãn c2, gửi hai lượt export và ghi báo cáo QC cho phần được giao. |

Nhóm có hai thành viên theo `TEAM_PLAN.md`. Công cụ hỗ trợ prelabel đã được dùng trên c1 và c3. Phần QC tự động và việc gom hồ sơ cũng có hỗ trợ của coding agent.

## Chạy lại

Chạy từ gốc repo sau khi đã cài `requirements.txt` và giải nén gói được cấp cho nhóm vào `data/`. Các lệnh dùng đúng bộ ZIP annotations-only đã gom trong hồ sơ.

```powershell
python -m dms_lab normalize --input submission/exports/before --out work/reproduce/before
python -m dms_lab check --input work/reproduce/before --out reports/reproduce/before
python -m dms_lab normalize --input submission/exports/after --out work/reproduce/after
python -m dms_lab check --input work/reproduce/after --out reports/reproduce/after
python -m dms_lab normalize --input submission/exports/overlap --out work/reproduce/overlap
python -m dms_lab compare --ref work/reproduce/after --pred work/reproduce/overlap --intersect --out reports/reproduce/agreement.json
```

Để tính lại quyết định QC, lưu khối sau vào `work/reproduce/qc_input_after.yaml`. Sao chép thành `work/reproduce/qc_input_before.yaml` và thêm `systemic: true` vào mục `A_landmark_points` của bản `before` để ghi nhận lỗi gộp nhóm lặp trên cả bốn ảnh c2.

```yaml
layers:
  - {name: A_state_frames, sample_n: 62, confirmed_errors: 0}
  - {name: A_landmark_points, sample_n: 13, confirmed_errors: 0}
  - {name: B_events, sample_n: 2, confirmed_errors: 0}
permission_ok: true
reference_ok: true
guideline_ok: true
coverage_ok: true
review_complete: true
```

```powershell
python -m dms_lab qc --input work/reproduce/qc_input_after.yaml --before work/reproduce/qc_input_before.yaml --out reports/reproduce/qc_summary.json
```
