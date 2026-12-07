# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _(điền)_ · MSSV: _(điền)_ · Mã học viên (`--team`): _(điền)_

Máy đo: CPU _(điền)_, số lõi _(điền)_, RAM _(điền)_, hệ điều hành _(điền)_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _(điền)_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1. Ngân sách độ trễ cho luồng phê duyệt thẻ**

| Bước | Ngân sách ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 15 | Nhận yêu cầu, định tuyến và trả phản hồi |
| Đọc dữ liệu và chuẩn bị feature | 15 | Lấy thông tin có sẵn trước khi duyệt giao dịch |
| Rule engine | 10 | Kiểm tra hạn mức và các quy tắc nghiệp vụ |
| Tra vector | 25 | Tìm các giao dịch tương tự để chấm điểm gian lận |
| Chấm điểm và quyết định | 20 | Chạy mô hình và tổng hợp tín hiệu để duyệt hoặc từ chối |
| Ghi nhật ký đồng bộ | 5 | Ghi phần nhật ký cần xác nhận trước khi phản hồi |
| Dự phòng | 10 | Bù dao động mạng và thời gian chờ khi tải tăng |
| **Tổng** | **100** | |

Sau khi dành 75 ms cho các bước còn lại và dự phòng, em đặt SLO cho tra vector là **p99 ≤ 25 ms**, tức khoảng 99% lượt tra phải hoàn thành trong 25 ms. Ở mức 32 client, độ trễ trung bình là 10,78 ms và p99 lên tới 34,06 ms. Nếu chỉ nhìn trung bình, em sẽ bỏ qua các giao dịch chậm đã vượt ngân sách. [ramp.csv, dòng 7](../results/ramp.csv)

**A2. Exact search trên PaySim**

Với một client, truy vấn exact trên PaySim có **p50 = 7,965 ms** và **p99 = 10,109 ms** (`index=none`, `setting=exact`, `uses_index=False`). Ở quy mô khoảng 70.000 dòng của bài lab, em có thể dùng exact vì p99 vẫn nằm trong ngân sách 25 ms. [fraud.csv, dòng 2](../results/fraud.csv) · [Đề Phần A](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút)

Giả sử thời gian quét tăng gần tuyến tính theo số dòng, ngưỡng chạm ngân sách là `70.000 × 25 / 10,109 ≈ 173.000 dòng`. Trên quy mô này, exact dự kiến vượt 25 ms, nên em sẽ dùng ANN nếu giữ nguyên phần cứng và ngân sách độ trễ. Đây là ước lượng từ phép đo một client với cùng số chiều vector. [fraud.csv, dòng 2](../results/fraud.csv)

**A3. Đầu gối tải và số replica**

Với `pg-hnsw` và `ef_search=40` trên Cohere, em xác định đầu gối ở khoảng **8 client**. Từ 4 lên 8 client, QPS tăng từ 2.385,7 lên 3.106,1 (30,2%). Tăng tiếp lên 16 client chỉ nâng QPS lên 3.197,3 (2,9%), còn p99 tăng từ 5,48 lên 12,40 ms. PostgreSQL lúc đó sử dụng 3,90 lõi CPU, phù hợp với việc truy vấn chờ lâu hơn khi CPU gần bão hòa. [ramp.csv, dòng 4–6](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

**Kiểm định luật Little.** Em tính `L = QPS × mean_ms / 1000`. Ở 4 client, `2.385,7 × 1,68 / 1000 ≈ 4,01`. Ở 8 client, `3.106,1 × 2,57 / 1000 ≈ 7,98`. Hai kết quả khớp cột `littles_L` và gần với `conc`, phù hợp với phép đo closed loop, trong đó mỗi client đợi truy vấn hiện tại xong rồi mới gửi truy vấn tiếp theo. [ramp.csv, dòng 4–5](../results/ramp.csv)

**Số replica cho 2.000 TPS.** Em lấy mức 8 client làm điểm vận hành vì đạt **3.106,1 QPS**, p99 **5,48 ms** và `errors=0`. Với một lượt tra vector cho mỗi giao dịch, số replica cần cho tải đọc là `ceil(2.000 / 3.106,1) = 1`. [ramp.csv, dòng 5](../results/ramp.csv)

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
