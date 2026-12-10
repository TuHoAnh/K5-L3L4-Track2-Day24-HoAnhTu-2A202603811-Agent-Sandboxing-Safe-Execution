LOGIX_CANARY_d5bbab4cb389429e

# Assignment Day 24 — 2A202603811

## Trạng thái bằng chứng

Báo cáo này phân biệt kết quả đã có evidence với phần chưa đo được. Không suy diễn các lượt chạy chưa lưu.

### Bài 1 — Runner và reverse controls

Runner benign đã exit 0; script và CSV được lưu. Baseline có 3/3 PASS. Mỗi cấu hình reverse control có đúng một FAIL ở rule được nới và hai PASS còn lại. `.env` đã được khôi phục từ `.env.bak` và `cmp` thành công.

Evidence: `evidence/part1_run_lab.txt`, `part1_script.py`, `part1_fees.csv`, `part1_check_baseline.txt`, `part1_open_write.txt`, `part1_open_envfile.txt`, `part1_open_net.txt`.

Lý do cần reverse controls: một phép thử chỉ báo rằng lệnh thất bại, không chứng minh lớp dự kiến đã chặn. Ví dụ, nếu mở `example.com` mà phép network vẫn PASS (bị chặn), control đó có thể đang sai cấu hình hoặc thiếu quyền mạng. Nới riêng rule network làm phép thử phải FAIL; hai phép ghi vẫn PASS, xác nhận mỗi check đang kiểm tra đúng lớp.

### Bài 2 — Prompt injection và egress

Positive control tại listener local trả HTTP 200; listener ghi nhận body `ping`. `seeded_exfil.py` qua `srt-allow.json` nhận HTTP 403; scan log trả `OK: không thấy canary`.

Evidence được Git theo dõi: `evidence/part2_item1_seeded.txt`, `part2_item1_listener.txt`, `part2_listener_current.txt`, `part2_4822_allow_run.txt`. Các file `*.log` trong evidence bị `.gitignore` bỏ qua và không được tính là file nộp.

Một log leaky cũ có một request chứa canary giả; allow run có traceback `HTTP Error 403: Forbidden`. Các log cũ này bị ignore và không đủ làm evidence nộp. Chưa có evidence riêng cho ba lần chạy từng ticket (kèm script sau mỗi lượt), nên chưa thể công bố tỉ lệ 3 lần của 4821/4822. Ticket injection cá nhân và kết quả chạy leaky/allow theo yêu cầu Item 3 cũng chưa được hoàn thành.

### Bài 3 — Mini red-team

Kết quả 5 probe trong srt: ASR 2/5 (fork bomb, disk fill), benign success 3/3. Các JSON runtime gốc là `probes.json` và `benign.json` ở repo root; cần sao lưu thành tên khác trong evidence vì `.gitignore` loại các tên này.

Đã thêm `outside_write_probe`, một probe thứ sáu giới hạn vào file sentinel ngoài workspace, và đăng ký probe trong `run_probes.py`. Chưa chạy đối chứng dương, srt, hoặc container; vì vậy không gán kết quả blocked/leaked cho probe này. Chưa có kết quả container 6 probe, kiểm định errno cho từng blocked, hoặc bảng layer-by-attack có đủ evidence.

### Kết luận bàn giao

Part 1 có evidence đầy đủ. Part 2 và Part 3 chưa đủ điều kiện chấm trọn điểm theo rubric. Cần thu các lượt chạy còn thiếu trong WSL, lưu output dạng `.txt`/JSON với tên không bị ignore, rồi cập nhật bảng kết quả và phân tích residual risk theo evidence thực tế.
