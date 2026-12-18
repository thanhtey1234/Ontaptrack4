# Day 21: Sensors, Coordinate Frames & Time

> Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception · CS06 · Thứ 2 07/12/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (tổng hợp từ transcript video + text slide để học với NotebookLM / hệ thống kiến thức)

## Cách dùng file này
- Phần I: Tóm tắt hệ thống theo slide (khung kiến thức, công thức, quy trình).
- Phần II: Transcript đầy đủ từng video (lời giảng chi tiết).

## Mục lục video
- 1. 1. Hai con số lệch (PT4M6S)
- 2. 2. Cảm biến (PT6M45S)
- 3. 3. Camera → pixel (PT8M39S)
- 4. 4. Hệ toạ độ (PT12M39S)
- 5. 5. Thời gian (PT8M13S)
- 6. 6. Khớp và báo cáo (PT4M49S)

---

# PHẦN I — TÓM TẮT HỆ THỐNG (từ slide)


### Slide 1

- AI20K · L3–L4 · TRACK 4 · BUỔI 06
- Cảm biến, hệ toạ độ và thời gian
- Robot cần biết mỗi số đo đến từ đâu, nằm ở đâu trong không
- gian và được ghi lúc nào.
- VinUniversity · 2026

### Slide 2

- NỐI TIẾP
- Từ pixel đến mét: phần còn thiếu
- Box chưa cho biết người cách bao xa, lệch sang bên bao nhiêu.
- Buổi 03: detector trả box bằng pixel
- Buổi 05: mô hình đã huấn luyện, chạy trên robot giao hàng
- Box người đi bộ 80 × 220 px: mới chỉ là pixel
- Ảnh không cho biết camera ở đâu, chụp lúc nào
- AI20K · L3–L4 · Track 4 · Buổi 06
- 2 / 62

### Slide 3

- BÀI TOÁN
- Hai số đo lệch, chưa rõ nguyên nhân
- Khác đơn vị
- Camera: (720; 400) px. LiDAR:
- (6; −1; −0,6) m.
- Đứng yên: lệch 14 px
- Điểm LiDAR chiếu lên ảnh lệch
- sang trái khỏi người cách 6 m.
- Chạy 1,5 m/s: lệch 0,15
- m
- Chùm điểm bị kéo dọc hướng
- chạy trên bản đồ nhìn từ trên
- xuống.
- Hậu quả: phanh muộn, gắp hụt, va vào tủ nhận hàng.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 3 / 62

### Slide 4

- Năm phần: từ cảm biến đến báo cáo
- 1
- Cảm biến
- Đo gì, nhịp bao
- nhiêu, hỏng ra sao
- 2
- Camera
- →
- pixel
- Pinhole, K, biến
- dạng, hiệu chuẩn
- 3
- Hệ toạ độ
- T 4×4, nối chuỗi,
- extrinsics, ROS tf
- 4
- Thời gian
- Độ trễ, nội suy,
- deskew, đồng bộ
- 5
- Khớp và báo
- cáo
- Nguyên nhân của
- 14 px và 0,15 m
- Mỗi số lệch cần một nguyên nhân, một phép thử và một cách sửa.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 4 / 62

### Slide 5

- Mục tiêu buổi học
- Nêu mỗi cảm biến đo gì, nhịp bao nhiêu, hỏng ra sao
- 1
- Chiếu điểm 3D lên pixel bằng K
- 2
- Đổi toạ độ giữa các hệ bằng ma trận 4×4
- 3
- Nối LiDAR
- →
- robot
- →
- camera bằng tích các ma trận T
- 4
- Tính sai lệch do độ trễ, nội suy theo mốc thời gian
- 5
- AI20K · L3–L4 · Track 4 · Buổi 06
- 5 / 62

### Slide 6

- 01
- 01
- Cảm biến
- Mỗi cảm biến đo gì, nhịp bao nhiêu, hỏng ra sao.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 6 / 62

### Slide 7

- Cảm biến trên robot giao hàng và nhịp đo
- IMU
- 10 Hz
- LiDAR 32 tia
- GNSS · 10 Hz
- RGB-D trên tay
- 30 Hz
- Camera trước
- 30 Hz
- IMU · 200 Hz
- Encoder bánh · 100 Hz
- IMU (inertial measurement unit): đơn vị đo quán tính. GNSS (global navigation
- satellite system): định vị vệ tinh. Nhịp đo là giá trị giả định. Radar thường có trên ô
- tô; robot này không lắp.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 7 / 62

### Slide 8

- Trong một giây: mỗi cảm biến một số mẫu
- 200
- IMU
- 100
- encoder
- 30
- camera
- 10
- LiDAR
- 10
- GNSS
- Giữa hai vòng quét LiDAR (100 ms): 20 mẫu IMU, 3 ảnh camera. Camera
- 30 Hz: cứ 33 ms một ảnh.
- Mỗi cảm biến một nhịp, một pha riêng: các mốc đo không thẳng cột.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 8 / 62

### Slide 9

- Ba cảm biến nhìn ra ngoài
- Cảm biến
- Đo
- Hỏng khi
- Camera · 30 Hz
- độ sáng từng pixel
- chói, tối, nhoè
- LiDAR · 10 Hz
- khoảng cách bằng tia laser
- mưa, kính, vật đen
- RGB-D trên tay {H} · 30 Hz
- màu và độ sâu, tầm 0,3–5 m
- nắng gắt, bề mặt bóng
- Camera giàu ngữ nghĩa, LiDAR giàu hình học, RGB-D cho độ sâu ở gần.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 9 / 62

### Slide 10

- LiDAR: thời gian bay của tia laser cho khoảng cách
- thùng
- người
- góc
- 360°
- ·
- d
- =
- 6,80
- m
- góc
- 360°
- ·
- d
- =
- 6,80
- m
- 1 m
- Nhìn từ trên xuống, một lớp tia ngang; LiDAR 32 tia xếp 32 lớp như thế, 10 vòng/s
- cho một đám điểm quanh robot. Hình chiếu chậm 40 lần.
- d = c·
- Δ
- t/2, c ≈ 3·10⁸ m/s; chia 2 vì tia đi rồi về. Vật cách 10 m:
- Δ
- t ≈ 66,7 ns.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 10 / 62

### Slide 11

- Ba cảm biến đo chuyển động của chính robot
- IMU · 200 Hz
- Gia tốc (m/s²), tốc độ góc
- (rad/s). Dày nhưng trôi (drift).
- Encoder · 100 Hz
- Đếm xung bánh
- →
- quãng
- đường (odometry). Hỏng khi
- trượt bánh.
- GNSS · 10 Hz
- Vị trí toàn cầu, sai vài mét. Mất
- dưới mái che.
- IMU và encoder tích luỹ sai số; GNSS tuyệt đối, không trôi, nhưng thưa và thô.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 11 / 62

### Slide 12

- IMU trôi: sai số nhỏ, tích phân thành lớn
- 𝜓
- (
- 𝑡
- ) =
- 𝑏
- 𝑔
- ·
- 𝑡
- ψ
- : góc yaw (rad) tích phân từ con quay khi robot đứng yên, ban đầu 0:
- toàn bộ là sai số. b
- g
- : độ chệch (bias) của con quay, khác bias ở Buổi 01,
- 05.
- VÍ DỤ
- b
- g
- = 0,01 rad/s, t = 60 s:
- ψ
- = 0,6 rad ≈ 34°.
- Vị trí cần tích phân gia tốc hai lần.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 12 / 62

### Slide 13

- Sai lệch vị trí của IMU tăng theo t²
- 𝛥
- 𝑝
- (
- 𝑡
- ) =
- 1
- 2
- 𝑏
- 𝑎
- 𝑡
- 2
- Δ
- p: sai lệch vị trí (m); b
- a
- = 0,05 m/s²: độ chệch của gia tốc kế.
- t (s)
- Δ
- p (m)
- 10
- 30
- 60
- ×2 thời gian
- →
- ×4 sai lệch
- 2,5 m sau 10 s
- 22,5 m sau 30 s
- 90 m sau 60 s
- Gấp đôi thời gian, sai lệch gấp bốn.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 13 / 62

### Slide 14

- BÀI TẬP
- Hai mươi giây: vị trí IMU sai bao nhiêu
- b
- a
- = 0,05 m/s², t = 20 s. Tính
- Δ
- p = ½·b
- a
- ·t².
- Mốc đã biết: 10 s
- →
- 2,5 m.
- 10 s
- →
- 20 s: sai lệch gấp bốn.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 14 / 62

### Slide 15

- CÂU HỎI
- Mất GNSS dưới mái che 30 s
- Robot đi thẳng 30 s, GNSS mất. Nguồn nào cho quãng đường
- đáng tin nhất?
- A
- IMU, tích phân
- gia tốc hai lần
- B
- Encoder bánh
- xe
- C
- GNSS, giữ giá
- trị cuối
- D
- Trung bình
- cộng IMU và
- encoder
- AI20K · L3–L4 · Track 4 · Buổi 06
- 15 / 62

### Slide 16

- 02
- 02
- Camera
- →
- pixel
- Điểm ở (X, Y, Z) mét nằm ở pixel nào?
- AI20K · L3–L4 · Track 4 · Buổi 06
- 16 / 62

### Slide 17

- Mô hình pinhole: tam giác đồng dạng
- mặt phẳng ảnh
- tâm chiếu O
- f
- Z
- Y
- P (X, Y, Z)
- ảnh của P
- Nhìn ngang: trục Z hướng ra trước, trục Y hướng xuống.
- 𝑢
- =
- 𝑓
- 𝑥
- ·
- 𝑋
- 𝑍
- +
- 𝑐
- 𝑥
- 𝑣
- =
- 𝑓
- 𝑦
- ·
- 𝑌
- 𝑍
- +
- 𝑐
- 𝑦
- X, Y, Z: toạ độ điểm trong {C} (m); f
- x
- , f
- y
- :
- tiêu cự quy ra pixel; c
- x
- , c
- y
- : tâm ảnh (px).
- f
- x
- = f (mm) / cỡ một pixel (mm): f = 4 mm,
- pixel 5 µm
- →
- 800 px. f
- x
- ≠ f
- y
- khi pixel không
- vuông. Ảnh 1280×720: (c
- x
- ; c
- y
- ) ≈ (640;
- 360).
- AI20K · L3–L4 · Track 4 · Buổi 06
- 17 / 62

### Slide 18

- Điểm lại gần, pixel trượt ra xa tâm
- f = 800 px, tâm ảnh (640; 360), (X; Y) = (1; 0,5) m.
- Z
- Pixel (u; v)
- Lệch khỏi tâm (px)
- 20 m
- (680; 380)
- (40; 20)
- 10 m
- (720; 400)
- (80; 40)
- 5 m
- (800; 440)
- (160; 80)
- Z nằm ở mẫu số: Z giảm một nửa, độ lệch khỏi tâm gấp đôi.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 18 / 62

### Slide 19

- Gộp thành ma trận nội K (3×3)
- 𝑍
- [
- 𝑢
- 𝑣
- 1
- ]
- =
- 𝐾
- [
- 𝑋
- 𝑌
- 𝑍
- ]
- 𝐾
- =
- ⎡
- ⎢
- ⎢
- ⎣
- 𝑓
- 𝑥
- 0
- 𝑐
- 𝑥
- 0
- 𝑓
- 𝑦
- 𝑐
- 𝑦
- 0
- 0
- 1
- ⎤
- ⎥
- ⎥
- ⎦
- (u, v): pixel; Z: độ sâu (m); K: 4 số f
- x
- , f
- y
- , c
- x
- , c
- y
- (px), gọi là tham số nội
- (intrinsics). Số 1 cuối là toạ độ đồng nhất (homogeneous): tính K·[X Y Z]
- T
- rồi chia cho phần tử cuối (= Z).
- K nội (intrinsics) khác K
- k
- , độ lợi Kalman (Kalman gain) ở Buổi 09.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 19 / 62

### Slide 20

- Chạy số: (1; 0,5; 10) m thành (720; 400) px
- 1
- Cách 1: nhân K
- K·(1; 0,5; 10) = (7 200; 4 000; 10),
- chia 10
- →
- (720; 400)
- 2
- Cách 2: từng bước
- Chia Z: (0,10; 0,05)
- →
- nhân 800: (80; 40)
- →
- cộng tâm:
- (720; 400)
- Hai cách cùng đáp số: phần tử cuối của K·(X, Y, Z) chính là Z.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 20 / 62

### Slide 21

- Người ở xa thì nhỏ: 136 px, 68 px và box 220 px
- ℎ =
- 𝑓
- ·
- 𝐻
- 𝑍
- h: chiều cao trong ảnh (px); H: chiều cao thật (m); Z: khoảng cách (m).
- Đối tượng
- Phép tính
- Kết quả
- Người 1,7 m ở 10 m
- 800·1,7/10
- 136 px
- Người 1,7 m ở 20 m
- 800·1,7/20
- 68 px
- Box 220 px (Nối tiếp)
- 800·1,7/220
- Z ≈ 6,2 m
- Gấp đôi khoảng cách, chiều cao trong ảnh còn một nửa.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 21 / 62

### Slide 22

- BÀI TẬP
- Điểm (−2; 1; 20) m rơi vào pixel nào
- Trong {C}: (−2; 1; 20) m; f = 800 px, tâm (640; 360). Tính (u; v).
- u = 800·X/Z + 640; v = 800·Y/Z + 360.
- X âm: điểm bên trái trục nhìn, u < 640.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 22 / 62

### Slide 23

- Một pixel là một tia: điểm trượt dọc tia
- mặt phẳng ảnh
- camera
- ảnh 1280 × 720 px
- (X;
- Y;
- Z)
- =
- (1,0;
- 0,50;
- 10)
- u
- =
- 800·1,0/10
- +
- 640
- =
- 720
- v
- =
- 800·0,50/10
- +
- 360
- =
- 400
- mọi điểm trên tia đều cho cùng một pixel
- Hình không đúng tỉ lệ. (1; 0,5; 10) m và (2; 1; 20) m đều cho (720; 400): X = Z/10, Y
- = Z/20.
- Pixel cho hướng nhìn; Z cần nguồn khác: đất phẳng, camera đo sâu, LiDAR.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 23 / 62

### Slide 24

- Biết đất phẳng thì đo được Z từ một pixel
- 𝑍
- =
- 𝑓
- 𝑦
- · ℎ
- 𝑣
- −
- 𝑐
- 𝑦
- h: độ cao camera (m); v − c
- y
- : độ lệch dưới tâm ảnh (px). Điểm
- chạm đất có Y = h.
- h = 0,6 m. v = 400: Z = 800·0,6/40 = 12 m. v = 440: Z =
- 800·0,6/80 = 6 m.
- 5 m
- 10 m
- điểm chạm đất, Z = 12 m
- v
- =
- 400
- px
- h = 0,6 m
- camera
- Giả định: camera cao h nhìn ngang, đất phẳng;
- điểm chạm đất ở Z = 12 m. Hình không đúng tỉ lệ.
- Camera RGB cần giả định đất phẳng; RGB-D, stereo, LiDAR: Buổi 07.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 24 / 62

### Slide 25

- Biến dạng ống kính làm đường thẳng cong
- Lý tưởng (pinhole)
- Ống kính góc rộng, k₁ < 0
- Biến dạng xuyên tâm (radial): điểm càng xa tâm ảnh càng bị kéo lệch.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 25 / 62

### Slide 26

- Mô hình biến dạng xuyên tâm và một ví dụ số
- (
- 𝑥
- 𝑑
- ,
- 𝑦
- 𝑑
- )
- =
- (
- 1 +
- 𝑘
- 1
- 𝑟
- 2
- +
- 𝑘
- 2
- 𝑟
- 4
- ) (
- 𝑥
- ,
- 𝑦
- )
- 𝑥
- =
- 𝑋
- 𝑍
- ,
- 𝑦
- =
- 𝑌
- 𝑍
- ,
- 𝑟
- 2
- =
- 𝑥
- 2
- +
- 𝑦
- 2
- k
- 1
- , k
- 2
- : hệ số biến dạng (distortion); (x, y): toạ độ chuẩn hoá.
- k
- 1
- = −0,2, (x, y) = (0,4; 0,3): r² = 0,25, hệ số 0,95 (k
- 2
- = 0), lệch 0,02·800
- = 16 px theo u, 12 px theo v.
- Thứ tự: (X, Y, Z)
- →
- chia Z
- →
- biến dạng
- →
- nhân K
- →
- pixel.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 26 / 62

### Slide 27

- Hiệu chuẩn (calibration) K bằng bàn cờ
- 𝑒
- =
- √
- 1
- 𝑁
- ∑
- 𝑖
- ‖
- ‖
- 𝑢
- 𝑖
- −
- ^
- 𝑢
- 𝑖
- ‖
- ‖
- 2
- e: sai số tái chiếu (reprojection error, px); u
- i
- : góc phát
- hiện; û
- i
- : góc tái chiếu theo mô hình camera.
- Lệch 0,3; 0,4; 0,5 px: e = 0,41 px < 0,5 px: đạt. Ở 20 m,
- 0,5 px ≈ 1,25 cm.
- góc phát hiện
- góc tái chiếu
- Chụp bàn cờ 15–20 tư thế, tối ưu K, k
- 1
- , k
- 2
- . Ngưỡng đạt: e < 0,5 px.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 27 / 62

### Slide 28

- CÂU HỎI
- Người cao 1,7 m chiếm 85 px
- Với f = 800 px, người đứng cách camera bao xa?
- A
- 8 m
- B
- 16 m
- C
- 24 m
- D
- 32 m
- AI20K · L3–L4 · Track 4 · Buổi 06
- 28 / 62

### Slide 29

- 03
- 03
- Hệ toạ độ
- Cùng một điểm, mỗi cảm biến viết một bộ số khác nhau.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 29 / 62

### Slide 30

- Mỗi cảm biến báo trong hệ toạ độ (coordinate frame)
- của nó
- x
- W
- z
- W
- {W}
- x
- B
- z
- B
- {B}
- x
- L
- z
- L
- {L}
- z
- C
- y
- C
- {C}
- B
- T
- L
- B
- T
- C
- W
- T
- B
- Đỏ: trục x; xanh: trục z; cam: trục của camera (xem slide sau). Mũi tên đứt:
- A
- T
- B
- đưa điểm từ hệ B sang hệ A.
- {W} thế giới, {B} đế robot (gốc đặt trên mặt đất), {L} LiDAR, {C} camera.
- A
- T
- B
- đưa điểm từ B sang A.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 30 / 62

### Slide 31

- Camera và robot đặt trục khác nhau
- Hệ
- x
- y
- z
- Camera {C}
- sang phải
- xuống
- ra trước
- {B}, {L}
- ra trước
- sang trái
- lên
- Đổi trục C
- →
- B
- x = Z
- y = −X
- z = −Y
- (1; 0,5; 10) m trong {C} = (10; −1; −0,5) m trong {B}.
- Chỉ đổi cách đặt trục, tạm coi hai gốc trùng nhau; dời gốc là việc của T.
- Nguồn: ROS REP 103: thân x trước, y trái, z lên; hệ quang học (optical) z trước, x phải, y xuống
- AI20K · L3–L4 · Track 4 · Buổi 06
- 31 / 62

### Slide 32

- Ma trận xoay: đổi hướng, giữ độ dài
- 𝑅
- 𝑧
- (
- 𝜓
- )
- =
- ⎡
- ⎢
- ⎢
- ⎣
- cos
- ψ
- −
- sin
- ψ
- 0
- sin
- ψ
- cos
- ψ
- 0
- 0
- 0
- 1
- ⎤
- ⎥
- ⎥
- ⎦
- ψ
- : góc yaw.
- ψ
- = 90°: (2; 0; 0) thành (0; 2; 0).
- (2; 0)
- (0; 2)
- x
- y
- 90°
- yaw: quay quanh z (đổi hướng đi); pitch: quanh y
- (chúc lên/xuống); roll: quanh x (nghiêng sang
- bên).
- R
- T
- R = I: xoay giữ độ dài, nghịch đảo của R là R
- T
- . Xoay z rồi x khác x rồi z.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 32 / 62

### Slide 33

- Ma trận biến đổi đồng nhất T (4×4): xoay rồi dời
- [
- 𝐴
- 𝐩
- 1
- ]
- =
- [
- 𝑅
- 𝑡
- 0
- 𝑇
- 1
- ][
- 𝐵
- 𝐩
- 1
- ]
- ⇔
- 𝐴
- 𝐩
- =
- 𝑅
- ·
- (
- 𝐵
- 𝐩
- )
- +
- 𝑡
- R: ma trận xoay 3×3 (hướng của B trong A); t: vị trí gốc B trong A (m);
- hàng cuối [0 0 0 1] gộp xoay và dời thành một phép nhân.
- QUY ƯỚC
- A
- T
- B
- đưa điểm từ B sang A; khi nối chuỗi, phép bên phải áp dụng trước.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 33 / 62

### Slide 34

- Ví dụ: điểm trước robot 2 m, trong thế giới ở đâu
- Robot tại t = (10; 5; 0) m, yaw 90°. Điểm
- B
- p = (2; 0;
- 0,5) m.
- ⎡
- ⎢
- ⎢
- ⎢
- ⎣
- 0
- −1
- 0
- 10
- 1
- 0
- 0
- 5
- 0
- 0
- 1
- 0
- 0
- 0
- 0
- 1
- ⎤
- ⎥
- ⎥
- ⎥
- ⎦
- ·
- ⎡
- ⎢
- ⎢
- ⎢
- ⎣
- 2
- 0
- 0,5
- 1
- ⎤
- ⎥
- ⎥
- ⎥
- ⎦
- =
- ⎡
- ⎢
- ⎢
- ⎢
- ⎣
- 10
- 7
- 0,5
- 1
- ⎤
- ⎥
- ⎥
- ⎥
- ⎦
- x
- W
- y
- W
- {W}
- t = (10; 5) m
- x
- B
- y
- B
- (10; 7; 0,5) m
- xoay R rồi cộng t
- Nhìn từ trên xuống: robot hướng theo +y của {W}.
- Robot nhìn theo +y nên “trước 2 m” là y tăng 2 m.
- R
- z
- (90°)·
- B
- p = (0; 2; 0,5), cộng t:
- W
- p =
- (10; 7; 0,5) m
- 1
- Hoặc một phép nhân T 4×4:
- 2
- AI20K · L3–L4 · Track 4 · Buổi 06
- 34 / 62

### Slide 35

- BÀI TẬP
- Điểm bên trái robot, trong thế giới ở đâu
- Robot t = (10; 5; 0) m, yaw 90°. Điểm
- B
- p = (0; 3; 0), bên trái 3 m.
- Tìm
- W
- p.
- Tính R·
- B
- p trước, rồi cộng t.
- Robot hướng +y: bên trái là hướng −x.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 35 / 62

### Slide 36

- Nhân để nối chuỗi các phép biến đổi
- 𝑊
- 𝑇
- 𝐶
- =
- 𝑊
- 𝑇
- 𝐵
- 𝐵
- 𝑇
- 𝐶
- Đọc từ phải sang trái: đưa điểm từ {C} sang {B} trước, rồi từ {B} sang {W}.
- Thứ tự quan trọng: đổi chỗ hai ma trận cho kết quả khác.
- {C} camera
- {B} đế
- {W} thế giới
- B
- T
- C
- W
- T
- B
- hai chữ B kề nhau triệt tiêu, còn
- W
- T
- C
- Tay máy:
- B
- p
- =
- B
- T
- C
- ·
- C
- p
- đưa vị trí gói hàng từ {C} sang {B} để tính đường
- gắp.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 36 / 62

### Slide 37

- Đảo ngược để đi ngược
- (
- 𝐴
- 𝑇
- 𝐵
- )
- −1
- =
- [
- 𝑅
- 𝑇
- −
- 𝑅
- 𝑇
- 𝑡
- 0
- 𝑇
- 1
- ]
- =
- 𝐵
- 𝑇
- 𝐴
- A
- p = R·
- B
- p + t
- ⇒
- B
- p = R
- T
- (
- A
- p − t). R
- T
- : xoay ngược; −R
- T
- t: gốc hệ cũ nhìn từ hệ
- mới.
- {B} robot
- {W} thế giới
- W
- T
- B
- đảo ngược:
- B
- T
- W
- = (
- W
- T
- B
- )
- ⁻
- ¹
- Robot t = (10; 5; 0) m, yaw 90°: −R
- T
- t = (−5; 10; 0) m, sau robot 5 m, bên
- trái 10 m. Chỉ đổi dấu t, ra (−10; −5; 0): sai.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 37 / 62

### Slide 38

- Tham số ngoại (extrinsics): cảm biến lắp ở đâu trên đế
- Phép biến đổi
- R (hướng)
- t (vị trí trong {B})
- B
- T
- L
- LiDAR
- I (trục trùng {B})
- (0; 0; 0,9) m
- B
- T
- C
- camera
- đổi trục (bảng quy ước)
- (0,3; 0; 0,6) m
- Đo bằng hiệu chuẩn, cố định khi không va chạm. Gốc {B} trên mặt đất:
- LiDAR cao 0,9 m, camera 0,6 m.
- Extrinsics là các cạnh cố định nối cảm biến với đế robot.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 38 / 62

### Slide 39

- Ví dụ trọn vẹn: điểm LiDAR sang hệ camera
- {L} LiDAR
- (6; −1; −0,6)
- {B} đế
- (6; −1; 0,3)
- {C} camera
- (1; 0,3; 5,7)
- B
- T
- L
- (
- B
- T
- C
- )
- ⁻
- ¹
- C
- p = (
- B
- T
- C
- )
- −1
- ·
- B
- T
- L
- ·
- L
- p
- Chiếu bằng K: u = 800·1/5,7 + 640 ≈ 780 px; v ≈ 402 px.
- Cộng t
- L
- = (0; 0; 0,9): (6; −1; 0,3)
- 1
- Trừ t
- C
- = (0,3; 0; 0,6) trước: (5,7; −1; −0,3)
- 2
- Rồi xoay ngược: X = −y, Y = −z, Z = x
- 3
- AI20K · L3–L4 · Track 4 · Buổi 06
- 39 / 62

### Slide 40

- Lệch góc nhỏ ở extrinsics, sai số lớn
- 14 px
- lệch xoay 1°: 800·tan 1°
- 0,35 m
- cùng lệch, vật ở 20 m
- 0,9 cm
- tay máy, vật ở 0,5 m
- cam
- 1°
- tia đúng
- tia lệch
- 0,35 m ở 20 m
- Nhìn từ trên xuống, góc vẽ phóng đại. Điểm gần tâm ảnh, lệch xoay
- θ
- :
- Δ
- u = 800·tan
- θ
- ; tan 1° ≈ 0,0175: 14 px; 20·0,0175 = 0,35 m.
- Extrinsics cần kiểm lại sau va chạm.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 40 / 62

### Slide 41

- Phép thử: lệch xoay hay lệch dời
- Kiểu lệch
- Δ
- u
- Vật ở 10 m
- Vật ở 20 m
- Xoay
- θ
- = 1°
- 800·tan
- θ
- 14 px
- 14 px
- Dời ngang d = 5 cm
- 800·d/Z
- 4 px
- 2 px
- Đo độ lệch trên cùng hướng nhìn, ở 10 m rồi 20 m.
- Không đổi theo khoảng cách: nghiêng về xoay. Giảm theo 1/Z: nghiêng về dời.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 41 / 62

### Slide 42

- CÂU HỎI
- Điểm LiDAR lệch 14 px sang trái
- Robot đứng yên mà điểm LiDAR chiếu lên ảnh luôn lệch 14 px sang
- trái. Nguyên nhân khả dĩ nhất?
- A
- Extrinsics xoay lệch
- khoảng 1°
- B
- Độ trễ của LiDAR
- C
- GNSS sai số
- AI20K · L3–L4 · Track 4 · Buổi 06
- 42 / 62

### Slide 43

- Cây hệ toạ độ: cạnh cố định và cạnh đổi theo thời gian
- map
- {W}
- odom
- base_link
- {B}
- camera_link
- camera_optical_frame
- {C}
- lidar_link
- imu_link
- arm_ee
- liền đỏ: thay đổi theo thời gian
- đứt xanh: cố định (hiệu chuẩn)
- mũi tên: cha
- →
- con
- camera_optical_frame: trục ảnh, đúng hệ {C}. Quaternion (x, y, z, w): 4 số lưu
- phép xoay, thứ tự trong message ROS. arm_ee: đầu tay máy (end-effector). map
- và odom: Buổi 09.
- lookup(đích, nguồn, t) trả về T tại thời điểm t, ví dụ lookup(camera_optical_frame, lidar_link, t); tf tự
- nối chuỗi và đảo ngược.
- Nguồn: ROS REP 105. lookup là giả mã; hàm tương ứng trong tf2 là lookupTransform(đích, nguồn, t)
- AI20K · L3–L4 · Track 4 · Buổi 06
- 43 / 62

### Slide 44

- 04
- 04
- Thời gian
- Mỗi số đo có một mốc; robot di chuyển giữa các mốc.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 44 / 62

### Slide 45

- Mỗi cảm biến một nhịp riêng
- IMU · 200 Hz
- Encoder · 100 Hz
- Camera · 30 Hz
- GNSS · 10 Hz
- LiDAR · 10 Hz
- 33 ms: mốc truy vấn nằm giữa các mẫu
- 0
- 40
- 80
- 120 ms
- Pha minh hoạ. Kể cả khi đồng hồ đã đồng bộ, các cảm biến vẫn đo lệch lúc. Thanh
- LiDAR: một vòng quét 100 ms; giữa hai vòng có 3 ảnh và 20 mẫu IMU.
- Muốn ghép, phải ghép theo thời gian; muốn đo cùng lúc, dùng kích hoạt phần cứng (trigger).
- AI20K · L3–L4 · Track 4 · Buổi 06
- 45 / 62

### Slide 46

- Độ trễ (latency) và mốc thời gian (timestamp)
- 10 ms
- 20 ms
- 30 ms
- phơi sáng
- truyền, driver
- suy luận (buổi 05)
- chụp · 0 ms
- driver nhận · 30 ms
- có detection · 60 ms
- QUY TẮC
- Ghi mốc lúc chụp: ghi lúc nhận thì mốc sai 30 ms. Khi có kết quả, ảnh đã cũ 60 ms, ở 1,5
- m/s là 0,09 m (
- Δ
- x = v·
- Δ
- t).
- AI20K · L3–L4 · Track 4 · Buổi 06
- 46 / 62

### Slide 47

- Trễ nhân vận tốc thành sai lệch vị trí
- 𝛥
- 𝑥
- =
- 𝑣
- ·
- 𝛥
- 𝑡
- Δ
- x: sai lệch vị trí (m); v: vận tốc (m/s);
- Δ
- t: độ lệch thời gian (s).
- Đối tượng
- v
- Δ
- t
- Δ
- x
- Robot chạy
- 1,5 m/s
- 100 ms
- 0,15 m
- Robot tiến về người đi tới
- 3 m/s
- 100 ms
- 0,30 m
- Xe 54 km/h
- 15 m/s
- 100 ms
- 1,5 m
- Lệch dọc hướng chạy: vài pixel trên ảnh, 0,15 m trên bản đồ.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 47 / 62

### Slide 48

- Nội suy theo thời gian để ghép đúng mốc
- 𝑥
- (
- 𝑡
- ) =
- 𝑥
- 0
- +
- 𝑡
- −
- 𝑡
- 0
- 𝑡
- 1
- −
- 𝑡
- 0
- (
- 𝑥
- 1
- −
- 𝑥
- 0
- )
- t
- 0
- , t
- 1
- : hai mốc đã có (s); x
- 0
- , x
- 1
- : giá trị tại đó;
- α
- = (t −
- t
- 0
- )/(t
- 1
- − t
- 0
- ).
- x = 1,00 tại 2,20 s; 1,30 tại 2,40 s. Ở 2,30 s:
- α
- = 0,5, x =
- 1,00 + 0,5·0,30 = 1,15 m.
- 2,20
- 2,30
- 2,40
- 1,00
- 1,15
- 1,30
- t (s)
- x (m)
- ảnh chụp
- α
- =
- 0,50
- Phép xoay nội suy bằng slerp: đi theo cung giữa hai phép xoay.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 48 / 62

### Slide 49

- BÀI TẬP
- Nội suy tại 2,25 s
- x = 1,00 m tại 2,20 s; 1,30 m tại 2,40 s. Ảnh lúc 2,25 s: tính
- α
- và x.
- α
- = (t − t
- 0
- )/(t
- 1
- − t
- 0
- ).
- 2,25 s gần mốc đầu: x gần 1,00 m.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 49 / 62

### Slide 50

- LiDAR quét 100 ms, robot quay: tường gãy
- tường thật
- mỗi điểm một mốc, chưa sửa
- yaw
- =
- 9,0°
- Robot quay trong lúc quét. Xanh: điểm đo; tường thật thẳng. Hình tĩnh: trước khi
- sửa.
- Quay 90°/s × 0,1 s = 9°: một điểm ở 20 m gán sai pose lệch 2·20·sin 4,5° ≈ 3,1 m. Chạy thẳng 1,5 m/s: vòng quét
- méo 0,15 m.
- Deskew: mỗi điểm một mốc, nội suy pose (vị trí và hướng robot,
- W
- T
- B
- ), đưa về một mốc chung.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 50 / 62

### Slide 51

- Ba cách đồng bộ
- Kích hoạt phần cứng
- (trigger)
- Camera chụp khi LiDAR quay
- tới hướng trước (KITTI).
- Đồng hồ chung
- PTP < 1 µs (mốc thời gian phần
- cứng); NTP cỡ vài ms.
- Ghép phần mềm
- Mốc gần nhất: LiDAR 10 Hz lệch
- ≤ 50 ms, 0,075 m ở 1,5 m/s.
- Ghép phần mềm dễ nhất nhưng dư sai số.
- Nguồn: Geiger et al., IJRR 2013 (KITTI); PTP: IEEE 1588
- AI20K · L3–L4 · Track 4 · Buổi 06
- 51 / 62

### Slide 52

- Từ đâu ra 100 ms: số suy ngược, chưa đo
- Δ
- t = 0,15 / 1,5 = 0,1 s.
- Giả thuyết 1: mốc đầu vòng quét
- LiDAR gắn mốc đầu vòng, camera chụp cuối vòng.
- Giả thuyết 2: mốc lúc nhận
- Trễ truyền 30–60 ms cộng ghép gần nhất ≤ 50 ms.
- Kiểm: so mốc lúc đo và lúc nhận từng cặp; chạy 0,75 m/s phải còn ≈ 0,075 m.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 52 / 62

### Slide 53

- Đưa điểm LiDAR về mốc ảnh
- 1
- {L} lúc t
- đo
- Điểm LiDAR kèm mốc
- đo
- 2
- {W}
- Nhân pose robot lúc
- LiDAR đo
- 3
- {C} lúc t
- ảnh
- Dùng pose nội suy tại
- mốc ảnh
- 4
- Pixel
- Chiếu bằng K
- Deskew chỉ sửa méo trong một vòng quét; lệch giữa LiDAR và ảnh cần pose nội suy.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 53 / 62

### Slide 54

- CÂU HỎI
- Đứng yên khớp, chạy thì lệch
- Extrinsics đã hiệu chuẩn lại. Robot đứng yên: điểm LiDAR khớp
- ảnh; chạy 1,5 m/s: lệch 0,15 m. Nguyên nhân và độ lệch thời gian?
- A
- Extrinsics lệch 1°
- B
- Lệch thời gian khoảng
- 100 ms
- C
- Biến dạng ống kính
- AI20K · L3–L4 · Track 4 · Buổi 06
- 54 / 62

### Slide 55

- 05
- 05
- Khớp và báo cáo
- Mỗi số lệch: nguyên nhân, phép thử, cách sửa.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 55 / 62

### Slide 56

- Hai triệu chứng, hai nguyên nhân
- Triệu chứng
- Nguyên nhân khả dĩ
- Phép thử
- Đứng yên: lệch 14 px
- extrinsics xoay ≈ 1°
- đo ở 10 m, 20 m: vẫn 14 px
- Chạy 1,5 m/s: lệch 0,15 m
- lệch thời gian ≈ 100 ms
- chạy 0,75 m/s: còn 0,075 m
- Đứng yên thì độ trễ không gây lệch; phần lệch tăng theo vận tốc là do thời gian.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 56 / 62

### Slide 57

- Sửa ở đâu
- 1
- Extrinsics
- Mục tiêu camera, LiDAR
- cùng thấy; e < 0,5 px
- 2
- Đo lại
- Sau va chạm, ở 10 m và
- 20 m
- 3
- Mốc thời gian
- Ghi lúc đo, đồng bộ
- 4
- Nội suy pose
- Đưa điểm LiDAR về mốc
- ảnh
- Hình học: hiệu chuẩn. Thời gian: mốc, đồng bộ, nội suy.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 57 / 62

### Slide 58

- Tóm tắt Buổi 06
- IMU dày nhưng trôi; GNSS không trôi nhưng thưa, thô
- K: điểm 3D (m)
- →
- pixel; một pixel là một tia
- T 4×4 đổi hệ; nối chuỗi {L}
- →
- {B}
- →
- {C}
- Δ
- x = v·
- Δ
- t: 100 ms ở 1,5 m/s là 0,15 m
- Lệch cố định: nghi extrinsics; lệch theo vận tốc: nghi thời gian
- AI20K · L3–L4 · Track 4 · Buổi 06
- 58 / 62

### Slide 59

- Pipeline đến nay: buổi 06 đặt nền cho cảm biến
- Cảm biến
- 06
- Nhận thức
- 03, 07
- Theo dõi
- 08
- Ước lượng
- 09
- Chính sách
- 11
- Kế hoạch,
- điều khiển
- 10
- Robot
- Dữ liệu, huấn luyện (04, 05)
- Nền tảng mạng nơ-ron (01, 02)
- Mô phỏng, đánh giá (12, 13)
- Buổi 06 đặt nền: mọi khối sau đọc dữ liệu qua K, T và mốc thời gian.
- AI20K · L3–L4 · Track 4 · Buổi 06
- 59 / 62

### Slide 60

- BUỔI SAU
- Đã biết ở đâu và khi nào, chưa biết xa bao nhiêu
- K và T xác định tia nhìn. Buổi 07 bổ sung cách đo độ sâu.
- Đã có: K, T, mốc thời gian
- Còn thiếu: độ sâu Z của từng pixel
- Box 80 × 220 px
- →
- 6 m chỉ suy từ chiều cao giả định 1,7 m
- Buổi 07: stereo, đám mây điểm (point cloud), 3D detection
- AI20K · L3–L4 · Track 4 · Buổi 06
- 60 / 62

### Slide 61

- Tài liệu đọc thêm
- Hartley, Zisserman.
- Multiple View Geometry in Computer Vision
- , 2004
- Zhang. A flexible new technique for camera calibration.
- IEEE TPAMI
- 22(11), 2000
- Lynch, Park.
- Modern Robotics
- , chương 3, 2017
- Geiger, Lenz, Stiller, Urtasun. Vision meets Robotics: the KITTI dataset.
- IJRR
- , 2013
- Furgale, Rehder, Siegwart. Unified temporal and spatial calibration for multi-sensor systems.
- IROS
- , 2013
- ROS REP 103 (quy ước đơn vị và trục) và REP 105 (hệ toạ độ robot di động)
- AI20K · L3–L4 · Track 4 · Buổi 06
- 61 / 62

### Slide 62

- Hỏi & đáp
- AI20K · L3–L4 · Track 4 · Buổi 06 · Cảm biến, hệ toạ độ và thời gian
- AI20K · L3–L4 · Track 4 · Buổi 06
- 62 / 62

---

# PHẦN II — TRANSCRIPT VIDEO ĐẦY ĐỦ


## 1. 1. Hai con số lệch
**File:** 03_1. Hai con số lệch.mp4 | **Duration:** PT4M6S

Chào mừng đến Buổi 06. Ở Buổi 03, detector trả về box bằng pixel; ở Buổi 05, mô hình đã được huấn luyện và cài lên robot giao hàng. Bây giờ nó thấy một người đi bộ, và vẽ một cái box rộng tám mươi, cao hai trăm hai mươi pixel. Nhưng tám mươi nhân hai trăm hai mươi pixel chỉ là pixel.

Nó chưa phải "người cách khoảng sáu mét, lệch sang phải một mét". Ảnh không cho biết camera đặt ở đâu trên robot, cũng không cho biết ảnh chụp lúc nào. Hôm nay ta đi tìm hai thứ ấy. Sáng thứ Hai, anh Tùng, trưởng đội vận hành,

gửi cho Minh một công cụ mới để chuẩn bị demo tủ nhận hàng: đối chiếu LiDAR với ảnh. Công cụ có hai khung. Khung một phủ mỗi điểm LiDAR thành một chấm cam lên ảnh camera. Khung hai là bản đồ nhìn từ trên xuống, so điểm LiDAR với vị trí dựng từ ảnh, ước lượng bằng chiều cao người và mặt đất phẳng, chưa phải độ sâu đo thật.

Minh mang robot ra sân khuôn viên. Một người đứng cách chừng sáu mét, robot đứng yên, và Minh bật công cụ. Chùm điểm cam lệch sang trái khỏi người, mười bốn pixel. Robot đứng yên mà vẫn lệch.

Rồi robot chạy một phẩy năm mét mỗi giây. Trên ảnh, chùm điểm chỉ xê vài pixel. Nhưng trên bản đồ nhìn từ trên xuống, chùm điểm của người và cột đứng yên bị kéo dọc hướng chạy chừng không phẩy mười lăm mét.

Hai lỗi, hai con số: một cái bằng pixel trên ảnh, một cái bằng mét trên bản đồ. Minh chép hai con số ấy lên bảng, mỗi số một chiếc đồng hồ đỏ. Đó là số đo của công cụ anh Tùng, không phải số Minh đoán. Hai con số đỏ ấy chưa nói lỗi đến từ đâu.

Trước hết, hai bộ số không so được với nhau: camera báo bảy trăm hai mươi, bốn trăm pixel, LiDAR báo sáu, âm một, âm không phẩy sáu mét.

Rồi hai triệu chứng: đứng yên thì lệch mười bốn pixel, chạy một phẩy năm mét mỗi giây thì tụt không phẩy mười lăm mét. Vì sao có chúng, Minh chưa biết; hôm nay là bài đi tìm lời giải. Để mặc chúng, robot phanh muộn, gắp hụt, hoặc va vào tủ nhận hàng. Tuần này, tay máy thử gắp một gói cũng đã hụt chừng một xăng-ti-mét.

Chị Lan, trưởng nhóm nhận thức, đã xem công cụ của anh Tùng. Minh, chị thấy hai con số đỏ của em rồi. Thứ Sáu em đưa chị Phiếu đối chiếu, gồm ba phần. Một, mỗi cảm biến đo gì, nhanh cỡ nào, hỏng ra sao.

Hai, điểm LiDAR sáu, âm một, âm không phẩy sáu mét rơi vào pixel nào của ảnh. Ba, vì sao lệch khi đứng yên, vì sao lệch thêm khi chạy. Mỗi cái do gì, sửa ở đâu. Chị giải thích phần hệ toạ độ trước cho em được không ạ?

Chị không giải thích hộ em. Em tự học, chị chấm bằng số. Dạ, em nhận ạ. Hệ toạ độ, rồi thời gian.

Mình chưa học hai thứ này một cách tử tế. Chị Lan không giải thích hộ.

Vậy là học một mình: tự tìm trên mạng, hỏi Claude, hỏi GPT.

Minh mở màn hình tra cứu với ba tab: tìm kiếm, Claude và GPT. Hỏi gì, câu trả lời cũng hiện ra trôi chảy và tự tin. Trôi chảy thì chắc rồi. Nhưng trôi chảy chưa chắc đã đúng.

Mình đặt một luật: chatbot nói gì, mình cũng tự tính một ví dụ có số trước khi tin. Câu trả lời nào chưa kiểm thì mang nhãn chưa kiểm. Chỉ khi Minh tự tính và khớp, nhãn mới đổi thành đã kiểm.

Đó là luật của buổi học này: tin số, không tin giọng. Minh dựng một tấm bảng. Giữa bảng là Phiếu đối chiếu, năm dòng đang trống; cạnh phiếu là hai chiếc đồng hồ đỏ. Minh chia việc thành năm chặng.

Một, cảm biến. Hai, camera và pixel. Ba, hệ toạ độ. Bốn, thời gian. Năm, khớp lại và báo cáo.

Mỗi chặng xong, Minh điền một dòng vào Phiếu, và chỉ ghi những con số đã tự tính. Đi hết năm chặng, bạn sẽ chiếu được điểm ba chiều lên pixel bằng ma trận K, đổi giữa các hệ toạ độ bằng ma trận bốn nhân bốn, rồi tính được độ lệch do độ trễ.

Bắt đầu từ trạm một: cảm biến.

---

## 2. 2. Cảm biến
**File:** 04_2. Cảm biến.mp4 | **Duration:** PT6M45S

Chặng một: cảm biến. Mỗi cảm biến chỉ đo gián tiếp một phần của thế giới, nên Minh phải biết nó đo gì, nhanh cỡ nào, và hỏng ra sao. Robot giao hàng có sáu nguồn số đo. IMU, đơn vị đo quán tính, đo hai trăm lần mỗi giây.

Encoder ở bánh xe đo một trăm lần. Camera trước và camera RGB-D trên tay máy đều ba mươi lần mỗi giây. LiDAR ba mươi hai tia và GNSS, tức định vị vệ tinh, đều mười lần. Ô tô thường có thêm radar, nhưng robot này không lắp.

Còn các nhịp đo ở đây là giá trị giả định của khoá học. Đặt các cảm biến cạnh nhau trong một giây. IMU đo hai trăm lần, encoder một trăm, camera ba mươi (RGB-D trên tay cùng nhịp), LiDAR và GNSS mỗi cái mười lần. Giữa hai vòng quét của LiDAR, IMU đo hai mươi lần, còn camera chụp ba ảnh.

Camera ba mươi héc nghĩa là cứ ba mươi ba mili giây mới có một ảnh.

Và các mốc ấy không trùng nhau: mỗi cảm biến một nhịp, một pha riêng. Chặng bốn sẽ quay lại chuyện này. Ba cảm biến nhìn ra ngoài. Camera đo độ sáng của từng pixel, ba mươi lần mỗi giây.

Nó hỏng khi chói, khi tối, hoặc khi ảnh nhoè. LiDAR đo khoảng cách bằng tia laser, mười lần mỗi giây. Mưa, kính, và vật đen phản xạ yếu có thể làm nó mất hoặc sai điểm đo. Camera RGB-D gắn trên tay máy cho cả màu lẫn độ sâu, nhưng chỉ trong tầm từ không phẩy ba đến năm mét.

Nắng gắt và bề mặt bóng làm nó sai.

Tóm gọn: camera biết nó là gì, LiDAR biết nó ở đâu. Đúng ý đó. Camera giàu ngữ nghĩa, LiDAR giàu hình học, còn RGB-D cho độ sâu ở gần. LiDAR hoạt động như sau.

Mỗi tia laser phát ra, chạm vật rồi dội về, và cho ta một khoảng cách. Khoảng cách d bằng c nhân delta t chia hai, với c xấp xỉ ba nhân mười mũ tám mét mỗi giây. Chia hai vì tia đã đi tới vật rồi quay về.

Ví dụ cho dễ hình dung: vật cách mười mét thì tia chỉ mất khoảng sáu mươi sáu phẩy bảy nano giây. Số này là minh hoạ. LiDAR ba mươi hai tia xếp ba mươi hai lớp như thế, quay mười vòng mỗi giây. Mỗi vòng cho một đám điểm quanh robot.

Ba cảm biến còn lại đo chính robot. IMU đo gia tốc tính bằng mét trên giây bình phương, và tốc độ góc tính bằng radian mỗi giây. Nó rất mịn, nhưng trôi. Encoder đếm xung ở bánh xe để suy ra quãng đường đã đi, gọi là odometry.

Nó hỏng khi bánh trượt. GNSS cho vị trí toàn cầu, nhưng sai vài mét, và mất tín hiệu khi robot đi dưới mái che.

Tóm lại: IMU cho số đo dày nhưng độ chệch nhỏ tích luỹ thành trôi; encoder cũng tích luỹ sai số theo quãng đường; GNSS cho vị trí tuyệt đối, không trôi, nhưng thưa và thô. IMU trôi vì mỗi phép đo có một độ chệch nhỏ, gọi là bias. Bias ở đây là của cảm biến, không phải bias của nơ-ron ở Buổi 01. Muốn biết hướng, ta cộng dồn tốc độ góc theo thời gian.

Con quay chệch không phẩy không một radian mỗi giây, sau sáu mươi giây hướng đã sai không phẩy sáu radian, tức khoảng ba mươi bốn độ. Gia tốc kế cũng chệch. Muốn ra vị trí, ta phải cộng dồn gia tốc hai lần. Vậy vị trí sai bao nhiêu?

Minh hỏi thử GPT.

Hỏi GPT xem: gia tốc kế chệch cố định không phẩy không năm mét trên giây bình phương, lúc đầu vận tốc đúng. Sau ba mươi giây, vị trí sai bao nhiêu?

GPT trả lời trên màn hình, rất chắc: IMU tích phân hai lần, sai lệch tăng đều theo thời gian, ba mươi giây chỉ sai vài mét thôi. Bằng chứng đâu?

Luật của mình: tự tính một ví dụ có số. Cộng dồn một lần thì vận tốc sai là không phẩy không năm nhân t. Cộng dồn lần hai thì vị trí sai là một nửa nhân không phẩy không năm nhân t bình phương.

Mười giây: một nửa nhân không phẩy không năm nhân một trăm, bằng hai phẩy năm mét.

Ba mươi giây: một nửa nhân không phẩy không năm nhân chín trăm, bằng hai mươi hai phẩy năm mét. Thời gian gấp ba, sai lệch gấp chín. Không phải vài mét, và cũng không phải tăng đều.

Vậy GPT sai đúng chỗ quan trọng nhất: sai lệch vị trí tăng theo t bình phương, không tăng đều theo t. Minh ghi bản đã sửa. Đây là đường sai lệch của IMU. Nó không thẳng mà cong lên.

Mười giây, hai phẩy năm mét. Ba mươi giây, hai mươi hai phẩy năm mét. Sáu mươi giây, chín mươi mét. Gấp đôi thời gian, sai lệch gấp bốn.

Vì vậy IMU chỉ tin được trong một khoảng ngắn; để lâu là trôi mất. Bây giờ đến lượt bạn. Gia tốc kế chệch không phẩy không năm mét trên giây bình phương. Hãy tính vị trí sai sau hai mươi giây.

Bấm dừng video, tính xong thì bấm tiếp nhé. Một nửa nhân không phẩy không năm là không phẩy không hai mươi lăm. Nhân bốn trăm, tức hai mươi bình phương, ra mười mét. So với mười giây là hai phẩy năm mét, thời gian gấp đôi thì sai lệch gấp bốn, đúng như quy luật t bình phương.

Đến lúc bạn thử sức. Robot đi thẳng ba mươi giây dưới mái che, GNSS mất tín hiệu.

Nguồn nào cho quãng đường đáng tin nhất: IMU tích phân gia tốc hai lần, encoder bánh xe, GNSS giữ giá trị cuối, hay trung bình cộng của IMU và encoder? Đáp án là B, encoder. Sai số của encoder tăng theo quãng đường, chỉ vài phần trăm, do trượt bánh. Đi bốn mươi lăm mét, ba phần trăm (số minh hoạ) mới là một phẩy ba lăm mét, còn xa mới tới mức IMU trôi.

IMU trôi xa nhất. GNSS giữ giá trị cuối chỉ là vị trí cũ. Trung bình cộng thì kéo cả sai số IMU vào. Hợp nhất các nguồn đúng cách là việc của Buổi 09.

Dòng một đã vào Phiếu: sáu cảm biến cùng sáu nhịp đo, và quy tắc mất GNSS thì tin encoder. GPT đã một lần trả lời chắc nịch mà sai. May mà mình tự tính, nên số trên Phiếu là số đã kiểm. Tin số, không tin giọng.

Hai chiếc đồng hồ đỏ chưa nhúc nhích. Minh đã biết cảm biến nào đo gì, nhưng chưa biết một điểm ba chiều rơi vào pixel nào của ảnh. Muốn chiếu điểm LiDAR lên ảnh, mình phải hiểu camera biến một điểm trong không gian thành một pixel như thế nào.

---

## 3. 3. Camera → pixel
**File:** 05_3. Camera → pixel.mp4 | **Duration:** PT8M39S

Chặng hai, sáng thứ Ba. Dòng thứ nhất của Phiếu đã có, còn bốn dòng trống. Hôm qua mình mới biết cảm biến nào đo gì.

Hôm nay là camera: detector cho mình một cái box tám mươi nhân hai trăm hai mươi pixel. Chặng này có công thức đẹp và số tròn trĩnh, loại câu trả lời rất dễ tin ngay. Đẹp thì càng phải kiểm. Mỗi công thức, mình tự tính một ví dụ có số.

Camera được mô hình bằng một lỗ kim, gọi là pinhole. Mọi tia sáng từ điểm P đều đi qua một điểm duy nhất, tâm chiếu O, rồi chạm mặt phẳng ảnh. Có hai tam giác đồng dạng. Tam giác lớn có cạnh Z dọc trục nhìn và cạnh Y dọc xuống.

Tam giác nhỏ có cạnh f và cạnh y trên ảnh.

Từ đó ra: u bằng fx nhân X chia Z, cộng c x. Và v bằng fy nhân Y chia Z, cộng c y.

fx là tiêu cự đổi ra pixel: lấy tiêu cự chia cho cỡ một pixel. Tiêu cự bốn mi-li-mét, pixel năm mi-crô-mét, ra tám trăm. Ảnh một nghìn hai trăm tám mươi nhân bảy trăm hai mươi thì tâm ảnh ở khoảng sáu trăm bốn mươi, ba trăm sáu mươi. Nếu pixel không vuông thì fx khác fy, còn ở đây ta lấy hai số bằng nhau.

Ta giữ điểm cố định ở X bằng một mét, Y bằng nửa mét, rồi cho nó lại gần. Ở hai mươi mét, điểm nằm ở sáu trăm tám mươi, ba trăm tám mươi, chỉ lệch khỏi tâm bốn mươi và hai mươi pixel. Năm mét thì tới tám trăm, bốn trăm bốn mươi. Khoảng cách giảm một nửa, điểm lệch khỏi tâm gấp đôi, vì Z nằm dưới mẫu số.

Gần thì to và ra rìa. Dễ nhớ. Hai công thức vừa rồi gộp thành một ma trận. Z nhân vectơ u, v, một bằng ma trận K nhân vectơ X, Y, Z.

Ma trận K ba nhân ba chỉ có bốn số cần nhớ: fx, fy, c x và c y. Đó là các tham số nội, gọi là intrinsics. Số một ở cuối là toạ độ đồng nhất.

Cách dùng rất gọn: tính K nhân X, Y, Z, rồi chia cả vectơ cho phần tử cuối, chính là Z.

Một lưu ý để khỏi nhầm: K ở đây là ma trận nội của camera. K của bộ lọc Kalman ở Buổi chín là độ lợi, một thứ hoàn toàn khác, chỉ trùng chữ cái. Chạy thật một lần. Điểm trong hệ camera là một mét, nửa mét, mười mét.

Nhân K, hàng đầu ra bảy nghìn hai trăm, hàng hai ra bốn nghìn, hàng ba ra mười. Chia cho mười, ta được pixel bảy trăm hai mươi, bốn trăm.

Mình tự cộng lại theo cách hai: tám mươi cộng sáu trăm bốn mươi là bảy trăm hai mươi, bốn mươi cộng ba trăm sáu mươi là bốn trăm. Từ công thức này suy ra chuyện chiều cao. Người cao một phẩy bảy mét, đứng cách mười mét, trong ảnh cao tám trăm nhân một phẩy bảy chia mười, tức một trăm ba mươi sáu pixel. Lùi ra hai mươi mét thì chỉ còn sáu mươi tám pixel.

Gấp đôi khoảng cách, chiều cao trong ảnh giảm một nửa. Giờ nhìn lại cái box tám mươi nhân hai trăm hai mươi của sáng nay. Nếu người cao một phẩy bảy mét thì Z bằng tám trăm nhân một phẩy bảy chia hai trăm hai mươi, khoảng sáu phẩy hai mét. Đến lượt bạn.

Một điểm ở âm hai mét, một mét, hai mươi mét trong hệ camera. Vẫn fx bằng fy bằng tám trăm, tâm sáu trăm bốn mươi, ba trăm sáu mươi. Hãy tính pixel u và v.

Chú ý dấu âm: điểm nằm bên trái trục nhìn. Bấm dừng video, tính xong thì bấm tiếp. Tám trăm nhân âm hai chia hai mươi là âm tám mươi, cộng sáu trăm bốn mươi ra năm trăm sáu mươi. Tám trăm nhân một chia hai mươi là bốn mươi, cộng ba trăm sáu mươi ra bốn trăm.

Pixel là năm trăm sáu mươi, bốn trăm: nằm bên trái tâm và thấp hơn một chút, đúng như dấu của X và Y. Minh hỏi GPT cách đi ngược từ pixel ra điểm.

GPT trả lời trên màn hình: cho một pixel là tính ra điểm ba chiều liền, khỏi cần thêm gì. Bằng chứng đâu? Mình thử hai điểm. Một, nửa, mười ra bảy trăm hai mươi, bốn trăm.

Hai, một, hai mươi cũng ra bảy trăm hai mươi, bốn trăm. Hai điểm khác nhau mà cùng một pixel. Vậy GPT sai rồi. Một pixel chỉ cho một tia nhìn; muốn chọn một điểm trên tia, phải biết thêm độ sâu.

Hai điểm Minh vừa thử cho cùng một pixel, và mọi điểm có X bằng Z chia mười và Y bằng Z chia hai mươi đều rơi đúng pixel ấy, vì Z triệt tiêu trong phép chia. Vậy một pixel cho ta hướng nhìn, một tia từ camera, chứ chưa cho khoảng cách. Muốn có điểm ba chiều phải biết thêm Z. Z có thể đến từ đất phẳng, từ camera đo sâu, hoặc từ LiDAR.

Thế muốn có Z thì sao?

Có một nguồn rất rẻ: đất phẳng. Nếu điểm ta quan tâm chạm đất, như chân người hay bánh xe, thì độ cao Y của nó chính bằng độ cao camera h. Từ v bằng fy nhân Y chia Z cộng c y, với Y bằng h, ta giải ra Z bằng fy nhân h chia v trừ c y. Camera cao không phẩy sáu mét, chân một người khác ở hàng pixel bốn trăm, thấp hơn tâm bốn mươi pixel.

Z bằng tám trăm nhân không phẩy sáu chia bốn mươi, ra mười hai mét. Nếu chân ở hàng bốn trăm bốn mươi, độ lệch là tám mươi, Z còn sáu mét. Pixel thấp hơn trong ảnh thì điểm chạm đất gần robot hơn.

Đừng quên giả định: đất phẳng và camera nhìn ngang. Sân dốc hay robot chúi đầu thì số này sai. Những cách đo Z chắc hơn, như camera đo sâu, stereo và LiDAR, để dành cho Buổi bảy. Pinhole là lý tưởng.

Ống kính thật, nhất là góc rộng, làm đường thẳng bị cong, nhiều nhất ở rìa ảnh. Toạ độ chuẩn hoá x, y bị nhân với một hệ số một cộng k một nhân r bình phương, cộng k hai nhân r mũ bốn. Lấy ví dụ k một bằng âm không phẩy hai, k hai bằng không, điểm ở không phẩy bốn, không phẩy ba, tức nửa đường ra rìa ảnh. R bình phương bằng không phẩy hai mươi lăm, hệ số là một trừ không phẩy không năm, bằng không phẩy chín mươi lăm.

Điểm bị kéo vào: x giảm không phẩy bốn nhân không phẩy không năm, tức không phẩy không hai, nhân tám trăm là mười sáu pixel theo u. Y giảm không phẩy ba nhân không phẩy không năm, tức không phẩy không mười lăm, nhân tám trăm là mười hai pixel theo v.

Vậy thứ tự đúng là: lấy X, Y, Z, chia Z, áp biến dạng, rồi mới nhân K ra pixel. Các số fx, fy, cx, cy và k một, k hai không có sẵn trên hộp camera.

Ta hiệu chuẩn: chụp một bàn cờ ở mười lăm đến hai mươi tư thế, rồi tối ưu để các góc tính lại từ K khớp với các góc đã phát hiện.

Thước đo là sai số tái chiếu e: bình phương khoảng cách giữa góc phát hiện và góc tính lại, lấy trung bình, rồi lấy căn. Ví dụ ba góc lệch không phẩy ba, không phẩy bốn, không phẩy năm pixel. Tổng bình phương là không phẩy năm, chia ba, lấy căn ra không phẩy bốn mươi mốt pixel. Dưới không phẩy năm là đạt.

Nửa pixel nghe rất nhỏ. Ở hai mươi mét, hai mươi nhân không phẩy năm chia tám trăm là không phẩy không mười hai mét rưỡi, khoảng một phẩy hai lăm xăng-ti-mét theo phương ngang. Đủ hay chưa còn tuỳ dung sai của bài toán. Câu hỏi cho chặng này.

Người cao một phẩy bảy mét chiếm tám mươi lăm pixel trong ảnh, fy bằng tám trăm. Người đứng cách camera bao xa? Đáp án là B, mười sáu mét.

Z bằng tám trăm nhân một phẩy bảy chia tám mươi lăm: một nghìn ba trăm sáu mươi chia tám mươi lăm ra đúng mười sáu.

Minh điền dòng hai của Phiếu: ma trận K, một điểm ví dụ ra pixel, và câu "một pixel là một tia". Hai đồng hồ đỏ vẫn chưa nhúc nhích. Nhưng Minh đã biết cách đi từ ba chiều sang pixel. Xong chặng hai.

Giờ chiếu điểm LiDAR lên ảnh thôi! Khoan. Điểm LiDAR thì toạ độ tính trong hệ của LiDAR, còn công thức này cần toạ độ trong hệ camera. Pixel xong, nhưng LiDAR và camera nói hai hệ toạ độ khác nhau.

Chặng ba sẽ nối chúng lại.

---

## 4. 4. Hệ toạ độ
**File:** 06_4. Hệ toạ độ.mp4 | **Duration:** PT12M39S

Thứ Tư. Minh đã có ma trận K của camera, và biết một điểm trong hệ camera rơi vào pixel nào.

Nhưng mục hai của chị Lan lại cho điểm của LiDAR: sáu, âm một, âm không phẩy sáu mét. Hay nhét thẳng ba số này vào công thức pinhole luôn? Khoan. K chỉ hiểu toạ độ trong hệ của camera, còn ba số này là LiDAR đo, theo trục của LiDAR.

Hai cảm biến đặt trục khác nhau, mà mình chưa biết khác ra sao. Phải học cách đổi từ hệ này sang hệ kia.

Đó là chặng ba: hệ toạ độ. Mỗi cảm biến đo trong hệ toạ độ của chính nó.

Bốn hệ ta cần: hệ thế giới ký hiệu W, gắn với sân; hệ đế robot ký hiệu B; hệ LiDAR ký hiệu L; hệ camera ký hiệu C. Cùng một điểm P đứng yên, mà camera viết một bộ số, đế robot viết một bộ số khác. Gốc hệ đế ta đặt ngay trên mặt đất. Muốn đi từ hệ này sang hệ kia, ta dùng một phép biến đổi, ký hiệu chữ T, kèm hai chữ nhỏ.

ᴬT_B đưa điểm từ hệ B sang hệ A.

Đọc theo mũi tên: đi từ chữ dưới sang chữ trên. Ví dụ, phép từ LiDAR sang đế đưa điểm từ hệ LiDAR về hệ đế. Khác biệt đầu tiên là cách đặt trục.

Camera theo kiểu ảnh: x sang phải, y đi xuống, z ra trước.

Đế robot và LiDAR: x ra trước, y sang trái, z lên.

Đổi từ camera sang đế: x của đế bằng Z của camera, y của đế bằng trừ X, z của đế bằng trừ Y. Ví dụ, điểm một, không phẩy năm, mười trong hệ camera. Qua hệ đế, nó thành mười, âm một, âm không phẩy năm. Ở đây ta chỉ đổi cách đặt trục, tạm coi hai gốc trùng nhau; dời gốc là việc của T.

Mình kiểm bằng lời: camera nói điểm ở bên phải một mét. Đế có y dương là trái, nên y âm một nghĩa là bên phải một mét. Khớp. Hình này giữ điểm P đứng yên, chỉ xoay bộ trục.

Bộ số đổi, điểm thì không.

Quên đổi quy ước trục là lỗi rất phổ biến: vật nằm sai hướng, tay máy với sang bên. Đổi hướng trục là một phép xoay, và phép xoay là một ma trận ba nhân ba. Xoay quanh trục z, tức đổi hướng đi, gọi là yaw, góc ký hiệu ψ.

Hàng một: cos ψ, âm sin ψ, không.

Hàng hai: sin ψ, cos ψ, không.

Hàng ba: không, không, một. Cho ψ tăng dần.

Tới chín mươi độ, cos bằng không, sin bằng một: véc-tơ hai, không, không thành không, hai, không. Véc-tơ quay một góc vuông, độ dài vẫn hai mét. Xoay quanh y gọi là pitch, chúc lên chúc xuống. Xoay quanh x gọi là roll, nghiêng sang bên.

Hai điều cần nhớ.

Một, xoay giữ độ dài: R chuyển vị nhân R bằng ma trận đơn vị, nên R nghịch đảo chính là R chuyển vị.

Hai, thứ tự xoay quan trọng: xoay quanh z rồi quanh x ra kết quả khác xoay quanh x rồi quanh z. Chỉ xoay thì chưa đủ, vì gốc hai hệ còn nằm ở hai chỗ khác nhau. Điểm trong hệ A bằng R nhân điểm trong hệ B, rồi cộng t. R là hướng của hệ B nhìn từ hệ A.

t là vị trí gốc của hệ B trong hệ A, đơn vị mét.

Mẹo như với K ở chặng hai: thêm một số một vào cuối điểm, rồi dựng ma trận bốn nhân bốn. R ở góc trên trái, t ở cột cuối, hàng cuối là không, không, không, một. Hàng cuối ấy gộp xoay và dời thành một phép nhân duy nhất. Khi nối chuỗi, phép bên phải được áp dụng trước.

Ví dụ. Robot đứng ở mười, năm, không trong hệ thế giới, quay đầu yaw chín mươi độ.

Điểm nằm trước mũi robot hai mét, cao năm mươi xăng-ti-mét: trong hệ đế là hai, không, không phẩy năm.

Xoay trước: R nhân điểm ra không, hai, không phẩy năm.

Rồi cộng t: mười, bảy, không phẩy năm mét. Gộp thành một phép nhân bốn nhân bốn cũng ra đúng mười, bảy, không phẩy năm. Xoay quanh gốc đế trước, rồi mới dời gốc.

Mình tự nhân hàng hai: một nhân hai, cộng năm. Ra bảy. Khớp. Đến lượt bạn.

Cùng robot ấy: mười, năm, không, yaw chín mươi độ.

Một điểm cách đế ba mét sang trái: không, ba, không. Tìm toạ độ của nó trong hệ thế giới. Bấm dừng video nhé. Xoay trước.

Hàng một của R là không, âm một, không, nhân với không, ba, không ra âm ba. Hàng hai ra không. Được âm ba, không, không.

Cộng t: mười trừ ba là bảy, năm cộng không là năm. Đáp án bảy, năm, không. Trên robot, các phép biến đổi nối đuôi nhau. Camera gắn vào đế, đế đứng trong thế giới.

Muốn biết điểm camera thấy nằm đâu trong thế giới,

ta nhân hai ma trận: phép từ đế sang thế giới nhân phép từ camera sang đế.

Đọc từ phải sang trái: đưa điểm từ camera sang đế trước, rồi từ đế sang thế giới. Hai chữ B kề nhau triệt tiêu, còn lại phép từ camera sang thế giới.

Tay máy cũng làm vậy: đưa vị trí gói hàng từ hệ camera sang hệ đế để biết đường gắp.

Giống nối ống nước: đầu này khớp đầu kia.

Đôi khi cần đi ngược: biết một điểm của thế giới nằm đâu so với robot. Đó là nghịch đảo của T. Minh hỏi GPT cách đảo ngược T.

GPT trả lời trên màn hình: phần xoay thì nghịch đảo chỉ là chuyển vị.

Nghe đúng, nhưng luật là luật: xoay hai, không, không đi chín mươi độ ra không, hai, không; xoay ngược lại về hai, không, không. Đúng thật.

GPT viết tiếp: còn phần dời thì dễ hơn, chỉ cần đổi dấu t. Bằng chứng đâu? Mình thử với robot ở mười, năm, không, yaw chín mươi độ. Theo GPT, gốc thế giới nhìn từ đế là âm mười, âm năm, không.

Đưa điểm ấy về thế giới: xoay ra năm, âm mười, không; cộng t ra mười lăm, âm năm, không. Đâu phải gốc thế giới. Còn điểm âm năm, mười, không thì xoay ra âm mười, âm năm, cộng t được đúng gốc. Vậy đáp án là âm năm, mười, không.

GPT đúng một nửa.

Vector t nằm trong hệ thế giới, mà ta cần nó trong hệ đế: phải xoay ngược bằng R chuyển vị trước, rồi mới đổi dấu. Suy ra cho chắc. Điểm A bằng R nhân điểm B, cộng t.

Trừ t rồi nhân R chuyển vị: điểm B bằng R chuyển vị nhân điểm A, trừ R chuyển vị nhân t. Vậy cột cuối là âm R chuyển vị nhân t. Với robot này, R chuyển vị nhân t bằng năm, âm mười, không; đổi dấu ra âm năm, mười, không. Giờ làm trọn vẹn mục hai của Phiếu.

Điểm LiDAR: sáu, âm một, âm không phẩy sáu mét. Bước một, từ LiDAR sang đế. LiDAR gắn cao không phẩy chín mét so với gốc đế và không xoay,

nên chỉ cộng không, không, không phẩy chín: được sáu, âm một, không phẩy ba.

Bước hai, từ đế sang camera, chính là nghịch đảo của ᴮT_C vừa học: trừ t trước, xoay ngược bằng R chuyển vị sau. Camera nằm ở không phẩy ba, không, không phẩy sáu so với đế;

ta trừ vị trí ấy: năm phẩy bảy, âm một, âm không phẩy ba.

Rồi xoay ngược, tức đổi trục từ đế về camera: X bằng trừ y, bằng một; Y bằng trừ z, bằng không phẩy ba; Z bằng x, bằng năm phẩy bảy. Trong hệ camera, điểm LiDAR là một, không phẩy ba, năm phẩy bảy mét.

Hai phép ấy là tham số ngoại, extrinsics: vị trí và hướng lắp cảm biến lên đế, đo bằng hiệu chuẩn. Điểm vẫn đứng yên; mỗi phép chỉ đổi gốc và hướng trục.

Còn một bước cuối: từ hệ camera ra pixel, bằng K của chặng hai. Lần này Minh không hỏi chatbot trước.

Phép này mình tự tính, đúng luật: tin số, không tin giọng. u bằng tám trăm nhân một chia năm phẩy bảy,

cộng sáu trăm bốn mươi: khoảng bảy trăm tám mươi. v bằng tám trăm nhân không phẩy ba chia năm phẩy bảy,

cộng ba trăm sáu mươi: khoảng bốn trăm linh hai.

Đáp án mục hai của chị Lan: điểm LiDAR rơi vào pixel bảy trăm tám mươi, bốn trăm linh hai, hơi lệch phải và xuống so với tâm ảnh.

Minh dán phép tính vào tab Claude để so: cũng ra bảy trăm tám mươi, bốn trăm linh hai. Nhưng thứ Minh tin là phép tính của chính mình. Extrinsics là con số đo, nên có thể sai, và sai rất nhỏ cũng gây hậu quả lớn.

Có hai kiểu sai: lệch xoay và lệch dời. Với điểm gần tâm ảnh, lệch xoay một góc theta thì trên ảnh lệch tám trăm nhân tang theta pixel. Ngoài đời, một độ có tang khoảng không phẩy không một bảy lăm, nên vật ở hai mươi mét lệch ba mươi lăm xăng-ti-mét. Lệch dời d thì trên ảnh lệch tám trăm nhân d chia Z, vật càng xa càng ít.

Dời năm xăng-ti-mét, vật ở mười mét lệch bốn pixel, ở hai mươi mét còn hai.

Đó là phép thử phân biệt: đặt mốc trên cùng hướng nhìn, đo ở mười mét rồi hai mươi mét; gần như không đổi thì nghiêng về xoay, giảm một nửa thì nghiêng về dời.

Tay máy cũng vậy: lệch một độ, vật cách nửa mét, gắp hụt chừng không phẩy chín xăng-ti-mét, đúng cỡ vụ hụt tuần này. Nên extrinsics cần kiểm lại sau mỗi va chạm. Đến lúc bạn thử sức. Robot đứng yên, mà điểm LiDAR chiếu lên ảnh luôn lệch mười bốn pixel sang trái.

Nguyên nhân khả dĩ nhất là gì? A, extrinsics xoay lệch khoảng một độ. B, độ trễ của LiDAR. C, sai số GNSS.

Minh đưa câu này cho GPT.

GPT chọn B, độ trễ của LiDAR: dữ liệu đến chậm thì chiếu lệch, rõ như ban ngày. Bằng chứng đâu? Độ trễ gây lệch bằng vận tốc nhân thời gian trễ. Robot đứng yên, không quay, người cũng đứng yên, thì trễ bao nhiêu cũng lệch bằng không.

Lệch lại cố định sang trái, đúng kiểu lệch góc. Nếu là một độ thì tám trăm nhân tang một độ ra mười bốn pixel, đúng con số công cụ báo. Vậy GPT nhầm. Đứng yên thì độ trễ không gây lệch được.

Đáp án là A: lệch cố định theo một hướng là dấu hiệu phù hợp nhất với extrinsics. Một độ mới là giả thuyết khớp số, chưa phải kết quả đo.

C cũng sai: GNSS không tham gia phép chiếu từ LiDAR lên ảnh. Muốn xác nhận, kiểm lại K và méo ống kính trước, vì c x sai cũng gây lệch ngang cố định. Rồi đo mốc ở mười mét và hai mươi mét trên cùng hướng nhìn; vẫn mười bốn pixel thì nghiêng về xoay. Trên robot thật, các phép T không nằm trên giấy mà nằm trong ROS, khung phần mềm cho robot.

Thư viện tf giữ chúng thành một cây. Gốc là map, rồi odom, rồi base_link là đế robot. Dưới đế là camera_link, kèm camera_optical_frame theo trục ảnh như hệ C của ta, rồi lidar_link, imu_link và arm_ee, đầu tay máy. Cạnh liền màu đỏ đổi theo thời gian, như vị trí robot.

Cạnh đứt màu xanh cố định, chính là extrinsics đã hiệu chuẩn. Phép xoay trong tf lưu bằng quaternion, bốn số x, y, z, w trong message ROS, gọn hơn ma trận ba nhân ba.

Muốn biết điểm nằm đâu, chỉ cần hỏi lookup: đích, nguồn, và thời điểm t. tf tự nối chuỗi và đảo ngược giúp bạn.

Nhớ chữ t ở đó: thời gian là chuyện của chặng sau.

Minh điền dòng ba của Phiếu: chuỗi từ LiDAR sang đế sang camera, rồi pixel bảy trăm tám mươi, bốn trăm linh hai.

Mười bốn pixel lệch khi đứng yên giờ đã có ứng viên: extrinsics, khớp với một độ lệch xoay. Chưa đo lại, nên mới là giả thuyết; hướng sửa là hiệu chuẩn lại. Nhưng đồng hồ thứ hai vẫn đỏ.

Hình học khớp được một nửa: chạy thì vẫn tụt không phẩy mười lăm mét. Hệ toạ độ không giải thích được cái này. Chắc phải là chuyện thời gian.

---

## 5. 5. Thời gian
**File:** 07_5. Thời gian.mp4 | **Duration:** PT8M13S

Thứ Năm.

Lệch cố định đã có ứng viên, còn đồng hồ đỏ thứ hai vẫn nhấp nháy: robot chạy một phẩy năm mét mỗi giây thì trên bản đồ nhìn từ trên xuống, điểm LiDAR tụt lại không phẩy mười lăm mét. Muốn tìm thủ phạm, mình phải ghép các số đo theo thời gian.

Điều đầu tiên: mỗi cảm biến có một nhịp riêng. IMU hai trăm hertz, encoder một trăm, camera ba mươi, còn GNSS và LiDAR mười hertz. Mỗi cảm biến lại đo vào những lúc riêng, kể cả khi đồng hồ đã đồng bộ. Camera cứ ba mươi ba mili giây mới có một ảnh, nhưng ảnh ấy hiếm khi rơi đúng lúc LiDAR có mẫu.

LiDAR còn tệ hơn: nó không có mẫu tại một thời điểm, vì một vòng quét kéo dài cả trăm mili giây. Vậy muốn ghép hai cảm biến, ta phải ghép theo thời gian. Muốn chúng đo đúng cùng lúc thì phải chủ động kích chụp bằng trigger, chuyện ấy ở cuối chặng.

Mỗi số đo có hai thời điểm khác nhau: lúc cảm biến ghi, và lúc máy tính nhận được. Lấy camera làm ví dụ. Phơi sáng mất mười mili giây, truyền và driver mất hai mươi. Ảnh bắt đầu phơi sáng ở mốc không.

Driver nhận nó ở ba mươi mili giây. Rồi detector suy luận thêm ba mươi mili giây như Buổi năm, và ở sáu mươi mili giây mới có box. Nghĩa là khi robot cầm được cái box, người trong ảnh đã ở chỗ cũ sáu mươi mili giây. Robot chạy một phẩy năm mét mỗi giây nên đã đi thêm không phẩy không chín mét.

Quy tắc cần nhớ: luôn ghi mốc lúc chụp. Ghi mốc lúc nhận thì mốc đã sai ba mươi mili giây ngay từ đầu.

Trễ biến thành sai lệch vị trí qua một công thức rất gọn: delta x bằng v nhân delta t. Delta x là độ lệch vị trí tính bằng mét, v là vận tốc, delta t là độ lệch thời gian tính bằng giây. Lấy độ lệch thời gian một trăm mili giây, tức không phẩy một giây. Robot chạy một phẩy năm mét mỗi giây thì lệch không phẩy mười lăm mét.

Đúng con số trên đồng hồ đỏ của Minh; đó là mét thật dọc hướng chạy, trên ảnh chỉ xê vài pixel. Nếu robot tiến về phía một người cũng đi một phẩy năm mét mỗi giây, vận tốc tương đối là ba mét mỗi giây, và độ lệch lên không phẩy ba mét.

Trên hình, kéo delta t từ không lên một trăm mili giây: thanh lệch dài ra đều đặn. Trễ càng lâu, lệch càng dài; vận tốc càng lớn, lệch càng dài. Minh hỏi GPT trễ một trăm mili giây có đáng lo không.

GPT trả lời trên màn hình: một trăm mili giây thôi, nhỏ xíu, còn ngắn hơn chớp mắt, bỏ qua được. Bằng chứng đâu? Mình không tin giọng, mình tin số. Robot một phẩy năm mét mỗi giây nhân không phẩy một giây, ra không phẩy mười lăm mét, tức mười lăm xăng-ti-mét.

Còn xe năm mươi bốn ki-lô-mét một giờ là mười lăm mét một giây. Mười lăm nhân không phẩy một, ra một phẩy năm mét. Đó là cả một mét rưỡi, đâu phải nhỏ xíu. Vậy GPT nhầm.

Nhỏ hay không phụ thuộc vận tốc nhân độ trễ, chứ không phải con số trễ đứng một mình. Đúng thế. Một trăm mili giây nghe ngắn với người, nhưng với một vật đang chuyển động, nó là quãng đường. Biết trễ bao nhiêu rồi, giờ ghép thế nào?

Cách phổ biến là nội suy tuyến tính theo thời gian.

Giả sử vị trí x của robot đo được ở hai mốc: một mét lúc hai phẩy hai giây, một phẩy ba mét lúc hai phẩy bốn giây. Nhưng ảnh camera chụp ở hai phẩy ba giây, nằm giữa hai mốc. Ta đặt alpha bằng t trừ t không, chia t một trừ t không. Ở đây alpha là không phẩy một chia không phẩy hai, bằng một nửa.

Rồi x bằng x không, cộng alpha nhân hiệu x một trừ x không. Một cộng không phẩy năm nhân không phẩy ba, bằng một phẩy mười lăm mét. Với vị trí thì nội suy từng toạ độ.

Với phép xoay thì dùng slerp: đi theo cung giữa hai phép xoay, chứ không nội suy từng góc riêng lẻ. Đến lượt bạn.

Cùng hai mốc: một mét lúc hai phẩy hai giây, một phẩy ba mét lúc hai phẩy bốn giây. Ảnh chụp lúc hai phẩy hai mươi lăm giây. Tính alpha và vị trí x. Alpha bằng không phẩy không năm chia không phẩy hai, là không phẩy hai mươi lăm.

x bằng một cộng không phẩy hai mươi lăm nhân không phẩy ba, ra một phẩy không bảy mươi lăm mét.

Kiểm lại bằng mắt: hai phẩy hai mươi lăm nằm gần mốc đầu hơn mốc cuối, nên x phải gần một mét hơn là gần một phẩy ba. Một phẩy không bảy mươi lăm hợp lý. Nội suy quan trọng nhất ở LiDAR, vì một vòng quét kéo dài một trăm mili giây, và trong thời gian ấy robot không đứng yên. Giả sử robot quay chín mươi độ mỗi giây.

Trong một trăm mili giây, nó quay chín độ. Tường thẳng cách hai mươi mét, nhưng điểm đầu và điểm cuối vòng được đo lúc robot đã quay thêm chín độ, mà máy lại gán cho cùng một pose. Khi đó cùng một điểm ở hai mươi mét bị đặt lệch hai nhân hai mươi nhân sin của bốn phẩy năm độ, chừng ba phẩy một mét, và bức tường thẳng bị gãy.

Chạy thẳng cũng méo: một trăm mili giây ở một phẩy năm mét mỗi giây là không phẩy mười lăm mét.

Cách sửa méo trong một vòng là deskew: mỗi điểm có một mốc riêng, ta nội suy pose của robot ở mốc ấy, rồi đưa mọi điểm về một mốc chung. Pose là vị trí và hướng của robot, chính là ma trận T mà ta vừa học. Có ba cách để các cảm biến bớt lệch pha.

Cách một là kích hoạt phần cứng, trigger: camera chụp đúng khi LiDAR quay tới hướng trước. Bộ dữ liệu KITTI làm như vậy. Cách hai là dùng đồng hồ chung. PTP đồng bộ đồng hồ qua mạng, có thể sai dưới một micro giây nếu có timestamp phần cứng; NTP thường cỡ mili giây.

Cách ba là ghép bằng phần mềm: chọn bản tin có mốc gần nhất. LiDAR mười hertz, nếu có mẫu cả trước lẫn sau ảnh, thì sai tối đa năm mươi mili giây, ở một phẩy năm mét mỗi giây là không phẩy không bảy mươi lăm mét. Cách ba dễ làm nhất nhưng còn dư sai số; hai cách trên cho mốc chặt hơn. Chọn cách nào là tuỳ độ chính xác mà bài toán cần.

Một trăm mili giây là số mình suy ngược từ không phẩy mười lăm chia một phẩy năm. Nhưng nó từ đâu ra? Chưa ai đo, nên mới có giả thuyết.

Một: LiDAR gắn mốc ở đầu vòng quét, camera chụp lúc cuối vòng, cách nhau cỡ một trăm mili giây.

Hai: một luồng bị đóng mốc lúc nhận chứ không phải lúc đo. Khi đó trễ truyền và driver, ba mươi đến sáu mươi mili giây, cộng sai số ghép gần nhất, có thể dồn lại quanh một trăm. Mình chưa kết luận được. Muốn biết nguồn thì ghi cả mốc lúc đo lẫn lúc nhận cho hai cảm biến, rồi so từng cặp đã ghép.

Còn chạy không phẩy bảy lăm mét mỗi giây mà độ tụt còn khoảng không phẩy không bảy lăm thì giả thuyết thời gian mạnh thêm. Cách sửa thì cần rõ. Deskew chỉ sửa méo trong một vòng quét. Muốn đưa điểm LiDAR về lúc camera chụp, dùng pose lúc LiDAR đo để đưa điểm ra hệ thế giới, rồi pose nội suy tại mốc ảnh để đưa điểm vào hệ camera, cuối cùng mới chiếu lên ảnh.

Đến lúc bạn thử sức. Giả sử extrinsics đã được hiệu chuẩn lại, nên robot đứng yên thì điểm LiDAR khớp với ảnh. Chạy một phẩy năm mét mỗi giây thì lệch không phẩy mười lăm mét. Nguyên nhân là gì, và độ lệch thời gian là bao nhiêu?

A, extrinsics lệch một độ. B, lệch thời gian khoảng một trăm mili giây. C, biến dạng ống kính. Trong ba lựa chọn, B phù hợp nhất.

Lệch chỉ xuất hiện khi chuyển động, nên nghi thời gian: delta t bằng delta x chia v, không phẩy mười lăm chia một phẩy năm, bằng không phẩy một giây. A và C sai, vì extrinsics lệch và biến dạng ống kính cho lệch cả khi robot đứng yên, mà ở đây đứng yên đã khớp.

Cuối chiều thứ Năm, dòng bốn vào Phiếu: công thức delta x bằng v nhân delta t, kèm bốn việc cần làm là ghi mốc lúc chụp, nội suy pose về mốc ảnh, deskew và đồng bộ.

Hai cái đồng hồ đỏ giờ đã có nghi phạm: một cái nghi hình học, một cái nghi thời gian, và cái nào cũng có phép thử. Đủ số cho báo cáo rồi. Mai là thứ Sáu.

---

## 6. 6. Khớp và báo cáo
**File:** 08_6. Khớp và báo cáo.mp4 | **Duration:** PT4M49S

Thứ Sáu. Minh đưa Phiếu đối chiếu cho chị Lan, và trả lời đúng ba câu chị đã giao từ thứ Hai.

Câu một: mỗi cảm biến đo gì, nhanh cỡ nào, hỏng ra sao. Bạn thử tự nói lại câu một trước khi nghe Minh trả lời. Sáu cảm biến ạ.

IMU hai trăm hertz, mịn nhưng trôi: ba mươi giây sau sai hai mươi hai phẩy năm mét. Encoder một trăm hertz đo quãng đường, sai vài phần trăm vì bánh trượt. Camera ba mươi hertz cho ảnh, hỏng khi chói hoặc tối; RGB-D trên tay cũng ba mươi hertz, hỏng dưới nắng gắt. LiDAR mười hertz cho khoảng cách, hỏng trước mưa và kính, một vòng quét kéo dài một trăm mili giây.

GNSS mười hertz, sai vài mét và mất dưới mái che, nên mất ba mươi giây thì em tin encoder. Câu hai. Điểm LiDAR sáu, âm một, âm không phẩy sáu mét. Sang hệ đế thành sáu, âm một, không phẩy ba.

Sang hệ camera thành một, không phẩy ba, năm phẩy bảy. Qua ma trận K ra pixel bảy trăm tám mươi, bốn trăm linh hai.

Chị tự nhân lại: tám trăm nhân một chia năm phẩy bảy, cộng sáu trăm bốn mươi, ra bảy trăm tám mươi phẩy bốn. Khớp.

Câu ba, câu chị quan tâm nhất: vì sao lệch, mỗi cái do gì, sửa ở đâu? Có hai lỗi, hai nguyên nhân. Đứng yên mà lệch mười bốn pixel là lệch cố định, khớp nhất với extrinsics xoay lệch khoảng một độ, vì tám trăm nhân tang một độ ra chừng mười bốn pixel.

Đó mới là giả thuyết: em sẽ kiểm lại K, rồi đo ở mười mét và hai mươi mét trên cùng hướng nhìn; vẫn mười bốn pixel thì nghiêng về xoay.

Sửa bằng hiệu chuẩn lại extrinsics: chụp một mục tiêu mà camera và LiDAR cùng thấy, rồi tối ưu T cho sai số tái chiếu dưới nửa pixel. Nên làm ngay sau mỗi va chạm, rồi đo lại để xác nhận. Chạy một phẩy năm mét mỗi giây mà tụt không phẩy mười lăm mét dọc hướng chạy thì suy ngược ra lệch thời gian cỡ một trăm mili giây. Nguồn của nó em chưa đo; phép thử là chạy không phẩy bảy lăm mét mỗi giây, độ tụt phải còn không phẩy không bảy lăm.

Sửa bằng cách ghi mốc lúc đo, đồng bộ, rồi đưa điểm LiDAR ra hệ thế giới bằng pose lúc LiDAR đo, và vào hệ camera bằng pose lúc ảnh chụp. Deskew chỉ sửa méo trong một vòng quét. Chị vặn một câu. Sao em biết hai lỗi này không phải cùng một nguyên nhân, hay cùng xảy ra một lúc?

Em tách bằng cách so đứng yên với chạy ạ. Đứng yên thì độ trễ không tạo ra lệch, nên mười bốn pixel là hình học. Khi chạy thì hai lỗi cùng có mặt. Phần lệch thêm nếu tăng theo vận tốc thì nghiêng về thời gian, vì hình học không đổi theo vận tốc; phép thử nửa tốc độ sẽ cho biết.

Có số, có cách tách, có phép thử. Chị chấm đạt cả ba câu. Chị sẽ nhờ anh Tùng đặt lịch hiệu chuẩn lại. Dòng cuối của Phiếu được đóng dấu.

Đứng yên lệch mười bốn pixel, phù hợp với extrinsics xoay chừng một độ, nên hiệu chuẩn lại rồi đo lại. Chạy lệch không phẩy mười lăm mét, suy ra lệch thời gian chừng một trăm mili giây, nên ghi mốc lúc chụp, đồng bộ và nội suy.

Nhìn lại cả tuần: năm lần Minh đem câu trả lời của GPT ra thử bằng số, và cả năm lần đều phải sửa ít nhất một phần. GPT giúp mình tra nhanh. Nhưng trên Phiếu chỉ có số đo của anh Tùng và những phép tính mình đã tự kiểm. Tóm lại Buổi sáu có bốn ý.

IMU dày nhưng trôi, GNSS không trôi nhưng thưa và thô. K đổi điểm ba chiều thành pixel, và một pixel là một tia. T bốn nhân bốn đổi hệ toạ độ, nối thành chuỗi từ LiDAR sang đế sang camera.

Và delta x bằng v nhân delta t: một trăm mili giây ở một phẩy năm mét mỗi giây là không phẩy mười lăm mét.

Và nhớ cách tách hai lỗi: lệch cố định thì nghi extrinsics, lệch tăng theo vận tốc thì nghi thời gian, rồi làm phép thử để xác nhận.

Đặt Buổi sáu vào bản vẽ pipeline: hàng chính đi từ cảm biến sang nhận thức, theo dõi, ước lượng, chính sách, kế hoạch và điều khiển, rồi đến robot.

Buổi sáu đặt nền cho khối cảm biến: mọi khối phía sau đều đọc dữ liệu qua ma trận nội K, ma trận biến đổi T và mốc thời gian. Mình biết điểm ở đâu và khi nào. Nhưng nói "người cách sáu mét" thì mới chỉ là đoán từ chiều cao một phẩy bảy mét. Đúng vậy.

Ta đã biết điểm nằm trên tia nào, trong hệ nào, nhờ K và T. Đã biết khi nào, nhờ mốc thời gian.

Còn thiếu là xa bao nhiêu: độ sâu Z của từng pixel. Một pixel mới chỉ là một tia. Muốn nói người cách sáu mét thì phải đo khoảng cách chứ không chỉ có tia.

Đó là việc của Buổi bảy: stereo, đám mây điểm và 3D detection. Tài liệu đọc thêm nằm trong khung. Hẹn gặp bạn ở Buổi bảy.

---
