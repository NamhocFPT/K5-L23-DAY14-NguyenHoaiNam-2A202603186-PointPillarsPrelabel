# Báo cáo Day 14 — Nguyễn Hoài Nam — 2A202603186

- Mã học viên dùng với `--student`: `186`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ 0,1 (mặc định) lên khoảng 0,30; giữ `min_points` = 0.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Cấu hình gốc thừa nhiều hơn sót (xóa 34, thêm 10). Khi sửa trên CVAT, tôi thấy phần lớn hộp có score thấp là hộp thừa: trong 11 hộp score dưới 0,3 thì 10 hộp nằm trên bụi cây, gốc cây, taluy, chỉ 1 hộp là người thật. Ngược lại, số điểm LiDAR không tách được hộp thừa với vật thật: hộp thừa nằm trên cây, hàng rào nên có nhiều điểm (khoảng 60–100, có hộp hơn 1.000), còn xe hoặc người ở xa chỉ có 25–50 điểm. Vì vậy tôi đoán nâng `score_thr` sẽ bớt nhiều lần xóa mà chỉ mất ít vật thật, còn nâng `min_points` sẽ xóa nhầm vật thật ở xa và làm tăng số hộp phải thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 34 | 10 | 11 | 25.7 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_186/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_186/frames_B.txt --config d14_186/best_config.json --gt d14_186/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
