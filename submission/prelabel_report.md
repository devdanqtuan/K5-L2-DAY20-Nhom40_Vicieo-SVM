# Báo cáo pre-label

- Model: YOLOE-26s-seg
- Pre-label: N40_clip_354_model.xml (12 track)
- Đã sửa: N40_clip_354_review.xml (12 track)
- Đã review: 12/12 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 3 (25%) | 9 (75%) | 9 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #0 | traffic_light | f0–f49 | 50 |
| #1 | traffic_light | f0–f49 | 50 |
| #4 | traffic_sign | f0–f49 | 50 |
| #6 | traffic_sign | f0–f49 | 50 |
| #7 | traffic_sign | f0–f49 | 50 |
| #8 | crosswalk | f0–f49 | 50 |
| #9 | drivable | f0–f49 | 50 |
| #10 | road_curb | f0–f49 | 50 |
| #11 | drivable | f0–f49 | 50 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 0 | 3 | traffic_light | hình, thuộc tính |
| edit | 1 | 2 | traffic_light | hình, thuộc tính |
| edit | 2 | 5 | traffic_sign | lớp, hình, thuộc tính |
| delete | 3 | — | traffic_light | — |
| delete | 4 | — | road_curb | — |
| delete | 5 | — | traffic_light | — |
| delete | 6 | — | traffic_sign | — |
| delete | 7 | — | lane | — |
| delete | 8 | — | traffic_light | — |
| delete | 9 | — | traffic_light | — |
| delete | 10 | — | traffic_sign | — |
| delete | 11 | — | traffic_light | — |
