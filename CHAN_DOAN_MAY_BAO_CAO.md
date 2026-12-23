# Báo cáo kết quả từng mốc (23/12/2026)

Mọi kết quả dưới đây là trên **máy giả lập** (8 step, 4 xi lanh, chương trình `mau/may_mau.il` chạy từng scan). Chưa thử trên PLC thật.

| Mốc | Điều kiện đạt | Kết quả | Trạng thái |
|---|---|---|---|
| M1 | Chạy 24h không treo; tự nối lại, có `gaps` | 24h **mô phỏng**: 1,43 triệu lần đọc, mất mạng 36 lần, ghi đủ 36 khoảng trống, RAM 38 → 40 MB. Chạy thời gian thật 8 phút qua TCP, ngắt mạng 8 lần: tự nối lại cả 8 | Cần chạy 24h thật |
| M2 | Không bỏ qua lệnh im lặng; đối chiếu 10 coil | 400 rung ngẫu nhiên × 256 tổ hợp đầu vào khớp với một bộ chạy IL viết độc lập; lệnh lạ báo đúng dòng | Cần chủ dự án đối chiếu 10 coil |
| M3 | 20% kiểm tra gần như không báo sai | 0 báo sai; 14/14 cặp van - cảm biến đúng | Cần học lại trên file 5h thật |
| M4 | Đúng ≥ 9/10 lỗi giả lập | 13 loại lỗi × 12 lần: 156/156 theo step, 156/156 khi không dùng step | Cần thử lỗi trên máy thật |
| M5 | Bắt chậm 10%, sensor nháy, đảo thứ tự | Bắt được cả 3, 4/4 lần mỗi loại; 2.256 chu kỳ bình thường không báo sai | Cần dữ liệu dài ngày |
| M6 | Chạy thử vài ngày | Chưa làm | Làm theo danh sách dưới |

"Đúng" ở M4 nghĩa là đúng cả tín hiệu gốc lẫn loại dừng, và chỉ báo một lần. Khi không dùng step, cảm biến còn lại của cùng xi lanh cũng được tính là đúng (2 loại lỗi).
Các con số này cao vì máy giả lập đơn giản. Đừng coi đó là tỉ lệ đúng trên máy thật.

## Khác với bản giao việc
- Không dùng `pymcprotocol` vì thư viện có hàm ghi và remote. Client tự viết chỉ cho 3 lệnh đọc: 0401, 0403, 0101.
- Ngưỡng kẹt: 1,5 × dài nhất **và** thêm ít nhất 0,5 s, tránh báo nhầm step ngắn. Chu kỳ bất thường bị loại trước khi học.
- Timer: nếu cuộn timer chưa có điều kiện chạy thì truy tiếp, vì dừng ở timer sẽ không thấy cảm biến phía sau. Timer đang chạy thì dừng đúng như yêu cầu.
- Thêm: phát hiện mất Auto giữa chu kỳ; tìm nguyên nhân bit SET trong cơ sở dữ liệu khi đã quá bộ đệm; so mọi cuộn OUT tính được với dữ liệu thật.
- Schema có thêm 3 bảng: `stops`, `alerts`, `poll_stats`.

## Chưa xác minh được, cần thử trên PLC thật
- Giới hạn 192 điểm mỗi lệnh 0403 và cách đọc tiếp điểm timer/counter qua 0401 theo Q03UDV. Phần mềm tự dò khối bị từ chối và đánh dấu UNKNOWN.
- Ảnh hưởng tới scan time: so SD520/SD526 trước và sau khi chạy.
- Bộ nhập PLC Insight viết theo định dạng của phiên bản cũ, thử bằng file tự sinh.
- Chạy trên Windows: bộ cài đã kiểm tra đủ gói cho Python 3.11 đến 3.14, nhưng chưa chạy trên máy Windows.

## Danh sách M6
1. Chạy `4_tu_kiem_tra.bat`, rồi `2_thu_ket_noi.bat`.
2. Đối chiếu 10 coil ở mục **Tra ladder**.
3. Học baseline từ file 5h, xác nhận các cặp van - cảm biến.
4. Ghi liên tục ít nhất 24h, có khởi động nguội, đổi ca, đổi mã (đổi nhãn phiên tương ứng).
5. Người có thẩm quyền tạo lỗi thử theo quy trình an toàn, không bypass interlock.
6. Mỗi lần dừng ghi nguyên nhân thật vào **Lịch sử dừng**, cuối đợt đếm số lần chẩn đoán đúng.
