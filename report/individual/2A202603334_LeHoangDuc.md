# Báo cáo Day 14 — Le Hoang Duc — 2A202603334



- Mã học viên dùng với `--student`: `2A202603334`
- `seed_tag` trong `frames_A.txt`: `D14-CEA1144A4E81`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): thua nhieu car va thua 1 so cyclist

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`) | [từ sweep.csv] | [từ sweep.csv] | 0 | 16.8 |
| `best_config.json` | 17 | 6 | 0 | 11.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.4. `min_points` không ảnh hưởng ở mức này (0, 5, 10 cho cùng kết quả), nên không đổi.
- Kết quả leave-one-out:
  - s01f33: cấu hình chọn `score_thr=0.4, min_points=0` → 3.7 (tốt nhất có thể 1.9)
  - s02f03: cấu hình chọn `score_thr=0.5, min_points=0` → 6.2 (tốt nhất có thể 4.6)
  - s04f29: cấu hình chọn `score_thr=0.5, min_points=0` → 3.3 (tốt nhất có thể 2.6)
- Cấu hình chưa ổn định: leave-one-out chọn 0.4 một lần và 0.5 hai lần, mà 0.4 (11.1) và 0.5 (11.4) chênh nhau rất ít, nằm trong mức nhiễu của 3 frame. Tổng chi phí ngoài mẫu là 13.2, thấp hơn 16.8 của cấu hình gốc (giảm khoảng 21%), kém hơn mức 34% trong mẫu. Tôi vẫn chọn 0.4 vì là cấu hình thấp nhất trên cả ba frame, nhưng không tin nó tốt hơn 0.5 một cách chắc chắn.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/s01f33.jpg)

- `scripts/pp_compare.py` báo giảm 34% công sửa trên tập A.
- Dự đoán ở mục 1 là đúng về tham số: `score_thr` là tham số quyết định, còn `min_points` gần như không có tác dụng. Nâng `score_thr` giảm mạnh số hộp phải xóa, nhưng số hộp phải thêm tăng (từ 3 lên 6) vì ngưỡng cao hơn làm mất một số vật thật. Công thêm tốn 1,0 mỗi hộp so với 0,3 của xóa, nên điểm tối ưu nằm ở 0.4 đến 0.5 chứ không phải ngưỡng càng cao càng tốt.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
|87 | 24| 2| 51.1|

- Loại box tốn công sửa nhất ở tập B: bus va truck vi hau nhu luon luon thieu

## 5. Giới hạn

- Chỉ có 3 frame để tune, và leave-one-out cho thấy cấu hình chưa ổn định (chọn 0.4 một lần, 0.5 hai lần). Mức giảm 34% là trong mẫu, ngoài mẫu chỉ khoảng 21%.
- Mô hình học trên KITTI nên không có lớp Truck/Bus, các vật này bị sót hoặc sai lớp. Tham số `bus_l_min`/`bus_h_min` có trong cấu hình nhưng không nằm trong lưới sweep của lab.
- Chi phí là công thức (`0.3·xóa + 1.0·thêm + 0.5·sửa`), chưa phải thời gian sửa thật. Tôi cũng chưa có số đo cấu hình gốc trên tập B để so sánh.
