# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Bài làm cá nhân — Vũ Văn Thắng (K5-L2, MSSV `2A202603239`)
- Số thành viên: 1 thành viên thực hiện cá nhân toàn bộ chuỗi 25 frame (`0–24`) chia 4 chặng gối (`0–4`, `4–9`, `9–15`, `15–24`) và đầy đủ các vai trò quản lý repo/ghép tệp, giữ guideline, giữ sổ ID, kiểm chéo QC và tổng hợp báo cáo.
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Trong buổi hiệu chỉnh độc lập trên frame `0` và frame `12`, đã rà soát toàn bộ đám mây điểm LiDAR kết hợp ảnh camera `rgb.jpg` để chốt 8 quy ước thống nhất trong [QUYET_DINH.md](../../QUYET_DINH.md), tránh sai lệch giữa các chặng:

1. **Phân lớp xe buýt trắng đỏ (`#5`):** Bộ 5 lớp của bài không có `Bus`, nên thống nhất xếp xe buýt (`9,20 × 2,45 × 2,75 m`) vào lớp `Truck` thay vì `Van`.
2. **Loại trừ xe đạp dựng không người:** Xe đạp khóa cạnh gốc cây và hàng xe đạp tại bãi đỗ phía sau không gán `Cyclist`; chỉ gán `#3 Cyclist` đang có người điều khiển trên đường (`0–13`).
3. **Hướng mũi khối (`yaw`):** Xe đỗ hoặc chạy ngược chiều lề trái (`#2` Mercedes A-Class, `#4` Van xanh, `#14` Mercedes SLK) bắt buộc đặt mũi `+X` hướng đúng đầu xe (`yaw ≈ π`), phân biệt với xe cùng chiều (`#1`, `#15`, `yaw ≈ 0`).
4. **Cao độ mặt đường dốc dọc chuỗi (`ground_z`):** Cao độ nền tăng từ `-1,89 m` (frame 13) lên `+0,52 m` (frame 24), do đó đo nền cục bộ theo từng frame tại vị trí `(x, y)` (phân vị 5% điểm nền lân cận bán kính `3,5 m`) để đặt `z_tâm = ground_z + dz/2`, giữ sai lệch đáy `≤ 0,10 m`.
5. **Ngưỡng khoảng cách và số điểm LiDAR:** Chỉ gán khi vật nhìn thấy trong `rgb.jpg`, tâm cách xe ghi hình `≤ 40,0 m` và có `≥ 10` điểm LiDAR trên thân vật (không tính tán cây).
6. **Xử lý che khuất hoàn toàn và ổn định kích thước Track:** Frame bị che kín `0` điểm như `#14` ở frame `20–21` được bỏ qua ở Phase 1 (Shape), nhưng nối thành một Track liên tục với cờ `Occluded (Q)` ở Phase 2; kích thước thật được đo từ frame rõ nhất và giữ cố định suốt vòng đời Track.

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu đối chiếu trực tiếp từ `tools/ghep.py` ở bản gốc ban đầu (`nop_bai/p*/goc/1.json..4.json`) và sau vòng kiểm chéo sửa lỗi (`nop_bai/p*/1.json..4.json`):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | `4` dòng (`290` khối) | `0` dòng (`292` khối, `0` Track) | Sót vật ở vùng che khuất/mép ảnh tại frame gối (`2` ca: `#15 Car` f9, `#13 Ped` f15) và sai lệch kích thước `> 15%` (`2` ca: `#4 Van` f4, `#14 Car` f15); vòng 2 bổ sung thêm `1` ca sót ở xa `#19 Ped` f20 |
| Phase 2 (`khac_biet_p2.csv`) | `5` dòng (`22` Track) | `0` dòng (`21` Track, `0` Shape rời, `292` khung hiện hữu + `21` khung `occluded` + `14` khung `outside`) | Thiếu hoặc chưa nối `gid` tại frame gối (`4` ca: `#15` tại f9, f10, f15 và Shape 1 frame `#13` tại f15) và kích thước Track lệch `> 15%` (`1` ca: `#4 Van` tại f4) |

## 4. Ba ca khó nhất

1. **Frame `0–24`, `gid = 5` (`Truck` — xe buýt trắng đỏ chạy phía trước giữa làn):**
   - *Vấn đề:* `GUIDELINE.md` chỉ có 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), không có lớp `Bus`; từ góc sau chỉ thấy phần đuôi xe nên dễ ước lượng thiếu chiều dài thật.
   - *Cách chốt và lý do:* Xếp vào `Truck` vì vượt ngưỡng `Van` (`4,8 × 1,9 × 2,0 m`) và phù hợp nhóm xe cỡ lớn; giữ kích thước cố định `9,20 × 2,45 × 2,75 m`, mũi hướng `+X` (`yaw = 0`), mở rộng đầy đủ phần thân phía trước theo chiều dài xe buýt thực tế.
2. **Frame `19–22`, `gid = 14` (`Car` Mercedes SLK) và frame `0–24`, `gid = 15` (`Car` hatchback xa):**
   - *Vấn đề:* Xe van xanh `#4` chạy ngược chiều cắt ngang che kín hoàn toàn `#14` ở frame `20–21` (`0` điểm LiDAR, khuất sau thân van trên ảnh), rồi `#14` lại hiện rõ từ frame `22–24`. Tương tự `#15` bị che gián đoạn nhiều đoạn (`2–4`, `8`, `11–17`) khiến bản đầu của Chặng 3 bị tách Track và sót `gid`.
   - *Cách chốt và lý do:* Phase 1 không gán ở frame bị che kín vì không thỏa điều kiện nhìn thấy và `≥ 10` điểm; sang Phase 2 hợp nhất toàn bộ thành `1` Track duy nhất (`gid = 14` cho `10–24`, `gid = 15` cho `0–24`), giữ kích thước không đổi, bật `Occluded (Q)` đúng tại các frame nội suy bị che và tắt lại ngay khi vật tái xuất hiện.
3. **Frame `14–24`, ranh giới `40 m` / `≥ 10` điểm (`gid = 21`, `gid = 4`) và mặt đường dốc thay đổi `z`:**
   - *Vấn đề:* Trên đoạn `f13–f24`, cao độ mặt đường tăng `2,41 m` (`-1,89 m → +0,52 m`), nếu đặt `ground_z` cố định hộp sẽ bị chìm hoặc lơ lửng. Ngoài ra `#21 Car` ở `x ≈ 55,8 m` nằm sát ngưỡng `40 m` (f20 đạt `40,1 m`, f21 đạt `39,6 m`), còn 2 người áo trắng phía sau `#15` chỉ đạt `< 10` điểm thân vật dưới tán cây.
   - *Cách chốt và lý do:* Áp dụng phép đo mặt đường cục bộ từng frame tại vị trí vật và giữ chặt chuẩn `≤ 40,0 m`, `≥ 10` điểm thân vật nên `#21` bắt đầu từ frame `21` (`39,6 m`, `25` điểm) và loại 2 người `< 10` điểm sau `#15`.

## 5. Tổng hợp đóng góp

Chi tiết phân công cá nhân và toàn bộ sản phẩm giao nộp nằm trong [TEAM.md](../../TEAM.md) và báo cáo cá nhân [2A202603239_VuVanThang.md](2A202603239_VuVanThang.md).

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. Bổ sung bảng quy đổi nhanh vào `GUIDELINE.md` cho các phương tiện đặc thù không nằm trong 5 nhãn chuẩn (ví dụ: xe buýt đô thị → `Truck`, xe máy không người → loại trừ tương tự xe đạp dựng).
2. Thêm mục hướng dẫn kiểm tra cao độ mặt đường cục bộ theo từng frame đối với đoạn đường có độ dốc, tránh sao chép giá trị `z` tĩnh giữa các frame xa nhau.
3. Nhấn mạnh quy tắc trong Phase 2: mọi vật xuất hiện đúng `1` frame ở đầu hoặc cuối chặng vẫn phải chuyển hoặc giữ dưới dạng Shape có điền đầy đủ `gid` khớp `SO_ID.csv` để `tools/ghep.py --track` ghép liền mạch qua ranh giới gối.
4. Chuẩn hóa quy trình đối chiếu 3 mặt chiếu (Trên / Hông / Trước) kết hợp lưới khoảng cách `10–40 m` trước khi đẩy lên CVAT để giảm thiểu ngay từ đầu lỗi sót vật ở vùng ranh giới và lỗi kích thước co ngắn khi bị che một phần.
