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

**B1. Đánh đổi giữa recall và QPS trên Cohere**

Ở 8 client, em lấy giá trị tham số tìm kiếm nhỏ nhất trong sweep đạt recall@10 ≥ 0,90 và có `errors=0` cho mỗi engine. Cả ba dùng `--opt` mặc định. Số RAM là số đo của container. Dung lượng PostgreSQL tính riêng index, còn Qdrant tính cả collection và thời gian build của Qdrant là thời gian chờ index sẵn sàng sau khi nạp dữ liệu. [sweep.csv, dòng 3, 14, 19](../results/sweep.csv) · [state.json](../results/state.json)

| Engine | `--opt` | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall@10 | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | Mặc định | 62,6 | 371,1 | 880,1 | `ef_search=20` | 0,9037 | 3.942,5 |
| `pg-vchordrq` | Mặc định | 10,4 | 394,4 | 895,2 | `probes=10` | 0,9081 | 2.567,2 |
| `qd-int8` | Mặc định | 4,0 | 1.614,0 | 999,4 | `ef=32` | 0,9120 | 6.291,0 |

VectorChord build nhanh gấp khoảng **6,0 lần** HNSW (`62,6 / 10,4`). IVF chia vector vào các cụm rồi mã hoá bằng RaBitQ. HNSW phải dựng các liên kết của đồ thị khi thêm từng điểm. Khi em tăng từ `probes=5` lên `10`, truy vấn xét nhiều cụm hơn, recall tăng từ 0,8241 lên 0,9081 và QPS giảm từ 3.600,6 xuống 2.567,2. Ở các điểm trong bảng, VectorChord thấp hơn HNSW **34,9% QPS** và index lớn hơn **23,3 MB**. Qdrant INT8 có QPS cao nhất trong ba điểm được chọn và p99 là **1,87 ms**. Về mặt cơ chế, `halfvec` có thể tăng QPS nhờ giảm số byte phải đọc cho mỗi vector khi truy vấn bị giới hạn bởi băng thông bộ nhớ. [sweep.csv, dòng 3, 13–14, 19](../results/sweep.csv) · [Cơ chế index](../docs/GUIDE.md#22-ba-họ-index)

![Đường Pareto recall–QPS trên Cohere ở 8 client](../results/pareto.png)

**B2. Dao động khi lặp lại cùng một điểm**

Em chạy lại `pg-hnsw` với `ef_search=80` ở 8 client. Ba lượt đạt **1.988,4**, **1.978,9** và **1.990,0 QPS**, cùng recall **0,9785**. Khoảng dao động là **11,1 QPS**, khoảng **0,56%** trung vị, và **0 điểm phần trăm** recall ở độ chính xác của CSV. Điểm cùng tham số trong sweep ban đầu chỉ đạt **1.734,5 QPS**, nên khoảng dao động tăng lên **255,5 QPS** nếu tính cả điểm đó. Với chênh lệch QPS cùng cỡ dao động này, em sẽ đo lặp cả hai cấu hình trong cùng điều kiện và kiểm tra xem hai khoảng đo có tách nhau hay không. [sweep.csv, dòng 5 và 8–10](../results/sweep.csv)

**B3. Chất lượng phát hiện gian lận trên PaySim**

Bảng dùng mốc exact ở A2. Với HNSW, em lấy trung vị từng chỉ số qua ba lần build. p99 ở đây đo với một client.

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) | Dòng CSV |
|---|---|---:|---:|---:|---:|---:|---|
| Exact | `index=none` | 1,0000 | 1,0000 | 89,15% | 0,9796 | 10,109 | [2](../results/fraud.csv) |
| HNSW | `m=16, ef_search=5` | 0,4810 | 0,5005 | 87,54% | 0,9652 | 0,769 | [4, 13, 22](../results/fraud.csv) |
| HNSW | `m=16, ef_search=40` | 0,9665 | 1,0000 | 88,49% | 0,9779 | 0,961 | [7, 16, 25](../results/fraud.csv) |
| HNSW | `m=4, ef_search=5` | 0,4518 | 0,5006 | 86,41% | 0,9611 | 0,844 | [9, 18, 27](../results/fraud.csv) |
| HNSW | `m=4, ef_search=40` | 0,8641 | 1,0000 | 88,36% | 0,9774 | 0,794 | [12, 21, 30](../results/fraud.csv) |
| IVFFlat | `lists=265, probes=1` | 0,8749 | 0,9992 | 88,71% | 0,9776 | 1,082 | [31](../results/fraud.csv) |
| IVFFlat | `lists=265, probes=8` | 1,0000 | 1,0000 | 89,15% | 0,9796 | 1,736 | [34](../results/fraud.csv) |

- **B3a. Kết quả trả thiếu hàng.** Với `ef_search=5`, cả hai cấu hình HNSW trả trung bình khoảng **5/10 hàng**. Danh sách ứng viên quá nhỏ so với `k=10`, nên truy vấn hoàn thành bình thường với ít hàng hơn yêu cầu và không phát sinh exception. IVFFlat với `probes=1` cũng có fill **0,9992** vì chỉ tìm trong một cụm. Khi vận hành, em sẽ theo dõi và cảnh báo khi tỷ lệ truy vấn trả dưới `k` hàng tăng. [fraud.csv, dòng 4, 9, 13, 18, 22, 27, 31](../results/fraud.csv)
- **B3b. Recall và catch giảm ở mức khác nhau.** So với exact, `m=16, ef_search=5` giảm **51,90 điểm phần trăm recall** và **1,61 điểm phần trăm catch**. Ở `m=4, ef_search=40`, hai mức giảm lần lượt là **13,59** và **0,79 điểm phần trăm**. Giữ `ef_search=40` rồi đổi cấu hình build từ `m=16` sang `m=4`, recall trung vị giảm **10,24 điểm phần trăm**. Khoảng recall qua ba lần build tách nhau (**95,80–97,05%** và **84,43–88,91%**). Catch trung vị giảm **0,13 điểm phần trăm**, với hai khoảng đo chồng nhau (**88,02–89,02%** và **87,69–88,47%**), nên bằng chứng về mức giảm catch còn yếu. Đồ thị thưa hơn có thể bỏ lỡ hàng xóm gần. Điểm gian lận tính tỷ lệ nhãn gian lận với trọng số giảm theo khoảng cách, nên bỏ lỡ các hàng ở xa có thể làm recall giảm nhiều mà điểm gian lận chỉ đổi ít. Em sẽ đặt SLO cho cả recall và catch tại FPR cố định để theo dõi chất lượng truy xuất và hiệu quả phát hiện. [fraud.csv, dòng 2, 4, 7, 12–13, 16, 21–22, 25, 30](../results/fraud.csv) · [Cách tính điểm gian lận](../vlab/bank.py#L225)
- **B3c. Exact và ANN.** Exact ở A2 đạt p99 **10,109 ms**, trong ngân sách **25 ms**. IVFFlat `probes=8` đưa p99 xuống **1,736 ms** (khoảng **17,2%** p99 của exact), đồng thời giữ recall **1,0000** và catch **89,15%** trên tập đo. Nếu chi phí quét exact tăng tuyến tính theo số dòng, từ khoảng 70.000 lên 100 triệu dòng cho ước lượng `10,109 ms × 100.000.000 / 70.000 ≈ 14,4 s`. Theo giả định đó, em sẽ chọn ANN để giảm số vector phải xét khi quy mô tăng. [fraud.csv, dòng 2 và 34](../results/fraud.csv)
- **B3d. Độ trôi và độ tươi.** Khi tỷ lệ và kiểu gian lận thay đổi theo tuần, bộ nhớ cũ có thể thiếu hàng xóm mang mẫu mới và làm catch giảm ở cùng ngân sách báo động giả. Catch **89,15%** của exact là số tổng hợp trên tập truy vấn. Ở Phần D, em dùng yêu cầu `insert_lag_p99_s ≤ 2 s` để đánh giá thời gian đưa hồ sơ vừa xác nhận vào bộ nhớ. Khi vận hành, em sẽ theo dõi thêm catch tại FPR cố định theo tuần trên các giao dịch đã có nhãn. [fraud.csv, dòng 2](../results/fraud.csv) · [Đề lab, mục B3 và D](../docs/LAB.md)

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
