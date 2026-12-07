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

Mỗi ô kết quả ghi **fill / recall@10 / p99 (ms)**. Hai cột cuối lần lượt ghi kết quả cho chi nhánh 1, 18 và 95. `B-tree` là `btree bitmap + sort`. [branch.csv, dòng 2–22](../results/branch.csv)

| Chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) | `foreign_rows` | `plan` |
|---|---:|---:|---:|---:|---|
| `post-filter` | 0,392 / 0,3753 / 0,749 | 0,046 / 0,0447 / 0,719 | 1,000 / 1,0000 / 1,173 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `iterative-strict` | 1,000 / 0,9263 / 1,070 | 1,000 / 0,9037 / 8,387 | 1,000 / 1,0000 / 1,055 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `iterative-relaxed` | 1,000 / 0,9293 / 1,906 | 1,000 / 0,9300 / 4,317 | 1,000 / 1,0000 / 0,923 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `exact-btree` | 1,000 / 1,0000 / 7,106 | 1,000 / 1,0000 / 1,532 | 1,000 / 1,0000 / 0,912 | 0 / 0 / 0 | B-tree / B-tree / B-tree |
| `rls` | 0,392 / 0,3753 / 2,637 | 0,046 / 0,0447 / 3,704 | 1,000 / 1,0000 / 3,171 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `rls-iterative` | 1,000 / 0,9263 / 4,235 | 1,000 / 0,9037 / 9,653 | 1,000 / 1,0000 / 2,446 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `qdrant` | 1,000 / 1,0000 / 4,842 | 1,000 / 1,0000 / 2,204 | 1,000 / 1,0000 / 1,247 | 0 / 0 / 0 | HNSW có lọc / payload exact / payload exact |

**C1. Fill kỳ vọng và fill thực đo**

Với `ef=40` và `k=10`, em ước lượng số ứng viên qua lọc bằng `40 × share`, rồi chia cho `10` để tính fill. Phép tính giả sử tỷ lệ của chi nhánh trong tập ứng viên HNSW gần với tỷ lệ trong toàn bảng. Ở CN 1, `40 × 0,0978 / 10 = 0,3912`, sát fill **0,392** của cả `post-filter` và `rls`. Ở CN 18, `40 × 0,0104 / 10 = 0,0416`, gần số đo **0,046** của cả hai. Ở CN 95, phép tính cho **0,0080** nếu lọc sau HNSW. Planner thực tế dùng B-tree và cả hai chế độ đạt **1,000**. [branch.csv, dòng 2, 6, 9, 13, 16 và 20](../results/branch.csv)

Ở CN 18, `0,046 × 10 = 0,46` hàng mỗi truy vấn. Mỗi truy vấn có kết quả phải trả ít nhất một hàng, nên trung bình này hàm ý ít nhất khoảng **54%** lượt tra trả rỗng. Giao dịch viên có thể thường xuyên thấy danh sách trống dù chi nhánh có **1.864** hồ sơ. Hai chế độ vẫn ghi `foreign_rows=0`. Em sẽ kiểm đồng thời số dòng sai chi nhánh và độ đầy của kết quả trên dữ liệu đã biết có đủ `k` hàng hợp lệ. [branch.csv, dòng 9, 13 và 15](../results/branch.csv)

**C2. Đường truy vấn theo quy mô chi nhánh**

Ở CN 95, planner chọn `btree bitmap + sort` cho cả `post-filter` và `rls`. PostgreSQL lọc theo `branch_id`, tính khoảng cách L2 trên toàn bộ tập của chi nhánh rồi lấy các hàng gần nhất, nên recall đạt **1,0000**. `exact-btree` có p99 **0,912 ms** ở CN 95, **1,532 ms** ở CN 18 và **7,106 ms** ở CN 1. Ở CN 1, `rls-iterative` đạt p99 **4,235 ms**, trả đủ hàng và có recall **0,9263**. Em sẽ ưu tiên exact ở các quy mô nhỏ đã đo (**358–1.864 hàng**) để giữ recall. Ở quy mô **17.605 hàng** như CN 1, em sẽ dùng HNSW có iterative scan dưới RLS nếu cần giảm p99 và mức recall đo được đáp ứng yêu cầu. Em sẽ đo thêm các quy mô ở giữa trước khi đặt ngưỡng chuyển đường. [branch.csv, dòng 5, 7–8, 12, 15–22](../results/branch.csv)

**C3. Strict và relaxed**

Cả hai chế độ quét tiếp HNSW để bù ứng viên bị loại. `strict_order` giữ thứ tự khoảng cách, còn `relaxed_order` cho phép lệch thứ tự trong quá trình quét. Ở CN 1 và CN 18, cả hai đều trả đủ `k` hàng. Recall của strict và relaxed lần lượt là **0,9263 và 0,9293** ở CN 1, **0,9037 và 0,9300** ở CN 18. Trong lượt này, relaxed có p99 cao hơn ở CN 1 (**1,906 so với 1,070 ms**) và thấp hơn ở CN 18 (**4,317 so với 8,387 ms**). Hai chênh lệch đều dưới hai lần, nên em cần đo lặp trước khi kết luận về tốc độ. Ở CN 95, cả hai dùng B-tree, nên em dựa vào CN 1 và CN 18 để so hai kiểu quét HNSW. [branch.csv, dòng 3–4, 10–11 và 17–18](../results/branch.csv)

Lab gom các hàng từ relaxed vào CTE `MATERIALIZED` rồi sắp xếp ở ngoài bằng `ORDER BY d + 0` để buộc sắp lại theo khoảng cách. Nếu bỏ bước này, hàng hiển thị đầu tiên có thể xa hơn một hàng ở phía sau. Bước sắp xếp chỉ đổi thứ tự các hàng đã lấy được. [Truy vấn relaxed trong lab](../vlab/txstore.py#L144)

**C4. Kiểm tra cô lập chi nhánh và kiểm thử CI**

| Phép thử | Số dòng thấy | Dòng chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| `analyst`, ngữ cảnh trong transaction | 1.864 | 0 | Policy giới hạn kết quả trong chi nhánh được phép. |
| `analyst`, thiếu ngữ cảnh | 0 | 0 | Policy đóng quyền đọc khi thiếu chi nhánh. |
| Pool còn ngữ cảnh của request trước | 17.605 | 17.605 | Request sau thấy dữ liệu của chi nhánh trước. |
| View thuộc superuser | 180.000 | 178.136 | View dùng quyền của owner nên RLS không giới hạn kết quả. |
| View `security_invoker=true` | 1.864 | 0 | View áp RLS theo quyền của người gọi. |
| Hàm top-k `SECURITY DEFINER` | 10 | 8 | Quyền của owner làm phạm vi tìm kiếm mở ra toàn bảng. |
| Hàm top-k `SECURITY INVOKER` | 2 | 0 | Người gọi chỉ thấy hàng trong chi nhánh, và truy vấn này trả thiếu `k`. |
| Role ETL có `BYPASSRLS` | 180.000 | 178.136 | ETL có quyền đọc toàn bảng, nên cần tách và audit role này. |

Cả tám phép thử có `pass=true` vì việc có hay không có dòng ngoài chi nhánh khớp kỳ vọng của từng phép thử. Bốn cấu hình chủ đích kiểm tra đường lách đều trả dòng ngoài chi nhánh. [Kết quả leak, phép thử 1–8](../results/leak-20261207-173238.json)

| Đường lách | Cách sửa | Kiểm thử CI em đề xuất |
|---|---|---|
| Connection pool | Đặt ngữ cảnh từ danh tính đã xác thực trong phạm vi transaction. | Dùng pool một kết nối. Sau request của A, gửi request thiếu ngữ cảnh rồi gửi request của B. Kiểm request thiếu ngữ cảnh trả rỗng hoặc bị từ chối, còn request B thấy dữ liệu B và không có hàng A. |
| View | Đặt `security_invoker=true` cho view ứng dụng. | Nạp hàng mẫu ở A và B, truy vấn view dưới role ứng dụng của A rồi so tập ID với các hàng A dự kiến. |
| Hàm `SECURITY DEFINER` | Dùng `SECURITY INVOKER` cho hàm tra cứu và thu hồi quyền gọi hàm đặc quyền cũ. | Gọi hàm tra cứu bằng role ứng dụng trên dữ liệu mẫu có hàng của cả hai chi nhánh. Kiểm hàm trả ít nhất một hàng và mọi hàng đều thuộc chi nhánh được phép. |
| Role `BYPASSRLS` | Tách tài khoản ETL khỏi ứng dụng và audit quyền của role đặc quyền. | Kiểm `rolsuper=false` và `rolbypassrls=false` cho role ứng dụng. Kiểm cả quyền thành viên trực tiếp và gián tiếp để xác nhận ứng dụng không thể kế thừa hay chuyển sang role đặc quyền. |

**C5. Đường tìm kiếm và cô lập chi nhánh trên Qdrant**

Cột `plan` của lab suy ra đường tìm kiếm từ số điểm khớp và `full_scan_threshold` quy đổi khoảng **2.560 vector**. CN 18 có **1.864** điểm và CN 95 có **358** điểm, nên được gắn nhãn quét payload exact. CN 1 có **17.605** điểm, nên được gắn nhãn HNSW có lọc, một đường tìm kiếm xấp xỉ với recall đo được **1,0000** trong lượt này. Cách chia đường giống C2 ở chỗ quét chính xác có chi phí thấp khi bộ lọc giữ lại ít điểm, còn tập lớn có thể hưởng lợi từ việc duyệt đồ thị. [branch.csv, dòng 8, 15 và 22](../results/branch.csv) · [Cách lab tính nhãn `plan`](../vlab/txstore.py#L319)

Em sẽ đặt Qdrant sau một API gateway. Gateway xác thực danh tính, lấy `branch_id` từ quyền đã cấp và tự thêm điều kiện này vào `must` của mọi truy vấn. Gateway từ chối request thiếu ngữ cảnh chi nhánh và giữ điều kiện bắt buộc khi ghép với các filter do client gửi. Chỉ gateway có thông tin xác thực và đường mạng vào Qdrant. Cách này thêm một chặng vào luồng truy vấn và đòi hỏi vận hành, giám sát và kiểm thử gateway trên mọi đường truy cập.

## Phần D: cuộc đua giờ cao điểm

**Lượt em chọn.** Em nộp cấu hình `qd-int8` build mặc định (`opt=""`), `ef=64`, với mã `hv2A202604024`. Ở lượt đua chính thức đầu tiên, cấu hình đạt **5.956,2 QPS** ở 16 client trong 60 giây và vượt qua cả sáu điều kiện (`slo_met=True`). [leaderboard.csv, dòng 2](../results/leaderboard.csv) · [JSON lượt đua](../results/race-hv2A202604024-qd-int8-20261207-175224.json) · [race-attempts.csv, dòng 2](../results/race-attempts.csv)

| Chỉ số | Kết quả | Ngưỡng SLO |
|---|---:|---:|
| Recall@10 trên tập sống sau lượt đua | 0,9537 | ≥ 0,90 |
| p99 truy vấn | 5,51 ms | ≤ 25 ms |
| `insert_lag_p99_s` | 0,090 s | ≤ 2 s |
| Ghost hit | 0 | 0 |
| Lỗi | 0 | 0 |
| `write_ratio` | 0,996 | ≥ 0,95 |

`erasure_lag_p99_s` là **0,065 s**. Em ghi kịp **2.995/3.000** hồ sơ và xoá kịp toàn bộ **656** hồ sơ thuộc **239/240** khách. `write_ratio` lấy tỷ lệ thấp hơn trong hai tỷ lệ hoàn thành, nên ở lượt này giá trị đến từ tỷ lệ xoá theo khách. [leaderboard.csv, dòng 2](../results/leaderboard.csv) · [JSON lượt đua, mục `load`, `writes` và `checks`](../results/race-hv2A202604024-qd-int8-20261207-175224.json)

**Vì sao em chọn cấu hình này**

1. Ở Phần A, khi tăng `pg-hnsw` từ 8 lên 16 client, p99 tăng từ **5,48 lên 12,40 ms** trong khi QPS chỉ tăng khoảng **2,9%**, nên em dượt ở đúng 16 client để kiểm tra tác động của hàng đợi khi có ghi và xoá đồng thời. [ramp.csv, dòng 5–6](../results/ramp.csv)
2. Ở sweep 8 client, `qd-int8 ef=64` đạt **5.917,6 QPS** với recall **0,9541**, còn `pg-hnsw ef_search=40` đạt **2.674,4 QPS** với recall **0,9553**, nên em ưu tiên dượt Qdrant vì nó xử lý được nhiều truy vấn hơn ở mức recall gần nhau. [sweep.csv, dòng 4 và 20](../results/sweep.csv)
3. Em chọn `ef=64` để HNSW xét thêm ứng viên và tăng recall từ **0,9120 lên 0,9541** so với `ef=32`, chấp nhận giảm thông lượng từ **6.291,0 xuống 5.917,6 QPS** để có thêm khoảng đệm trên ngưỡng recall. [sweep.csv, dòng 19–20](../results/sweep.csv)
4. Cùng cấu hình `pg-hnsw ef_search=80` ở Phần B cho kết quả từ **1.734,5 đến 1.990,0 QPS**, nên trước khi đua em kiểm tra lại dưới tải ghi và xoá, nơi `qd-int8 ef=64` đạt recall **0,9554** và p99 **5,97 ms** trong lượt dượt. [sweep.csv, dòng 5 và 8–10](../results/sweep.csv) · [JSON lượt dượt](../results/churn-qd-int8-20261207-174825.json)
5. Phần C củng cố lựa chọn Qdrant cho luồng tra cứu theo chi nhánh vì tại chi nhánh khoảng 1%, quét theo payload trên **1.864** điểm trả đủ kết quả (`fill=1,000`) và ghi nhận **0** dòng sai chi nhánh. [branch.csv, dòng 15](../results/branch.csv)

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
