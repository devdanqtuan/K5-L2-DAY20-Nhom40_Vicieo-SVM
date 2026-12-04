# So với team-gold và quyết định

Team-gold: `N40_clip_083_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N40_clip_083_hai | 0,62 | 5,2 | 0 | 0,00 |
| N40_clip_083_trang | 0,98 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N40_clip_083_hai | crosswalk | 15 | 1 | 5 | 0,83 |
| N40_clip_083_hai | lane | 14 | 0 | 5 | 0,85 |
| N40_clip_083_hai | road_curb | 51 | 27 | 14 | 0,71 |
| N40_clip_083_hai | traffic_sign | 100 | 11 | 157 | 0,54 |
| N40_clip_083_trang | crosswalk | 20 | 0 | 0 | 1,00 |
| N40_clip_083_trang | lane | 19 | 0 | 0 | 1,00 |
| N40_clip_083_trang | road_curb | 65 | 0 | 0 | 1,00 |
| N40_clip_083_trang | traffic_sign | 255 | 11 | 2 | 0,98 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N40_clip_083_hai | lane.style | 14 | 0,00 |
| N40_clip_083_hai | lane.color | 14 | — |
| N40_clip_083_hai | traffic_sign.group | 100 | 0,28 |
| N40_clip_083_trang | lane.style | 19 | — |
| N40_clip_083_trang | lane.color | 19 | — |
| N40_clip_083_trang | traffic_sign.group | 255 | 0,76 |

## Phiếu QC 2

Mẫu kiểm: 63 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 2 (3,2%) · lỗi nhẹ: 5 · ca mơ hồ chờ duyệt: 1

**Quyết định: ⏸ Hold** — lý do: còn 1 ca mơ hồ chưa được duyệt.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_083 | 9 | 361 | Đã lấy mẫu |
| clip_004 | 9 | 160 | Đã lấy mẫu |
| clip_023 | 9 | 142 | Đã lấy mẫu |
| clip_126 | 9 | 79 | Đã lấy mẫu |
| clip_226 | 9 | 135 | Đã lấy mẫu |
| clip_289 | 9 | 950 | Đã lấy mẫu |
| clip_354 | 9 | 500 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `N40_clip_004_ngan.xml` · `af047ce3db8cc390bec0fa7570218182ca98b00e85c1ea6c4082769bcaa5b3d9`
- `N40_clip_023_ngan.xml` · `14b3a8bf314c3da66a4bea01bdca81a332987e8a8202f60af290bdcf2e947510`
- `N40_clip_083_hai.xml` · `48e66bb738843adef430a814d396f0fb4f0233b60f4eaf8082e66bb9fbc2b2b3`
- `N40_clip_083_team-gold.xml` · `89395ec6896f6df5a4dca4fcd52331fff219f310d207ac0be22516d945c59bc4`
- `N40_clip_083_trang.xml` · `f6d842764ea754573f7b36a105e9816ec185033dc5322f1899e39eec2326f8fc`
- `N40_clip_126_hanh.xml` · `f54b4039fe39200f1a0f143d344f3e7b85e9c0de8085f4ea3ebb4885ed120320`
- `N40_clip_226_hanh.xml` · `4077e3c592a5667836c01bb2e1f4b7fdfad19f6524f4bb56a4bca348d4245ad5`
- `N40_clip_289_Tuan.xml` · `225e92a23c31b1597b7d9b8fca6f51af97f225db9010a537ef3324cdd185cc40`
- `N40_clip_354_Tuan.xml` · `57e79dae89605b4c01bf301d573de9a11745bafa7a72055846ce53dd5948ab03`
- `qc2_sheet.csv` · `a67b21375fb2d2031e87e62e8e3dcc7231a4da2936e006d8d475b2ee68af4ee6`
