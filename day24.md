# Day 24: Sensor Fusion & Motion Prediction

- **Ngày học:** 10/12/2026
- **Nguồn:** `K5-Track4-Lec-day9-for-student.pdf`
- **Số trang:** 87

> Văn bản được trích xuất từ PDF và giữ nguyên thứ tự trang. Sơ đồ, hình ảnh hoặc nội dung tương tác có thể không được thể hiện đầy đủ bằng văn bản.

## Slide 1

K = 5 QUỸ ĐẠO  

Camera  

TRACK 4 · COURSE  

AI for Robotics  
LiDAR  

FUSION  

and Autonomous Radar  

Vehicles truck 0.91  

person 0.94  
LECTURE  
DAY  

9 Sensor Fusion & Motion car 0.97  

Prediction  

AI20K · AI in Action  

Nguyen Mau Dzung  

## Slide 2

?  
H ÃY S U Y N G H Ĩ . . .  

“Vì sao xe tự hành cần nhiều loại cảm biến?”  

Giữ câu hỏi này trong đầu khi học bài hôm nay  

## Slide 3

Nội dung bài học  

Fusion trong pipeline xe tự lái  
Vì sao hợp nhất cảm biến  
01 18 phút · mỗi cảm biến có một kiểu sai số, hợp lại thì bù cho nhau  
02 40 phút · trên dữ liệu thật: chiếu, đồng bộ, theo dõi, bộ lọc, và chọn cái  
nào cho xe  

Dự đoán chuyển động Chẩn đoán lỗi  
03 46 phút · phần mới: vật này 3 giây nữa ở đâu? Từ mô hình vận tốc không 04 17 phút · bộ lọc có tự biết mình sai không? NIS (bình phương đổi mới chuẩn  
đổi tới mô hình học, và cách chấm điểm hoá), độ trễ, calib, và quay lại tình huống camera và LiDAR báo khác nhau  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 3 / 87  

## Slide 4

Đầu ra cuối buổi Hợp nhất cảm biến và dự đoán chuyển động  

Nói được vì sao phải hợp nhất nhiều cảm biến và Kalman điều chỉnh mức Lịch buổi · ước tính  
1  
tin cậy giữa dự đoán và phép đo thế nào.  
Phần Phút  

Chiếu hộp LiDAR lên ảnh, và thấy lệch calib vài độ hay trễ 100 ms làm 1 · Vì sao hợp nhất 18  
2  
hộp trượt bao xa. 2 · Fusion trong pipeline xe tự lái 40  
Nghỉ 5  
Chọn bộ lọc: Kalman Filter (KF, bộ lọc Kalman), Extended Kalman Filter 3 · Dự đoán chuyển động 46  
(EKF, Kalman mở rộng cho mô hình phi tuyến), Unscented Kalman Filter 17  
4 · Chẩn đoán lỗi  
3 (UKF, Kalman không mùi) hay Particle Filter (bộ lọc hạt); và chọn kiểu  
Tổng kết, phỏng vấn, sang Ngày 10 10  
fusion (early, mid, late: trộn sớm, giữa, muộn) cho một tình huống xe tự  
lái. Tổng ước tính (mục tiêu 120) 136  

dự đoán đo ước lượng  
Dự đoán quỹ đạo: từ mô hình đơn giản Constant Velocity (CV, vận tốc  
Ba màu này giữ nguyên nghĩa suốt buổi.  
không đổi) và Constant Turn Rate and Velocity (CTRV, vận tốc và tốc độ  
4 quay không đổi) tới mô hình học; đọc Average Displacement Error  
(ADE, sai số vị trí trung bình), Final Displacement Error (FDE, sai số ở  
điểm cuối) và Miss Rate (tỉ lệ trượt).  

Nhắc lại  
Kalman, tracking và hình học camera đã học ở các bài trước; hôm  
nay nhắc nhanh, chạy trên dữ liệu thật, rồi học dự đoán chuyển  
động.  
AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 4 / 87  

## Slide 5

Một khoảnh khắc thật qua mắt LiDAR 14 000 điểm · kéo để xoay · cuộn để thu phóng  

3D Từ trên Bên  

Màu theo độ cao Theo cường độ phản xạ  

Hiện hộp nhãn  

Đọc hình  
Mỗi chấm là một tia laser dội về. Xe là cụm  
chấm có khối; xa dần thì thưa dần.  

14000 điểm · 37 hộp: Car 22, Truck 1, Cyclist 12,  
Pedestrian 2  

vàng xe xanh xe đạp hồng người đi bộ  

Nguồn: dữ liệu lab W6 (sequence 01, frame 50), giấy phép chưa xác nhận, chỉ  
minh hoạ trong lớp. Đã lấy mẫu 14 000 điểm; trục xe: tiến là +x.  

kéo: xoay · Shift hoặc chuột phải: dịch · cuộn: zoom  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 5 / 87  

## Slide 6

01  
PHẦN 1  

Vì sao hợp nhất cảm biến  
18 phút · mỗi cảm biến có một kiểu sai số, hợp lại thì bù cho nhau  

## Slide 7

Phần 1 trong một dòng Nhắc nhanh từ bài Kalman Filter  

Vấn đề Cách giải Công cụ  

Mỗi cảm biến đo nhiễu và có điểm mù riêng Trộn các phép đo, tin bên nào chắc hơn nhiều hơn Bộ lọc Kalman (Kalman Filter, KF)  

Đo Dự đoán Ước lượng  
Cảm biến cho một con số kèm độ Mô hình chuyển động cho biết lẽ ra Trộn hai thứ trên theo độ tin cậy:  
nhiễu (chắc hay không chắc). vật đang ở đâu. đáp án tốt hơn cả hai.  

Cách hình dung  
Hệ số Kalman K (một số từ 0 đến 1) quyết định mức tin cậy: lúc này nên tin dự đoán từ mô hình chuyển động hay tin  
phép đo từ cảm biến, và tin bên nào bao nhiêu.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 7 / 87  

## Slide 8

Camera: ảnh là lưới điểm sáng Cảm biến 1 trong 5 · nguyên lý, đầu ra và hạn chế  

Đo cái gì  
Lượng ánh sáng rơi vào từng điểm ảnh (pixel) sau ống kính, theo ba kênh  
màu: đỏ (R), lục (G), lam (B). Từ ảnh suy ra hướng, hình dạng, màu, biển  
báo. Trường nhìn (Field of View, FOV) là góc ngang mà ống kính thu  
được.  

Đầu ra  
Một ảnh là ma trận H × W × 3 số nguyên 0 đến 255, khoảng 30 Hz (30  
ảnh mỗi giây).  
Mục Giá trị trong frame thật  
Kích thước ảnh (H × W × 3) 510 × 960 × 3 = 1.468.800 số  
Điểm ảnh (hàng 305, cột 478): (R, G, B) (175, 174, 183)  
Mỗi kênh màu số nguyên từ 0 đến 255  

Hạn chế  
Mất chiều sâu: vật nhỏ ở gần và vật lớn ở xa có thể trông giống nhau, nên  
khoảng cách phải suy ra và sai vài phần trăm. Đêm, ngược sáng, mưa làm  
ảnh kém đi.  

Tần số là bậc độ lớn điển hình, tuỳ thiết bị. Frame (một lần thu của cảm biến tại một thời điểm) lấy từ  
Hình trên: mọi điểm trên cùng một tia nhìn đều rơi vào cùng một điểm ảnh. Hình dưới: một bộ dữ liệu W6.  
vùng nhỏ của ảnh thật, phóng to tới từng điểm ảnh.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 8 / 87  

## Slide 9

LiDAR: đo khoảng cách bằng thời gian bay Cảm biến 2 trong 5 · nguyên lý, đầu ra và hạn chế  

Đo cái gì  
LiDAR (Light Detection and Ranging, dò tìm và đo khoảng cách bằng  
ánh sáng) đo thời gian bay t của một xung laser, từ lúc phát đến lúc dội  
≈ ⁸  
về. Ánh sáng đi với vận tốc c 3×10 m/s, đi rồi về nên:  
d = c · t / 2  
⁻⁹ ⁸ ⁻⁷  
Ví dụ: t = 100 ns (1 ns = 10 s) thì d = 3×10 × 10 / 2 = 15 m. Quét nhiều  
hướng thì được cả một đám điểm.  

Đầu ra  
Đám điểm (point cloud): mỗi điểm là (x, y, z, cường độ), khoảng 10 Hz;  
frame thật có 14.000 điểm.  
x (m) y (m) z (m) cường độ d (m) t = 2d/c (ns)  
1 6,64 2,84 -1,04 2 7,30 48,7  
2 32,22 3,34 0,14 1 32,39 216,1  
3 32,26 2,32 0,14 3 32,34 215,8  
4 36,76 -4,32 -0,48 1 37,02 246,9  
x tiến, y trái, z lên (hệ xe). Cường độ: độ mạnh xung dội về, đơn vị tương đối. d tính từ  
x, y, z.  

Hình trên: một xung laser đi tới vật rồi dội về. Hình dưới: nhìn từ trên cao một frame thật; Hạn chế  
bốn điểm đánh số 1 đến 4 là bốn dòng của bảng bên phải. Mưa, sương làm xung tán xạ; vật đen bóng hoặc kính dội về yếu nên có  
thể bị bỏ sót; càng xa điểm càng thưa. Không đọc được màu hay biển  
báo.  

Tần số là bậc độ lớn điển hình. Các điểm lấy từ frame thật của bộ dữ liệu W6.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 9 / 87  

## Slide 10

Radar: khoảng cách và vận tốc từ sóng dội về Cảm biến 3 trong 5 · nguyên lý, đầu ra và hạn chế  

Đo cái gì  
Radar (Radio Detection and Ranging, dò tìm và đo khoảng cách bằng  
sóng vô tuyến) đo khoảng cách r: thời gian bay của sóng milimét (ví dụ  
khoảng 77 GHz), tính như LiDAR. Vận tốc xuyên tâm (thành phần vận tốc  
dọc theo tia từ radar tới vật): nhờ hiệu ứng Doppler. Vật tiến lại gần thì  
sóng dội về có tần số cao hơn sóng phát, đi xa thì thấp hơn; f càng lớn Δ  
thì vật càng nhanh.  
v = Δf · λ / 2  
λ  
Đọc: lấy độ lệch tần số nhân bước sóng rồi chia đôi (chia đôi vì sóng đi  
và về). Ví dụ: 77 GHz có λ≈  
3,9 mm; v = 10 m/s cho f 5,1 kHz. Δ≈  
Đầu ra  
Danh sách phát hiện (r, góc, vận tốc xuyên tâm), khoảng 20 Hz.  
r (m) góc (độ) v_r (m/s) Ý nghĩa  
18,4 +2,1 +1,2 xe phía trước, đi xa dần  
42,7 −5,0 −8,5 xe ngược chiều, lại gần  
9,8 +31,0 0,0 vật cùng vận tốc với xe  
v_r dương: đi xa; âm: lại gần; tương đối so với xe mình. Số liệu minh hoạ, không phải  
Vật tiến lại gần Vật đứng yên so với xe Vật đi xa  
dữ liệu W6.  
Sóng phát (xanh) và sóng dội về (cam) được vẽ cùng thang. Tần số khác nhau thì độ dài  
một chu kỳ khác nhau. Hạn chế  
Góc thô (khoảng 1 đến 2°), nên vị trí ngang kém LiDAR; vật nhỏ hoặc  
không phải kim loại dội yếu; ít điểm, dễ lẫn phản xạ từ thành đường.  

Tần số và sai số là bậc độ lớn điển hình, tuỳ thiết bị.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 10 / 87  

## Slide 11

IMU: đo chuyển động của chính xe Cảm biến 4 trong 5 · nguyên lý, đầu ra và hạn chế  

Đo cái gì  
IMU (Inertial Measurement Unit, đơn vị đo quán tính) gồm gia tốc kế (đo  
gia tốc a, đơn vị m/s²) và con quay (đo tốc độ quay , đơn vị rad/s, tứcω  
radian mỗi giây). IMU không nhìn ra ngoài, chỉ cảm nhận chuyển động của  
chính xe. Muốn có vận tốc phải tích phân a một lần, muốn có vị trí phải  
tích phân hai lần.  

Đầu ra  
Gia tốc ba trục và tốc độ quay, từ 100 Hz trở lên (mỗi 10 ms một dòng).  
t (s) a_x a_y a_z ω_z (rad/s)  
0,000 +0,31 −0,02 9,79 +0,012  
0,010 +0,29 −0,01 9,81 +0,011  
0,020 +0,33 −0,03 9,80 +0,013  
a_x, a_y, a_z tính bằng m/s²; a_z ≈ 9,8 là trọng lực. Số liệu minh hoạ.  
Hạn chế  
Thời gian đã trôi t (s) 20  
Trôi theo thời gian: một sai số nhỏ b ở gia tốc, sau t giây thành sai số vị  
Sai số gia tốc b (m/s²) 0.02 trí ½·b·t². Càng lâu càng lệch; kéo thanh trượt để thấy. Vì vậy IMU chỉ tin  
được trong thời gian ngắn, và cần cảm biến khác kéo về.  
Sau 20 s: vận tốc lệch 0,40 m/s (= b·t), vị trí lệch 4,00 m (=  
½·b·t²). Giá trị b trong hình là ví dụ minh hoạ, không phải thông số của một thiết bị cụ thể.  
Sai số vị trí vượt mức 2 m của GNSS sau khoảng 14 s.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 11 / 87  

## Slide 12

GNSS: định vị từ khoảng cách tới vệ tinh Cảm biến 5 trong 5 · nguyên lý, đầu ra và hạn chế  

Đo cái gì  
GNSS (Global Navigation Satellite System, hệ thống định vị vệ tinh toàn  
cầu; GPS là một hệ thống cụ thể) đo thời gian tín hiệu đi từ từng vệ tinh  
(vị trí đã biết) tới máy thu, đổi ra khoảng cách d = c · t. Cần khoảng cách  
tới ít nhất 4 vệ tinh: ba để xác định vị trí, một để hiệu chỉnh đồng hồ của  
máy thu. Kết quả là vị trí toàn cục trên Trái Đất.  

Đầu ra  
Vĩ độ, kinh độ (độ), độ cao (m) và độ chính xác ước tính, 1 đến 10 Hz.  
t (s) vĩ độ kinh độ độ cao (m) σ (m)  
0,0 10,77690 106,70090 8,2 2,1  
1,0 10,77693 106,70093 8,4 2,0  
2,0 10,77697 106,70096 8,1 2,2  
σ là độ lệch chuẩn: cỡ sai số thường gặp. Số liệu minh hoạ.  
Hạn chế  
Sai số vài mét (khí quyển, tín hiệu dội qua nhà cao tầng); mất tín hiệu  
trong hầm hoặc giữa nhà cao tầng; tần số thấp, nên không đủ cho việc  
giữ làn.  

Minh hoạ hai chiều: biết khoảng cách tới mỗi vệ tinh thì máy thu nằm trên một đường tròn Sai số và tần số là bậc độ lớn ở nơi thoáng, tuỳ thiết bị.  
quanh vệ tinh đó; ba đường tròn cắt nhau ở một điểm. Vòng đứt nhỏ là sai số vài mét.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 12 / 87  

## Slide 13

Năm cảm biến, năm kiểu sai số Giá trị điển hình, thay đổi theo thiết bị cụ thể  

Cảm biến Giỏi Yếu Nhiễu điển hình  

Camera Hướng, nhận dạng, màu, biển báo Khoảng cách; đêm, chói, mưa Hướng ~0,1°; độ sâu vài % khoảng cách  

LiDAR Khoảng cách và hình khối 3D Mưa, sương, vật đen bóng; xa thì thưa Khoảng cách ~2 đến 3 cm  

Radar Vận tốc trực tiếp (Doppler), mưa vẫn đo Góc thô, khó thấy vật nhỏ Khoảng cách ~10 cm; góc ~1 đến 2°  

IMU Chuyển động ngắn hạn, tần số cao Trôi theo thời gian Sai số cộng dồn  

GNSS Vị trí toàn cục Hầm, nhà cao tầng ~1 đến 3 m ở nơi thoáng  

Các con số là bậc độ lớn tham khảo, không phải thông số của một hãng; dùng để so sánh tương đối.  

Các cảm biến có thể bất đồng  
Trời mưa hoặc xe sơn đen: camera vẫn thấy chiếc xe nhưng LiDAR có thể bỏ sót. Khi hai nguồn nói khác nhau, cần đối  
chiếu và tin bên nào chắc hơn, chứ không chọn ngẫu nhiên.  

Điểm mấu chốt: chỗ này cảm biến yếu thì cảm biến kia mạnh. Hợp lại, không bên nào phải đúng một mình.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 13 / 87  

## Slide 14

Chiếc xe thật nhìn bằng gì Bộ dữ liệu W6: 7 camera và 1 LiDAR 360 độ; hướng, FOV tính từ calib thật  

Cách dùng  
Kéo ô vuông cam (một vật) trên bản đồ. Bấm tên  
cảm biến để làm nổi bật, bấm nút Bật/Tắt để thêm  
hoặc bớt cảm biến. Vòng tròn đồng tâm là khoảng  
cách 10, 25, 50, 100 m.  

3: đối chiếu được giữa 3 cảm biến  
Cảm biến Hướng FOV Tầm (điển hình) Vật?  
cam01 0° · Trước 90° 50 m Bật thấy  
cam03 +1° · Trước, tele 53° 100 m+ Bật thấy  
cam05 +133° · Sau-trái 90° 50 m Bật không  
cam06 +58° · Trước-trái 90° 50 m Bật không  
cam07 −58° · Trước-phải 90° 50 m Bật không  
cam08 −128° · Sau-phải 90° 50 m Bật không  
cam09 −179° · Sau 90° 50 m Bật không  
LiDAR mọi hướng 360° 70 m Bật thấy  

Vật ở 38 m phía trước, 6 m bên trái (cách xe 38 m).  
Cảm biến thấy: cam01, cam03, LiDAR  
Hướng (yaw), FOV và vị trí tính từ cam_to_velo và ma trận nội tại K trong calib.json của lab W6  
(giấy phép chưa xác nhận). FOV (Field of View) là góc nhìn ngang. Tầm không có trong calib: là  
giá trị điển hình, tuỳ thiết bị.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 14 / 87  

## Slide 15

Hai cảm biến, một ước lượng Kéo độ nhiễu của từng cảm biến, xem kết quả hợp nhất dịch chuyển  

Ký hiệu  
σ (đọc là xích-ma) là độ lệch chuẩn: cỡ sai số thường  
gặp của một phép đo. σ = 2 m nghĩa là phép đo thường  
lệch cỡ 2 m. σ² là phương sai (đơn vị m²). σ₁ là σ của  
camera, σ₂ là σ của LiDAR; σ nhỏ nghĩa là cảm biến chắc.  

Camera: σ₁ (m) 6  
LiDAR: σ₂ (m) 1  

trọng số 1/σ² của camera 3% · của LiDAR 97%  
ước lượng = 28.08 m, σ = 0.99 m (nhỏ nhất trong  
ba đường)  

Đọc hình  
Đường xanh lá luôn hẹp hơn cả hai đường cam và nằm  
gần bên chắc hơn. Slide sau giải thích công thức.  

σ² = 1 / (1/σ₁² + 1/σ₂²)  
Thử  
σ₁  
Đặt camera = 12 và LiDAR σ₂ = 12. Ước lượng chọn ở đâu?  
Hẹp hơn bao nhiêu?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 15 / 87  

## Slide 16

Công thức này từ đâu ra Nhân hai đường chuông Gauss: độ chính xác cộng lại  

Bước 1 · Mỗi cảm biến là một đường chuông  
Mỗi phép đo cho biết vật có thể ở đâu: một đường chuông  
μ σ  
Gauss, đỉnh ở giá trị đo , độ rộng là . Camera: = 31 m,μ₁ σ₁  
μ₂ σ₂  
= 6 m (rộng). LiDAR: = 28 m, = 1 m (hẹp).  

Bước 2 · Cả hai cùng đúng thì nhân hai đường chuông  
Vị trí hợp lý là nơi cả hai cảm biến cùng cho là khả dĩ, nên  
nhân hai đường chuông. Tích vẫn là một chuông Gauss, hẹp  
hơn cả hai.  

Bước 3 · Độ chính xác cộng lại  
σ  
Gọi độ chính xác là 1/ ². Khi nhân chuông, độ chính xác  
cộng:  
1/σ² = 1/σ₁² + 1/σ₂²  
σ  
Ví dụ: 1/36 + 1/1 = 1,028 nên ² = 0,973 và σ ≈ 0,99 m, nhỏ  
hơn cả 1 m của LiDAR.  

Bước 4 · Đỉnh là trung bình có trọng số  
σ  
Nhân mỗi giá trị đo với trọng số 1/ ², cộng lại, chia cho  
tổng trọng số:  
μ = (μ₁/σ₁² + μ₂/σ₂²) / (1/σ₁² + 1/σ₂²)  
Ví dụ: (31/36 + 28/1) / 1,028 ≈ 28,1 m: gần LiDAR, vì LiDAR  
có trọng số 36 lần lớn hơn.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 16 / 87  

## Slide 17

Hệ số Kalman K quyết định mức tin cậy Một con số K quyết định tin mô hình hay tin phép đo  

R: nhiễu của phép đo ( , m)σ 3  
Q: nhiễu của mô hình chuyển  
σ  
động ( , m)  
0.4  

Thanh trượt hiển thị σ (độ lệch chuẩn, m); công thức bên dưới dùng phương sai σ².  
K bước 1 = 0.32 · K ổn định = 0.125  
K nhỏ: nghiêng về tin mô hình  

dự đoán đo ước lượng  

x̂ = x⁻ + K (z − x⁻) K = P⁻ / (P⁻ + R) P⁻ = P + Q  
x⁻ dự đoán vị trí trước khi nhận phép đo  
z phép đo của cảm biến (m)  
x̂ ước lượng sau khi trộn dự đoán và phép đo  
P, P⁻ phương sai (độ bất định) của ước lượng trước, và của dự đoán; P = P + Q ⁻  
R σ  
phương sai của phép đo = ( trên thanh trượt)²: cảm biến chính xác tới  
đâu  
Q σ  
phương sai của mô hình chuyển động = ( trên thanh trượt)²: xe có thể đổi  
vị trí bất ngờ bao nhiêu mỗi bước, tức mô hình đoán sai bao nhiêu  
K hệ số Kalman, từ 0 đến 1  

K gần 0: tin mô hình, bỏ qua đo. K gần 1: tin phép đo hoàn  
toàn.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 17 / 87  

## Slide 18

Một vòng lặp, hai nhịp Công thức đầy đủ ở bài Kalman Filter  

1 · Dự đoán 2 · Đo 3 · Cập nhật  
⁻  
xe chạy tiếp: x = F·x cảm biến báo z, nhiễu R ⁻ ⁻  
K = P Hᵀ (H P Hᵀ + R) ¹ ⁻  
⁻  
không chắc hơn: P = F P Fᵀ + Q lệch: y = z − H·x ⁻ x̂ = x⁻ + K·y  
dùng mô hình để đoán xe đang ở đâu cảm biến báo vị trí nào dùng hệ số K để trộn hai nguồn  

ước lượng hôm nay là điểm xuất phát dự đoán ngày mai  

Ở Ngày 8 bạn đã làm vòng này. Hôm nay hỏi: đưa nhiều cảm biến vào đây thế nào, và đoán xa hơn một nhịp thế nào?  
F: mô hình chuyển động · H: đổi trạng thái sang đại lượng cảm biến đo · Q, R: nhiễu mô hình, nhiễu đo · P: độ bất định · y: lệch giữa đo và dự đoán  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 18 / 87  

## Slide 19

Quiz 1 · Hệ số Kalman K DỰ ĐOÁN TRƯỚC  

Trời mưa, LiDAR nhiễu gấp 3 (R tăng 9  
lần). Hệ số K của bộ lọc sẽ…  
A · tăng, vì cần nhiều dữ liệu hơn  

B · giảm: bộ lọc bớt tin phép đo LiDAR, nghiêng về dự đoán và cảm biến khác  

C · không đổi, K là hằng số của thuật toán  

⁻  
K theo R, với P = 1 (tính từ công thức)  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 19 / 87  

## Slide 20

02  
PHẦN 2  

Fusion trong pipeline xe tự lái  
40 phút · trên dữ liệu thật: chiếu, đồng bộ, theo dõi, bộ lọc, và chọn cái nào  
cho xe  

## Slide 21

Vị trí của Phần 2 trong pipeline Fusion không phải một khối, nó nằm rải trong cả chuỗi  

1 · Vì sao 2 · Fusion trong pipeline 3 · Dự đoán 4 · Chẩn đoán  

Cảm biến Calib + đồng bộ Phát hiện Theo dõi Dự đoán Lập kế hoạch  
camera, LiDAR, radar cùng hệ, cùng giờ hộp 3D mỗi frame ghép ID + bộ lọc phần 3 hôm nay Ngày 10  

Phần 2 tập trung vào các khối này  
hình học, thời gian, liên kết, bộ lọc  

Quy tắc xuyên phần: cùng một thế giới, cùng một đồng hồ, rồi mới trộn.  

frame: một lần thu dữ liệu của các cảm biến tại một thời điểm. Pipeline xử lý lần lượt từng frame.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 21 / 87  

## Slide 22

Một khoảnh khắc, hai góc nhìn Cùng một frame thật: ảnh camera trước và bản đồ từ trên cao  

Nguồn: dữ liệu lab W6, giấy phép chưa xác nhận, chỉ minh hoạ  
Việc của buổi này trong lớp. Ảnh hạ cỡ 960x510.  

Ảnh cho ta cái gì (xe, người). LiDAR cho ở đâu (mét). Muốn dùng cả hai,  
trước hết phải nối hai bức tranh này.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 22 / 87  

## Slide 23

Chiếu LiDAR lên ảnh Dùng calib thật: ma trận nội tại K, phép biến đổi camera-LiDAR, méo ống kính  

Điểm LiDAR (màu = xa/gần)  

Hộp 3D  

u = K · (R·X + t)  
u: toạ độ pixel · X: điểm LiDAR (m) · R, t: quay và dịch từ hệ LiDAR  
sang hệ camera · K: ma trận nội tại của camera (tiêu cự, tâm ảnh).  

Kết quả kiểm bằng mắt  
Hộp xe và cụm điểm nằm đúng trên xe  
trong ảnh: calib của bộ này dùng được.  
Nếu hộp lệch khỏi xe, hãy kiểm tra calib  
trước khi kiểm tra bộ phát hiện (detector).  

14000 điểm LiDAR · 37 hộp  
K có fx = 959, méo k1 = -0.3121  

Hộp thấp, nhỏ ở xa nên khó thấy: xe càng xa thì pixel càng ít.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 23 / 87  

## Slide 24

Calib lệch vài độ thì sao? Kéo thanh trượt: hộp xanh = đúng, hộp đỏ = calib sai THỬ VÀ ĐỌC  

Lệch trái-phải (độ) 0  
Lệch lên-xuống (độ) 0  
Lệch nghiêng (độ) 0  

hộp xe lệch trung vị 0 px (ảnh 1920)  
ở 20 m: 0.00 m · ở 50 m: 0.00 m  

Vì sao nguy hiểm  
Lệch nhỏ ở camera thành lệch lớn ở xa:  
hộp rơi sang xe khác, hoặc ra ngoài vật.  

Đặt lại Lệch 1 độ  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 24 / 87  

## Slide 25

Quiz 2 · Một độ ở 50 mét DỰ ĐOÁN TRƯỚC  

Camera lệch 1° so với LiDAR. Vật cách  
50 m sẽ bị lệch ngang chừng bao nhiêu?  
A · 9 cm  

B · khoảng 0,9 m  

C · khoảng 9 m  

Lệch ngang = khoảng cách × tan(góc), tính từ công thức  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 25 / 87  

## Slide 26

Đồng bộ thời gian Dữ liệu cũ 100 ms nghĩa là vật đã đi chỗ khác  

Tốc độ vật (km/h) 50  
Độ trễ dữ liệu (ms) 100  

Δx = v · Δt = 13.9 m/s × 100 ms = 1.39 m  

km/h 50 ms 100 ms 200 ms  
30 0.42 m 0.83 m 1.67 m  
50 0.69 m 1.39 m 2.78 m  
90 1.25 m 2.50 m 5.00 m  
130 1.81 m 3.61 m 7.22 m  

Từ dữ liệu thật  
Trong chuỗi mẫu, xe thử chạy tới 15.5 m/s  
(ước lượng từ LiDAR, mục sau). Trễ 100 ms ở  
tốc độ đó là 1.55 m.  

Cách xử lý: gắn dấu thời gian từng phép đo, rồi dự đoán trạng thái tới  
đúng thời điểm đo trước khi cập nhật.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 26 / 87  

## Slide 27

Các cảm biến đo ở những thời điểm khác nhau Hz: số phép đo mỗi giây  

150 ms: cần biết trạng thái ở đây,  
nhưng không cảm biến nào đo đúng lúc này  

LiDAR  
10 Hz 20 120 220  

Camera  
30 Hz 5 38 72 105 138 172 205 238 272  

Radar  
20 Hz 40 90 140 190 240 290  

0 50 100 150 200 250 300  
thời gian (ms); số dưới mỗi dấu là dấu thời gian của phép đo  

Vấn đề  
Các phép đo không trùng giờ, nên không thể lấy trung bình “cùng lúc”: mỗi giá trị mô tả vật ở một thời điểm khác  
nhau.  

1 · Dự đoán 2 · Cập nhật 3 · Lặp lại  
Đưa trạng thái (vị trí, vận tốc) tới Trộn phép đo đó vào ước lượng, Xếp mọi phép đo theo thứ tự thời  
đúng giờ của phép đo bằng mô theo độ tin cậy của cảm biến. gian, xử lý lần lượt: 5 (camera), 20  
hình chuyển động. (LiDAR), 38 (camera), 40 (radar),  
...  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 27 / 87  

## Slide 28

Độ bất định theo thời gian Ngang: thời gian · dọc: độ bất định σ của vị trí (độ lệch chuẩn, càng thấp càng chắc)  

LiDAR 10 Hz Camera 30 Hz Radar 20 Hz  

Độ trễ của radar (ms) 0  

sai số RMS: 0.20 m · σ trung bình 0.20 m  
30 phép đo trong 3 s  

Cách đọc đồ thị  
Trục ngang: thời gian (giây). Trục dọc: độ bất  
σ  
định vị trí (mét). Đường xanh dương tăng dần  
giữa hai phép đo vì mô hình chuyển động chỉ là  
dự đoán, và giảm xuống khi có phép đo mới.  
Càng nhiều cảm biến, phép đo đến càng dày  
σ  
nên càng thấp.  

Mô phỏng một chiều, xe 12 m/s, nhiễu đo: LiDAR 0,3 m, camera 1,5 m  
(khoảng cách), radar 0,5 m. Độ trễ radar: thời gian từ lúc radar đo đến lúc  
dữ liệu tới bộ lọc. Vạch ngắn ở đáy: thời điểm phép đo đến (hàng trên  
LiDAR, giữa radar, dưới camera). Cùng seed cho mọi cấu hình.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 28 / 87  

## Slide 29

Xe tiến lên làm vật đứng yên trông như chạy lùi Phải trừ chuyển động của xe ta trước khi theo dõi  

Chưa bù chuyển động xe ta Đã bù  

Frame bắt đầu 22  

Ý chính  
LiDAR đo trong hệ tọa độ gắn với xe. Khi xe  
tiến lên, cột đèn và xe đỗ (vốn đứng yên)  
trông như chạy lùi. Nếu không trừ chuyển  
động của xe, tracker sẽ gán vận tốc giả  
cho chúng. Mỗi chấm là một vật ở một  
frame: nhạt là cũ, đậm là mới.  

12 vật đứng yên (xanh), 16 vật chạy (đỏ)  
vệt vật đứng yên: 0.7 m (chỉ còn sai số ước  
lượng)  

Chuyển động xe ta ước lượng bằng cách khớp điểm LiDAR giữa hai  
frame liên tiếp (ICP, tự viết); đây là ước lượng, có sai số, không phải đo  
từ GPS.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 29 / 87  

## Slide 30

Ghép phép đo với vật đang theo dõi Nhắc lại từ bài theo dõi vật: cổng (gating) rồi ghép Hungarian  

Độ nhiễu phép đo (m) 1  
Bán kính cổng (m) 5  

Cảnh khó Cảnh ngẫu nhiên  

vật đang theo dõi (dự đoán) phép đo mới  

Hungarian (mũi tên xanh): tổng 9.3, ghép 4/4  
Greedy: tổng 13.6, ghép 3/4 tệ hơn (đường đỏ đứt)  

Ba ý cần nhớ  
1 · Cổng: chỉ xét phép đo nằm trong bán  
kính quanh vị trí dự đoán.  
2 · Gần nhất trước: có thể để hai vật cùng  
giành một phép đo.  
3 · Hungarian: chọn cách ghép có tổng  
khoảng cách nhỏ nhất cho cả nhóm.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 30 / 87  

## Slide 31

Dựng track từ nhãn thật Kalman vận tốc không đổi + Hungarian, 60 frame dữ liệu W6  

Frame 14  

Phát  

frame 14: 18 vật · mới 6 ID  
cả chuỗi: 461 track · dài TB 3.6 frame · dài ≥10:  
36 · chỉ 1 frame: 184  

Nhãn có ID không?  
Không. Bộ nhãn chỉ có hộp từng frame. ID ở  
đây do ta dựng; không có “đáp án ID” để  
chấm.  

Trung thực về kết quả  
Các frame cách nhau 1 giây, nên một vật đi  
qua vùng quan sát rất nhanh; track ngắn là  
bình thường. Vài track ghép sai sang vật  
khác: cần kiểm bằng mắt.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 31 / 87  

## Slide 32

Trộn ở đâu: sớm, giữa, hay muộn? Early, mid, late fusion: trộn dữ liệu thô, đặc trưng, hay kết quả cuối  

giữ nhiều thông tin nhất; cần dữ liệu khớp  
EARLY ảnh + điểm MỘT mạng nhìn dữ liệu thô hộp 3D  
đồng bộ chặt, mất một sensor là hỏng  

đặc trưng cam  
MID trộn trong BEV (đặc trưng) hộp 3D cân bằng; nhiều hệ nghiên cứu hiện nay  
cần huấn luyện chung, khó giải thích  
đặc trưng LiDAR  

hộp từ camera  
ghép + Kalman theo độ tin track mô-đun, dễ gỡ lỗi, mất sensor vẫn chạy  
LATE bỏ phí thông tin thô  
hộp từ LiDAR  

Không có “đúng nhất”: trộn càng sớm càng giàu tin, càng muộn càng dễ kiểm chứng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 32 / 87  

## Slide 33

Mưa đêm: nên tin cảm biến nào? Vật cách 30 m, vùng bất định của từng cảm biến KÉO VÀ QUAN SÁT  

Mưa (LiDAR nhiễu hơn) 0  
Đêm (camera nhiễu  
0  
hơn)  

Camera LiDAR Radar  

Camera 2.04 m  
LiDAR 0.21 m  
Radar 1.12 m  
Hợp nhất 0.17 m  

Thanh: sai số RMS (căn bậc hai của trung bình bình phương sai số vị trí)  
trên 400 lần mô phỏng; thanh càng ngắn càng chính xác. Thanh xanh lá  
“Hợp nhất” là kết quả trộn các cảm biến đang bật.  

sai số RMS: hợp nhất 0.17 m so với tốt nhất đơn lẻ  
0.21 m  
diện tích elip 95%: 0.27 m²  

Elip: vùng chứa vị trí vật với xác suất 95%. Camera: hướng chắc, khoảng  
cách kém nên elip dài theo hướng nhìn. LiDAR: gần tròn. Radar: khoảng  
cách tốt, góc thô. Mưa làm LiDAR nhiễu hơn (radar hơi nhiễu hơn); đêm làm  
camera nhiễu hơn.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 33 / 87  

## Slide 34

So sánh 1 · Mức trộn Cùng tiêu chí cho cả ba kiểu. Quy tắc thực tiễn, không phải luật  

Tiêu chí Early Mid (đặc trưng) Late (hộp / track)  

Chi phí tính Cao Cao Thấp, mỗi sensor tính riêng  

Cần dữ liệu huấn luyện Có, nhiều Có Mỗi detector có; phần trộn thì  
không  

Mất một cảm biến Dễ hỏng toàn bộ Suy giảm, cần thiết kế Vẫn chạy, giảm chất lượng  
riêng  

Phụ thuộc đồng bộ, calib Rất cao Cao Vừa  

Giải thích, kiểm chứng Khó Khó Dễ: xem hộp từng bên  

Độ trễ Phụ thuộc mạng lớn Phụ thuộc mạng lớn Thấp, nhưng cộng độ trễ detector  

Hay gặp ở đâu trong ngăn xếp Nghiên cứu, một số hệ Perception hiện đại (BEV) Lớp dự phòng, radar, tracking  
AV camera+LiDAR  

Nhận định tổng hợp để so sánh tương đối, không gán cho hãng cụ thể; kiểm lại khi áp dụng vào hệ của bạn.  

Track-then-fuse hay fuse-then-track?  
Fuse-then-track: trộn các hộp thành một danh sách rồi theo dõi một lần (gọn). Track-then-fuse: mỗi cảm biến có  
track riêng rồi trộn track (chịu lỗi tốt hơn, nhưng ID có thể xung đột). Radar thường đi đường thứ hai vì nó đã có bộ lọc  
riêng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 34 / 87  

## Slide 35

Chọn cho xe tự lái · Fusion CHỌN  

Tình huống Vấn đề chính Nên nghiêng về  

Mưa đêm Camera tối, LiDAR nhiễu mưa  

Camera hỏng Mất một nguồn đột ngột  

Độ trễ cao Dữ liệu cũ, vật đã đi  

Ngày nắng, cần chính xác tối đa Muốn dùng hết thông tin  

Cách đọc  
Đây là quy tắc chung trong thực tiễn, không phải luật. Hệ thật thường dùng nhiều tầng cùng lúc.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 35 / 87  

## Slide 36

Quiz 3 · Chọn kiểu fusion DỰ ĐOÁN TRƯỚC  

Xe giao hàng tốc độ thấp, chỉ có camera và radar giá rẻ. Radar thỉnh thoảng  
mất kết nối vài giây. Chọn kiểu fusion nào?  
A · Early fusion: trộn dữ liệu thô cho giàu thông tin  

B · Late fusion có Kalman: mỗi nguồn ra track riêng, trộn theo độ tin  

C · Chỉ dùng camera cho đơn giản  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 36 / 87  

## Slide 37

Bốn bộ lọc: cùng mục tiêu, khác cách xử lý phi tuyến Cùng việc ước lượng, khác ở cách xử lý đườn…  

Kalman Filter (KF) Extended Kalman Unscented Kalman Particle Filter (PF)  
Filter (EKF) Filter (UKF)  

Cách hình dung: đi theo Cách hình dung: nhiều  
đường thẳng. Mô hình Cách hình dung: coi Cách hình dung: chọn giả thuyết vị trí cùng tồn  
tuyến tính, nhiễu Gauss. đường cong là các đoạn vài điểm đại diện rồi cho tại; giả thuyết khớp với  
Nhanh nhất, kiểm chứng thẳng nhỏ. Dùng từng điểm đi qua đường mốc thì được giữ, giả  
được. Jacobian (độ dốc cục cong thật. Không cần thuyết sai bị loại.  
dùng: vận tốc không đổi bộ). Jacobian. dùng: định vị toàn cục, nhiều  
đỉnh  
dùng: radar (r, góc), CTRV dùng: phi tuyến mạnh  

Nhắc lại  
Hôm nay ta cho bốn bộ lọc chạy cạnh nhau trên cùng một bài toán. Phi tuyến: quan hệ không phải đường thẳng (giải  
thích ở slide sau).  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 37 / 87  

## Slide 38

Đường cong làm Gauss méo Đo (khoảng cách, góc) đổi sang (x, y): không còn là elip  

Khoảng cách r (m) 20  
Nhiễu góc σθ (độ) 14  
Nhiễu r (m) 0.5  
1500 mẫu thật EKF elip UKF elip  

lệch tâm: EKF 0.62 m · UKF 0.08 m  
diện tích 1σ / mẫu thật: EKF 0.54 · UKF 1.02  

Đọc hình  
σθ  
Góc ít nhiễu thì cả hai khớp. Tăng , đặt r xa:  
đám mây thành hình cong (hình lưỡi liềm). EKF  
lệch tâm; UKF ước lượng đúng cả tâm lẫn độ  
cong.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 38 / 87  

## Slide 39

Particle Filter: định vị khi chưa biết vị trí Hàng trăm giả thuyết vị trí (hạt); giả thuyết nào khớp với mốc thì đ…  

Bước tiếp Tự chạy Dịch chuyển robot đột ngột Rải lại  

Số mốc nhìn thấy 2  

sai số ước lượng: 13.6 m (vòng xanh lá = ước lượng)  
400 hạt, nhiễu đo σ = 2 m  

Bước 1 · Đi tiếp: robot và mọi hạt cùng nhích;  
vài hạt được rải lại ngẫu nhiên để phòng trường  
hợp robot bị dịch chuyển đột ngột (kidnapped  
robot).  

Một mốc: người ở trên một vòng tròn (nhiều đỉnh). Hai mốc: hai chỗ. Ba mốc:  
một chỗ. Một bộ Gauss như KF không biểu diễn nổi “hai chỗ”.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 39 / 87  

## Slide 40

So sánh 2 · Bốn bộ lọc Quy tắc thực tiễn, đối chiếu với widget slide sau  

Extended Kalman Filter Unscented Kalman  
Tiêu chí Kalman Filter (KF) Particle Filter (PF)  
(EKF) Filter (UKF)  

Chi phí tính Rất thấp Thấp ≈  
Trung bình ( 2n+1 lần) Cao (hàng trăm hạt)  

Cần dữ liệu huấn luyện Không Không Không Không  

Phi tuyến Không Nhẹ đến vừa Vừa đến mạnh Mọi mức  

Nhiều đỉnh (đa giả Không Không Không Có  
thuyết)  

Kiểm chứng, giải thích Rất tốt (kiểm được bằng NIS, Tốt Tốt Khó hơn, phụ thuộc  
(an toàn) NEES, xem Phần 4) ngẫu nhiên  

Độ trễ Thấp nhất Thấp Thấp đến vừa Cao, thay đổi theo số  
hạt  

Dùng ở đâu trong Theo dõi vật vận tốc không đổi Radar, CTRV, theo dõi xe Phi tuyến mạnh, ngại Định vị toàn cục, khôi  
ngăn xếp AV (phổ biến nhất) Jacobian phục khi lạc  

Nhận định tổng hợp để so sánh, không gán cho hãng cụ thể. Thời gian chạy đo thật ở slide kế tiếp. NIS: Normalized Innovation Squared (bình phương đổi mới chuẩn hoá); NEES: Normalized Estimation Error  
Squared (bình phương sai số ước lượng chuẩn hoá); cả hai được giải thích ở Phần 4.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 40 / 87  

## Slide 41

Chạy cạnh nhau, cùng một kịch bản Mục tiêu chạy ngang gần radar. Cùng seed, 12 lần chạy  

Nhiễu góc σθ (độ) 8  
Nhiễu r (m) 0.5  

KF 1.14 m  
EKF 1.08 m  
UKF 1.08 m  
Particle 1.17 m  

thời gian / lần chạy: KF 0.48 ms · EKF 0.42 ms · UKF  
0.41 ms · PF 9.42 ms  
đường xám đứt = quỹ đạo thật; một lần chạy được vẽ  

KF ở đây nhận tọa độ đã đổi sang (x, y), với nhiễu được quy đổi một lần. Thời  
gian là đo thật trên trình duyệt này, chỉ so tương đối.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 41 / 87  

## Slide 42

Tuyến tính và phi tuyến Phân bố Gauss đi qua hàm thẳng thì vẫn là Gauss; đi qua hàm cong thì bị méo  

Độ cong của hàm 0.6  
đầu ra thật (nhiều mẫu) EKF: Gauss từ tiếp tuyến  

trung bình thật 0.84 · EKF (f(μ)) 0.57 · lệch 0.27  
độ lệch chuẩn thật 1.32 · theo EKF 1.27  
đầu ra bị méo: lệch về một phía, không còn đối xứng  

Ví dụ từ radar  
θ  
Radar đo khoảng cách r và góc . Đổi sang vị trí  
θ θ  
(x, y) = (r·cos , r·sin ) là phép phi tuyến, vì cos  
θ θ  
và sin là đường cong theo . θ  
Jacobian = độ dốc cục bộ  
Là độ dốc của hàm tại điểm trung bình (ma trận  
các đạo hàm riêng khi có nhiều biến). EKF thay  
đường cong bằng tiếp tuyến tại đó (đường tím):  
đúng khi hàm gần thẳng, sai khi hàm cong  
mạnh.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 42 / 87  

## Slide 43

UKF và sigma points Thay vì tính đạo hàm, cho vài điểm đại diện đi qua hàm thật  

Độ cong của hàm 0.8  
đầu ra thật EKF UKF (sigma points)  

Bước 1 · Chọn 2n+1 điểm  
n là số chiều của trạng thái. Lấy điểm giữa là  
μ  
trung bình , và hai điểm mỗi chiều cách một μ  
√ κσκ  
đoạn cỡ (n+ )· ( : tham số chỉnh độ rộng). Ở  
hình, n = 1 nên có 3 điểm; với trạng thái [x, y, vx,  
vy], n = 4 nên có 9 điểm.  

Bước 2 · Cho từng điểm qua hàm thật  
Không cần tuyến tính hoá, không cần Jacobian.  

Bước 3 · Tính lại trung bình và phương sai  
Lấy trung bình có trọng số của các điểm đầu ra  
μ σ  
để được và ² mới.  

trung bình: thật 0.95 · EKF 0.59 · UKF 0.95  
độ lệch chuẩn: thật 1.45 · EKF 1.36 · UKF 1.45  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 43 / 87  

## Slide 44

Chọn cho xe tự lái · Bộ lọc Sơ đồ chọn: “nếu… thì dùng…”, kèm ví dụ cụ thể cho từng nhánh  

Mô hình + phép đo có tuyến tính không?  

tuyến tính phi tuyến  

KF Nhiều đỉnh, hoặc cần định vị toàn cục?  
Kalman Filter  
vận tốc không đổi, đo trực tiếp (x, y)  
Ví dụ: theo dõi một xe chạy đều có không  
trên đường thẳng  

Particle Filter (PF) Đạo hàm dễ tính, nhẹ?  
hàng trăm hạt, mỗi hạt một giả thuyết  
Quy tắc chung trong thực tiễn, chấp nhận tốn CPU  
không phải luật. Hệ thật hay Ví dụ: định vị xe trong hầm mất GPS, có không  
bản đồ có nhiều đoạn giống nhau  
dùng KF, EKF cho theo dõi,  
Particle Filter cho định vị.  
EKF UKF  
Extended Kalman Filter Unscented Kalman Filter  
radar, CTRV: phổ biến nhất phi tuyến mạnh  
Ví dụ: radar đo (r, góc), Ví dụ: xe vào cua gấp,  
xe chạy theo cung tròn tốc độ xoay thay đổi nhiều  

Thuật ngữ  
Tuyến tính: đầu ra thay đổi theo đầu vào như một đường thẳng. Phi tuyến: quan hệ cong (ví dụ đổi (r, góc) sang (x,  
y)). Nhiều đỉnh: vật có thể ở một trong vài chỗ khác nhau, nên phân bố vị trí có nhiều “đỉnh”. CTRV (Constant Turn Rate  
and Velocity): mô hình vận tốc và tốc độ xoay không đổi.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 44 / 87  

## Slide 45

Quiz 4 · Chọn bộ lọc DỰ ĐOÁN TRƯỚC  

Xe vừa mất GPS trong hầm, bản đồ có nhiều đoạn giống nhau. Chọn bộ lọc  
nào để biết xe đang ở đâu?  
A · Kalman Filter (KF): nhanh, đơn giản  

B · Extended Kalman Filter (EKF): phổ biến nhất ở radar  

C · Particle Filter (PF): nhiều giả thuyết cùng tồn tại, đo thêm mốc thì dần loại bớt  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 45 / 87  

## Slide 46

Tóm tắt phần 2 bằng một hình Từ một con số K đến cả pipeline  

Cùng một thế giới Cùng một danh sách vật Chọn công cụ  
Calib: 1° ở 50 m là 0,87 m. Gating + Hungarian ghép phép đo Late dễ kiểm chứng, mid giàu tin.  
Thời gian: 100 ms ở 50 km/h là 1,4 với track. KF, EKF cho theo dõi; UKF khi  
m. Kalman trộn theo độ tin. cong mạnh; PF khi nhiều đỉnh.  
Chuyển động xe ta: trừ trước khi Track ngắn ở 1 Hz là bình thường.  
theo dõi.  

Sang phần 3  
Ta đã biết vật đang ở đâu và đang chạy thế nào. Câu hỏi tiếp: 3 giây nữa nó ở đâu?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 46 / 87  

## Slide 47

AVSim · Hai cảm biến nhiễu, một ước lượng Mô phỏng trực tiếp, có thể tua  

Xem gì  
Điểm cam là phép đo nhiễu. Đường xanh lá  
là ước lượng hợp nhất. Xe thật chạy bên  
dưới.  

Thử  
Tua chậm quanh lúc một cảm biến nhiễu  
mạnh: nhãn "Trust A/B" cho biết ước lượng  
đang tin cảm biến nào.  

55 km/h  
Steering 0.0°  
50 ms  
Latency  
Trust A 93% vs B 7% (position gain)  

0.7 / 20.0 s 1x  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 47 / 87  

## Slide 48

NGHỈ 5 PHÚT  

05:00  
Bắt đầu Đặt lại  

Câu hỏi để mang theo khi nghỉ  
1. Hộp LiDAR trượt khỏi xe ở 50 m: lỗi do calib hay do bộ phát hiện (detector), và phép thử đầu tiên là  
gì?  
2. Vì sao “trung bình các kịch bản” là câu trả lời tệ cho một cú cắt làn?  
3. Xe mất GPS trong hầm: bạn chọn bộ lọc nào, và vì sao không phải KF?  

## Slide 49

03  
PHẦN 3  

Dự đoán chuyển động  
46 phút · phần mới: vật này 3 giây nữa ở đâu? Từ mô hình vận tốc không đổi  
tới mô hình học, và cách chấm điểm  

## Slide 50

Phần 3 trong một dòng Nhìn về tương lai, không chỉ ước lượng hiện tại  

Vấn đề Cách giải Thước đo  

Xe phải lập kế hoạch cho tương Đoán nhiều quỹ đạo có thể, Average Displacement Error (ADE, sai số vị trí trung bình), Final  
lai, mà ta chỉ đo được hiện tại kèm xác suất và độ bất định Displacement Error (FDE, sai số điểm cuối), Miss Rate (MR, tỉ lệ trượt)  

Mô hình vật lý Mô hình có ý định Mô hình học  
Constant Velocity (CV, vận tốc Làn đường, đèn, xe xung quanh: Học từ hàng triệu cảnh:  
không đổi), Constant nhiều kịch bản cùng khả dĩ. Transformer, khuếch tán, end-to-  
Acceleration (CA, gia tốc không end.  
đổi), Constant Turn Rate and  
Velocity (CTRV, vận tốc và tốc độ  
xoay không đổi): giả định vật tiếp  
tục chuyển động theo một quy luật  
đơn giản. Rẻ, giải thích được.  

Cách hình dung Dự đoán là hình nón khả năng: càng xa càng rộng. Việc của ta là vẽ nón đúng cỡ, không quá hẹp (nguy hiểm), không quá  

rộng (xe không thể di chuyển).  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 50 / 87  

## Slide 51

Hình nón khả năng Xe thật trong dữ liệu W6: nón nở ra theo thời gian DỰ ĐOÁN TRƯỚC  

Xe A Xe B Xe C Xe D  

Thời điểm 3  
Bất định gia tốc a σ 1  
dự đoán + nón ◆ thực tế (hé lộ)  

bán kính nón (2σ): 2.5 / 5.8 / 10.9 m ở 1, 2, 3 s  
bấm → để hé lộ tương lai thật  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 51 / 87  

## Slide 52

Mô tả chuyển động bằng bốn đại lượng Trạng thái xe gồm bốn đại lượng; kéo ω để xem cung tròn  

Đại Đơn  
Ý nghĩa  
lượng vị  

(x, y) vị trí của xe trên mặt đường m  

v tốc độ: mỗi giây xe đi được bao nhiêu mét m/s  

θ hướng: góc giữa thân xe và trục x rad,  
độ  

ω ω  
tốc độ xoay: mỗi giây xe quay bao nhiêu radian. Ví dụ = rad/s  
≈ ω ω ω  
0,2 rad/s 11,5°/s. > 0: rẽ trái; < 0: rẽ phải; = 0: đi  
thẳng (Constant Velocity, CV)  

x′ = x + (v/ω)·[sin(θ + ω·Δt) − sin θ]  
y′ = y + (v/ω)·[cos θ − cos(θ + ω·Δt)]  
θ′ = θ + ω·Δt  

x′, y′, θ′ v/ω θ + ω·Δt  
giá trị sau khoảng thời bán kính cung tròn R hướng mới: hướng cũ  
Tốc độ xoay ω (rad/s) 0,20 rad/s = 11,5°/s Δ  
gian t (s) (m) cộng phần xe đã quay  
thêm  
Tốc độ v (m/s) 10 m/s  
ω → 0  
xe rẽ trái, bán kính cung R = v/|ω| = 50 m ′ Δ θ ′ Δ θ  
công thức thu về x = x + v· t·cos , y = y + v· t·sin : đi thẳng, tức là CV  
sau 4 s hướng đổi ω·t = 0,80 rad ≈ 46°; so với CV, vị trí lệch  
15,7 m  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 52 / 87  

## Slide 53

Ba mô hình chuyển động vật lý Kéo tốc độ xoay thật ω, quan sát mô hình nào bám được đường cong  

Tốc độ xoay thật  
ω(rad/s)  
0,20 rad/s = 11,5°/s  
Nhiễu của phép đo  
0,00 m  
vị trí (m)  
ω > 0: xe rẽ trái; ω < 0: xe rẽ phải; ω = 0: xe đi thẳng. Tốc độ v = 10 m/s, nhìn  
trước 3 s.  
- - - quỹ đạo thật ━ CV ┅ CA ━ CTRV ● phép đo vị trí  
bán kính cung thật R = v/|ω| = 50 m  
sai lệch ở 3 s: CV 10.4 m · CA 2.9 m · CTRV 1.5 m  
ω ước lượng từ phép đo = 0.20 rad/s (thật 0.20)  

Ba mô hình  
Constant Velocity (CV): giữ nguyên vận tốc hiện tại, đi thẳng  
ω  
(tương ứng = 0).  
Constant Acceleration (CA): đi thẳng, nhưng tốc độ tăng hoặc  
giảm đều với gia tốc a (m/s²).  
Constant Turn Rate and Velocity (CTRV): giữ nguyên tốc độ v và  
ω ω  
tốc độ xoay , nên đi theo cung tròn bán kính v/ (công thức ở  
slide trước).  

Vì sao CV lệch khỏi đường cong  
CV luôn đi thẳng theo hướng hiện tại, trong khi xe thật đi theo  
ω  
cung có bán kính R = v/| |. Sau thời gian t, với s = v·t là quãng  
đường đã đi, độ lệch ngang xấp xỉ s²/(2R): tăng theo bình phương  
thời gian.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 53 / 87  

## Slide 54

Bất định nở theo thời gian Mỗi bước dự đoán cộng một lớp nhiễu Q  

Gia tốc bất ngờ a σ 1  
(m/s²)  
Tốc độ (m/s) 12  

sau σ dọc σ ngang  
1s 0.77 m 0.61 m  
2s 1.89 m 1.17 m  
3s 3.33 m 1.82 m  
4s 5.01 m 2.53 m  
5s 6.90 m 3.31 m  

σ dọc tăng 9.0× từ 1 s tới 5 s  
elip vẽ ở 2σ  

Ngang bất định ít hơn dọc vì xe ít đổi hướng đột ngột bằng đổi tốc độ (giả  
σ σ  
định ngang = a/3). Số tính bằng nhân ma trận F, Q của Kalman.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 54 / 87  

## Slide 55

Làn đường là gợi ý Cùng một xe trên đường cong: vật lý thuần so với biết bản đồ  

Độ cong đường (1/bán R = 71  
kính) m  
ω  
CV thẳng CTRV (biết ) theo làn (biết bản đồ)  

lệch khỏi làn ở 3 s: CV 9.0 m · CTRV 0.0 m · theo làn  
0 m  
(làn rộng ~3,5 m: lệch > 1,7 m là đã sang làn khác)  

Ý chính  
Bản đồ cung cấp sẵn thông tin về nơi xe có thể  
đi, không cần suy ra từ chuyển động. Mô hình  
học cũng tận dụng điều này: đưa làn vào đầu  
vào.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 55 / 87  

## Slide 56

Một cú cắt làn, nhiều tương lai Quỹ đạo trung bình có an toàn? DỰ ĐOÁN TRƯỚC  

P(giữ làn) 0.55  
P(cắt vào làn ta) 0.35  

Chỉ một: trung bình Chỉ một: khả dĩ nhất Đa kịch bản  

xác suất tương lai thật nằm xa quỹ đạo ta đưa > 1,5 m:  
45%  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 56 / 87  

## Slide 57

Mô hình học: dòng thời gian Chỉ nêu nhóm và năm, không xếp hạng “SOTA”  

2016 – 2020 2023 · Mô hình sinh 2025 · VLA  
LSTM MotionDiffuser ảnh + ngôn ngữ  
VectorNet (2020) (khuếch tán) → hành động lái  
thế hệ trước MotionLM (token) hướng đang phát triển  

2022 · Transformer 2023 – 2025 · Gộp  
Wayformer, MTR UniAD, VAD  
QCNet, QCNeXt DiffusionDrive (2025)  
truy vấn học được dự đoán + kế hoạch  

Mỗi bước giải một điểm yếu bước trước: bối cảnh, đa kịch bản, độ phong phú, rồi cả vòng lái.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 57 / 87  

## Slide 58

Mô hình dự đoán học như thế nào Đầu vào, đầu ra, và vòng huấn luyện có giám sát từ log lái xe  

Khi dùng  

Lịch sử 2 đến 3 s của mọi vật Số minh hoạ  
Đầu ra  
θ  
[N vật, 30 bước, 4 số: x, y, v, ] N = 8 vật, M = 64 đoạn làn  
Mạng học K quỹ đạo × T bước × (x, y)  
K = 6 quỹ đạo  
(ví dụ Transformer) [K, T, 2]  
T = 60 bước (6 s, 10 bước/s)  
Bản đồ làn đường hàng triệu tham số xác suất của mỗi quỹ đạo  
[M đoạn làn, 10 điểm, 2 số: x, y] Chỉ là ví dụ minh hoạ.  
[K], tổng bằng 1  

Khi huấn luyện: học có giám sát từ log lái xe  

Log lái xe Cắt tại thời điểm t Mạng dự đoán So với quỹ đạo thật Lan truyền ngược  
hàng triệu cảnh đã ghi →  
quá khứ đầu vào tính loss (sai số) chỉnh các tham số  
(biết cả điều đã xảy ra) →  
tương lai thật đáp án  
K quỹ đạo + xác suất  
của dự đoán để loss giảm  

lặp lại trên hàng triệu cảnh  

loss = sai số vị trí của quỹ đạo gần thật nhất + λ · cross-entropy của xác suất  
‖ ‖ λ  
= mink ŷk − y + · ( −log pk* )  
λ  
ŷk: quỹ đạo dự đoán thứ k · y: quỹ đạo thật · pk: xác suất mô hình gán cho quỹ đạo k · k*: quỹ đạo gần y nhất · : hệ số cân bằng hai thành phần  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 58 / 87  

## Slide 59

Thế hệ trước: LSTM và VectorNet 2016 đến 2020. Còn gặp trong tài liệu, ít là hệ mới nhất hiện nay  

Long Short-Term Memory (LSTM), 2016 trở đi VectorNet (2020)  

t-2 t-1 t quỹ đạo  
tương lai  

làn đường = chuỗi vector  
vật = chuỗi vector  

Mạng nhớ chuỗi: đọc chuỗi vị trí quá khứ của từng vật, lần lượt. Biểu diễn làn và vật bằng cùng một kiểu “chuỗi vector”, rồi gộp lại  
Không thấy làn đường, ít thấy vật khác. bằng mạng đồ thị.  
Đầu vào: chuỗi vị trí quá khứ (x, y) của một vật, ví dụ 30 bước × Đầu vào: tập vector mô tả làn và vật (mỗi vector có điểm đầu,  
2 số. điểm cuối, loại), ví dụ vài trăm vector.  
Đầu ra: quỹ đạo tương lai của chính vật đó, ví dụ T bước × (x, y). Đầu ra: quỹ đạo tương lai của vật mục tiêu.  
Học bằng: học có giám sát trên log lái xe; loss là sai số vị trí so Học bằng: học có giám sát; loss là sai số vị trí so với quỹ đạo  
với quỹ đạo thật; lan truyền ngược qua các bước thời gian. thật, kèm một nhiệm vụ phụ: khôi phục một vector bị che.  

Vì sao nhắc  
Hai ý này được kế thừa trong mô hình mới: nhìn toàn cảnh (làn + vật) thay vì chỉ lịch sử một vật. Đây là thế hệ trước  
của các mô hình mới, không phải hệ mạnh nhất hiện nay.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 59 / 87  

## Slide 60

Vì sao cần nhiều quỹ đạo Tương lai không duy nhất: từ cùng một lịch sử, xe có thể đi thẳng hoặc rẽ trái  

1. Hai tương lai 2. Chỉ giữ trung 3. Nhiều quỹ đạo kèm xác  
khả dĩ bình suất  

P(rẽ trái) 0,40  

Cùng một lịch sử, có hai tương lai đều hợp lý.  

Tình huống  
Xe phía trước đang đến chỗ đường tách nhánh. Lịch sử chuyển  
động chưa cho biết xe sẽ đi thẳng hay rẽ trái: cả hai đều hợp  
lý.  

Nếu chỉ giữ một quỹ đạo trung bình  
Trung bình của hai nhánh nằm giữa hai nhánh, tức là đi xuyên  
qua dải phân cách. Đó không phải tương lai nào có thể xảy ra,  
nên planner có thể phản ứng sai.  

Cách giải  
Giữ nhiều quỹ đạo, mỗi quỹ đạo kèm một xác suất. Planner  
tránh mọi quỹ đạo đủ khả dĩ, và ưu tiên theo xác suất.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 60 / 87  

## Slide 61

Ý tưởng chung: K quỹ đạo kèm xác suất K lớn bao được nhiều tương lai hơn, nhưng planner phải xử lý nhiều hơn  

K (số quỹ đạo) 3  
Xác suất của từng quỹ đạo (tổng bằng 100%)  

1: 70% 2: 21% 3: 9%  

Sai số minFDE theo K (m): càng ngắn càng tốt  
K=1 5.7 m  
K=2 3.0 m  
K=3 1.9 m  
K=4 1.4 m  
K=6 1.3 m  
K=8 1.0 m  

K = 3: minFDE 1.94 m · Miss Rate (MR, FDE > 2 m) 44%  

Cách đọc hình  
Chấm xám: 600 tương lai có thể xảy ra (mô phỏng), vị trí sau 3 s.  
Đường màu: một trong K quỹ đạo của mô hình, chấm lớn là điểm cuối;  
đường càng dày thì xác suất càng cao.  
Thanh ngang: minFDE, khoảng cách trung bình từ tương lai thật tới điểm  
cuối gần nhất trong K quỹ đạo; thanh đỏ là K đang chọn.  
Chọn K: K lớn thì Miss Rate (MR, tỉ lệ trượt) giảm, nhưng planner phải tránh  
nhiều tương lai hơn, tốn tính toán và dễ phanh thừa.  

Minh hoạ: các tương lai sinh bằng mô phỏng có seed (bốn kiểu hành vi), không phải dữ liệu  
thật. K quỹ đạo chọn bằng k-means; xác suất ở đây là tỉ lệ tương lai gần quỹ đạo đó nhất.  
Mô hình học thật tự dự đoán xác suất.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 61 / 87  

## Slide 62

Transformer với truy vấn học được Wayformer, MTR (2022), QCNet: mỗi truy vấn là một câu hỏi  

lịch sử các xe  
K quỹ đạo  
Lập kế hoạch (Ngày 10)  
làn đường, đèn Bộ mã hoá cảnh quỹ đạo 1 p = 0,52  
tránh mọi quỹ đạo đủ khả dĩ  
attention giữa mọi token quỹ đạo 2 p = 0,31  
không chỉ quỹ đạo số 1  
quỹ đạo 3 p = 0,09 …  
người đi bộ  

biến thành các “token”  
hỏi  

K truy vấn học được  

như K “ý định mẫu” cố định  

Điểm mới so với LSTM/VectorNet: attention nhìn toàn cảnh,  
và truy vấn tách sẵn các “kiểu đi” khác nhau.  
Sơ đồ khái niệm chung của nhóm phương pháp, không phải kiến trúc của một mô hình cụ thể.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 62 / 87  

## Slide 63

Mô hình sinh: khử nhiễu ra tương lai MotionDiffuser (2023), khuếch tán. Bắt đầu từ nhiễu, tinh chỉnh dần thành q…  

Số bước khử nhiễu 0  

Chạy từ nhiễu Lấy mẫu mới  

Ý chính  
Mỗi mẫu là một tương lai khả dĩ. Lấy nhiều mẫu  
cho ra đám đa kịch bản; mô hình không cần liệt  
kê K đáp án cố định.  

MotionLM (2023)  
Cách khác: chia chuyển động thành token như  
từ trong câu, rồi sinh từng token một, giống mô  
hình ngôn ngữ.  

Minh hoạ khái niệm: nội suy giữa nhiễu và quỹ đạo đích, không phải một mô hình  
khuếch tán đã huấn luyện.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 63 / 87  

## Slide 64

Chuyển động như một câu văn MotionLM (2023): mỗi bước là một token, sinh lần lượt như mô hình ngôn ngữ  

Chia chuyển động thành một bộ “từ vựng” hành động rời rạc, ví dụ: tăng tốc, giữ,  
Điểm hay  
phanh; trái nhẹ, thẳng, phải nhẹ.  
Sinh nhiều xe cùng lúc, từng bước, nên các xe  
giữ + thẳng giữ + thẳng giữ + trái nhẹ giảm tốc + trái nhẹ giữ + thẳng …  
phản ứng với nhau (xe này nhường thì xe kia đi).  
Mỗi lần lấy mẫu cho một tương lai khác.  
bước 1 2 3 4 5  

Hạn chế  
Mỗi lần chạy sinh một kịch bản: cần nhiều mẫu  
để ước lượng xác suất; chậm hơn mô hình ra  
thẳng K quỹ đạo.  
mỗi token quyết định bước kế tiếp, dựa trên các token đã sinh  
Minh hoạ khái niệm, không phải đầu ra của một mô hình đã huấn luyện. Chỉ nêu nhóm  
phương pháp và năm.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 64 / 87  

## Slide 65

Từ ba khối rời đến một khối End-to-end (UniAD, VAD 2023; DiffusionDrive 2025) và VLA (2025)  

Tách rời nhận thức dự đoán lập kế hoạch dễ kiểm chứng từng khối, nhưng lỗi nối tiếp nhau  

Gộp một mạng: nhận thức + dự đoán + kế hoạch, huấn luyện chung  
UniAD, VAD (2023), DiffusionDrive (2025)  
lỗi được sửa chung, nhưng khó mở hộp  

VLA VLA (Vision-Language-Action): ảnh + lời → hành động lái xu hướng 2025, còn sớm để kết luận  
kiểm chứng an toàn là thách thức lớn  

Lưu ý nguồn  
Xếp hạng trên Waymo Open Motion và Argoverse 2 thay đổi liên tục. Slide này chỉ nêu nhóm phương pháp; trước khi  
giảng hãy xem lại bảng xếp hạng chính thức.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 65 / 87  

## Slide 66

Chấm điểm dự đoán Average Displacement Error (ADE), Final Displacement Error (FDE), Miss Rate (MR). Một ví dụ có số  

K=1 K=3  

ADE (quỹ đạo 1) = 2.80 m · FDE = 6.20 m  
miss (FDE > 2 m): trượt  

ADE = trung bình sai lệch mọi bước  
FDE = sai lệch ở bước cuối  
minADE, minFDE: ADE và FDE của quỹ đạo tốt nhất trong  
K quỹ đạo. Miss Rate (MR, tỉ lệ trượt): tỉ lệ ca có FDE > 2 m.  

Cảnh báo  
minADEK chỉ cần một quỹ đạo trúng: K lớn thì  
điểm tốt dù 5 quỹ đạo còn lại không có giá trị.  
Luôn xem kèm xác suất và Miss Rate (MR).  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 66 / 87  

## Slide 67

Đo trên dữ liệu thật 72 cửa sổ, 17 xe đang chạy: 3 điểm quá khứ, dự đoán 3 s  

ADE FDE Miss Rate (FDE > Nhận xét về kết quả  
Phương pháp  
(m) (m) 3 m)  
Frame cách nhau 1 giây, vị trí do ta dựng track và  
CV 2.50 4.30 67% ước lượng chuyển động xe ta, nên sai số lớn. CTRV  
CA 2.26 4.00 54% không thắng CV ở đây: tốc độ xoay đo từ hai  
CTRV 2.58 4.47 69% điểm cách 1 giây quá nhiễu. Mẫu nhỏ, chỉ để học  
cách đo.  
Đa kịch bản (CV + hai hướng 2.42 4.15 65%  
cua, K = 3)  
Bài học  
CV 4.30 m Mô hình phức tạp hơn không tự động tốt hơn. Phải  
CA 4.00 m đo trên cùng dữ liệu, cùng thước.  
CTRV 4.47 m  
MULTI 4.15 m Nguồn: dữ liệu lab W6 (sequence 01), giấy phép chưa xác nhận. Số được tính lại bằng JS  
trên track nhúng và đã khớp numpy.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 67 / 87  

## Slide 68

So sánh 3 · Họ mô hình dự đoán Cùng tiêu chí. Quy tắc thực tiễn, không phải luật  

CV / CA CTRV  
Bicycle + bản Sinh (khuếch tán, End-to-end /  
Tiêu chí (Constant Velocity / Constant (Constant Turn Rate and Transformer  
đồ token) VLA  
Acceleration) Velocity)  

Cần dữ liệu huấn Không Không Không Rất nhiều Rất nhiều Cực nhiều  
luyện  

Đa kịch bản Không Không Thủ công Có (K truy Có (lấy mẫu) Có  
theo làn vấn)  

Chi phí / độ trễ Rất thấp Rất thấp Thấp Vừa đến cao Cao (nhiều bước) Cao  

Giải thích, kiểm Rất tốt Tốt Tốt Khó Khó Rất khó  
chứng  

Rủi ro khi lệch Thấp, nhưng sai ở khúc cua Thấp Vừa (bản đồ Cao Cao Cao  
phân phối sai)  

Dùng ở đâu Dự phòng, vật không rõ Xe, đoạn ngắn Đường có làn Dự đoán Nghiên cứu, mô Hướng tương  
trong AV rõ chính phỏng lai  

Nhận định tổng hợp, không gán cho hãng cụ thể. Giá trị thực phụ thuộc dữ liệu và triển khai; số trên slide tiếp theo “đo trên widget này”. Tên đầy đủ: CV, Constant Velocity; CA, Constant Acceleration; CTRV,  
Constant Turn Rate and Velocity.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 68 / 87  

## Slide 69

Chạy cạnh nhau: cua và cắt làn 300 lần thử có seed, xếp hạng theo ADE, FDE, MR  

Khúc cua Cắt làn Đường thẳng  

Phương pháp ADE FDE Miss  
CV 6.10 12.77 100%  
CTRV 1.75 3.43 66%  
Đa kịch bản (K = 3) 1.72 3.39 66%  
Trung bình K = 3 4.43 9.13 100%  

xếp hạng theo FDE: Đa kịch bản < CTRV < CV  

Miss Rate (MR): tỉ lệ FDE > 2 m ở 3 giây. “Đa kịch bản” lấy kịch bản tốt nhất  
(minFDE, K = 3). Mô phỏng tự viết, ghi chú ở dưới hình.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 69 / 87  

## Slide 70

Chọn cho xe tự lái · Dự đoán CHỌN  

Tình huống Điều quan trọng Nên nghiêng về  

Vật lạ, vừa xuất hiện, chưa rõ loại Phản ứng nhanh, an toàn  

Xe bên cạnh ở nút giao có nhiều hướng rẽ Đa kịch bản  

Khúc cua cao tốc, đường rõ làn Chính xác ngắn hạn, rẻ  

Cảnh lạ, khác dữ liệu huấn luyện Không bị bất ngờ  

Cách đọc  
Đây là quy tắc chung, không phải luật. Hệ thật hay chồng hai lớp: học để giàu thông tin, vật lý để làm lưới an toàn.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 70 / 87  

## Slide 71

Quiz 5 · Trung bình không phải đáp án DỰ ĐOÁN TRƯỚC  

Mô hình A cho một quỹ đạo trung bình, ADE rất thấp trên bảng điểm. Mô hình  
B cho 3 quỹ đạo có xác suất, ADE cao hơn một chút. Chọn cái nào lái xe?  
A · Mô hình A: ADE thấp hơn là tốt hơn  

B · Mô hình B: biết các khả năng và xác suất để lập kế hoạch an toàn  

C · Hai cái như nhau vì ADE sai khác ít  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 71 / 87  

## Slide 72

Quiz 6 · Vì sao CV sai ở khúc cua? DỰ ĐOÁN TRƯỚC  

Xe đi 12 m/s qua khúc cua bán kính 70 m. CV đoán 3 giây. Ước chừng CV lệch  
ngang bao nhiêu so với làn?  
A · khoảng 0,5 m  

B · khoảng 9 m (chừng 2,5 làn xe)  

C · khoảng 90 m  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 72 / 87  

## Slide 73

Tóm tắt phần 3 bằng một hình Từ hình nón đến bảng điểm  

Vật lý Nhiều tương lai Mô hình học  
CV, CA, CTRV: rẻ, giải thích được. Đưa K quỹ đạo + xác suất. Transformer (2022), sinh (2023),  
≈  
Sai khi cong hoặc đổi ý: lệch s² / Trung bình các kịch bản là kết quả gộp / VLA (2025).  
2R. không dùng được. Đo bằng ADE, FDE, Miss Rate (MR).  

Sang phần 4  
Khi dự đoán hoặc bộ lọc sai, làm sao biết sai ở đâu? Phần cuối là chẩn đoán lỗi.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 73 / 87  

## Slide 74

AVSim · Xe cắt làn: đoán trước hay không? Tua cảnh, so hình nón của CV và CTRV  

Xem gì  
Hình nón xanh dương là dự đoán, nở ra theo  
thời gian. Hộp theo dõi bám xe bên cạnh.  

Lưu ý  
CTRV báo xe vào làn sớm hơn CV, nhưng sai  
số trung bình không chắc tốt hơn. Đo trước  
khi tin.  

72 km/h  
Steering 0.0°  
150 ms  
Latency  

0.6 / 12.0 s 1x  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 74 / 87  

## Slide 75

04  
PHẦN 4  

Chẩn đoán lỗi  
17 phút · bộ lọc có tự biết mình sai không? NIS (bình phương đổi mới chuẩn  
hoá), độ trễ, calib, và quay lại tình huống camera và LiDAR báo khác nhau  

## Slide 76

Phần 4 trong một dòng Triệu chứng, nguyên nhân có thể, phép thử đầu tiên  

Triệu chứng Nguyên nhân có thể Phép thử đầu tiên  

Ước lượng lúc nào cũng Độ trễ, dấu thời gian So dấu thời gian cảm biến với đồng hồ chung  
chậm hơn vật một nhịp  

Hộp trôi dần sang bên khi Calib lệch góc Chiếu LiDAR lên ảnh, nhìn vật xa  
vật ở xa  

Bộ lọc quá tự tin, ước lượng R hoặc Q đặt quá nhỏ, mô hình Normalized Innovation Squared (NIS, bình phương đổi mới chuẩn hoá) và  
dao động mạnh khi có phép sai Normalized Estimation Error Squared (NEES, bình phương sai số ước lượng  
đo mới chuẩn hoá), lấy trung bình  

Track đổi ID khi hai xe giao Gating, ghép sai Vẽ ma trận chi phí quanh frame đó  
nhau  

Dự đoán lệch vào phía trong Constant Velocity (CV, vận So CV với Constant Turn Rate and Velocity (CTRV) trên đoạn đó  
khúc cua tốc không đổi) dùng ở đoạn  
cong  

Nguyên tắc  
Cho bộ lọc tự chấm điểm bằng chính phần dư (innovation) của nó, trước khi xét các phần khác.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 76 / 87  

## Slide 77

NIS là gì Normalized Innovation Squared (NIS, bình phương đổi mới chuẩn hoá): bộ lọc tự chấm điểm bằng chính phép đo  

1 y = z − H·x⁻ Ví dụ số, một chiều (khoảng cách tới xe phía trước)  
Innovation (đổi mới): phép đo thực trừ phần bộ lọc dự đoán sẽ đo được. z: phép ⁻ ⁻  
x = 40,0 m · P = 1,0 m² · R = 1,0 m² · H = 1  
⁻  
đo nhận được (ví dụ khoảng cách radar báo). x : trạng thái bộ lọc dự đoán Phép đo z (m) 41,4  
trước khi nhận phép đo. H: phép biến trạng thái thành đại lượng cảm biến đo  
⁻  
được, nên H·x là giá trị bộ lọc kỳ vọng sẽ đo. y = 41,4 − 40,0 = 1,4 m  
S = 1,0 + 1,0 = 2,0 m²  
NIS = 1,4² / 2,0 = 0,98 (kỳ vọng 1; ngưỡng 95% cho  
2 S = H·P⁻·Hᵀ + R một bước: 3,84)  
⁻ ⁻  
Độ bất định mong đợi của y. P : độ bất định (phương sai) của dự đoán x . R: độ trong mức mong đợi  
nhiễu của phép đo. Hᵀ: ma trận chuyển vị của H. Hai nguồn bất định cộng lại: dự  
đoán chưa chắc, và phép đo có nhiễu.  
Cách đọc  
3 NIS = yᵀ·S⁻¹·y NIS cao liên tục: bộ lọc quá tự tin (Q hoặc R  
y lệch bao nhiêu so với mức mong đợi. Với phép đo một chiều, NIS = y²/S. yᵀ là đặt quá nhỏ, hoặc mô hình chuyển động sai).  
⁻  
y chuyển vị, S ¹ là nghịch đảo của S. NIS là một số không âm: lệch càng nhiều so  
NIS thấp liên tục: bộ lọc quá thận trọng (Q  
với mức S cho phép, NIS càng lớn.  
hoặc R đặt quá lớn). Q là độ nhiễu của mô hình  
χ² Bộ lọc nhất quán thì NIS ~ khi-bình-phương chuyển động.  
Bậc tự do = số chiều của z. Kỳ vọng của NIS = số chiều của z (z gồm x và y thì  
Normalized Estimation Error Squared (NEES, bình phương sai số ước lượng  
kỳ vọng bằng 2). Với trung bình 50 bước, dải 95% của NIS là 1,48 đến 2,59:  
chuẩn hoá) là phép đối chiếu tương tự, nhưng so ước lượng với trạng thái  
đúng như slide tiếp theo.  
thật; vì thế chỉ tính được trong mô phỏng, nơi ta biết vị trí thật.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 77 / 87  

## Slide 78

NIS theo thời gian Mỗi chấm là NIS của một bước KÉO VÀ CHẨN ĐOÁN  

R giả định / R thật ×1.00  
Q giả định / Q thật ×1.00  

Xe đi đều Xe rẽ bất ngờ ở bước 25  

● NIS của từng bước - - - kỳ vọng (= 2, số chiều của z)  
▮ dải 95% của trung bình 50 bước  

Q: độ nhiễu của mô hình chuyển động; R: độ nhiễu của phép đo (như ở Phần  
1). Tỉ số ×1,00 là đúng; lớn hơn 1 nghĩa là bộ lọc tin nhiễu lớn hơn thực tế. Bộ  
lọc nhất quán thì trung bình các chấm nằm trong dải 95%.  

NIS trung bình (50 bước cuối): 1.92 → nhất quán  
NEES trung bình: 3.92 → nhất quán  

Kết luận  
Bộ lọc nhất quán: R, Q hợp với thực tế. Nếu  
vẫn sai, lỗi nằm ngoài bộ lọc.  

⁻  
NIS = yᵀS ¹y, kỳ vọng 2 (z có 2 chiều). Normalized Estimation Error Squared  
(NEES) kỳ vọng 4 (4 biến trạng thái) và cần biết vị trí thật, nên chỉ dùng  
được trong mô phỏng. Dải 95% cho trung bình 50 bước: NIS 1,48 đến 2,59;  
NEES 3,25 đến 4,82.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 78 / 87  

## Slide 79

Chẩn đoán sáu tình huống Bấm từng tình huống để xem nguyên nhân CHẨN ĐOÁN  

Tình huống A Tình huống B Tình huống C  
Hộp LiDAR khớp xe ở 10 m, nhưng ở Xe đã phanh, nhưng ước lượng vẫn NIS trung bình = 9, gấp 4 lần kỳ  
60 m trượt hẳn sang làn bên cạnh. báo còn chạy thêm một giây. vọng. Phép đo vẫn sạch.  

Tình huống D Tình huống E Tình huống F  
Hai xe chạy cắt nhau, ID đổi chỗ Dự đoán luôn đi thẳng, thực tế xe NIS hoàn hảo, nhưng hộp track vẫn  
sau khi giao. cua vào trong ở mọi khúc cong. lệch 1 m so với nhãn tay.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 79 / 87  

## Slide 80

Quay lại tình huống đầu buổi Quy trình chẩn đoán năm bước cho mọi lỗi fusion  

1 · Cùng giờ? 2 · Cùng hệ? 3 · Từng bên ổn? 4 · Mô hình đúng? 5 · Ghép đúng?  
dấu thời gian, calib, trục tọa độ, NIS mỗi cảm biến, CV hay CTRV, gating, Hungarian,  
độ trễ từng sensor chuyển động xe ta phần dư có trắng không Q có đủ lớn ID có nhảy không  

Tình huống camera thấy xe, LiDAR không thấy: cảm biến nào đúng?  
Kiểm bước 1 và 2 trước (thường là nguyên nhân), rồi xem NIS từng cảm biến.  
Cảm biến nào NIS cao bất thường thì hạ độ tin của nó, đừng loại bỏ.  
Nếu cả hai ổn mà vẫn mâu thuẫn: giữ cả hai giả thuyết, phanh nhẹ, chờ thêm bằng chứng (radar, nhiều frame).  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 80 / 87  

## Slide 81

Quiz 7 · NIS tốt mà vẫn lệch DỰ ĐOÁN TRƯỚC  

≈  
Bộ lọc báo NIS trung bình 2 (đúng kỳ vọng) nhưng ước lượng vẫn lệch 1 m so  
với sự thật trong mô phỏng. Nguyên nhân có thể là gì?  
A · Q đặt quá nhỏ  

B · Phép đo lệch có hệ thống (calib, hệ quy chiếu, độ trễ), bộ lọc chỉ nhất quán với chính phép đo  

C · Cần nhiều hạt hơn  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 81 / 87  

## Slide 82

Tổng kết · Key Takeaways  

Hợp nhất = trộn theo độ tin cậy: K = P⁻ / (P⁻ + R) . Nhưng trước hết phải cùng hệ, cùng giờ: 1° ở 50 m là  
1  
0,87 m; 100 ms ở 50 km/h là 1,4 m.  

Chọn bộ lọc theo hình dạng niềm tin: Kalman Filter (KF) cho chuyển động thẳng, Extended Kalman Filter  
2 (EKF) và Unscented Kalman Filter (UKF) cho chuyển động cong, Particle Filter (PF) khi phân phối có nhiều  
đỉnh. Chọn kiểu fusion theo cách nó hỏng.  

3  
≈  
Dự đoán là hình nón nhiều kịch bản: Constant Velocity (CV) sai ở khúc cua (lệch s²/2R, với s là quãng đường,  
R là bán kính cung), trung bình các kịch bản không dùng được; mô hình học cho K quỹ đạo kèm xác suất.  

Cho bộ lọc tự chấm điểm bằng Normalized Innovation Squared (NIS), và Normalized Estimation Error  
4  
Squared (NEES) khi có giá trị thật trong mô phỏng, rồi kiểm tra bên ngoài bộ lọc: calib, độ trễ, ghép ID.  

Một câu để nhớ  
Tình huống camera và LiDAR báo khác nhau không phải để chọn cảm biến nào đúng, mà để cân độ tin cậy và giữ nhiều khả năng cho  
tới khi có thêm bằng chứng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 82 / 87  

## Slide 83

Câu hỏi phỏng vấn · 1 Tự trả lời trước, rồi bấm xem gợi ý PHỎNG VẤN  

1 Radar báo xe cách 40 m, camera báo 46 m. Bạn trộn thế nào, và điều gì quyết định trọng số?  

2 Khi nào chọn Extended Kalman Filter (EKF), Unscented Kalman Filter (UKF) hay Particle Filter (PF) cho theo dõi vật?  

Suy ngẫm  
Một câu trả lời tốt luôn kèm cách bạn sẽ kiểm tra.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 83 / 87  

## Slide 84

Câu hỏi phỏng vấn · 2 Tự trả lời trước, rồi bấm xem gợi ý PHỎNG VẤN  

3 Vì sao minADE (Average Displacement Error nhỏ nhất trong K quỹ đạo) trên K = 6 quỹ đạo không đủ để nói mô hình dự  
đoán tốt?  

4 Mô hình học dự đoán tốt trên tập kiểm tra nhưng xe vẫn vận hành kém ngoài thực tế. Nguyên nhân có thể là gì?  

5 Hộp LiDAR chiếu lên ảnh trượt dần khi vật ở xa. Phép thử đầu tiên là gì?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 84 / 87  

## Slide 85

Sang Ngày 10 Từ dự đoán sang lập kế hoạch và điều khiển  

Hôm nay ra gì Ngày 10 cần gì Ôn lại bài trước  

■ Track của từng vật ■ Lập kế hoạch tránh mọi quỹ đạo đủ ■ Kalman Filter: hệ số tin cậy K  
■ K quỹ đạo + xác suất khả dĩ  
■ Theo dõi vật: gating, Hungarian  
■ Độ bất định (hình nón) ■ Điều khiển bám quỹ đạo đã chọn (PID,  
MPC)  
■ 3D, calib, fusion  
■ Xe đổi làn: vì sao đường đi tốt mà xe  
vẫn không bám theo được?  

Ghi chú cập nhật 2026  
Các nhóm phương pháp dự đoán và end-to-end ở slide này thay đổi nhanh. Trước khi giảng lại, đối chiếu bảng xếp hạng chính thức của Waymo  
Open Motion và Argoverse 2 cùng các bài khảo sát end-to-end và VLA gần nhất; slide chỉ nêu nhóm và năm, không xếp hạng.  

Dữ liệu thật: lab W6, giấy phép chưa xác nhận, chỉ minh hoạ trong lớp. Các hình còn lại do khoá học tự vẽ hoặc mô phỏng có seed.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 9 · Sensor Fusion & Motion Prediction · Bản học viên 85 / 87  

## Slide 86

Hỏi & Đáp  
Câu hỏi nào còn mắc lại sau buổi học hôm nay?  

## Slide 87

Cảm ơn!  
AI20K · AI in Action · VinUni  
Ngày 10: lập kế hoạch và điều khiển, xe sẽ tự lái theo đường đã chọn
