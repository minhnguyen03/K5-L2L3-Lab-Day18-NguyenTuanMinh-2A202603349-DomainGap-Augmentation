# Báo cáo Day 18

Mã số: 2A202603349  
Link fork GitHub: https://github.com/minhnguyen03/K5-L2L3-Lab-Day18-NguyenTuanMinh-2A202603349-DomainGap-Augmentation  
Nơi train và thiết bị: máy local, CPU (`device: cpu` trong các file kết quả).

## 1. Dữ liệu và rà nhãn

Đối chiếu XML đã rà với nhãn tiền gán cho thấy ở 24 ảnh `test_real` có 137 box giữ nguyên, 0 chỉnh, 1 thêm và 6 xóa; ở 30 ảnh `real_train` có 153 giữ nguyên, 1 chỉnh, 2 thêm và 23 xóa. Nhãn YOLO26x có box thừa hoặc lệch và cũng bỏ sót vật thể: chẳng hạn `r012.jpg` có 2 box tiền gán bị bỏ và thêm 1 box, còn `r064.jpg` có 1 box cần chỉnh. Các ảnh `r053.jpg` và `r058.jpg` cũng được bổ sung box. Trường hợp khó là xe hoặc người rất nhỏ, ở xa hay bị che khuất như trong `r011.jpg`; cần quyết định theo ngưỡng kích thước và chỉ khoanh phần nhìn thấy.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 63.8

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 55.4 | 61.8 | 49.0 | 83.1 |
| synth_only | 36.0 | 44.1 | 27.9 | 99.8 |

`synth_only` đạt AP50 99.8 trên ảnh mô phỏng nhưng chỉ 36.0 trên ảnh thật; chênh lệch synth trừ thật là 63.8 điểm. Ảnh `r028.jpg` trong `results/synth_only_misses.jpg` cho thấy nhiều người đi bộ và xe nhỏ bị bỏ sót, phù hợp với recall thấp trên ảnh thật (18.5 cho person, 31.5 cho car). Ảnh thật có bóng cây, nền đường và vật thể che khuất đa dạng; ảnh mô phỏng có kết cấu, ánh sáng và bối cảnh được dựng bằng simulator nên khác phân bố hình ảnh.

## 3. Quá trình thử nghiệm

Cả bốn lượt dùng 30 ảnh thật, seed 0, 400 iterations, `imgsz=480` và `freeze=10`. Các cấu hình lấy 100 hoặc 200 ảnh từ bộ 448 ảnh mô phỏng; không bật điều kiện lọc theo ngày/đêm, mưa, sương hay số vật thể. `experiments/synth_exclude.txt` liệt kê `m032`, nhưng không cấu hình nào đặt `synth.exclude`, nên danh sách đó không được áp dụng.

- `thu1`: giả thuyết là thêm 200 ảnh mô phỏng vào 30 ảnh thật sẽ cải thiện AP50 thật. AP50 đạt 58.8, cao hơn baseline `real_only` 3.4 điểm; vì vậy lượt sau giảm synthetic xuống 100 để so lượng dữ liệu.
- `thu2`: dùng 100 ảnh mô phỏng, không augmentation; AP50 là 54.5, thấp hơn `real_only` 0.9 điểm. Lượt sau giữ 100 ảnh và thử augmentation đơn giản để xem biến đổi ảnh có giúp ích không.
- `thu3`: giữ 100 ảnh, bật HSV (`hsv_h=0.015`, `hsv_s=0.7`, `hsv_v=0.4`) và lật ngang (`fliplr=0.5`). AP50 tăng lên 60.5, cao nhất trong các lượt và hơn `thu2` 6.0 điểm; `results/thu3_batch.jpg` cho thấy box vẫn phủ vật thể sau các biến đổi mẫu.
- `thu4`: thử augmentation nâng cao với mosaic 1.0, mixup 0.15 và cutmix 0.15, đồng thời tăng synthetic từ 100 lên 200. AP50 đạt 59.2, thấp hơn `thu3` 1.3 điểm. `results/thu4_batch.jpg` cho thấy box trên ảnh ghép; do lượt này đồng thời đổi lượng synthetic và cách augmentation, không thể tách riêng tác động của từng yếu tố.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 55.4 | 61.8 | 49.0 | 52.9 | 73.0 | 83.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 36.0 | 44.1 | 27.9 | 29.0 | 88.9 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 60.5 | 66.0 | 54.9 | 52.9 | 76.8 | 98.0 |
| thu4 | 30+200+0 | 400 | 480 | 10 | 59.2 | 64.2 | 54.3 | 52.2 | 80.9 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 58.8 | 64.0 | 53.6 | 53.6 | 80.4 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 54.5 | 64.5 | 44.6 | 52.2 | 74.2 | 99.8 |

Chọn `thu3`: 30 ảnh thật + 100 ảnh mô phỏng, HSV và lật ngang; AP50 thật là 60.5, tăng 5.1 điểm so với `real_only` (55.4). Kết quả chỉ dựa trên 24 ảnh thật dùng chung để so nhiều cấu hình, nên tập nhỏ và việc chọn cấu hình trên chính tập này có thể làm kết quả lạc quan hơn khả năng tổng quát hóa sang ảnh mới.
