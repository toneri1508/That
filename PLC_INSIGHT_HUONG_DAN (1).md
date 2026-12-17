# PLC Insight — biết máy chạy thế nào mà không cần đứng nhìn máy

PLC Insight đọc chương trình IL và comment xuất từ GX Works2. Sau đó nó đọc tín hiệu trực tiếp từ PLC (MC protocol 3E, nhị phân, **chỉ đọc**) và tự rút ra những thông tin sau:
- Trình tự một chu kỳ: thứ tự các bước, mỗi bước xảy ra lúc mấy giây trong chu kỳ, dao động bao nhiêu.
- Thời gian chu kỳ (trung vị, p95) và năng suất.
- Lúc máy đứng: đang chờ bước nào, và tín hiệu nào trong chương trình đang chặn bước đó (truy ngược điều kiện từ IL cùng giá trị PLC hiện tại).
- Bất thường: chu kỳ chậm, thiếu bước, bước bị trễ.
- Ghi dữ liệu ra file CSV/JSON/Markdown để train AI hoặc vẽ giao diện sát thực tế.

Chương trình chỉ dùng lệnh đọc 0401 và 0403. Trong mã nguồn không có hàm ghi xuống PLC.

## 1. Chuẩn bị PLC (Q03UDV, cổng Ethernet trên CPU)
GX Works2 → PLC Parameter → **Built-in Ethernet Port Setting**:
- Communication Data Code: **Binary hoặc ASCII** đều được. Ở PLC Insight chọn ô **Mã** = Tự nhận (mặc định), hoặc chọn đúng Binary/ASCII. Ở chế độ Tự nhận, chương trình thử Binary trước; nếu PLC trả lời bằng ASCII hoặc im lặng thì tự chuyển. Kiểu đang dùng hiện ở thanh trạng thái.
- Open Setting: thêm 1 dòng với Protocol **TCP**, Open System **MC Protocol**, đặt Host Station Port No.
  - Ô port có thể đang nhập dạng HEX. Ví dụ nhập 1394 (HEX) thì cổng thật là 5012.
  - Mỗi dòng Open Setting chỉ cho **1 máy tính** nối vào cùng lúc. Nếu đã có chương trình khác (Node bridge, SCADA) dùng cổng đó, hãy tạo thêm 1 dòng với cổng khác cho PLC Insight.
- Ghi tham số xuống PLC rồi reset CPU. Việc này làm lúc máy dừng.

## 2. Xuất chương trình và comment
- Mở MAIN → **Edit → Write to CSV File** → được MAIN.csv.
- Global Device Comment → **Edit → Write to CSV File** → được comment.csv.
- Cũng nhận file IL dạng văn bản (mỗi dòng 1 lệnh) và file comment dạng `X1F|Comment`.

## 3. Chạy
- Bấm đúp **PlcInsight.exe**. Nếu máy chặn file exe lạ, bấm đúp **build.bat** để tự biên dịch bằng `csc.exe` có sẵn trong Windows, rồi chạy file exe vừa tạo.
- Bấm **Nạp chương trình…** chọn MAIN.csv, rồi **Nạp comment…** chọn comment.csv.
- Nhập IP PLC và cổng, đặt "Đọc mỗi" 50 ms, rồi bấm **Kết nối**.
- Tab **4 · Vận hành**: chọn tín hiệu bắt đầu chu kỳ (ví dụ Y78 báo dán xong) rồi bấm **Áp dụng**. Nếu không chắc, cho máy chạy vài chu kỳ rồi bấm **Tự đoán**.
- Bấm **● Ghi dữ liệu** để lưu phiên. Mỗi lần ghi tạo một thư mục `phien_ngày_giờ`.

Lần sau mở chương trình, nó tự nạp lại file và cài đặt cũ (lưu trong PlcInsight.ini).

## 4. Các tab
| Tab | Nội dung |
|---|---|
| 1 · Chương trình | Mỗi lệnh xuất kèm điều kiện dạng công thức (`·` = AND, `+` = OR, `/` = thường đóng, `↑` = sườn lên); vai trò từng thiết bị; ghi chú giới hạn phân tích |
| 2 · Tín hiệu | Giá trị trực tiếp, số lần đổi, % thời gian ON. Nhấp đúp 1 dòng để bỏ qua hoặc dùng lại tín hiệu đó. Có ô thêm thiết bị tay: `X0-X3F, D4100-D4140` |
| 3 · Sự kiện | Mọi lần đổi trạng thái, có thời điểm trong chu kỳ |
| 4 · Vận hành | Trạng thái máy, trình tự điển hình, **Đang chờ gì?**, danh sách đứng máy và bất thường |
| 5 · Biểu đồ thời gian | Giống logic analyzer: mỗi hàng một tín hiệu, vạch vàng = bắt đầu chu kỳ |
| 6 · Báo cáo | Báo cáo Markdown, có thể lưu cùng mô hình JSON |

## 5. Dữ liệu ghi ra (dùng cho AI)
| File | Nội dung |
|---|---|
| events.csv | Mỗi lần tín hiệu đổi: thời điểm (s), giờ, thiết bị, comment, cũ, mới, chu kỳ |
| samples.csv | Ảnh chụp toàn bộ tín hiệu mỗi N giây (đặt ở ô "Ghi mẫu mỗi"; 0 = tắt) |
| cycles.csv | Mỗi chu kỳ: thời gian, hợp lệ hay không, bất thường, chuỗi sự kiện kèm thời điểm |
| stops.csv | Mỗi lần đứng máy: bao lâu, đang chờ gì, chẩn đoán (dùng làm nhãn cho AI) |
| anomalies.csv | Chu kỳ chậm, thiếu bước, bước trễ |
| program_model.json | Chương trình đã phân tích: rung, điều kiện, thiết bị, comment, vai trò |
| sequence_model.json | Trình tự điển hình và thống kê thời gian |
| report.md | Báo cáo dễ đọc. Dán cho AI để hỏi về cải tiến, hoặc làm cơ sở vẽ HMI/SCADA |

Nút **Mở phiên đã ghi…** cho phép phân tích lại một phiên cũ mà không cần PLC. Thư mục `mau/phien_mo_phong` là phiên mẫu để thử ngay.

## 6. Thử khi không có PLC
Máy có Python thì chạy: `python tools\fake_plc_mc3e.py --fault 6` (thêm `--ascii` để giả PLC dùng mã ASCII). Sau đó trong PLC Insight nhập IP `127.0.0.1`, cổng `5013`, bấm Kết nối, và chọn Y78 làm tín hiệu bắt đầu chu kỳ. PLC giả chạy chu trình máy dán nhãn và cứ 6 chu kỳ lại gây một lỗi: X12 đến trễ, hoặc cảm biến X1F bị kẹt. Thêm `--dual` để chạy chế độ 2 nhãn.

## 7. Giới hạn cần biết
- PLC Insight đọc PLC theo chu kỳ (mặc định 50 ms). Xung ngắn hơn chu kỳ đọc có thể bị sót. Thời gian ghi nhận có sai số bằng thời gian một lần đọc (hiện ở thanh trạng thái).
- Không đọc được `U\G` (bộ nhớ đệm module) và địa chỉ có chỉ số Z. Các tiếp điểm loại này hiện dấu "?" khi chẩn đoán.
- Cây điều kiện không tính tới CJ/CALL (nhảy chương trình) và MC/MCR. Tab Chương trình liệt kê các chỗ như vậy.
- Thời gian timer quy đổi theo 100 ms/đơn vị (mặc định của Q).
- "Điều kiện chặn" là chỗ chương trình đang chờ, chưa chắc là nguyên nhân gốc. Ví dụ X12 = 0 có thể do cảm biến hỏng, do thùng chưa tới, hoặc do line trước dừng.
- Lần đầu chạy trên PLC thật, theo dõi scan time (SD520/SD526) để chắc việc đọc không làm chậm PLC. Mỗi lần đọc thường chỉ tốn 1–2 lệnh MC.
