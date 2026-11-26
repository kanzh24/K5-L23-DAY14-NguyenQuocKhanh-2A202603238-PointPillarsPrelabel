# Báo cáo Day 14 — Nguyễn Quốc Khánh — 2A202603238

- Mã học viên dùng với `--student`: `238`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng score_thr lên khoảng 0.2–0.3 vì các box thừa chủ yếu có độ tin cậy thấp
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn box sót (xóa 44 box thừa trong khi thêm 7 box thiếu trong khi số box dự đoán 102, GT là 65). Chi phí xóa là 13.2 (`0.3·xóa + 1.0·thêm + 0.5·sửa`) chiếm tỷ trọng lớn trong tổng 22.7. Tuy nhiên vì mỗi box bị sót thêm tốn 1.0 điểm (gấp 3.3 lần xóa 0.3), chỉ nên tăng lọc vừa phải để giảm mạnh số box thừa mà không làm mất nhiều vật thể thật.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 44 | 7 | 5 | 22.7 |
| `best_config.json` | 39 | 7 | 5 | 21.2 |

- Tham số đã đổi trong `best_config.json`: giữ nguyên `score_thr` = 0.1, tăng `min_points` từ 0 lên 10.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
```text
15 cấu hình × 3 frame
  {'score_thr': '0.1', 'min_points': '0'}  → chi phí 22.7
  {'score_thr': '0.1', 'min_points': '5'}  → chi phí 22.4
  {'score_thr': '0.1', 'min_points': '10'}  → chi phí 21.2
  {'score_thr': '0.2', 'min_points': '0'}  → chi phí 23.0
  {'score_thr': '0.2', 'min_points': '5'}  → chi phí 23.0
  {'score_thr': '0.2', 'min_points': '10'}  → chi phí 22.1
  {'score_thr': '0.3', 'min_points': '0'}  → chi phí 23.9
  {'score_thr': '0.3', 'min_points': '5'}  → chi phí 23.9
  {'score_thr': '0.3', 'min_points': '10'}  → chi phí 23.3
  {'score_thr': '0.4', 'min_points': '0'}  → chi phí 25.3
  {'score_thr': '0.4', 'min_points': '5'}  → chi phí 25.3
  {'score_thr': '0.4', 'min_points': '10'}  → chi phí 24.7
  {'score_thr': '0.5', 'min_points': '0'}  → chi phí 25.2
  {'score_thr': '0.5', 'min_points': '5'}  → chi phí 25.2
  {'score_thr': '0.5', 'min_points': '10'}  → chi phí 25.2

Top 10 (ghi đủ ở d14_238\sweep.csv):
    21.20  xóa  39 thêm   7 sửa   5  {'score_thr': '0.1', 'min_points': '10'}
    22.10  xóa  37 thêm   9 sửa   4  {'score_thr': '0.2', 'min_points': '10'}
    22.40  xóa  43 thêm   7 sửa   5  {'score_thr': '0.1', 'min_points': '5'}
    22.70  xóa  44 thêm   7 sửa   5  {'score_thr': '0.1', 'min_points': '0'}
    23.00  xóa  40 thêm   9 sửa   4  {'score_thr': '0.2', 'min_points': '0'}
    23.00  xóa  40 thêm   9 sửa   4  {'score_thr': '0.2', 'min_points': '5'}
    23.30  xóa  26 thêm  14 sửa   3  {'score_thr': '0.3', 'min_points': '10'}
    23.90  xóa  28 thêm  14 sửa   3  {'score_thr': '0.3', 'min_points': '0'}
    23.90  xóa  28 thêm  14 sửa   3  {'score_thr': '0.3', 'min_points': '5'}
    24.70  xóa  14 thêm  19 sửa   3  {'score_thr': '0.4', 'min_points': '10'}
Cấu hình tốt nhất → d14_238\best_config.json

Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s01f20: cấu hình chọn {'score_thr': '0.1', 'min_points': '10'} → 7.6 (tốt nhất có thể 4.5)
  s02f17: cấu hình chọn {'score_thr': '0.1', 'min_points': '10'} → 6.8 (tốt nhất có thể 5.8)
  s05f25: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 14.5 (tốt nhất có thể 6.8)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
-> Cấu hình ổn định trong 2 frame đầu nhưng khi bỏ frame s05f25 thì cấu hình chọn nhảy sang score_thr=0.5, min_points=0 và bị overfit nặng trên s05f25 (14.5 so với tốt nhất 6.8).
Lý do em vẫn chọn best_config.json vì là lựa chọn an toàn nhất trong grid — tránh được rủi ro làm sót nhiều vật thể như score_thr cao, đồng thời lọc bớt box ít điểm mà không tăng thêm.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_238/compare/s02f17.jpg)

- `scripts/pp_compare.py` báo giảm **6.6%** công sửa trên tập A (từ 22.7 xuống 21.2).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Sai** — mục 1 dự đoán tăng `score_thr` lên `0.2–0.3`, nhưng khi tăng `score_thr` lên `0.2`/`0.3` (`min_points=0`), tuy `xóa` giảm (`44 → 40/28`) nhưng `thêm` lại tăng (`7 → 9/14`, `sửa` `5 → 4/3`) khiến chi phí tăng lên `23.0`/`23.9`. Ngược lại, `best_config.json` giữ `score_thr = 0.1` và tăng `min_points = 10` giúp giảm `xóa` từ `44 → 39` mà vẫn giữ nguyên `thêm = 7`, `sửa = 5`, kéo chi phí xuống `21.2`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_238/frames_B.txt --config d14_238/best_config.json --gt d14_238/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 142 | 17 | 10 | 64.6 |

- Loại box tốn công sửa nhất ở tập B: Xóa box thừa chiếm tỷ trọng chi phí lớn nhất (142 × 0.3 = 42.6 điểm, ~66% tổng chi phí 64.6) do `best_config.json` giữ `score_thr = 0.1` nên tạo ra 347 box dự đoán so với 222 GT; tiếp theo là thêm box bị sót (17 × 1.0 = 17.0 điểm, ~26%) và sửa box lệch/sai lớp (10 × 0.5 = 5.0 điểm, ~8%).

## 5. Giới hạn

- Chỉ tune trên 3 frame tập A nên rất dễ overfit và nhạy với từng frame (thể hiện rõ ở leave-one-out: khi bỏ `s05f25`, cấu hình chọn nhảy sang `score_thr=0.5, min_points=0` làm chi phí tăng vọt lên `14.5` so với mức tốt nhất `6.8`).
- Model PointPillars được huấn luyện trên KITTI (chỉ có 3 lớp `Car`, `Pedestrian`, `Cyclist`), không có sẵn lớp `Truck`/`Bus` (phải đổi lớp bằng luật kích thước) và dễ bỏ sót hoặc nhận nhầm trên dữ liệu VF.
- Công thức chi phí (`0.3·xóa + 1.0·thêm + 0.5·sửa`, chỉ chấm trong bán kính 50 m) chỉ là thước đo xấp xỉ, chưa phản ánh đúng thời gian sửa tay thực tế trên CVAT (ví dụ giữ `score_thr=0.1` tối ưu theo công thức nhưng thực tế vẫn phải rà và xóa tới 142 box thừa trên 12 frame tập B).
