# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 (Vòng 1) | Vũ Văn Thắng (tự kiểm Chặng 1, `0–4`) | 4 | `Van` xanh lam (`36.3, 3.4`) | Chiều rộng đặt dư 19% (`2,28 m` thay vì `1,92 m` chuẩn VW T4) khiến `khac_biet_p1_goc.csv` báo lệch kích thước > 15% với Chặng 2. | Đã sửa về `1,92 m` trong `1.json` |
| Phase 1 (Vòng 1) | Vũ Văn Thắng (tự kiểm Chặng 2, `4–9`) | 9 | `Car` hatchback đen xa (`38.8, 6.6`) | Sót do bị xe van và tán cây che một phần ở cự ly 31,4 m (`17` điểm LiDAR), gây sai khác `chỉ người 3 gán` trong `khac_biet_p1_goc.csv`. | Đã bổ sung khối khít thân xe vào `2.json` |
| Phase 1 (Vòng 1) | Vũ Văn Thắng (tự kiểm Chặng 3, `9–15`) | 15 | `Car` Mercedes SLK (`28.1, 7.1`) | Co chiều dài xuống 80% (`3,28 m`) theo cụm điểm nhìn thấy trước đầu xe van và đặt `occlusion=1`, lệch > 15% so với Chặng 4. | Đã khôi phục chiều dài thật `4,10 m` và `occlusion=2` trong `3.json` |
| Phase 1 (Vòng 1) | Vũ Văn Thắng (tự kiểm Chặng 4, `15–24`) | 15 | `Pedestrian` áo trắng (`23.4, -8.8`) | Sót ở mép phải khung hình (`u ≈ 1180`, `truncated=có`, còn `148` điểm LiDAR), gây sai khác `chỉ người 3 gán` tại frame gối 15. | Đã bổ sung khối với `truncated=có` vào `4.json` |
| Phase 1 (Vòng 2) | Vũ Văn Thắng (soát bổ sung Chặng 4, `15–24`) | 20 | `Pedestrian` xa lề phải (`48.1, -5.2`) | Sót ở lượt kiểm đầu do ở khoảng cách 33,2 m bị cột biển báo trạm buýt che nhẹ (còn `18` điểm LiDAR, thấy rõ trên ảnh). | Đã bổ sung khối với `occlusion=2` vào `4.json` |
