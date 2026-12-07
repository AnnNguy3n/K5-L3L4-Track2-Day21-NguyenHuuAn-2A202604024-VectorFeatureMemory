# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Hữu An · MSSV: 2A202604024 · Mã học viên: `hv2A202604024`

Máy đo: Apple M1 Max, 10 lõi CPU, RAM 64 GB, macOS 15.8.3, `compose.yaml`.

Các số đo dẫn đến tệp và dòng hoặc tham số tương ứng trong `results/`.

## Phần A: ngân sách SLO

**A1.** Em chia ngân sách cho luồng duyệt thẻ như sau. Tra vector nhận p99 ≤ 25 ms. Ở 32 client, p99 của lượt ramp là 34,06 ms dù trung bình chỉ 10,78 ms. Theo dõi p99 giúp em phát hiện các lượt tra chậm vượt ngân sách. [ramp.csv, dòng 7](../results/ramp.csv)

| Bước | Ngân sách ước lượng | Lý do |
|---|---:|---|
| Mạng và gateway | 15 ms | Nhận, định tuyến và trả phản hồi |
| Đọc dữ liệu, chuẩn bị feature | 15 ms | Lấy đầu vào có sẵn trước khi duyệt |
| Rule engine | 10 ms | Kiểm hạn mức và quy tắc nghiệp vụ |
| Tra vector | 25 ms | Tìm giao dịch tương tự |
| Chấm điểm và quyết định | 20 ms | Chạy mô hình và tổng hợp tín hiệu |
| Ghi log đồng bộ | 5 ms | Ghi phần cần xác nhận trước phản hồi |
| Dự phòng | 10 ms | Bù dao động mạng và hàng đợi |
| **Tổng** | **100 ms** | |

**A2.** Exact trên PaySim ở một client đạt **p50 7,965 ms**, **p99 10,109 ms**. Với khoảng 70.000 dòng, exact còn trong ngân sách. Nếu chi phí quét tăng tuyến tính khi giữ nguyên phần cứng và số chiều, ngưỡng ước lượng cần ANN là `70.000 × 25 / 10,109 ≈ 173.000` dòng. [fraud.csv, dòng 2](../results/fraud.csv)

**A3.** Đầu gối ở **8 client**. Từ 8 lên 16 client, QPS tăng từ 3.106,1 lên 3.197,3, nhưng p99 tăng từ 5,48 lên 12,40 ms và CPU đã dùng 3,90 lõi. Theo Little, `QPS × mean_ms / 1.000` lần lượt là 4,01 và 7,98 ở 4 và 8 client, sát số client. Ở điểm 8 client có p99 5,48 ms, một lượt tra trên mỗi giao dịch cho `ceil(2.000 / 3.106,1) = 1` replica cho tải đọc. [ramp.csv, dòng 4–6](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Em chọn giá trị tham số tìm kiếm thấp nhất đạt recall ≥ 0,90 và không lỗi ở 8 client. Cả ba dùng `--opt` mặc định. RAM là số đo container. Dung lượng PostgreSQL tính riêng index, Qdrant tính cả collection và thời gian build của Qdrant là thời gian chờ sẵn sàng sau khi nạp. [sweep.csv, dòng 3, 14, 19](../results/sweep.csv) · [state.json](../results/state.json)

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall@10 | QPS |
|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | 62,6 | 371,1 | 880,1 | `ef_search=20` | 0,9037 | 3.942,5 |
| `pg-vchordrq` | 10,4 | 394,4 | 895,2 | `probes=10` | 0,9081 | 2.567,2 |
| `qd-int8` | 4,0 | 1.614,0 | 999,4 | `ef=32` | 0,9120 | 6.291,0 |

VectorChord build nhanh gấp **6,0 lần** nhờ phân cụm và mã hoá RaBitQ thay cho dựng đồ thị HNSW. Ở hai điểm đạt ngưỡng trong bảng, VectorChord giảm **34,9% QPS** và tăng **23,3 MB** dung lượng index. Khi tăng `probes`, số cụm cần xét tăng, recall tăng và QPS giảm. `halfvec` có thể giảm lượng dữ liệu phải đọc khi truy vấn bị giới hạn bởi băng thông RAM. [sweep.csv, dòng 3, 13–14](../results/sweep.csv)

![Đường Pareto recall–QPS trên Cohere ở 8 client](../results/pareto.png)

**B2.** Ba lượt lặp ở `pg-hnsw ef_search=80` đạt 1.988,4, 1.978,9 và 1.990,0 QPS, cùng recall **0,9785**. Biên độ **11,1 QPS** (0,56% trung vị) lên tới **255,5 QPS** nếu tính cả lượt sweep đầu. Nếu chênh lệch giữa hai cấu hình cùng cỡ dao động này, em sẽ đo lặp cả hai và kiểm xem khoảng kết quả có tách nhau không. [sweep.csv, dòng 5 và 8–10](../results/sweep.csv)

**B3.** Kết quả PaySim ở một client. HNSW dùng `ef_construction=64` khi `m=16` và `16` khi `m=4`. `ef` trong bảng là `ef_search`. Mỗi chỉ số HNSW là trung vị ba lần build.

| Index và tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) | Dòng CSV |
|---|---:|---:|---:|---:|---:|---|
| Exact | 1,0000 | 1,0000 | 89,15% | 0,9796 | 10,109 | [2](../results/fraud.csv) |
| HNSW `m=16, ef=5` | 0,4810 | 0,5005 | 87,54% | 0,9652 | 0,769 | [4, 13, 22](../results/fraud.csv) |
| HNSW `m=16, ef=40` | 0,9665 | 1,0000 | 88,49% | 0,9779 | 0,961 | [7, 16, 25](../results/fraud.csv) |
| HNSW `m=4, ef=5` | 0,4518 | 0,5006 | 86,41% | 0,9611 | 0,844 | [9, 18, 27](../results/fraud.csv) |
| HNSW `m=4, ef=40` | 0,8641 | 1,0000 | 88,36% | 0,9774 | 0,794 | [12, 21, 30](../results/fraud.csv) |
| IVFFlat `lists=265, probes=1` | 0,8749 | 0,9992 | 88,71% | 0,9776 | 1,082 | [31](../results/fraud.csv) |
| IVFFlat `lists=265, probes=8` | 1,0000 | 1,0000 | 89,15% | 0,9796 | 1,736 | [34](../results/fraud.csv) |

- **B3a.** `ef_search=5` cung cấp quá ít ứng viên cho `k=10`, nên HNSW trả khoảng nửa số hàng mà không phát sinh exception. IVFFlat ở `probes=1` cũng có fill hơi dưới 1 do chỉ xét một cụm. Em theo dõi tỷ lệ truy vấn trả dưới `k`.
- **B3b.** So với exact, `m=16, ef=5` giảm **51,90 điểm phần trăm recall** và **1,61 điểm phần trăm catch**. Với `m=4, ef=40`, hai mức giảm là **13,59** và **0,79**. Ở cùng `ef=40`, khoảng recall của hai thiết lập `m` tách nhau (95,80–97,05% và 84,43–88,91%) nhưng khoảng catch chồng nhau (88,02–89,02% và 87,69–88,47%). Điểm gian lận đặt trọng số cao cho hàng xóm gần, nên mất hàng xa có thể ảnh hưởng ít đến catch. Em đặt ngưỡng cho cả recall và catch tại FPR cố định. [Cách tính điểm](../vlab/bank.py#L225)
- **B3c.** IVFFlat `probes=8` hạ p99 từ **10,109 xuống 1,736 ms** và giữ catch trong phép đo này. Khi ngoại suy tuyến tính lên 100 triệu hàng, exact mất khoảng **14,4 s**, nên lợi ích của ANN tăng theo quy mô.
- **B3d.** Khi mẫu gian lận thay đổi theo tuần, bộ nhớ cũ có thể thiếu hàng xóm mang mẫu mới. Em theo dõi catch theo tuần ở FPR cố định và đo độ trễ đưa ca vừa xác nhận vào bộ nhớ. Hai phép kiểm bổ sung cho ngưỡng insert lag **2 s** của Phần D. [Đề lab](../docs/LAB.md)

## Phần C: lọc theo chi nhánh và RLS

Mỗi ô ghi **fill / recall@10 / p99 (ms)**. Cột plan ghi lần lượt cho CN 1, 18 và 95. B-tree là `btree bitmap + sort`. [branch.csv, dòng 2–22](../results/branch.csv)

| Chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) | `foreign_rows` | Plan |
|---|---|---|---|---|---|
| `post-filter` | 0,392 / 0,3753 / 0,749 | 0,046 / 0,0447 / 0,719 | 1,000 / 1,0000 / 1,173 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `iterative-strict` | 1,000 / 0,9263 / 1,070 | 1,000 / 0,9037 / 8,387 | 1,000 / 1,0000 / 1,055 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `iterative-relaxed` | 1,000 / 0,9293 / 1,906 | 1,000 / 0,9300 / 4,317 | 1,000 / 1,0000 / 0,923 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `exact-btree` | 1,000 / 1,0000 / 7,106 | 1,000 / 1,0000 / 1,532 | 1,000 / 1,0000 / 0,912 | 0 / 0 / 0 | B-tree / B-tree / B-tree |
| `rls` | 0,392 / 0,3753 / 2,637 | 0,046 / 0,0447 / 3,704 | 1,000 / 1,0000 / 3,171 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `rls-iterative` | 1,000 / 0,9263 / 4,235 | 1,000 / 0,9037 / 9,653 | 1,000 / 1,0000 / 2,446 | 0 / 0 / 0 | HNSW / HNSW / B-tree |
| `qdrant` | 1,000 / 1,0000 / 4,842 | 1,000 / 1,0000 / 2,204 | 1,000 / 1,0000 / 1,247 | 0 / 0 / 0 | HNSW có lọc / payload exact / payload exact |

**C1.** `40 × tỷ lệ chi nhánh / 10` cho fill ước lượng **0,3912**, **0,0416**, **0,0080** nếu lọc sau HNSW. Hai chi nhánh đầu gần số đo post-filter và RLS. CN 95 đạt fill 1 vì planner dùng B-tree. Ở CN 18, fill **0,046** nghĩa là trung bình **0,46 hàng/lượt**, nên ít nhất khoảng **54% lượt** trả rỗng dù không rò dòng nào. [branch.csv, dòng 2, 6, 9, 13, 16 và 20](../results/branch.csv)

**C2.** CN 95 dùng B-tree lọc trước rồi tính khoảng cách trên cả tập, nên recall bằng 1. Em ưu tiên exact với tập nhỏ đã đo (**358–1.864 hàng**). Ở CN 1 (**17.605 hàng**), exact-btree tốn p99 **7,106 ms**. Có thể dùng HNSW iterative dưới RLS nếu cần p99 thấp hơn và chấp nhận recall **0,9263**. [branch.csv, dòng 5, 7–8, 12, 15 và 19–22](../results/branch.csv)

**C3.** Ở CN 18, strict giữ thứ tự, còn relaxed đạt recall **0,9300** so với **0,9037** và p99 **4,317 ms** so với **8,387 ms**. Ở CN 1, relaxed lại có p99 cao hơn, nên cần đo lặp. Với relaxed, em dùng CTE `MATERIALIZED` rồi `ORDER BY d + 0` để tránh hiển thị hàng xa trước hàng gần. [branch.csv, dòng 3–4 và 10–11](../results/branch.csv) · [Truy vấn lab](../vlab/txstore.py#L144)

**C4.** Cả tám kết quả khớp kỳ vọng, gồm bốn tình huống chủ đích trả dòng ngoài chi nhánh. [Kết quả leak](../results/leak-20261207-173238.json)

| Phép thử | Số dòng thấy / sai chi nhánh | Ý nghĩa, cách sửa và kiểm thử CI |
|---|---|---|
| `analyst`, ngữ cảnh trong transaction | 1.864 / 0 | Policy giới hạn đúng chi nhánh. |
| `analyst`, thiếu ngữ cảnh | 0 / 0 | Policy đóng quyền đọc. |
| Pool giữ ngữ cảnh cũ | 17.605 / 17.605 | Đặt ngữ cảnh theo transaction. CI dùng pool một kết nối, lần lượt gọi A, thiếu ngữ cảnh rồi B và kiểm phạm vi từng kết quả. |
| View thuộc superuser | 180.000 / 178.136 | Dùng `security_invoker=true`. CI gọi view bằng role A và so tập ID với tập A dự kiến. |
| View theo quyền người gọi | 1.864 / 0 | RLS áp theo role ứng dụng. |
| Hàm `SECURITY DEFINER` | 10 / 8 | Dùng `SECURITY INVOKER` và thu hồi quyền gọi hàm cũ. CI kiểm top-k có hàng hợp lệ và chỉ chứa hàng của A. |
| Hàm `SECURITY INVOKER` | 2 / 0 | Giữ phạm vi chi nhánh nhưng trả thiếu `k`. |
| ETL có `BYPASSRLS` | 180.000 / 178.136 | Tách và audit role ETL. CI kiểm ứng dụng không có superuser, `BYPASSRLS` hoặc quyền kế thừa hay chuyển sang role đặc quyền. |

**C5.** Qdrant quét payload exact cho CN 18 và 95, dưới ngưỡng khoảng **2.560 vector**, còn CN 1 dùng HNSW có lọc. Em đặt Qdrant sau gateway lấy `branch_id` từ quyền đã xác thực, luôn thêm vào `must` và từ chối nếu thiếu quyền. Chỉ gateway có đường mạng và quyền truy cập. Chi phí là thêm một chặng và phải vận hành, kiểm thử mọi đường vào. [branch.csv, dòng 8, 15 và 22](../results/branch.csv) · [Nhãn plan của lab](../vlab/txstore.py#L319)

## Phần D: cuộc đua giờ cao điểm

Em chọn `qd-int8` build mặc định, `ef=64`, mã `hv2A202604024`. Lượt chính thức đạt **5.956,2 QPS**, qua cả sáu điều kiện ở 16 client trong 60 giây. JSON ghi **2.995/3.000** hồ sơ đã thêm và **239/240** khách đã xoá, tương ứng **656** hồ sơ. [leaderboard.csv, dòng 2](../results/leaderboard.csv) · [JSON lượt đua](../results/race-hv2A202604024-qd-int8-20261207-175224.json) · [race-attempts.csv, dòng 2](../results/race-attempts.csv)

| Chỉ số | Kết quả | Ngưỡng |
|---|---:|---:|
| Recall@10 sau lượt đua | 0,9537 | ≥ 0,90 |
| p99 truy vấn | 5,51 ms | ≤ 25 ms |
| Insert lag p99 | 0,090 s | ≤ 2 s |
| Ghost hit / lỗi | 0 / 0 | 0 / 0 |
| Write ratio | 0,996 | ≥ 0,95 |
| Erasure lag p99 | 0,065 s | Chỉ số theo dõi |

1. Em dượt ở 16 client vì khi tăng từ 8 lên 16, p99 HNSW tăng từ **5,48 lên 12,40 ms** dù QPS chỉ tăng **2,9%**. [ramp.csv, dòng 5–6](../results/ramp.csv)
2. Em chọn thử INT8 vì ở recall khoảng **0,95**, Qdrant đạt **5.917,6 QPS**, cao hơn điểm HNSW **2.674,4 QPS**. [sweep.csv, dòng 4 và 20](../results/sweep.csv)
3. Em tăng `ef` từ 32 lên 64 để có biên recall tốt hơn (**0,9120 lên 0,9541**) và chấp nhận giảm QPS. [sweep.csv, dòng 19–20](../results/sweep.csv)
4. Vì các lượt đo HNSW dao động **1.734,5–1.990,0 QPS**, em kiểm lại Qdrant dưới tải ghi và xoá, thu p99 **5,97 ms** và recall **0,9554** trước khi đua. [sweep.csv, dòng 5 và 8–10](../results/sweep.csv) · [JSON lượt dượt](../results/churn-qd-int8-20261207-174825.json)
5. Kết quả fill **1,000** và **0** dòng sai chi nhánh ở CN 18 giúp em giữ Qdrant trong các ứng viên cho lượt đua. [branch.csv, dòng 15](../results/branch.csv)

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất.** Em chọn thí điểm pgvector trên PostgreSQL sẵn có, dùng HNSW `m=16`, `ef_construction=64`, `ef_search=40`. Cách này tận dụng RLS, sao lưu và nhật ký của PostgreSQL.

**Số đo.** Trên Cohere ở 8 client, HNSW đạt **2.674,4 QPS**, p99 **8,03 ms** và recall@10 **0,9553**. `qd-int8 ef=64` đạt **5.917,6 QPS** ở recall **0,9541** trong cùng sweep. Trên PaySim, HNSW đạt **88,49% catch tại FPR 1%**, lấy trung vị ba lần build. Ở chi nhánh 18 (1,04%), quét tiếp HNSW dưới RLS đưa fill từ **0,046 lên 1,000**, p99 **9,653 ms** và `foreign_rows=0`. [sweep.csv, dòng 4 và 20](../results/sweep.csv) · [fraud.csv, dòng 7, 16 và 25](../results/fraud.csv) · [branch.csv, dòng 13–14](../results/branch.csv)

**Cô lập chi nhánh.** Ứng dụng lấy `branch_id` từ quyền đã xác thực, đặt trong transaction và dùng role `NOBYPASSRLS`. Thiếu quyền chi nhánh thì từ chối tra cứu. Phần C4 ghi nhận rò dữ liệu qua pool giữ ngữ cảnh cũ, view thuộc superuser, hàm `SECURITY DEFINER` và role ETL có `BYPASSRLS`. Em dùng quyền người gọi cho view và hàm, tách role ETL khỏi ứng dụng. RLS vẫn có thể trả sai chi nhánh nếu ứng dụng gán nhầm quyền, nên em kiểm thử cả ánh xạ danh tính, `foreign_rows` và fill. [Kết quả C4](../results/leak-20261207-173238.json)

**Dữ liệu nhạy cảm và quyền xoá.** Vector còn liên kết được với khách qua bảng lineage, nên em xử lý như dữ liệu cá nhân nhạy cảm theo Điều 2 khoản 1 Luật 91/2025/QH15 và Điều 4 khoản 1 điểm k, khoản 2 NĐ 356/2025/NĐ-CP. Theo Điều 4 khoản 1 điểm d và Điều 14 Luật 91, em xác minh yêu cầu, tra `customer_id` để gỡ toàn bộ vector đủ điều kiện khỏi index phục vụ, bản sao và cache, rồi đối soát và phản hồi. Điều 5 khoản 4 NĐ 356 quy định phản hồi trong **2 ngày làm việc** và thực hiện trong **20 ngày** với yêu cầu đúng thủ tục, hoặc **30 ngày** nếu cần bên xử lý hay bên thứ ba thực hiện. [Luật 91/2025/QH15](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm) · [NĐ 356/2025/NĐ-CP](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm)

Race Qdrant đo `erasure_lag_p99_s` **0,065 s** từ lúc tác vụ mô phỏng đến hạn đến khi engine xác nhận. Em dự kiến nút thắt của mốc 20 ngày là xác minh, xét căn cứ lưu giữ và xử lý các bản sao. `VACUUM` thu hồi chỗ để tái sử dụng, còn optimizer Qdrant dọn điểm đã đánh dấu xoá khi xây lại segment. Việc này chưa chứng minh xoá an toàn theo Điều 14 khoản 3. Em giới hạn truy cập WAL và backup, huỷ bản sao theo thời hạn và áp lại lệnh xoá trước khi mở hệ thống phục hồi. Theo Điều 14 khoản 2, Điều 19 khoản 1 điểm đ Luật 91 và Điều 38 Luật Phòng, chống rửa tiền, em giữ hồ sơ bắt buộc trong kho tuân thủ tách quyền, thông báo lý do giữ theo Điều 14 khoản 5 và gỡ vector khỏi index phục vụ. Vector chỉ lưu trong kho đó nếu cũng thuộc diện bắt buộc. [leaderboard.csv, dòng 2](../results/leaderboard.csv) · [Luật Phòng, chống rửa tiền hợp nhất](https://congbao.chinhphu.vn/van-ban/van-ban-hop-nhat-so-159-2026-vbhn-lq-vpqh-470656.htm)

**Vận hành.** Em áp dụng cấp độ 3 cho luồng duyệt thẻ 24/7 không chấp nhận dừng ngoài kế hoạch, giả định hệ thống chưa thuộc cấp cao hơn (TT 09/2020/TT-NHNN, Điều 5 khoản 4 điểm c và khoản 7). Em xếp vector là thông tin cá nhân và quản lý như thông tin bí mật hạn chế tiếp cận, chọn mã hoá đĩa và bản sao lưu (Điều 4 khoản 3–4, Điều 8 khoản 3–4). Dữ liệu được tự động sao lưu trong 24 giờ, bản sao cất tách chậm nhất ngày làm việc kế tiếp và thử phục hồi hằng năm (Điều 22). Log tập trung giữ trực tuyến tối thiểu 3 tháng và sao lưu tối thiểu 1 năm (Điều 26). Tài khoản dịch vụ có người phụ trách và quyền theo mục đích. Quyền quản trị được phê duyệt, giám sát, giới hạn thời gian và dùng qua máy trung gian (Điều 28 khoản 1 điểm c–d). Nếu thêm Qdrant, em bổ sung kiểm thử phân quyền qua gateway, giám sát, sao lưu, diễn tập khôi phục và đối soát xoá. [TT 09/2020/TT-NHNN](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm)

**Rollback và giới hạn.** Nếu catch tại FPR 1% giảm dưới ngưỡng chấp nhận, em dùng cờ cấu hình để chuyển về đường truy vấn cũ đã được cập nhật cả lệnh ghi và xoá. Mục tiêu diễn tập là **≤ 5 phút** từ quyết định chuyển đến khi xác nhận p99 và fill ổn định. Lab chưa đo thời gian này. PaySim là mô phỏng, Cohere chỉ đại diện cho độ khó truy xuất, tải closed loop có thể đánh giá thấp đuôi độ trễ và khoảng 100K vector nằm gọn trong RAM. Em sẽ kiểm lại catch và p99 dưới tải thực tế trước khi mở rộng.

## Ghi chú dùng AI

Em dùng Codex để rà rubric, đối chiếu số đo, rút gọn Phần A–D và gợi ý, chỉnh sửa memo Phần E. Các bảng và số p99, QPS, recall, catch, fill, độ trễ ghi và xoá được đối chiếu với CSV và JSON từ các lượt đo của em trong `results/`.
