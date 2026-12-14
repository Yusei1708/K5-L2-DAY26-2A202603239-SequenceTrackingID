# Báo cáo cá nhân — Vũ Văn Thắng - 2A202603239

## 1. Thông tin thành viên

- Họ tên: Vũ Văn Thắng
- MSSV: `2A202603239`
- Email: `143771863+Yusei1708@users.noreply.github.com`
- Lớp / Level: `K5-L2`
- STT trong nhóm (tệp chặng): `1` (làm cá nhân, tự đảm nhiệm đủ cả 4 tệp chặng `1.json`, `2.json`, `3.json`, `4.json`)
- Khúc phụ trách (frame): Toàn bộ chuỗi 25 frame `0–24` (Chặng 1: `0–4`, Chặng 2: `4–9`, Chặng 3: `9–15`, Chặng 4: `15–24`)
- Vai trò trong nhóm: Cá nhân đảm nhiệm toàn bộ các vai trò (Quản lý repo/ghép tệp, Giữ guideline, Giữ sổ ID, Kiểm chéo QC và Viết báo cáo)

## 2. Phần việc phụ trách

Do thực hiện bài lab theo hình thức cá nhân, tôi trực tiếp đảm nhiệm trọn vẹn quy trình 2 pha trên toàn bộ `25` frame (`000000.pcd` đến `000024.pcd` kèm ảnh `rgb.jpg` `1224×370`), tổ chức dữ liệu theo đúng cấu trúc 4 chặng gối 1 frame của `tools/ghep.py`, quản lý sổ quyết định, sổ ID tập trung, kiểm chéo 2 vòng và xác thực hình học đa góc trên CVAT local trước khi tổng hợp báo cáo.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự kiểm tra toàn cảnh LiDAR BEV và ảnh `rgb.jpg`, chốt `8` quy ước cốt lõi trong `QUYET_DINH.md`: xếp xe buýt trắng đỏ (`#5`) vào `Truck`, loại bỏ xe đạp dựng không người, định chuẩn mũi `+X` đúng đầu xe cho các xe ngược chiều (`#2`, `#4`, `#14`), đo `ground_z` cục bộ theo độ dốc mặt đường (`-1,89 m → +0,52 m`), siết ngưỡng `≤ 40,0 m` và `≥ 10` điểm LiDAR, phân biệt cách xử lý che khuất hoàn toàn giữa Phase 1 và Phase 2, và giữ cố định kích thước khối theo frame rõ nhất.
- **Phase 1 (cuboid):** Tạo task `P1` trên CVAT local từ `cvat/d26_nhom_backup.zip`, gán 4 chặng bản gốc vào `nop_bai/p1/goc/1.json..4.json` (`290` khối, `4` sai lệch trong `khac_biet_p1_goc.csv`), hoàn thiện và ghép qua `tools/ghep.py` thành `nop_bai/p1/1.json..4.json` và `nop_bai/p1/nhom.json` đạt `292` khối Shape sạch (`0` Track, `0` dòng sai lệch), khóa mốc `Phase 1` trên Git.
- **Kiểm chéo & sửa lỗi:** Tự rà soát 2 vòng cho cả 2 pha và ghi đầy đủ vào `KIEM_CHEO.md`: sửa lỗi kích thước `#4 Van` tại frame 4 (`2,28 m → 1,92 m`), bổ sung `#15 Car` bị che ở frame 9 (`38.8, 6.6`), khôi phục chiều dài thật `#14 SLK` tại frame 15 (`3,28 m → 4,10 m`), bổ sung `#13 Pedestrian` ở mép phải frame 15 (`truncated=có`), bổ sung `#19 Pedestrian` ở frame 20 (`48.1, -5.2`), đồng thời khắc phục toàn bộ `5` lỗi thiếu/lệch `gid` và kích thước trong `khac_biet_p2_goc.csv` để đạt `0` dòng lỗi khi chạy `tools/ghep.py --track`.
- **Phase 2 (tracking & `gid`):** Dựng task `P2` từ `nhom_p1.zip`, gộp cuboid thành `21` Track liên tục và cấp `gid` nguyên dương `1..21` khớp tuyệt đối với `SO_ID.csv`; lưu bản đầu `nop_bai/p2/goc/1.json..4.json`, sửa hoàn thiện `nop_bai/p2/1.json..4.json`, ghép tạo `nop_bai/p2/nhom.json` (`21` Track, `0` Shape rời, `292` khung hiện hữu + `21` khung `occluded=true` + `14` khung `outside=true`, độ lệch kích thước `0,000 m`), rồi import kiểm chứng lại trên CVAT local (`P2-merged`, chế độ `Color by -> Instance`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json..4.json`, `nop_bai/p2/goc/1.json..4.json`
- Bản sau sửa và bản ghép nhóm: `nop_bai/p1/1.json..4.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/1.json..4.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

1. **Tự đánh giá:** Hoàn thành trung thực toàn bộ khối lượng 25 frame ở cả Phase 1 và Phase 2 theo đúng chuẩn chia 4 chặng gối của `tools/ghep.py`, giữ nguyên `nop_bai/p1/` sau mốc `Phase 1`, đạt `0` sai lệch ghép ở cả hai pha và khớp 100% giữa `21` Track của `nop_bai/p2/nhom.json` với `SO_ID.csv`.
2. **Bài học rút ra:** Việc đối chiếu đồng thời BEV chia lưới mét và hình chiếu 3D lên ảnh `rgb.jpg` theo từng frame là bắt buộc để không đặt nhầm chiều `yaw` xe ngược chiều và không bỏ sót vật ở ranh giới `40 m` hay bị che sau vật cản lớn như `#14` sau `#4`. Ngoài ra, duy trì kích thước hộp cố định và bật/tắt `Occluded (Q)` đúng frame tái xuất hiện giúp loại bỏ hiện tượng giật khung hoặc tách ID nhầm trên chuỗi dài.
