# Day 25: Kinematics, Motion Planning & Control

- **Ngày học:** 11/12/2026
- **Nguồn:** `K5-Track4-Lec-day10-for-student.pdf`
- **Số trang:** 83

> Văn bản được trích xuất từ PDF và giữ nguyên thứ tự trang. Sơ đồ, hình ảnh hoặc nội dung tương tác có thể không được thể hiện đầy đủ bằng văn bản.

## Slide 1

C A N D I D AT E S BEST  

TRACK 4 · COURSE  

AI for Robotics  
and Autonomous  
Vehicles truck 0.91  

person 0.94  
LECTURE  
DAY  

10 Kinematics, Motion Planning car 0.97  

& Control  

AI20K · AI in Action  

Nguyen Mau Dzung  

## Slide 2

?  
H ÃY S U Y N G H Ĩ . . .  

“Bản đồ vẽ sẵn một đường đổi làn rất mượt.  
Xe chạy theo thì lắc qua lắc lại rồi tạt ra khỏi làn.  
Lỗi ở đường vẽ, hay ở người cầm lái?”  

Giữ câu hỏi này: đường vẽ đẹp trên bản đồ, vì sao xe vẫn không bám nổi?  

## Slide 3

Nội dung bài học  

Động học Lập kế hoạch chuyển động  
01 22 phút · xe và tay máy làm được những chuyển động nào?  
02 30 phút · chọn một đường đi được, an toàn, êm  

Ghép nối và an toàn  
Điều khiển  
03 32 phút · bám đúng đường đã chọn, dù có trễ, nhiễu và giới hạn  
04 18 phút · bộ lập kế hoạch (planner) và bộ điều khiển (controller) chạy cùng  
nhau: nhịp, trễ, ràng buộc  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 3 / 83  

## Slide 4

Đầu ra cuối buổi Từ “xe ở đâu” đến “xe đi thế nào”  

Động học: xe không trượt ngang được, nên đường phải “uốn” Lịch buổi · 120 phút  
1  
theo bán kính quay. Phần Phút  
Mở đầu · xe đổi làn 6  
Lập kế hoạch: chọn đường bằng lưới, cây ngẫu nhiên, hay đa  
2 1 · Động học 22  
thức trong hệ làn.  
2 · Lập kế hoạch chuyển động 30  
Nghỉ 5  
Điều khiển: bẻ lái thế nào để bám đường: PID, pure pursuit,  
3 3 · Điều khiển 32  
Stanley, MPC (sẽ giải nghĩa từng thuật ngữ).  
4 · Ghép nối và an toàn 18  
Tổng kết, chuyển tiếp 7  
4 Chọn: mỗi tình huống, một quy tắc chung để chọn công cụ.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 4 / 83  

## Slide 5

Xe đổi làn: bám đường tốt hay lắc? Cùng đường, đổi ba núm DỰ ĐOÁN TRƯỚC  

↻ Phát lại Bám tốt Lắc Trễ 0,3 s  

Kp 0.12  
Kd 0.12  
trễ (s) 0.00  

max|cte| 0.19 m · RMS 0.08 m · vọt lố 19% · ổn định  

Thuật ngữ  
PID (Proportional – Integral – Derivative) là bộ điều khiển bẻ  
lái theo sai số lệch khỏi đường.  
Kp (hệ số tỉ lệ): lệch 1 m thì bẻ lái bao nhiêu.  
Kd (hệ số đạo hàm): giảm cú bẻ khi xe đang quay về đường  
nhanh.  
Trễ: thời gian từ lúc ra lệnh đến lúc bánh xe thật sự quay.  

đường kế hoạch vết xe thực  

Đoán trước  
Tăng Kp thì xe bám sát hơn, hay bắt đầu lắc? Thêm trễ 0,3 s thì sao?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 5 / 83  

## Slide 6

Hôm nay ta đứng ở đâu trong chuỗi xe tự lái Ba việc nối nhau: đi đâu, đi đường nào, bẻ lái thế nào  

Nhìn Dự đoán Lập kế hoạch Điều khiển  
cảm biến, theo dõi vật người khác sẽ đi đâu (bài trước) đường đi, quỹ đạo · phần 2 vô-lăng, ga, phanh · phần 3  

Phần 1 · Động học Phần 2 · Kế hoạch Phần 3 · Điều khiển  

Xe làm được những chuyển động nào? Chọn một đường đi được, an toàn, êm. Bám đường đã chọn, dù có trễ và nhiễu.  

Nối với bài trước  
Kết quả theo dõi và dự đoán là đầu vào cho bộ lập kế hoạch: nó cho biết xe khác sẽ chiếm chỗ nào, lúc nào.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 6 / 83  

## Slide 7

01  
PHẦN 1  

Động học  
22 phút · xe và tay máy làm được những chuyển động nào?  

## Slide 8

Bậc tự do: cần bao nhiêu con số? DOF = số biến độc lập mô tả tư thế  

θ  

q2  
y  

q1  
x  

Tay máy 2 khớp Xe trên mặt phẳng Drone  

2 3 6  
hai góc khớp (q1, q2) (x, y, θ): nhưng chỉ có 2 núm, ga và lái 3 vị trí + 3 góc nghiêng  

Điểm cần nhớ  
Xe có nhiều tư thế hơn số núm điều khiển. Đó là gốc của mọi rắc rối khi đỗ xe.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 8 / 83  

## Slide 9

Động học thuận (FK) Biết góc khớp, tìm vị trí đầu tay  

q1 (độ) 40  
q2 (độ) 60  

x = l1·cos q1 + l2·cos(q1+q2)  
= 1.2·cos 40° + 0.9·cos 100°  
x = 0.763 m  
y = l1·sin q1 + l2·sin(q1+q2) = 1.658 m  

Ẩn dụ  
Cánh tay của bạn: vai xoay một góc, khuỷu  
xoay một góc, bàn tay ở một chỗ duy nhất.  

kéo hai thanh trượt, hoặc kéo trực tiếp khớp trên hình  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 9 / 83  

## Slide 10

Động học nghịch (IK) Biết chỗ cần với tới, tìm góc khớp KÉO THỬ  

mục tiêu (1.00; 1.10)  
khuỷu lên: q1 = 10°, q2 = 91°  
khuỷu xuống: q1 = 85°, q2 = -91°  

Hai nghiệm  
Khuỷu lên (xanh) hoặc khuỷu xuống (cam):  
cùng một đầu tay, hai tư thế.  

Ngoài tầm  
Mục tiêu xa hơn l1 + l2 hoặc gần hơn |l1 − l2|:  
không có nghiệm.  

kéo chấm đỏ (mục tiêu) · vòng nhạt là vùng với tới được  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 10 / 83  

## Slide 11

Đoán trước: IK có mấy nghiệm? Mục tiêu nằm trong tầm với DỰ ĐOÁN TRƯỚC  

Tay 2 khớp, mục tiêu nằm giữa vùng với tới (không sát biên). Có bao nhiêu cấu  
hình khớp đưa đầu tay tới đó?  

A · Đúng 1  

B · 2 (khuỷu lên, khuỷu xuống)  

C · Vô số  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 11 / 83  

## Slide 12

Không gian khớp và không gian Cartesian Thẳng ở đây, cong ở kia  

không gian Cartesian (x, y) · chỗ tay đi qua không gian khớp (q1, q2) · nhiệm vụ của động cơ  

Nội suy thẳng trong: Cartesian khớp tiến độ  
đường tay: thẳng 1.82 m vs cong 1.95 m · đường khớp: cong 1.59 vs thẳng 1.28 rad  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 12 / 83  

## Slide 13

Xe không trượt ngang được Ba con số tư thế, hai núm điều khiển  

đi thẳng sang bên:  
cấm  
Ẩn dụ Xe như chiếc xe đẩy hàng siêu thị: đẩy tới, đẩy lùi, bẻ  

hướng. Không đẩy ngang được.  

1 Tới/lùi được, rẽ được.  

2 Trượt ngang tức thời: không.  

3 Gọi là ràng buộc nonholonomic.  

phải đi vòng, uốn cung  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 13 / 83  

## Slide 14

Mô hình xe đạp (bicycle) Bán kính quay R = L / tan δ  

góc lái δ (độ) 15  
chiều dài cơ sở L (m) 2.7  

Chạy / dừng Về gốc  

R = L / tan δ = 2.7 / tan 15.0° = 10.08 m  
tốc độ quay ở 4 m/s: 22.7 °/s  
R nhỏ nhất (δ = 35°): 3.86 m  

Đọc hình  
Bánh sau đi trên vòng tròn quanh điểm đỏ. Lái  
càng gắt, vòng càng nhỏ.  

xe nhìn từ trên xuống · chấm đỏ: tâm quay  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 14 / 83  

## Slide 15

Đoán trước: xe quay vòng bao lớn? Tính nhẩm hoặc dùng máy tính DỰ ĐOÁN TRƯỚC  

Xe có L = 2,7 m. Bẻ lái δ = 15° và giữ nguyên. Bánh sau vạch vòng bán kính R  
bằng bao nhiêu?  

A · khoảng 2,7 m  

B · khoảng 10 m  

C · khoảng 40 m  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 15 / 83  

## Slide 16

Dịch xe sang bên 3 m bằng cách nào? Xe không đi ngang được THỬ TỰ LÁI  

góc lái (độ) 0  

Giữ để tiến Giữ để lùi  

Phát demo Về gốc  

y = 0.0 m (cần ≈ −3) · đổi chiều đi 0 lần  

Thử 30 giây  
Bạn cần mấy lần đổi chiều lái và chiều đi?  

xanh dương nhạt: chỗ đỗ cần tới · vệt xanh lá: đường xe đã đi  

Ý chính  
Xe chỉ chạy theo hướng mũi xe, nên phải uốn: đánh lái một cung về phía chỗ đỗ,  
rồi một cung bằng nhau về phía ngược lại. Hai cung ngược chiều bù nhau: xe  
dịch được 3 m sang bên và quay về hướng ban đầu.  
Số liệu cho xe này (bán kính quay nhỏ nhất R = 4,4 m, dịch D = 3 m): mỗi cung quay ≈ 49°, tổng quãng đường ≈  
7,5 m. Công thức cho mỗi cung: cos θ = 1 − D / 2R.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 16 / 83  

## Slide 17

Cùng yêu cầu dịch ngang, hai robot làm khác nhau Robot quay tại chỗ chỉ cần 3 động tác; xe 4 bán…  

quãng đường 3.0 m · quay tại chỗ 2 lần · 3 động tác quãng đường 7.5 m (2.5 lần) · 2 cung/đoạn · phải lùi  

Đọc hình  
Trái: robot bánh vi sai quay tại chỗ 90°, chạy thẳng, rồi quay lại: 3 động tác. Phải: xe 4 bánh không quay tại chỗ được, nên đi hai  
cung ngược chiều, dài hơn và nhiều lần đổi hướng. Ô xám là vị trí xuất phát, ô xanh nhạt là đích.  

dịch ngang (m) 3 Chạy lại  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 17 / 83  

## Slide 18

Bốn mô hình chuyển động, cùng một yêu cầu Đi từ chỗ xuất phát tới chỗ đích, giữ hướng ban đầu  

Chất điểm Bánh vi sai Bicycle động học Bicycle động lực  
Chỉ có vị trí (x, y). Đi thẳng tới đích, không Quay tại chỗ về phía đích, chạy thẳng, rồi Không quay tại chỗ được: đi hai cung ngược Thêm lực của lốp: cùng lệnh lái, xe có thể  
có hướng, không có bánh xe. quay lại hướng ban đầu. chiều, góc lái bị giới hạn. trượt và lệch khỏi đích.  

Điểm cần nhớ  
Càng sang phải, mô hình càng sát xe thật nhưng càng nhiều thông số và tốn tính toán. Bảng ở slide sau so sánh từng tiêu chí.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 18 / 83  

## Slide 19

So sánh các mô hình chuyển động Quy tắc chung, không phải luật  

Tiêu chí Chất điểm Bánh vi sai Bicycle động học Bicycle động lực  

Trượt ngang tức thời được không không không (nhưng lốp trượt dần)  
Quay tại chỗ có có không, có R nhỏ nhất không  
Có ràng buộc góc lái không không có có  
Cần thông số lốp, khối lượng không không không có  
Chi phí tính rất nhỏ nhỏ nhỏ lớn hơn  
Hợp tốc độ cao, cua gắt không không thường kém dần tốt hơn  
Hay gặp ở ước lượng thô, dự đoán robot kho, hút bụi bãi đỗ, lập kế hoạch điều khiển tốc độ cao  

Đây là quy tắc chung hay gặp trong thực tiễn; bảng tự tổng hợp cho bài giảng, không phải số liệu của một hãng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 19 / 83  

## Slide 20

Chọn mô hình nào cho xe tự lái? Nếu… thì…  

Robot bánh vi sai, quay tại chỗ được → Unicycle: quay rồi tiến, đơn giản  

Xe 4 bánh, tốc độ thấp (bãi đỗ, giao hàng) → Bicycle động học: đủ và rẻ  

Xe chạy nhanh, cua gắt, đường trơn → Bicycle động lực (có trượt lốp) hoặc mô hình học  

Tay máy cố định, đặt vật → FK/IK + lập kế hoạch trong không gian khớp  

Quy tắc chung để bắt đầu. Luôn kiểm bằng dữ liệu chạy thật của xe bạn.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 20 / 83  

## Slide 21

Chọn cho tình huống này Đỗ xe song song, 1,5 m/s CHỌN MÔ HÌNH  

Taxi tự lái đỗ song song, 1,5 m/s. Bộ lập kế hoạch dùng mô hình chuyển động nào?  
Hỏi thêm  
A · Chất điểm: chỉ cần vị trí Cùng xe, chạy 20 m/s qua khúc cua. Đáp  
án có đổi không, vì sao?  
B · Bánh vi sai: xe quay tại chỗ  

C · Bicycle động học với giới hạn góc lái  

D · Mô hình động lực có đường cong lốp  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 21 / 83  

## Slide 22

Tóm tắt phần 1  

1 FK luôn một đáp án; IK có thể nhiều nghiệm hoặc không nghiệm.  

2 Thẳng trong không gian khớp thì cong trong không gian Cartesian, và ngược lại.  

3 Xe có R = L / tan δ: không trượt ngang, phải uốn cung để dịch sang bên.  

Cầu nối sang phần 2  
Kế hoạch tốt phải là đường xe làm được, không chỉ đường ngắn nhất.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 22 / 83  

## Slide 23

02  
PHẦN 2  

Lập kế hoạch chuyển động  
30 phút · chọn một đường đi được, an toàn, êm  

## Slide 24

Ba tầng của lập kế hoạch Ví dụ: xe đổi làn  

Tầng 1 Tầng 2 Tầng 3  

Lộ trình Hành vi Quỹ đạo  
Đi qua những đường nào để tới nhà Bây giờ nên làm gì: bám làn, đổi làn Đường cong cụ thể trong 5 đến 8  
ga? trái, nhường? giây tới, theo thời gian.  
vài km · vài giây tính quyết định rời rạc hay tính lại mỗi 0,1 giây  

Ẩn dụ  
Lộ trình là “đi từ nhà tới trường”. Hành vi là “giờ rẽ trái”. Quỹ đạo là “vặn vô-lăng thế nào cho êm”.  

Mở đầu của bài  
Các công cụ hôm nay (A*, RRT, đa thức) chủ yếu nằm ở tầng 3, đôi khi cả tầng 1.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 24 / 83  

## Slide 25

Không gian cấu hình Configuration space: vật cản biến thành vùng cấm KÉO VÀ BẤM  

không gian thật · kéo đầu tay · tròn xám là vật cản không gian cấu hình (q1, q2) · bấm để đặt đích  

Tìm đường trong (q1, q2) Đặt lại chấm xanh lá = tay hiện tại · chấm cam = đích  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 25 / 83  

## Slide 26

Dijkstra và A*: cùng một vòng lặp Chỉ khác nhau ở con số dùng để xếp hạng các ô  

Vòng lặp chung Hai thuật toán khác nhau ở đâu?  

1 Lấy ra khỏi hàng đợi ưu tiên ô có số nhỏ nhất. Dijkstra  

Số xếp hạng = g, quãng đường đã đi. Không biết đích ở đâu  
Nếu là đích G: dừng, lần ngược theo ô cha để ra  
2 nên toả đều mọi hướng như vết dầu loang; chắc chắn ra  
đường đi. đường ngắn nhất.  

Nếu chưa: xét các ô kề, tính quãng đường g mới  
3 A*  
(số bước từ S).  
Số xếp hạng = f = g + h. Thêm h: ước lượng còn bao xa tới G  
Ô nào tới được rẻ hơn thì ghi nhớ ô cha, đưa vào (thường là khoảng cách chim bay). Ô hướng về đích được  
4  
hàng đợi, rồi lặp. xét trước, ít ô phải duyệt hơn.  

Hàng đợi ưu tiên (priority queue): danh sách luôn trả ra phần tử có số nhỏ nhất trước, như  
hàng chờ có ưu tiên. Tham lam (greedy): chỉ dùng h. Nhanh nhưng có thể ra đường  
dài. Nếu h = 0, A* chính là Dijkstra.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 26 / 83  

## Slide 27

Ví dụ ba ô: A* chọn ô nào trước? Lưới 4 hướng, mỗi bước đi dài 1  

Dijkstra  
g=1  
h=7 Cả ba ô đều có g = 1: hoà. Phải mở cả ba, kể cả hai  
f=8 ô quay lưng với đích.  

g=1  
S h=5 G A*  

f=6 f = 6 so với 8 và 8: mở ngay ô bên phải (viền xanh  
lá). Hai ô còn lại chờ trong hàng đợi.  
g=1  
h=7  
f=8 Điều kiện để vẫn ngắn nhất  
h không bao giờ ước quá khoảng cách thật  
S: xuất phát G: đích g đã đi · h ước còn lại · f = g + h (gọi là admissible). Khoảng cách chim bay luôn  
thoả điều kiện này.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 27 / 83  

## Slide 28

Dijkstra và A*: khác nhau ở một con số h Vẽ tường, kéo S và G, rồi so số ô phải duyệt KÉO THỬ  

Dijkstra A* Tham lam  

8 hướng 4 hướng  

Chạy từng bước Xoá tường  

Tường chữ U Mê cung Trống  

Dijkstra: 486 ô duyệt · đường 28.1  
A*: 305 ô duyệt · đường 28.1  
Tham lam: 116 ô duyệt · đường 31.7  
ô đã duyệt đường tìm được  

kéo chuột để vẽ hoặc xoá tường · kéo ô S (xanh) và G (đỏ)  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 28 / 83  

## Slide 29

Đoán trước: A* so với Dijkstra Cùng lưới, cùng S và G DỰ ĐOÁN TRƯỚC  

Trên cùng một lưới, A* (h = khoảng cách chim bay) so với Dijkstra thì sao?  

A · Duyệt số ô bằng nhau, vì cùng ra đường ngắn nhất  

B · Duyệt ít ô hơn và vẫn ra đường ngắn nhất  

C · Duyệt ít hơn nhưng đường dài hơn  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 29 / 83  

## Slide 30

Hybrid A*: A* biết xe có hướng “Hybrid” = lai giữa lưới và cung thật của xe · phát triển 2007  

góc lái tối đa (độ) 28  

Cho lùi Chỉ tiến  

Chỉ Hybrid A* So với A* lưới  

Tìm được: 6152 nút mở · 367 ms  
chiều dài 47 · đổi chiều (tiến/lùi) 1 lần  

Ý chính  
Trạng thái là (x, y, hướng); mỗi bước là một  
cung xe thật đi được.  

bãi đỗ nhìn từ trên · xám là xe đỗ · xanh dương: các cung đã thử  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 30 / 83  

## Slide 31

RRT: cây mọc ngẫu nhiên Rapidly-exploring Random Tree (1998) · RRT*: bản tự cải thiện đường  
CHO CÂY MỌC  
(2011)  

Mọc / dừng Cây mới  

RRT RRT*  

Khe hẹp Cột rải rác  

bước mọc (m) 3  
thiên về đích (%) 8  

lần thử 42 · nút 33  
chưa tìm thấy đường  

Ẩn dụ  
Thả hạt giống khắp nơi, cây mọc nối vào  
cành gần nhất không vướng.  

bấm vào chỗ trống để thêm vật cản, bấm vào vật cản để xoá  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 31 / 83  

## Slide 32

Đoán trước: chạy RRT hai lần Cùng bản đồ, hai hạt giống ngẫu nhiên khác nhau DỰ ĐOÁN TRƯỚC  

Chạy RRT hai lần trên cùng bản đồ, cùng S và G, hai hạt giống ngẫu nhiên (seed)  
Hệ quả cho xe tự lái  
khác nhau. Kết quả?  
Mỗi chu kỳ tính phải ra kết quả đúng giờ. Thuật  
A · Hai đường giống hệt nhau toán “có thể” mất lâu là điểm yếu cần thận trọng.  

B · Hai đường khác nhau, đều hợp lệ nhưng thường gấp khúc, không ngắn nhất  

C · Một trong hai lần sẽ không bao giờ tìm ra  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 32 / 83  

## Slide 33

Hệ toạ độ làn Frenet Đo theo làn: s dọc làn, d lệch ngang, thay cho toạ độ (x, y) KÉO XE  

xe ta: s = 28.0 m  
d = -1.75 m (lệch phải)  
đo dọc đường: 137 m  

Ẩn dụ Bạn không nói “tôi ở toạ độ (412, 87)”,  

mà “còn 200 m, đang lệch phải nửa làn”.  

Lợi ích  
Đường cong biến thành đường thẳng: đổi  
làn chỉ là đổi d.  
toạ độ thế giới (x, y)  

cùng cảnh, duỗi thẳng theo làn: s dọc làn, d lệch ngang  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 33 / 83  

## Slide 34

Đổi làn bằng đa thức bậc 5 Quintic: độ lệch d(t) êm, đầu và cuối đứng yên  

↻ Phát lại  

đường đổi làn vẽ lại trên đường cong thật  

thời gian đổi làn T (s) 4  
độ lệch D (m) 3.5  
giới hạn jerk (m/s³) 3  

jerk lớn nhất 3.28 m/s³ (công thức 60·D/T³ = 3.28)  
gia tốc ngang lớn nhất 1.26 m/s² · vượt giới hạn  

Jerk (độ giật) là tốc độ đổi của gia tốc, đơn vị m/s³. Jerk lớn thì người ngồi xe  
thấy bị giật.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 34 / 83  

## Slide 35

Đoán trước: đổi làn nhanh gấp đôi Jerk là độ giật DỰ ĐOÁN TRƯỚC  

Đổi làn 3,5 m trong T = 4 s có jerk lớn nhất ≈ 3,3 m/s³. Rút còn T = 2 s thì jerk lớn  
nhất khoảng?  

A · gấp 2 lần (≈ 6,6)  

B · gấp 4 lần (≈ 13)  

C · gấp 8 lần (≈ 26)  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 35 / 83  

## Slide 36

Hàm chi phí: chọn một trong nhiều ứng viên Xe tải chậm chắn làn, xe nhanh ở làn trái  

cần êm (jerk) 1  
cần nhanh (thời gian) 1.5  
cần xa xe khác 1  
ít đổi làn 1  

Chọn: phải · T=3.5s · 15 m/s  
jerk 4.9 m/s³ · khoảng cách tối thiểu 0.3 m  
6 / 13 ứng viên bị loại vì va chạm  
ứng viên: xanh lá = tốt nhất · đỏ nhạt = va chạm · xám = còn lại  
Hàm chi phí (cost function): cộng điểm phạt cho từng ứng viên (giật,  
chậm, gần xe khác, đổi làn). Chọn ứng viên ít điểm phạt nhất.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 36 / 83  

## Slide 37

Tổng hợp: có đổi làn được không? Kéo xe làn trái và độ bất định THÍ NGHIỆM 1 PHÚT  

↻ Phát lại  

vị trí xe làn trái so với ta (m) -30  
Quyết định: đổi làn trái · khoảng cách tối thiểu 0.4 m ·  
tốc độ xe làn trái (m/s) 18 jerk lớn nhất 3.3 m/s³  
độ bất định dự đoán (m mỗi giây) 0  
Đoán trước  
Xe làn trái ở đâu thì ta bị chặn? Bất định tăng thì sao?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 37 / 83  

## Slide 38

So sánh các bộ lập kế hoạch Cùng tiêu chí · quy tắc chung  

Cần dữ liệu  
Phương pháp Tính toán Ràng buộc xe Kiểm chứng Hay dùng ở  
học  
A*, Dijkstra (1968, 1959) nhỏ không không (đường gấp tốt lộ trình, robot kho  
khúc)  
Hybrid A* (2007) vừa không có (hướng, bán kính) tốt bãi đỗ, khu vực hẹp  
RRT (1998), RRT* (2011) vừa, không không cần làm mượt khó (ngẫu tay máy, không gian nhiều  
đều nhiên) chiều  
Đa thức / lattice Frenet nhỏ không có (jerk, gia tốc) tốt cao tốc, đổi làn  
Tối ưu hoá / MPC lớn hơn không có, chính xác khá quỹ đạo ngắn, nhiều ràng  
buộc  
Planner học được GPU, cố định cần nhiều học ngầm khó đô thị, nhiều tương tác  

Quy tắc chung hay gặp trong thực tiễn, không phải luật. Bảng tự tổng hợp cho bài giảng; năm là năm công bố gốc.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 38 / 83  

## Slide 39

Cùng một tình huống, ba bộ lập kế hoạch Xe tải chắn làn giữa đường  

A* trên lưới 1 m  
dài 117 m · tính: 421 ô duyệt  
góc ngoặt lớn nhất 45° · R nhỏ nhất 1.5 m  
RRT* (1800 lần mọc, seed 3)  
dài 115 m · tính: 1518 nút · 154 ms  
góc ngoặt lớn nhất 4° · R nhỏ nhất 54.4 m  
Frenet: đa thức bậc 5 (T = 3.5 s)  
dài 115 m · tính: 6 ứng viên  
góc ngoặt lớn nhất 1° · R nhỏ nhất 88.1 m  

Đổi seed RRT* Xe thật cần bán kính cong ≥ 4,4 m.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 39 / 83  

## Slide 40

Nên dùng cái nào cho xe tự lái? Nếu… thì…  

Bãi đỗ, tốc độ thấp, vật cản cố định → Hybrid A* rồi làm mượt đường  

Cao tốc, bám làn, đổi làn → Frenet: đa thức/lattice + hàm chi phí  

Không gian nhiều chiều (tay máy) → RRT/RRT* hoặc PRM  

Cần tối ưu êm, nhiều ràng buộc, đường ngắn → Tối ưu hoá / MPC trên quỹ đạo  

Đô thị đông, nhiều tương tác → Học được đề xuất + lớp kiểm chứng cổ điển  

Quy tắc chung để bắt đầu, không phải luật. Hệ thật thường ghép nhiều bộ.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 40 / 83  

## Slide 41

Chọn cho tình huống này Xe tải đỗ chắn làn CHỌN BỘ LẬP KẾ HOẠCH  

Đường 2 làn một chiều, xe tải đỗ chắn làn ta, làn bên cạnh còn trống. Xe 12 m/s. Chọn bộ lập kế  
Hỏi thêm  
hoạch nào?  
Làn bên cạnh có xe đang tới nhanh.  
A · A* trên lưới 1 m rồi bám Bộ nào cần thêm đầu vào gì từ phần  
theo dõi và dự đoán?  
B · Ứng viên đổi làn đa thức trong hệ Frenet, chấm bằng hàm chi phí  

C · RRT* chạy 10 ms mỗi chu kỳ  

D · Hybrid A* của bãi đỗ  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 41 / 83  

## Slide 42

Tóm tắt phần 2  

1 Lập kế hoạch = tìm đường trong không gian cấu hình, vật cản thành vùng cấm.  

2 A* nhanh vì có h; Hybrid A* thêm hướng; RRT mọc ngẫu nhiên; Frenet đổi làn bằng đa thức.  

3 Chọn bằng quy tắc chung: cấu trúc làn, tốc độ, chật hay thoáng; kiểm lại bằng chạy thử.  

Cầu nối sang phần 3  
Có quỹ đạo đẹp rồi. Ai bẻ lái cho xe bám đúng quỹ đạo đó?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 42 / 83  

## Slide 43

AVSim · Đổi làn bằng đa thức bậc 5 Quỹ đạo mượt, giới hạn gia tốc ngang và jerk  

100 ms  
79 km/h Latency  

0.0 / 13.0 s  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 43 / 83  

## Slide 44

NGHỈ 5 PHÚT  

05:00  
Bắt đầu Đặt lại  

Câu hỏi để mang theo khi nghỉ  
1. Xe tải đỗ chắn làn: bạn chọn Frenet hay Hybrid A*, vì sao?  
2. Nếu đổi làn gấp đôi nhanh, xe giật mạnh gấp mấy lần?  
3. Một xe bám đường bằng PID bắt đầu lắc khi chạy nhanh hơn: bạn kiểm tra điều gì trước?  

## Slide 45

03  
PHẦN 3  

Điều khiển  
32 phút · bám đúng đường đã chọn, dù có trễ, nhiễu và giới hạn  

## Slide 46

Vòng điều khiển kín Nhìn, so, sửa, lặp lại  

sai số  

Đường muốn đi Bộ điều khiển Xe Vị trí thật  
(kế hoạch)  
− tay người lái vô-lăng, ga, phanh (kết quả, xanh lá)  

Cảm biến: mắt (đo, cam)  

Ẩn dụ Bạn lái xe: mắt nhìn làn, thấy lệch thì tay bẻ vô-lăng. Lặp lại hàng chục lần mỗi giây.  

Thuật ngữ  
Bộ điều khiển (controller): phần mềm tính góc lái, ga, phanh. Sai số (error): đường mong muốn trừ vị trí đo được. Bộ điều khiển luôn  
cố làm sai số về 0.  

Ba màu dùng xuyên suốt  
xanh dương = dự đoán / kế hoạch · cam = đo từ cảm biến · xanh lá = ước lượng / kết quả thực  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 46 / 83  

## Slide 47

Đo độ lệch: CTE và sai số hướng Kéo xe ra khỏi đường KÉO XE  

hướng xe (độ) 20  

CTE = 2.50 m (xe lệch trái)  
sai số hướng = 20°  
cam: đo · xanh dương: hướng đường · xanh lá: hướng  
xe  

Hai con số cho bộ điều khiển  
CTE (cross-track error, sai số ngang): lệch  
ngang bao nhiêu mét. Sai số hướng: xe quay  
lệch đường bao nhiêu độ.  

kéo xe · vạch cam là khoảng cách ngắn nhất tới đường  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 47 / 83  

## Slide 48

PID = chỉnh vòi nước ấm Proportional (tỉ lệ, hiện tại) · Integral (tích phân, quá khứ) · Derivative (đạo hàm, xu hướng)  

P · hiện tại  

Nước đang lạnh nhiều? Vặn mạnh theo độ lạnh  
hôm nay.  

I · quá khứ  

Lạnh hoài chưa hết? Cộng dồn thêm, vặn thêm  
nữa.  

D · xu hướng  

Nước đang nóng lên nhanh? Nhả bớt trước khi  
quá nóng. Kp, Ki, Kd là ba hệ số khuếch đại (gain) nhân với P, I, D: hệ số càng lớn thì phần đó phản ứng càng  
mạnh.  
Kp 1 Ki 0.3  
Kd 0.5  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 48 / 83  

## Slide 49

PID: xe bám đường Kp, Ki, Kd là hệ số của P, I, D · sai số ngang là CTE CHỈNH NÚM  

↻ Phát lại Chỉ P PD Kp quá lớn Kp lớn, Kd lớn  

Kp 0.12  
Ki 0  
Kd 0.12  
tốc độ (m/s) 8  

max|cte| 2.00 m · RMS 0.62 m · vọt lố 32% · ổn  
định  

Góc lái = Kp·CTE + Ki·(tổng CTE theo thời gian) + Kd·(tốc độ đổi của  
CTE).  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 49 / 83  

## Slide 50

Đoán trước: chỉ có P Kd = 0, Ki = 0 DỰ ĐOÁN TRƯỚC  

Xe lệch 2 m, chỉ dùng P (Kd = 0). Sau khi về tới tim đường, xe sẽ…  

A · Dừng lại ngay tại tim đường  

B · Lao qua rồi dao động qua lại, hầu như không tắt  

C · Lệch dần sang một phía rồi cố định  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 50 / 83  

## Slide 51

I: xoá lệch kéo dài Vô-lăng bị lệch 0,05 rad  

↻ Phát lại PD, không I PD + I I quá lớn  

Ki 0  
lệch vô-lăng (rad) 0.05  

max|cte| 0.42 m · RMS 0.40 m · vọt lố 0% · ổn  
định  

Ẩn dụ  
Vòi nước luôn hơi lạnh dù bạn vặn đúng: I nhớ lỗi  
tích tụ nên tự vặn thêm.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 51 / 83  

## Slide 52

D: hãm lại, nhưng ghét nhiễu Cảm biến nhiễu thì sao?  

↻ Phát lại Sạch, Kd vừa Nhiễu, Kd vừa Nhiễu, Kd lớn  

Kd 0.12  
nhiễu cảm biến (m) 0  

max|cte| 1.00 m · RMS 0.21 m · vọt lố 0% · ổn  
định  

Vì sao  
D lấy độ dốc của số đo. Nhiễu làm độ dốc nhảy  
loạn; phải lọc trước khi dùng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 52 / 83  

## Slide 53

Cùng đường, cùng xe: bốn tình huống Lý tưởng, Kp lớn, trễ, bão hoà  

↻ Phát lại  

max|cte| 2.00 m · RMS 0.94 m · vọt lố 75% · ổn định max|cte| 9.70 m · RMS 5.63 m · vọt lố 457% · mất ổn định / dao động mạnh  

max|cte| 6.16 m · RMS 3.00 m · vọt lố 308% · ổn định max|cte| 11.92 m · RMS 6.78 m · vọt lố 596% · mất ổn định / dao động mạnh  
Kp (A, C, D) 0.12 Kd (A, C, D) 0.12  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 53 / 83  

## Slide 54

Pure pursuit: đuổi theo điểm phía trước Ld là khoảng nhìn xa (lookahead distance)  

khoảng nhìn xa Ld (m) 8  
↻ Phát lại  
tốc độ (m/s) 8  

max|cte| 0.62 m · RMS 0.32 m · vọt lố 123% · ổn  
định  

Ẩn dụ Mắt nhìn một cột mốc phía trước rồi bẻ lái  

hướng về nó. Nhìn quá gần thì giật, quá xa thì cắt  
cua.  

Công thức  
δ = atan(2L·sin α / Ld)  
δ góc lái · L chiều dài cơ sở · α góc giữa hướng xe và  
hướng tới điểm đuổi · Ld khoảng cách tới điểm đó  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 54 / 83  

## Slide 55

Đoán trước: Ld quá dài Khúc cua gắt 90° DỰ ĐOÁN TRƯỚC  

Pure pursuit đang bám tốt khúc cua gắt. Bạn tăng Ld từ 6 m lên 20 m. Điều gì xảy  
Thực tiễn  
ra?  
Nhiều bản cài đặt đặt Ld = hệ số × tốc độ, có chặn  
A · Bám sát hơn, vì nhìn xa hơn dưới và chặn trên.  

B · Mượt hơn nhưng cắt cua, lệch ra khỏi tim đường ở góc  

C · Không đổi gì, Ld chỉ ảnh hưởng tốc độ  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 55 / 83  

## Slide 56

Stanley: bánh trước tự sửa hướng DARPA Grand Challenge 2005  

hệ số k 1.5  
↻ Phát lại  
tốc độ (m/s) 8  

max|cte| 0.50 m · RMS 0.17 m · vọt lố 4% · ổn  
định  

δ = θe + atan(k·e / v)  
θe e k  
sai số hướng lệch ngang của hệ số chỉnh (lớn  
bánh trước thì sửa lệch ngang  
mạnh)  

v  
tốc độ xe  

Stanley là xe thắng DARPA Grand Challenge 2005 (Stanford).  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 56 / 83  

## Slide 57

Feedforward và feedback Biết trước khúc cua thì bẻ trước  

↻ Phát lại  

max|cte| 1.51 m · RMS 0.76 m · vọt lố 301% · ổn định max|cte| 0.50 m · RMS 0.15 m · vọt lố 11% · ổn định  

Feedback (phản hồi) Feedforward (đón đầu)  
Đợi lệch rồi mới sửa. Luôn chậm một nhịp ở khúc cua. Biết độ cong đường, bẻ sẵn góc δ = atan(L·κ); phản hồi chỉ sửa  
phần dư.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 57 / 83  

## Slide 58

MPC = nhìn trước vài giây khi lái Model Predictive Control: điều khiển dự báo theo mô hình  

1 2 3  
Thử trong đầu Chấm điểm Chọn, rồi lặp  

“Nếu bẻ lái thế này 2 giây, xe sẽ đi Lệch đường, giật, vượt giới hạn: mỗi Chọn cách tốt nhất, chỉ dùng bước  
đâu?” (dùng mô hình xe) cách bẻ lái được một điểm chi phí. đầu, rồi tính lại sau 0,1 giây.  

Ẩn dụ Lái xe vào cua: mắt quét 2 đến 3 giây phía trước, hình dung vài đường đi, chọn đường êm nhất, rồi chỉnh liên tục.  

Điểm mạnh  
Biết trước ràng buộc (góc lái tối đa), biết cả độ trễ. Điểm yếu: tốn tính toán, cần mô hình tốt.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 58 / 83  

## Slide 59

MPC chạy thử: các quỹ đạo ứng viên Xanh dương là dự đoán, xanh lá là chọn  

nhìn trước H (s) 1.8  
giới hạn góc lái (độ) 25  
phạt đánh lái 4  

chỉ dùng bước đầu của ứng viên #1, rồi tính lại ·  
lệnh lái -2.9°  
cả hành trình: max|cte| 1.50 m · RMS 0.59 m  

xanh dương: ứng viên · đỏ: ra khỏi làn · xanh lá đậm: được chọn  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 59 / 83  

## Slide 60

So sánh các bộ điều khiển bám đường Cùng tiêu chí · quy tắc chung  

Bộ điều khiển Tính toán Cần mô hình xe Ràng buộc Chịu trễ Hay dùng ở  

PID rất nhỏ không không kém tốc độ, một biến đơn  
Pure pursuit rất nhỏ hình học không khá đường mượt, tốc độ thấp  
Stanley rất nhỏ hình học không trung bình bám làn, ổn định tốt  
MPC lớn hơn cần mô hình tốt có, trực tiếp tốt (biết trễ) nhiều ràng buộc, tốc độ cao  
Điều khiển học được GPU, cố định học ngầm khó đảm bảo tuỳ dữ liệu phần bổ trợ, nghiên cứu  

Quy tắc chung, đo trên widget của bài này; không phải số liệu của một hãng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 60 / 83  

## Slide 61

Cùng đường, bốn bộ điều khiển Đổi tốc độ và độ trễ THÍ NGHIỆM 2 PHÚT  

↻ Phát lại  

max|cte| 1.00 m · RMS 0.52 m · vọt lố 63% · ổn định max|cte| 1.00 m · RMS 0.24 m · vọt lố 19% · ổn định  

max|cte| 1.00 m · RMS 0.21 m · vọt lố 6% · ổn định max|cte| 1.00 m · RMS 0.28 m · vọt lố 16% · ổn định  

Chậm, không trễ Nhanh, không trễ Chậm, trễ 0,3 s Nhanh, trễ 0,3 s  

tốc độ (m/s) 8 trễ (s) 0  

Đoán trước  
Nhanh và trễ 0,3 s: bộ nào lắc nhất, bộ nào giữ vững?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 61 / 83  

## Slide 62

Nên dùng bộ điều khiển nào? Nếu… thì…  

Giữ tốc độ, nhiệt độ: một biến đơn giản → PID, thêm chống bão hoà I  

Robot chậm, đường mượt, CPU yếu → Pure pursuit (Ld tăng theo tốc độ)  

Bám làn tốc độ vừa, cần ổn định, ít chỉnh → Stanley + feedforward độ cong  

Nhanh, có trễ, nhiều ràng buộc (góc lái, giật) → MPC với mô hình xe tốt  

Quy tắc chung để bắt đầu. Luôn kiểm bằng chạy thử với độ trễ thật của xe.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 62 / 83  

## Slide 63

Chọn cho tình huống này Xe 20 m/s, vô-lăng trễ 0,3 s CHỌN BỘ ĐIỀU KHIỂN  

Xe tự lái 20 m/s, vô-lăng phản hồi trễ 0,3 s, cần giới hạn góc lái và độ giật. Dùng bộ nào làm chính?  
Hỏi thêm  
A · PID một vòng trên CTE Nếu CPU chỉ cho 2 ms mỗi chu kỳ,  
bạn đổi gì?  
B · Pure pursuit Ld cố định  

C · MPC với mô hình xe và độ trễ  

D · Mạng học được thay hẳn bộ điều khiển  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 63 / 83  

## Slide 64

Tóm tắt phần 3  

1 PID: P kéo về, I xoá lệch, D hãm. Lái xe cần D; trễ và nhiễu là kẻ thù.  

2 Pure pursuit và Stanley dùng hình học xe; feedforward bẻ sẵn theo độ cong.  

3 MPC nhìn trước, chấm điểm, chọn; mạnh khi có ràng buộc và trễ, đổi lại tốn tính toán.  

Cầu nối sang phần 4  
Planner và controller chạy cùng nhau, mỗi bên một nhịp và một độ trễ. Chúng khớp nhau thế nào?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 64 / 83  

## Slide 65

04  
PHẦN 4  

Ghép nối và an toàn  
18 phút · bộ lập kế hoạch (planner) và bộ điều khiển (controller) chạy cùng  
nhau: nhịp, trễ, ràng buộc  

## Slide 66

Mỗi tầng một nhịp Ví dụ thường gặp, tuỳ hệ thống  

tuổi dữ liệu trung bình ≈ 123 ms  
tệ nhất ≈ 245 ms  
ở 20 m/s: 2.5 đến 4.9 m  
(chưa tính thời gian tính toán và chấp hành)  

Ẩn dụ Mắt xem ảnh 10 lần mỗi giây, đầu nghĩ 8  

lần, tay chỉnh vô-lăng 50 lần. Tay luôn dùng kế  
hoạch đã hơi cũ.  

Hz (hertz) là số lần mỗi giây: 10 Hz = 10 lần mỗi giây, mỗi lần cách  
nhau 100 ms.  

nhìn (Hz) 10 lập kế hoạch (Hz) 8  
điều khiển (Hz) 50  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 66 / 83  

## Slide 67

Trễ bao nhiêu thì không kịp phanh? Cùng cảnh, bốn độ trễ DỰ ĐOÁN TRƯỚC  

tốc độ (m/s) 20 vật cản cách (m) 40 phanh (m/s²) 6  

Đoán trước  
Tăng độ trễ từ 0,05 lên 0,3 s: xe tiến thêm bao nhiêu mét trước khi bắt đầu phanh?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 67 / 83  

## Slide 68

Đoán trước: quãng đường mù Tính nhẩm DỰ ĐOÁN TRƯỚC  

Xe 72 km/h (20 m/s), tổng độ trễ từ lúc vật cản xuất hiện đến lúc phanh bắt đầu  
là 0,25 s. Xe “mù” bao nhiêu mét?  

A · khoảng 0,5 m  

B · khoảng 5 m  

C · khoảng 50 m  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 68 / 83  

## Slide 69

Ràng buộc chồng lên ràng buộc Từ cảm biến tới vô-lăng  

Cảm biến Chấp hành Êm ái Luật  

Tầm nhìn hữu hạn: chỉ thấy Góc lái và tốc độ đánh lái Gia tốc, jerk tối đa cho Làn, tốc độ, vạch cấm,  
tới 60 m. có giới hạn. người ngồi. biển báo.  

Tính nhẩm: tốc độ tối đa để dừng kịp  
Tầm nhìn 60 m, phanh 6 m/s² (ví dụ), trễ 0,3 s: v · 0,3 + v² / 12 ≤ 60 nên v ≤ 25 m/s (khoảng 90 km/h).  

Hệ quả  
Trời mưa, tầm nhìn còn 30 m: tốc độ tối đa phải giảm, dù đường vẫn đẹp.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 69 / 83  

## Slide 70

Dự đoán chuyển động xe khác là đầu vào của planner Bất định nở THÍ NGHIỆM  
ra, planner dè1 dặt  
PHÚThơn  

↻ Phát lại  

vị trí xe làn trái (m) -30  
Đổi làn bị loại (va chạm trong vùng bất định) → bám sau xe  
tốc độ xe làn trái (m/s) 18 tải, giảm về 8 m/s  
độ bất định dự đoán (m mỗi giây) 0.3  
Nối với bài trước  
Theo dõi và dự đoán cho biết xe khác ở đâu, lúc nào; planner  
tránh vùng đó.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 70 / 83  

## Slide 71

Cổ điển và học được: không phải hoặc-hoặc Planner học được đề xuất, lớp cổ điển kiểm chứng  

Cổ điển (A*, Học được Lớp kiểm chứng Điều khiển  
Tiêu chí Học được  
Frenet, MPC) đề xuất K quỹ đạo va chạm, luật, động học bám quỹ đạo  

Giải thích từng bước rõ khó, “hộp đen”  
Xu hướng gần đây  
Cần dữ liệu không rất nhiều  
End-to-end (UniAD, CVPR 2023) và planner khuếch tán  
Tình huống lạ chỉ theo luật viết khái quát tốt, có thể (DiffusionDrive, CVPR 2025) cho thấy học được ngày càng  
sẵn sai bất ngờ  
mạnh.  
Đa dạng, “giống người” cứng nhắc tự nhiên, nhiều kịch  
bản Nhưng  
Chứng minh an toàn kiểm được khó Cổ điển chưa lỗi thời: là lớp an toàn, dễ kiểm chứng, và là  
mốc so sánh.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 71 / 83  

## Slide 72

Đoán trước: ai chặn đề xuất sai? Planner học được vẽ đường cắt vạch cấm DỰ ĐOÁN TRƯỚC  

Một planner học được đề xuất quỹ đạo cắt qua vạch liền để vượt xe. Trong hệ thống  
Lưu ý  
có lớp an toàn, ai chặn nó?  
Đây là quy tắc chung hay gặp, không phải cách  
A · Không ai: tin mạng vì đã huấn luyện lâu duy nhất; nhiều nhóm đang thử các thiết kế khác.  

B · Lớp kiểm chứng cổ điển: luật, va chạm, giới hạn động học  

C · Bộ điều khiển tự sửa đường đi  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 72 / 83  

## Slide 73

Chẩn đoán lỗi: ba xe, ba triệu chứng Cùng khúc cua CHẨN ĐOÁN  

↻ Phát lại  

max|cte| 8.64 m · RMS 4.23 m · vọt lố 576% · mất ổn định / max|cte| 3.94 m · RMS 2.04 m · vọt lố 138% · ổn định max|cte| 1.12 m · RMS 0.54 m · vọt lố 112% · ổn định  
dao động mạnh  

A Lắc qua lại và càng lúc càng mạnh. Nguyên nhân có thể là gì? Kiểm tra gì trước?  

B Mượt nhưng cắt cua, văng ra góc. Nguyên nhân có thể là gì?  

C Lệch ổn định về một phía, không dao động. Nguyên nhân có thể là gì?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 73 / 83  

## Slide 74

So sánh các tầng trong ngăn xếp Nhịp, trễ và lỗi hay gặp  

Tầng Nhịp thường gặp Độ trễ chấp nhận Ràng buộc chính Lỗi hay gặp  

Nhìn, theo dõi, dự đoán 10 đến 30 Hz vài chục ms tầm nhìn, nhiễu mất dấu, dự đoán lệch  
Lập kế hoạch 5 đến 10 Hz dưới 100 ms luật, va chạm, êm quyết định nhấp nháy  
Điều khiển 50 đến 100 Hz vài ms góc lái, trễ chấp hành dao động, cắt cua  

Con số mang tính minh hoạ cho bài giảng, tuỳ hệ thống; không phải đặc tả của một hãng.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 74 / 83  

## Slide 75

Chọn bộ ba cho từng kiểu xe Nếu… thì…  

Robot giao hàng vỉa hè, chậm → A* lưới → pure pursuit  

Xe vào bãi đỗ, lùi vào chỗ → Hybrid A* → Stanley hoặc MPC tốc độ thấp  

Xe trên cao tốc Frenet + hàm chi phí → MPC hoặc Stanley +  
→  
feedforward  

Xe đô thị đông tương tác → Học được đề xuất + lớp kiểm chứng → MPC  

Quy tắc chung để bắt đầu, không phải luật hay cấu hình của một hãng cụ thể.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 75 / 83  

## Slide 76

Chọn cho tình huống này Xe tải chắn làn, trời mưa, tầm nhìn 30 m CHỌN ĐÚNG VIỆC  

Xe tự lái đang 22 m/s thì trời mưa to, tầm nhìn còn 30 m, phía trước có xe tải chậm chắn làn. Việc  
Hỏi thêm  
đầu tiên đúng?  
Với v = 15 m/s, trễ 0,3 s, phanh 6  
A · Giữ 22 m/s, đổi làn thật nhanh bằng T ngắn m/s²: quãng dừng là bao nhiêu mét?  

B · Giảm tốc độ cho phù hợp tầm nhìn, rồi mới cân nhắc đổi làn  

C · Đổi bộ điều khiển sang MPC cho chính xác hơn  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 76 / 83  

## Slide 77

Tóm tắt phần 4  

1 Mỗi tầng một nhịp và một độ trễ; quãng mù = tốc độ × độ trễ.  

2 Dự đoán chuyển động của xe khác càng bất định, planner càng dè dặt; tầm nhìn chặn trần tốc độ.  

3 Học được để đề xuất, cổ điển để kiểm chứng: cùng tồn tại, không thay thế nhau.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 77 / 83  

## Slide 78

AVSim · Cùng một đường, ba bộ điều khiển Tốt, dao động, và trễ: so sánh cạnh nhau  

Tuned Wobbly Late  
Cross-track error 1.21 m Cross-track error 1.04 m Cross-track error 1.42 m  

0.3 / 32.0 s  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 78 / 83  

## Slide 79

Tổng kết — Key Takeaways  

1 Động học: xe không trượt ngang, R = L / tan δ ; tay máy có FK/IK.  

2 Lập kế hoạch: A* và Hybrid A*, RRT, Frenet + đa thức; chọn theo cấu trúc làn, tốc độ, độ chật.  

3 Điều khiển: PID, pure pursuit, Stanley, MPC; trễ và nhiễu là kẻ thù chung.  

4 Ghép nối: mỗi tầng một nhịp; học được đề xuất, cổ điển kiểm chứng.  

Một câu để nhớ  
Đường vẽ đẹp chưa đủ: phải là đường xe làm được, và bộ điều khiển bám được dưới trễ và nhiễu.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 79 / 83  

## Slide 80

Câu hỏi phỏng vấn Tự trả lời trước khi bấm hiện PHỎNG VẤN  

1 FK khác IK thế nào, vì sao IK khó hơn?  

2 Vì sao xe không đi ngang được, hệ quả cho planner?  

3 A* khác Dijkstra thế nào, khi nào A* sai?  

4 Vì sao dùng Frenet và đa thức bậc 5 cho đổi làn?  

5 P, I, D mỗi cái làm gì; vì sao trễ làm PID lắc?  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 80 / 83  

## Slide 81

Tiếp theo, tài liệu  

Sau buổi này Nối với bài trước Tài liệu  

■ Lab của buổi này sẽ làm sau. Đầu ra theo dõi và dự đoán (Kalman, ■ A* · Hart, Nilsson, Raphael 1968; Dijkstra 1959  

■ Thử lại các widget với số của bạn.  
SORT, hợp nhất cảm biến) là đầu vào của  
■ RRT · LaValle 1998; RRT* · Karaman, Frazzoli  
bộ lập kế hoạch hôm nay. 2011  
■ Ôn lại bài theo dõi vật và dự đoán.  
■ Hybrid A* · Dolgov, Thrun và cộng sự (Urban  
Challenge 2007; bài báo 2008)  

■ Stanley · Thrun et al., J. Field Robotics 2006  
(DARPA Grand Challenge 2005)  
■ UniAD CVPR 2023 · DiffusionDrive CVPR  
2025  

■ PythonRobotics (AtsushiSakai, MIT): mã tham  
khảo  

Ghi chú cập nhật 2026  
Nhóm học được (end-to-end: một mạng học thẳng từ cảm biến ra lệnh lái; mô hình khuếch tán) tiến rất nhanh nhưng bảng xếp hạng thay đổi liên  
tục; hãy kiểm lại nguồn chính thức trước khi trích. Quy tắc chọn trong bài là quy tắc chung, không phải luật.  

Hình minh hoạ và mô phỏng do khoá học tự vẽ, không dùng dữ liệu bên ngoài.  

AI20K · AI in Action (VinUni) Track 4 · Ngày 10 · Kinematics, Motion Planning & Control · Bản họ… 81 / 83  

## Slide 82

Hỏi & Đáp  
Câu hỏi nào còn mắc lại sau cảnh “xe đổi làn” ở đầu buổi?  

## Slide 83

Cảm ơn!  
AI20K · AI in Action · VinUni  
Hẹn gặp ở Lab: đường đẹp, xe bám được
