# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N40_clip_083_hai.xml, N40_clip_083_trang.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hai ↔ trang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| crosswalk | polygon | 15 | 5 | 1 | 0,75 | 0,94 | 0,83 | — | — |
| lane | polyline | 14 | 5 | 0 | 0,74 | 1,00 | 0,85 | 6,1 | 0,43 |
| road_curb | polyline | 51 | 14 | 27 | 0,78 | 0,65 | 0,71 | 2,9 | 0,90 |
| traffic_sign | rectangle | 98 | 168 | 13 | 0,37 | 0,88 | 0,52 | — | — |

F1 gộp (micro): **0,60**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 14 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 14 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 98 | 0,28 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 178 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 14 | 2 | 0,0% | -0,929 | [-0,929; -0,929] | không dùng (< 0,667) |
| lane.color | 14 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 98 | 2 | 65,3% | 0,181 | [-0,025; 0,381] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hai | 0 | 219 | — |
| trang | 0 | 370 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N40_clip_083_hai.xml` · `aa999b3422a8bbe5de8124824adf7843b5edcf2618c2fc398f267e4746cb3fa4`
- `N40_clip_083_trang.xml` · `ec5339e1f61569736bfdae33c6882c7c80ca223d6388c79b923dbc3d4c3ec30c`

## IAA v1

- File: N40_clip_083_hai.xml, N40_clip_083_trang.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hai ↔ trang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| crosswalk | polygon | 15 | 5 | 1 | 0,75 | 0,94 | 0,83 | — | — |
| lane | polyline | 14 | 5 | 0 | 0,74 | 1,00 | 0,85 | 6,1 | 0,43 |
| road_curb | polyline | 51 | 14 | 27 | 0,78 | 0,65 | 0,71 | 2,9 | 0,90 |
| traffic_sign | rectangle | 98 | 168 | 13 | 0,37 | 0,88 | 0,52 | — | — |

F1 gộp (micro): **0,60**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 14 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 14 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 98 | 0,28 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 178 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 14 | 2 | 0,0% | -0,929 | [-0,929; -0,929] | không dùng (< 0,667) |
| lane.color | 14 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 98 | 2 | 65,3% | 0,181 | [-0,025; 0,381] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hai | 0 | 219 | — |
| trang | 0 | 370 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N40_clip_083_hai.xml` · `48e66bb738843adef430a814d396f0fb4f0233b60f4eaf8082e66bb9fbc2b2b3`
- `N40_clip_083_trang.xml` · `f6d842764ea754573f7b36a105e9816ec185033dc5322f1899e39eec2326f8fc`

## Phân tích bất đồng

1. **`clip_083 f0–f10` (`lane` `hai #2` vs `trang #2`):** `hai` gán `style=solid`, còn `trang` gán `style=dashed` do vạch tim đường bị mờ trên mặt nhựa. Dù độ lệch hình học nhỏ (1,4–2,7 px ở f0–f10; TB toàn clip 6,1 px), bất đồng thuộc tính làm `kappa lane.style = 0,00` và `α = -0,929`. Nhóm đã phân loại triage B và lập `CR-02` (`R-CURB-01`, đang chờ duyệt).
2. **`clip_083 f24` (`traffic_sign` `hai #6` vs `trang #5` & mật độ biển xa):** `hai` gán `group=prohibitory`, còn `trang` gán `group=information` (IoU 0,72); đồng thời `trang` gán cả biển ở xa từ `f0` (`370` track-frame) trong khi `hai` chỉ gán từ `f12` (`219` track-frame), tạo `168 FP` làm `F1 traffic_sign = 0,52`, `kappa group = 0,28` và `α = 0,181`. Nhóm lập `CR-01` (`R-SIGN-01`, đang chờ duyệt) quy định ngưỡng kích thước `≥ 15 px` và thống nhất nhóm biển.
3. **`clip_083 f24–f34` (`road_curb` `#0`, `#1`):** `hai` bỏ trống các frame bị xe máy đỗ che (`f24–f29`, `f30–f34`) tạo `7` cảnh báo `QCV-24`, trong khi `trang` kết thúc đoạn sớm hơn, kéo `F1 road_curb = 0,71` (`Recall = 0,65`). Nhóm lập `CR-03` (`R-TRK-02`, đang chờ duyệt) quy định giữ track và bật `occluded=1` khi bị che ngắn; vì cả 3 CR đang `chờ duyệt`, số liệu v0→v1 giữ nguyên.

