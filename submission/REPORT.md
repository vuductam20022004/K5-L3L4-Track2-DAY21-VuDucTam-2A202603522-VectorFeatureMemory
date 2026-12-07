# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Đức Tâm · MSSV: 2A202603522 · Mã học viên (`--team`): `2A202603522`

Máy đo: CPU `11th Gen Intel(R) Core(TM) i5-11400H @ 2.70GHz`, số lõi `12`, RAM `16 GB` (`15.7 GB` khả dụng), hệ điều hành `Windows 11`, compose dùng: `compose.yaml` (Postgres 18 + pgvector 0.8.2 + VectorChord 1.1.1 trên lõi 0–3, 3 GB RAM; Qdrant 1.20.3 trên lõi 4–7, 3 GB RAM).

Quy ước: mọi con số đều trích trực tiếp từ thư mục `results/` kèm đường dẫn tệp và dòng/tham số tương ứng.

---

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms cho toàn luồng phê duyệt thẻ:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng, TLS, API Gateway & xác thực | 10–15 | Round-trip từ mạng thanh toán/switch tới hệ thống lõi và kiểm tra token. |
| Trích xuất đặc trưng tiền chuẩn chi (feature) | 5–10 | Tính biến đổi trên dữ liệu giao dịch đầu vào + trạng thái tài khoản có sẵn trước chuẩn chi. |
| Rule engine (chặn cứng: thẻ mất, hạn mức) | 10–15 | Đánh giá tập luật tất định trong bộ nhớ/cache. |
| **Tra vector** | **≤ 25 (p99)** | Phần ngân sách còn lại đủ để tra ANN (kèm fallback nếu cần) mà vẫn giữ tổng luồng ≤ 100 ms. |
| Mô hình chấm điểm gian lận & kết hợp | 10–15 | Kết hợp điểm hàng xóm gần nhất với các feature khác (GBDT/NN). |
| Ghi log audit & trả phản hồi | 5–10 | Ghi vết chuẩn chi và đẩy phản hồi về cổng thanh toán (tổng cộng ~65–90 ms, còn ~10–35 ms dự phòng). |

Vì sao SLO đặt trên **p99** chứ không phải trung bình: trung bình che khuất đuôi phân phối khi hàng đợi tăng hoặc gặp garbage collection/I/O. Ở 2 000 TPS, nếu chỉ dùng trung bình (ví dụ 7 ms) trong khi p99 vọt lên 108 ms (`results/ramp.csv`, dòng 8), hàng chục giao dịch mỗi giây vượt ngân sách 100 ms và bị rớt sang giám sát bất đồng bộ — gian lận lọt qua trước khi bị chặn. Đặt SLO trên p99 bảo đảm tối thiểu 99% giao dịch hoàn tất bước tra vector trong ≤ 25 ms ngay cả ở giờ cao điểm.

**A2.** Kết quả exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`, 70 119 dòng × 10 chiều, 1 client): **`p50 = 12.158 ms`**, **`p99 = 21.597 ms`**.
- Ở quy mô 70 119 × 10 và 1 client, exact kNN vừa chạm sát trần 25 ms (`21.597 ms`). Tuy nhiên nếu tăng tải đồng thời (ví dụ 8–16 client) hoặc tăng số chiều/số dòng, độ trễ sẽ vượt 25 ms ngay lập tức, nên thực tế vẫn cần ANN.
- Vì exact kNN tốn chi phí tuyến tính $O(N \cdot d)$ về tính toán và băng thông bộ nhớ, với dữ liệu 10 chiều trên 1 lõi CPU hiện tốn ~21.6 ms cho 70K dòng; khi quy mô vượt **~100 000–150 000 dòng** (với 10 chiều) hoặc khi dùng vector embedding dày hơn (ví dụ 768 chiều, gấp 76,8 lần số phép nhân cộng — chỉ vài nghìn dòng đã vượt 25 ms), bắt buộc phải dùng ANN.

**A3.** Đầu gối trong `results/ramp.csv` (dòng 2–8) và `results/ramp.png` (`pg-hnsw`, `ef_search=40`):
- Từ `conc=1` đến `conc=16`, QPS tăng từ `411.2` → `814.9` → `1544.4` → `1821.1` → **`2211.0`** (`p99_ms = 21.45 ms ≤ 25 ms`, `server_cores = 3.91`). Từ `conc=16` lên `32`, `server_cores` bão hòa ở `3.92` (trần 4 lõi của container), QPS không tăng (`2193.2`) trong khi `p99_ms` nhảy gấp đôi lên **`44.42 ms`** (và `108.05 ms` ở `conc=64`). Vậy **đầu gối nằm tại `conc = 16`**.
- Kiểm định định luật Little ($L = X \cdot R$): cột `littles_L` khớp gần tuyệt đối với `conc` ở mọi mức: `1.0` (`conc=1`), `2.0` (`2`), `4.0` (`4`), `7.99` (`8`), `16.01` (`16`), `32.02` (`32`), `64.1` (`64`).
- Số replica cho **2 000 TPS** giờ cao điểm: tại đầu gối (`conc=16`), 1 replica đạt `2211.0 QPS` với `p99 = 21.45 ms`, nhưng đã sử dụng `3.91 / 4.0` lõi (~98% CPU). Nếu giữ mức sử dụng an toàn ≤ 70–80% để tránh hàng đợi vọt quá 25 ms khi có nhiễu (tương đương ~1 550–1 750 QPS bền vững mỗi replica, gần mức `conc=8` là `1821.1 QPS` với `p99 = 14.11 ms`), cần **2 replica chạy tải** + **1 replica dự phòng (N+1)** = **3 replica**.

---

## Phần B: index và đánh đổi

**B1.** Bảng 4 cấu hình trên Cohere 100K (`results/sweep.csv`, `conc=8`), kèm `results/pareto.png`:

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS | Nguồn |
|---|---|---:|---:|---:|---|---:|---:|---|
| `pg-hnsw` | *(mặc định)* | 72.8 | 371.1 | 891.5 | `ef_search=20` | 0.9053 | 2882.4 | `sweep.csv` L3 |
| `pg-vchordrq` | *(mặc định)* | 11.6 | 394.4 | 906.6 | `probes=10` | 0.9036 | 1123.6 | `sweep.csv` L11 |
| `pg-halfvec` | *(mặc định)* | 63.9 | 185.6 | 910.4 | `ef_search=40` *(tại 20: `0.8997`)* | 0.9522 | 2460.5 | `sweep.csv` L17 |
| `qd-int8` | *(mặc định)* | 9.2 | 954.0 | 563.6 | `ef=32` | 0.9061 | 2527.1 | `sweep.csv` L22 |

- **VectorChord (`pg-vchordrq`) so với HNSW (`pg-hnsw`):** `pg-vchordrq` build trong `11.6 s`, nhanh hơn `pg-hnsw` (`72.8 s`) khoảng **6.28 lần** do dùng phân cụm IVF + lượng tử hóa RaBitQ thay vì chèn từng đỉnh vào đồ thị nhiều tầng. Đổi lại ở vùng `recall ≥ 0,90`, QPS giảm còn `1123.6` (`p99 = 22.91 ms`, `sweep.csv` L11) so với `2882.4 QPS` (`p99 = 9.09 ms`, `sweep.csv` L3) của `pg-hnsw` vì phải quét nhiều cụm (`probes=10`) và chấm lại ứng viên.
- **`pg-halfvec`:** nén vector từ float32 sang float16 giúp dung lượng index giảm đúng **50%** (`185.6 MB` so với `371.1 MB` của `pg-hnsw`). QPS tăng (ví dụ tại cùng `ef_search=40`, `pg-halfvec` đạt **`2460.5 QPS`**, `p99 = 7.19 ms`, L17 so với `1949.6 QPS`, `p99 = 12.13 ms` của `pg-hnsw`, L4) vì dữ liệu mỗi vector nhỏ hơn một nửa, giảm áp lực băng thông RAM và tăng tỷ lệ trúng cache L2/L3 khi duyệt đồ thị HNSW.

**B2.** Ba lần chạy lại cùng một điểm (`qd-int8`, `ef=64`, `results/sweep.csv` dòng 23, 26, 27):
- Lần 1 (L23): `QPS = 2247.1`, `recall = 0.9518` (`p99 = 13.13 ms`)
- Lần 2 (L26): `QPS = 2163.0`, `recall = 0.9518` (`p99 = 12.03 ms`)
- Lần 3 (L27): `QPS = 2338.5`, `recall = 0.9518` (`p99 = 10.40 ms`)
- Dao động: `recall` cố định ở `0.9518` (do đồ thị tĩnh), còn QPS dao động từ `2163.0` đến `2338.5` (biên độ `175.5 QPS`, khoảng **±4% / ~7.8%** quanh trung bình `2249.5 QPS`). Vì vậy chỉ nên xem chênh lệch giữa hai cấu hình là **đáng tin khi khác biệt QPS ≥ 10–15%** (cao hơn nhiễu đo).

**B3.** Bảng PaySim (`results/fraud.csv`, dòng 2–25):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) | Nguồn |
|---|---|---:|---:|---:|---:|---:|---|
| `none` | `exact` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 21.597 | `fraud.csv` L2 |
| `hnsw` (`m=16,ef_c=64`, lần 1) | `ef_search=5` | 0.4880 | 0.5006 | 0.8756 | 0.9646 | 1.344 | `fraud.csv` L3 |
| `hnsw` (`m=16,ef_c=64`, lần 1) | `ef_search=10` / `40` / `100` | 0.9668 / 0.9716 / 0.9734 | 1.0000 | 0.8714 / 0.8772 / 0.8794 | 0.9764–0.9773 | 3.872 / 1.587 / 1.802 | `fraud.csv` L4, L6, L7 |
| `hnsw` (`m=16,ef_c=64`, lần 2) | `ef_search=5` | 0.4877 | 0.5006 | 0.8836 | 0.9685 | 1.898 | `fraud.csv` L8 |
| `hnsw` (`m=16,ef_c=64`, lần 2) | `ef_search=10` / `40` / `100` | 0.9540 / 0.9600 / 0.9635 | 1.0000 | 0.8836 / 0.8909 / 0.8922 | 0.9791–0.9797 | 1.975 / 1.608 / 1.748 | `fraud.csv` L9, L11, L12 |
| `hnsw` (`m=4,ef_c=16`, lần 1) | `ef_search=5` / `10` / `40` | 0.4635 / 0.8800 / 0.9014 | 0.5006 / 1.0000 / 1.0000 | 0.8829 / 0.8833 / 0.8858 | 0.9668–0.9781 | 1.429 / 1.345 / 2.747 | `fraud.csv` L13, L14, L16 |
| `hnsw` (`m=4,ef_c=16`, lần 2) | `ef_search=5` / `10` / `40` | 0.4511 / 0.8711 / 0.8972 | 0.5006 / 1.0000 / 1.0000 | 0.8685 / 0.8802 / 0.8844 | 0.9600–0.9790 | 1.761 / 2.208 / 2.054 | `fraud.csv` L17, L18, L20 |
| `ivfflat` (`lists=265`) | `probes=1` / `4` / `32` | 0.8785 / 0.9985 / 1.0000 | 0.9999 / 1.0000 / 1.0000 | 0.8889 / 0.8909 / 0.8915 | 0.9778–0.9796 | 1.405 / 1.982 / 6.065 | `fraud.csv` L21, L23, L25 |

- **B3a.** Cấu hình có `fill < 1`: HNSW với `ef_search=5` (cả `m=16` và `m=4`, `fill = 0.5006`) và IVFFlat `probes=1` (`fill = 0.9999`). Nguyên nhân: pgvector HNSW chỉ giữ danh sách ứng viên tối đa bằng `ef_search` (5 < `k=10`), còn IVFFlat chỉ quét 1 cụm nếu cụm đó ít hơn `k` phần tử. Truy vấn **không phát sinh exception** mà âm thầm trả thiếu dòng; trong production phải theo dõi metric `result_fill_rate` (`avg(returned_rows / k)`) và cảnh báo khi `< 1.0`.
- **B3b.** Khi hạ `ef_search=5` (`m=16` lần 1), `recall` tụt mạnh từ `0.9734` xuống `0.4880` (-0.4854), nhưng `catch@1%` chỉ giảm nhẹ từ `0.8794` xuống `0.8756` (-0.0038). Ở `m=4` (`ef_search=40`), `recall` giảm còn `0.8972–0.9014` nhưng `catch@1%` đạt `0.8844–0.8858` — thậm chí mức lệch giữa 2 lần build ngẫu nhiên của `m=16` (`0.8772` vs `0.8909`, chênh `0.0137`) lớn hơn chênh lệch giữa `m=16` và `m=4`. Cơ chế: hàm chấm điểm dùng trọng số nghịch đảo khoảng cách `1/(d + 0.001)`, nên chỉ cần tìm đúng vài hàng xóm gần nhất (trùng mẫu rút cạn tài khoản/chuyển khoản bất thường) là đã quyết định điểm gian lận; 5 hàng xóm xa hơn ít ảnh hưởng. **Kết luận cho hội đồng:** đặt SLO kỹ thuật trên `recall@k` (và `fill = 1`) để bảo đảm chất lượng truy xuất ổn định, đồng thời theo dõi `catch@FPR` làm SLO nghiệp vụ đánh giá chất lượng mô hình thực tế.
- **B3c.** Dù exact trên 70K dòng (`21.597 ms`) vẫn dưới 25 ms cho 1 client, ANN (`1.587–1.608 ms` tại `ef_search=40`, nhanh hơn > 13 lần) mua được **biên trễ lớn để chịu tải đồng thời** và **khả năng mở rộng**. Ở quy mô **100 triệu giao dịch**, exact kNN tuyến tính (~1 400× lớn hơn 70K) sẽ tốn ~30 giây/truy vấn, hoàn toàn bất khả thi trong luồng 100 ms; chỉ ANN ($O(\log N)$ với HNSW) mới giữ được p99 vài ms.
- **B3d.** Thống kê từ `lab.py bank-prepare` cho thấy tỉ lệ gian lận theo tuần trong PaySim tăng mạnh từ tuần 0 (`0.00225`), tuần 1 (`0.00149`), tuần 2 (`0.00335`) lên tuần 3 (`0.01881`) và tuần 4 (`0.02815`). Nếu bộ nhớ vector chỉ chứa giao dịch cũ ("già" đi), các mẫu tấn công mới ở tuần 3–4 không có hàng xóm gần trong bộ nhớ → `catch@1%` sụt giảm dù `recall@k` trên tập cũ vẫn cao. Đây là lý do Phần D bắt buộc độ tươi **`insert_lag_p99_s ≤ 2 s`**.

---

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, dòng 2–22, 180 000 dòng, `k=10`, `ef=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| `1` (`9.78%`) | `post-filter` | 0.383 | 0.3617 | 1.560 | 0 | `HNSW index scan` |
| `1` (`9.78%`) | `iterative-strict` | 1.000 | 0.9063 | 10.330 | 0 | `HNSW index scan` |
| `1` (`9.78%`) | `iterative-relaxed` | 1.000 | 0.9147 | 2.975 | 0 | `HNSW index scan` |
| `1` (`9.78%`) | `exact-btree` | 1.000 | 1.0000 | 15.222 | 0 | `btree bitmap + sort` |
| `1` (`9.78%`) | `rls` | 0.383 | 0.3617 | 5.570 | 0 | `HNSW index scan` |
| `1` (`9.78%`) | `rls-iterative` | 1.000 | 0.9063 | 13.294 | 0 | `HNSW index scan` |
| `1` (`9.78%`) | `qdrant` | 1.000 | 1.0000 | 5.098 | 0 | `qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560` |
| `18` (`1.04%`) | `post-filter` | 0.045 | 0.0443 | 2.742 | 0 | `HNSW index scan` |
| `18` (`1.04%`) | `iterative-strict` | 1.000 | 0.8957 | 17.013 | 0 | `HNSW index scan` |
| `18` (`1.04%`) | `iterative-relaxed` | 1.000 | 0.9410 | 9.712 | 0 | `HNSW index scan` |
| `18` (`1.04%`) | `exact-btree` | 1.000 | 1.0000 | 3.282 | 0 | `btree bitmap + sort` |
| `18` (`1.04%`) | `rls` | 0.045 | 0.0443 | 6.410 | 0 | `HNSW index scan` |
| `18` (`1.04%`) | `rls-iterative` | 1.000 | 0.8957 | 17.106 | 0 | `HNSW index scan` |
| `18` (`1.04%`) | `qdrant` | 1.000 | 1.0000 | 8.907 | 0 | `qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560` |
| `95` (`0.20%`) | `post-filter` / `iterative-*` / `exact-btree` | 1.000 | 1.0000 | 1.512–2.456 | 0 | `btree bitmap + sort` |
| `95` (`0.20%`) | `rls` / `rls-iterative` | 1.000 | 1.0000 | 4.819–5.686 | 0 | `btree bitmap + sort` |
| `95` (`0.20%`) | `qdrant` | 1.000 | 1.0000 | 3.511 | 0 | `qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560` |

- **C1.** Fill kỳ vọng $\approx \min(1, \text{ef\_search} \times \text{tỉ lệ} / k)$: ở chi nhánh `1` (`9.78%`), $40 \times 0.0978 / 10 = 0.391$ (đo thực tế `0.383` cho cả `post-filter` và `rls`); ở chi nhánh `18` (`1.04%`), $40 \times 0.0104 / 10 = 0.0416$ (đo thực tế `0.045`); ở chi nhánh `95` (`0.20%`), planner không dùng HNSW nên đạt `1.0`. Giao dịch viên ở chi nhánh 1% sẽ thường xuyên thấy **0 hoặc chỉ 1 giao dịch tương tự** trên màn hình thay vì 10. Kiểm thử chỉ đếm `foreign_rows = 0` báo đạt cả khi hệ thống hỏng nặng về chất lượng (`fill = 0.045`, `recall = 0.0443`) hoặc khi fail-closed trả 0 dòng; bắt buộc phải assert thêm `fill = 1.0` và `recall ≥ 0.90`.
- **C2.** Ở chi nhánh nhỏ nhất `95` (~358 dòng), planner chọn **`btree bitmap + sort`**, cho `recall = 1.0000` và `p99 = 1.512–5.686 ms`. Ở chi nhánh `1` (`9.78%`, 17 605 dòng), `exact-btree` tốn **`15.222 ms`** (chậm hơn 5 lần so với `iterative-relaxed` là `2.975 ms`). **Luật chọn đường:** khi số dòng ước lượng của chi nhánh dưới ~2 000–3 000 dòng (tương đương ~1–1.5% bảng 180K) dùng B-tree + exact scan; lớn hơn thì dùng HNSW iterative scan.
- **C3.** `iterative-relaxed` đánh đổi độ chặt thứ tự quét bên trong để lấy tốc độ: ở chi nhánh `1` p99 giảm từ `10.330 ms` xuống `2.975 ms`, ở chi nhánh `18` giảm từ `17.013 ms` xuống `9.712 ms` (và recall đạt `0.9147` / `0.9410`). Bắt buộc bọc trong CTE `MATERIALIZED` và `ORDER BY d + 0` ở truy vấn ngoài vì bản `relaxed_order` có thể trả các hàng hơi lệch thứ tự khoảng cách; nếu quên sắp xếp lại (hoặc không có `+ 0` khiến Postgres 17+ tối ưu bỏ qua sort), danh sách top-k trả về sẽ sai thứ hạng.
- **C4.** Kết quả 8 phép thử `leak` (`results/leak-20261207-163137.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | Đường an toàn chuẩn xác. |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: không có ngữ cảnh → 0 dòng. |
| `pool: request trước SET (session), request sau quên` | 17605 | 17605 | Rò chéo chi nhánh do biến session bám trên connection. |
| `view của superuser (security_invoker=false)` | 180000 | 178136 | View chạy bằng quyền owner → bỏ qua RLS. |
| `view security_invoker=true` | 1864 | 0 | Đã sửa: view chạy theo quyền người gọi. |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy bằng quyền owner → trả top-k toàn ngân hàng. |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Đã sửa: dùng quyền người gọi (`INVOKER`). |
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho ETL, phải đưa vào danh sách audit. |

  Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):
  1. *Connection pool:* chỉ dùng `SET LOCAL` / `set_config(..., true)` trong transaction và cấu hình pool transaction-mode (`DISCARD ALL`). *CI test:* thực thi 2 request nối tiếp trên 1 connection, request 2 không đặt `app.branch_id`, assert `visible_rows == 0`.
  2. *View thường:* luôn tạo view với `WITH (security_invoker = true)`. *CI test:* quét mọi view trong `information_schema.views` và truy vấn dưới role `analyst`, assert `foreign_rows == 0`.
  3. *Hàm `SECURITY DEFINER`:* đổi sang `SECURITY INVOKER` (hoặc ép kiểm tra ngữ cảnh bên trong). *CI test:* truy vấn `pg_proc` kiểm tra không có hàm API nào đặt `prosecdef = true` và test gọi hàm dưới `analyst` assert `foreign_rows == 0`.
  4. *Role `BYPASSRLS`:* tách riêng role ETL khỏi role ứng dụng (`analyst` phải `NOBYPASSRLS`) và audit định kỳ. *CI test:* truy vấn `pg_roles WHERE rolbypassrls = true` và assert chỉ khớp allowlist ETL đã phê duyệt.
- **C5.** Trên Qdrant với `full_scan_threshold ~2560 vectors`, chi nhánh `1` (`17 605 > 2560`) dùng `filtered HNSW` (`p99 = 5.098 ms`), còn chi nhánh `18` (`1 864 < 2560`) và `95` (`358 < 2560`) dùng `payload-index scan (exact)` (`recall = 1.0`). Ngưỡng này tương đồng với luật chọn đường B-tree exact vs HNSW iterative đề xuất ở C2. Vì Qdrant không có RLS ở tầng DB, bắt buộc dùng **API Gateway / service trung gian** trích `branch_id` từ JWT đã ký và ép điều kiện `must` filter trước khi gửi request tới Qdrant; cái giá là thêm một lớp kiểm soát ứng dụng và rủi ro rò nếu một endpoint/script nội bộ gọi thẳng Qdrant bỏ qua gateway.

---

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 2) và `results/race-2A202603522-pg-halfvec-20261207-165530.json`:
- `team=2A202603522`, `engine=pg-halfvec`, `build=""` (mặc định), `params=ef_search=40`: **`qps = 1968.6`**, **`p99_ms = 24.06 ms`**, **`recall = 0.9539`**, **`ghosts = 0`**, **`slo_met = True`**, **`score = 1968.6`**.
- `insert_lag_p99_s`: **`1.116 s`** · `erasure_lag_p99_s`: **`1.124 s`** · `write_ratio`: **`0.996`** (2 990/3 000 inserts, 239/240 erasures).
- *(Ghi chú: lượt race #2 thử `ef_search=28` trong `results/leaderboard.csv` dòng 3 và `race-2A202603522-pg-halfvec-20261207-170818.json` đạt `1629.8 QPS`, `recall=0.9312` nhưng bị nhiễu CPU đầu lượt nên `p99_ms = 36.97 ms` trượt SLO; do đó giữ nguyên cấu hình `ef_search=40` trong `submission/race-config.json`.)*

Năm câu giải thích lựa chọn dựa trên số đo Phần A–C:
1. Từ Phần A3 (`results/ramp.csv`, dòng 6), máy đạt đầu gối tại `conc=16` với giới hạn `3.91/4.0` lõi CPU, nên chọn cấu hình có QPS cao và giảm áp lực băng thông RAM ở `conc=16` là yếu tố quyết định để giữ `p99 ≤ 25 ms`.
2. Từ Phần B1 (`results/sweep.csv`, dòng 4 và 17), `pg-halfvec` giảm một nửa dung lượng index (`185.6 MB` so với `371.1 MB` của `pg-hnsw`) và tăng QPS từ `1949.6` lên `2460.5` tại cùng `ef_search=40`, nên được chọn thay cho `pg-hnsw` float32.
3. Từ Phần B1 (`results/sweep.csv`, dòng 11) và các lượt dượt `churn`, `pg-vchordrq` cho QPS thấp hơn đáng kể (`1123.6` ở `probes=10`, và vượt `p99 > 27 ms` ở `conc=16` khi dượt `churn` với `probes=14/20`), nên bị loại cho đường đua giờ cao điểm.
4. Chọn `ef_search=40` thay vì `ef_search=20` (`recall = 0.8997`, `sweep.csv` dòng 16 — không đạt ngưỡng `0.90`) hay `ef_search=28` để có biên an toàn `recall = 0.9539` cao hẳn trên `0.90`, tránh rủi ro trượt recall khi giảng viên chạy lại trên máy khác (cộng thêm dao động ~8% ghi nhận ở B2).
5. Từ Phần C (`results/branch.csv` và `results/leak-20261207-163137.json`), chọn họ Postgres giúp tái sử dụng nguyên cơ chế cô lập chi nhánh bằng `FORCE ROW LEVEL SECURITY` + `SET LOCAL` + `hnsw.iterative_scan`, không phải vận hành thêm hệ thống thứ hai.

---

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector (`pg-halfvec`) trong PostgreSQL sẵn có**.

1. **Số đo:** Trên cấu hình chọn (`pg-halfvec`, `ef_search=40`), lượt đua giờ cao điểm đạt `1968.6 QPS`, `p99 = 24.06 ms` (≤ 25 ms), `recall@10 = 0.9539` (`race-2A202603522-pg-halfvec-20261207-165530.json`); trên PaySim `hnsw ef_search=40` (`fraud.csv`, L6/L11) đạt `catch@1% = 0.8772–0.8909`, `p99 = 1.587–1.608 ms`; trên lọc chi nhánh 1% (`branch.csv`, L10–L11), iterative scan khôi phục `fill = 1.000` (từ `0.045` của `post-filter`) với `recall = 0.8957–0.9410`.
2. **Cô lập chi nhánh:** Áp dụng `ENABLE ROW LEVEL SECURITY` + `FORCE ROW LEVEL SECURITY` với chính sách fail-closed (`branch_id = nullif(current_setting('app.branch_id', true), '')::int`), truy vấn qua role `analyst` (`NOBYPASSRLS`) và `SET LOCAL`. Đã kiểm thử 8 kịch bản (`leak-20261207-163137.json`), bao gồm 4 đường lách: connection pool session leak, view thường, hàm `SECURITY DEFINER`, và role `BYPASSRLS`. Rủi ro còn lại: lỗi cấu hình pool giữ trạng thái session hoặc lập trình viên vô tình tạo view/hàm thiếu `security_invoker=true` / `SECURITY INVOKER` nếu không có CI gate chặn trước khi deploy.
3. **Dữ liệu nhạy cảm và quyền xoá:** *(Lưu ý: Nghị định 13/2023/NĐ-CP đã hết hiệu lực từ 01/01/2026 theo Điều 42 NĐ 356/2025/NĐ-CP.)* Theo **Nghị định 356/2025/NĐ-CP** (Điều 4 khoản 1 điểm k), thông tin thẻ và lịch sử giao dịch là **dữ liệu cá nhân nhạy cảm**, đòi hỏi phân quyền hạn chế và bảo mật nghiêm ngặt (Điều 4 khoản 2). Embedding sinh từ giao dịch kết hợp `customer_id`/lineage vẫn giúp xác định cá nhân nên được quản lý như dữ liệu cá nhân (Luật **91/2025/QH15**, Điều 2 khoản 1, Điều 12 khoản 1). Khi khách yêu cầu xoá (**Luật 91/2025/QH15**, Điều 4 khoản 1 điểm d, Điều 14 khoản 1), hệ thống tra `customer_id` để xoá tức thời khỏi bảng/index vector (`erasure_lag_p99_s = 1.124 s`, `0` ghost — nhanh hơn rất nhiều so với hạn phản hồi 02 ngày làm việc và thực hiện 20 ngày tại Điều 5 khoản 4 **NĐ 356/2025/NĐ-CP**, nên nút thắt nằm ở quy trình xác minh nghiệp vụ chứ không phải kỹ thuật). Tuy nhiên, `DELETE` trên Postgres chỉ đánh dấu tuple chết, dữ liệu chỉ mất vật lý trên đĩa sau khi `VACUUM` chạy (thực nghiệm mất `16–38 s` với 656 dòng chết) và tái sử dụng trang, nên để đáp ứng xoá "bằng biện pháp an toàn, chặn khôi phục trái phép" (Điều 14 khoản 3 Luật 91), cần kết hợp mã hóa vùng lưu trữ/bản sao lưu và chính sách `VACUUM` định kỳ. Trường hợp phải giữ hồ sơ phục vụ phòng chống tội phạm/gian lận hoặc theo luật chuyên ngành (**Luật 91**, Điều 14 khoản 2 và Điều 19 khoản 1 điểm b), vector được tách/cô lập khỏi tập tra cứu chuẩn chi thông thường hoặc khử nhận dạng (Điều 2 khoản 1) và thông báo cho chủ thể theo Điều 14 khoản 5.
4. **Vận hành theo Thông tư 09/2020/TT-NHNN:** *(Các dẫn chiếu dưới đây căn cứ nguyên văn TT 09/2020/TT-NHNN; tổ chức phải rà soát văn bản sửa đổi/thay thế sau 2020 trước khi phê duyệt chính thức.)* Luồng phê duyệt thẻ 24/7 không chấp nhận ngừng ngoài kế hoạch xếp tối thiểu **Cấp độ 3** (Điều 5 khoản 4 điểm c; Cấp độ 4 nếu ≥ 10 triệu khách hàng). Vector giao dịch thuộc nhóm thông tin cá nhân/tài chính nhạy cảm (Điều 4 khoản 3–4), cần mã hóa khi truyền/lưu trữ và giải pháp chống thất thoát dữ liệu (Điều 8 khoản 3–4). Tận dụng Postgres sẵn có giúp kế thừa cơ chế sao lưu tự động 24h, lưu ngoại vi và thử khôi phục hằng năm (Điều 22); ghi log tập trung 3 tháng trực tuyến, 1 năm sao lưu, đồng bộ thời gian và không cho admin sửa log (Điều 26); quản lý tài khoản dịch vụ/quản trị định danh qua máy trung gian, phân quyền tối thiểu, kiểm soát `BYPASSRLS` (Điều 28, 30). Nếu thêm một hệ thống riêng như Qdrant, ngân hàng phải đầu tư trùng lặp toàn bộ hạ tầng kiểm toán, RBAC/gateway, backup/DR 4 giờ (Điều 49–52) và kiểm định an toàn (Điều 37, 42).
5. **Rollback:** Nếu index/cấu hình mới làm giảm `catch@1%` hoặc vi phạm `p99`, có thể chuyển nhanh về index/bảng cũ (hoặc tắt ANN bằng `SET enable_indexscan = off` / đổi alias bảng blue-green) trong vài giây đến vài phút theo quy trình kiểm soát thay đổi (Điều 41 TT 09/2020).
6. **Giới hạn của bằng chứng:** (i) PaySim là dữ liệu mô phỏng và chỉ đánh giá trên tập con 100K dòng; (ii) Cohere 100K (768 chiều) chỉ là proxy độ khó cho vector, không phải giao dịch thật; (iii) benchmark dùng mô hình *closed-loop* nên có xu hướng đánh giá thấp đuôi độ trễ (`p99`) so với lưu lượng *open-loop* thực tế; (iv) toàn bộ 100K vector hiện nằm gọn trong RAM (`~1 GB`), khác hoàn toàn quy mô hàng trăm triệu giao dịch phải đọc đĩa/DiskANN trong sản xuất.

---

## Ghi chú dùng AI

- **Công cụ đã dùng:** Trợ lý AI tích hợp trong môi trường làm việc (Antigravity).
- **Việc đã dùng:** Hỗ trợ cấu hình biến môi trường chạy trên Windows (`PYTHONUTF8=1`, `PGHOSTADDR=127.0.0.1`, `NO_PROXY`) để gỡ lỗi treo kết nối IPv6 và proxy gRPC (không sửa bất kỳ tệp frozen nào).
