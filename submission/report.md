# Báo cáo Day 21 · DMS — Nhóm 79 (gói `day21-g03`)

## 1. Dữ liệu và phạm vi

- 3 clip tổng hợp 480 frame @30 fps: `g03-c1` (mệt mỏi, `synthetic_rgb`), `g03-c2` (mất tập trung, `simulated_gray`, không phải NIR), `g03-c3` (che khuất, `synthetic_rgb`).
- 12 ảnh landmark: 9 ảnh tổng hợp và 3 ảnh LaPa (`c1r` quay nghiêng, `c2r` bị che, `c3r` biểu cảm).
- Quyền dữ liệu: `perm-synth-0001` (CC0 tổng hợp), `lapa-licence-teaching` (chỉ giảng dạy, bài nộp không chứa ảnh).
- M1 gán c1, c3; M2 gán c2 và bản độc lập c1-r2.

## 2. Ca khó và cách xử lý

| Clip / ảnh | Frame / điểm | Tình huống | Nhãn đã chọn | Căn cứ |
|---|---|---|---|---|
| g03-c1 | 18–33 và 71–85 | Nhắm mắt 16 frame so với 15 frame | Chỉ 18–33 là `eyes_closed_event` | §4.2: ≥ 16 frame |
| g03-c1 | 126–154 | Há miệng to 29 frame | `mouth=yawn`, không có `yawn_event` | §4.2: yawn ≥ 30 frame |
| g03-c1 | 188–193 | Chỉ mắt trái (theo ảnh) nhắm | `eye=unknown`, `review_reason=asymmetric` | §4.1 |
| g03-c1, c3 | 466–479, 472–479 | Nhắm mắt bị cắt ở cuối clip | `true` + `partial_event`, công cụ ghi `pending` | §4.2 |
| g03-c2 | 99–128 | Cúi đầu nhìn điện thoại đúng 30 frame | `gaze=phone`, `phone_event` | §4.1, §4.2 |
| g03-c2 | 155–177, 206–230 | Chỉ mắt nhìn xuống so với cúi cả đầu | Lần lượt `head=front` và `head=down` | §4.1 |
| g03-c3 | 174–192, 228–254, 296–394 | Tay, vật che mắt, khẩu trang | `occluded`; event tương ứng `unknown` | §4.2: bằng chứng không quan sát được |
| g03-c1r | `mattrai`, `longmaytrai` | Mặt quay nghiêng, phía xa khó thấy | `occluded` + `pose` | §4.3 |
| g03-c2r | Mắt, lông mày | Không thấy sau kính | `outside` + `glasses` (xem hạn chế) | §4.3 |

## 3. Số liệu trước và sau

| Tầng | Mẫu số | Lỗi lượt 1 | Tỉ lệ | Lỗi còn lại | Tỉ lệ |
|---|---:|---:|---:|---:|---:|
| A_state_frames | 1429 | 83 | 5,8 % | 0 | 0 % |
| A_landmark_points | 600 | 200 | 33,3 % | 26 | 4,3 % |
| B_events | 5 | 0 | 0 % | 0 | 0 % |

- Flag lượt 1: 11 (5 `error`, 6 `review`): `BAD_GROUP` 4, `VISIBILITY_MIN` 3, `EVENT_DURATION` 2, `EYE_AGGREGATE_MISMATCH` 1, `UNKNOWN_NO_REASON` 1.
- Flag lượt 2: 10 (5 `error`, 5 `review`): `MISSING_POINT_ID` 4, `BAD_GROUP` 1, `VISIBILITY_MIN` 3, `EVENT_DURATION` 2. Năm `error` đều do một ảnh (`g03-c2r`); năm `review` đã xem và kết luận `false_positive`.
- Review log có 15 dòng: 8 `fixed`, 6 `false_positive`, 1 `confirmed`. Bốn dòng là lỗi phát hiện bằng mắt mà `check` không bắt (hai đoạn `head` sai, lông mày lệch, điểm `outside`).

**Quyết định:**

- **Lượt 1: Hold**, vì chưa phân xử bất đồng. Xét riêng tỉ lệ thì cũng không đạt: thiếu group ở cả 4 ảnh của một người là lỗi hệ thống (landmark 33,3 %).
- **Sau sửa: Hold.** Cả ba tầng đã ≤ 5 %, nhưng `g03-c2r` còn thiếu 4 cụm trong export nên độ phủ chưa đủ. Cần group 4 skeleton này, export và `check` lại trước khi Release.

## 4. Đồng thuận và phân xử (c1)

Bản c1-r2 được export trước khi M2 nhận review log và trước khi nhãn c1 được push, nên hai bản độc lập.

| Trường | Đồng thuận | Cohen kappa |
|---|---:|---:|
| `eye_left` / `eye_right` / `eye` | 97,7 % / 99,0 % / 98,7 % | 0,92 / 0,96 / 0,95 |
| `mouth` | 82,3 % | 0,43 |
| `head`, `gaze` | 100 % | không tính (một lớp) |

`agreement.json` báo `frame_error_rate = 1.0` và 150/150 điểm landmark lỗi. Hai con số này do bản r2 **thiếu nhãn**, không phải bất đồng: ba thuộc tính event để `unknown` ở mọi frame, và 3 ảnh không có face box nên công cụ không ghép được mặt. So trực tiếp theo tên ảnh và ID điểm (ngoài công cụ): 150 điểm, lệch trung bình 2,4 px, tối đa 7,2 px, 142 điểm ≤ 5 px, `visibility` trùng 150/150. Tám điểm lệch hơn 5 px (môi trong và một phần mắt phải) chưa phân xử.

| Frame | M1 | M2 (r2) | Quyết định | Căn cứ |
|---|---|---|---|---|
| 70 | `eye=half` | `eye=open`, hai mắt `half` | `half` | Quy tắc tổng hợp `eye` |
| 70–125 | `mouth=closed` | `talk` | `closed` | Miệng ngậm và đứng yên |
| 126–154 | `yawn` | `other_open` | `yawn` | Há to liên tục; đây là trường hợp dễ tranh luận nhất |
| 188–193 | mắt trái `closed` | `open` | `closed` | Frame 190 thấy một mắt nhắm |
| 237–241 | `half`/`closed` | `open` | Giữ M1 | Chớp mắt ngắn, thấy ở frame 239 |

Về event: các đoạn `eye=closed` của bản r2 trùng 18–33, 71–85, 466–479, nên bằng chứng state của hai người cho cùng kết luận event.

## 5. Hạn chế

- Nhóm 2 người: phân xử do M1 làm, M2 chưa tham gia, không có người thứ ba.
- Bản độc lập thiếu event và face box, nên không có đồng thuận chính thức cho event và landmark.
- `g03-c2r` còn 4 cụm chưa group. 26 điểm đó để `outside`; ảnh thật được chấm theo vị trí nên các điểm này có thể bị tính sai.
- Đồng thuận chỉ đo trên c1 và 3 ảnh tổng hợp; c2, c3 và ảnh LaPa chỉ có một người gán.
- c1, c3 và 2 ảnh LaPa được gán sơ bộ bằng MediaPipe chạy trên máy rồi duyệt trên CVAT, nên bản c1 có thể mang thiên lệch của model.
- `check` chỉ kiểm quy tắc, không đo accuracy so với gold. Media tổng hợp không đại diện cho camera DMS thật.
