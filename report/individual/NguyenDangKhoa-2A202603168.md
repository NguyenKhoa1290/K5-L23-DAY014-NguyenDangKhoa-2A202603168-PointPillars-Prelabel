# Báo cáo Day 14 — NguyenDangKhoa-2A202603168

> Sao chép file này thành `NguyenDangKhoa-2A202603168` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `168`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: 0.5
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Tham số 0.5 giảm việc nhận diện nhầm các box car và box cyclist ở các hàng rào và hàng cây

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 62 | 0 | 7 | 22.1 |
| `best_config.json` (`score_thr=0.4`, `min_points=5`) | 21 | 3 | 6 | 12.3 |

Kết quả leave-one-out (chọn cấu hình trên hai frame, chấm trên frame còn lại):

- `s01f30`: chọn `0.4/5`, chi phí 5.0 (tốt nhất trên frame này là 4.2).
- `s03f46`: chọn `0.5/0`, chi phí 6.3 (tốt nhất là 5.2).
- `s04f53`: chọn `0.4/5`, chi phí 2.1 (tốt nhất là 1.4).

Cấu hình được chọn thay đổi khi bỏ từng frame. Dùng `0.4/5` cho tập B vì nó có chi phí thấp nhất cùng với bốn cấu hình khác trên tập A, và cần thêm ít hộp hơn so với các cấu hình dùng ngưỡng 0.5.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên frame s03f46](../../d14_168/compare/s03f46.jpg)

- `scripts/pp_compare.py` báo giảm **44%** công sửa trên tập A, từ 22.1 xuống 12.3. Riêng frame `s03f46` giảm từ 9.9 xuống 5.2.
- Dự đoán ở mục 1 đúng về xu hướng giảm hộp thừa. Ngưỡng 0.5 giảm số hộp cần xóa từ 62 xuống 11 nhưng cần thêm 6 hộp và sửa 6 hộp. Cấu hình `0.4/5` cần xóa 21, thêm 3 và sửa 6 hộp. Hai cấu hình có cùng chi phí 12.3 vì thao tác thêm hộp có trọng số cao hơn thao tác xóa.

## 4. Tập B

Số đo trên 12 frame, dùng `best_config.json` và nhãn tham chiếu `ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 123 | 14 | 18 | 59.9 |

Xóa hộp dự đoán thừa chiếm nhiều công nhất theo thước đo của bài (36.9 điểm). `s05f43` là frame tốn công nhất (14.9 điểm), với 8 hộp cần xóa, 9 cần thêm và 7 cần sửa.

## 5. Giới hạn

- Tập A chỉ có 3 frame và cấu hình được chọn thay đổi trong kiểm tra leave-one-out.
- Chi phí được tính theo trọng số của thao tác xóa, thêm và sửa hộp. Bài đo này chưa ghi thời gian thao tác thực tế trên CVAT.
