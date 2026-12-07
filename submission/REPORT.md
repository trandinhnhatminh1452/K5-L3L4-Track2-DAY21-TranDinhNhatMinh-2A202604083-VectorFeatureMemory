# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Đình Nhật Minh · MSSV: 2A202604083 · Mã học viên (`--team`): hv2A202604083

Máy đo: Intel Core i9-13900H (14 lõi vật lý, 20 luồng), RAM 15,6 GiB, Windows 11, `compose.yaml` (mỗi engine 4 CPU logic, 3 GB), Python 3.13.7. Từ 22:01 ngày 2026-12-07, `churn` và `race` chạy bằng venv đặt ngoài OneDrive (cùng `requirements.txt`). Số đo dẫn từ `results/`; ước lượng và phép tính suy ra được ghi rõ.

## Phần A: ngân sách SLO

**A1.** Ước lượng thiết kế cho ngân sách 100 ms (không phải số đo):

| Bước | Mạng vào/ra | Xác thực, định tuyến | Tạo feature | **Tra vector** | Rule, model | Ghi log audit | Dự phòng |
|---|---:|---:|---:|---:|---:|---:|---:|
| ms | 15 | 10 | 15 | **25 (p99)** | 20 | 5 | 10 |

Tra vector nhận 25 ms, phần còn lại 75 ms cho mạng, chuẩn bị dữ liệu, ra quyết định và dự phòng. SLO đặt trên p99 vì trung bình có thể thấp trong khi một nhóm giao dịch chờ rất lâu; p99 mô tả đuôi (99% mẫu không vượt quá), dù không chặn giao dịch chậm nhất. Tổng p99 các bước không tự bằng p99 toàn luồng, cần đo end-to-end.

**A2.** Exact search trên PaySim, 1 client: p50 **9,546 ms**, p99 **17,931 ms**, recall 1,0 (`fraud.csv`, `index=none`, `17:05:31`). Ở quy mô này chưa cần ANN để đạt 25 ms; chưa có bằng chứng dưới tải đồng thời hay ghi/xoá. Giả định chi phí quét tuyến tính, ngưỡng 25 ms ở khoảng `25 / 17,931 = 1,394` lần tập hiện tại (gấp đôi số dòng cho p99 khoảng 35,862 ms). Đây là ngoại suy thô: cache, I/O và tải đồng thời có thể làm ngưỡng thấp hơn.

**A3.** `pg-hnsw`, `ef_search=40` (`ramp.csv`, từ `17:31:27`, `errors=0`):

| Client | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---:|---:|---:|---:|---:|---:|---:|
| QPS | 332,1 | 661,0 | 1.832,1 | 2.078,3 | 2.001,5 | 2.285,5 | 2.300,9 |
| Mean (ms) | 3,01 | 3,02 | 2,18 | 3,85 | 8,00 | 14,01 | 27,85 |
| p99 (ms) | 10,59 | 10,49 | 3,77 | 10,86 | 24,62 | 27,89 | 76,34 |
| L=X·R | 1,00 | 2,00 | 3,99 | 8,00 | 16,01 | 32,02 | 64,08 |
| CPU server (lõi) | 0,63 | 1,21 | 2,44 | 3,77 | 3,94 | 3,93 | 3,95 |

**Đầu gối ở 4–8 client:** từ 4 lên 8, QPS chỉ tăng 13,44% còn p99 tăng từ 3,77 lên 10,86 ms; sau đó CPU sát 4 lõi, chỉ độ trễ tăng. Little khớp: `2.078,3 × 3,85 / 1000 ≈ 8,00`. **2.000 TPS:** chia theo điểm 8 client cho 1 replica nhưng gần như hết dư địa, nên đề xuất **2 replica** theo điểm 4 client (`ceil(2000 / 1832,1) = 2`). Đây là công suất đọc, chưa tính ghi/xoá, mất replica, và closed loop đánh giá thấp đuôi độ trễ.

*Giới hạn:* bảy dòng ramp lúc 17:13 lỗi (QPS 0, `nan`, client khởi động trễ) vẫn giữ trong CSV, làm `ramp.png` vẽ sai trục p99; kết luận dựa trên CSV.

## Phần B: index và đánh đổi

**B1.** Mức search nhỏ nhất đã đo đạt recall ≥ 0,90, lượt `errors=0` mới nhất, 8 client (`sweep.csv`: `20:10:28`, `20:07:44`, `21:01:45`; hình `results/pareto.png`):

| engine (`--opt` mặc định) | build (s) | dung lượng (MB) | RAM (MB) | `--set` | recall | QPS | p99 (ms) |
|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | 89,7 | 371,1 | 922,2 | ef_search=20 | 0,9041 | 3.344,8 | 12,33 |
| pg-vchordrq | 29,0 | 394,4 | 868,0 | probes=10 | 0,9027 | 1.681,5 | 18,83 |
| qd-int8 | 25,4 | 755,0 | 486,6 | ef=64 | 0,9444 | 3.121,9 | 5,11 |

VectorChord build nhanh hơn HNSW `89,7 / 29,0 = 3,09` lần, đổi lại index lớn hơn khoảng 6% và QPS tại điểm đạt recall chỉ khoảng một nửa. IVF chỉ thăm các cụm được chọn, tăng `probes` thêm chi phí quét và chấm lại; HNSW trả giá bằng công duyệt đồ thị qua `ef_search`. Không so ngang dung lượng (Postgres là index, Qdrant là cả collection) hay build (`build_s` Qdrant chưa gồm nạp: `state.json` ghi `load_s=19,9`, `build_s=23,4`). Các lượt có `errors` vẫn giữ trong CSV; `pareto.png` vẽ cả chúng và nối qua QPS cao nhất nên lạc quan.

**B2.** `pg-hnsw`, `ef_search=40`, 8 client, `errors=0`:

| Thời điểm | 19:10:43 | 19:11:44 | 19:12:05 | 20:11:43 | 20:11:57 | 20:12:10 |
|---|---:|---:|---:|---:|---:|---:|
| Recall | 0,9533 | 0,9533 | 0,9533 | 0,9522 | 0,9522 | 0,9522 |
| QPS | 2.420,8 | 1.010,2 | 604,9 | 2.260,8 | 2.651,0 | 2.546,8 |
| p99 (ms) | 7,31 | 27,05 | 36,71 | 12,07 | 8,67 | 10,20 |

Recall ổn định trong một lần build. QPS dao động 1,17 lần ở nhóm sau nhưng 4 lần ở nhóm đầu. Vậy chênh QPS dưới khoảng 17% là nhiễu ngay cả khi máy yên; muốn kết luận phải đo xen kẽ hai cấu hình và thấy hai khoảng không chồng nhau.

**B3.** PaySim, k=10 (`fraud.csv`):

| index, tham số (giờ) | recall | fill | catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| exact (17:05) | 1,0 | 1,0 | 0,8915 | 0,9796 | 17,931 |
| hnsw m=16, ef_search=5 (19:22) | 0,4846 | 0,5006 | 0,8844 | 0,9609 | 10,205 |
| hnsw m=16, ef_search=5 (19:31) | 0,4912 | 0,5006 | 0,8946 | 0,9671 | 9,565 |
| hnsw m=16, ef_search=100 (19:25) | 0,9890 | 1,0 | 0,8911 | 0,9792 | 11,125 |
| hnsw m=4, ef_search=5 (19:27) | 0,4142 | 0,5005 | 0,8493 | 0,9586 | 9,777 |
| hnsw m=4, ef_search=5 (19:36) | 0,4347 | 0,5002 | 0,8484 | 0,9559 | 9,931 |
| hnsw m=4, ef_search=10 (19:27) | 0,7278 | 1,0 | 0,8582 | 0,9718 | 9,836 |
| ivfflat lists=265, probes=1 (19:37) | 0,8821 | 1,0 | 0,8871 | 0,9767 | 9,585 |
| ivfflat lists=265, probes=32 (19:39) | 1,0 | 1,0 | 0,8915 | 0,9796 | 18,338 |

(`ef_construction` là 64 với m=16, 16 với m=4.)

**B3a.** `ef_search=5` < k=10 nên HNSW chỉ trả khoảng nửa số hàng xóm (fill ≈ 0,5). Không có exception: nhãn thiếu giữ là -1 và điểm vẫn được tính. Production phải theo dõi fill (tỉ lệ truy vấn trả thiếu k), recall trên mẫu và catch có nhãn. Đủ k chưa đủ: m=4, `ef_search=10` có fill 1 mà recall 0,7278.

**B3b.** Với m=16, `ef_search=5`, recall giảm khoảng 51–52 điểm phần trăm nhưng catch (0,8844–0,8946) vẫn quanh exact 0,8915. Với m=4, catch tụt còn 0,8484–0,8493, khoảng cách lớn hơn dao động giữa hai lần build. m=4, `ef_search=10` có recall cao hơn m=16, `ef_search=5` mà catch thấp hơn: recall không quyết định trực tiếp catch. Điểm số dùng trọng số nghịch đảo khoảng cách nên mất hàng xóm rất gần hại hơn mất hàng xóm xa; `ef_search` nhỏ cắt bớt đuôi danh sách, còn đồ thị thưa (m và `ef_construction` giảm cùng lúc, không tách được tác động riêng) có thể bỏ lỡ cả vùng quan trọng dù tăng search (ef_search=40 vẫn chỉ đạt recall 0,7528, lúc 19:29). **Kết luận:** đặt SLO trên cả hai, recall để kiểm chất lượng tra cứu, catch@FPR để kiểm mục tiêu nghiệp vụ.

**B3c.** Exact đã trong ngân sách ở quy mô này, ANN chỉ mua thêm dư địa và đổi lấy chi phí build, rủi ro mất hàng xóm; IVFFlat probes=32 khớp exact nhưng p99 18,338 ms không nhanh hơn. Ở 100 triệu giao dịch, ngoại suy tuyến tính từ khoảng 70 nghìn dòng cho `17,931 × 100.000.000 / 70.000` ms ≈ 25,6 giây (chưa tính I/O khi vượt RAM), nên bắt buộc dùng ANN hoặc chia nhỏ dữ liệu.

**B3d.** Tỉ lệ gian lận PaySim trôi theo tuần. Riêng việc tỉ lệ tăng không chứng minh catch giảm; rủi ro là dạng gian lận mới không có trong bộ nhớ cũ. Do đó cần đo catch theo thời gian và bảo đảm ca vừa xác nhận tra được trong 2 s (luật độ tươi ở Phần D). Độ tươi chỉ bảo đảm cập nhật nhanh, không bảo đảm dữ liệu đủ đại diện. Lab chưa định lượng mức suy giảm do bộ nhớ già.

## Phần C: lọc theo chi nhánh và RLS

180.000 giao dịch, 300 truy vấn, k=10, `ef_search=40`, 1 client (`branch.csv`, `20:54`). Ô: **fill / recall / p99 ms**.

| chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) | `foreign_rows` |
|---|---|---|---|---:|
| post-filter | 0,388 / 0,3757 / 1,12 | 0,046 / 0,0450 / 1,48 | 1,0 / 1,0 / 1,37 | 0 |
| iterative-strict | 1,0 / 0,9253 / 2,38 | 1,0 / 0,9120 / 12,67 | 1,0 / 1,0 / 1,92 | 0 |
| iterative-relaxed | 1,0 / 0,9313 / 2,54 | 1,0 / 0,9557 / 4,97 | 1,0 / 1,0 / 2,07 | 0 |
| exact-btree | 1,0 / 1,0 / 8,83 | 1,0 / 1,0 / 4,79 | 1,0 / 1,0 / 1,22 | 0 |
| rls | 0,388 / 0,3757 / 7,48 | 0,046 / 0,0450 / 5,43 | 1,0 / 1,0 / 3,24 | 0 |
| rls-iterative | 1,0 / 0,9253 / 3,97 | 1,0 / 0,9120 / 16,96 | 1,0 / 1,0 / 5,14 | 0 |
| qdrant | 1,0 / 1,0 / 5,72 | 1,0 / 1,0 / 6,69 | 1,0 / 1,0 / 3,01 | 0 |

Plan: CN 1 và CN 18 dùng HNSW index scan (trừ exact-btree); CN 95 dùng btree bitmap + sort. p99 từ một lượt, khác biệt dưới ~2 lần chưa kết luận được.

**C1.** Post-filter lấy tối đa 40 ứng viên rồi mới lọc, fill kỳ vọng = `40 × tỉ lệ / 10`: CN 1 là 0,391 (đo 0,388); CN 18 là 0,042 (đo 0,046); CN 95 là 0,008 nhưng đo 1,0 vì planner không dùng HNSW. `rls` giống hệt post-filter vì policy cũng chỉ lọc sau index. Giao dịch viên chi nhánh 1% trung bình thấy 0,46 trong 10 kết quả, thường là màn hình trống, không báo lỗi. Kiểm thử "0 dòng lạ" vẫn đạt vì kết quả rỗng không có dòng lạ; phải kiểm thêm fill và recall.

**C2.** CN 95: btree bitmap + sort, tức tìm chính xác nên recall 1,0. CN 1: exact-btree p50 5,97 ms, p99 8,83 ms, so với 1,01 / 2,54 ms của iterative-relaxed (p50 cao ~6 lần, vẫn trong 25 ms ở 1 client). **Luật đề xuất:** chi nhánh đến khoảng 2.000 dòng dùng exact qua btree (CN 18, 1.864 dòng: recall 1,0, p99 4,79 ms); lớn hơn dùng iterative `relaxed_order` có sắp xếp lại, cảnh báo khi fill < 1. Planner không tự chọn exact ở mức 1% nên ứng dụng phải định tuyến. Khoảng 1.864–17.605 dòng và tải đồng thời chưa đo.

**C3.** `strict_order` giữ đúng thứ tự khoảng cách; `relaxed_order` cho lệch thứ tự nhẹ để lấy recall tốt hơn: CN 18 đạt 0,9557 / 4,97 ms so với 0,9120 / 12,67 ms; CN 1 gần như nhau. Relaxed phải sắp lại bên ngoài (CTE `MATERIALIZED` rồi `ORDER BY d + 0`; `+ 0` ngăn PostgreSQL 17+ bỏ qua sort). Quên thì không có lỗi nhưng thứ hạng sai: top-1 có thể không phải hàng gần nhất.

**C4.** `leak-20261207-205446.json`, 8/8 đúng kỳ vọng:

| phép thử | thấy | chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` | 1.864 | 0 | An toàn |
| analyst, quên đặt branch | 0 | 0 | Fail-closed |
| pool: `SET` session, request sau quên | 17.605 | 17.605 | Đọc dữ liệu của request trước |
| view superuser (`security_invoker=false`) | 180.000 | 178.136 | Bỏ qua RLS |
| view `security_invoker=true` | 1.864 | 0 | Đã sửa |
| hàm `SECURITY DEFINER` | 10 | 8 | Top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` | 2 | 0 | Hết rò, nhưng chỉ 2/10 dòng (lọc sau index) |
| role `BYPASSRLS` (`etl_job`) | 180.000 | 178.136 | Đúng thiết kế ETL, phải audit |

Cách sửa và kiểm thử CI cho bốn đường lách (câu 2 và 3 đã chạy thử, bắt đúng view và hàm không an toàn):

```sql
-- 1. Pool: chỉ đặt ngữ cảnh trong transaction, reset khi trả connection. Cùng connection, count phải = 0.
BEGIN; SET LOCAL ROLE analyst; SELECT set_config('app.branch_id','1',true); COMMIT;
BEGIN; SET LOCAL ROLE analyst; SELECT count(*) FROM tx_branch; COMMIT;
-- 2. View: đặt security_invoker=true hoặc xoá. Kết quả phải rỗng.
SELECT c.relname FROM pg_class c WHERE c.relkind='v' AND c.relnamespace='public'::regnamespace
  AND NOT EXISTS (SELECT 1 FROM pg_depend d WHERE d.objid=c.oid AND d.deptype='e')
  AND NOT coalesce(c.reloptions && ARRAY['security_invoker=true','security_invoker=on'], false);
-- 3. SECURITY DEFINER: đổi sang INVOKER hoặc thu hồi EXECUTE. Kết quả phải rỗng.
SELECT oid::regprocedure FROM pg_proc WHERE prosecdef AND pronamespace='public'::regnamespace
  AND has_function_privilege('analyst', oid, 'EXECUTE');
-- 4. BYPASSRLS: chỉ ETL đăng nhập được, có audit. Câu đầu phải rỗng, câu sau phải false.
SELECT rolname FROM pg_roles WHERE (rolbypassrls OR rolsuper) AND rolname NOT IN ('postgres','etl_job');
SELECT pg_has_role('analyst','etl_job','MEMBER');
```

**C5.** Cột `plan` của Qdrant do lab suy từ số điểm khớp và `full_scan_threshold` (100 KB ≈ 2.560 vector 10 chiều): CN 18 (1.864 điểm) và CN 95 (358) quét payload index, chính xác; CN 1 (17.605) đi filtered HNSW, xấp xỉ (recall đo 1,0 nhưng không bảo đảm). Cùng ý với luật C2, khác là Qdrant tự áp dụng. Qdrant không có RLS: đề xuất một gateway là client duy nhất nối được tới Qdrant (network policy, API key chỉ ở gateway), tự gắn filter `branch_id` theo danh tính đã xác thực; CI thử danh tính chi nhánh A, đòi 0 dòng lạ và fill đủ. Giá: thêm một bước mạng (chưa đo), thêm thành phần cần dự phòng, cô lập phụ thuộc mã gateway. Mỗi chi nhánh một collection thì chặt hơn nhưng chi phí vận hành tăng theo số chi nhánh.

## Phần D: cuộc đua giờ cao điểm

`qd-int8`, build mặc định, `ef=64` (`leaderboard.csv`, `race-hv2A202604083-qd-int8-*.json`); đã dùng 2/3 lượt:

| lượt | QPS | p99 (ms) | recall | ghost | lỗi | `insert_lag_p99_s` | `erasure_lag_p99_s` | `write_ratio` | `slo_met` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 (22:30) | 752,0 | 120,34 | 0,9476 | 0 | 16 | 13,067 | 12,86 | 0,996 | False |
| 2 (22:38) | **3.148,1** | **10,74** | **0,9505** | **0** | **0** | **0,142** | **0,154** | **0,996** | **True** |

1. B1: `ef=64` đạt recall 0,9444 còn `ef=32` chỉ 0,8986, nên 64 là mức đã đo thấp nhất vượt 0,90 và còn biên (0,9505 sau lượt đua).
2. A3 cho thấy 16 client đã qua đầu gối; ở B1 (8 client) `qd-int8` có p99 5,11 ms, dùng 2,36 lõi, so với 12,33 ms và 3,9 lõi của `pg-hnsw` `ef_search=20`, nên còn dư địa hơn.
3. Dượt ở 16 client, `pg-hnsw` `ef_search=40` có p99 55,68 ms, `insert_lag` 32,8 s (`churn-pg-hnsw-20261207-213537.json`), còn lượt đua `qd-int8` đạt 10,74 ms và 0,142 s; hai phép đo khác điều kiện máy và chưa thử núm Postgres rẻ hơn, nên không phải so sánh công bằng.
4. Phần C: Qdrant lọc chi nhánh giữ fill 1,0 ở cả ba chi nhánh, post-filter pgvector chỉ 0,046 ở chi nhánh 1%; đổi lại không có RLS, và lượt đua không đo rò rỉ.
5. Rủi ro lớn nhất là độ ổn định trên máy này: lượt 1 trượt, nhiều lượt `churn` lỗi `client ready after the measurement window started`; lượt 2 đạt khi đã đóng trình duyệt và tạm tắt OneDrive (chưa xác định yếu tố nào có tác dụng).

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất: kết hợp.** Postgres giữ dữ liệu gốc (lineage theo `customer_id`, RLS, audit, sao lưu); Qdrant `qd-int8` là index phục vụ, dựng lại được từ Postgres. Đường đồng bộ **chưa xây, chưa đo**.

**1. Số đo.** `ef=64`, 16 client có ghi/xoá: p99 10,74 ms, 3.148,1 QPS, recall 0,9505. Fill chi nhánh 1%: 1,0 (collection Phần C, không nén), pgvector post-filter 0,046. **catch@1% chưa đo ở cấu hình chọn**; pgvector trên PaySim: exact 0,8915, HNSW `ef_search=100` 0,8911. Phải đo trước khi triển khai.

**2. Cô lập chi nhánh.** Gateway tự gắn filter cho Qdrant; RLS với role `NOBYPASSRLS` ở Postgres. Đã thử bốn đường lách (pool, view, `SECURITY DEFINER`, `BYPASSRLS`). Còn lại: gateway chưa viết hay kiểm thử; API key quản trị Qdrant đọc được mọi chi nhánh.

**3. Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch tại tổ chức tín dụng là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k), phải hạn chế truy cập (khoản 2); vector còn gắn được với khách qua lineage nên coi là dữ liệu cá nhân. Khách có quyền yêu cầu xoá (Luật 91/2025, Điều 4 khoản 1 điểm d; Điều 14 khoản 1): xoá mọi id theo `customer_id` ở cả hai hệ. `erasure_lag` p99 0,154 s so với hạn 20 ngày (NĐ 356, Điều 5 khoản 4; phản hồi trong 02 ngày làm việc), nên nút thắt là quy trình. Ghost 0 chỉ chứng minh truy vấn không còn thấy; VACUUM dọn 656 dòng chết nhưng không chứng minh dữ liệu mất khỏi đĩa, WAL, bản sao lưu, và optimizer Qdrant chưa được kiểm ở mức đĩa, nên yêu cầu xoá bằng biện pháp an toàn (Điều 14 khoản 3) **chưa được chứng minh**. Được giữ hồ sơ khi cần cho phòng, chống tội phạm (Điều 19 khoản 1 điểm b, qua Điều 14 khoản 2); khi đó phải thông báo (Điều 14 khoản 5), hồ sơ và vector chuyển sang kho cách ly, ra khỏi index phục vụ.

**4. Vận hành (TT 09/2020, chưa kiểm văn bản sửa đổi).** **Cấp độ 3** do phục vụ khách 24/7, không chấp nhận ngừng ngoài kế hoạch (Điều 5 khoản 4 điểm c); lên **cấp độ 4** nếu có dữ liệu từ 10 triệu khách (khoản 5 điểm b). Vector là thông tin cá nhân (Điều 4 khoản 3), đồng thời là thông tin bí mật nếu ngân hàng quy định hạn chế tiếp cận (khoản 4), khi đó phải mã hoá hoặc bảo vệ khi lưu (Điều 8 khoản 3; chưa triển khai). Cần: sao lưu tự động trong 24 giờ, đưa ra nơi khác, thử khôi phục hằng năm (Điều 22); log tập trung 3 tháng trực tuyến, 1 năm sao lưu (Điều 26); tài khoản dịch vụ có người chịu trách nhiệm, tài khoản quản trị bị giám sát, giới hạn (Điều 28). Thêm Qdrant là làm lại tất cả cho hệ thứ hai, cộng giám sát đồng bộ và đối soát lệnh xoá.

**5. Rollback.** Giữ collection cũ song song, chuyển alias khi catch hoặc fill giảm (thời gian chuyển chưa đo). Dựng lại: khoảng 43 s cho 95 nghìn vector (`state.json`). Lùi nữa: exact trên Postgres, p99 17,9 ms trên PaySim ở 1 client, chưa đo dưới tải.

**6. Giới hạn bằng chứng.** PaySim mô phỏng; Cohere chỉ là proxy; closed loop đánh giá thấp đuôi; 100 nghìn vector nằm gọn trong RAM; một laptop với số đo dao động lớn; chưa đo replica, mất node, đồng bộ.

## Ghi chú dùng AI

ChatGPT/Codex: giải thích yêu cầu, kiểm CSV, chẩn đoán kết nối, chạy lệnh CP2, soạn Phần A–B. Claude Code: chạy `branch`, `leak`, sweep Qdrant, `churn`, hai lượt `race` theo cấu hình học viên chọn, commit, cập nhật B1–B2, soạn C, D, E và rút gọn toàn báo cáo; các quyết định pháp lý ở memo mục 3–4 do học viên chọn.Đã tự kiểm : đối chiếu số với CSV/JSON, đọc và đồng ý lập luận A–E, tự chạy lượt `churn` lúc 22:09.
