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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_238/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_238/frames_B.txt --config d14_238/best_config.json --gt d14_238/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
