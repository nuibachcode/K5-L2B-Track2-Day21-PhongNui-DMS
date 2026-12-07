# Phân công nhóm Day 21 · `day21-g03` (2 thành viên)

## 1. Bảng phân công

| Thành viên | Task gán nhãn trên CVAT | Vai trò kiêm nhiệm |
|---|---|---|
| **TV1 (`<Tên 1>`)** | `c1` (video + 4 ảnh) và `c3` (video + 4 ảnh) | **Data engineer / QC**: gom 6 ZIP, chạy `normalize`, `check`, `compare`, `qc` |
| **TV2 (`<Tên 2>`)** | `c2` (video + 4 ảnh) và bản độc lập `c1-r2` (video + 3 ảnh tổng hợp) | **Reviewer / Report**: xem flag, điền `qc/review_log.csv`, phân xử `c1`, viết `submission/report.md` & `submission/README.md` |

> **Quy tắc bắt buộc:** TV2 **tuyệt đối không xem** nhãn `c1` của TV1 trước khi gán xong bản `c1-r2`.

---

## 2. Bước 1 — Cài đặt & tạo task (mỗi người chạy trên máy mình)

1. Clone fork nhóm, cấu hình `git config user.name` và `user.email` (dùng email `noreply` của GitHub).
2. Đặt `day21-g03-package.zip` vào gốc repo và giải nén trực tiếp tại gốc (để có thư mục `data/` ngay ở gốc repo, **không** giải nén vào thư mục con `day21-g03-package/`).
   - Windows PowerShell:
     ```powershell
     py -3.11 -m venv .venv
     $env:Path = "$((Resolve-Path '.venv\Scripts').Path);$env:Path"
     python -m pip install -r requirements.txt
     if (-not (Test-Path -LiteralPath '.env')) { Copy-Item -LiteralPath '.env.example' -Destination '.env' }
     Expand-Archive -LiteralPath 'day21-g03-package.zip' -DestinationPath '.'
     ```
3. Bật CVAT cục bộ (`http://localhost:8080`), vào **Settings → Security** tạo Personal Access Token có quyền ghi và dán vào `CVAT_TOKEN` trong `.env`.
4. Chạy kiểm tra:
   ```powershell
   python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
   python -m dms_lab preflight --config config/lab.yaml --cvat on
   ```
   Đảm bảo có `0 FAIL` và `[PASS] CVAT auth`.
5. Tạo task trên CVAT (chạy dry-run bỏ `--apply` trước để kiểm tra, rồi mới thêm `--apply`):
   - **TV1 chạy:**
     ```powershell
     python -m dms_lab create-tasks --clips c1 --apply
     python -m dms_lab create-tasks --clips c3 --apply
     ```
   - **TV2 chạy:**
     ```powershell
     python -m dms_lab create-tasks --clips c2 --apply
     python -m dms_lab create-tasks --clips c1 --replica 2 --apply
     ```

---

## 3. Bước 2 — Gán nhãn lần 1 (lưu ý chung)

- **Video (`face_state`):** 1 track xuyên suốt, `role=driver`, `driver_id=drv-g03`.
  - Ngưỡng event (30 fps): `eyes_closed` ≥ 16 frame, `yawn` ≥ 30 frame, `phone` ≥ 30 frame (đặt `true` ở `start`, `false` ở `end+1`).
- **Landmark:** 1 box `face` (`role=driver`, `face_uid=<clip_id>-drv`) + 7 skeleton (50 điểm), **tất cả cùng 1 group**. Điểm bị che/mất căn cứ để `occluded`/`outside` + ghi `visibility_reason`, không xóa điểm.
- **3 ảnh thật LaPa** (chỉ gán đúng 1 mặt tại tâm sau):
  - `g03-c1r_lapa_8604096936_0.jpg` (TV1): tâm `(740, 800)`, rộng ~460 px.
  - `g03-c2r_lapa_11895262983_1.jpg` (TV2): tâm `(370, 442)`, rộng ~286 px.
  - `g03-c3r_lapa_6590115311_3.jpg` (TV1): tâm `(296, 393)`, rộng ~247 px.
- Gán xong nhớ bấm **Save** trên CVAT.

---

## 4. Bước 3 — Phối hợp Export, Review & Sửa lỗi

1. **Lần 1 (`before`):**
   - Mỗi người chạy: `python -m dms_lab export --out exports/before`
   - Kiểm tra XML trong ZIP, xóa thông tin email/tên thật trong `<owner>`/`<assignee>` nếu có.
   - **TV2** gửi 2 ZIP của `c2` (`day21-g03-state-g03-c2.zip`, `day21-g03-landmark-g03-c2.zip`) cho **TV1** qua kênh chat nhóm (chưa gửi `c1-r2`).
   - **TV1** gom đủ 6 ZIP vào `exports/before/` rồi chạy:
     ```powershell
     python -m dms_lab normalize --input exports/before --out work/before
     python -m dms_lab check --input work/before --out reports/before
     ```
   - **TV1** gửi `reports/before/` cho **TV2**.
2. **Review & Sửa (`after`):**
   - **TV2** mở `reports/before/report.html`, copy `reports/before/issues.csv` thành `qc/review_log.csv`, điền `status`, `decision`, `evidence_ref` cho các flag (ít nhất 3 dòng) và báo **TV1** sửa các lỗi thuộc `c1`/`c3`, còn **TV2** tự sửa lỗi thuộc `c2`.
   - Sửa xong trên CVAT và Save, cả hai export lại vào `exports/after/`:
     ```powershell
     python -m dms_lab export --out exports/after
     ```
   - **TV2** gửi 2 ZIP `c2` mới cho **TV1**. **TV1** chạy lại `normalize` và `check --out reports/after`.
3. **Overlap & Quyết định QC:**
   - **TV2** chạy `python -m dms_lab export --replica 2 --out exports/overlap` và gửi 2 ZIP `-r2` cho **TV1**.
   - **TV1** chạy `normalize` cho `exports/overlap` → `work/overlap`, chạy `compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json`, cùng **TV2** điền `qc/qc_form.csv`, `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` và chạy `dms_lab qc`.
4. **Nộp bài (trước 23:59):**
   - **TV2** hoàn thiện `submission/report.md` và `submission/README.md` (ghi đủ lệnh đã chạy, phiên bản và bảng đóng góp 2 thành viên).
   - **TV1** gom toàn bộ tệp vào `submission/` theo `SUBMISSION.md`, kiểm tra không lọt ảnh/video/`.env`, commit, push lên fork public và gắn tag `day21-submission`.
