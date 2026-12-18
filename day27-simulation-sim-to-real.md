# Day 27: Simulation & Sim-to-Real — Mô phỏng trước, kiểm chứng ngoài đời (Buổi 12)

> Nguồn: web học tập hiện tại — AI.20K - cohort 5 (L3-4) · Track 4 · Perception · Day 27
> Ngày crawl: 15/12/2026 (Asia/Saigon) · Gồm: Slide PDF (70 trang) + 7 video transcript + Lab Assignment (ghi chú)
> File PDF slide: `day12-mo-phong-va-sim-to-real.pdf`

## Mục lục

- [1. Danh mục bài giảng](#1-danh-mục-bài-giảng)
- [2. Slide bài giảng (text trích từ PDF)](#2-slide-bài-giảng-text-trích-từ-pdf)
- [3. Transcript video bài giảng](#3-transcript-video-bài-giảng)
- [4. Lab Assignment](#4-lab-assignment)

## 1. Danh mục bài giảng

| # | Nội dung | Loại | Thời lượng |
|---|----------|------|------------|
| 0 | Slide bài giảng | pdf | — |
|  | 1. Luyện trong thế giới ảo, ra đời thật vẫn chạy? | video | 03:32 |
|  | 2. Physics simulation: thế giới ảo tính bước kế tiếp thế nào? | video | 08:39 |
|  | 3. Sim-to-real gap: cùng policy, hai thế giới, hai kết quả | video | 04:14 |
|  | 4. Sim2Real: luyện trong nhiều thế giới | video | 05:56 |
|  | 5. Real2Sim: dựng thế giới ảo từ dữ liệu thật | video | 06:31 |
|  | 6. Hai chiều gặp nhau: một sự cố thành cả bộ thử | video | 06:27 |
|  | 7. Ghép lại: một phương án, chưa phải kết quả | video | 02:43 |
|  | Khảo sát trải nghiệm học video bài giảng | form | — |
|  | Lab Assignment | assignment | — |
|  | day12-mo-phong-va-sim-to-real.pdf | pdf | — |

## 2. Slide bài giảng (text trích từ PDF)

> Trích text trực tiếp từ PDF `day12-mo-phong-va-sim-to-real.pdf` (70 trang) trên web hiện tại bằng trình đọc PDF của trang. Định dạng gốc là slide; ở đây giữ nguyên thứ tự trang và nội dung chữ, đã gọn dòng để đọc trong markdown. Hình minh họa không trích được thành chữ.

### Trang 1

AI20K · L3–L4 · TRACK 4 · BUỔI 12

Mô phỏng trước,

kiểm chứng ngoài đời

Từ thế giới ảo đến thiết bị thật, rồi đưa dữ liệu thật trở lại mô

phỏng.

VinUniversity

### Trang 2

Mục lục

Từ cảnh ảo đến phép thử

thật.

01

Mô phỏng và trình mô phỏng

Chọn trình nào?

02

Huấn luyện robot trong mô phỏng

Luyện robot đi

03

Sim2Real

Chuyển từ mô phỏng ra thực tế

04

Real2Sim

Dựng mô phỏng từ dữ liệu thật

AI20K · L3–L4 · Track 4 · Buổi 12

2 / 70

### Trang 3

Chương 1 · Mô phỏng và trình mô phỏng

Mô phỏng và trình mô phỏng

Làm thế nào để lặp lại một

phép thử trước khi đưa hệ

thống ra hiện trường?

01

Mô phỏng và trình mô phỏng

02

Huấn luyện robot trong mô phỏng

03

Sim2Real

04

Real2Sim

AI20K · L3–L4 · Track 4 · Buổi 12

3 / 70

### Trang 4

Chương 1 · Mô phỏng và trình mô phỏng

Mô phỏng: thử trên bản ảo của thế giới thật

Mô phỏng (simulation) là dùng máy tính dựng một bản ảo của vật và môi trường thật, rồi cho nó

hoạt động. Nhờ đó có thể thử trước, hỏng thì làm lại.

Cùng một robot nhỏ đang đi: bản ảo (trái) và robot thật (phải)

Nguồn · Hình · Pollen Robotics

AI20K · L3–L4 · Track 4 · Buổi 12

4 / 70

### Trang 5

Chương 1 · Mô phỏng và trình mô phỏng

Phần mềm chạy bản ảo: trình mô phỏng

Trình mô phỏng (simulator) gồm bốn phần dưới đây. Cảm biến (sensor) là thiết bị đo, ví dụ camera.

Bộ điều khiển (controller) là chương trình đọc số đo rồi ra lệnh cho máy.

Cảnh

Vật thể, bố trí

Vật lý

Tính chuyển động

Cảm biến

Tạo quan sát

Điều khiển

Phát lệnh

Lệnh làm cảnh thay đổi, nên số đo tiếp theo cũng đổi: vòng phản hồi (feedback loop)

Nguồn · CARLA · bài báo gốc

AI20K · L3–L4 · Track 4 · Buổi 12

5 / 70

### Trang 6

Chương 1 · Mô phỏng và trình mô phỏng

Vai trò với xe tự lái: đóng vai con đường

Ở xe tự lái, bộ điều khiển là bộ lái: chương trình quyết định đánh lái và phanh. Trình mô phỏng cho

bộ lái một con đường để chạy thử.

Trình mô phỏng

→

ảnh đường

→

Bộ lái

→

lệnh lái, phanh

→

cảnh mới

Phố ảo trong CARLA, một trình mô phỏng xe (giới thiệu ở mục 2)

Nguồn · Hình · CARLA · Bài báo gốc

AI20K · L3–L4 · Track 4 · Buổi 12

6 / 70

### Trang 7

Chương 1 · Mô phỏng và trình mô phỏng

Vai trò với robot: đóng vai cơ thể và mặt đất

Trình mô phỏng tính chân chạm đất ra sao. Bộ điều khiển đọc góc các khớp (chỗ nối xoay được)

và độ nghiêng của thân, rồi ra lệnh bước tiếp.

Trình mô phỏng

→

góc khớp, độ nghiêng

→

Bộ điều khiển

→

lệnh cho khớp

→

bước tiếp

Nhiều robot bốn chân Spot trong Isaac Sim, một trình mô phỏng robot (giới thiệu ở

mục 1)

Nguồn · Hình · NVIDIA

AI20K · L3–L4 · Track 4 · Buổi 12

7 / 70

### Trang 8

Chương 1 · Mô phỏng và trình mô phỏng

Vai trò với thị giác máy tính: tạo ảnh có sẵn đáp án

Thị giác máy tính (computer vision) dạy máy nhận ra vật trong ảnh, bằng ảnh kèm nhãn (label):

đáp án ghi chỗ nào là vật gì. Trình mô phỏng tự dựng cảnh nên biết sẵn đáp án.

Trình mô phỏng

→

ảnh và nhãn

→

Luyện mô hình nhận diện

→

kiểm trên ảnh thật

Nhãn của một ngã tư trong CARLA: xe xanh đậm, người đỏ, mặt đường tím, vỉa hè

hồng

Nguồn · Hình · tài liệu CARLA

AI20K · L3–L4 · Track 4 · Buổi 12

8 / 70

### Trang 9

Chương 1 · Mô phỏng và trình mô phỏng

Nhiều trình mô phỏng, mỗi trình mạnh một việc

Chương này đi lần lượt từ 1 đến 4.

1 · Isaac Sim

Robot trong cảnh 3D, ảnh

có nhãn

2 · CARLA

Xe tự lái trong giao thông

3 · MuJoCo

Vật lý của khớp và tiếp

xúc

4 · Gazebo

Chạy cùng phần mềm

robot

Trình khác: Genesis (nhiều vật liệu), Webots (robot di động).

Nguồn · Hình · NVIDIA · CARLA · MuJoCo · Gazebo · Genesis · Webots

AI20K · L3–L4 · Track 4 · Buổi 12

9 / 70

### Trang 10

Chương 1 · Mô phỏng và trình mô phỏng

1 · Isaac Sim

Isaac Sim: trình mô phỏng robot của NVIDIA

NVIDIA là hãng làm GPU, loại

chip tính rất nhiều phép tính cùng

lúc.

Isaac Sim xây trên Omniverse, bộ

thư viện dựng cảnh 3D của hãng.

Cảnh được mô tả bằng

OpenUSD, một định dạng tệp 3D

cho phép ghép cảnh từ nhiều

phần.

Cảnh và robot trong cùng môi trường

Nguồn · Hình · NVIDIA · Tài liệu

AI20K · L3–L4 · Track 4 · Buổi 12

10 / 70

### Trang 11

Chương 1 · Mô phỏng và trình mô phỏng

1 · Isaac Sim

Bước 1: dựng cảnh và đưa robot vào

Đặt sàn, vật cản và ánh sáng cho

phép thử.

Nhập robot bằng tệp URDF: tệp

mô tả các bộ phận, khớp và hình

dáng của robot.

Hộp thoại nhập robot trong Isaac Sim

Nguồn · Hình · hướng dẫn nhập URDF

AI20K · L3–L4 · Track 4 · Buổi 12

11 / 70

### Trang 12

Chương 1 · Mô phỏng và trình mô phỏng

1 · Isaac Sim

Bước 2: gán vật lý để vật biết va chạm

Mỗi vật cần khối lượng, ma sát

(độ bám khi trượt) và hình va

chạm: hình máy dùng để biết hai

vật đã chạm nhau.

PhysX, bộ tính vật lý mặc định

của Isaac Sim, tính vật rơi, va và

trượt ra sao.

Thuộc tính vật lý trong giao diện Isaac Sim

Nguồn · Hình · hướng dẫn dựng cảnh · Bộ tính vật lý

AI20K · L3–L4 · Track 4 · Buổi 12

12 / 70

### Trang 13

Chương 1 · Mô phỏng và trình mô phỏng

1 · Isaac Sim

Bước 3: gắn cảm biến ảo

Camera ảo cho ảnh. LiDAR đo khoảng cách bằng tia laser và trả về một tập điểm, cho biết bề mặt

nào ở đâu.

Camera trong cảnh

Điểm đo LiDAR

Nguồn · Hình · camera · Hình · LiDAR

AI20K · L3–L4 · Track 4 · Buổi 12

13 / 70

### Trang 14

Chương 1 · Mô phỏng và trình mô phỏng

1 · Isaac Sim

Bước 4: sinh ảnh có nhãn bằng Replicator

Replicator là công cụ sinh dữ liệu của Isaac Sim. Nó ghi ảnh kèm nhãn: khung chữ nhật quanh vật,

hoặc mặt nạ tô kín từng vật.

Ba góc camera trong một cảnh kho ảo, dùng để sinh ảnh luyện

Nguồn · Hình · ví dụ Replicator · Tài liệu nhãn

AI20K · L3–L4 · Track 4 · Buổi 12

14 / 70

### Trang 15

Chương 1 · Mô phỏng và trình mô phỏng

1 · Isaac Sim

Ai dùng: NVIDIA luyện robot Spot rồi cho đi thật

Spot là robot bốn chân của

Boston Dynamics.

NVIDIA luyện bộ điều khiển đi

bằng Isaac Lab, phần luyện chạy

trên Isaac Sim (chương 2 nói kỹ).

Theo NVIDIA, bộ điều khiển đó

chạy được ngay trên Spot thật,

đi theo tay cầm.

Khung hình video thử nghiệm của nhóm NVIDIA

Nguồn · Hình và kết quả · NVIDIA

AI20K · L3–L4 · Track 4 · Buổi 12

15 / 70

### Trang 16

Chương 1 · Mô phỏng và trình mô phỏng

2 · CARLA

CARLA: trình mô phỏng cho xe tự lái

Từ robot chuyển sang giao thông. CARLA là trình mô phỏng mã nguồn mở (mã công khai, được

dùng và sửa), do nhóm Intel Labs, Toyota Research Institute và Trung tâm Thị giác Máy tính ở

Barcelona công bố.

Mạng đường đô thị của CARLA

Nguồn · Hình · CARLA · Bài báo gốc

AI20K · L3–L4 · Track 4 · Buổi 12

16 / 70

### Trang 17

Chương 1 · Mô phỏng và trình mô phỏng

2 · CARLA

Dựng phép thử: bản đồ, xe, người, thời tiết

Chọn một bản đồ thành phố, đặt xe và người đi bộ, rồi đổi thời tiết. Cùng một tuyến đường được

thử lại khi khó nhìn hoặc đường ướt.

Trời quang

Mưa lớn

Nguồn · Hình · CARLA

AI20K · L3–L4 · Track 4 · Buổi 12

17 / 70

### Trang 18

Chương 1 · Mô phỏng và trình mô phỏng

2 · CARLA

Gắn cảm biến và đặt kịch bản

Gắn camera, LiDAR lên xe ảo.

Kịch bản (scenario) là điều kiện

và diễn biến của một lượt thử, ví

dụ một xe khác bất ngờ nhập làn.

Điểm quét LiDAR chiếu lên khung camera

Nguồn · Hình · CARLA · Đặt kịch bản

AI20K · L3–L4 · Track 4 · Buổi 12

18 / 70

### Trang 19

Chương 1 · Mô phỏng và trình mô phỏng

2 · CARLA

Dùng để làm gì: chấm điểm các bộ lái

CARLA Leaderboard là bảng xếp

hạng công khai: các bộ lái chạy

cùng tuyến đường và kịch bản.

Điểm tính theo phần tuyến đi

được, bị trừ khi va chạm hoặc

vượt đèn đỏ. Bảng này nay đã

đóng, trang được giữ để tra cứu.

Một kịch bản: xe được chấm (xanh) rẽ ở giao lộ trong khi xe khác đi thẳng

Nguồn · Hình · bộ kịch bản · Tiêu chí chấm

AI20K · L3–L4 · Track 4 · Buổi 12

19 / 70

### Trang 20

Chương 1 · Mô phỏng và trình mô phỏng

3 · MuJoCo

MuJoCo: vật lý cho cơ thể nhiều khớp

Mục 3 nhìn gần vào cơ thể robot. MuJoCo là bộ mô phỏng vật lý mã nguồn mở do Google DeepMind

duy trì, mạnh ở tay chân nhiều khớp và chỗ chúng chạm vật.

Mô hình robot hình người trong thư viện của Google DeepMind

Nguồn · Hình · MuJoCo Menagerie · Tài liệu MuJoCo

AI20K · L3–L4 · Track 4 · Buổi 12

20 / 70

### Trang 21

Chương 1 · Mô phỏng và trình mô phỏng

3 · MuJoCo

Một bộ phận, hai hình: để nhìn và để va chạm

MJCF là định dạng tệp của MuJoCo để mô tả robot và cảnh. Hình hiển thị nhiều chi tiết để người

xem. Hình va chạm đơn giản hơn để máy tính nhanh, và quyết định chân chạm sàn ở đâu.

Hình hiển thị

Hình va chạm

Nguồn · Tài liệu MuJoCo

AI20K · L3–L4 · Track 4 · Buổi 12

21 / 70

### Trang 22

Chương 1 · Mô phỏng và trình mô phỏng

3 · MuJoCo

Dùng để làm gì: chạy thử lại một bộ điều khiển

Bộ điều khiển làm ở nơi khác

được nạp vào MuJoCo, rồi xem

robot còn bước vững theo lệnh

không.

Ví dụ: Unitree, một hãng robot có

chân, công bố lần chạy thử như

vậy với robot hình người G1.

Robot G1 trong MuJoCo, hình do Unitree công bố

Nguồn · Hình · Unitree

AI20K · L3–L4 · Track 4 · Buổi 12

22 / 70

### Trang 23

Chương 1 · Mô phỏng và trình mô phỏng

4 · Gazebo

Gazebo: nối robot ảo với phần mềm robot

Gazebo là trình mô phỏng robot mã nguồn mở. ROS 2 là bộ phần mềm để các chương trình trên

robot gửi số đo và lệnh cho nhau. Gazebo nối được với ROS 2, nên phần mềm thật điều khiển được

robot ảo.

Trái: xe robot trong Gazebo. Phải: cùng dữ liệu hiện trong công cụ xem của ROS

Nguồn · Hình · tài liệu Gazebo

AI20K · L3–L4 · Track 4 · Buổi 12

23 / 70

### Trang 24

Chương 1 · Mô phỏng và trình mô phỏng

4 · Gazebo

Ai dùng: JAXA thử chương trình trước khi đưa lên vũ trụ

JAXA là cơ quan vũ trụ Nhật Bản.

Int-Ball2 là robot camera bay

trong trạm vũ trụ quốc tế.

JAXA công bố bản mô phỏng

dùng Gazebo và ROS 1 (đời trước

ROS 2), để người dùng viết và

kiểm chương trình trên mặt đất.

Int-Ball2 thật, đối tượng được mô phỏng

Nguồn · Hình và công bố · JAXA · Kho mô phỏng JAXA

AI20K · L3–L4 · Track 4 · Buổi 12

24 / 70

### Trang 25

Chương 1 · Mô phỏng và trình mô phỏng

Chọn trình mô phỏng theo việc cần làm

Việc cần làm

Chọn

Ví dụ đã xem

Thử robot trong cảnh 3D, sinh ảnh có nhãn

Isaac Sim

Replicator, Spot

Thử bộ lái trong giao thông

CARLA

Leaderboard

Xem kỹ khớp và tiếp xúc

MuJoCo

G1

Chạy phần mềm ROS với robot ảo

Gazebo

Int-Ball2

Đã có chỗ thử. Tiếp theo: làm ra bộ điều khiển.

AI20K · L3–L4 · Track 4 · Buổi 12

25 / 70

### Trang 26

Chương 2 · Huấn luyện robot trong mô phỏng

Huấn luyện robot trong mô phỏng

Đã có cảnh ảo. Làm sao để

robot tự luyện trong đó đến

khi làm được việc?

01

Mô phỏng và trình mô phỏng

02 Huấn luyện robot trong mô phỏng

03

Sim2Real

04

Real2Sim

AI20K · L3–L4 · Track 4 · Buổi 12

26 / 70

### Trang 27

Chương 2 · Huấn luyện robot trong mô phỏng

Luyện trong mô phỏng: thử, chấm điểm, chỉnh, lặp lại

Luyện (training) là để máy tự tìm ra bộ điều khiển tốt hơn. Robot ảo thử làm một việc, chương trình

luyện chấm điểm (đi đúng hướng, không ngã) rồi chỉnh bộ điều khiển. Robot thật không phải chịu

cú ngã nào.

Quan sát

Đọc số đo

Ra lệnh

Cử động khớp

Chấm điểm

Có ngã không?

Chỉnh

Bộ điều khiển

Lặp lại rất nhiều lượt

Nguồn · Tài liệu Isaac Lab

AI20K · L3–L4 · Track 4 · Buổi 12

27 / 70

### Trang 28

Chương 2 · Huấn luyện robot trong mô phỏng

Quy trình chung: bốn bước

Tác vụ (task) là việc robot cần học, ví dụ đi theo lệnh. Hai ví dụ sau, robot của Unitree và

MicroDuck, đều đi qua bốn bước này.

Chuẩn bị

Mô hình robot, cảnh

Luyện

Nhiều bản song song

Kiểm

Trong mô phỏng

Chạy thật

Trên robot

Nguồn · Quy trình · Unitree RL Lab · MicroDuck RL

AI20K · L3–L4 · Track 4 · Buổi 12

28 / 70

### Trang 29

Chương 2 · Huấn luyện robot trong mô phỏng

Isaac Lab và mjlab đứng ở đâu

Cả hai là khung luyện: phần mềm khai báo tác vụ và chạy rất nhiều robot ảo cùng lúc trên GPU.

Khác nhau ở phần mô phỏng bên dưới.

Isaac Lab

Khung luyện của NVIDIA

mjlab

Khung luyện mã nguồn mở

Isaac Sim

Cảnh, cảm biến (đã xem ở mục 1)

MuJoCo Warp

MuJoCo viết lại để chạy trên GPU

Vật lý mặc định: PhysX

Vật lý: kiểu MuJoCo (mục 3)

Nguồn · Isaac Lab · mjlab · MuJoCo Warp

AI20K · L3–L4 · Track 4 · Buổi 12

29 / 70

### Trang 30

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Ví dụ 1: Unitree, hãng robot có chân ở Trung Quốc

Unitree Robotics đặt trụ sở tại

Hàng Châu. Hãng làm và bán

robot bốn chân, robot hình người.

Hãng công khai mã nguồn để

luyện các robot này trong mô

phỏng.

Robot bốn chân của Unitree

Nguồn · Hình · Unitree · Giới thiệu hãng · Trụ sở · Kho luyện

AI20K · L3–L4 · Track 4 · Buổi 12

30 / 70

### Trang 31

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Các dòng robot: Go2, H1, G1

Go2 đi bằng bốn chân. H1 và G1 là robot hình người (humanoid), đi hai chân. Phần sau theo dõi G1.

Go2 · bốn chân

H1 · hình người

G1 · hình người

Nguồn · Hình · Go2 · Hình · H1 · Hình · G1

AI20K · L3–L4 · Track 4 · Buổi 12

31 / 70

### Trang 32

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Unitree công bố mã luyện trên ba nền

Kho mã (repository): nơi lưu mã nguồn.

Kho mã của Unitree

Luyện trên

Unitree RL Lab

Isaac Lab, chạy trên Isaac Sim

Unitree RL Gym

Isaac Gym, công cụ luyện đời trước của NVIDIA

Unitree RL Mjlab

mjlab, chạy trên MuJoCo Warp

Tiếp theo: kho đầu tiên.

Nguồn · Unitree RL Lab · Unitree RL Gym · Unitree RL Mjlab

AI20K · L3–L4 · Track 4 · Buổi 12

32 / 70

### Trang 33

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Bước 1: đưa mô hình G1 vào Isaac Lab

Mô hình robot mô tả thân, khớp

và hình dạng. Kho nhận tệp URDF

hoặc USD, định dạng tệp của

OpenUSD.

Kho có sẵn tác vụ cho G1: đi theo

vận tốc được lệnh. Tên và thứ tự

khớp phải trùng với robot thật.

G1 trong Isaac Lab, mũi tên trên đầu biểu diễn vận tốc

Nguồn · Hình · Unitree · Cấu hình robot

AI20K · L3–L4 · Track 4 · Buổi 12

33 / 70

### Trang 34

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Bước 2: luyện nhiều robot song song

Isaac Lab nhân môi trường thành nhiều bản chạy cùng lúc. Với G1, mỗi bản được giao lệnh đi, độ

bám sàn, khối lượng thân khác nhau và thỉnh thoảng bị đẩy.

Một ví dụ nhiều môi trường song song của Isaac Lab (robot trong hình không phải

G1)

Nguồn · Hình · Isaac Lab · Cấu hình tác vụ G1 · Unitree

AI20K · L3–L4 · Track 4 · Buổi 12

34 / 70

### Trang 35

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Bước 3: chạy lại trong trình mô phỏng khác

Sim2sim là chuyển bộ điều khiển từ trình mô phỏng này sang trình khác. Robot chỉ đứng vững ở nơi

đã luyện thì chưa đáng tin. Unitree chạy lại trong MuJoCo.

Luyện trong Isaac Lab

Chạy lại trong MuJoCo

Nguồn · Hình và quy trình · Unitree

AI20K · L3–L4 · Track 4 · Buổi 12

35 / 70

### Trang 36

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Bước 4: chạy trên G1 thật

Máy tính nối mạng với G1 và chạy bộ điều khiển, sau khi đã tắt chương trình điều khiển có sẵn trên

robot. Video của hãng cho thấy G1 bước đi trên sàn.

Khung hình trình diễn đi bộ do Unitree công bố

Nguồn · Hình và quy trình · Unitree

AI20K · L3–L4 · Track 4 · Buổi 12

36 / 70

### Trang 37

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 1 · Unitree

Kết quả và giới hạn của ví dụ Unitree

Đã thấy

Chưa biết

G1 đi trên sàn phẳng

Số lần ngã

Đủ bốn bước trong một kho

Sàn trơn, dốc, bậc thang

Mã công khai

Kết quả đo độc lập

Video cho thấy làm được, chưa cho biết đều đặn đến đâu.

Nguồn · Trình diễn của hãng · Unitree

AI20K · L3–L4 · Track 4 · Buổi 12

37 / 70

### Trang 38

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 2 · MicroDuck

Ví dụ 2: MicroDuck, robot vịt cao 25 cm

MicroDuck nặng dưới 800 g, đi bằng hai chân, tự đứng dậy sau nhiều kiểu ngã. Theo hãng, máy nhỏ

thì ngã ít gây hại, thử được ngay trên bàn làm việc.

Bốn màu vỏ của MicroDuck

Nguồn · Hình · kho robot MicroDuck · Giới thiệu sản phẩm

AI20K · L3–L4 · Track 4 · Buổi 12

38 / 70

### Trang 39

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 2 · MicroDuck

Ai phát hành: Pollen Robotics

Pollen Robotics, một đơn vị của

Hugging Face, công bố

MicroDuck tháng 8/2026 và mở

đặt trước.

Nhóm cốt lõi có Antoine Pirrone,

người cũng đăng dự án Open

Duck Mini, một robot vịt nhỏ

khác.

MicroDuck trên bàn làm việc của người lập trình

Nguồn · Hình và công bố · Pollen · Open Duck Mini

AI20K · L3–L4 · Track 4 · Buổi 12

39 / 70

### Trang 40

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 2 · MicroDuck

Phần cứng và mô hình ảo của MicroDuck

Robot có 15 động cơ, camera,

cảm biến độ sâu và hai cảm biến

quán tính (đo gia tốc và tốc độ

xoay).

Để dựng bản ảo, Pollen xuất tệp

MJCF từ bản thiết kế cơ khí: thân,

khớp, hình va chạm.

Hình thân và khớp trong mô hình của Pollen

Nguồn · Hình và mô hình · Pollen · Cảm biến

AI20K · L3–L4 · Track 4 · Buổi 12

40 / 70

### Trang 41

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 2 · MicroDuck

Mã nguồn công khai: luyện trên mjlab

Pollen công khai hai kho mã. MicroDuck RL dùng để luyện, trên mjlab và MuJoCo Warp. MicroDuck

chứa phần mềm chạy trên robot.

Mô hình robot

Cơ khí và khớp

Kho luyện

mjlab và Warp

Bộ điều khiển

Tệp đã xuất

Kho trên robot

Chạy bộ điều khiển

Nguồn · Kho luyện · Kho phần mềm robot · mjlab

AI20K · L3–L4 · Track 4 · Buổi 12

41 / 70

### Trang 42

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 2 · MicroDuck

Luyện với nhiều điều kiện, rồi chạy thử lại

Khi luyện, nhóm đổi điện áp pin, ma sát trong động cơ và độ trễ (latency): khoảng thời gian từ lúc

gửi lệnh đến lúc động cơ làm theo. Sau đó xuất bộ điều khiển ra tệp và chạy thử trong MuJoCo.

Mô hình trong kho luyện và robot thật

Nguồn · Hình, tác vụ và bước kiểm · Pollen

AI20K · L3–L4 · Track 4 · Buổi 12

42 / 70

### Trang 43

Chương 2 · Huấn luyện robot trong mô phỏng

Ví dụ 2 · MicroDuck

Chạy thật: đi và tự đứng dậy

Đây là trình diễn của Pollen với tay cầm điều khiển. Hãng chưa công bố tỷ lệ đứng dậy thành công

trên các loại sàn.

Đi theo tay cầm

Tự đứng dậy

Nguồn · Hình · video đi bộ · Hình · video đứng dậy · Tác vụ phục hồi

AI20K · L3–L4 · Track 4 · Buổi 12

43 / 70

### Trang 44

Chương 2 · Huấn luyện robot trong mô phỏng

Chạy tốt trong mô phỏng chưa chắc chạy tốt ngoài đời

Hai thế giới luôn khác nhau.

Khía cạnh

Trong mô phỏng

Ngoài đời

Mặt sàn

Do người đặt

Trơn, gồ ghề, mềm

Hình ảnh

Dựng sẵn

Lóa, tối, nền lạ

Số đo và lệnh

Sạch, đến ngay

Nhiễu, muộn, mất

Tình huống

Đã dựng sẵn

Bất ngờ

Chương 3 xử lý từng chênh lệch.

AI20K · L3–L4 · Track 4 · Buổi 12

44 / 70

### Trang 45

Chương 3 · Sim2Real

Sim2Real

Robot đi vững trong cảnh

ảo. Vì sao ra sàn thật vẫn

có thể trượt, ngã?

01

Mô phỏng và trình mô phỏng

02

Huấn luyện robot trong mô phỏng

03 Sim2Real

04

Real2Sim

AI20K · L3–L4 · Track 4 · Buổi 12

45 / 70

### Trang 46

Chương 3 · Sim2Real

Sim2Real: đưa thứ làm trong mô phỏng ra đời thật

Sim2Real (simulation to reality) là đưa bộ điều khiển hoặc mô hình nhận diện làm trong mô phỏng

ra thiết bị thật. Phần chênh giữa hai bên gọi là khoảng cách mô phỏng–thực tế (sim-to-real gap).

Mô phỏng

Luyện hoặc thiết kế

Chuyển sang thật

Cùng số đo, cùng lệnh

Thiết bị thật

Đo kết quả

Nguồn · Tan và cộng sự · thử trên robot bốn chân

AI20K · L3–L4 · Track 4 · Buổi 12

46 / 70

### Trang 47

Chương 3 · Sim2Real

Bản đồ Sim2Real: năm chỗ hai thế giới lệch nhau

1 · Vật lý lệch

2 · Hình ảnh khác

3 · Nhiễu và độ

trễ

4 · Tiếp xúc và

vật mềm

5 · Tình huống

chưa mô phỏng

Mỗi vấn đề có hai slide: nó trông ra sao, rồi xử lý thế nào.

AI20K · L3–L4 · Track 4 · Buổi 12

47 / 70

### Trang 48

Chương 3 · Sim2Real

1 · Vật lý lệch

Chân bám trong mô phỏng nhưng trượt ngoài đời

Nếu sàn ảo bám hơn sàn thật, bước đi học được có thể trượt khi ra ngoài. Khối lượng và cách động

cơ làm theo lệnh bị sai cũng làm dáng đi thay đổi.

Bám trong mô phỏng

Trượt trên sàn thật

Nguồn · Cơ học khi chuyển ra thật · Tan và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 12

48 / 70

### Trang 49

Chương 3 · Sim2Real

1 · Vật lý lệch

Xử lý: đo thật, rồi luyện trên nhiều giá trị

Đo trên thiết bị thật để chỉnh mô phỏng. Ngẫu nhiên hoá miền (domain randomization): mỗi lượt

luyện lấy một giá trị khác quanh số đo, để bộ điều khiển không chỉ quen một con số.

Đo thật

Độ bám, động cơ

Chỉnh mô phỏng

Khoảng giá trị

Luyện

Mỗi lượt một giá trị

Kiểm

Trên sàn khác

Nguồn · Phép đo và thay đổi tham số · Tan và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 12

49 / 70

### Trang 50

Chương 3 · Sim2Real

2 · Hình ảnh khác

Ảnh ảo vẫn khác ảnh camera thật

Vật lý có đúng thì ảnh vẫn có thể khác. Nền, độ bóng, ánh sáng ngoài đời khác đi, mô hình nhận

diện đã học trên ảnh ảo dễ nhận sai.

CARLA mô phỏng lóa và nhiễu đèn phanh. Ô nhỏ là ảnh tham chiếu từ camera

thật.

Nguồn · Hình · CARLA · Nghiên cứu về thay đổi ảnh

AI20K · L3–L4 · Track 4 · Buổi 12

50 / 70

### Trang 51

Chương 3 · Sim2Real

2 · Hình ảnh khác

Xử lý: đa dạng hoá ảnh luyện, chấm trên ảnh thật

Luyện với nhiều ánh sáng và nền. Cosmos Transfer, mô hình sinh video của NVIDIA, vẽ lại cảnh

giống thật hơn từ mặt nạ hoặc ảnh độ sâu (ảnh ghi khoảng cách). Nhãn phải còn khớp với ảnh mới.

Trái: mặt nạ từ cảnh mô phỏng. Phải: ảnh giống thật sinh theo cùng bố cục

Nguồn · Hình và phương pháp · NVIDIA · Nghiên cứu về thay đổi ảnh

AI20K · L3–L4 · Track 4 · Buổi 12

51 / 70

### Trang 52

Chương 3 · Sim2Real

3 · Nhiễu và độ trễ

Số đo bị nhiễu, đến muộn hoặc mất

Tín hiệu từ thiết bị thật có thể dao động (nhiễu), đến muộn (độ trễ) hoặc mất một lần đo. Bộ điều

khiển khi đó phản ứng theo số đo sai hoặc đã cũ.

Mô phỏng

Thiết bị thật

Đến muộn

Mất mẫu

Giá trị lệch

Thời gian

Nguồn · Độ trễ trong chuyển bộ điều khiển · Tan và cộng sự · Mô hình nhiễu · Gazebo

AI20K · L3–L4 · Track 4 · Buổi 12

52 / 70

### Trang 53

Chương 3 · Sim2Real

3 · Nhiễu và độ trễ

Xử lý: đo độ trễ và nhiễu rồi đưa vào mô phỏng

Ghi lại giờ đo, giờ nhận và giờ phát lệnh. Xem số đo dao động bao nhiêu khi robot đứng yên. Thêm

đúng mức trễ, nhiễu, mất số đo đó vào lúc luyện.

Đo

Ghi thời điểm đo

Nhận

Đo thời gian truyền

Phát lệnh

Đo thời điểm lệnh

Đối chiếu

Phản ứng thật và ảo

Nguồn · Mô phỏng độ trễ · Tan và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 12

53 / 70

### Trang 54

Chương 3 · Sim2Real

4 · Tiếp xúc và vật mềm

Bề mặt mềm lún xuống làm lực đỡ đổi

Đo đúng ma sát vẫn chưa đủ: bàn chân có thể lún vào đệm rồi bật lên. Mô phỏng chỉ có sàn cứng

không tạo ra cảm giác đó.

Sàn cứng

Đệm mềm bị lún

Nguồn · Mô hình tiếp xúc và vật mềm · MuJoCo

AI20K · L3–L4 · Track 4 · Buổi 12

54 / 70

### Trang 55

Chương 3 · Sim2Real

4 · Tiếp xúc và vật mềm

Xử lý: đo lực và độ lún rồi chỉnh mô hình

Chỉnh độ cứng (lún nhiều hay ít) và độ giảm chấn (rung tắt nhanh hay chậm) cho đến khi mô phỏng

lún giống mẫu thật.

Ép mẫu đệm

Lực đã biết

Ghi lại

Độ lún, độ nảy

Chỉnh

Độ cứng, giảm chấn

Kiểm

Với tải khác

Nguồn · Tài liệu tiếp xúc · MuJoCo

AI20K · L3–L4 · Track 4 · Buổi 12

55 / 70

### Trang 56

Chương 3 · Sim2Real

5 · Tình huống chưa mô phỏng

Ngoài đời xảy ra điều chưa từng mô phỏng

Từng phần đều đúng vẫn chưa đủ nếu lúc luyện chỉ có đường trống. Gặp lối đi bị chắn, robot có thể

dừng sai hoặc đi vòng sai.

Điều kiện đã thử

Điều kiện mới

Nguồn · Kịch bản giao thông · danh mục CARLA

AI20K · L3–L4 · Track 4 · Buổi 12

56 / 70

### Trang 57

Chương 3 · Sim2Real

5 · Tình huống chưa mô phỏng

Xử lý: biến một lỗi thật thành nhiều ca thử

Lưu bố trí, ảnh và lệnh lúc xảy ra lỗi. Dựng lại trong mô phỏng, đổi vị trí và thời điểm của vật cản.

Giữ riêng vài ca để kiểm sau khi sửa.

Ghi ca thật

Ảnh, vị trí, lệnh

Dựng lại

Lối đi bị chắn

Tạo biến thể

Đổi vị trí, thời điểm

Kiểm lại

Ca giữ riêng

Nguồn · Tạo và kiểm kịch bản · CARLA

AI20K · L3–L4 · Track 4 · Buổi 12

57 / 70

### Trang 58

Chương 4 · Real2Sim

Real2Sim

Lỗi xảy ra ở một nơi thật.

Làm sao đưa đúng nơi đó

vào mô phỏng?

01

Mô phỏng và trình mô phỏng

02

Huấn luyện robot trong mô phỏng

03

Sim2Real

04 Real2Sim

AI20K · L3–L4 · Track 4 · Buổi 12

58 / 70

### Trang 59

Chương 4 · Real2Sim

Real2Sim: đi chiều ngược lại, từ thật vào ảo

Real2Sim (reality to simulation) dùng ảnh, số đo hoặc nhật ký (log, bản ghi lúc máy chạy) của nơi

thật để dựng cảnh ảo. Khác Sim2Real ở chiều đi.

Hiện trường

Mô phỏng

Real2Sim · dựng lại từ dữ liệu

Sim2Real · đưa bộ điều khiển ra thật

Nguồn · RialTo · Torne và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 12

59 / 70

### Trang 60

Chương 4 · Real2Sim

Bản đồ Real2Sim: năm khó khăn khi dựng lại nơi thật

1 · Dựng cảnh tốn

công

2 · Đẹp nhưng

thiếu vật lý

3 · Góc khuất,

góc nhìn mới

4 · Phát lại không

phản ứng

5 · Tham số khó

đo

Đi lần lượt từ 1 đến 5, mỗi khó khăn kèm cách xử lý.

AI20K · L3–L4 · Track 4 · Buổi 12

60 / 70

### Trang 61

Chương 4 · Real2Sim

1 · Dựng cảnh tốn công

Dựng tay tốn công: quét hiện trường

Vẽ từng vật thể rất lâu. Quét là

đưa máy đi quanh để đo bề mặt,

rồi ghép thành hình 3D của cảnh.

Ví dụ: RialTo, một nhóm nghiên

cứu robot, dùng thiết bị cầm tay

để quét nơi robot làm việc.

Khung hình quy trình quét hiện trường của RialTo

Nguồn · Hình và quy trình · RialTo

AI20K · L3–L4 · Track 4 · Buổi 12

61 / 70

### Trang 62

Chương 4 · Real2Sim

1 · Dựng cảnh tốn công

Cách khác: dựng cảnh từ nhiều ảnh

NeRF dùng một mạng nơ-ron (neural network) ghi nhớ cảnh từ nhiều ảnh, rồi vẽ ra góc nhìn mới.

Gaussian splatting ghép cảnh từ rất nhiều đốm màu 3D mờ và vẽ hình nhanh hơn.

NeRF · ví dụ bếp

Gaussian splatting · ví dụ xe đạp

Nguồn · Hình · Tancik và cộng sự · Hình · Kerbl và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 12

62 / 70

### Trang 63

Chương 4 · Real2Sim

2 · Thiếu vật lý

Cảnh nhìn giống thật nhưng robot đi xuyên qua

Cảnh dựng từ ảnh chỉ có vẻ ngoài. Muốn robot đứng, chạm, đẩy được, phải thêm hình va chạm,

khối lượng và ma sát cho từng vật.

Ngoại hình

Màu và hình dạng

Thêm hình va chạm

Mặt sàn, chướng ngại

Thử tiếp xúc

Chân gặp sàn

Nguồn · Cảnh tương tác và vật lý · RialTo · Mô hình vật lý · MuJoCo

AI20K · L3–L4 · Track 4 · Buổi 12

63 / 70

### Trang 64

Chương 4 · Real2Sim

3 · Góc khuất, góc nhìn mới

Đổi góc nhìn thì lộ chỗ chưa từng được chụp

Phía sau xe, sau tường không có trong ảnh. NuRec, công cụ dựng cảnh lái xe của NVIDIA, vẽ được

góc camera mới; càng xa góc đã chụp càng phải đối chiếu hoặc chụp thêm.

Camera gốc ở hàng trên, góc nhìn dựng lại ở hàng dưới

Nguồn · Hình và ví dụ · NVIDIA NuRec

AI20K · L3–L4 · Track 4 · Buổi 12

64 / 70

### Trang 65

Chương 4 · Real2Sim

4 · Phát lại không phản ứng

Phát lại bản ghi: xe khác không biết né

Phát lại (replay) cho xe khác đi đúng như đã ghi, kể cả khi xe thử đổi làn. Mô phỏng lại

(resimulation) cho xe khác tự phản ứng, ví dụ phanh lại.

Phát lại: đụng nhau

xe thử

xe khác

Mô phỏng lại: xe khác phanh

xe thử

xe khác

Nguồn · HUGSIM · mô phỏng giao thông có phản ứng · Dựng cảnh từ bản ghi lái · CARLA 1.0

AI20K · L3–L4 · Track 4 · Buổi 12

65 / 70

### Trang 66

Chương 4 · Real2Sim

5 · Tham số khó đo

Có ảnh vẫn chưa biết sàn trơn hay bám

Tham số vật lý (khối lượng, ma sát, độ cứng) không nhìn ra được từ ảnh. Phải đo riêng, ví dụ kéo

một vật đã biết khối lượng và ghi lực khi nó bắt đầu trượt.

Đặt tải đã biết

Kéo và đo lực

Ghi lúc trượt

Kiểm lượt khác

Nguồn · Hiệu chỉnh theo dữ liệu thật · Tan và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 12

66 / 70

### Trang 67

Chương 4 · Real2Sim

Ghép hai chiều: Real2Sim2Real

Quét nơi thật, luyện trong bản ảo của chính nơi đó, rồi đưa trở lại robot thật. Nhóm RialTo dùng quy

trình này cho các việc như mở ngăn kéo.

Hiện trường

Quét khu vực thao tác

Mô phỏng

Dựng lại và luyện

Hiện trường

Thử trên robot thật

Nguồn · Quy trình và thử nghiệm · RialTo · Bài báo gốc

AI20K · L3–L4 · Track 4 · Buổi 12

67 / 70

### Trang 68

Tóm tắt bốn chương

Chương

Điều cần nhớ

1 · Trình mô phỏng

Cảnh, vật lý, cảm biến, điều khiển

2 · Huấn luyện

Luyện trên nhiều robot ảo, kiểm, chạy thật

3 · Sim2Real

Lệch vật lý, ảnh, số đo, tiếp xúc, tình huống

4 · Real2Sim

Dựng từ nơi thật, bổ sung vật lý và số đo

AI20K · L3–L4 · Track 4 · Buổi 12

68 / 70

### Trang 69

Tài liệu đọc thêm theo chương

Mô phỏng

Isaac Sim · CARLA · MuJoCo · Gazebo

Huấn luyện

Isaac Lab · Unitree · MicroDuck

Sim2Real

Sai lệch cơ học · Sai lệch hình ảnh

Real2Sim

NeRF · Gaussian splatting · RialTo

AI20K · L3–L4 · Track 4 · Buổi 12

69 / 70

### Trang 70

Buổi sau: đo kết quả trong vòng kín

Kết quả tốt đến đâu? Buổi 13 đo trong vòng kín (closed-loop): vòng phản hồi ở đầu buổi.

Thảo luận: robot tránh vật cản, đo gì để nói là đạt?

Quan sát

Hành động

Kết quả

Kết quả thay đổi quan sát kế tiếp

Mở Buổi 13

AI20K · L3–L4 · Track 4 · Buổi 12

70 / 70

## 3. Transcript video bài giảng

> Transcript tiếng Việt lấy từ phụ đề (captions `vie`) của trình phát video (Wistia) trên web hiện tại. Giữ nguyên câu chữ, chỉ gọn khoảng trắng.

### 3.1 1. Luyện trong thế giới ảo, ra đời thật vẫn chạy? (03:32)

> Tên file video: `03_1. Luyện trong thế giới ảo, ra đời thật vẫn chạy?.mp4` · Wistia ID: `w0jl33azto`

Chiều thứ Sáu tuần trước, Minh ra về với ba dòng ghi chú.

Dòng cuối: cần một thế giới ảo có vật lý. Tám giờ sáng thứ Hai, chị Lan đặt cái túi nilon ấy lên cân. 1,8 kg. Khách mới gửi hàng đóng túi thế này.

Policy của em học từ hai nghìn demo thùng carton, gặp túi nilon thì chưa quen. Đội không muốn thu thêm demo. Họ muốn policy tự luyện, bằng thử–sai. Học bằng thử–sai, theo điểm thưởng, chính là reinforcement learning, gọi tắt là RL.

Kèm theo là báo cáo tuần trước của anh Tùng. Nhóm bên cạnh đã luyện trong simulator với cài đặt mặc định, rồi đưa thẳng lên robot. Trong kho, tay máy gắp thành công 95% trong sim, nhưng chỉ 60% trên robot thật. Túi nilon tuột khỏi ngón kẹp.

Ngoài vỉa hè trước nhà ăn, R05 đang đi 2 m/s thì một xe đạp cắt ngang. Tính từ lúc bắt đầu giảm tốc, sim dự đoán robot dừng sau 0,80 m. Ngoài đời, nó đi thêm 1,33 m mới dừng, sát bánh xe đạp. Sim nói một đằng, đời thật một nẻo.

Hụt hơn nửa mét. Thứ Sáu chín giờ, em đưa chị phương án luyện policy gắp túi nilon, và cả bộ phanh vỉa hè, trong thế giới ảo. Sao cho ra robot thật vẫn chạy. Không thử–sai trên robot thật.

Chị cho em mượn R03 hai tiếng chiều thứ Tư, chỉ để đo. Và đừng nói với chị là cứ luyện thêm trong sim. Dạ, em nhận ạ. Hay mua thêm vài robot, cho chạy ngày đêm?

RL cần cỡ một triệu episode, mỗi episode gắp chừng hai mươi giây.

Bạn tính thử: một robot chạy không nghỉ thì mất bao lâu? Nếu bốn nghìn không trăm chín mươi sáu bản sim chạy cùng lúc, mỗi bản đúng tốc độ thật, thì bao lâu? Hai mươi triệu giây. Một robot chạy không nghỉ mất khoảng 231 ngày.

Mà mỗi lần hỏng là một gói vỡ, ngoài vỉa hè thì có thể là một người.

Chia cho bốn nghìn không trăm chín mươi sáu bản: chừng một phẩy bốn giờ, chưa tính thời gian cập nhật policy và ghi log. Hỏng thì gọi reset(). Simulation đổi thời gian, tiền và rủi ro ngoài đời lấy tính toán. Nhưng nhóm bên cạnh cũng luyện trong sim rồi.

Chín mươi lăm xuống sáu mươi thì sao? Giữa đời thật và sim có hai chiều đi.

Real2Sim kéo đời thật vào sim: log và số đo trở thành cảnh, và tham số vật lý λ.

Sim2Real đưa kết quả ra ngoài: policy, và dữ liệu tổng hợp.

Hai chiều cùng một mục tiêu: thu hẹp sim-to-real gap, khoảng cách giữa kết quả trong sim và ngoài đời. Minh chia tuần thành sáu chặng, mỗi chặng cũng là một mục tiêu hôm nay. Chọn bước thời gian để sim chạy ổn định. Tìm bốn nguồn của sim-to-real gap.

Chọn kỹ thuật Sim2Real theo từng nguồn. Dựng cảnh và tham số từ log thật, trong hai tiếng R03 chiều thứ Tư. Rồi nối hai chiều thành một vòng, và ghép tất cả thành phương án sáng thứ Sáu.

Mỗi chặng xong, Minh điền một dòng Phiếu: tích xanh nếu đã chắc, chấm hỏi vàng nếu còn phải đo. Góc bảng là thước sim–thật, khe đỏ ba mươi lăm điểm. Thứ Sáu, mình phải chỉ ra khe đỏ này từ đâu mà có.

Bắt đầu từ gốc: sim tính cái gì?

### 3.2 2. Physics simulation: thế giới ảo tính bước kế tiếp thế nào? (08:39)

> Tên file video: `04_2. Physics simulation: thế giới ảo tính bước kế tiếp thế nào?.mp4` · Wistia ID: `w398jehrge`

Chiều thứ Hai, phòng máy GPU. Simulator, nhìn kỹ, là một hàm. Policy nhận quan sát o, trả hành động a. Bước vật lý nhận a, tích phân theo bước thời gian Δt, xử lý va chạm, ra trạng thái mới s.

Cảm biến ảo nhìn vào s: render ảnh camera, bắn tia LiDAR, ra quan sát kế tiếp. Vòng lặp đi tiếp.

Thư viện Gymnasium gói vòng này vào hai lệnh: reset() để bắt đầu, rồi lặp step(a). Mỗi step trả quan sát mới, reward, hai cờ báo episode đã kết thúc hay bị cắt, và thông tin phụ. Trạng thái s cùng vai với x k mình ước lượng ở Buổi 09, chỉ khác là sim biết chính xác nó. Và môi trường giờ gọi được hàng nghìn lần.

Chạy policy từ reset() tới hết episode, ta được một rollout: chuỗi trạng thái và hành động. Mỗi bước có một reward r. Reward ở bước thứ t được nhân với discount γ mũ t. Tổng có trọng số đó là return J.

Chữ J ở đây không phải Jacobian của Buổi 10.

Ví dụ gắp túi: bốn bước đầu, mỗi bước bị trừ không phẩy một vì chưa gắp được. Tới bước thứ năm, gắp xong, được cộng mười. Với gamma bằng không phẩy chín, bốn khoản phạt cộng lại còn âm không phẩy ba mươi tư. Phần thưởng mười nhân không phẩy chín mũ bốn, còn sáu phẩy năm mươi sáu.

Return bằng 6,22. Vì gamma nhỏ hơn một, reward đến càng sớm càng có giá trị. Bạn tính thử.

Một policy khác gắp xong sớm hơn: chỉ bị trừ không phẩy một ở hai bước đầu, rồi được mười ở bước thứ ba. Vẫn gamma không phẩy chín. J bằng bao nhiêu? Hai khoản phạt là âm không phẩy mười chín.

Phần thưởng mười nhân không phẩy tám mươi mốt, được tám phẩy một. Return 7,91, cao hơn sáu phẩy hai mươi hai lúc nãy. Gắp sớm hai bước thì điểm cao hơn. Gamma tự thưởng cho sự nhanh gọn.

RL biến con số J thành bài học.

Policy có trọng số θ: chạy một rollout, tính J, rồi chỉnh theta theo hướng làm J tăng. Lặp lại hàng triệu lần. J trung bình nhích lên dần, gồ ghề, rồi phẳng.

Khác học bắt chước ở Buổi 11: RL học từ các lượt tương tác và reward, không cần hành động mẫu cho từng bước. Không có demo, vậy cái gì thay chỗ người làm mẫu? Hàng triệu lần thử trong sim, chị ạ. Nên sim phải tính đúng từng bước vật lý.

Bên trong mỗi bước vật lý là ba phép tính. Lực chia khối lượng ra gia tốc. Gia tốc nhân delta t cộng vào vận tốc. Vận tốc mới nhân delta t cộng vào vị trí.

Gia tốc viết là x hai chấm, đừng nhầm với hành động a.

Cập nhật vận tốc trước, rồi dùng vận tốc mới tính vị trí: đó là semi-implicit Euler. Thử với robot nền bốn mươi ki-lô-gam, đẩy sáu mươi niu-tơn, mỗi bước không phẩy không một giây. Gia tốc là một phẩy năm mét trên giây bình phương. Sau một trăm bước, tức một giây, vận tốc đạt một phẩy năm mét trên giây, robot đi được 0,7575 m.

Nghiệm chính xác là không phẩy bảy trăm năm mươi mét. Euler cao hơn bảy phẩy năm mi-li-mét, vì mỗi bước dùng vận tốc cuối bước. Bước nhỏ thì sai số nhỏ. Vậy cho delta t lớn lên để chạy nhanh, sai một chút cũng được?

Minh hỏi màn hình tra cứu.

Tab GPT trả lời gọn: delta t dưới không phẩy không hai giây là ổn cho mọi vật. Mọi vật? Em thử trước khi tin. Với một vật gắn lò xo, bỏ qua cản, tích phân bằng semi-implicit Euler, giới hạn ổn định là delta t nhỏ hơn hai chia ω, với omega bằng căn của k chia m.

Chữ k ở đây là độ cứng lò xo.

Lò xo mười nghìn niu-tơn trên mét, vật một ki-lô-gam: omega bằng một trăm, nên delta t phải dưới không phẩy không hai giây.

Chọn không phẩy không một giây: vật dao động đều, trong khoảng cộng trừ một xăng-ti-mét.

Chọn không phẩy không năm giây: mỗi bước, vị trí vượt quá và bị nhân chừng âm hai mươi ba lần. Tới bước thứ ba, vị trí tính ra đã lệch hơn một trăm mét. Đó là sai số mô phỏng bị khuếch đại, không phải vật thật bay đi. Nói cách khác, mỗi chu kỳ dao động sáu mươi ba mi-li-giây cần ít nhất bốn bước, sai số mới không bị khuếch đại.

Con số của GPT đúng cho vật một ký này thôi. Còn "mọi vật" thì phải kiểm với ngón kẹp. Giờ tới ngón kẹp. Phần chạm túi chỉ nặng không phẩy hai mươi lăm ki-lô-gam, cùng độ cứng mười nghìn niu-tơn trên mét.

Chọn delta t bằng không phẩy không mười lăm giây, nhỏ hơn con số GPT vừa đưa. Sim ổn định, phân kỳ, hay không xác định được? Đáp án là B, phân kỳ. Khối lượng giảm bốn lần, omega tăng gấp đôi, thành hai trăm.

Giới hạn mới chỉ còn không phẩy không một giây. Omega nhân delta t bằng ba, lớn hơn hai. Vật càng nhẹ, giới hạn càng chặt. Không có một delta t cho mọi vật.

Cổ tay nặng bốn ki-lô-gam, số minh hoạ, cùng loại lò xo. Bạn tính giới hạn delta t của nó. Biết ngón kẹp cần dưới mười mi-li-giây, hãy chọn một delta t chung nhỏ hơn cả hai giới hạn. Cổ tay có omega năm mươi, giới hạn không phẩy không bốn giây.

Nhưng tiếp xúc nhanh nhất, ở ngón kẹp, quyết định cho cả cảnh: dưới không phẩy không một. Mình chọn 0,005 s, một nửa giới hạn của ngón kẹp, để chừa lề cho hai tiếp xúc đang xét. Lưu ý, bước vật lý không phải nhịp ra lệnh của policy. Ví dụ policy ra lệnh mỗi bốn bước vật lý, tức năm mươi lần một giây.

Bước vật lý hai trăm héc, policy năm mươi héc, camera ba mươi, LiDAR mười. Mỗi thứ chạy theo nhịp riêng trên cùng một robot. Chỗ khó nhất của sim là lúc chạm.

Kiểu penalty đặt một lò xo ảo giữa hai vật: lực đẩy tỉ lệ với độ lún d. Lún hai mi-li-mét, lực ép hai mươi niu-tơn. Mỗi physics engine giải tiếp xúc một kiểu, nên cùng một cảnh có thể cho kết quả khác nhau. Lực ép sinh ra ma sát, tối đa bằng μ nhân lực ép.

Hai ngón giữ được gói khi hai lần muy nhân lực ép không nhỏ hơn trọng lượng.

Thùng carton một phẩy năm ki-lô-gam, muy không phẩy năm: hai ngón giữ được tối đa hai mươi niu-tơn, trọng lượng chỉ mười bốn phẩy bảy. Hệ số an toàn một phẩy ba mươi sáu. Nhưng muy trong sim là con số người ta gõ tay. Ngoài đời, nó đổi theo từng gói.

Còn túi nilon thì muy bao nhiêu? Mình chưa biết.

Minh hỏi tiếp tab Claude: chọn simulator nào.

Câu trả lời là một dòng thời gian: mỗi công cụ tối ưu cho một việc, tiếp xúc, độ chi tiết cảm biến, hay số cảnh chạy song song. MuJoCo ra đời để giải tiếp xúc nhanh, khi Gazebo còn chạy vật lý chậm trên CPU. Isaac Gym đưa vật lý lên GPU, chạy hàng nghìn bản cùng lúc. Bản kế nhiệm hiện nay là Isaac Lab.

Chọn engine theo việc. MuJoCo và bản GPU MJX hợp với tay máy. Isaac Lab cho huấn luyện RL, Isaac Sim cho mô phỏng cảm biến và dữ liệu tổng hợp. CARLA cho xe tự lái, Gazebo cho robot di động chạy ROS.

Robot của em vừa gắp trong kho, vừa phanh ngoài vỉa hè. Một engine có đủ không? Một engine làm cả hai, hoặc ghép hai engine, chị ạ. Riêng phần gắp túi thì cần tiếp xúc nhanh và chạy song song.

Song song trên GPU mạnh cỡ nào? Rudin và cộng sự cho bốn nghìn không trăm chín mươi sáu robot bốn chân học đi, trên một card RTX A6000. Địa hình phẳng, dưới bốn phút. Địa hình gồ ghề, dưới hai mươi phút.

Và policy ấy chạy được trên robot ANYmal thật.

Dòng một: delta t không phẩy không không năm, bốn nghìn bản trên GPU, khoảng một phẩy bốn giờ. Tích xanh. Nhưng thước vẫn đỏ ba mươi lăm điểm. Sim tính đúng từng bước, sao ra đời thật lại tụt?

### 3.3 3. Sim-to-real gap: cùng policy, hai thế giới, hai kết quả (04:14)

> Tên file video: `05_3. Sim-to-real gap: cùng policy, hai thế giới, hai kết quả.mp4` · Wistia ID: `r8k9pqx0jv`

Sáng thứ Ba. Cùng một policy, trong sim gắp được chín mươi lăm phần trăm, ngoài đời sáu mươi. Khe ấy gọi là sim-to-real gap.

Nó chính là domain gap ở Buổi 04: sim và đời thật là hai phân phối dữ liệu khác nhau. Gap đến từ bốn nguồn.

Thứ nhất, ngoại hình: ánh sáng, bề mặt khác đi làm embedding của ảnh lệch so với lúc học.

Thứ hai, vật lý: ma sát, khối lượng, độ trễ động cơ.

Thứ ba, cảm biến: nhiễu, mất tia, trễ.

Thứ tư, hành vi: người ảo cứ đi theo kịch bản viết sẵn. Nguồn này để dành cho chặng năm. Mỗi nguồn một cách sửa. Việc đầu tiên là chẩn đoán đúng nguồn.

Sim mặc định nhìn phẳng quá. Làm ảnh đẹp như ảnh chụp chắc là hết gap. Bạn nghĩ sao? Làm ảnh sim đẹp như ảnh chụp, có xoá được ba mươi lăm điểm không?

Đáp án là B, chưa chắc. Ảnh đẹp chỉ sửa một trong bốn nguồn. Trong những lần gắp hỏng, camera có nhìn sai túi không em? Log ghi camera phát hiện túi đúng ở mọi lần hỏng, mà túi vẫn tuột.

Ngoại hình không phải thủ phạm chính. Bắt đầu từ vật lý. Túi một phẩy tám ki-lô-gam, trọng lượng mười bảy phẩy bảy niu-tơn. Mỗi ngón ép hai mươi niu-tơn.

Trong sim, muy để mặc định không phẩy tám. Hai ngón giữ được tối đa ba mươi hai niu-tơn, thừa sức. Tài liệu nhà cung cấp ghi muy túi nilon từ không phẩy hai lăm tới không phẩy năm.

Lấy một giá trị trong dải, không phẩy bốn: sức giữ tối đa còn mười sáu niu-tơn, nhỏ hơn trọng lượng, túi tuột. Túi nặng cần muy ít nhất không phẩy bốn bốn, túi nhẹ cần không phẩy hai chín. Trong dải ấy có lần giữ, có lần tuột. Lỗi nằm ở một con số gõ tay.

Vật lý lệch còn kiểu khác. Cùng lệnh đi một phẩy năm mét trên giây, rẽ trái hai mươi độ mỗi giây trong bốn giây. Ngoài đời bánh trượt, động cơ trễ một chút. Sai số nhỏ mỗi bước cộng dồn qua vòng kín, hai quỹ đạo tách dần.

Policy học trong sim không biết mình đang lệch. Nguồn thứ ba là cảm biến. Ở mô hình lý tưởng, tia nào gặp vật trong tầm cũng cho một điểm. LiDAR thật mất tia trên mặt kính và sơn đen, vì kính truyền hoặc phản xạ tia lệch hướng, còn bề mặt tối trả tín hiệu quá yếu.

Nhóm LiDARsim đo điều này trên bài phát hiện xe.

Huấn luyện bằng sim bỏ qua mất tia: mAP ở IoU không phẩy bảy là sáu mươi chín phẩy hai.

Học thêm mô hình mất tia: bảy mươi mốt phẩy sáu.

Dữ liệu thật: bảy mươi lăm phẩy hai. Bắt chước cả chỗ cảm biến hỏng, gap hẹp lại một phần.

Cảm biến thật còn có nhiễu: số đo bằng khoảng cách thật cộng một nhiễu Gauss, độ lệch chuẩn σ. Sigma hai xăng-ti-mét thì chín mươi lăm phần trăm số đo nằm trong cộng trừ bốn xăng-ti-mét.

Rồi độ trễ: số đo tới policy muộn, robot đã đi thêm một đoạn bằng tốc độ nhân thời gian trễ.

Đi một phẩy năm mét trên giây, trễ năm mươi mi-li-giây: lệch bảy phẩy năm xăng-ti-mét.

Bạn tính thử: trễ tám mươi mi-li-giây, robot đi tốc độ tối đa hai mét trên giây. Lệch bao nhiêu? Hai nhân không phẩy không tám, là mười sáu xăng-ti-mét. Nên sim phải thêm nhiễu, mất tia và trễ, với con số đo từ chính cảm biến thật.

Túi tuột sau khi đã kẹp, camera nhìn đúng: nghi trước hết là ma sát. Ngoại hình để sau.

Vỉa hè: tệp cấu hình sim để gia tốc phanh hai phẩy năm, chưa ai đối chiếu với robot. Cũng là vật lý. Chẩn đoán xong, có ba hướng thu hẹp.

Làm sim giống thật hơn, bằng Real2Sim và system identification: chặng bốn.

Làm policy chịu được khác biệt, bằng domain randomization: chặng ba. Hoặc thích nghi bằng một ít dữ liệu thật. Dòng hai, chấm hỏi vàng, vì gia tốc phanh thật chưa đo. Chiều nay xem làm sao cho policy chịu được khe này.

### 3.4 4. Sim2Real: luyện trong nhiều thế giới (05:56)

> Tên file video: `06_4. Sim2Real: luyện trong nhiều thế giới.mp4` · Wistia ID: `jm108ex49l`

Chiều thứ Ba, phòng máy.

Sim2Real có ba dòng kỹ thuật, mỗi kỹ thuật vá lỗ hổng của kỹ thuật trước: domain randomization, dịch ảnh, và mô hình hoá kiểu teacher–student. Khe của mình chủ yếu là vật lý. Bắt đầu từ dòng một. Ý của domain randomization rất gọn.

Mỗi episode, rút một bộ tham số ξ ngẫu nhiên, dựng một thế giới hơi khác. Policy không tối đa return trong một thế giới, mà tối đa return trung bình trên mọi thế giới rút từ phân phối ấy. Nếu điều kiện thật nằm trong dải đã randomize, thì thế giới thật cũng chỉ là thêm một xi nữa. Dải không phủ tới thì không có gì bảo đảm.

Nhóm Tobin chỉ huấn luyện trong sim với texture ngẫu nhiên, mà định vị vật thật sai số một phẩy năm xăng-ti-mét. Nhóm Peng đem ý đó sang vật lý, ngẫu nhiên hoá chín mươi lăm tham số động lực học. Trên robot thật, mạng feed-forward thành công sáu mươi bảy phần trăm khi có domain randomization, và không lượt nào thành công khi bỏ nó. Ngẫu nhiên hoá những gì?

Bốn nhóm: thị giác, vật lý, cảm biến, và cảnh. Với Minh, nặng nhất là ma sát túi. Tài liệu ghi muy túi nilon từ không phẩy hai lăm tới không phẩy năm, chưa ai đo. A, từ không phẩy ba tới không phẩy sáu.

B, từ không phẩy mười lăm tới không phẩy sáu lăm. C, từ không phẩy không năm tới một phẩy năm. Chọn dải nào?

Đáp án là B: phủ trọn khoảng tài liệu ghi, còn lề ở cả hai đầu. A bỏ mất đoạn ma sát thấp nhất, nguy hiểm nhất. C rộng quá, policy phải bảo thủ. Rộng hơn thì chắc hơn chứ?

Sao lại bảo thủ?

Lật ngược điều kiện giữ: lực ép mỗi ngón phải ít nhất bằng trọng lượng túi chia hai lần muy. Nếu biết túi đang cầm có muy không phẩy hai lăm, mỗi ngón cần chừng ba mươi lăm niu-tơn. Nhưng policy không biết muy của túi đang cầm. Nếu yêu cầu giữ được cả túi nặng nhất ở đáy dải B, mô hình tĩnh cho chừng năm mươi chín niu-tơn mỗi ngón.

Phần chênh ấy là cái giá của lề.

Còn dải chạm không phẩy không năm như C: cần chừng một trăm bảy mươi bảy niu-tơn, nhiều khả năng vượt sức chịu của túi. Cả hai con số đều phải đo với tay kẹp và túi thật. Rộng hơn không chắc hơn. Một trăm bảy mươi bảy niu-tơn là bóp nát túi để phòng một thế giới không có thật.

Tay kẹp có ép nổi năm mươi chín niu-tơn không? Túi có chịu nổi không? Em chưa biết chị ạ.

Em ghi vào việc chiều thứ Tư: hỏi đội phần cứng, và đo.

Bạn tính thử với túi nhẹ nhất: một phẩy hai ki-lô-gam, trọng lượng chừng mười một phẩy tám niu-tơn, muy không phẩy hai lăm. Mỗi ngón ép ít nhất bao nhiêu? Một phẩy hai nhân chín phẩy tám mốt, chia không phẩy năm, chừng hai mươi ba phẩy năm niu-tơn mỗi ngón. Ở đáy dải không phẩy mười lăm thì chừng ba mươi chín.

Lực ở cổ tay giúp ước lượng khối lượng khi nhấc túi lên. Ma sát thì khó đo trực tiếp, nên nếu không có thêm tín hiệu, policy vẫn phải phòng đáy dải. Chọn dải bằng tay vẫn phải đoán. ADR, automatic domain randomization, để dải tự mở.

Bắt đầu dải hẹp. Chỉ khi policy đã làm đủ tốt ở biên dải, biên mới được nới thêm một nấc; làm quá kém thì biên có thể thu lại. OpenAI dùng cách này cho bàn tay robot. Trong bài đổi hướng một khối lập phương trên tay thật, dải chỉnh tay đạt trung bình hai phẩy bảy lần đổi hướng đúng liên tiếp.

Cấu hình ADR lớn nhất đạt ba mươi hai. Cho policy nắm chắc quanh không phẩy bốn rồi nới dần, nhưng chặn trần ở dải B. Nới mãi thì lại rụt rè. Dòng thứ hai, dịch ảnh.

RCAN đưa cả ảnh sim lẫn ảnh thật về một dạng chuẩn, rồi policy chỉ nhìn dạng chuẩn ấy. Trước khi fine-tune bằng dữ liệu thật, robot gắp thành công bảy mươi phần trăm. Sau năm nghìn lần gắp thật, chín mươi mốt; trong khi QT-Opt cần năm trăm tám mươi nghìn lần gắp thật để đạt tám mươi bảy. Đây mới là làm ảnh đẹp đúng cách.

Nhưng nó chỉ sửa nguồn ngoại hình. Dòng thứ ba, teacher–student.

Trong sim, teacher học bằng RL và được nhìn thấy những thứ chỉ sim biết: ma sát, khối lượng. Student chỉ nhận lịch sử cảm biến gần nhất, như góc khớp và lực ở ngón, rồi học đoán lại một véc-tơ ẩn z mã hoá các thông số ấy, và làm theo hành động của teacher. Chính student lên robot thật.

RMA dùng cách này cho robot bốn chân: từ lịch sử chuyển động và lệnh, student suy ra một véc-tơ ẩn phản ánh địa hình, tải trọng, để thích nghi ngay khi chạy, không cần fine-tune. Với tay kẹp, có thể cho student nhận dấu hiệu túi bắt đầu trượt, để kẹp vừa đủ theo từng túi. Ý tưởng, chưa kiểm. Ghi lại, để sau.

Câu hỏi chốt chặng. Ngoài đời túi nilon hay tuột, camera vẫn phát hiện túi đúng. Ưu tiên gì trước? A, dịch ảnh bằng GAN.

B, đo muy thật rồi randomize quanh dải đo. C, teacher–student cho student đoán muy khi chạy. Đáp án là B. Nhận thức đã đúng, lỗi nằm ở vật lý, nên dịch ảnh không giúp.

Teacher–student cũng nhắm vào vật lý, nhưng student chỉ học trên dải sim đã cho. Dải sai thì đoán cũng sai. Nên đo và randomize là bước đầu. Vậy chiều mai em đo gì trên R03?

Ma sát túi nilon, quãng phanh, và hỏi lực kẹp chị ạ.

Dòng ba em để chấm hỏi: dải ma sát vẫn dựa trên tài liệu.

### 3.5 5. Real2Sim: dựng thế giới ảo từ dữ liệu thật (06:31)

> Tên file video: `07_5. Real2Sim: dựng thế giới ảo từ dữ liệu thật.mp4` · Wistia ID: `ucc7184f8y`

Sáng thứ Tư. Cảnh kho trong sim là mình tự xếp hộp, tự gõ số mặc định. Nó giống kho thật đến đâu, chính mình cũng không biết.

Chặng bốn đi chiều ngược lại: Real2Sim, dựng thế giới ảo từ dữ liệu thật.

Bắt đầu từ một log: ảnh camera, điểm LiDAR, tư thế robot gắn mốc thời gian như Buổi 06. Từ đó dựng nền tĩnh ba chiều, rồi tách người và xe thành lớp riêng nhờ các track của Buổi 08. Tiếp theo gán vật lý, đo trực tiếp hoặc ước lượng bằng system identification.

Cuối cùng chạy lại và đổi tham số: dịch xe, đổi tốc độ, chèn thêm người. Một log sự cố thành nhiều kịch bản. NeRF biểu diễn cả cảnh bằng một mạng MLP. Hỏi mạng một điểm và một hướng nhìn, nó trả về màu và mật độ tại đó.

Sigma ở đây là mật độ, khác sigma của nhiễu. Để vẽ một pixel, lấy mẫu dọc tia từ camera. Màu pixel là tổng màu các mẫu, nhân độ đục, nhân phần ánh sáng còn lọt qua các mẫu phía trước. Ảnh góc mới rất thật.

Nhưng mỗi pixel gọi mạng hàng trăm lần, nên bản NeRF gốc mất chừng ba mươi giây một khung trên GPU V100. Ba mươi giây một khung, mà camera robot chạy ba mươi khung một giây. Luyện hàng triệu episode thì không kịp. Gaussian splatting bỏ mạng đi.

Cảnh là hàng triệu khối Gaussian, mỗi khối có màu và độ đục, chiếu lên ảnh bằng ma trận camera của Buổi 06. Các khối trộn từ gần đến xa, cùng kiểu công thức như NeRF. Mỗi khối sau chỉ nhận phần ánh sáng còn lọt qua các khối trước; trong ví dụ này khối gần góp không phẩy bốn lăm. Ba khối này cho pixel sáng 0,634.

Chiếu và trộn Gaussian trên GPU nhanh hơn hẳn. Trên bộ dữ liệu Mip-NeRF360, Mip-NeRF360 vẽ không phẩy không sáu khung một giây. 3DGS vẽ một trăm ba mươi tư khung, nhanh hơn hai nghìn lần, mà chất lượng ảnh gần như ngang. Thử tay.

Một pixel có hai khối.

Khối A ở gần: độ đục không phẩy sáu, sáng không phẩy năm.

Khối B ở xa: độ đục không phẩy năm, sáng một. Nền phía sau đen. Pixel sáng bao nhiêu? Khối A góp không phẩy ba, còn lọt không phẩy bốn.

Khối B góp một nhân không phẩy năm nhân không phẩy bốn, là không phẩy hai. Tổng không phẩy năm.

Đảo lại cho khối sáng ở gần: không phẩy năm cộng không phẩy mười lăm, thành không phẩy sáu lăm. Cùng hai khối, thứ tự gần xa đổi kết quả. Có ba cách dựng. Mesh tam giác tính va chạm được, nhưng ảnh kém chi tiết.

NeRF cho ảnh thật nhưng chậm. Gaussian splatting chạy thời gian thực, nhưng hình học không chuẩn. Ngón kẹp chạm túi cần bề mặt rõ ràng, nên va chạm tính trên mesh. Còn ảnh camera thấy thì phủ bằng Gaussian.

Nhưng bản dựng chỉ tốt gần chỗ đã quay. Trong UniSim, chạy bộ phát hiện trên ảnh dựng lại đúng quỹ đạo, mAP bốn mươi phẩy hai, gần với ảnh thật. Lệch sang làn bên hai mét, mAP tụt còn ba mươi bảy. Ảnh dựng lại ở chỗ camera chưa từng đi qua là ảnh đoán.

Quét đoạn vỉa hè nhà ăn một lần không có nghĩa là cho robot đi đâu cũng được. Chỉ tin gần đường đã quay. Gán vật lý bằng cách nào?

System identification: chỉnh tham số λ sao cho quỹ đạo trong sim khớp quỹ đạo đo được, tổng bình phương sai lệch nhỏ nhất.

Với R05, bản sim của nhóm bên cạnh để gia tốc phanh hai phẩy năm: dừng ở không phẩy tám mét, trong khi thật là một phẩy ba ba. Nếu phanh đều và đo từ lúc phanh ăn,

lời giải gọn: lambda bằng v bình phương chia hai lần quãng dừng. Muốn tách cả độ trễ thì khớp cả quỹ đạo theo thời gian. Từ năm hai nghìn mười chín, SimOpt và BayesSim học cả phân phối lambda từ rollout thật. Actuator net học phần động cơ mà phương trình bỏ sót.

Swift chỉ cần chừng năm mươi giây bay thật để học phần chênh, rồi thắng tay đua drone vô địch. Bạn tính thử.

Một lần phanh khác: robot đang đi hai mét trên giây, từ lúc bắt đầu giảm tốc đều tới khi dừng đi thêm một phẩy sáu mét. Lambda bằng bao nhiêu? Bốn chia ba phẩy hai, bằng 1,25 m/s². Phanh yếu hơn thì quãng dừng dài hơn.

Chiều thứ Tư, hai tiếng với R03 trên đoạn vỉa hè đã rào. Từ hai mét trên giây, robot dừng sau một phẩy ba ba mét. Bốn chia hai phẩy sáu sáu, xấp xỉ một phẩy năm mét trên giây bình phương. Vậy mà bản sim của nhóm bên cạnh vẫn để hai phẩy năm.

Mốc thời gian trong log cho thấy từ lúc LiDAR thấy vật đến lúc lệnh phanh phát ra chừng năm mươi mi-li-giây. Đó mới là một đoạn của chuỗi trễ; dải không tới tám mươi vẫn còn lề. Trong kho, Minh đặt từng túi nilon lên tấm mặt ngón kẹp rồi nghiêng dần tới lúc túi bắt đầu trượt.

Ma sát tĩnh, cả túi khô lẫn ẩm: từ không phẩy hai lăm tới không phẩy năm. Túi ẩm chỉ không phẩy hai lăm, đúng đầu dưới mà phương án A hôm qua bỏ mất. Còn năm mươi chín niu-tơn thì phải chờ đội phần cứng. Hôm nay mình chỉ đo, chưa chạy policy nào trên robot.

Đo được một phẩy năm rồi. Vậy em đặt cứng con số đó vào sim là xong à? A, đặt cứng một phẩy năm. B, randomize rộng như chưa đo.

C, lấy tâm ở một phẩy năm và randomize hẹp quanh nó. Bạn chọn gì? Đáp án là C. Một phẩy năm mới đo trên một mặt đường, một buổi chiều, một robot.

Mặt ướt, chở nặng, hay robot khác thì lệch đi một chút: A bỏ sót. Randomize rộng như B thì policy lại rụt rè như ở chặng ba. Real2Sim đặt tâm, Sim2Real phủ phần còn lại.

Dòng bốn: ma sát và phanh đã có số đo, trễ nằm trong dải. Nhiễu và lực kẹp còn chấm hỏi. Khe vẫn còn đó. Chỉ là giờ mình biết phần vật lý của nó bằng số đo, không phải bằng đoán.

Mai thử biến chính sự cố xe đạp thành bài kiểm tra.

### 3.6 6. Hai chiều gặp nhau: một sự cố thành cả bộ thử (06:27)

> Tên file video: `08_6. Hai chiều gặp nhau: một sự cố thành cả bộ thử.mp4` · Wistia ID: `13fersco9q`

Thứ Năm. Mình vẫn còn log sự cố xe đạp. Một lần suýt va, chắc dùng được nhiều hơn một lần.

Dựng lại sự cố bằng Real2Sim: nền là mesh và Gaussian, xe đạp là một lớp riêng. Đó là một digital twin của đoạn vỉa hè.

Rồi đổi: một bản tăng tốc xe đạp lên sáu mét trên giây, hai bản khác đổi mưa và ánh sáng. Mỗi biến thể là một bài thử cho policy mới. Đổi xe đạp thì thoải mái. Robot vẫn đi gần đường cũ, đúng vùng bản dựng còn tin được.

Có log rồi thì đơn giản: replay, thay bộ phanh cũ bằng bộ phanh mới. Thế là đủ thử. Bộ mới biết quãng phanh dài hơn nên phanh sớm hơn. Em replay với bộ đó.

Chiếc xe đạp phía sau có biết robot đã phanh sớm không? A, có, vì log ghi cả hai. B, không, nó lặp đúng chuyển động đã ghi. C, có, nếu tăng tốc độ phát.

Bạn chọn gì? B ạ. Xe đạp trong log chỉ đi lại đúng đường đã ghi, không biết robot đã đổi cách phanh.

Đó là replay: các tác nhân khác chạy vòng hở, đúng như log. Robot phanh sớm, xe đạp phía sau vẫn lao theo đường cũ, và đâm vào đuôi. Va chạm này đến từ chỗ xe sau không phản ứng. Replay một mình chưa phân xử được bộ phanh mới.

Resimulation lấy vị trí và tốc độ ban đầu của xe đạp từ track Buổi 08,

rồi cho nó một luật phản ứng: thấy robot chậm thì chậm theo. Trong lượt minh hoạ này, không còn va chạm. Thử policy mới đúng cách là thử vòng kín. Buổi 13 sẽ đi sâu vào đó.

Sim còn cho một thứ đời thật không cho: nhãn xuất thẳng từ trạng thái bên trong. Box thì người gán được, nhưng chậm. Mask từng pixel thì rất chậm. Độ sâu từng pixel, hay vận tốc chính xác của xe đạp, thì người không gán nổi.

Sim biết sẵn, vì chính nó tạo ra cảnh. Thường dùng dữ liệu tổng hợp để pre-train, rồi fine-tune bằng một ít dữ liệu thật, như ví dụ ảnh game ở Buổi 04.

Một cảnh hiếm khác: trẻ chạy ra từ sau xe đỗ ở vỉa hè nhà ăn.

Quét tham số: tốc độ trẻ năm mức, khoảng cách xuất hiện bốn mức, ánh sáng ba mức, mưa hai mức. Một trăm hai mươi kịch bản. Đội xe tự lái dùng đúng cách này trong CARLA, chỉ khác khoảng cách tính theo thang ô tô.

Bạn tính thử: thêm tham số sương mù hai mức, có và không. Bộ thử có bao nhiêu kịch bản? Mỗi kịch bản cũ tách làm hai. Một trăm hai mươi nhân hai, là hai trăm bốn mươi.

Tham số nhân với nhau, không cộng. Trước khi chạy, lọc những tổ hợp không thể xảy ra, như trẻ xuất hiện bên trong thân xe đỗ. Ghi lý do lọc, và giữ lại những ca khó mà vẫn hợp lý. Mỗi lượt lưu đủ cấu hình và seed, quan sát,

lệnh, tư thế, và các sự kiện: lúc thấy vật, lúc ra lệnh phanh, lúc va chạm. Lượt này tia LiDAR mất ở góc xe đỗ, nên robot thấy trẻ muộn, rồi mới phanh. Chỉ giữ kết quả cuối thì mình mất cả chuỗi nguyên nhân. Giữ cấu hình, seed, trạng thái đầu, phiên bản simulator và policy, lượt lỗi chạy lại cho cùng chuỗi sự kiện.

Gộp hàng trăm lượt như thế thành một thước đo so sánh hai bản là việc của Buổi 13.

Nối hai chiều lại thành vòng Real2Sim2Real: quét môi trường thật, dựng digital twin, luyện RL trong bản sao có randomize, chạy trên robot thật, rồi log mới quay về sửa bản sao.

Vòng của mình: chiều thứ Tư đã đo và quét kho, vỉa hè. Tiếp theo là dựng bản sao, luyện gắp, chạy R03 có người giám sát, rồi log mới quay về sửa muy và lambda.

RialTo quét bằng điện thoại, dựng bản sao rồi luyện RL: khi có xáo trộn, tỉ lệ thành công trung bình cao hơn chừng sáu mươi bảy phần trăm so với các cách đối chiếu, trên tám tác vụ.

ACDC đi hướng khác: thay vì một bản sao y hệt, dựng nhiều digital cousin, những cảnh na ná nơi thật.

Minh hỏi thêm tab GPT: world model có thay được physics engine không?

GPT đáp chắc nịch: có. World model dự đoán diễn biến sau một hành động. Loại sinh video vẽ ra khung kế tiếp; V-JEPA 2-AC ở Buổi 11 dự đoán biểu diễn của cảnh tương lai. Phanh hay rẽ trái cho hai tương lai khác nhau.

Từ Ha và Schmidhuber năm hai nghìn mười tám, tới GAIA-1, rồi Cosmos và Genie 3. Buổi 11 đã gặp ý này ở mức khái niệm. Nhưng nó học từ dữ liệu, nên có thể sai vật lý đúng ở những ca chưa từng thấy. Nó vẽ được cả tương lai.

Sao không cho nó chấm luôn policy của em? Vì nó có thể sai đúng ở ca hiếm em cần chấm nhất. Em dùng nó để sinh kịch bản, còn trọng tài phải là thứ đo được. Trong ví dụ này, bộ phanh mới vượt qua một trăm mười tám trên một trăm hai mươi kịch bản sim giữ riêng để kiểm tra, khoảng chín mươi tám phần trăm.

Phòng kinh doanh nhắn: tuần sau cho ra đường nhé? Con số đẹp thật. Gật đầu được chưa nhỉ? A, sẵn sàng ra đường.

B, chỉ tốt trên phân phối của sim, cần kiểm tra ngoài đời. C, cần tăng độ phân giải ảnh. Đáp án là B. Chín mươi tám phần trăm đo trên đúng phân phối mà sim sinh ra.

Phần đời thật nằm ngoài phân phối ấy thì chưa ai thử.

Em nhắn lại phòng kinh doanh: chưa ạ, phải qua một vòng thử ngoài đời đã. Vậy sim đáng tin khi nào? Muốn dùng sim để chọn policy, phải đối chiếu điểm và thứ hạng với một số

lượt chạy thật: bản nào hơn trong sim thì cũng nên hơn trên robot. Thứ hạng đảo thì sim dù đẹp cũng dẫn mình chọn nhầm. Nhóm SIMPLER dựng môi trường Real2Sim khớp hình ảnh. Trên ba tác vụ Google Robot, tương quan Pearson trung bình giữa điểm sim và kết quả thật là không phẩy chín hai bốn.

Chấm bằng sai số hành động vòng hở thì tương quan chỉ không phẩy ba linh tám. Dòng năm điền xong. Còn sim của mình xếp hạng có giống ngoài đời không, mình chưa đo được.

### 3.7 7. Ghép lại: một phương án, chưa phải kết quả (02:43)

> Tên file video: `09_7. Ghép lại: một phương án, chưa phải kết quả.mp4` · Wistia ID: `y4ma3zieng`

Em trình bày đi. Phương án có năm bước.

Một: đo.

Chiều thứ Tư trên R03, em đo ma sát túi và quãng phanh: lambda bằng một phẩy năm.

Hai: dựng kho và vỉa hè, mesh cho va chạm, Gaussian cho hình ảnh.

Ba: randomize muy từ không phẩy mười lăm tới không phẩy sáu lăm, phanh lấy tâm một phẩy năm, dải hẹp. Chưa biết ma sát của túi đang cầm, policy phải kẹp chừng năm mươi chín niu-tơn. Tay kẹp có chịu nổi không, em đang chờ đội phần cứng.

Bốn: luyện song song bốn nghìn bản trên GPU, thử trên bộ kịch bản xe đạp và trẻ chạy ra, bằng resimulation.

Năm: chạy thật trên R03 có người giám sát, log quay về sửa bản sao. Phương án này đã chạy trên robot chưa em? Chưa ạ. Đây là phương án.

Con số đo được chỉ có ma sát, quãng phanh và độ trễ đọc từ log chiều thứ Tư. Tốt. Chị cần đúng câu đó.

Trước khi chị duyệt: bốn sự cố tuần này là túi tuột, phanh hụt, xe đạp đâm đuôi khi replay, và bộ nhận diện nhầm vì loá. Mỗi sự cố nguồn nào, sửa bằng gì? Bạn thử ghép cùng Minh. Một và hai là vật lý.

Túi tuột thì đo ma sát rồi randomize quanh dải đo. Phanh hụt thì system identification.

Ba là hành vi: phải resimulation với tác nhân phản ứng.

Bốn là ngoại hình: dịch ảnh, hoặc randomize texture và ánh sáng. Cảm biến tuần này không phải nguồn chính, nhưng trễ và nhiễu vẫn nằm sẵn trong bước randomize. Tóm lại. Sim là một hàm của trạng thái, hành động và delta t, và delta t có trần.

Gap có bốn nguồn. Sim2Real làm policy chịu được khác biệt. Real2Sim kéo sim về gần đời thật. Mỗi nhánh trả lời một câu hỏi, và mỗi thế hệ vá lỗ hổng của thế hệ trước.

Trong cả Track 4, mô phỏng là nơi policy luyện tập. Nhưng kết luận cuối cùng vẫn phải đo trên robot thật. Chị chạy lại được cả lượt tốt lẫn lượt lỗi. Phương án nghe được.

Nhưng khi chạy xong, làm sao chị biết bản mới thật sự tốt hơn bản cũ? Trên robot, không phải trên điểm sim. Em chưa có thước đo đó, chị ạ. Buổi mười hai đã cho robot một thế giới ảo, chạy hàng nghìn lượt mà robot thật không hỏng.

Còn thiếu một thước đo: bản mới có tốt hơn không. Replay là vòng hở, điểm sim chưa chắc xếp hạng đúng. Cần đo vòng kín, để chọn giữa hai policy bằng bằng chứng. Tuần sau, mình bắt đầu từ đúng câu hỏi đó.

## 4. Lab Assignment

> Mục Lab Assignment tồn tại trong khóa học nhưng nội dung yêu cầu nộp bài cần đăng nhập và thao tác nộp; không trích text vào file này. Xem trực tiếp mục Lab Assignment của ngày tương ứng trên web.
