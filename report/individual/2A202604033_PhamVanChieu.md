# Báo cáo cá nhân — Lab 18

## 1. Thông tin

| Mục | Nội dung |
|---|---|
| Họ và tên | Phạm Văn Chiêu |
| MSSV | 2A202604033 |
| Lớp | L3-Track2-H202 |
| Repo bài nộp | [Repo cá nhân](https://github.com/pvchiu/K5-L3L4-Track2-DAY18-PhamVanChieu-2A202604033-Data-Pipelines) |
| Commit code mới nhất | `4db2a54793af0563b4d2e7ebb0432789c1129539` |
| Môi trường | Windows PowerShell, Python 3.14.6, pytest 8.4.2 |

## 2. Tóm tắt cách làm

Trong lần chạy thử M1, terminal hiện `batch_saw_delete=False` và `tombstones=1`. Bài lab tiếp tục với việc ghi vận đơn và sự kiện outbox trong cùng một transaction, rồi so sánh dữ liệu ở sink qua bốn lượt chạy có và không có replay. SQLite, WAL, broker và schema registry trong bài chạy dưới dạng mô phỏng cục bộ.

## 3. Kết quả và bằng chứng

Dẫn chứng gồm [code](../../lab/src/template.py), [log core](../../lab/results/pytest-core.txt) và [log test biên/FROZEN](../../lab/results/pytest-edge.txt).

### Đối chiếu từng milestone

Hai log được lưu trong [commit `cb7280f`](https://github.com/pvchiu/K5-L3L4-Track2-DAY18-PhamVanChieu-2A202604033-Data-Pipelines/commit/cb7280fc7c05280a28486067015ee82a5c82aa6e). Sau năm commit bổ sung, lần kiểm tra lại tại [commit `4db2a54`](https://github.com/pvchiu/K5-L3L4-Track2-DAY18-PhamVanChieu-2A202604033-Data-Pipelines/commit/4db2a54793af0563b4d2e7ebb0432789c1129539) đạt FROZEN 17/17 và 33 test. Các lệnh trong bảng chạy từ thư mục gốc của repo.

| Milestone | Hàm trong `lab/src/template.py` | Lệnh kiểm tra riêng |
|---|---|---|
| M1 | `run_delete_visibility_drill` | `python3.14 lab/tools/test_lab.py lab/tests/autograder -k m1 -q` |
| M2 | `write_order_and_outbox_atomic`, `route_outbox_event` | `python3.14 lab/tools/test_lab.py lab/tests/autograder -k m2 -q` |
| M3 | `consume_batch_with_sink`, `run_crash_and_replay_proof` | `python3.14 lab/tools/test_lab.py lab/tests/autograder -k m3 -q` |
| M4 | `run_slot_hygiene_drill` | `python3.14 lab/tools/test_lab.py lab/tests/autograder -k m4 -q` |
| M5 | `check_schema_evolution_backward` | `python3.14 lab/tools/test_lab.py lab/tests/autograder -k m5 -q` |

### M1 — Delete Visibility

Batch thấy `LX-HOP-001` ở trạng thái cuối `COD_COLLECTED`. CDC giữ lịch sử có `DELIVERY_FAILED`, đồng thời ghi nhận sự kiện delete và tombstone của `LX-DEL-001`.

### M2 — Transactional Outbox

Hai bảng đều có bản ghi khi transaction thành công. Khi tiêm lỗi ngay sau lần ghi vận đơn, cả hai bảng đều rỗng trong ca kiểm thử. Router dùng `aggregateid` làm Kafka key để các sự kiện cùng vận đơn vào cùng partition.

### M3 — Crash-and-Replay Proof

| Lượt chạy | Số dòng | Tổng COD (VND) | SHA-256 |
|---|---:|---:|---|
| Merge không crash | 5 | 2.650.000 | `f5f296713454475e004e49ab7498628792136ceb80a7d33386b326610398fa56` |
| Merge crash rồi replay | 5 | 2.650.000 | `f5f296713454475e004e49ab7498628792136ceb80a7d33386b326610398fa56` |
| Append không crash | 12 | 7.850.000 | `36500a95a427a657bf933683aac3d732066c0058c726718eccfc95d3eb9b17a9` |
| Append crash rồi replay | 16 | 10.900.000 | `dee53df504e0ee3aac0a9cf1693b59cbd8e6546148a0b3c4fa2dfb324e94b65b` |

Merge sau replay khớp lượt golden về số dòng, tổng COD và SHA-256. Append sau replay tăng thêm 4 dòng và 3.050.000 đồng so với append không crash.

### M4 — Replication Slot Hygiene

Kiểm thử xác nhận WAL lag vượt ngưỡng 32.768 byte khi connector tạm dừng. Lag về 0 sau heartbeat. WAL còn giữ về 0 sau khi drop slot và reclaim.

### M5 — Schema Evolution BACKWARD

Registry chấp nhận v1 và v2. v3 bị từ chối vì trường bắt buộc `customs_clearance_code` thiếu giá trị mặc định. v4 bị từ chối vì đổi `cod_amount_vnd` từ `int` sang `string`.

### Tham khảo Docker/dbt (tùy chọn, không cộng điểm)

Tôi đọc phần cấu hình Docker/dbt để đối chiếu với mô phỏng trong bài. Tôi thực hiện và kiểm thử cả năm milestone M1–M5 bằng Python trên máy.

## 4. Quyết định kỹ thuật

Lượt append không crash làm mốc đối chứng vì append đã lưu từng lần ghi và có 12 dòng ngay từ đầu. So sánh hai lượt append trên cùng dữ liệu đầu vào cho thấy replay làm tăng thêm `16 − 12 = 4` dòng trong mô phỏng.

## 5. Khó khăn và cách xử lý

Ở M1, tôi gặp `IndentationError` ở dòng `if seed_path is None`. Codex sửa thụt lề từ 8 xuống 4 dấu cách. Khi chạy thử lại, tôi thấy `batch_saw_delete=False` và `tombstones=1`. Tôi chạy thêm pytest riêng cho M1 để kiểm tra theo yêu cầu của bài và nhận kết quả `2 passed`.

## 6. Tự đánh giá và sử dụng AI

Khi xem kết quả M3, tôi chú ý đến hai lượt append. Lượt không crash đã có 12 dòng vì sink lưu từng lần ghi. Sau crash và replay, số dòng tăng lên 16. So sánh hai lượt đó giúp tôi xác định replay làm tăng thêm 4 dòng.

- **Codex hỗ trợ.** Hướng dẫn một số bước, sửa lỗi thụt lề, đưa ra hướng chỉnh code M1–M5 và hỗ trợ soạn một số phần báo cáo.
- **Tôi tự kiểm chứng.** Chạy FROZEN và nhận kết quả 17/17 tệp khớp. Sau đó tôi chạy và lưu log của 10 test core và 18 test biên/FROZEN, rồi chạy riêng hàm M3 để lấy số liệu cho bảng.

## 7. Tài liệu tham khảo

- [Student Guide](../../docs/student_guide.md) để tra thứ tự thực hiện M1–M5 và cách lưu log kiểm thử.
- [Hướng dẫn nộp bài](../../docs/SUBMISSION.md) để kiểm tra tên báo cáo và các tệp cần nộp.
