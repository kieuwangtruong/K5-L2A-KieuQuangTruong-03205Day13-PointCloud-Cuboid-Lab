# Báo cáo Day 13 — Kiều Quang Trường, 2A202603205

> Xoá mọi dấu TODO và dòng gợi ý (dòng bắt đầu bằng `>`). Mỗi con số lấy từ **bảng A** hoặc **phiếu tự kiểm** trong `submission/`, kèm đơn vị (m, °). Ảnh để trong `report/individual/images/` (nộp LMS trong file zip, không commit); trong báo cáo chỉ ghi **tên file ảnh**. Báo cáo này nằm trên repo public: không chép biển số, chữ trên biển hiệu hay biển chỉ đường, tên đường, địa danh; nhắc tới bạn khác thì ghi MSSV, không ghi họ tên. Cả báo cáo ~2 trang.

## 1. Kết luận trước
Task `D13-2A202603205`, Job `#27`. Môi trường Windows, CVAT `2.82.1`. Danh sách frame được ghi theo thứ tự trong mục 2.

- **Điều kiện làm bài** — Trình duyệt Google Chrome. TODO(học viên): MSSV bạn ngồi cạnh.
- **Kết quả** — TODO(học viên): tổng số cuboid, frame ít cuboid nhất và lý do quan sát được, số cuboid có cờ tự kiểm. Đối chiếu với Bảng A và phiếu tự kiểm sau lần `sync` cuối.
- **Tự đánh giá** — TODO(học viên): phần tin nhất và phần còn yếu nhất, kèm lý do ngắn.

- Kéo chuột trái trong Perspective để xoay sang góc nhìn từ trên xuống, kéo chuột phải để dời khung và dùng con lăn để chỉnh tầm nhìn.
- Chọn nhãn và **Shape** rồi nháy đúp để đặt hộp. Chỉnh tâm, chiều dài, chiều rộng và yaw ở **Top**. Kiểm chiều cao và đáy ở **Side** và **Front**.
- Bật **Appearance → Cuboid orientation** để thấy vạch đỏ chỉ hướng của cuboid. Chạy `python scripts/lab.py preview` để xem hình chiếu trên ảnh camera.

## 2. Đọc frame (Bước 2)
Ảnh hai frame đọc kỹ:

- `s01f10` — `t1-s01f10-3d.png`, `t1-s01f10-top.png`.
- `s01f38` — `t1-s01f38-3d.png`, `t1-s01f38-top.png`.

Trong hệ VF, phía trước xe là −y, +x sang trái xe và +y ra sau xe. Đối chiếu cam01 để xác định các hướng này trên từng ảnh Top rồi đánh dấu trực tiếp trên ảnh.

| Frame | Cạnh trước (−y), hướng +x và +y trên ảnh Top | Mặt đường (phẳng/dốc, độ thấp so với LiDAR) | Vật xa nhất đọc được và khoảng cách | Hướng camera không thấy | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|---|
| `s01f10` | Phía trước ở cạnh trên (−y), +x sang trái ảnh, +y xuống dưới | TODO(học viên) | | | | | |
| `s01f38` | Phía trước ở cạnh trên (−y), +x sang trái ảnh, +y xuống dưới | TODO(học viên) | | | | | |

- **Chỉ camera** — TODO(học viên): ba chi tiết thực tế, ghi frame và camera cho từng chi tiết.
- **Chỉ LiDAR** — TODO(học viên): ba chi tiết thực tế, ghi frame và vị trí của vật hoặc cụm điểm.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f27` | TODO(học viên) | |
| `s02f53` | TODO(học viên) | |
| `s03f25` | TODO(học viên) | |
| `s03f52` | TODO(học viên) | |
| `s04f17` | TODO(học viên) | |
| `s04f47` | TODO(học viên) | |
| `s05f12` | TODO(học viên) | |
| `s05f46` | TODO(học viên) | |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh `t2-a-car.png` và `t2-b-bus-truck.png` lấy ở `s01f10`. Ảnh `t2-c-ped-cyclist.png` lấy ở `s01f38` vì frame đầu thiếu Cyclist.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | `s01f10`, `5` | Car | TODO(học viên) | | | |
| (b) xe buýt hoặc xe tải | `s01f10`, `1` | Truck | TODO(học viên) | | | |
| (c) người đi bộ hoặc xe hai bánh | `s01f38`, `7` | Cyclist | TODO(học viên) | | | |

- **Vòng hiệu chuẩn** — TODO(học viên): điểm lệch quan sát được (tâm, kích thước hoặc yaw) và cách hiểu guideline mà lớp đã chốt.
- **Vật bỏ qua** — TODO(học viên): frame, vị trí, mô tả và loại nghi vấn như `UNCERTAIN_CLASS` hoặc `LOW_VISIBILITY`. Ghi “không có” nếu thực tế không bỏ qua vật nào.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Ảnh được chụp trong Job `#27` của task cá nhân `D13-2A202603205`. Nguyên nhân ghi là **giả thuyết**.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s05f46` · `t4-1-bong-che.png` | TODO(học viên) | | |
| 2. Thưa ở xa | `s01f10` · `t4-2-thua-o-xa.png` | TODO(học viên) | | |
| 3. Phản xạ thấp / ít điểm bất thường | `s03f52` · `t4-3-phan-xa-thap.png` | TODO(học viên) | | |
| 4. Điểm lạ | `s02f53` · `t4-4-diem-la.png` | TODO(học viên) | | |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy số đo từ `D13-2A202603205-bangA.csv` và số điểm từ cột `points_in` của `D13-2A202603205-tukiem.csv`. Ghép hai bảng theo `frame` và `idx`. So z đáy với mốc mặt đường khoảng −1,7 m. Đáy lệch lên hoặc xuống quá 0,3 m cần kiểm lại ở Side và Front.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy = z − h/2 (m) | dist_m (m) | r = √(x²+y²+z²) (m) | yaw_deg (°) | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| TODO(học viên) | | | | | | | |
| TODO(học viên) | | | | | | | |
| TODO(học viên) | | | | | | | |

| Cực trị theo `dist_m` | Cuboid (frame, idx, class) | `dist_m` (m) | r (m) |
|---|---|---:|---:|
| Gần nhất | TODO(học viên) | | |
| Xa nhất | TODO(học viên) | | |

- **Kích thước** — TODO(học viên): ghi `frame`, `idx`, dài × rộng × cao (m) của một người đi bộ hoặc xe hai bánh và một xe con. So với dòng tương ứng của bảng 4.3, nêu chiều nào ngoài khoảng và lý do quan sát được.
- **Hướng** — TODO(học viên): ghi `frame`, `idx`, `yaw_deg` của một xe cùng chiều phía trước và một xe ngược chiều nếu có. Đối chiếu ảnh camera và so với mốc 270° và 90° tương ứng.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | `dist_m` (m) | Số điểm (`points_in`) |
|---|---|---|
| TODO(học viên) | | |
| TODO(học viên) | | |
| TODO(học viên) | | |
| TODO(học viên) | | |

- **Xu hướng mật độ** — TODO(học viên): so sánh hai cuboid, ghi tỉ số khoảng cách và số điểm. Đối chiếu với trung vị của xe con trong slide bài giảng (1.968 điểm ở 0–10 m, 718 ở 10–20 m, 214 ở 20–30 m, 72 ở 30–40 m và 19 ở 60–80 m).
- **Cuboid đã sửa** — Đã chỉnh yaw của cuboid `s01f10`, `idx 5`. TODO(học viên): ghi `frame`, `idx` và thay đổi của cuboid thứ hai.
- **Cảnh báo giữ nguyên** — TODO(học viên): với mỗi trường hợp, ghi `frame`, `idx`, cảnh báo và căn cứ từ point cloud hoặc ảnh camera.

**Kiểm dài/rộng.** Với trường hợp còn cờ `length < width` trong bản xuất cuối, đối chiếu vạch đỏ ngắn ở **Top** với trục dọc thân và đầu xe trên ảnh camera. Ghi kết quả kiểm vào phần tự kiểm trên.

**Kiểm chéo** — MSSV người kiểm `2A202603132`. TODO(học viên): ghi hai số đã đối chiếu với Bảng A, kết quả khớp hay lệch và thay đổi đã thực hiện nếu có.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

TODO(học viên): giải thích vì sao nhãn 3D đo bằng mét và vì sao vật thưa điểm cần quy tắc riêng, xét từ phía mô hình học trên nhãn.

- **Công cụ** — ChatGPT/Codex.
- **Câu hỏi chính** — Cách dùng CVAT, kiểm tra thiết lập và chuẩn bị tệp nộp.
- **Kết quả hỗ trợ** — Đối chiếu task và danh sách frame, chuẩn bị các hàng trong mẫu báo cáo, khắc phục lỗi cài SDK, tra hướng dẫn kiểm cảnh báo dài/rộng, đồng bộ bản xuất từ job đã lưu và hỗ trợ chụp ảnh minh chứng cục bộ theo quy cách nộp.

TODO(học viên): ghi điều còn chưa chắc và lỗi phát hiện sau hạn bằng lời, theo quy định của lab.
