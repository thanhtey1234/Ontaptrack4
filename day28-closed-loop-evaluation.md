# Day 28: Closed-Loop Evaluation & Improvement — Đánh giá vòng kín (Buổi 13)

> Nguồn: web học tập hiện tại — AI.20K - cohort 5 (L3-4) · Track 4 · Perception · Day 28
> Ngày crawl: 15/12/2026 (Asia/Saigon) · Gồm: Slide PDF (70 trang) + 8 video transcript + Lab Assignment (ghi chú)
> File PDF slide: `day13-danh-gia-vong-kin.pdf`

## Mục lục

- [1. Danh mục bài giảng](#1-danh-mục-bài-giảng)
- [2. Slide bài giảng (text trích từ PDF)](#2-slide-bài-giảng-text-trích-từ-pdf)
- [3. Transcript video bài giảng](#3-transcript-video-bài-giảng)
- [4. Lab Assignment](#4-lab-assignment)

## 1. Danh mục bài giảng

| # | Nội dung | Loại | Thời lượng |
|---|----------|------|------------|
| 0 | Slide bài giảng | pdf | — |
|  | 1. Điểm đẹp hơn, nhưng robot có tốt hơn không? | video | 02:44 |
|  | 2. Phần mềm mới nhìn đúng hơn không, trên đúng những gì đã xảy ra? | video | 04:48 |
|  | 3. Điểm trên nhật ký, điểm khi xe tự lái | video | 04:53 |
|  | 4. Một con số chỉ có nghĩa khi đi kèm số lượt | video | 03:48 |
|  | 5. Dựng lại tình huống hiếm, có chủ đích | video | 04:19 |
|  | 6. Khi xe và người khác biết phản ứng | video | 02:36 |
|  | 7. Điểm vòng hở đẹp vẫn bị chặn | video | 03:47 |
|  | 8. Thứ Sáu: lỗi về đúng khối, về lại dữ liệu | video | 04:20 |
|  | Khảo sát trải nghiệm học video bài giảng | form | — |
|  | Lab Assignment | assignment | — |
|  | day13-danh-gia-vong-kin.pdf | pdf | — |

## 2. Slide bài giảng (text trích từ PDF)

> Trích text trực tiếp từ PDF `day13-danh-gia-vong-kin.pdf` (70 trang) trên web hiện tại bằng trình đọc PDF của trang. Định dạng gốc là slide; ở đây giữ nguyên thứ tự trang và nội dung chữ, đã gọn dòng để đọc trong markdown. Hình minh họa không trích được thành chữ.

### Trang 1

AI20K · L3–L4 · TRACK 4 · BUỔI 13

Đánh giá robot từ mô phỏng đến vận

hành

Vòng hở (open loop), vòng kín (closed loop) và bốn mức đánh

giá (evaluation)

VinUniversity · 15/12/2026

### Trang 2

CHƯƠNG A · BỨC TRANH TỔNG THỂ

Robot có tiến bộ sau khi chạy thử?

Buổi 12 tạo lượt chạy trong mô phỏng. Buổi 13 chọn cách đo trong mô phỏng và ngoài thực tế.

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Xét một nhiệm vụ có kết quả quan sát được.

AI20K · L3–L4 · Track 4 · Buổi 13

2 / 70

### Trang 3

Một lượt giao kiện trong khuôn viên

Robot bánh xe có tay gắp lấy kiện ở kệ, đi qua lối chung rồi đặt kiện vào tủ.

Hành trình

Kệ hàng

→

lối chung

→

tủ nhận

Auledas · ER-FLEX, đế di động có tay gắp · CC BY 4.0

Hành trình này có thể diễn ra trong hai môi trường.

AI20K · L3–L4 · Track 4 · Buổi 13

3 / 70

### Trang 4

Simulation tái hiện nơi robot chạy

Ảnh CARLA 0.9.15 · CVC / UAB

Mô phỏng (Simulation) tái hiện môi

trường để hệ thống chạy thử.

CARLA tái hiện đường phố cho

nghiên cứu lái tự hành.

Sau mô phỏng, cần quan sát cách robot hoạt động ngoài thực tế.

AI20K · L3–L4 · Track 4 · Buổi 13

4 / 70

### Trang 5

Real World có điều kiện vận hành thật

Môi trường thật (Real World) có mặt

đường, người qua lại và tải hàng

thực tế.

Starship từng giao đồ ăn tại khuôn

viên Oregon State University.

Blake Brown / Oregon State University · CC BY-SA 2.0

Có thể đưa kết quả thử trong mô phỏng ra môi trường này.

AI20K · L3–L4 · Track 4 · Buổi 13

5 / 70

### Trang 6

Sim2Real chuyển từ mô phỏng ra thật

Sim2Real đưa thứ đã xây trong mô phỏng sang robot hoặc dữ liệu thật.

Mô phỏng · Nơi học chính sách

Robot thật · Nơi dùng chính sách

Jiang và cộng sự · TRANSIC · Trích Hình 1 · CC BY 4.0

Ví dụ: chính sách lắp ráp học trong mô phỏng, được chỉnh thêm bằng thao tác sửa của người trên

robot thật.

AI20K · L3–L4 · Track 4 · Buổi 13

6 / 70

### Trang 7

Real2Sim đưa tình huống thật vào mô phỏng

Real2Sim dùng dữ liệu thật để dựng môi trường hoặc tái hiện một tình huống trong mô phỏng.

Memmel và cộng sự · ASID · Hình 2 · CC BY 4.0

Bước 3 dùng dữ liệu thật để xác định trọng tâm, vị trí thanh và cập nhật mô phỏng.

AI20K · L3–L4 · Track 4 · Buổi 13

7 / 70

### Trang 8

RialTo kết nối hai chiều

Mike Grimmett / MIT CSAIL · MIT News · CC BY-NC-ND

Nhóm RialTo quét cảnh thao tác

thật, tái dựng cảnh để luyện trong

mô phỏng rồi đưa kết quả trở lại tay

máy.

Cả hai môi trường cần một cơ chế nhận quan sát và phát lệnh.

Nguồn: Bài báo RialTo · RSS 2024

AI20K · L3–L4 · Track 4 · Buổi 13

8 / 70

### Trang 9

Một khối AI / robot policy cho hai môi trường

Chính sách (policy) nhận quan sát, như ảnh tủ, và trả lệnh, như tiến hoặc dừng.

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Sim2Real

Real2Sim

quan sát

lệnh

quan sát

lệnh

AI / robot policy

Open loop · Closed loop

Hai vòng khác nhau ở việc bộ điều khiển có dùng phản hồi từ đầu ra.

AI20K · L3–L4 · Track 4 · Buổi 13

9 / 70

### Trang 10

Evaluation trả lời robot làm tốt đến đâu

Đánh giá (evaluation) dùng chỉ số (metric) để trả lời một câu hỏi cụ thể về kết quả.

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Sim2Real

Real2Sim

quan sát

lệnh

quan sát

lệnh

AI / robot policy

Open loop · Closed loop

Evaluation

Bao nhiêu lượt đưa đúng kiện vào đúng tủ?

AI20K · L3–L4 · Track 4 · Buổi 13

10 / 70

### Trang 11

Cùng nhiệm vụ, hai cách lấy bằng chứng

Cùng việc giao kiện, mỗi câu hỏi cần một loại bằng chứng.

Ảnh ghi sẵn

Quan sát đã lưu

Đầu ra mới

Thấy kiện?

So với nhãn

Robot đang chạy

Quan sát mới

Lệnh tác động

Cảnh thay đổi

Giao được?

Chương B theo dõi đường đi của tín hiệu sau khi phát lệnh.

AI20K · L3–L4 · Track 4 · Buổi 13

11 / 70

### Trang 12

CHƯƠNG B

Open loop và closed loop

Robot bị lệch ở đoạn rẽ. Lệnh tiếp theo có đổi theo vị trí mới?

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Sim2Real

Real2Sim

quan sát

lệnh

quan sát

lệnh

AI / robot policy

Open loop · Closed loop

Evaluation

Câu trả lời nằm ở đường phản hồi về bộ điều khiển.

AI20K · L3–L4 · Track 4 · Buổi 13

12 / 70

### Trang 13

Đọc một sơ đồ điều khiển

Bộ điều khiển (controller) phát lệnh cho hệ thống. Lệnh làm robot chuyển động trong môi trường.

Controller

Phát lệnh

Hệ / môi trường

Thực thi lệnh

Đầu ra

Kết quả quan sát

Vị trí sau chuyển động là một đầu ra có thể đo.

AI20K · L3–L4 · Track 4 · Buổi 13

13 / 70

### Trang 14

Open loop giữ lệnh theo trình tự đã đặt

Trong open loop, đầu ra của hệ không được đưa về bộ điều khiển.

Mục tiêu

Controller

Bộ điều khiển

Lệnh

Hệ / môi trường

Robot và nơi chạy

Tạo ra

Đầu ra

Ví dụ vị trí robot

Không quay về

Lệnh theo trình tự đã đặt

Có thể quan sát kết quả để đánh giá sau lượt.

Nguồn: Åström và Murray · Feedback Systems, Ch. 1

AI20K · L3–L4 · Track 4 · Buổi 13

14 / 70

### Trang 15

Máy nướng bánh theo hẹn giờ

Máy nướng hẹn giờ gia nhiệt trong thời gian đặt trước rồi ngắt.

SimonTrew · Wikimedia Commons · CC BY-SA 3.0

Núm hẹn giờ

→

dây nhiệt

Hết thời gian đặt, máy ngắt gia nhiệt.

Độ vàng của lát bánh không đi vào bộ hẹn giờ.

AI20K · L3–L4 · Track 4 · Buổi 13

15 / 70

### Trang 16

Robot có thể chạy một đoạn theo thời gian

Bánh trượt, đế vẫn theo lịch.

Open loop

Nhiễu đẩy lệch

Lệch tăng dần

Ví dụ vòng hở

Muốn sửa hướng theo vị trí hiện tại, cần đường phản hồi.

Tay máy lặp quỹ đạo đã dạy

Băng tải chạy theo nhịp

Đế tiến đúng số giây

AI20K · L3–L4 · Track 4 · Buổi 13

16 / 70

### Trang 17

Closed loop cập nhật lệnh theo phản hồi

Trong closed loop, đầu ra đo được hoặc trạng thái môi trường được phản hồi về bộ điều khiển.

Mục tiêu

Controller

Bộ điều khiển

Lệnh

Hệ / môi trường

Robot và nơi chạy

Tạo ra

Đầu ra

Ví dụ vị trí robot

Cảm biến

Phản hồi

Bộ điều khiển dùng phản hồi để quyết định lệnh tiếp theo.

Nguồn: Åström và Murray · Feedback Systems, Ch. 1

AI20K · L3–L4 · Track 4 · Buổi 13

17 / 70

### Trang 18

Điều hoà điều chỉnh theo nhiệt độ phòng

Bộ điều khiển đổi công suất theo nhiệt độ đo được.

Cảm biến

→

bộ điều khiển

→

máy nén

Nhiệt độ đo được là phản hồi.

Dinkun Chen · Bộ điều khiển Daikin · CC BY-SA 4.0

Vị trí robot có thể đóng vai trò tương tự nhiệt độ phòng.

AI20K · L3–L4 · Track 4 · Buổi 13

18 / 70

### Trang 19

Robot dùng vị trí mới để sửa hướng

Controller sửa lái theo độ lệch đo được.

Closed loop

Nhiễu đẩy lệch

Trở về đường dự kiến

Ví dụ vòng kín

Đường phản hồi quyết định thông tin mà bộ điều khiển nhận ở bước sau.

Giữ làn khi lái tự hành

Robot kho bám vạch

Tay gắp chỉnh theo camera

AI20K · L3–L4 · Track 4 · Buổi 13

19 / 70

### Trang 20

Đường tín hiệu trong hai vòng

Open loop

Controller

Hệ / cảnh

Đầu ra

Lệnh truyền sang hệ

Đầu ra dừng tại đây

Closed loop

Controller

Hệ / cảnh

Đầu ra

Lệnh truyền sang hệ

Phản hồi về controller

Ở vòng kín, đầu ra đo được quay về bộ điều khiển.

AI20K · L3–L4 · Track 4 · Buổi 13

20 / 70

### Trang 21

Cùng nhiễu, hai kết quả di chuyển

Open loop

Nhiễu đẩy lệch

Lệch tăng dần

Closed loop

Nhiễu đẩy lệch

Trở về đường dự kiến

Minh hoạ với phản hồi đủ chính xác và điều khiển phù hợp.

AI20K · L3–L4 · Track 4 · Buổi 13

21 / 70

### Trang 22

Khi nào chọn mỗi cách điều khiển?

Open loop

Closed loop

Dùng khi

Lặp, ít nhiễu

Cảnh đổi

Đời thường

Máy giặt hẹn giờ

Điều hoà

Robot

Lặp quỹ đạo cố định

Tránh người, gắp vật

Ưu điểm

Đơn giản, rẻ

Sửa được sai lệch

Nhược điểm

Không tự sửa

Cần cảm biến

Lối đông cần vòng kín.

AI20K · L3–L4 · Track 4 · Buổi 13

22 / 70

### Trang 23

Robot AI lấy quan sát mới sau mỗi hành động

Khi robot dừng, vị trí và ảnh tiếp theo thay đổi. Policy nhận quan sát mới để trả lệnh tiếp.

Quan sát

Ảnh, vị trí

AI / robot policy

Hành động

Tiến, dừng, gắp

Môi trường

Lối đi, kiện hàng

Đọc quan sát

Đổi trạng thái

Quan sát mới

Muốn chấm lượt này, cần phân biệt nhận biết, lệnh và kết quả giao.

AI20K · L3–L4 · Track 4 · Buổi 13

23 / 70

### Trang 24

Thấy đúng người, vì sao vẫn giao trễ?

Nhận biết

Thấy người

Hành động

Dừng đúng lúc

Kết quả

Giao muộn

Chương C tách các câu hỏi thành bốn mức đánh giá.

AI20K · L3–L4 · Track 4 · Buổi 13

24 / 70

### Trang 25

CHƯƠNG C

Bốn mức đánh giá robot

Robot thấy đúng người nhưng giao trễ. Cần đo phần nào của hệ?

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Sim2Real

Real2Sim

quan sát

lệnh

quan sát

lệnh

AI / robot policy

Open loop · Closed loop

Evaluation

Evaluation sẽ tách chất lượng đầu ra của từng khối và kết quả vận hành.

AI20K · L3–L4 · Track 4 · Buổi 13

25 / 70

### Trang 26

Bốn mức trả lời bốn câu hỏi

Nhận thức (perception), chính sách (policy), tác vụ (task) và hệ thống (system) là bốn mức được

chấm.

Perception

Nhìn và định vị

Policy

Dự đoán lệnh

Task

Hoàn thành việc

System

Duy trì dịch vụ

AI20K · L3–L4 · Track 4 · Buổi 13

26 / 70

### Trang 27

Perception đo robot nhìn và định vị

System

Task

Policy

Perception

Câu hỏi

Thấy gì, đang ở đâu?

Metric

mAP, IoU, ATE, RPE

Cách đo

So với nhãn

Ví dụ

COCO, KITTI, EuRoC

Perception (nhận thức) diễn giải dữ liệu cảm biến.

AI20K · L3–L4 · Track 4 · Buổi 13

27 / 70

### Trang 28

Hộp và mặt nạ ghi nhận cùng một người

Detection khoanh hộp vật thể. Segmentation gán nhãn (annotation) từng điểm ảnh để tạo mặt nạ.

Detection · Hộp quanh người

Segmentation · Mặt nạ người

Nick Webb · Ảnh CC BY 2.0 · Nhãn COCO Consortium · CC BY 4.0

Cả hai có thể đối chiếu với nhãn (label) trên ảnh đã ghi.

Nguồn: COCO · Detection · Segmentation

AI20K · L3–L4 · Track 4 · Buổi 13

28 / 70

### Trang 29

IoU và mAP trong đánh giá nhận thức

Nhãn chuẩn

Hợp: mọi vùng được tô

Giao

Dự đoán

Giao trên hợp (IoU)

đo phần diện

tích giao so với phần hợp.

mAP (mean average precision)

trung bình AP các lớp; AP gộp

precision theo recall.

COCO gọi mAP là AP.

Nguồn: COCO · Detection Evaluation

AI20K · L3–L4 · Track 4 · Buổi 13

29 / 70

### Trang 30

Khoảng cách và danh tính qua thời gian

Depth so khoảng cách với phép đo tham chiếu. Tracking so danh tính nối qua các khung với nhãn.

KITTI · Ảnh RGB và sai số độ sâu

MOT17-04 · Nhãn danh tính qua các khung

KITTI báo sai số RMSE của độ sâu. MOT17 báo độ khớp danh tính (IDF1).

Nguồn: KITTI Depth Completion · MOT17

AI20K · L3–L4 · Track 4 · Buổi 13

30 / 70

### Trang 31

SLAM lập bản đồ và định vị đồng thời

ETH Zürich · EuRoC MAV Dataset

SLAM đồng thời dựng bản đồ và

định vị robot.

EuRoC có ảnh, dữ liệu quán tính và

quỹ đạo tham chiếu.

So quỹ đạo theo toàn tuyến hoặc từng đoạn.

AI20K · L3–L4 · Track 4 · Buổi 13

31 / 70

### Trang 32

Hai cách đo sai lệch của SLAM

ATE so vị trí dọc quỹ đạo sau căn chỉnh. RPE so chuyển động giữa hai mốc tương ứng.

ATE · Sai số toàn quỹ đạo

RPE · Sai số chuyển động tương đối

Cùng mốc đầu

Tham chiếu

Ước lượng

evo · Michael Grupp · Sai số trên quỹ đạo

Ghép mốc thời gian (timestamp) rồi tính sai số bằng evo.

Nguồn: evo · Metrics

AI20K · L3–L4 · Track 4 · Buổi 13

32 / 70

### Trang 33

Policy evaluation chấm lệnh dự đoán

System

Task

Policy

Perception

Câu hỏi

Lệnh lệch bao nhiêu?

Metric

Action MAE, MSE, quỹ đạo, khớp

Cách đo

Cùng quan sát, so lệnh ghi

Ví dụ

nuPlan vòng hở

Ghép đúng mốc thời gian, kênh lệnh và đơn vị.

AI20K · L3–L4 · Track 4 · Buổi 13

33 / 70

### Trang 34

Action MAE · Độ lệch tuyệt đối trung bình

Action MAE lấy trung bình độ lớn chênh lệch giữa lệnh dự đoán và lệnh ghi lại tại cùng mốc.

Lệnh tốc độ (m/s)

Thời gian

Ghi lại

Dự đoán

Chênh tại cùng mốc

Đơn vị giữ nguyên như lệnh, ví dụ m/s.

Nguồn: scikit-learn · mean_absolute_error

AI20K · L3–L4 · Track 4 · Buổi 13

34 / 70

### Trang 35

Action MSE · Độ lệch bình phương trung bình

Action MSE lấy trung bình bình phương chênh lệch. Hình vuông lớn ứng với lệnh lệch nhiều.

Lệnh tốc độ (m/s)

Thời gian

Ghi lại

Dự đoán

Chênh tại cùng mốc

MSE phạt nặng mốc lệch lớn; đơn vị là bình phương, ví dụ (m/s)².

Nguồn: scikit-learn · mean_squared_error

AI20K · L3–L4 · Track 4 · Buổi 13

35 / 70

### Trang 36

Trajectory error · Độ lệch quỹ đạo

Sai số quỹ đạo (trajectory error) đo khoảng cách giữa vị trí dự đoán và vị trí ghi lại ở các mốc

tương ứng.

Quỹ đạo ghi lại

Quỹ đạo dự đoán

Thường báo khoảng cách trung bình theo mét (ADE, average displacement error).

Nguồn: nuPlan · Ví dụ đo sai lệch quỹ đạo

AI20K · L3–L4 · Track 4 · Buổi 13

36 / 70

### Trang 37

Joint position error · Sai số vị trí khớp

Với khớp quay, joint position error là độ lệch góc dự đoán so với góc tham chiếu của cùng khớp.

Góc khớp (°)

Thời gian

Ghi lại

Dự đoán

Chênh tại cùng mốc

Ghi sai số theo từng khớp để thấy tay gắp lệch ở đâu.

Nguồn: ROS 2 control_msgs · Trường tham chiếu và sai số khớp

AI20K · L3–L4 · Track 4 · Buổi 13

37 / 70

### Trang 38

Task evaluation chấm kết quả công việc

System

Task

Policy

Perception

Câu hỏi

Giao đúng kiện, đúng tủ?

Metric

Success rate, thời gian, va chạm

Cách đo

Chạy nhiều lượt

Ví dụ

LIBERO, Bench2Drive

Chốt trước tiêu chí thành công của một lượt.

AI20K · L3–L4 · Track 4 · Buổi 13

38 / 70

### Trang 39

Success rate và số lần thử lại

Success rate là tỷ lệ lượt đạt tiêu chí. Số lần thử lại (retry) đếm các lần làm lại trong lượt.

Bốn lượt minh họa

1 · Đạt

2 · Đạt sau khi thử lại

3 · Không đạt

4 · Đạt

3 trên 4 lượt đạt · 1 lần thử lại

Isaac Lab-Arena · Cảnh gắp hộp trong mô phỏng

Một lượt có thể thành công sau khi gắp lại.

AI20K · L3–L4 · Track 4 · Buổi 13

39 / 70

### Trang 40

Thời gian, va chạm và can thiệp

Completion time đo từ lúc nhận lệnh đến khi giao thành công. Lượt hết giờ được ghi riêng.

Thời gian hoàn thành

Bắt đầu

Nhận lệnh

Va chạm

Ghi sự kiện

Can thiệp

Ghi thời điểm

Kết thúc

Xác nhận giao

Lượt minh hoạ

Ở đây, collision rate là tỷ lệ lượt có va chạm. Can thiệp được đếm riêng.

AI20K · L3–L4 · Track 4 · Buổi 13

40 / 70

### Trang 41

Chốt giao thức trước khi chạy thử

Mục

Ví dụ minh hoạ

Số lượt

20 lượt mỗi điều kiện

Cấu hình đầu

Vị trí đế và kiện

Thành công

Đúng kiện, đúng tủ, đúng hạn

Dừng lượt

Hết giờ hoặc người can thiệp

Báo cáo

Số đạt trên số lượt

LIBERO cũng cố định trạng thái đầu.

Nguồn: LIBERO · Mã đánh giá

AI20K · L3–L4 · Track 4 · Buổi 13

41 / 70

### Trang 42

System evaluation chấm năng lực vận hành

System

Task

Policy

Perception

Câu hỏi

Phục vụ được cả ca?

Metric

Độ trễ, uptime, can thiệp

Cách đo

Log vận hành

Ví dụ

ros2_tracing, Open-RMF

System (hệ thống): cả dịch vụ, nhiều lượt, nhiều robot.

AI20K · L3–L4 · Track 4 · Buổi 13

42 / 70

### Trang 43

Đo thời gian từ cảm biến tới phản ứng

Độ trễ (latency) đầu-cuối tính từ mốc cảm biến tới phản ứng. Đo thêm thời gian sẵn sàng, số lỗi và

thời gian phục hồi.

Độ trễ đầu-cuối

Thời gian phục hồi

Cảm biến

Ghi mốc

Robot đáp ứng

Ghi mốc

Lỗi

Ghi sự kiện

Phục hồi

Ghi mốc

ros2_tracing cung cấp mốc sự kiện phần mềm ROS 2.

Nguồn: Bédard và cộng sự · ros2_tracing

AI20K · L3–L4 · Track 4 · Buổi 13

43 / 70

### Trang 44

Đội robot được đo theo cả ca

Mục

Cách đo

An toàn, can thiệp

Số sự kiện mỗi ca

Ổn định

Thời gian hoạt

động, số lỗi

Pin, tài nguyên

Mức pin, tải CPU

Thông lượng

(throughput)

Kiện mỗi giờ cả đội

Hồi quy (regression)

Chạy lại ca chuẩn

Open-RMF · Pin robot và trạng thái tác vụ

Open-RMF cung cấp trạng thái pin và tác vụ.

Nguồn: Open-RMF · RobotState · TaskManager

AI20K · L3–L4 · Track 4 · Buổi 13

44 / 70

### Trang 45

Điểm tốt ở mức thấp chưa đủ

Robot nhận ra người, dừng đúng lúc. Khu vực tủ tắc kéo dài nên lượt giao trễ, rồi đơn hàng dồn ở ca

sau.

Perception

Đạt: thấy đúng người

Policy

Đạt: lệnh dừng đúng

Task

Chưa đạt: giao trễ

System

Chưa đạt: đơn dồn ca sau

Từng mức cần bằng chứng riêng.

AI20K · L3–L4 · Track 4 · Buổi 13

45 / 70

### Trang 46

Một log trả lời được câu hỏi nào?

Một log đã ghi

Ảnh, lệnh, vị trí

Trả lời được

Đầu ra mới có khớp tham chiếu?

Chưa trả lời được

Lệnh mới có giúp giao đúng hạn?

Chương D chọn giữa dùng lại quan sát và tạo quan sát bằng lượt chạy mới.

AI20K · L3–L4 · Track 4 · Buổi 13

46 / 70

### Trang 47

CHƯƠNG D

Đánh giá vòng hở và vòng kín

Khi nào dùng bản ghi, khi nào phải cho robot chạy?

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Sim2Real

Real2Sim

quan sát

lệnh

quan sát

lệnh

AI / robot policy

Open loop · Closed loop

Evaluation

Phép đánh giá được phân loại theo việc lệnh mới có đổi quan sát tiếp theo hay không.

AI20K · L3–L4 · Track 4 · Buổi 13

47 / 70

### Trang 48

Đánh giá vòng hở dùng quan sát ghi sẵn

Đánh giá vòng hở (open-loop evaluation) dùng dữ liệu cố định.

Chọn và phát bản ghi

→

chạy hệ

→

đối chiếu

nuScenes · Caesar và cộng sự · Hình 2

Đáp án chuẩn (ground truth) có thể là nhãn, lệnh ghi lại hoặc quỹ đạo tham chiếu.

Nguồn: ROS 2 · rosbag2

AI20K · L3–L4 · Track 4 · Buổi 13

48 / 70

### Trang 49

Vòng hở so sánh trên cùng dữ liệu

Phát cùng log giúp so hai phiên bản trên cùng đầu vào. Dùng cho mAP, ATE, action MAE.

Cùng bản ghi

Giữ nguyên đầu vào

Phiên bản A

Phiên bản B

Đối chiếu

Cùng đáp án chuẩn

Có thể làm nhanh trước khi bố trí lượt robot chạy.

Nguồn: ROS 2 · rosbag2

AI20K · L3–L4 · Track 4 · Buổi 13

49 / 70

### Trang 50

Lệnh mới không làm đổi khung kế tiếp

Sai lệch lệnh không tích luỹ vào quan sát.

Khung t

Lấy từ bản ghi

Policy

Lệnh: dừng

Lưu để chấm

Khung t + 1

Lấy từ bản ghi

Lệnh không đổi khung kế tiếp

Trên nuPlan, chấm vòng hở và vòng kín lệch nhau rõ, không thay thế nhau.

Nguồn: Dauner và cộng sự · CoRL 2023

AI20K · L3–L4 · Track 4 · Buổi 13

50 / 70

### Trang 51

Vòng kín trong mô phỏng thực thi lệnh

Đánh giá vòng kín (closed-loop evaluation) khởi tạo kịch bản, rồi thực thi lệnh để sinh quan sát

mới.

Simulator

Policy

①

Quan sát mới

②

Lệnh

HighwayEnv · Edouard Leurent, Farama Foundation · MIT

Lặp

①

②

đến hết lượt, rồi đếm giao thành công và va chạm.

Nguồn: nuPlan · Vòng kín mô phỏng

AI20K · L3–L4 · Track 4 · Buổi 13

51 / 70

### Trang 52

Vòng kín trên robot thật có giám sát

Đặt vị trí đầu và điều kiện dừng. Chạy có giám sát. Ghi kết quả, va chạm và can thiệp.

Khazatsky và cộng sự · Trạm DROID · CC BY 4.0 · RoboArena

Mỗi lượt phải đặt lại hiện trường; luôn có cách dừng khẩn cấp.

AI20K · L3–L4 · Track 4 · Buổi 13

52 / 70

### Trang 53

Ba giao thức có chi phí khác nhau

Vòng hở

Kín, mô phỏng

Kín, robot thật

Quan sát

Bản ghi

Cảnh ảo

Cảm biến

Đo được

Sai lệch đầu ra

Kết quả lượt

Kết quả lượt

Lặp lại

Cao

Cao

Khó hơn

Chi phí

Thấp

Dựng cảnh

Cao

Rủi ro vật lý

Không

Không

Có

Giới hạn

Không thấy hệ quả

Sim khác thật

Ít lượt

Chọn phép rẻ nhất đủ dùng.

AI20K · L3–L4 · Track 4 · Buổi 13

53 / 70

### Trang 54

Ghép bốn mức với hai cách đánh giá

Mức

Vòng hở

Vòng kín

Perception

So nhãn

Khi góc nhìn đổi

Policy

Lọc nhanh: so lệnh ghi

Xem lỗi có cộng dồn

Task

Không kết luận được

Bắt buộc

System

Đo độ trễ từng khâu

Bắt buộc, khi vận hành

Mức cao cần vòng kín.

AI20K · L3–L4 · Track 4 · Buổi 13

54 / 70

### Trang 55

Tăng dần mức tiếp xúc với vận hành

Chọn kịch bản (scenario) trước khi chạy thử.

CARLA · Đặt tuyến xe trong mô phỏng · MIT / CC BY

Ghi điều kiện để tái hiện lỗi.

Lọc nhanh vòng hở.
1

Thử vòng kín trong mô phỏng.
2

Chạy robot thật có giám sát.
3

Vận hành, đưa lỗi về dữ liệu.
4

AI20K · L3–L4 · Track 4 · Buổi 13

55 / 70

### Trang 56

Lỗi thật trở thành ca kiểm thử

Dùng quan sát thật để chấm vòng hở. Dựng lại cảnh để kiểm thử (testing) vòng kín.

SIMPLER · Cảnh thật và mô phỏng · CC BY 4.0

Ghi sự kiện

→

dựng lại

→

chạy lại

Ca tủ bị che.

Giữ ca đã sửa để chạy lại sau mỗi cập nhật.

Nguồn: ROS 2 · rosbag2 · RialTo · Dựng lại cảnh

AI20K · L3–L4 · Track 4 · Buổi 13

56 / 70

### Trang 57

Lệnh khớp bản ghi, cửa tủ vẫn bị chắn

Phép thử nào cho biết robot có đặt được kiện vào tủ khi lối vào thay đổi?

Kệ hàng

Tủ nhận

Lối vào tủ bị chắn

Cần chốt mức chấm và môi trường thử trước khi chọn chỉ số.

AI20K · L3–L4 · Track 4 · Buổi 13

57 / 70

### Trang 58

Đọc giao thức trước khi đọc điểm

Đọc mỗi ví dụ qua ba nhóm câu hỏi.

Bài toán và mức chấm · Vòng và môi trường · Chỉ số và nguồn

NAVSIM · Camera và bản đồ của một cảnh · Apache-2.0

Cùng tên chỉ số chưa đủ để kết luận hai benchmark tương đương.

AI20K · L3–L4 · Track 4 · Buổi 13

58 / 70

### Trang 59

CHƯƠNG E

Ứng dụng và tổng kết

Một chỉ số từ benchmark có trả lời được câu hỏi về robot giao hàng?

Simulation

Môi trường mô phỏng

Real World

Môi trường thật

Sim2Real

Real2Sim

quan sát

lệnh

quan sát

lệnh

AI / robot policy

Open loop · Closed loop

Evaluation

Benchmark là bộ đánh giá chuẩn với dữ liệu hoặc môi trường và cách chấm đã định.

AI20K · L3–L4 · Track 4 · Buổi 13

59 / 70

### Trang 60

COCO chấm phát hiện trên ảnh thật

Perception · vòng hở · ảnh thật đã gán nhãn. COCO chấm phát hiện bằng AP theo nhiều ngưỡng

IoU.

Nét liền · Nhãn chuẩn

Nét đứt · Dự đoán minh họa

DocChewbacca · Ảnh CC BY-SA 2.0 · Nhãn COCO Consortium · CC BY 4.0

Kết quả dành cho khối nhận thức trên tập ảnh đã định.

Nguồn: COCO · Detection Evaluation

AI20K · L3–L4 · Track 4 · Buổi 13

60 / 70

### Trang 61

nuPlan chấm lượt lái trong mô phỏng

Task · vòng kín · mô phỏng từ dữ liệu thật. Chấm tiến độ, vùng được phép chạy và va chạm quy lỗi.

Vòng hở

Xe được chấm: theo bản ghi

Xe khác: theo bản ghi

Vòng kín

Xe được chấm: theo lệnh

Xe khác: theo bản ghi

Vòng kín phản ứng

Xe được chấm: theo lệnh

Xe khác: phản ứng

nuPlan có hai chế độ vòng kín, với xe khác phản ứng hoặc chạy theo bản ghi.

Nguồn: nuPlan · Bài báo · Định nghĩa chỉ số

AI20K · L3–L4 · Track 4 · Buổi 13

61 / 70

### Trang 62

LIBERO chấm tay gắp hoàn thành tác vụ

Task · vòng kín · mô phỏng. Tay gắp thực hiện lệnh trên bàn thao tác. Chỉ số chính ở đây là tỷ lệ lượt

thành công.

Liu và cộng sự · LIBERO-Goal · Hình 10 · CC BY 4.0

Cùng trạng thái đầu cho mọi phiên bản.

Nguồn: LIBERO · Bài báo · Mã đánh giá

AI20K · L3–L4 · Track 4 · Buổi 13

62 / 70

### Trang 63

RoboArena so kết quả trên robot thật

Task · vòng kín · tay máy thật. Hai policy chạy cùng nhiệm vụ và môi trường. Người đánh giá chọn

bên làm tốt hơn.

Trích Hình 1 · Atreya và cộng sự · CC BY 4.0

Người đánh giá tự chọn tác vụ và cảnh cho mỗi cặp.

Nguồn: RoboArena · Giao thức so cặp

AI20K · L3–L4 · Track 4 · Buổi 13

63 / 70

### Trang 64

Sáu hệ đánh giá trên cùng một khung

Hệ

Mức

Cách chạy

Metric

COCO

Perception

Hở, ảnh thật

AP

EuRoC

Perception

Hở, log thật

ATE, RPE

NAVSIM

Policy, lái

Sim không phản ứng

PDM Score

Bench2Drive

Task

Kín, CARLA

Success rate, Driving Score

LIBERO

Task

Kín, mô phỏng

Success rate

RoboArena

Task

Kín, robot thật

So cặp

NAVSIM: quan sát không đổi theo lệnh.

Nguồn: NAVSIM · Bench2Drive · EuRoC

AI20K · L3–L4 · Track 4 · Buổi 13

64 / 70

### Trang 65

Chọn phép đo cho robot giao hàng

Robot nhận ra tủ nhưng đôi lúc đặt kiện trễ. Nhóm có ảnh gán nhãn, mô phỏng và robot thật.

Ảnh gán nhãn

Rẻ, chạy vòng hở

Mô phỏng

Lặp lại được

Robot thật

Ít lượt, có rủi ro

?

Dùng nguồn nào trước, đo gì, ở mức nào?

Phép đo nào kiểm tra được lỗi giao trễ?

AI20K · L3–L4 · Track 4 · Buổi 13

65 / 70

### Trang 66

Bốn bằng chứng cho cùng hành trình

Mức

Phép đo

Dữ liệu

Perception

Khớp nhãn tủ

Ảnh

Policy

Sai lệch lệnh

Lệnh ghi lại

Task

Tỷ lệ đạt

Sim, robot thật

System

Thông lượng, phục hồi

Ca vận hành

Không mức nào thay mức khác.

AI20K · L3–L4 · Track 4 · Buổi 13

66 / 70

### Trang 67

Đánh giá khép lại pipeline robot của Track 4

Chọn đúng mức, cho lệnh tác động khi cần đo hệ quả, rồi đưa lỗi vận hành trở lại dữ liệu.

Cảm biến

06

Nhận thức

03, 07

Theo dõi

08

Ước lượng

09

Chính sách

11

Kế hoạch,

điều khiển

10

Robot

Dữ liệu, huấn luyện (04, 05)

Nền tảng mạng nơ-ron (01, 02)

Mô phỏng, đánh giá (12, 13)

AI20K · L3–L4 · Track 4 · Buổi 13

67 / 70

### Trang 68

Tài liệu đọc thêm

Feedback Systems · Åström và Murray

nuPlan · Caesar và cộng sự

evo · Michael Grupp

LIBERO · Liu và cộng sự

RoboArena · Atreya và cộng sự

AI20K · L3–L4 · Track 4 · Buổi 13

68 / 70

### Trang 69

Từ bài giảng cuối đến trình bày dự án

Ở phần trình bày dự án (Project Showcase), nêu phép đo và giới hạn của kết luận. Sau đó là bài

kiểm tra giữa kỳ.

Câu hỏi

Cần chứng minh gì?

Bằng chứng

Kết quả đo nào?

Giới hạn

Đo trong điều kiện nào?

AI20K · L3–L4 · Track 4 · Buổi 13

69 / 70

### Trang 70

Hỏi đáp

Cần thêm bằng chứng nào trước khi tin robot giao hàng tốt hơn?

AI20K · L3–L4 · Track 4 · Buổi 13

70 / 70

## 3. Transcript video bài giảng

> Transcript tiếng Việt lấy từ phụ đề (captions `vie`) của trình phát video (Wistia) trên web hiện tại. Giữ nguyên câu chữ, chỉ gọn khoảng trắng.

### 3.1 1. Điểm đẹp hơn, nhưng robot có tốt hơn không? (02:44)

> Tên file video: `03_1. Điểm đẹp hơn, nhưng robot có tốt hơn không?.mp4` · Wistia ID: `0tygeeglku`

Tám giờ sáng thứ Hai, đội học máy gửi Minh bản cập nhật v2, đề nghị phát hành cho cả hai mươi robot vào sáng thứ Hai tuần sau. Bản này đổi hai khối. Khối nhận thức det-v2 có mAP tăng từ 0,55 lên 0,61. Khối thứ hai là planner giữ khoảng cách với vật phía trước.

Bản mới tên PercMLP, một mạng nơ-ron nhỏ học từ nhật ký lái, thay cho luật IDM robot đang chạy. Trên bảng, sai số L2 vòng hở của PercMLP là 0,62 m, hạng nhất. IDM đứng cuối, 1,51 m. Robot chưa có đủ nhật ký đi bám theo vật,

nên đội học máy chấm trên OpenPAV: gần mười nghìn cặp ô tô bám nhau, ghi từ Argoverse 2. Tin thứ hai đến từ anh Tùng bên vận hành, kèm nhật ký log-0417. Chiều tối thứ Sáu, robot R07 rẽ qua góc thư viện. Một chiếc xe đạp đổ ngang lối đi, bị góc tường che mất một phần.

Bộ nhận thức cũ chỉ nhận ra nó khi còn 1,2 m. Ở 1,5 m/s, robot cần 0,30 m để phản ứng và 0,75 m để phanh. Tổng 1,05 m. Dư đúng mười lăm phân.

Sát nút. Ít phút sau, chị Lan đến bàn Minh. Buổi 12 đã cho robot một thế giới ảo, chạy hàng nghìn lượt mà robot thật không hỏng. Mô phỏng tạo ra lượt chạy.

Còn kết luận phải đến từ đánh giá.

Thứ Sáu chín giờ, em cho chị câu trả lời: có phát hành v2 không, kèm bằng chứng. Không đem v2 ra khuôn viên thử trên sinh viên. Và đừng nói với chị là điểm tăng thì phát hành. mAP tăng, L2 giảm hơn một nửa.

Phát hành thôi. Khoan. Con số L2 ấy đo trên cái gì? Và planner mới đã tự lái lần nào chưa?

Cách làm của ngành là đưa bản cập nhật qua năm bậc kiểm thử: phát lại, vòng hở, vòng kín, kịch bản, rồi tác nhân phản ứng. Bậc trước rẻ hơn bậc sau. Lỗi bị chặn càng sớm thì càng rẻ, và rẻ hơn rất nhiều so với một lần hỏng ngoài khuôn viên. Tuần này Minh đi qua bảy chặng.

Phát lại nhật ký, vòng hở và vòng kín, đếm thành công cho đúng, kịch bản, tác nhân phản ứng, một thí nghiệm cổng phát hành, rồi ghép lại. Mỗi chặng điền một dòng vào Phiếu phát hành v2. Thứ Sáu, Phiếu phải tự nói được câu trả lời.

Công cụ chính của Minh là Phòng phát lại: một đoạn phố bốn mươi sáu giây đã ghi, nơi planner có thể được thử đủ mọi cách. Planner được chấm trên nhật ký ô tô, thì mình thử nó trên đường ô tô trước đã.

### 3.2 2. Phần mềm mới nhìn đúng hơn không, trên đúng những gì đã xảy ra? (04:48)

> Tên file video: `04_2. Phần mềm mới nhìn đúng hơn không, trên đúng những gì đã xảy ra?.mp4` · Wistia ID: `vnyu65fzth`

Bước đầu tiên là ghi. Một người lái xe ta qua đoạn phố này, và mọi thứ xe thấy được ghi vào nhật ký, tiếng Anh là log. Cứ năm phần trăm giây, vị trí và vận tốc của hai mươi ba tác nhân khác được ghi một dòng. Bốn mươi sáu giây thành chín trăm hai mươi mốt khung.

Trên robot cũng vậy: camera, LiDAR, IMU và lệnh lái, mỗi thứ một nhịp riêng, nhưng cùng nằm trên một trục thời gian chung, như Buổi 06. Phát lại là đọc nhật ký và dựng lại từng khung, đúng thứ tự, đúng dấu thời gian. Kéo thời gian qua lại bao nhiêu lần, mọi xe vẫn ở đúng chỗ cũ. Nhờ vậy, hai phiên bản phần mềm được so trên cùng một đầu vào.

Chỉ có phần mềm đổi. Có ba mức phát lại.

Mức một đưa cảm biến thô vào cả chuỗi: sát hệ thống thật nhất. Mức hai đưa sẵn đầu ra nhận thức cho planner.

Mức ba chỉ chạy một khối riêng: nhanh và cô lập nhất.

Phòng phát lại chạy ở mức hai: nó phát lại các đối tượng, hộp và quỹ đạo, chứ không phát lại ảnh.

Chiều thứ Hai, Minh phát lại log-0417 ở mức một: cùng ảnh, cùng LiDAR, chỉ thay nhận thức cũ bằng det-v2. det-v2 khoanh được xe đạp từ khi phần lớn nó còn sau góc tường. Lệnh phanh trong lần phát lại ra sớm hơn hẳn. Nhưng robot trong phát lại vẫn đi đúng đường cũ.

Phanh sớm hơn thì nó dừng ở đâu, nhật ký không biết. Và đây mới là một ca đẹp. Một ca chưa nói được gì về cả nhóm "bị che". Muốn biết thay đổi nào gây ra kết quả nào, mỗi lần chỉ đổi một khối.

Ở đây v1 và v2 chỉ khác nhận thức. Rồi so theo lát cắt, như Buổi 04 và 05, chứ không so một con số trung bình. Trên kho nhật ký, det-v2 tốt hơn sáu điểm ban đêm, ba điểm với vật xa trên năm mươi mét. Nhưng kém bốn điểm khi vật bị che, và kém hai điểm khi mưa.

Bị che. Đúng loại của log-0417.

Để người khác chạy lại y hệt, mỗi lần phát lại kèm một thẻ lần chạy: nhật ký, mã phần mềm, mô hình, hiệu chuẩn, hạt giống ngẫu nhiên, cấu hình. Một đồng nghiệp gửi Minh kết quả phát lại kèm thẻ này.

Bấm dừng video: thẻ thiếu dòng nào, và vì sao đó là vấn đề? Thiếu dòng hiệu chuẩn. Không biết dùng bản hiệu chuẩn nào thì không biết LiDAR và camera được ghép với nhau ra sao. Lệch hiệu chuẩn một chút là hộp lệch, kết quả phát hiện có thể đổi.

Thiếu một dòng, lần chạy không tái lập được. Phát lại còn bắt lỗi phần mềm. Mỗi lần sửa mã, kể cả chỉ dọn cho gọn, cả kho nhật ký được phát lại và so với kết quả chuẩn. Bản dọn mã hôm thứ Hai khớp hai mươi hai trên hai mươi tư đoạn.

Hai đoạn lệch được mở ra xem: thứ tự hai bản tin bị đảo. Sửa xong, hai mươi tư trên hai mươi tư. Lỗi kiểu này không làm mAP đổi, nhưng sẽ làm robot cư xử khác. Minh phát lại log-0417 lần thứ hai, cùng thẻ lần chạy.

Kết quả khác lần đầu ở chữ số thứ sáu sau dấu phẩy.

Bấm dừng và đoán: phần mềm có lỗi không? Chưa chắc. Cộng ba số thực theo hai thứ tự khác nhau đã cho hai kết quả khác nhau ở chữ số cuối. Đa luồng, thứ tự bản tin đến, và kernel GPU đều có thể đổi thứ tự cộng giữa hai lần chạy.

Vì vậy tái lập nghĩa là khớp trong dung sai, không phải khớp từng bit. Lệch vượt dung sai mới là chỗ phải mở ra xem. Còn một cái bẫy. Camera chạy ba mươi khung mỗi giây, nên mỗi khung chỉ có khoảng ba mươi ba mili giây để xử lý.

Phát nhanh nhất có thể thì máy chờ det-v2 xử lý xong mới sang khung sau. Khung nào cũng kịp.

Phát đúng nhịp thật thì khác: det-v2 trung bình hai mươi tám mili giây, nhưng ở khung đông người mất bốn mươi mốt. Khung kế tiếp bị bỏ. Muốn kiểm hạn chót thì phải phát theo thời gian thật. Phát lại kiểm được nhận thức.

Vậy chấm planner mới, bộ quyết định phanh và tăng tốc, bằng phát lại có được không? Bấm dừng và nghĩ. Minh thử ngay trong Phòng phát lại. Từ giây thứ ba, anh cho xe ta phanh gấp.

Xe bám đuôi phía sau vẫn chạy đúng như nhật ký, vì trong nhật ký người lái trước nó không hề phanh. Giây 4,9, nó lao thẳng vào xe ta. Vậy là không được. Hành động mới thì thế giới trong nhật ký không đổi theo.

Dòng một của Phiếu: det-v2 thấy xe đạp sớm hơn, nhưng lát cắt bị che và mưa tệ đi. Còn planner thì phát lại không chấm được.

### 3.3 3. Điểm trên nhật ký, điểm khi xe tự lái (04:53)

> Tên file video: `05_3. Điểm trên nhật ký, điểm khi xe tự lái.mp4` · Wistia ID: `c6klmkzxwu`

Thứ Ba, Minh chấm planner theo cách đội học máy đã chấm: vòng hở. Ở mỗi khung, xe ta được đặt đúng chỗ người lái đã đi. Planner nhìn đầu vào của khung đó và vạch một kế hoạch ba giây. Sai số L2 là khoảng cách từ kế hoạch tới đường người lái thật đã đi, đo sau một, hai và ba giây.

Như kế hoạch của EgoMLP vạch từ giây thứ tám: lệch 0,22, 1,28 rồi 3,56 m. Rồi kế hoạch bị bỏ đi. Khung sau, xe lại được đặt về nhật ký. Vì kế hoạch không bao giờ được thực hiện, sai số không bao giờ cộng dồn.

Minh nạp bốn planner. CV giữ nguyên vận tốc, không nhìn gì. EgoMLP chỉ nhìn chín con số vận tốc của chính xe trong hai giây qua.

PercMLP nhìn thêm năm số từ nhận thức: xe phía trước, người qua đường, vạch dừng, đèn vàng. IDM là luật.

Bấm dừng và đoán: trên đoạn phố này, planner nào có L2 vòng hở tốt nhất? EgoMLP, planner gần như không nhìn gì ngoài đồng hồ tốc độ của mình, đứng đầu với 0,93 m. PercMLP 1,02. IDM chỉ đứng thứ ba.

Màn hình GPT của Minh kết luận ngay: EgoMLP có L2 thấp nhất, vậy nó an toàn nhất. Bảng này chỉ nói EgoMLP bám nhật ký giỏi nhất. Chưa ai cho nó tự lái. Mà riêng ở ba giây, PercMLP còn lệch ít hơn.

Vì sao? Ở giây sáu rưỡi, người lái vừa phanh. Lịch sử vận tốc đã dốc xuống, EgoMLP chỉ cần đoán dốc tiếp là trúng.

Lùi về giây năm phẩy hai: xe phía trước vừa phanh, nhưng lịch sử chưa có đà phanh. EgoMLP đoán đi đều mười một mét trên giây, và trượt. Nó không hề nhìn thấy xe phía trước. Nó chỉ nối dài cái đà đang có.

Đó là một đường tắt, tiếng Anh là shortcut. Trong bộ dữ liệu nuScenes, khoảng bảy mươi tư phần trăm cảnh chỉ là đi thẳng. Một mạng nhỏ chỉ dùng trạng thái của chính xe, không camera, đạt L2 0,35 m, ngang một mô hình đủ camera. Vòng kín thì để chính planner lái.

Lệnh của nó làm xe đi, và vị trí mới thành đầu vào của bước sau. EgoMLP cầm lái từ mười một mét trên giây. Tới giây thứ sáu, nó chỉ còn một phẩy bốn, trên một đoạn đường trống. Từ dữ liệu, nó học rằng sau một đoạn đi đều người lái hay chậm lại.

Nó đoán chậm một chút, quá khứ chậm đi, và lần sau nó đoán chậm hơn nữa. Robot cũng vậy. Đi một phẩy năm mét trên giây mà lệch hướng một độ, mỗi bước chỉ lệch vài mi-li-mét. Sau hai mươi giây tự đi, lệch nửa mét.

Vòng hở thì mỗi bước được kéo về nhật ký. Nó không bao giờ thấy nửa mét đó. Bấm dừng và chọn. Bản mới giảm L2 từ 0,40 xuống 0,35 m trên nhật ký.

Kết luận nào đúng? B, chưa biết. Vòng hở chỉ so với hành động đã ghi. Xe chưa tự lái lần nào thì chưa ai biết hành động của nó đổi cảnh ra sao.

Vòng kín cần một điểm khác.

Lấy tỉ lệ quãng đường xe hoàn thành, rồi nhân với các hệ số phạt: va chạm nhân không, vượt đèn đỏ nhân không phẩy bảy, phanh quá gắt nhân không phẩy chín. Minh cho cả bốn planner tự lái hết đoạn phố. CV không phanh vì bất cứ thứ gì, đâm xe chen làn ở giây thứ chín. Điểm không.

EgoMLP không va chạm, nhưng chỉ đi được ba phần tư quãng đường: không phẩy bảy lăm. PercMLP và IDM cùng không phẩy chín chín. Hạng nhất vòng hở xuống hạng ba vòng kín. Còn IDM, hạng ba vòng hở, lại đứng đầu cùng PercMLP.

IDM giữ khoảng cách rộng hơn thói quen của người lái, nên kế hoạch luôn lệch nhật ký. Vòng hở phạt sự khác người lái, không phạt sự nguy hiểm. Tính thử. Một robot giao hàng hoàn thành chín mươi phần trăm lộ trình, vượt vạch dừng một lần với hệ số không phẩy bảy, không va chạm.

Bấm dừng và tính điểm. Chín mươi phần trăm nhân không phẩy bảy, sáu mươi ba phần trăm. Vòng hở không vô dụng. Nó rẻ, nên dùng để lọc nhiều ứng viên, bắt lỗi cài đặt khi L2 tăng vọt, và chọn checkpoint trong cùng một họ mô hình.

Đắt hơn là mô phỏng ngắn từ dữ liệu thật như NAVSIM, rồi vòng kín đầy đủ như CARLA, nuPlan, hoặc Isaac Lab và Gazebo cho robot.

Dòng hai của Phiếu: L2 chỉ để sàng lọc. Planner v2 phải chạy vòng kín, và chạy nhiều lần.

### 3.4 4. Một con số chỉ có nghĩa khi đi kèm số lượt (03:48)

> Tên file video: `06_4. Một con số chỉ có nghĩa khi đi kèm số lượt.mp4` · Wistia ID: `z76uziepzz`

Chiều thứ Ba, Minh đưa robot lên thế giới ảo của Buổi 12. Cùng phần mềm, cùng bản đồ, năm lượt chạy cho ba lượt thành công. Mỗi lượt như thế, từ lúc nhận việc tới khi tới đích, hết giờ hoặc bị dừng, gọi là một rollout. Nhiễu cảm biến và người đi bộ ảo làm mỗi rollout một khác.

Nếu robot đứng yên suốt lượt, không va ai, em có tính là đạt không? Không ạ. Thành công là giao đúng kiện, đúng tủ, trong hạn, tự hoàn thành và không va chạm. Người phải đẩy giúp thì khách vẫn nhận hàng, nhưng lượt đó trượt.

Bên cạnh tỉ lệ thành công, báo riêng số va chạm, số lần người phải lấy lại quyền điều khiển, và thời gian giao. Chốt định nghĩa trước. Chạy xong mới chọn chỉ số đẹp thì không tính. Để so hai bản, Minh làm một thí nghiệm có kiểm soát.

Bốc ngẫu nhiên năm mươi cấu hình: vị trí xuất phát, ánh sáng, người đi bộ, hạt giống ngẫu nhiên. Rồi chạy cả v1 lẫn v2 trên đúng năm mươi cấu hình đó. v2 ở đây chỉ thay bộ nhận thức bằng det-v2, phần còn lại giữ nguyên. v1 thành công bốn mươi mốt lượt, tám mươi hai phần trăm.

v2 bốn mươi lăm lượt, chín mươi phần trăm.

Ghép theo từng cấu hình: ba mươi tám cặp cả hai đạt, hai cặp cả hai trượt.

Chỉ mười cặp có kết quả khác nhau: ba cặp v1 đạt, bảy cặp v2 đạt. Mười cặp này mới là chỗ hai bản thật sự khác nhau. Mình phải mở từng cặp ra xem. Một tỉ lệ cần khoảng tin cậy đi kèm.

Công thức quen nhất là khoảng Wald: tám mươi hai phần trăm, cộng trừ khoảng mười điểm. Nhưng nếu năm mươi trên năm mươi, Wald cho khoảng từ một trăm đến một trăm phần trăm. Không còn chút bất định nào, điều rõ ràng là sai. Khoảng Wilson sửa chỗ đó.

Năm mươi trên năm mươi vẫn chỉ nói được: từ chín mươi ba đến một trăm phần trăm. Với v1, Wilson cho sáu mươi chín đến chín mươi phần trăm. Với v2, bảy mươi chín đến chín mươi sáu. Hai khoảng chồng lên nhau gần hết.

Muốn phân biệt chắc tám mươi hai với chín mươi phần trăm, mỗi bản cần khoảng ba trăm lượt. Minh chạy thêm một bộ riêng ba mươi lượt đêm mưa. v2 không va chạm lần nào.

Màn hình GPT gợi ý: vậy tỉ lệ va chạm của v2 dưới một phần trăm.

Bấm dừng: kết luận đó có đứng được không? Không. Theo quy tắc ba, ba mươi lượt sạch chỉ nói được tỉ lệ va chạm có thể tới khoảng ba chia ba mươi, tức mười phần trăm. Muốn chặn trên ở một phần trăm cần khoảng ba trăm lượt sạch.

Không phẩy một phần trăm cần ba nghìn. Hàng nghìn lượt thì chỉ mô phỏng mới chạy nổi. GPT đã đổi một số đếm thành một kết luận quá mạnh. Con số tổng còn có thể che một nhóm.

Trên bộ chung, v2 đạt chín mươi phần trăm. Nhưng ở đêm mưa, v2 chỉ thành công hai mươi trên ba mươi, còn v1 là hai mươi mốt. Không va chạm chưa phải thành công. Mười lượt trượt của v2 là đi quá chậm hoặc phải có người can thiệp.

Cổng phát hành của nhóm chốt từ thứ Hai: ở mọi nhóm bắt buộc, cận dưới của chênh lệch v2 trừ v1 không được thấp hơn âm hai điểm phần trăm. Đêm mưa chưa đạt. Vậy nhóm đêm mưa chưa có bằng chứng. Mở đúng những ca trượt đó ra.

Còn một câu hỏi: mô phỏng có đáng tin để chọn bản không? Số tuyệt đối thường lệch. Ở ví dụ này sim lạc quan hơn thật mười đến mười lăm điểm. Nhưng A hơn B ở cả trong sim lẫn ngoài thật.

Để chọn bản, sim cần xếp đúng thứ tự, chưa cần đúng từng con số. Muốn biết sim có giữ thứ tự không, phải đối chiếu với vài lượt chạy thật.

Dòng ba của Phiếu: v2 nhỉnh hơn v1 trên bộ chung nhưng chưa đủ chắc, và nhóm đêm mưa chưa qua cổng.

### 3.5 5. Dựng lại tình huống hiếm, có chủ đích (04:19)

> Tên file video: `07_5. Dựng lại tình huống hiếm, có chủ đích.mp4` · Wistia ID: `sizmj9cvz8`

Thứ Tư.

Minh tự hỏi: chạy thử bao nhiêu thì đủ? Năm 2016, RAND tính rằng cần khoảng hai trăm bảy mươi lăm triệu dặm không có ca tử vong để chứng minh xe tự lái an toàn ngang người lái. Một trăm xe chạy suốt ngày đêm cũng mất mười hai năm rưỡi. Không thể ngồi chờ một chiếc xe đạp đổ sau góc tường.

Phải tự dựng nó ra. Một kịch bản đi qua ba mức.

Chức năng là một câu: người hoặc xe đạp hiện ra trước robot.

Logic là các dải tham số: tốc độ robot từ không phẩy năm đến hai mét trên giây, khoảng cách từ nửa mét đến ba mét.

Cụ thể là một bộ giá trị: một phẩy năm và một mét.

Kịch bản nào va chạm do quãng dừng quyết định: phần đi trong lúc phản ứng, cộng phần trượt khi phanh. Tốc độ gấp đôi, phần phanh dài gấp bốn. Tính thử. Vật cản hiện ra cách robot một mét, robot đang đi một phẩy năm mét trên giây.

Bấm dừng: robot có dừng kịp không? Không kịp. Quãng dừng là một phẩy không năm mét, dài hơn một mét. Sau ba mươi phân phản ứng, chỉ còn bảy mươi phân để phanh.

Robot chạm vật cản khi vẫn còn khoảng không phẩy bốn mét trên giây. Quét cả hai trục thì mỗi ô là một kịch bản cụ thể. Điều quan trọng là đường ranh giới giữa ô kịp và ô va, không phải đã chạy bao nhiêu ô. Lấy kịch bản từ đâu?

Trước hết là khai thác kho nhật ký. Truy vấn người cách robot dưới hai mét, robot đi trên một mét trên giây, ra sáu mươi đoạn. Nhưng sáu mươi đoạn chỉ rơi vào chín trên hai mươi ô. Độ bao phủ bốn mươi lăm phần trăm.

Mười một ô còn lại phải dựng bằng mô phỏng. Hai đoạn nhật ký giống nhau chỉ phủ một ô. Với xe chen làn trên phố, có hai độ đo quen thuộc.

TTC là khoảng cách chia tốc độ tiến gần: còn bao lâu nữa thì chạm, nếu không ai làm gì.

Độ đo thứ hai là giảm tốc cần thiết: phải phanh mạnh cỡ nào để không chạm.

Cách ba mươi mét, tiến gần năm mét trên giây: dư thời gian.

Mười hai mét, mười mét trên giây: TTC chỉ một phẩy hai giây, phải phanh hơn bốn mét trên giây bình phương. Tính thử. Khe còn hai mươi mét, xe ta đang tiến gần xe trước tám mét trên giây.

Bấm dừng: TTC bao nhiêu, và cần giảm tốc cỡ nào để vừa không chạm? TTC là hai mươi chia tám, hai phẩy năm giây. Giảm tốc cần thiết là tám bình phương chia bốn mươi, một phẩy sáu mét trên giây bình phương. Dưới mức phanh êm.

Quay lại đường phố.

Trong Phòng phát lại, Minh biến một lần chen làn thành một họ kịch bản: xe bên phải chen vào trước mũi xe ta rồi phanh gấp. Cột là khoảng hở lúc chen, hàng là độ trễ nhận thức của planner. Bảy mươi bảy ô, mỗi ô một lần chạy vòng kín với xe khác biết phản ứng. Với IDM, năm mươi bảy ô an toàn.

Va chạm chỉ xuất hiện khi độ trễ từ một giây trở lên. Mọi hàng trễ dưới một giây đều xanh. Rồi Minh chọn PercMLP, planner hạng hai vòng hở. Bảy mươi lăm trên bảy mươi bảy ô va chạm.

Trong nhật ký chưa bao giờ có ai chen sát rồi phanh gấp như thế. PercMLP chưa từng thấy, nên không biết phanh đủ mạnh. Kéo độ bám mặt đường từ khô xuống ướt, IDM mất thêm hai ô an toàn. Một điều kiện vật lý đổi là cả lưới phải quét lại.

Đội học máy gửi hai bộ kịch bản, mỗi bộ hai mươi tư ca.

Bấm dừng: bộ nào đáng tin hơn để cho bản mới qua cổng? Bộ Y. Hai mươi tư ca dồn một góc chỉ cho biết góc đó. Rải khắp miền thì mới chạm được tới ranh giới.

Và ở cổng phát hành, chỉ cần một kịch bản bắt buộc trượt là đủ để dừng bản phát hành.

Dòng bốn của Phiếu: log-0417 thành một họ kịch bản xe đạp bị che. Còn PercMLP, trượt ở lưới chen làn.

### 3.6 6. Khi xe và người khác biết phản ứng (02:36)

> Tên file video: `08_6. Khi xe và người khác biết phản ứng.mp4` · Wistia ID: `nyr4zob87e`

Thứ Tư chiều, Minh quay lại cú phanh gấp ở giây thứ ba, lần này với hai thế giới chạy song song. Bên trái, mọi xe khác phát lại nhật ký. Xe bám đuôi lặp lại quá khứ và tông vào xe ta.

Đó là một va chạm giả: ngoài đời, người lái phía sau đã thấy đèn phanh. Bên phải, mỗi xe là một tác nhân phản ứng, tiếng Anh là reactive agent. Nó nhìn thứ ở phía trước, giữ một khoảng cách an toàn, và phanh khi cần. Xe bám đuôi phanh kịp, dừng cách xe ta 1,42 m.

Nếu chấm vòng kín mà xe khác chỉ phát lại nhật ký,

bấm dừng và đoán: planner nào bị chấm va chạm? Cả bốn. Ba planner bị xe bám đuôi tông từ phía sau, chỉ vì chúng phanh khác người lái đã ghi. Kể cả IDM.

Với xe khác biết phản ứng, chỉ còn CV va chạm, vì nó thật sự đâm vào xe chen làn. Chọn sai loại tác nhân thì có thể loại nhầm cả planner an toàn nhất. IDM là luật tài xế thông minh. Nó muốn giữ một khoảng cách an toàn, lớn dần theo vận tốc của mình và theo việc mình đang lao tới xe trước nhanh cỡ nào.

Đổi tham số là đổi tính cách tài xế. Cùng một cú phanh của xe dẫn, tài xế thận trọng còn cách hai mươi tư mét, tài xế liều lĩnh chỉ còn mười mét. Trong Phòng phát lại, Minh kéo độ trễ phản ứng của các tài xế lên một giây. Lần này xe bám đuôi không kịp, va chạm là thật.

Vậy tác nhân phải giống người thật. Nhanh quá hay chậm quá đều cho kết luận sai. Trên khuôn viên, người đi bộ cũng thế. Trong nhật ký gốc, một sinh viên đứng chờ cho robot đi qua trước.

Bản mới thận trọng hơn, phanh lại nhường. Nhưng người trong nhật ký vẫn đứng chờ, vì nhật ký bảo thế. Hai bên đứng nhìn nhau mãi. Ngược lại, nếu robot đi lệch đường cũ, người trong nhật ký cứ bước thẳng, và va chạm giả xuất hiện.

Muốn đúng, người trong mô phỏng phải nhìn thấy robot và phản ứng theo nó. Có ba cách mô hình hoá xe và người khác. Phát lại thì đơn giản nhưng không phản ứng. Theo luật như IDM thì dễ kiểm soát, dễ quét tham số.

Học từ dữ liệu thì thực tế hơn, và cho nhiều tương lai khả dĩ. Bộ đánh giá Waymo Sim Agents yêu cầu ba mươi hai tương lai cho mỗi cảnh.

Dù cách nào, tác nhân phải được kiểm độ chân thực: phân bố khoảng cách, gia tốc, thời điểm qua đường trong mô phỏng phải khớp với phân bố đã ghi.

Dòng năm của Phiếu: mọi điểm vòng kín phải chấm với tác nhân phản ứng, và báo cáo ghi rõ dùng loại tác nhân nào.

### 3.7 7. Điểm vòng hở đẹp vẫn bị chặn (03:47)

> Tên file video: `09_7. Điểm vòng hở đẹp vẫn bị chặn.mp4` · Wistia ID: `8098bbcipl`

Thứ Năm, Minh muốn biết điều vừa thấy trên một đoạn phố có còn đúng trên dữ liệu lớn không. Anh chạy lại thí nghiệm của đội học máy trên OpenPAV. Gần mười nghìn quỹ đạo bám xe, bỏ ba trăm tám mươi ba bản trùng, rồi chia bảy mươi ba mươi theo từng quỹ đạo. Chia theo khung hình thì hai khung liền kề, gần như giống hệt, sẽ rơi vào cả hai phía. EgoMLP và PercMLP dùng cùng một mạng nhỏ. Đầu vào là hai mươi hai số vận tốc trong hai giây qua;

PercMLP có thêm hai số về xe dẫn: khoảng cách và vận tốc. Đầu ra là độ đổi vận tốc trong ba giây tới. Lấy số thứ năm, độ đổi sau nửa giây, chia cho nửa giây, ra lệnh gia tốc. Bảng thứ nhất là bảng của email thứ Hai.

Bảng thứ hai là va chạm khi mỗi planner tự lái trên các quỹ đạo nhật ký. IDM đứng cuối về L2 nhưng đứng đầu về an toàn, không phẩy một phần trăm. PercMLP không phẩy tám. EgoMLP, hạng hai về L2, va chạm hai mươi tư phần trăm.

Và với EgoMLP, chỉ đổi hạt giống ngẫu nhiên khi huấn luyện, tỉ lệ va chạm đã nhảy từ mười hai đến ba mươi sáu phần trăm. Đúng như trên đoạn phố. Chỉ là giờ có mười nghìn quỹ đạo làm chứng. Vì sao PercMLP vẫn va chạm?

Trong nhật ký, người lái phanh mạnh nhất cũng chỉ ba phẩy sáu mét trên giây bình phương. Nhưng gần mười ba phần trăm kịch bản trong lưới cần phanh mạnh hơn thế. Mô hình học bắt chước chưa từng thấy một lần phanh như vậy. Ở hai mươi mét trên giây, một phần tư đến một phần ba số ô vẫn còn tránh được, mà PercMLP vẫn va chạm.

Đây là lệch phân bố đầu vào, covariate shift,

ở Buổi 11: khi tự lái, xe đi vào những trạng thái mà dữ liệu học chưa từng có. Cách sửa là thêm hai mươi nghìn ca cắt vào dựng trong mô phỏng,

rồi dùng DAgger: để mô hình tự lái, ghi lại đúng những trạng thái nó tự đi vào, nhờ IDM gán nhãn cho chúng, rồi huấn luyện tiếp. Mô hình học cách hồi phục từ chính sai số của nó.

Kết quả: va chạm trên nhật ký giảm còn không phẩy hai đến không phẩy ba phần trăm. Ở hai mươi mét trên giây, từ một phần ba xuống chưa tới hai phần trăm. Nhưng L2 vòng hở xấu đi, từ 0,62 lên 0,80 m.

Bấm dừng: phát hành bản nào, PercMLP hay PercMLP+? PercMLP+. L2 tăng vì nó không còn bắt chước từng nhịp của người lái, mà lái an toàn hơn. Điểm vòng hở không đo chất lượng lái.

Đội học máy đã dựng sẵn một cổng bảy quy tắc. Ba bản đầu bị chặn, chỉ PercMLP+ qua cả bảy.

Bấm dừng và đọc bảng: EgoMLP bị chặn ở quy tắc nào mà PercMLP thì qua? R5, ổn định theo hạt giống. Tỉ lệ va chạm của EgoMLP nhảy từ mười hai đến ba mươi sáu phần trăm tuỳ hạt giống. Đọc kỹ hai quy tắc.

R2 chỉ hỏi "không kém IDM". R7 đếm số kịch bản, chưa đo độ bao phủ như chặng bốn. Vậy PercMLP+ tốt hơn IDM chứ? Chưa, chị ạ.

Nó qua cổng, nhưng chỉ không kém IDM. Va chạm không phẩy hai đến không phẩy ba phần trăm, IDM là không phẩy một. Nó học từ nhãn của IDM, nên khó vượt được IDM.

Muốn vượt phải có thứ hơn nhãn IDM: dữ liệu robot thật, hoặc phần thưởng trong mô phỏng. Và tất cả những số này là ô tô.

Dòng sáu của Phiếu: PercMLP bị chặn. PercMLP+ chỉ không kém IDM, và chưa chạy trên robot lần nào.

### 3.8 8. Thứ Sáu: lỗi về đúng khối, về lại dữ liệu (04:20)

> Tên file video: `10_8. Thứ Sáu: lỗi về đúng khối, về lại dữ liệu.mp4` · Wistia ID: `0pabq3unr8`

Sáng thứ Sáu. Trước khi báo cáo, Minh gán mỗi lỗi của tuần vào một khối của pipeline, kèm bằng chứng từ nhật ký. Gọi là phân loại lỗi, failure taxonomy. Rồi thay từng khối bằng đáp án chuẩn, lấy từ mô phỏng hoặc nhật ký đã gán nhãn, xem tỉ lệ thành công tăng bao nhiêu.

Cách này gọi là oracle substitution. Thay nhận thức bằng đáp án chuẩn, thành công từ sáu mươi hai lên tám mươi mốt phần trăm. Các khối khác chỉ thêm hai đến bốn điểm. Điểm nghẽn là nhận thức.

Đúng như lát cắt bị che. Trong bốn mươi hai lỗi nhận thức, ba mươi bốn lỗi xảy ra ban đêm hoặc trời mưa. Bấm dừng và chọn bước sửa tiếp theo. B.

Tám mươi mốt phần trăm lỗi dồn vào một nhóm, tức là thiếu dữ liệu. Backbone lớn hơn không bù được cảnh chưa từng thấy, còn hạ ngưỡng phanh chỉ che lỗi nhận thức. Độ bền vững được đo bằng cách làm điều kiện xấu dần, rồi chấm lại đúng bộ cấu hình cũ. Minh chèn thêm độ trễ giữa nhận thức và planner.

Không thêm trễ, v2 hơn v1 tám điểm. Thêm một trăm mili giây, còn hơn bốn điểm. Thêm hai trăm, v2 tụt xuống dưới v1. det-v2 chậm hơn v1 một chút.

Trễ thêm là nó mất lợi thế. Lại thêm một nhóm phải mở ra xem. Và lỗi quay về dữ liệu. Chạy và ghi nhật ký, phát hiện lỗi, khai thác ca tương tự, gán nhãn như Buổi 04, huấn luyện lại như Buổi 05, rồi kiểm thử chống suy giảm.

Chiếc xe đạp của log-0417 sẽ đi đúng vòng đó: thành mẫu huấn luyện, và thành một ca kiểm thử cho mọi bản sau. Bấm dừng và ghép bốn tình huống với bậc kiểm thử. Đổi bộ nhận diện vật cản. Robot báo dừng giữa lối đi hôm qua.

Đổi planner. Và chuẩn bị phát hành cho hai mươi robot. Đổi nhận diện thì phát lại rồi vòng hở. Robot dừng giữa lối hôm qua thì phát lại đúng đoạn nhật ký đó.

Đổi planner thì phải vòng kín, có bộ kịch bản và tác nhân phản ứng. Còn phát hành thì chạy bóng trước, rồi mới thật từng phần. Năm bậc kiểm thử gói lại thành một cổng phát hành.

Tầng rẻ ở trên loại bản yếu trước: vòng hở, phát lại chống suy giảm, mô phỏng quét kịch bản.

Tầng bốn là chạy bóng, tiếng Anh là shadow: bản mới chạy song song trên robot thật, tính lệnh nhưng không gửi lệnh nào tới động cơ. Tầng cuối là thật từng phần, năm phần trăm số robot. Và chỉ qua cổng khi cận dưới khoảng tin cậy của mọi nhóm không kém bản cũ quá hai điểm phần trăm. Mọi nhóm.

Kể cả nhóm bị che. Thứ Sáu, chín giờ. Minh mở Phiếu phát hành v2 với sáu dòng đã điền. Em đề nghị không phát hành v2.

v1 vẫn giữ quyền điều khiển robot. Hai khối, hai hướng đi tiếp. det-v2 tốt hơn ban đêm và với vật xa, nhưng kém khi bị che, chưa qua cổng ở đêm mưa, và mất lợi thế khi trễ thêm. Em thêm dữ liệu bị che và đêm mưa, chạy lại bộ bắt buộc, rồi mới xin chạy bóng.

Planner giữ IDM. PercMLP va chạm ở bảy mươi lăm trên bảy mươi bảy ô chen làn. PercMLP+ chỉ không kém IDM, và mọi số của nó là ô tô. Nó phải học lại trên nhật ký robot.

Mỗi câu đều có một dòng trên Phiếu làm chứng. Được. Đây là câu trả lời chị cần. Đây là buổi cuối của Track 4.

Mười ba buổi ghép lại thành một pipeline: cảm biến, nhận thức, theo dõi, ước lượng, kế hoạch và điều khiển, chính sách, trên nền mạng nơ-ron, dữ liệu và huấn luyện.

Buổi 12 và hôm nay bọc quanh tất cả: mô phỏng để chạy, đánh giá để kết luận. Một lỗi ngoài đường như log-0417 truy ngược được về đúng khối, đúng buổi, và về lại dữ liệu. Khoá học dừng ở đây, nhưng ngành thì còn ba câu hỏi mở. Chứng minh an toàn với số lượt hữu hạn.

Đánh giá VLA ngoài những kịch bản đã biết. Và mô phỏng đủ thật để thay được lượt chạy thật. Thứ Hai tuần sau, mình bắt đầu từ chiếc xe đạp sau góc tường.

Nhớ giùm chị một câu: điểm trên nhật ký đẹp chưa có nghĩa là robot sẽ chạy tốt. Cảm ơn các bạn đã đi cùng Minh suốt Track 4.

## 4. Lab Assignment

> Mục Lab Assignment tồn tại trong khóa học nhưng nội dung yêu cầu nộp bài cần đăng nhập và thao tác nộp; không trích text vào file này. Xem trực tiếp mục Lab Assignment của ngày tương ứng trên web.
