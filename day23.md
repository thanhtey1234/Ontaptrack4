# Day 23: State Estimation & Object Tracking

- **Ngày học:** 09/12/2026
- **Nguồn:** `n23-state-estimation-tracking.pdf`
- **Số trang:** 96

> Văn bản được trích xuất từ PDF và giữ nguyên thứ tự trang. Sơ đồ, hình ảnh hoặc nội dung tương tác có thể không được thể hiện đầy đủ bằng văn bản.

## Slide 1

A I 2 0 K 2 0 2 7 · G Đ 2 T R AC K 4 · P E RC E PT I O N  

N23  

State Estimation  
& Object Tracking  
Detector thấy từng khung. Ai nhớ rằng "đây vẫn là người lúc  
nãy", người đó đang đi đâu, và ta chắc đến đâu?  

GIẢNG VIÊN NGÀY THỜI LƯỢNG  

[Tên giảng viên] 09/12/2026 165′ bài giảng · lab N23  

## Slide 2

Detector cho box. Không cho danh tính.  

t=0 t=1 t=2  
#1 #1 #1  
#3 #3? #3  

#2 #2 #2  

#3 sau cột ở t = 1: tracker vẫn đoán vị trí (nét đứt)  

Tracker biến danh sách box mỗi khung thành quỹ đạo có tên: ai là ai, đang  
ở đâu, đi về đâu.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity N23 · Tracking 1 / 83  

## Slide 3

Bốn vế của một câu hỏi  
01–03 · ƯỚC LƯỢNG 04 · ĐỘ BẤT ĐỊNH 05–07 · LIÊN KẾT 08 · ĐO  

Đang ở đâu, đi Ta chắc đến Box nào của ai? Tốt đến đâu?  
nhanh cỡ nào? đâu? gate, Hungarian MOTA, IDF1, HOTA  
Bayes, Kalman covariance, NIS  

ID switch = một người đổi số ID. HOTA = điểm 0–1, vừa thấy đúng vật vừa  
giữ đúng ID (phần 08 định nghĩa kỹ).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity N23 · Tracking 2 / 83  

## Slide 4

Hôm nay nằm ở đâu trong chuỗi N21 → N24  
N21 N22 N23 · hôm nay N24  
hệ toạ độ, pose box từ LiDAR, camera box → track: ID, vị trí, EKF, nhiều cảm biến  
vận tốc, độ bất định  

AV: track vật trong world frame, dùng pose của xe đã biết Robot: track người trong image frame đang chuyển động;  
(N21). phần 07 bù bằng CMC.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity N23 · Tracking 3 / 83  

## Slide 5

Hai cảnh xuyên suốt, lấy từ lab  
Robot · sảnh có cột, camera quay AV · giờ cao điểm, xe máy, LiDAR  

≈8 76,5 % ≈7 15 %  
người trong khung được detector thấy vật trong vùng chấm phép đo đúng có điểm < 0,5  

Ảnh mô phỏng lab N23, trung bình 6 seed.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity N23 · Tracking 4 / 83  

## Slide 6

Một màu, một đại lượng, cả buổi  
^  
ước lượng / track x độ bất định P , σ phép đo / detection z gain K sai lệch, đổi ID y  

sự thật cost, gate C  

01–02 · 35′ 03–04 · 45′ ⏸ · 5′ 05–07 · 50′ 08–09 · 22′  
Ước lượng, Bayes Kalman, NIS Bài tập Liên kết, tracker Đo, lab  

AI20K 2027 · GĐ2 Track 4 · VinUniversity N23 · Tracking 5 / 83  

## Slide 7

Phần 01 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

01 Đọc một Gaussian như "giá trị ước lượng  
+ độ bất định".  

Ước lượng từ con số 0 02 Hợp nhất (fusion) hai nguồn nhiễu bằng  
trọng số 1/σ².  
Mọi phép đo đều nhiễu. Hai nguồn nhiễu độc lập, hợp nhất đúng cách,  
cho một kết quả chắc hơn cả hai.  
03 Tính tay một bước cập nhật 1-D với gain  
K.  

C Â U H Ỏ I M Ở ĐẦ U Đồng hồ treo tường chỉ 9:00, điện thoại chỉ 9:04. Bây giờ là mấy giờ?  

## Slide 8

01 · ƯỚC LƯỢNG TỪ 0  

Hai đồng hồ lệch nhau: tin cái  
chắc hơn, nhưng vẫn nghe cái kia  
HÌNH DUNG T RO N G T R AC K E R  

hợp nhất  

≈  

đồng hồ treo tường điện thoại  
σ lớn σ nhỏ  
9:00, σ = 5′ 9:04, σ = 1′  

đồng hồ hay sai phép đo có σ lớn  
nghe cái chuẩn nhiều hơn trọng số 1/σ²  
giờ chốt lại ước lượng hợp nhất, chắc hơn cả hai  

CHỖ ẨN DỤ GÃY · chỉ đúng khi sai số ngẫu nhiên, độc lập, σ khai thật; đồng hồ chạy nhanh đều 5 phút là lệch hệ thống (bias).  

6 / 83  

## Slide 9

01 · ƯỚC LƯỢNG TỪ 0  

Đo một lần là một con số. Đo nhiều lần là một hình chuông.  
lần 1: 20,31 m  
từng lần đo  

trung bình μ = 19,97 m  

σ = 0,51 m  

m  
18,5 19 19,5 20 20,5 21 21,5  

Gom lại: trung bình μ ở giữa, độ rộng σ cho biết các lần đo rải xa cỡ nào.  

80 số giả lập, seed cố định: khoảng cách thật 20 m, nhiễu σ 0,5 m.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 7 / 83  

## Slide 10

01 · ƯỚC LƯỢNG TỪ 0  

Gaussian = giá trị ước lượng μ + độ bất định σ  

μ = 20 m: giá trị ước lượng  

σ = 0,5 m: chắc  

σ = 1,5 m: không chắc  
±1σ: 68 %  
m  
16 17 18 19 20 21 22 23 24  

N (μ, σ 2 ) μ đỉnh nằm đâu · σ chuông rộng cỡ nào · ±2σ chứa ≈ 95 % (1-D)  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 8 / 83  

## Slide 11

01 · ƯỚC LƯỢNG TỪ 0  

Trong hầm, mất GPS: hai cách đoán, cách nào cũng nhiễu  

vào hầm · mất GPS 10 s sau: đã đi bao xa?  

đếm vòng bánh: 150 m, σ 4 hợp nhất: 152,3 m, σ 3,71  

tốc độ × thời gian: 166,7 m, σ 10  

m  
120 130 140 150 160 170 180 190 200  

Hợp nhất: 152,3 m, σ 3,71 m. Hẹp hơn cả hai.  

Ví dụ minh hoạ. 60 km/h = 16,67 m/s. Kết quả tính trong figs_p01.py bằng  
trọng số 1/σ².  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 9 / 83  

## Slide 12

01 · ƯỚC LƯỢNG TỪ 0  

Precision cộng được: hợp nhất xong chắc hơn nguồn chắc nhất  

0,01 +  
0,0625 =  
0,0725  
tốc độ × thời gian đếm vòng bánh hợp nhất  
1/σ² = 1/10² 1/σ² = 1/4² σ = 1/√0,0725 = 3,71 m  

Vị trí hợp nhất = trung bình có trọng số: bánh xe nặng 86 %, tốc độ 14 %.  
Điều kiện: sai số Gaussian, không lệch, độc lập, σ khai thật.  

1 1 1 z1 /σ1 2 +z2 /σ2 2  
= + μ = 1/σ1 2 +1/σ2 2  
​ ​ ​ ​  

σ2​  

σ1 2 ​σ2 2  
​  

​  
​  

​ ​  
​  

10 / 83  

## Slide 13

01 · ƯỚC LƯỢNG TỪ 0  

Kéo thử: hợp nhất hai nguồn độc  
lập, kết quả luôn hẹp hơn cả hai  
hợp nhất  

bánh xe tốc độ  

m  
110 120 130 140 150 160 170 180 190 200 210  

σ tốc độ 6 σ bánh xe 6  

nghe bánh xe 50 % hợp nhất 158,3 m σ hợp nhất 4,24 m ✓ nhỏ hơn cả 6 và 6  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 11 / 83  

## Slide 14

01 · ƯỚC LƯỢNG TỪ 0  

K = phần khoảng cách ta dịch về phía phép đo  

khoảng cách 12 − 10 = 2  

đi 0,8 × 2 = 1,6  

kết quả: 11,6, P = 0,8  

dự đoán: 10, P = 4 phép đo: 12, R = 1  

5 6 7 8 9 10 11 12 13 14 15  

4  
K = P P+R = 4+1  
​ = 0,8 ​ ^+ = x  
x ^ + K (z − x  
^) = 11,6 P + = (1 − K) P = 0,8  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 12 / 83  

## Slide 15

01 · ƯỚC LƯỢNG TỪ 0  

K thay đổi theo R: phép đo càng  
nhiễu, ta càng ít dịch về phía nó  

R = 0,25 R=4 R = 64  
K = 0,94 K = 0,50 K = 0,06  

10 12 10 12 10 12  
R nhỏ: chép phép đo R = P: chia đôi R lớn: giữ dự đoán  

Cùng dự đoán 10 (P = 4), cùng phép đo 12. Chỉ R đổi, và K đi theo.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 13 / 83  

## Slide 16

01 · ƯỚC LƯỢNG TỪ 0  

Hợp nhất chỉ đúng khi σ khai thật  

lệch 3,4 σ  
hợp nhất: 152,3 m, σ 3,71  

thật: 165 m  
(bánh xe trượt)  

m  
120 130 140 150 160 170 180 190 200  

Bánh trượt, đếm thiếu 15 m. Sự thật cách kết quả 3,4 σ: sai, mà sai một cách tự tin. Dấu hiệu: residual lớn so với độ bất định dự đoán.  

Giả định minh hoạ: quãng thật 165 m. (165 − 152,3) / 3,71 ≈ 3,4.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 14 / 83  

## Slide 17

01 · ƯỚC LƯỢNG TỪ 0  

Vật đang chạy: dự đoán làm nhoè, phép đo làm nét  

σ  
3 lần mất phép đo  
dự đoán: nhoè dần ↗  
đo: nét lại ↓  

thời gian →  

đo × × ×  

Hai nhịp lặp mãi: dự đoán (σ tăng), cập nhật (σ giảm). Đó là Bayes filter.  

Minh hoạ 1-D: mỗi bước dự đoán cộng phương sai Q = 1, phép đo R = 1, bắt  
đầu P = 4; bước 6–8 không có phép đo.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Ước lượng từ 0 15 / 83  

## Slide 18

Phần 02 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

01 Giải thích belief là một phân bố, không  

Bayes filter: đoán, phải một điểm.  

đi, nhìn, đoán lại  
02 Chạy tay một bước dự đoán và một bước  
cập nhật.  

Belief không nhất thiết là một chuông. Hai nhịp vẫn chạy. 03 Nói Kalman filter là trường hợp riêng nào  
của Bayes filter.  

C Â U H Ỏ I M Ở ĐẦ U Mất điện giữa hành lang, chỉ sờ được khung cửa. Bạn ở đâu?  

## Slide 19

0 2 · B AY E S F I LT E R  

Mò đường trong hành lang tối: nhớ  
các khả năng, đừng chỉ nhớ một chỗ  
HÌNH DUNG T R O N G F I LT E R  

mất điện: tôi đang ở cửa nào?  

≈  

sờ khung cửa · đếm bước  
belief: xác suất cho từng ô  

"có thể tôi ở đây, hoặc đây" belief: xác suất trên mọi vị trí  
đếm bước, sợ đếm nhầm dự đoán: motion model  
sờ thấy khung cửa cập nhật: measurement model  

CHỖ ẨN DỤ GÃY · ví dụ này ước lượng vị trí của chính robot, để minh hoạ vòng lặp; tracking ước lượng vật khác.  

16 / 83  

## Slide 20

0 2 · B AY E S F I LT E R  

Belief là một phân bố trên mọi vị trí, không phải một vị trí  

thấy một cánh cửa: ba ô có cửa cùng sáng lên  

16 % 16 % 16 %  

cửa  

belief vị trí thật của robot cửa  

Hành lang vòng 20 ô, cửa ở ô 2, 6, 13; cảm biến cửa đúng 75 %, báo nhầm 15 %  
(minh hoạ).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Bayes filter 17 / 83  

## Slide 21

0 2 · B AY E S F I LT E R  

Hai nhịp lặp mãi: dự đoán làm nhoè, phép đo làm nét  
cửa  

belief  
sau lần thấy cửa đầu  

dịch + nhoè  
dự đoán  
đi 4 ô  

ô có cửa × 0,75, ô tường × 0,15  
× likelihood  
lại thấy cửa  

một đỉnh trội  
cập nhật  
nhân rồi chuẩn hoá  

bel(x) = ∑x′ p(x ∣ x′ , u) bel(x′ )  
​ bel(x) = η p(z ∣ x) bel(x)  
dự đoán · motion model cập nhật · measurement model · η chuẩn hoá cho tổng = 1  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Bayes filter 18 / 83  

## Slide 22

0 2 · B AY E S F I LT E R  

Bấm từng bước: robot tự tìm ra mình ở đâu  

bước 7 · cập nhật: thấy cửa  
62 %  

0 5 10 15  

p(z|x)  

Thấy cửa: 62 % ở ô 13, đúng chỗ. ◀ ▶  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Bayes filter 19 / 83  

## Slide 23

0 2 · B AY E S F I LT E R  

Markov: trạng thái hiện tại đã mang đủ quá khứ  

bel(x₂) đã tóm gọn tất cả phần này bước kế tiếp chỉ cần x₂  

x₀ x₁ x₂ x₃  

z₁ z₂ z₃  

Không cần lưu mọi phép đo cũ. Chỉ cần belief hiện tại, một chuyển động, và  
phép đo mới.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Bayes filter 20 / 83  

## Slide 24

0 2 · B AY E S F I LT E R  

Particle filter: belief là một đám mẫu, sống sót theo phép đo  
cửa  

mẫu đều  
60 phỏng đoán  

gán trọng số  
thấy cửa  

lấy mẫu lại  
dồn về cửa  

Lấy mẫu lại theo trọng số: 28 / 60 mẫu giờ đứng trước cửa.  

Gordon, Salmond & Smith 1993, IEE Proc. F 140(2):107–113 (bootstrap filter).  
AI20K-AV-SIM có bài "bayes" để chạy thử.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Bayes filter 21 / 83  

## Slide 25

0 2 · B AY E S F I LT E R  

Kalman filter = Bayes filter khi  
mọi thứ tuyến tính và Gaussian  
H I S TO G R A M 2 - D K A L M A N F I LT E R  

=  
NẾU TU YẾN  
TÍNH,  
μ: 2 số · ellipse: 3 số  
GAUS SIAN  

10.000 ô (100 × 100)  
Vẽ được mọi hình. Tốn bộ nhớ theo luỹ thừa số  
5 số: tâm + ellipse  
Chỉ một đỉnh. Dự đoán và cập nhật thành phép  
chiều. tính ma trận.  

22 / 83  

## Slide 26

Phần 03 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

Kalman filter: 01 Chạy một bước Kalman filter bằng tay.  

đoán, đo, trộn  
02 Nói K bằng lời: trong 1 chiều, phần khoảng  
lệch ta đi về phía phép đo.  

Bayes filter khi mô hình tuyến tính, còn nhiễu và belief ban đầu là 03 Giải thích vì sao vận tốc được biết dù  
Gaussian: cả belief chỉ còn một vector và một ma trận. không ai đo nó.  

C Â U H Ỏ I M Ở ĐẦ U LiDAR chỉ cho vị trí. Track lấy vận tốc ở đâu ra?  

## Slide 27

0 3 · K A L M A N F I LT E R  

Hai lần thấy xe buýt qua khe phố  
là đủ biết nó chạy nhanh cỡ nào  
HÌNH DUNG T RO N G T R AC K E R  

predict, P lớn dần  
≈  
thấy thấy đoán, kém chắc dần detection  

Nhìn xe buýt từ cửa sổ Một track trong Kalman filter  

thấy xe qua khe detection z  
xe khuất: đoán theo tốc độ predict  
khuất lâu, kém chắc dần P lớn dần  
thấy lại: tin mắt hay tin đoán gain K  

CHỖ ẨN DỤ GÃY · người đoán theo cảm giác; Kalman tính, tối ưu khi tuyến tính–Gaussian (cả belief ban đầu).  

23 / 83  

## Slide 28

0 3 · K A L M A N F I LT E R  

Từ 1960 đến tracker của bạn: cùng một vòng predict–update  

Hôm  
1960 1961 Apollo 2016 nay  
Kalman Kalman–Bucy Dẫn đường SORT Lab N23  
trạng thái + covariance, bản thời gian liên tục khởi tạo Kalman cho dẫn mỗi track một Kalman bạn viết TODO 1 và 2  
cập nhật đệ quy đường giữa hành trình filter tuyến tính  

J. Basic Eng. 82(1):35–45 · 83(1):95–108 · NASA NTRS 19710026295 ·  
arXiv:1602.00763  

24 / 83  

## Slide 29

0 3 · K A L M A N F I LT E R  

Track nhớ nhiều hơn những gì cảm biến đo  

AV · LiDAR, hệ world (m, m/s)  

z = [px, py]: H lấy 2 ô đầu  
px py vx vy  
nửa còn lại: không cảm biến nào đo  

Robot · camera, hệ ảnh (px, px/s)  

z = box [cx, cy, w, h]  
cx cy w h vcx vcy vw vh  
nửa còn lại: không cảm biến nào đo  

H chỉ chọn phần được đo. Vận tốc nằm trong trạng thái để dự đoán khung  
sau, dù không cảm biến nào trả về nó.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 25 / 83  

## Slide 30

0 3 · K A L M A N F I LT E R  

Mô hình chuyển động: dời theo vận  
tốc, cộng một cú đẩy không biết trước  

Δt I  
F =[ ]  
− I  
^ =Fx  
x ^,  
0 I  
​ ​  

mô hình không biết ai đạp ga, ai phanh  

1 2 bây giờ: p, v  
Δt  
G = [2 ],  
I ⊤  
Q = G Σa G  
​  

Δt I  
​ ​  

F: p + v·Δt  
Một cú đẩy a đổi cả vị trí lẫn vận tốc: Q có phần tử  
ngoài đường chéo khác 0. Q: gia tốc lạ a làm lệch ½a·Δt² ở vị trí  
và a·Δt ở vận tốc, cùng một cú đẩy  

Hình phóng to Δt. Lab: Δt = 0,1 s · AV Σa = σa² I, σa = 1 m/s² · Robot Σa =  
(q·h)²·diag(1, 1, 1/16, 1/16).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 26 / 83  

## Slide 31

0 3 · K A L M A N F I LT E R  

Năm phương trình, hai nhịp  

PREDICT · TODO 1 ^− = F x  
x ^ P− = F P F⊤ + Q Dời theo vận tốc. Độ bất định phồng.  

Lệch bao nhiêu; lệch cỡ đó có bình thường  
LỆCH · TODO 2 ^−  
y = z − Hx S = HP − H ⊤ + R không.  

− ⊤ −1 1 chiều, đo trực tiếp: K = P − /(P − + R),  
GAIN K=P H S phần khoảng lệch ta đi.  

Ky : sửa từng thành phần của state. P  
UPDATE x ^− + Ky  
^=x P = (I − KH) P − co lại.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 27 / 83  

## Slide 32

0 3 · K A L M A N F I LT E R  

Một bước bằng tay  

1 · PREDICT 2 · LỆCH 3 · GAIN 4 · UPDATE  

^− = 10  
x y = 12 − 10 = 2 K = 4/5 = 0,8 ^ = 10 + 0,8 ⋅ 2 = 11,6  
x  
P− = 3 + 1 = 4 S =4+1=5 80 % quãng lệch. P = 0,2 ⋅ 4 = 0,8  
Trước: 10, P = 3. F = 1, Q z = 12, R = 1. Chắc hơn cả 4 lẫn 1.  
= 1.  

Số minh hoạ 1 chiều, khớp ví dụ phần 01.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 28 / 83  

## Slide 33

0 3 · K A L M A N F I LT E R  

Vận tốc không được đo, nhưng vẫn được biết  
vận tốc v (m/s)  

20  
sau detection đầu  
σp 0,20 m · σv 10,0 m/s  
v̂ = 0: chưa biết gì  
predict 0,1 s  
10 v thật = 8 m/s  
σp 1,02 m · σv 10,0  
ellipse nghiêng: ρ = 0,98  
vị trí p (m) đo vị trí  
-2 -1 1 2 3 chỉ biết p trong dải teal  
không đo v  
update 1  
-10 Kv 9,3 /s · σv 2,7 m/s  
v̂ = 7,4 m/s  
update 2  
-20 σv 1,4 m/s  
phép đo z = 0,8 m ± 2σ v̂ = 7,8 m/s  

Vòng thứ hai: v̂ sát 8 m/s, ellipse nhỏ cả hai chiều.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 29 / 83  

## Slide 34

0 3 · K A L M A N F I LT E R  

P0 vận tốc lớn: update đầu tiên học nhanh  

2,7  
m/s  
10  

m/s 8  
vận tốc thật 8  

P0 nhỏ (σv 0,5): v̂ = 6,7 sau 8 update  
v̂ 7,4  
σv sau một update (P0: 6  

^: 0 → 7,4 m/s.  
10). v 4  
σv 2,7  

P0 quá chắc (σv 0,5): 8 2  

update mới tới 6,7 m/s.  
0  
0 1 2 3 4 5 6 7 8  
Lab AV: P0 vận tốc σ 10 m/s; vật ở 25 m, đo không  
số lần update →  
nhiễu, xe thật 8 m/s.  

30 / 83  

## Slide 35

0 3 · K A L M A N F I LT E R  

Kéo Q, R; rồi tắt detection 1 giây ngay khúc cua  
σ vị trí (m)  
sự thật detection ước lượng vòng 2σ  
1,2  

0  
t = 6,9 s  
lên: predict · xuống: update  

RMSE 0,86 m · đo thô 0,88  
10 m detection quay lại: d² 5,7  
vùng chấp nhận (gate), xem phần 04 trong gate · update  

σa (Q) 2,0 σ đo khai báo (R) 0,60 mất detection 1 s  

Mô phỏng minh hoạ: 8 m/s, rẽ từ t = 3 s; nhiễu đo thật σ 0,6 m, chuỗi nhiễu cố  
định (seed 17); Δt 0,1 s; P0 như lab.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 31 / 83  

## Slide 36

0 3 · K A L M A N F I LT E R  

R đến từ cảm biến, và không phải hằng số  

AV: σ đo (m) = 0,10 + 0,004·r Robot: σ đo (px) = r·h, r mặc định 0,06  

0,4  
15  

0,3  
h 240 → 14 px  
50 m → 0,30 m 10  
0,2  

5  
0,1 10 m → 0,14 m  
h 60 → 4 px  

0 20 40 60 80 0 100 200 300  
cự ly r (m) chiều cao box h (px)  

Mỗi detection mang R riêng. Vật xa, box lớn: phép đo kém chắc hơn, K tự  
nhỏ lại.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter 32 / 83  

## Slide 37

0 3 · K A L M A N F I LT E R  

Bộ lọc tự khai nó chắc đến đâu. Nó có nói thật không?  
01 Predict dời, làm phồng; update kéo về phép đo, làm co.  

02 K từ P và R. 1 chiều: phần khoảng lệch ta đi; ma trận: Ky sửa từng thành phần state.  

−  
03 Vận tốc học được nhờ Pvp do predict tạo ra.  
​  

04 P chỉ được hiệu chuẩn khi Q, R đúng. Phần 04: kiểm tra bằng NIS.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Kalman filter Tóm tắt  

## Slide 38

Phần 04 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

01 Nói Q lớn, R lớn làm quỹ đạo khác đi thế  
nào.  

Bộ lọc có nói thật không? 02 Đọc NIS trung bình: quá tự tin hay quá  
thận trọng.  
Q và R quyết định bộ lọc tự tin cỡ nào. NIS kiểm tra sự tự tin đó mà  
không cần sự thật mặt đất.  
03 Giải thích vì sao trong lưới Robot, HOTA  
chỉ theo tỉ lệ q/r còn NIS theo thang.  

C Â U H Ỏ I M Ở ĐẦ U Bộ lọc nói "±0,2 m". Kiểm tra câu đó thế nào khi không có nhãn?  

## Slide 39

04 · TUNING & NIS  

Người dự báo nói "90 %": đếm nhiều  
ngày mới biết họ có trung thực không  
HÌNH DUNG T RO N G T R AC K E R  

trung bình 2,1  
dự báo A ☂ ☂ ☂ ☂ ☂ ☂ ☂ ☂ ☂ ☀ bộ lọc A  

≈ trung bình 5,2  

dự báo B ☂ ☂ ☂ ☂ ☂ ☂ ☀ ☀ ☀ ☀ bộ lọc B  

cả hai đều nói “90 %” mỗi ngày đường vàng: 2 = số chiều của z  

Mười ngày, cùng một lời "90 %" Mười lần update, đo NIS  

lời "chắc 90 %" độ bất định S  
đếm qua nhiều ngày NIS trung bình  
B nói chắc, sai nhiều quá tự tin (overconfident)  

CHỖ ẨN DỤ GÃY · dự báo chấm bằng thời tiết thật; NIS so dự đoán với phép đo kế tiếp, không cần nhãn.  

33 / 83  

## Slide 40

04 · TUNING & NIS  

σa nhỏ thì trễ, σa lớn thì dao động (jitter):  
không giá trị nào tránh được cả hai  
σa 0,05: tin mô hình σa 2: vừa σa 100: tin cảm biến  

trễ ở chỗ tăng tốc bám, khá mượt dao động theo từng chấm  

sai số 1,0  
(m, log)  
sai số lúc tăng tốc (trễ) sai số lúc chạy đều (jitter)  
0,2  

0,05  
0,05 2,0 100 σa →  

Trung bình 40 chuỗi: sai số lúc tăng tốc giảm dần, sai số lúc chạy đều tăng dần.  

1 chiều, cùng bộ lọc với lab; đứng yên 3 s, tăng tốc 2 m/s² tới 2 m/s; σ đo 0,25  
m; seed cố định.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 34 / 83  

## Slide 41

04 · TUNING & NIS  

NIS: lệch bao nhiêu, đo bằng thước của chính S  

gate 99 %  
^− ,  
y = z − Hx S = HP − H ⊤ + R 95 %  

NIS = y ⊤ S −1 y  
S (1σ)  
E[NIS] = dim z dự đoán  

AV 2 · Robot 4. Cao hơn: thường quá tự tin. Thấp  
hơn: quá thận trọng.  
NIS 1,6  
NIS 21,4  
Khi ghép đúng và mô hình tuyến tính–Gaussian đúng. NIS  
cao còn có thể do bias, sai mô hình, ghép nhầm.  

hai mũi tên dài bằng nhau  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 35 / 83  

## Slide 42

04 · TUNING & NIS  

Khai R sai: histogram NIS trượt khỏi đường χ²  
dải 95 %: 0,05 – 7,38  
2  
trung bình 7,55  

χ² 2 chiều  

+ 20 % mẫu > 12  

0 2 4 6 8 10 12  
NIS  

σ khai báo ÷ σ thật 0,5 NIS trung bình 7,55 trong dải 95 % 62 % quá tự tin  

Mô phỏng 2 chiều, đúng mô hình CV, Q khai đúng, không gate; 60 track × 70  
update, seed 23. Mỗi vị trí thanh trượt dùng cùng chuỗi nhiễu.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 36 / 83  

## Slide 43

04 · TUNING & NIS  

AV: nới σ đo, ID switch giảm từ 57 xuống 13  
σa 1 · σ đo × 1 σa 1 · σ đo × 3  

2,67 NIS · quá tự tin 0,88 NIS · quá thận trọng  

0,473 HOTA  
×3 0,579 HOTA  
σ đo  

57 ID switch 13 ID switch  

Quá tự tin → gate loại detection thật → ID mới.  

+ σa 4 (HOTA-tuned): HOTA 0,626, NIS 0,531, HOTA cao nhất dù NIS xa 2.  

LAB AV, lưới A, 6 seed.  

37 / 83  

## Slide 44

04 · TUNING & NIS  

Robot: ba cấu hình cùng HOTA  
0,435, NIS lệch nhau hơn 15 lần  
r = 0,015 r = 0,030 r = 0,060  

0,435 0,414 0,385  
q = 0,3 NIS 17,03 NIS 6,29 NIS 2,25  

Gate bằng IoU, không dùng S. Nhân Q, R cùng  
0,429 0,435 0,416 hệ số: K, ID gần như không đổi.  
q = 0,6 NIS 12,41 NIS 4,27 NIS 1,58  
chọn ở A mặc định lab Chỉ NIS thấy thang tuyệt đối.  

0,419 0,429 0,435 Lưới này: cùng q/r, HOTA  
q = 1,2 NIS 9,81 NIS 3,12 NIS 1,08  
bằng nhau đến ba chữ số.  
↖ q/r = 20  
0,392 0,419 0,429  
q = 2,4 NIS 7,78 NIS 2,47 NIS 0,80  

LAB Robot, lưới A (app + CMC), σa = q·h, σ đo = r·h, 6 seed.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 38 / 83  

## Slide 45

04 · TUNING & NIS  

Hay nhầm: chuẩn của NIS là số chiều của z, không phải 1  
1: sai  

đúng: 2 đúng: 4 χ² 2 chiều · AV  
AV, σa 1, σ đo × 2: NIS trung bình 1,27.  
χ² 4 chiều · Robot Theo luật ±20 % của lab, bộ lọc này…  

1,27 A hiệu chuẩn tốt, vì gần 1  

B hơi quá thận trọng  
4,27  
2,67  

C quá tự tin  

0 2 4 6 8 10 12  
NIS  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 39 / 83  

## Slide 46

04 · TUNING & NIS  

Khi mô hình CV không còn phù  
hợp: đổi mô hình, đừng chỉ vặn Q  

rẽ dừng rồi đi lúc thẳng, lúc rẽ đo phi tuyến (radar)  

radar đo r, θ  
CTRV CA IMM EKF · UKF · PF  
thêm hướng, tốc độ quay thêm gia tốc vài mô hình, trộn theo xác suất phần N24  

Dấu hiệu trong số đo: NIS vọt lên đúng lúc rẽ hay phanh, rồi về lại. Vặn Q to  
cho khúc đó thì đường thẳng dao động (jitter) cả buổi.  

IMM: Blom & Bar-Shalom, IEEE TAC 33(8):780–783, 1988 · UKF: Julier &  
Uhlmann, SPIE 1997 · particle filter: Gordon et al. 1993  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 40 / 83  

## Slide 47

04 · TUNING & NIS  

Covariance được hiệu chuẩn thì gate mới đáng tin  
01 Q:R chọn giữa trễ và dao động (jitter).  

02 NIS trung bình so với dim z (ghép đúng, mô hình đúng): cao thường là quá tự tin, thấp là quá thận  
trọng.  

03 Lưới Robot: cùng q/r thì HOTA như nhau; NIS mới thấy thang.  

04 Kế tiếp: bài tập tay, rồi S làm gate để ghép nhiều track (phần 05).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS Tóm tắt  

## Slide 48

⏸ B À I TẬ P · 5 ′  

Bài 1 · Một bước Kalman, làm bằng tay  

^ = 20, P = 5 · đi v = 2 m/s, Δt = 1 s,  
Khung trước x  
Q = 1 · đo z = 26, R = 2 75 %  

x̂ = 25, P = 1,5  
1 − −  
^ =  
Dự đoán x 22 ,P = 6  
khung trước: x̂ = 20, P = 5 z = 26, R = 2  
2 Gain K = P − /(P − + R) = dự đoán: x̂⁻ = 22, P⁻ = 6  
0,75  

3 Cập nhật x  
^= 25 ,P = 1,5  

4 Kiểm tra NIS = y 2 /S = 2 < 3,84 ✓ 15 20 25 30  
vị trí (m)  

Làm 90 giây 1:30  

Minh hoạ · số minh hoạ, mô hình 1-D với vận tốc biết trước  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 41 / 83  

## Slide 49

⏸ B À I TẬ P · 5 ′  

Bài 2 · Detection nào lọt gate 9,21?  

Euclid 2 m  
Track chạy theo trục x. S = diag(1,02 , 0,32 ) m². So với dự  
đoán: A lệch (1,2; −0,9) m, B lệch (2,4; 0,3) m.  
gate: d² = 9,21  
1 d 2 2 2  
= yx /Sxx + yy /Syy  
​ ​ ​ ​  

d² = 6,76 ✓  
B  
2 A: 1,44 + 9 = 10,44 > 9,21 loại  
track (dự đoán)  

3 B: 5,76 + 1 = 6,76 ≤ 9,21 nhận  
A  
d² = 10,44 ✗  
4 Theo mét: A 1,50 m, B 2,42 m. Gate Euclid 2 m chọn  

ngược lại.  
lưới 1 m  

Minh hoạ · S và hai detection là số minh hoạ; 9,21 = χ² 99 %, 2 bậc tự do  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 42 / 83  

## Slide 50

⏸ B À I TẬ P · 5 ′  

Bài 3 · Box 4 chiều: detection này lọt gate 99 % không?  
detection lệch (12, −12, 6, 8) px  
① 9,21 ② 13,28 Giả sử nhánh Robot gate bằng Mahalanobis trên  
σ của S: (6, 6, 4, 8) px  
d² = 4 + 4 + 2,25 + 1 = 11,25  
z = [cx , cy , w, h]. Ngưỡng nào đúng, và kết luận?  
​ ​  

A ① 9,21: loại  
cx cy w h  
4 4 2,25 1  

0 4 8 12 16  
B ② 13,28: nhận  
d² = Σ (lệch / σ)²  

C Loại: gần gấp 3 lần E[NIS] = 4  

D Nhận: mỗi thành phần ≤ 2σ  

Minh hoạ · số minh hoạ; S chéo; ngưỡng χ² 99 % theo bảng NIST  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tuning & NIS 43 / 83  

## Slide 51

Phần 05 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

01 Chọn cost hợp với cảm biến: IoU, khoảng  
cách, Mahalanobis, ngoại hình.  

Box nào của ai? 02 Giải thích vì sao gate quan trọng hơn  
thuật toán gán.  
Mỗi khung, tracker ghép track cũ với detection mới. Mọi ID switch sinh  
ra ở bước ghép này hoặc ở vòng đời track.  
03 Tự tính greedy và Hungarian trên ma trận  
2 × 2.  

C Â U H Ỏ I M Ở ĐẦ U Hai người đi cắt nhau. Khung sau có hai box. Box nào của ai, bạn dựa vào gì?  

## Slide 52

05 · LIÊN KẾT  

Phòng gửi áo mất hết vé: trả áo cho đúng người  
HÌNH DUNG T Ê N T H ẬT  

#1 #2 #3  

?  
≈  
5 áo, không còn vé 3 track · 5 detection  

Phòng gửi áo, không còn vé Một khung hình của tracker  

nhớ cỡ áo, chỗ mình đứng cost vị trí, kích thước  
màu áo cost ngoại hình  
áo không có người nhận thì để riêng gate → track mới  

CHỖ ẨN DỤ GÃY · áo đứng yên; người thì đi, và detector còn đưa thêm áo không có thật.  

44 / 83  

## Slide 53

05 · LIÊN KẾT  

Mỗi khung chạy cùng một vòng;  
ID đúng hay sai được quyết ở giữa  

Predict Cost Gate + gán Update Vòng đời  
Kalman: track ma trận track × loại cặp vô lý, Kalman với sinh, xác nhận,  
đến đâu, P lớn cỡ detection ghép một-một detection đã ghép xoá track  
nào  

03 05 05 03 06  
Tên gọi: tracking-by-detection. Detector  
chạy riêng; tracker chỉ nối kết quả.  

45 / 83  

## Slide 54

05 · LIÊN KẾT  

IoU chỉ thấy phần chồng lên nhau: vật  
nhỏ, nhanh hay ở xa dễ có IoU = 0  
gần · w = 120 px vừa · w = 60 px xa · w = 24 px  

IoU = 0,60 ✓ IoU = 0,33 ✓ IoU = 0,00 ✗ bị gate loại  

Cùng cỡ, lệch ngang d ≥ 0: IoU = max(0, w − d) / (w + d).  
Gate IoU ≥ 0,2 của lab cần d ≤ 23 w. ⇒ ​  

Minh hoạ · ba box cao gấp đôi rộng, cùng lệch 30 px giữa dự đoán và  
detection  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Liên kết 46 / 83  

## Slide 55

05 · LIÊN KẾT  

Mahalanobis: gate co giãn theo P, nên  
track vừa mất dấu được tìm rộng hơn  
d2 = y ⊤ S −1 y, S = HP H ⊤ + R  

vòng xám nét chấm: khoảng cách tâm 2 m, như nhau ở cả hai bên  

track vừa được đo: P nhỏ track mất dấu 5 khung: P lớn  

d² = 10,88 ✗ ngoài gate d² = 1,89 ✓ trong gate  

Minh hoạ · detection lệch (1,6; 0,2) m; σ = (0,5; 0,25) m và (1,2; 0,6) m;  
gate 9,21  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Liên kết 47 / 83  

## Slide 56

C O ST T H Ứ T Ư · N G OẠ I H Ì N H  

người khác: 1 − cos = 0,50 ReID giúp chọn giữa  
các cặp có cost vị  
trí gần nhau, không  
thay được vị trí  
người cũ: 1 − cos = 0,03 Mỗi detection mang một vector đặc  
trưng (ReID). Khoảng cách 1 − cos  
góc giữa hai vector.  

track (EMA) Lab, theo BoT-SORT: chỉ tin ngoại  
hình khi 1 − cos ≤ 0,25 và hai box  
đủ gần; cost = min(vị trí, ngoại hình  
/ 2).  
G Ó C N H Ỏ = T RÔ N G G I Ố N G · G Ó C LỚ N = T RÔ N G K H ÁC  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Liên kết 48 / 83  

## Slide 57

05 · LIÊN KẾT  

Greedy chọn ô rẻ nhất trước, và có thể trả giá đắt ở ô sau  
detection  
D1 D2  
Greedy: rẻ nhất trước  
T1 1 2 T1–D1 = 1 → còn lại T2–D2 = 100  
tổng = 101  

T2 2 100 Hungarian: nhìn cả bảng  
T1–D2 + T2–D1 = 2 + 2 tổng = 4  

Hungarian xét cả phép gán: 2 + 2 = 4.  

Kuhn, "The Hungarian Method for the Assignment Problem" (1955); Munkres  
(1957). SciPy linear_sum_assignment: Jonker–Volgenant cải tiến (Crouse 2016).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Liên kết 49 / 83  

## Slide 58

05 · LIÊN KẾT  

Kéo D2: cost, gate và phép gán thay đổi theo  
D1 D2 D3  

T1 1,16 2,69 17,4  

T2 7,22 42,9 16,6  
D2  
D1  
Greedy Hungarian Gate 9,21  

T1 T2 D2 tranh chấp D2 xa D2 cạnh T2  

Hungarian: T1–D2, T2–D1 · tổng d² 9,91  
D3 · mới? Greedy và Hungarian khác nhau ở cấu hình này.  

Minh hoạ · ô = d² Mahalanobis; S của T1 = diag(1,0², 0,5²), T2 = diag(0,6²,  
0,6²) m²  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Liên kết 50 / 83  

## Slide 59

05 · LIÊN KẾT  

Có gate, greedy ≈ Hungarian. AV bỏ gate: cả hai tụt mạnh  

0,3–0,7  
HOTA  
0,7  
0,598 0,597  
0,6  

% 0,5  

0,4 0,343  
số ma trận cost mà greedy 0,3  
0,305 0,303 0,323  

và Hungarian ghép khác 0,2  

nhau, khi có gate. Lý 0,1  

do: phần lớn track chỉ 0,0  
greedy Hungarian greedy Hungarian greedy Hungarian  
còn đúng một ứng viên. AV · Mahalanobis Robot · IoU AV · Mahalanobis  
gate 9,21 gate IoU ≥ 0,2 bỏ gate  

Lab N23, thí nghiệm B (ghép 1 tầng), 6 seed. Cột "bỏ gate" và tỉ lệ: đo thêm  
bằng code lab, cùng seed (_research/lab-numbers-extra.md).  

51 / 83  

## Slide 60

05 · LIÊN KẾT  

Gán xong, còn hai câu hỏi chưa ai trả lời  

ĐÃ GHÉP DETECTION THỪA TRACK KHÔNG ĐƯỢC GHÉP  

track ↔ detection Người mới, hay nhiễu? Bị che, hay đã đi?  
Update Kalman với phép đo này (phần Sinh track ngay thì bóng ma cũng có ID. Xoá ngay thì người khuất sau cột quay lại  
03). với ID mới.  

Phần 06: hai núm n_init và max_age trả lời hai câu đó.  

52 / 83  

## Slide 61

Phần 06 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

Khi nào tin,  
01 Vẽ vòng đời tentative → confirmed →  
coasting → deleted.  

khi nào buông? 02 Đoán FP và ID switch đổi ra sao khi tăng  
n_init hoặc max_age.  

Detection thừa có thể là người mới hay nhiễu. Track không được ghép  
03 Đọc mặc định của SORT, DeepSORT như  
có thể đang bị che hay đã đi mất. Hai núm quyết định. một giả định về cảnh.  

C Â U H Ỏ I M Ở ĐẦ U Một người khuất sau cột 2 giây. Tracker nên chờ bao lâu?  

## Slide 62

0 6 · VÒ N G Đ Ờ I T R AC K  

Gương mặt mới ở công ty: thẻ khách trước, thẻ nhân viên sau  
HÌNH DUNG T Ê N T H ẬT  

KHÁCH KHÁCH KHÁCH THẺ  
ngày 1 ngày 2 ngày 3 NHÂN VIÊN  
≈ tentative confirmed deleted  

n_init lần > max_age  

Ba ngày thẻ khách,  
rồi thẻ nhân viên Trạng thái của một track  

thẻ khách tentative: chưa xuất ra  
đủ 3 ngày liền n_init lần ghép → confirmed  
vắng quá một tháng quá max_age khung → deleted  

CHỖ ẨN DỤ GÃY · công ty nhận ra người quay lại; tracker thì cấp ID mới.  

53 / 83  

## Slide 63

0 6 · VÒ N G Đ Ờ I T R AC K  

Một track sống bốn trạng thái;  
chết vì trượt quá max_age khung  

n_init lần ghép trượt 1 khung > max_age  
tentative confirmed coasting deleted  

ghép lại  

tentative trượt 1 khung → xoá ngay  

khung 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15  

detection · · · · · ·  
track T T #4 #4 +1 +2 #4 #4 +1 +2 +3 ✗ T  

người cũ quay lại → track mới, ID mới  

Khung 13: cùng người quay lại → track mới, ID mới.  

Minh hoạ · n_init = 3, max_age = 3 cho vừa hình; luật giống lifecycle_step  
của lab  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Vòng đời track 54 / 83  

## Slide 64

0 6 · VÒ N G Đ Ờ I T R AC K  

Hai núm, bốn kiểu lỗi: không có giá trị nào miễn phí  
max_age ngắn max_age dài  

FP · IDSW FP · IDSW  

Bóng ma, track gãy Bóng ma sống lâu  
n_init nhỏ  
Nhiễu thành track; khuất là đổi ID. Track mất dấu lâu dễ ghép nhầm.  

FN · IDSW FN  

Mất đầu, mất cuối Chậm nhưng sạch  
n_init lớn  
Thiếu khung đầu; khuất là gãy. Ít bóng ma, giữ ID qua che khuất.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Vòng đời track 55 / 83  

## Slide 65

0 6 · VÒ N G Đ Ờ I T R AC K  

Lab: mỗi núm mua một thứ, trả bằng một thứ khác  
HOTA FP ID switch màu đậm = cao · viền vàng = mặc định lab · bấm một ô  

Robot · camera 10 Hz AV · LiDAR 10 Hz  
n_init n_init  

1 0,413 0,448 0,447 1 0,585 0,643 0,624  

3 0,398 0,435 0,434 3 0,569 0,626 0,609  

5 0,381 0,418 0,417 5 0,544 0,599 0,583  

5 · 0,5 s 30 · 3,0 s 60 · 6,0 s 3 · 0,3 s 10 · 1,0 s 40 · 4,0 s  
max_age (khung) max_age (khung)  

Robot · n_init 3 · max_age 30 (mặc định): HOTA 0,435 · FP 8,5 · ID  
switch 73,5  

Lab N23, thí nghiệm C, trung bình 6 seed. Robot: ghép có ngoại hình + bù  
chuyển động camera.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Vòng đời track 56 / 83  

## Slide 66

0 6 · VÒ N G Đ Ờ I T R AC K  

Mặc định là một giả định về cảnh:  
SORT chịu mất 1 khung, DeepSORT 30  

SORT (repo) 1 khung  
min_hits 3 · IoU ≥ 0,3  

Lab AV 10 khung  
n_init 3 · χ² 9,21  

DeepSORT (repo) 30 khung  
n_init 3 · Mahalanobis + ngoại hình; IoU ≥ 0,3 ở tầng dự phòng  

Lab Robot 30 khung  
n_init 3 · IoU ≥ 0,2  

max_age: số khung liên tiếp được phép mất detection; mất thêm khung nữa (> max_age) thì xoá  

abewley/sort sort.py (max_age 1, min_hits 3, iou_threshold 0,3; xoá khi  
time_since_update > max_age) · nwojke/deep_sort tracker.py (max_age 30,  
n_init 3, max_iou_distance 0,7) · tracker.py của lab.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Vòng đời track 57 / 83  

## Slide 67

0 6 · VÒ N G Đ Ờ I T R AC K  

Bạn đã có một tracker kiểu SORT. Phần 07: các  
thiết kế sau xử lý những lỗi khác nhau của nó  

Kalman Cost + gate Gán Vòng đời  
predict, update IoU, Mahalanobis Hungarian n_init, max_age  

03 05 05 06  

Bốn khối này là khung của SORT (2016).  
Câu hỏi tiếp: nó hỏng ở đâu, và ai đã sửa?  

58 / 83  

## Slide 68

Phần 07 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

Tracker hiện 01 Gọi tên lỗi mà ByteTrack, OC-SORT,  
BoT-SORT sửa.  

đại theo kiểu lỗi 02 Giải thích vì sao robot quay làm mất ID.  

Các tracker sau SORT xử lý những lỗi khác nhau của baseline; mỗi lỗi 03 Đọc thang thí nghiệm B của lab và chọn  
có một cái tên. bậc đáng làm.  

C Â U H Ỏ I M Ở ĐẦ U Tracker nào tốt nhất? Hay: tốt nhất cho lỗi nào?  

## Slide 69

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Một cái thang: mỗi bậc sửa một lỗi gọi tên được  
lỗi bậc sửa nó  

luật viết tay không đủ học end-to-end: MOTR, MOTIP · 2022–25  

IoU = 0 khi vật nhỏ, nhanh 3D: CenterPoint, Poly-MOT · 2021–23  

ai cũng giống ai DanceTrack (benchmark lộ ra lỗi) · 2022  

camera quay, cả ảnh trượt BoT-SORT · 2022  

dự đoán trôi khi bị che OC-SORT · 2023  

box điểm thấp bị vứt ByteTrack · 2022  

khuất vài khung → ID mới DeepSORT · 2017  

điểm xuất phát SORT · 2016  

Không phải leo hết. Leo bậc chữa đúng lỗi đang hại bạn.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 59 / 83  

## Slide 70

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Mất detection hai khung là mất tên:  
DeepSORT nhớ lâu hơn, nhớ cả ngoại hình  
t=0 t=1 t=2 t=3 t=4  
#3 #3  

SORT  

mất dấu ✗ xoá track #7: ID mới  

#3 #3  

DeepSORT  

dự đoán còn nhớ (≤ 30) #3: ngoại hình khớp  

260 Hz −45 % max_age 1 → 30  
SORT: KF + IoU + Hungarian (chỉ phần ID switch khi DeepSORT thêm ngoại hình xoá khi mất quá max_age khung (repo  
tracking) SORT, DeepSORT)  

Bewley et al., SORT, ICIP 2016 (arXiv 1602.00763) · Wojke et al., DeepSORT,  
ICIP 2017 (arXiv 1703.07402) · defaults: repo abewley/sort, nwojke/deep_sort  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 60 / 83  

## Slide 71

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Box điểm thấp vẫn là người thật: ByteTrack ghép hai lượt  
score  
1,0  
0,92  
✗ bỏ  
0,85  
#1 #3: chưa có detection khớp 0,18  
0,71  
#2 #3 #4 mới cao ≥ 0,6  

0,5  

0,35  
0,92 0,85 0,35  
0,71 0,18  
thấp ≥ 0,1  

0,0  

Detection điểm cao còn lại mới được sinh track mới.  

Minh hoạ · khung đồ chơi; ngưỡng 0,6 / 0,1, gate lượt 2 chặt hơn và sinh  
track ≥ 0,7 là cách lab Robot cài, không phải luật của paper.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 61 / 83  

## Slide 72

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Khuất lâu, Kalman đi thẳng theo vận  
tốc cũ: OC-SORT chạy lại quãng khuất  
bị che 6 khung  
ORU: khớp lại, vận tốc mới  
xuất hiện lại  

vận tốc còn lệch hướng  

phép đo ảo  

đường thật  

Kalman: thẳng theo vận tốc cũ  

ORU: quay về state cuối, khớp lại dọc quỹ đạo ảo trên đoạn thẳng nối hai lần thấy.  

Cao et al., Observation-Centric SORT, CVPR 2023 (arXiv 2203.14360): "linear  
estimates of motion for prolonged time can be highly inaccurate … accumulation  
of errors during a period of occlusion."  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 62 / 83  

## Slide 73

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Robot quay 0,05 rad: cả ảnh  
trượt, mọi dự đoán rơi khỏi người  
dự đoán (track) 0,42 ✓ số trên box: IoU, gate 0,2  
detection mới  
0,24 ✓  
0,00 ✗ 0,00 ✗  

tốc độ quay 0,50 rad/s bù chuyển động camera (CMC)  

ảnh trượt 30 px/khung · giữ ID 2 / 4  

BoT-SORT-ReID (Aharon et al., arXiv 2206.14651), MOT17 test: MOTA 80,5 ·  
IDF1 80,2 · HOTA 65,0; CMC affine ước lượng từ ảnh. Hình: lab dùng yaw  
odometry, K R K⁻¹, f 600 px, 10 Hz, gate IoU 0,2.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 63 / 83  

## Slide 74

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Ai cũng giống ai, lại nhảy lung tung: liên kết sập  
80,3  

63,2 63,2 63,2  
55,1  

38,3  

MOT17 Dance MOT17 Dance MOT17 Dance  

HOTA DetA AssA  
vector ngoại hình gần như trùng nhau  

DanceTrack: cùng trang phục, chuyển động phức tạp. Cùng OC-SORT: DetA cao  
hơn MOT17, AssA thấp hơn nhiều.  

Sun et al., DanceTrack, CVPR 2022 (arXiv 2111.14690, bản cập nhật có OC-  
SORT), Table 3, test: OC-SORT MOT17 → DanceTrack HOTA 63,2 → 55,1 ·  
DetA 63,2 → 80,3 · AssA 63,2 → 38,3.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 64 / 83  

## Slide 75

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Trong 3D: ghép theo tâm, detector đoán luôn vận tốc  
IoU trong BEV CenterPoint: detection kèm vận tốc  

t−1 t  
#2  

IoU = 0 #1  
tâm cách 2 m: vẫn ghép được #3  

lùi tâm theo − v·dt, ghép greedy với tâm gần nhất  

207,4 FPS 63,8 AMOTA 75,4 · 75,8  
AB3DMOT: 3D Kalman + Hungarian CenterPoint: vận tốc + ghép greedy Poly-MOT · Fast-Poly: mô hình chuyển động  
(KITTI) (nuScenes test) riêng từng loại (AMOTA, nuScenes)  

Minh hoạ · xe máy dài 2 m, 20 m/s, hai lần quét cách 0,1 s: dời đúng 2 m.  

Weng et al., arXiv 1907.03961 · Yin et al., CVPR 2021 · Li et al., Poly-MOT  
arXiv 2307.16675, Fast-Poly arXiv 2403.13443  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 65 / 83  

## Slide 76

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Bậc cuối: học luôn phần liên kết bằng một mạng  
Hôm nay: luật viết tay  

detector Kalman cost + gate Hungarian vòng đời  

MOTR: track query mang danh tính qua các khung  

#1 #2 #1 #2 #3 #1 #2 #3 #1 #2 #3  

query mới  

khung t − 1 khung t khung t+1 khung t+2  

69,6 HOTA 67,7 AMOTA  
MOTIP: dự đoán ID cho detection mới; DanceTrack test Sparse4D v3, camera, nuScenes test; EVA02-L, 8 khung tương lai  

MOTR: ECCV 2022 · MOTIP: CVPR 2025, Table 1 · Sparse4D v3: arXiv  
2311.11722, Table 6 (không khung tương lai: 64,3). Không so thẳng.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 66 / 83  

## Slide 77

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Lab: hai thế giới, hai bậc thắng khác nhau  
Robot · camera, robot hay quay AV · LiDAR, hệ toạ độ cố định  
σR×1 · greedy  
IoU · Hungarian 0,303  
Euclid 2 m 0,579  

+ ByteTrack 0,314 Mahalanobis 0,461  
σa 4 · σR×3 · greedy  
+ ReID 0,317 +0,003 Euclid 2 m 0,580  

Mahalanobis 0,598  
+ CMC 0,430 +0,116  
→ Hungarian 0,597  
+ ReID + CMC 0,435  
→ + ByteTrack 0,626  

Robot: CMC: ID switch 191 → 79. Robot tự quay là lỗi lớn AV: Mahalanobis thua Euclid khi σR×1, thắng khi đã chỉnh.  
nhất. ByteTrack +0,029.  

Lab N23, thí nghiệm B, HOTA, 6 seed. Robot q 0,6 · r 0,03 (mặc định lab r  
0,06). "+ ReID", "+ CMC": hai nhánh từ ByteTrack.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 67 / 83  

## Slide 78

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Đo trước khi tin paper: ORU không  
giúp AV, Re-ID dài hạn cứu Robot  
OC-SORT ORU · NHÁNH AV RE-ID DÀI HẠN · NHÁNH ROBOT  
0,626 0,626  
0,494 0,527  
0,435  

tắt bật ORU tắt 100 khung 300 khung  

HOTA 0,626 → 0,626: bằng nhau đến ba chữ số. IDF1 0,475 → 0,644, số track 86 → 46.  

Lab N23, bonus, HOTA trung bình 6 seed. Re-ID: nhớ đặc trưng track đã xoá,  
trên cấu hình ReID + CMC.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại 68 / 83  

## Slide 79

0 7 · T R AC K E R H I Ệ N ĐẠ I  

Chọn bậc theo lỗi, rồi đo  
01 Mỗi thiết kế xử lý một lỗi khác của baseline kiểu SORT.  

02 Chẩn đoán trước: ID đổi khi quay, sau khi khuất, hay khi score tụt?  

03 Thế giới quyết định bậc thắng: Robot là CMC, AV là chỉnh nhiễu.  

04 Paper là giả thuyết, lab là phép đo.  

"HOTA +0,12" nghĩa là gì? → Phần 08: đo tracking.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Tracker hiện đại Tóm tắt  

## Slide 80

Phần 08 / 09  

S AU P H Ầ N N À Y , B Ạ N C Ó T H Ể  

01 Giải thích mỗi metric phản ánh kiểu lỗi  

Tracker tốt đến đâu, nào.  

và tốt ở chỗ nào?  
02 Giải thích vì sao một lần đổi ID gần như  
không làm MOTA đổi.  

Thấy vật và giữ đúng người là hai việc. Mỗi metric phạt một kiểu lỗi. 03 Chọn metric cho câu hỏi "giữ ID" hay  
"thấy vật".  

C Â U H Ỏ I M Ở ĐẦ U Tracker X có MOTA cao hơn tracker Y. X giữ danh tính tốt hơn không?  

## Slide 81

0 8 · Đ O T R AC K I N G  

Chấm một đội tiếp sức: chạy đủ chặng  
chưa, gậy có đến đúng người không?  
HÌNH DUNG T Ê N T H ẬT  

làn 1  

1 2 3 4 A 1 1 1 1 1 4 4 4 4 4  
làn 2 ✕ ≈ B 2 2 2 2 2 2 2 2  
1 3 4  

Đội tiếp sức Dòng thời gian ID của tracker  

đủ người chạy mỗi chặng mỗi khung, vật được thấy: DetA, MOTA  
gậy đến đúng người box nối đúng track: AssA, IDF1  
chấm cả hai cùng lúc HOTA  

CHỖ ẨN DỤ GÃY · tracker tự đặt ID, không có danh sách đội: metric phải ghép ID với người thật trước khi chấm.  

69 / 83  

## Slide 82

0 8 · Đ O T R AC K I N G  

Tracker sai theo bốn cách, mỗi cách một bộ đếm  

Bỏ sót Track giả Đổi ID Đứt quãng  
miss false track ID switch fragmentation  

A 1 1 1 1 1 1 1 1 1 1 A 1 1 1 1 1 1 1 1 1 1 A 1 1 1 1 1 4 4 4 4 4 A 1 1 1 1 1 1 1 1 1 1  

B 2 2 2 2 2 2 B 2 2 2 2 2 2 2 2 2 2 B 2 2 2 2 2 2 2 2 2 2 B 2 2 2 2 2 2 2 2  

∅ 9 9 9 9 9  

FN +4 FP +5 IDSW +1 FN +2 · Frag +1  
MOTA 0,80 MOTA 0,75 MOTA 0,95 MOTA 0,90  

hàng = một vật thật ô = một khung số = ID tracker gán ô viền đứt = có vật, không ai theo ∅ = track không ứng với vật nào  
Minh hoạ · Ví dụ đồ chơi 2 vật × 10 khung, IoU 0,96. Mọi bộ đếm tính bằng module metric của lab (khớp TrackEval).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 70 / 83  

## Slide 83

0 8 · Đ O T R AC K I N G  

MOTA cộng mọi lỗi vào một rổ: một lần đổi ID chỉ trừ 1  
FN + FP + IDSW  
MOTA = 1 −  
GT  
​  

FP 8,5  

1513,5 FN · bỏ sót  

tổng phạt FN + FP + IDSW = 1595,5 mỗi lượt 60 s (6 seed) IDSW 73,5 = 5 % tổng phạt  

Robot, cấu hình tốt nhất: phạt chủ yếu từ bỏ sót. Đổi ID gần như vô hình với MOTA.  
Nguồn: CLEAR MOT: Bernardin & Stiefelhagen, EURASIP J. Image Video Process. 2008. Số: lab N23, nhánh Robot, cấu hình ReID + CMC, trung bình 6 seed minh hoạ.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 71 / 83  

## Slide 84

0 8 · Đ O T R AC K I N G  

IDF1 ghép ID một lần cho cả chuỗi,  
rồi đếm instance vật-khung đúng ID  
2 IDTP  
IDF1 =  
2 IDTP + IDFP + IDFN  
​  

khung 0 19  
A ID 1  
A 1 1 1 1 1 1 1 1 1 1 4 4 4 4 4 4 4 4 4 4  

B 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 B ID 2  
C 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3  
✕  
C ID 3  
IDTP 50 · IDFN 10 · IDFP 10  
ID 4  
IDF1 = 100 / (100 + 10 + 10) = 0,833  
cùng chuỗi đó: MOTA = 1 − 1/60 = 0,983 mỗi vật thật chỉ ghép với một ID, cho cả chuỗi  

Minh hoạ · Ví dụ đồ chơi 3 vật × 20 khung (GT = 60): A đổi sang ID 4 ở khung 10. Số tính bằng module metric của lab.  
Nguồn: IDF1: Ristani et al., ECCV Workshops 2016 (arXiv 1609.01775).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 72 / 83  

## Slide 85

0 8 · Đ O T R AC K I N G  

HOTA = √(thấy đúng × nối đúng) ở  
từng mức độ khớp, rồi trung bình 19 mức  
1  
HOTAα = ​  
DetAα ⋅ AssAα ​ ​ ​ HOTA = 19 ∑α HOTAα ​ ​ ​  

một ngưỡng α, số minh hoạ  
1 × 1: tracker hoàn hảo  
19 ngưỡng độ khớp α = 0,05 … 0,95  
một box khớp IoU 0,62  

0 1  

là TP ở 12/19 ngưỡng, FN + FP ở 7 ngưỡng còn lại  
HOTAα 0,60  
cạnh hình vuông HOTA = trung bình HOTA trên 19 ngưỡng:  
α  
cùng diện tích box lệch bị phạt dần, không phạt kiểu có / không  
AssAα 0,45 Lab Robot, ReID + CMC (trung bình 19 α):  
DetA 0,596 · AssA 0,319 · HOTA 0,435  
√(DetA · AssA) = 0,436: gần, không đúng bằng HOTA  
DetAα 0,80  
Nguồn: Luiten et al., "HOTA", IJCV 129 (2021), Eq. 17–21; α = 0,05 … 0,95 như TrackEval. Hình vuông: một α, số minh hoạ. Số lab: Robot, ReID + CMC, 6 seed.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 73 / 83  

## Slide 86

0 8 · Đ O T R AC K I N G  

Bật một lỗi, xem metric nào nhúc nhích  
0 5 10 15 19  
MOTA 0,983  
A 1 1 1 1 1 1 1 1 1 1 4 4 4 4 4 4 4 4 4 4  
FN 0 · FP 0 · IDSW 1 trên GT 60  
B 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2  

C 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 IDF1 0,833  
IDTP 50 / 60 khung đúng ID  

A đổi sang ID 4 từ khung k B bị bỏ sót 3 khung  
HOTA 0,913  
Một track giả 6 khung B và C tráo ID từ khung 10 DetA 1,000 · AssA 0,833  

khung k 10  

Giảm nhiều nhất: IDF1 (−0,167). MOTA −0,017 · IDF1 −0,167 · HOTA −0,087.  

Minh hoạ · Đồ chơi: 3 vật × 20 khung, GT = 60, box khớp IoU 0,96. Mọi tổ hợp tính sẵn bằng module metric của lab (khớp TrackEval).  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 74 / 83  

## Slide 87

0 8 · Đ O T R AC K I N G  

Robot: CMC kéo MOTA và HOTA lên cùng  
lúc; khoảng trống còn lại phần lớn là liên kết  
robot quay  
0,846 +0,37  
0,8  

0,722 +0,05  
MOTA 0,672  
0,6  
0,621 +0,19  

IDF1 0,475  
HOTA 0,435  
0,4  

0,2  
IoU greedy Hungarian + ByteTrack + ReID + CMC ReID + CMC oracle  
+ ReID và + CMC: hai nhánh từ ByteTrack, gộp ở ReID + CMC mọi detection đúng, ID thật  

MOTA thấy vật IDF1 giữ ID HOTA cả hai  
oracle: mọi detection đúng của detector (mọi score, bỏ FP), ID theo sự thật; số + so với cấu hình tốt nhất  
Nguồn: Lab N23, nhánh Robot, thang B (normal, q 0,6 · r 0,03), trung bình 6 seed minh hoạ 101–106. Oracle: deck_numbers.py của Coach; chi tiết _research/lab-numbers-extra.md.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 75 / 83  

## Slide 88

0 8 · Đ O T R AC K I N G  

Hay nhầm: "MOTA cao hơn thì tracker tốt hơn"  
n_init 1 · max_age 5 n_init 3 · max_age 30  
mở track ngay, xoá sau 5 khung mất dấu mặc định của lab (ReID + CMC ở thang B)  

MOTA 0,701 ✓ MOTA 0,672  

IDF1 0,422 IDF1 0,475 ✓  

HOTA 0,413 HOTA 0,435 ✓  

IDSW ↓ 103,3 IDSW ↓ 73,5 ✓  

thanh: thang 0–1 · IDSW thang 0–120, ↓ nhỏ hơn là tốt  

Thấy vật không? Giữ đúng người không? Cả hai, cân bằng?  
MOTA, DetA IDF1, AssA HOTA, rồi tách DetA / AssA  

Nguồn: Lab N23, nhánh Robot, thí nghiệm C (ReID + CMC), trung bình 6 seed minh hoạ.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Đo tracking 76 / 83  

## Slide 89

Phần 09 / 09  

S AU P H Ầ N N À Y , B Ạ N B I Ế T  

01 Chọn nhánh AV hay Robot, và lab đi theo  

Lab N23: tự viết tracker, thứ tự nào.  

rồi đo trung thực 02 Điểm nằm ở đâu, và điều gì kéo trần  
xuống 60.  

Ba giờ, một nhịp lặp lại: dự đoán, chạy, giải thích bằng số. 03 Mai (N24) dùng lại gì của hôm nay.  

C Â U H Ỏ I M Ở ĐẦ U Lần đổi ID còn lại của tracker tốt nhất đến từ đâu?  

## Slide 90

09 · LAB + N24  

Ba giờ, một nhịp: dự đoán → chạy → giải thích bằng số  
predict predict predict predict  

0:10 1:20 1:40 2:10 2:15 2:20 2:30  

TODO 1–6 A TODO 7(– C diagnose · D báo cáo  
Kalman, gán, nhiễu Q × R 8) → B vòng đời view tuning, rồi -- verify --rerun  
vòng đời thang liên kết soi lỗi còn lại final  

Seed theo MSSV Dự đoán trước khi chạy Chọn trên tuning  
4 tuning + 4 eval, mỗi người một bộ ≥ 40 ký tự, nêu cơ chế eval chạy đúng một lần  
số  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 77 / 83  

## Slide 91

09 · LAB + N24  

Hai nhánh, cùng một tracker: chọn một,  
làm thêm nhánh kia được cộng điểm  
ẢNH MÔ PHỎNG ẢNH MÔ PHỎNG  

AV · giờ cao điểm Robot · sảnh có cột  
LiDAR, tâm vật trong hệ world; xe buýt dừng 7 s che làn phải. Camera trên robot, box ảnh; robot quay, ảnh trượt.  
[px, py, vx, vy] Mahalanobis 7 TODO [cx, cy, w, h, …] IoU + ReID 8 TODO  
AI20K-AV-SIM · tác giả: anh Mậu Dũng mô phỏng viết riêng cho lab  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 78 / 83  

## Slide 92

09 · LAB + N24  

Một khung chạy theo thứ tự cố định;  
mỗi nhánh cần TODO riêng cho A, B, C  
Predict CMC Gate + gán Update Vòng đời  
TODO 1 TODO 8 · chỉ TODO 3, 4, 6 TODO 2 TODO 5  
Robot  

A · nhiễu B · liên kết C · vòng đời  

AV 1–6 (+7: cột NIS) 1–6 1–6  

Robot 1–6 1–8: ReID, CMC 1–8  

CMC: ảnh khung trước → khung này, x′ ∼ KRK −1 x, chỉ dời tâm box.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 79 / 83  

## Slide 93

09 · LAB + N24  

Một dự đoán đủ điểm, và lúc nào chốt D  

Dự đoán Chốt D Kiểm cuối  
"CMC tăng HOTA nhiều hơn ReID Thử trên tuning tới khi chọn một verify --rerun báo FAIL nếu kết  
vì robot quay đẩy box ra khỏi gate; nhãn; rồi D --final chạy eval đúng quả không tái lập.  
đo HOTA, IDSW trên tuning, một lần.  
normal."  

Dự đoán tốt = cơ chế + metric + điều kiện.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 80 / 83  

## Slide 94

09 · LAB + N24  

Điểm nằm ở cách đo và cách giải  
thích, không ở HOTA cao nhất  
100 ĐIỂM  

30 15 15 30 10  

TODO qua test thí nghiệm A–C thí nghiệm D báo cáo tái lập  

+10 +10 trần 60  
bonus của nhánh: ORU (AV), re-ID dài hạn làm thêm nhánh kia; điểm cuối tối đa 100 số không khớp bản chạy lại, chọn trên eval,  
(Robot) dự đoán ghi sau, sửa tệp given  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 81 / 83  

## Slide 95

09 · LAB + N24  

ID switch còn lại đến từ đâu? Lệnh  
diagnose đếm trước khi bạn đoán  
Robot 46 187 246 479  
ReID + CMC sự kiện  
đổi ngay mất 0,2–2,9 s quay lại sau ≥ 3 s  

AV 19 26 18 63  
σa 4 · σR×3 sự kiện  
đổi ngay mất 0,2–1 s mất > 1 s  

0% 50 % 100 %  
diagnose: tổng sự kiện trên 6 seed · thanh = tỷ trọng trong từng nhánh  

Robot: 347 lúc robot đang quay 51 sự kiện liên quan đến người có ngoại hình giống nhau AV: 60 là xe máy  

28 là cặp xe máy song song 4 sau khi bị che ≥ 50 %  
Nguồn: diagnose: tổng sự kiện trên 6 seed 101–106 (khác CLEAR IDSW: Robot 441, AV 60). Robot: ReID + CMC; AV: σa 4 · σR×3 + ByteTrack. Các nhãn ngữ cảnh chồng lên nhau.  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 82 / 83  

## Slide 96

09 · LAB + N24  

Mai, N24: cùng vòng predict → update, thế giới khó hơn  
HÔM NAY N24  

MÔ HÌNH KF tuyến tính → EKF: radar đo khoảng cách, góc  

CẢM BIẾN một cảm biến → Fusion: camera + radar + LiDAR, một track  

THỜI GIAN đo đúng nhịp → Độ trễ: phép đo đến muộn  

TRUNG THỰC NIS → NEES: sai số trạng thái so với P  

TẦM NHÌN một khung tới → Dự đoán vài giây tới  

AI20K 2027 · GĐ2 Track 4 · VinUniversity Lab + N24 83 / 83
