# Exit ticket và retro · Day 20

## Tự chấm (7 điểm)

### `devdanqtuan` (Tuan — đại diện nhóm N40)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** Cả `F1 micro = 0,60 → 0,60`, `kappa traffic_sign.group = 0,28 → 0,28`, `α traffic_sign.group = 0,181 → 0,181` (CI 95% `[-0,025; 0,381]`) và `ID switch = 0,00 → 0,00 / 100 track-frame` đều giữ nguyên giữa v0 và v1 vì cả 3 CR (`CR-01`, `CR-02`, `CR-03`) đang ở trạng thái `chờ duyệt`, chưa được áp dụng vào `guideline_v1.pdf`. So với `team-gold`, `hai` đạt `F1 = 0,62` (`5,2/15` điểm) và `trang` đạt `F1 = 0,98` (`15,0/15` điểm), trung bình `10,1/15`.
2. **Quy tắc / ca biên khó xử lý nhất:** `R-SIGN-01` (`CR-01`) về ngưỡng gán biển báo ở xa/góc hẹp và mặt sau biển ở rìa khung hình, minh họa tại `clip_083 f24` (`hai #6` vs `trang #5` lệch `group` và `168 FP` làm `F1 traffic_sign = 0,52`) và `clip_354 f0` (`#4 traffic_sign` cắt nửa mặt sau biển tròn, `EC-03`).
3. **Quyết định của nhóm:** **`⏸ Hold`** — dựa trên mẫu kiểm `63` nhãn hợp lệ (≥ 60, phủ đủ `7/7` clip bắt buộc): `0` lỗi nặng, `2` lỗi chính (`2/63 = 3,2% ≤ 5%`: `clip_083 #10 f20` và `clip_004 #3 f25` đều `QCV-21`), `5` lỗi nhẹ (`QCV-23`), nhưng còn `1` ca mơ hồ chờ duyệt CR (`clip_354 f0 #4`, `EC-03`).

## Retro nhóm (3 điểm)

1. **Bước muốn giữ lại:** Kiểm tra tự động bằng `svmlab.check_tracks` và đối chiếu `svmlab.iaa_video` trước khi phân xử, giúp phát hiện nhanh các lỗi cụ thể theo frame (`7` cảnh báo `QCV-24` ở `clip_083_hai` và `9` cảnh báo `QCV-21` ở `clip_083_trang #10`) và định lượng bất đồng `kappa = 0,00 / 0,28`.
2. **Bước mất thời gian / bất đồng nhiều nhất:** Thống nhất phạm vi gán các biển báo nhỏ ở xa và cách gán nhãn khi vật bị xe máy đỗ che khuất trên `clip_083`, đồng thời đồng bộ lại file export CVAT giữa các máy thành viên để không trùng `job id`.
3. **Thay đổi ở lần sau:** Toàn nhóm thống nhất dùng chung một project/instance CVAT ngay từ đầu buổi với task đặt tên chuẩn `N40_clip_XX_bidanh`, do Data lead (`devdanqtuan`) kiểm soát; gửi CR ngay sau 15 phút đầu của Task 4 để kịp nhận duyệt trước khi gán vòng 2.
