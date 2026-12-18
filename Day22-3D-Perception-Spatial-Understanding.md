# Day 22: 3D Perception & Spatial Understanding

> Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception · CS07 · Thứ 3 08/12/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (tổng hợp từ transcript video + text slide để học với NotebookLM / hệ thống kiến thức)

## Cách dùng file này
- Phần I: Tóm tắt hệ thống theo slide (khung kiến thức, công thức, quy trình).
- Phần II: Transcript đầy đủ từng video (lời giảng chi tiết).

## Mục lục video
- 1. 1. Mười một phẩy ba mét, hay tám mét? (PT4M20S)
- 2. 2. Độ sâu từ ảnh (PT10M24S)
- 3. 3. Đo bằng laser, xử lý hàng chục nghìn điểm (PT7M35S)
- 4. 4. Đặt điểm LiDAR lên ảnh camera (PT4M11S)
- 5. 5. Từ point cloud đến box 3D (PT6M27S)
- 6. 6. Một bản đồ cho mọi cảm biến (PT4M48S)
- 7. 7. Hai detector 3D tiêu biểu (PT7M57S)
- 8. 8. Thứ Sáu chiều: báo cáo với chị Lan (PT3M17S)

---

# PHẦN I — TÓM TẮT HỆ THỐNG (từ slide)


### Slide 1

- VINUNI AI20K · AI IN ACTION · TRACK 4
- 07
- 3D Perception &
- Spatial Understanding
- Từ dữ liệu cảm biến đến mô hình không gian có thể dùng trong sản phẩm thực tế.
- Depth &
- Stereo
- Đo chiều sâu
- Point Clouds
- Dữ liệu 3D
- LiDAR
- Xử lý hình học
- 3D Detection
- Vị trí, kích thước
- Spatial
- Hiểu không gian
- 120 phút lý thuyết · 120 phút mini research cá nhân | Theo chương trình mới
- VinUni AI20K · Computer Vision and Robotics
- 1

### Slide 2

- Mở đầu · 0–10 phút
- Track 4 · Day 7
- Hôm nay học cách hiểu không gian ba chiều
- Lý thuyết 120 phút; mini research cá nhân 120 phút. Các slide “Đọc thêm” không bắt buộc giảng.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 2
- Nguồn: [S0]
- Thời gian
- Nội dung
- Năng lực cần đạt
- 0–10 phút
- Vai trò và đầu ra của perception 3D
- Phân biệt kết quả nhận diện 2D với hiểu không
- gian.
- 10–25 phút
- Lịch sử kiến trúc và phần cứng
- Giải thích vì sao mô hình 3D ngày càng khả thi.
- 25–50 phút
- Depth, stereo, phép biến đổi 3D
- Tính chiều sâu và vị trí điểm trong frame đích.
- 50–80 phút
- Point cloud, LiDAR, 3D detection
- Xử lý điểm; chọn detector và metric phù hợp.
- 80–100 phút
- BEV, occupancy, query-based detection
- Chọn biểu diễn không gian cho ứng dụng.
- 100–120 phút
- Case study, VLA, giao bài (5 + 10 + 5 phút)
- Liên hệ Day 11; thiết kế một thí nghiệm.

### Slide 3

- Mở đầu · 0–10 phút
- Track 4 · Day 7
- Day 7 nối tiếp Day 6 và chuẩn bị cho Day 8–10
- Phạm vi mới: không học Kalman Filter hoặc state estimation chuyên sâu hôm nay.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 3
- Nguồn: [S0]
- Day 6: đã học
- Cảm biến, hiệu chuẩn, hệ tọa
- độ và đồng bộ thời gian.
- Hôm nay dùng lại các thông
- số này để dựng 3D.
- Day 7: cần làm được
- Từ ảnh hoặc LiDAR, ước lượng
- độ sâu, tạo point cloud, nhận
- diện vật thể trong 3D và diễn
- giải hình học.
- Day 8–10: sẽ học
- Day 8: tracking và dự báo
- chuyển động.
- Day 9: ước lượng trạng thái,
- sensor fusion xác suất.
- Day 10: động học, planning
- và control.
- Đầu ra Day 7 là trạng thái không gian có đơn vị, hệ tọa độ và thời điểm rõ ràng.

### Slide 4

- Mở đầu · 0–10 phút
- Track 4 · Day 7
- Perception là cầu nối từ dữ liệu đến quyết định
- Một mô hình nhận diện chỉ giải quyết một phần của hệ thống.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 4
- Nguồn: [S0] [S18]
- Cảm biến
- RGB, LiDAR, radar
- Căn chỉnh
- Frame, thời gian
- Biểu diễn
- Depth, BEV, voxel
- Ước lượng
- Box, occupancy,
- confidence
- Ứng dụng
- Cảnh báo, đo, lập kế
- hoạch
- Giao diện đầu ra
- Đầu ra phải có hệ tọa độ,
- timestamp và định nghĩa rõ ràng.
- Ví dụ ngoài robot
- Ứng dụng AR đo phòng cần chiều
- dài thật, không cần quỹ đạo xe.
- Tình trạng hệ thống
- Ghi nhận dữ liệu quá cũ, thiếu cảm
- biến, sai hiệu chuẩn.
- Mô hình tốt không cứu được dữ liệu sai thời điểm hoặc sai hệ tọa độ.

### Slide 5

- Mở đầu · 0–10 phút
- Track 4 · Day 7
- Perception xuất hiện ở nhiều sản phẩm, không chỉ robot
- Đầu ra cần phù hợp với hành động hoặc quyết định ở tầng sau.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 5
- Nguồn: [S16] [S18] [S19] [S20] [S21]
- Ứng dụng
- Đầu vào tiêu biểu
- Đầu ra / tiêu chí
- Xe hỗ trợ lái
- Camera, radar hoặc LiDAR
- Vật cản, làn đường, vùng đi được; bỏ sót nguy
- hiểm.
- AR / đo không gian
- Camera + LiDAR / IMU
- Mô hình phòng, kích thước; sai số theo mét.
- Kiểm định công nghiệp
- RGB, 3D, tín hiệu thiết bị
- Lỗi sản phẩm, vị trí; bỏ lọt và loại nhầm.
- Nông nghiệp chính xác
- Camera + thông tin máy / vị trí
- Vị trí cỏ dại, điều khiển vòi; hit rate, độ trễ.
- Drone / kho hàng
- Stereo, LiDAR, RGB, lực
- Vùng an toàn hoặc trạng thái tiếp xúc; rủi ro va
- chạm.

### Slide 6

- 01
- Perception stack đã thay đổi như thế nào?
- Từ các quy tắc trên ảnh đến biểu diễn 3D, mô hình hợp nhất và học end-
- to-end.
- VinUni AI20K · Track 4
- 6

### Slide 7

- Lịch sử · 10–25 phút
- Track 4 · Day 7
- Năm thế hệ kiến trúc thường gặp
- Các giai đoạn chồng lấn nhau. Hệ thống cổ điển vẫn có giá trị trong môi trường kiểm soát.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 7
- Nguồn: [S22] [S23] [S24] [S25] [S27] [S29] [S36]
- Giai đoạn
- Kiến trúc tiêu biểu
- Lợi ích và giới hạn
- Trước 2012
- Ngưỡng, cạnh, đặc trưng thủ công,
- stereo, Kalman
- Nhẹ, dễ giải thích; cần nhiều điều kiện và quy tắc.
- 2012–2018
- CNN cho detection/segmentation,
- fusion ở đầu ra
- Học đặc trưng tốt hơn; mỗi mô hình nhìn một phần
- cảnh.
- 2018–2021
- PointPillars, multi-view, lift-splat,
- temporal
- Bắt đầu mô hình hóa 3D và thời gian ở quy mô lớn.
- 2022–2024
- BEV transformer, query, occupancy,
- fusion sâu
- Chia sẻ biểu diễn; tốn bộ nhớ, nhạy calibration.
- 2025–2026
- Foundation depth, mô hình 4D và end-
- to-end
- Tận dụng tri thức học trước; kiểm chứng và triển
- khai khó.

### Slide 8

- Lịch sử · 10–25 phút
- Track 4 · Day 7
- Stack hiện đại học một biểu diễn chung
- Các mô hình có thể chia sẻ đặc trưng không gian thay vì chỉ ghép kết quả cuối.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 8
- Nguồn: [S22] [S23] [S25] [S26]
- Nhiều cảm biến
- Dữ liệu đồng bộ
- Encoder riêng
- Đặc trưng RGB / 3D
- View transform
- Cùng hệ tọa độ
- Fusion + temporal
- BEV / voxel / query
- Nhiều đầu ra
- Box, map, occupancy
- Lợi ích
- Thông tin hình học và ngữ nghĩa
- bổ sung nhau; nhiều tác vụ dùng
- chung biểu diễn.
- Chi phí
- Tensor lớn, nhiều phép truy cập bộ
- nhớ, cần hiệu chuẩn và dữ liệu
- huấn luyện phù hợp.
- Rủi ro
- Mất một cảm biến có thể làm mô
- hình lệch phân phối; cần đánh giá
- riêng.
- Không có một loại fusion tối ưu cho mọi thiết bị và môi trường.

### Slide 9

- Lịch sử · 10–25 phút
- Track 4 · Day 7
- Phần cứng thay đổi đã mở đường cho mô hình lớn hơn
- Kiến trúc phần cứng quyết định loại phép tính, số luồng cảm biến và mức độ trễ có thể đáp ứng.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 9
- Nguồn: [S11] [S13] [S15] [S21]
- Khối phần cứng
- Công việc phù hợp
- Ảnh hưởng đến stack
- CPU / MCU
- Điều phối, time sync, giao tiếp I/O, logic
- Giữ điều khiển và giám sát độc lập với GPU.
- ISP / DSP / FPGA
- Tiền xử lý, đồng bộ, lọc, stereo cố định
- Giảm tải GPU, độ trễ ổn định; FPGA cần
- công sức thiết kế.
- GPU / Tensor Core
- CNN, transformer, pooling BEV
- Nhiều tác vụ chạy song song; bị giới hạn
- VRAM/băng thông.
- NPU / ASIC
- Inference mạng được biên dịch và lượng
- tử hóa
- Tiết kiệm điện; operator, precision và
- runtime có thể bị hạn chế.
- SoC + DRAM + bus
- Kết nối camera, bộ nhớ, GPU/NPU
- DMA / zero-copy và bộ nhớ quyết định
- throughput thực tế.

### Slide 10

- Lịch sử · 10–25 phút
- Track 4 · Day 7
- GPU trên thiết bị edge cũng phát triển qua nhiều thế hệ
- Ví dụ dòng Jetson: thông số công bố của các SKU tiêu biểu, không phải phép so sánh FPS.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 10
- Nguồn: [S13] [S14] [S39]
- Nền tảng
- Kiến trúc GPU / bộ nhớ
- Tác động đến perception
- TX2 (Pascal)
- 256 CUDA cores; không có Tensor Core
- CNN nhỏ, xử lý ảnh truyền thống; hạn
- chế khi chạy nhiều mạng đồng thời.
- AGX Xavier (Volta)
- 512 CUDA cores, 64 Tensor Cores; tối đa 32
- TOPS
- Tăng khả năng inference INT8 và tăng tốc
- tác vụ vision.
- AGX Orin (Ampere)
- 2.048 CUDA cores, 64 Tensor Cores; tối đa
- 275 TOPS
- Hỗ trợ mô hình lớn hơn, nhiều camera và
- pipeline song song.
- AGX Thor / T5000
- (Blackwell)
- 2.560 CUDA cores, 96 Tensor Cores thế hệ 5;
- 128 GB RAM, tối đa 2.070 FP4 TFLOPS
- sparse
- Tăng dung lượng cho multi-task,
- transformer và foundation model; vẫn
- phải đo độ trễ và điện năng.
- Không lấy tỉ lệ TOPS/TFLOPS khác precision để suy ra tốc độ tăng theo thế hệ.

### Slide 11

- 02
- Từ pixel đến tọa độ 3D
- 25–50 phút · Depth estimation, stereo vision và các phép biến đổi hệ tọa
- độ.
- VinUni AI20K · Track 4
- 11

### Slide 12

- Hình học · 25–50 phút
- Track 4 · Day 7
- Ước lượng độ sâu: vì sao ảnh RGB chưa đủ?
- Một pixel là một tia nhìn, không phải vị trí 3D duy nhất.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 12
- Nguồn: [S28] [S29]
- Mặt phẳng ảnh
- A
- B
- Camera
- Cùng pixel, hai độ sâu có thể khác nhau
- Relative depth
- Biết điểm nào gần hoặc xa hơn; không tự suy ra
- khoảng cách thật.
- Metric depth
- Ước lượng độ sâu theo mét; phải kiểm tra camera,
- scale và miền dữ liệu.
- Không lấy trực tiếp bản đồ màu depth làm khoảng cách tuyệt đối.

### Slide 13

- Hình học · 25–50 phút
- Track 4 · Day 7
- Bốn cách lấy độ sâu và điều kiện áp dụng
- Chọn phương pháp theo chi phí cảm biến, yêu cầu độ chính xác và môi trường.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 13
- Nguồn: [S28] [S29] [S30] [S16]
- Phương pháp
- Cơ chế
- Điểm yếu
- Stereo (SGM / deep stereo)
- Hai camera; z = fB/d từ độ chênh ảnh d
- Vùng ít texture, che khuất, ánh sáng
- yếu; độ sâu xa kém chính xác.
- Monocular depth
- Một ảnh
- mô hình học prior hình học
- →
- Scale không rõ với relative depth; sai
- trên miền dữ liệu mới.
- ToF / LiDAR
- Đo trực tiếp thời gian bay hoặc khoảng
- cách
- Thưa, phản xạ, nhiễu môi trường, chi
- phí / tầm đo.
- Depth completion / prompt
- RGB + depth thưa
- depth dày
- →
- Lỗi tại biên; cần đồng bộ và kiểm tra
- ground truth độc lập.

### Slide 14

- Hình học · 25–50 phút
- Track 4 · Day 7
- Relative depth và metric depth không thể dùng thay nhau
- Một ảnh đơn thường không đủ thông tin để xác định kích thước tuyệt đối.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 14
- Nguồn: [S28] [S30]
- Relative depth
- Cho biết vật nào gần hoặc xa
- hơn. Giá trị có thể là inverse
- depth và không có đơn vị
- mét.
- Metric depth
- Dự đoán độ sâu theo đơn vị
- vật lý. Checkpoint và camera
- domain ảnh hưởng đến độ
- chính xác; vẫn cần kiểm định.
- Depth completion
- Dùng các phép đo depth thưa
- làm điều kiện để tạo bản đồ
- depth dày hơn. Đo sai số trên
- điểm ground truth không cấp
- vào mô hình.
- Nếu một vật ở 2 m và vật khác ở 4 m, relative depth chưa đủ để tính hành trình gắp vật.

### Slide 15

- Hình học · 25–50 phút
- Track 4 · Day 7
- Stereo vision tìm cùng một điểm trong hai ảnh
- Sau khi hiệu chỉnh (rectification), điểm tương ứng nằm trên cùng hàng ảnh. Sơ đồ minh họa.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 15
- Nguồn: [S40] [S41]
- Hai ảnh đã rectified
- Ảnh trái (uL)
- Ảnh phải (uR)
- Tìm disparity d = uL
- uR
- −
- 1. Hiệu chỉnh nội tại và ngoại tại.
- 2. Rectify cặp ảnh, tìm cặp pixel tương
- ứng.
- 3. Từ d và baseline B, tính z = fB/d.
- 4. Đánh dấu vùng che khuất, không khớp
- hoặc d không hợp lệ.
- Không lấy chênh lệch pixel của hai ảnh chưa rectified rồi áp dụng trực tiếp công thức stereo.

### Slide 16

- Hình học · 25–50 phút
- Track 4 · Day 7
- Stereo đã phát triển từ matching cổ điển đến mô hình học sâu
- Đầu ra chung vẫn là disparity; muốn đổi sang mét cần calibration và baseline đúng.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 16
- Nguồn: [S41] [S42] [S43]
- Thế hệ
- Cách hoạt động
- Khi nào nên dùng
- SGBM (OpenCV)
- So khớp vùng ảnh, tối ưu chi phí và tính trơn
- theo nhiều hướng.
- Baseline CPU, dễ chạy và chỉnh; yếu ở
- vùng ít texture.
- RAFT-Stereo (2021)
- Học đặc trưng, tạo tương quan đa mức và
- tinh chỉnh disparity lặp.
- Cải thiện matching trong nhiều cảnh;
- cần GPU nếu yêu cầu tốc độ.
- FoundationStereo (2025)
- Học stereo trên dữ liệu tổng hợp đa dạng,
- tận dụng prior của mô hình thị giác.
- Thử zero-shot trên miền mới; vẫn đo
- lỗi, VRAM và latency.

### Slide 17

- Hình học · 25–50 phút
- Track 4 · Day 7
- Độ sâu sai vài pixel có thể lệch hàng mét
- Với stereo: z = fB/d. Ví dụ giả lập f = 800 px, B = 0,2 m, độ chênh d = 8 px. (Không phải benchmark.)
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 17
- Đo đúng
- z = 160 / 8 = 20 m.
- Camera cần biết chính xác
- tiêu cự f và baseline B.
- Đo lệch 1 pixel
- d = 7 px
- z
- 22,86 m.
- →
- ≈
- Sai khoảng 2,86 m chỉ vì
- chênh lệch 1 pixel.
- Khi vật ở xa
- d càng nhỏ thì độ nhạy càng
- lớn.
- Cần đánh giá theo khoảng
- cách, không chỉ dùng sai số
- trung bình.
- Thử giải thích vì sao sai số 1 pixel ở vật gần thường ít nghiêm trọng hơn.

### Slide 18

- Hình học · 25–50 phút
- Track 4 · Day 7
- Từ depth map đến point cloud và BEV
- Depth map có thể biến thành dữ liệu 3D nếu biết nội tại camera và hệ tọa độ.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 18
- Nguồn: [S28] [S29]
- Pixel (u,v)
- Depth z theo trục
- quang
- K⁻¹
- Tia nhìn camera
- Điểm 3D
- p_cam = z K⁻¹[u,v,1]ᵀ
- T_ego
- cam
- ←
- Đưa về frame chung
- Raster hóa
- Grid x-y hoặc voxel
- Điều kiện
- Depth phải là z theo trục quang;
- nếu là range theo tia, cần đổi quy
- ước.
- Sai số truyền đi
- Lỗi depth, K hoặc extrinsic làm
- điểm 3D và cell BEV bị lệch.
- Đầu ra
- Pseudo point cloud không phải
- LiDAR đo thật; phải giữ confidence
- và nguồn.
- Một bản đồ BEV đẹp chưa chứng minh được tọa độ đúng.

### Slide 19

- Hình học · 25–50 phút
- Track 4 · Day 7
- Phép biến đổi cứng đưa điểm về đúng hệ tọa độ
- Quy ước T_A
- B biến đổi một điểm biểu diễn trong frame B sang frame A; vector cột.
- ←
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 19
- Nguồn: [S40] [S53]
- Xoay và tịnh tiến
- p_A = R_A
- B p_B + t_A
- B
- ←
- ←
- R là ma trận xoay 3×3, t là
- vector dịch chuyển tính bằng
- mét.
- Dạng đồng nhất
- p
- _A = T_A
- B
- p
- _B, với
- p
- =
- ←
- [x,y,z,1]ᵀ.
- Ghép phép biến đổi bằng
- phép nhân ma trận.
- Đổi chiều
- T_B
- A = (T_A
- B)⁻¹.
- ←
- ←
- Phép xoay có R⁻¹ = Rᵀ; phần
- dịch ngược là
- Rᵀt.
- −
- Luôn ghi rõ frame nguồn, frame đích, quy ước trục, đơn vị và timestamp.

### Slide 20

- Hình học · 25–50 phút
- Track 4 · Day 7
- Ví dụ: từ điểm trên ảnh đến tọa độ gắp vật
- Camera đã hiệu chỉnh; giả sử các trục minh họa cùng hướng để dễ tính.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 20
- Nguồn: [S40] [S53]
- Pixel + depth
- u=420, v=290, z=2 m
- Nội tại K
- fx=fy=500; cx=320,
- cy=240
- Camera frame
- (0,4; 0,2; 2) m
- Base frame
- Cộng t=(0,1; 0; 0) m
- Điểm mục tiêu
- (0,5; 0,2; 2) m
- Tính ngược từ ảnh
- x = (u
- cx)z/fx; y = (v
- cy)z/fy.
- −
- −
- Khi robot chuyển động
- p_world = T_world
- base(t)
- ←
- T_base
- cam p_cam. Dùng pose
- ←
- đúng thời điểm đo.
- Cần thêm gì để gắp?
- Vị trí chưa đủ: cần hướng
- vật/gripper và vùng tránh va chạm.
- Day 10 sẽ dùng kết quả này.
- Ví dụ chỉ minh họa số học; hệ trục camera optical và robot base thật thường khác hướng.

### Slide 21

- Hình học · 25–50 phút
- Track 4 · Day 7
- Kiểm chứng phép biến đổi bằng cách chiếu LiDAR lên ảnh
- Dùng thông số camera tương ứng với ảnh đã resize/rectify.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 21
- Nguồn: [S40]
- p_L
- Điểm trong LiDAR
- T_C
- L
- ←
- Đưa sang camera
- z_C > 0
- Loại điểm sau camera
- K, distortion
- Chiếu lên pixel
- Overlay
- So với biên/vật thật
- Phép chiếu
- u = fx·x/z + cx; v = fy·y/z + cy (ảnh
- rectified).
- Kiểm tra trực quan
- Mép tường, cạnh xe và điểm sâu
- phải nằm đúng vị trí.
- Kiểm tra định lượng
- Reprojection error (pixel) trên các
- điểm tương ứng đã biết; kiểm tra
- cả vùng gần và xa.
- Nếu đồng bộ sai, phép chiếu vật đang chuyển động có thể lệch dù ma trận hiệu chuẩn đúng.

### Slide 22

- 03
- Xử lý point cloud và phát hiện vật thể 3D
- 50–80 phút · Từ điểm đo LiDAR đến hình học và vị trí vật thể có thể sử
- dụng.
- VinUni AI20K · Track 4
- 22

### Slide 23

- Point cloud · 50–80 phút
- Track 4 · Day 7
- Point cloud là tập hợp các điểm, không phải ảnh 3D
- Mỗi điểm có tọa độ 3D; số điểm và mật độ có thể thay đổi theo khung hình.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 23
- Nguồn: [S44] [S53] [S54]
- Dữ liệu gốc
- LiDAR thường lưu x, y, z,
- intensity; tùy cảm biến có ring
- và thời điểm từng điểm. RGB-
- D có thể thêm màu RGB.
- Tính chất
- Point cloud không có thứ tự
- cố định như pixel. Xa cảm
- biến thường thưa hơn; có
- vùng bị che khuất.
- Lưu trữ và kiểm tra
- PCD, PLY, KITTI .bin và ROS
- PointCloud2. Đọc đúng
- schema, frame, đơn vị và số
- điểm hợp lệ.
- Không dùng chỉ số của điểm trong mảng làm tọa độ hoặc làm ID vật thể.

### Slide 24

- Point cloud · 50–80 phút
- Track 4 · Day 7
- Một pipeline LiDAR thực tế phải xử lý dữ liệu trước detector
- Ví dụ khung quét ngoài trời; việc lọc cần phù hợp bài toán, không nhất thiết làm đủ mọi bước.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 24
- Nguồn: [S44] [S45]
- Raw scan
- XYZI, timestamp
- Deskew + ROI
- Bù chuyển động, cắt
- vùng
- Lọc nhiễu
- Outlier, điểm lỗi
- Downsample
- Voxel/pillar, giữ chi tiết
- Đầu ra
- Detect / map / cluster
- Deskew
- Dùng thời điểm từng điểm và
- chuyển động cảm biến để đưa
- điểm về cùng thời điểm tham
- chiếu.
- Downsampling
- Voxel grid lấy đại diện mỗi ô;
- nhanh hơn nhưng có thể mất cột
- mảnh hoặc vật xa.
- Ground removal
- Chỉ bỏ mặt đất nếu tác vụ cho
- phép. Với map địa hình, mặt đất
- chính là tín hiệu quan trọng.
- Đo số điểm còn lại, latency và recall vật nhỏ trước/sau từng thao tác.

### Slide 25

- Point cloud · 50–80 phút
- Track 4 · Day 7
- Lọc và phân cụm có thể tạo baseline không cần mạng neural
- Sơ đồ điểm minh họa; không phải kết quả từ dữ liệu thật.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 25
- Nguồn: [S44] [S45]
- 1. Điểm thô
- Nhiễu + nền + vật thể
- 2. RANSAC mặt đất
- Tách nền theo mô hình mặt phẳng
- 3. DBSCAN phân cụm
- Cụm điểm ứng viên vật thể
- RANSAC có thể bỏ nhầm vật trên dốc; DBSCAN dễ tách nhầm vật ở xa nếu dùng một bán kính cố định.

### Slide 26

- Point cloud · 50–80 phút
- Track 4 · Day 7
- Mỗi cách biểu diễn point cloud đánh đổi chi tiết và tốc độ
- Cùng một đám mây điểm có thể được xử lý trực tiếp hoặc chuyển về lưới.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 26
- Nguồn: [S47] [S48] [S49]
- Biểu diễn
- Cách tổ chức
- Ưu / nhược điểm
- Point-based
- Mỗi điểm là một mẫu; học đặc trưng của
- điểm và lân cận.
- Giữ chi tiết; khó tối ưu lân cận khi số điểm
- lớn.
- Voxel 3D
- Chia không gian thành ô x-y-z; chỉ xử lý
- voxel có điểm khi dùng sparse conv.
- Giữ cấu trúc 3D; kích thước voxel ảnh
- hưởng chi tiết và bộ nhớ.
- Pillar / BEV
- Chia x-y thành các cột, gom đặc trưng
- chiều cao vào kênh.
- Dùng CNN 2D hiệu quả; nén thông tin chiều
- cao.
- Range image
- Chiếu scan LiDAR lên lưới góc ngang/dọc.
- Dạng 2D gọn; méo theo góc, phụ thuộc cấu
- hình scan.

### Slide 27

- Point cloud · 50–80 phút
- Track 4 · Day 7
- Ghép hai đám mây điểm để hiểu một không gian lớn hơn
- Registration tìm phép biến đổi sao cho các vùng tương ứng khớp nhau.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 27
- Nguồn: [S46]
- Khởi tạo
- Dùng pose đã biết hoặc đặc
- trưng hình học để có ước
- lượng T ban đầu.
- ICP
- Lặp tìm điểm tương ứng và
- tối ưu phép xoay/tịnh tiến để
- giảm khoảng cách. Point-to-
- plane dùng pháp tuyến bề
- mặt.
- Giới hạn
- Ít vùng chồng lấp, vật động
- hoặc khởi tạo sai có thể khiến
- ICP hội tụ sai. Đo fitness,
- inlier RMSE và so với pose
- chuẩn nếu có.
- Registration không đồng nghĩa SLAM hoàn chỉnh. SLAM còn cần theo dõi pose, map và xử lý vòng lặp.

### Slide 28

- 3D detection · 50–80 phút
- Track 4 · Day 7
- Một 3D bounding box mô tả nhiều hơn một hình chữ nhật
- Quy ước minh họa frame ego: x tiến, y trái, z lên; box có tâm hình học.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 28
- Nguồn: [S51] [S52] [S53]
- (x, y, z)
- l
- w
- h
- yaw: góc quay quanh z
- Đầu ra thường gặp
- class, score, x, y, z, l, w, h, yaw.
- Một số mô hình dự đoán thêm vận tốc.
- Với vật thể gắp được, có thể cần pose 6D (3
- vị trí + 3 hướng quay).
- Dataset có thể dùng tâm đáy thay cho tâm hình học hoặc đổi thứ tự l/w/h; phải đọc quy ước.

### Slide 29

- 3D detection · 50–80 phút
- Track 4 · Day 7
- Các kiến trúc 3D detection phát triển như thế nào?
- PointNet là nền tảng học trên tập điểm; các detector sau đây phát triển các backbone và head khác nhau.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 29
- Nguồn: [S47] [S48] [S49] [S50]
- Kiến trúc
- Ý tưởng chính
- Đánh đổi
- PointNet (2017)
- MLP cho từng điểm, max pooling bất biến hoán
- vị.
- Học đặc trưng trực tiếp; không phải
- detector hoàn chỉnh.
- VoxelNet (2018)
- Học đặc trưng trong voxel, xử lý không gian 3D
- rồi dự đoán box.
- Giữ hình học; phép tính 3D có thể
- nặng.
- PointPillars (2019)
- Mã hóa các cột đứng thành pseudo-image BEV
- cho CNN 2D.
- Thiết kế hiệu quả; cần cân bằng kích
- thước pillar.
- CenterPoint (2021)
- Phát hiện tâm vật thể trong BEV, hồi quy box và
- hướng.
- Head linh hoạt; phụ thuộc backbone
- và chất lượng lưới.

### Slide 30

- 3D detection · 50–80 phút
- Track 4 · Day 7
- PointPillars và CenterPoint có thể kết hợp trong một pipeline
- PointPillars là cách mã hóa đầu vào; CenterPoint mô tả cách dự đoán đối tượng dựa trên tâm.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 30
- Nguồn: [S49] [S50] [S54]
- Point cloud
- Cắt ROI
- Pillar / voxel
- Gom điểm, encode
- Backbone
- BEV feature map
- Center head
- Heatmap + regression
- Decode
- 3D boxes + score
- Tâm vật thể
- Head học heatmap lớp, offset tâm,
- chiều cao, kích thước, yaw và có
- thể vận tốc.
- Sau dự đoán
- Giải mã về mét, lọc score và loại
- các dự đoán trùng theo NMS phù
- hợp.
- Tại sao hữu ích?
- Tách representation khỏi head
- giúp thử kiến trúc và tài nguyên dễ
- hơn.
- Kiểm tra cách xử lý yaw, kích thước, class map và frame trước khi so sánh checkpoint.

### Slide 31

- 3D detection · 50–80 phút
- Track 4 · Day 7
- Đánh giá 3D detection khác đánh giá detection 2D
- Ví dụ minh họa: cùng tâm nhưng box sai kích thước sẽ có IoU thấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 31
- Nguồn: [S51] [S52]
- Metric
- Định nghĩa thực dụng
- Lưu ý
- 3D IoU / BEV IoU
- Giao / hợp của thể tích 3D hoặc diện tích hình
- chiếu BEV.
- BEV IoU không phản ánh sai chiều cao.
- KITTI 3D AP
- Tính precision–recall từ ngưỡng 3D IoU theo
- lớp và mức độ khó.
- Không thay thế bằng AP 2D; dùng
- evaluator chính thức.
- nuScenes mAP / NDS
- mAP dùng khoảng cách tâm trên mặt phẳng;
- NDS kết hợp AP và lỗi translation, scale,
- orientation, velocity, attribute.
- Không so trực tiếp AP giữa KITTI và
- nuScenes.
- Metric dự án
- Recall theo range/size, sai số tâm (m), yaw (độ),
- p95 latency.
- Báo cáo cả vật nhỏ, xa, bị che và
- trường hợp thiếu dữ liệu.

### Slide 32

- 04
- Biểu diễn không gian phục vụ quyết định
- 80–100 phút · BEV, occupancy và mô hình 3D đa góc nhìn. Sensor fusion
- chỉ được giới thiệu ở mức kiến trúc.
- VinUni AI20K · Track 4
- 32

### Slide 33

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- BEV giúp các cảm biến cùng nhìn một bản đồ
- BEV (bird’s-eye view) biểu diễn mặt phẳng nhìn từ trên xuống; không mặc định chứa thông tin chiều cao.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 33
- Nguồn: [S22] [S23] [S25]
- Ảnh từ camera trước và camera bên
- Đặc trưng được đưa về tọa độ chung
- Bản đồ BEV (minh họa)
- Ego
- Vật cản
- BEV hữu ích khi cần so sánh vị trí, khoảng cách hoặc vùng có thể đi qua.

### Slide 34

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- Lift–Splat–Shoot chuyển đặc trưng ảnh vào BEV như thế nào?
- LSS (ECCV 2020) tạo đặc trưng 3D từ nhiều camera; depth thường là phân phối xác suất theo các bin.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 34
- Nguồn: [S22]
- Encode
- Feature map 2D
- Lift
- Đặc trưng × P(depth
- bin)
- Transform
- Frustum
- ego
- →
- Splat
- Gom vào cell BEV
- Shoot
- Head cho tác vụ
- Depth uncertainty
- Một pixel có thể đóng góp vào
- nhiều cell, theo xác suất độ sâu.
- Tại sao cần pooling
- Các điểm từ nhiều camera rơi vào
- cùng cell; gom đặc trưng thành
- tensor chung.
- Đổi độ phân giải
- Cell nhỏ giữ chi tiết nhưng làm
- tăng kích thước tensor và chi phí
- tính toán.
- LSS không đơn giản là ghép ảnh panorama; mỗi camera có hình học riêng.

### Slide 35

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- BEVFormer tìm đặc trưng theo vị trí và thời gian
- Bản ECCV 2022 dùng nhiều camera; BEV query dạng lưới đại diện cho các vị trí trong không gian.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 35
- Nguồn: [S23]
- Ảnh nhiều camera
- Encoder đa mức
- BEV queries
- Lưới vị trí ego
- Spatial attention
- Lấy đặc trưng từ view
- liên quan
- Temporal
- attention
- Kết hợp BEV lịch sử
- Head
- 3D box / bản đồ
- Điểm mạnh
- Hợp nhất nhiều góc nhìn và thông
- tin lịch sử trong một biểu diễn.
- Điều kiện
- Phải đưa BEV cũ về frame hiện tại
- bằng ego-motion; thiếu camera
- cần được kiểm thử.
- Chi phí
- Attention và lịch sử làm tăng
- VRAM/latency; cần đo theo số
- camera và kích thước lưới.
- BEVFormer 2022 là camera-only; các biến thể về sau có thể dùng thêm cảm biến.

### Slide 36

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- Query-based detection tìm đối tượng trực tiếp trong 3D
- DETR3D dùng một tập truy vấn đối tượng thưa, thay vì dự đoán dày ở mọi cell.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 36
- Nguồn: [S24]
- Object queries
- Vị trí tham chiếu 3D
- Project
- 3D
- từng ảnh
- →
- Sample
- Lấy feature camera
- Refine
- Cập nhật query
- Predict
- Class + 3D box
- Tại sao hữu ích
- Có thể kết hợp bằng chứng từ
- nhiều view mà không cần depth
- map dày trước khi phát hiện.
- Khác center-based
- Center-based dự đoán tâm trên
- lưới; query-based tinh chỉnh một
- tập giả thuyết đối tượng.
- Giới hạn
- Query có thể bỏ sót vật nhỏ/xa;
- calibration và số query ảnh hưởng
- kết quả.
- Query là vector học được, không phải câu hỏi ngôn ngữ gửi vào LLM.

### Slide 37

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- Bounding box và occupancy trả lời hai câu hỏi khác nhau
- Box mô tả đối tượng đã phát hiện; occupancy mô tả vị trí không gian đang có vật thể.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 37
- Nguồn: [S27] [S5]
- 3D box / footprint (minh họa)
- Vật lạ có thể không nằm trong danh sách lớp.
- Occupancy grid (lát cắt BEV)
- Xanh: free · Đỏ: occupied · Xám: unknown
- Unknown khác free: vùng chưa quan sát không được coi mặc định là an toàn.

### Slide 38

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- Occupancy grid không chỉ là một bản đồ nhị phân
- Các biểu diễn có độ phức tạp khác nhau, tùy tác vụ và lượng tài nguyên.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 38
- Nguồn: [S27] [S34] [S36]
- 2D occupancy
- Mỗi ô (x,y) có xác suất chiếm
- dụng.
- Phù hợp vùng di chuyển trên
- mặt sàn; không thể phân biệt
- vật phía trên đầu.
- 3D semantic occupancy
- Mỗi voxel (x,y,z) dự đoán
- free / occupied và có thể gắn
- lớp ngữ nghĩa.
- Biểu diễn vật có hình dạng
- bất kỳ.
- 4D occupancy / flow
- Dự báo sự thay đổi theo thời
- gian và chuyển động của
- vùng chiếm dụng.
- Hữu ích khi đánh giá không
- gian tương lai.
- Một hệ thống có thể dùng cả box, occupancy và track; chúng không loại trừ nhau.

### Slide 39

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- Một lưới 3D có thể làm đầy bộ nhớ rất nhanh
- Ví dụ minh họa: vùng 100 m × 100 m × 6 m, mỗi voxel cạnh 0,25 m.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 39
- Nguồn: [S34]
- Số voxel
- 400 × 400 × 24 = 3,84 triệu
- voxel.
- Nếu giảm cạnh còn một nửa,
- số voxel tăng 8 lần.
- Bộ nhớ
- 32 kênh FP16: 3,84 triệu × 32
- × 2 byte
- 246 MB cho một
- ≈
- tensor.
- Chưa tính activations, batch
- hay temporal.
- Cách xử lý
- Sparse voxel, vùng gần có độ
- phân giải cao, biểu diễn nén
- hoặc truy vấn thưa.
- Đo ảnh hưởng đến vật nhỏ và
- vật xa.
- Chọn độ phân giải theo kích thước vật cản tối thiểu mà sản phẩm phải nhìn thấy.

### Slide 40

- Biểu diễn 3D · 80–100 phút
- Track 4 · Day 7
- Đánh giá cả mô hình lẫn hành vi của hệ thống
- Không dùng một metric duy nhất để quyết định stack đã sẵn sàng.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 40
- Nguồn: [S28] [S31] [S27]
- Đầu ra
- Metric tiêu biểu
- Câu hỏi cần trả lời
- Depth
- AbsRel, RMSE (m), δ1
- Sai bao nhiêu, nhất là vùng gần nguy hiểm / vật
- xa?
- 3D detection
- mAP, NDS, mATE (m)
- Bỏ sót lớp nào? Sai vị trí / hướng / vận tốc ở
- đâu?
- Occupancy
- IoU, mIoU, free-space false
- negative/positive
- Có gọi nhầm ô occupied thành free không?
- Fusion robustness
- Δmetric, retention, degraded
- availability
- Khi thiếu sensor hoặc lệch thời gian, mức giảm
- là bao nhiêu?
- Runtime
- p50/p95, FPS, memory, công suất
- Hệ thống còn đáp ứng deadline khi tải cao
- không?

### Slide 41

- 05
- Perception 3D trong sản phẩm thực tế
- 100–105 phút · Chọn một case 3D; đọc thêm các case còn lại. 105–115
- phút · Kiến trúc VLA.
- VinUni AI20K · Track 4
- 41

### Slide 42

- Ứng dụng · chọn ví dụ
- Track 4 · Day 7
- Tesla: từ nhận diện từng camera đến mô hình không gian
- Các mốc công khai; chi tiết nội bộ của bản FSD mới không được công bố đầy đủ.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 42
- Nguồn: [S1] [S2] [S3] [S4] [S5] [S6] [S7] [S38]
- Mốc
- Cảm biến / phần cứng
- Thay đổi kiến trúc
- 2014 (HW1)
- Một camera trước, radar, ultrasonic
- ADAS đời đầu; phạm vi quan sát hạn chế.
- 2016 (HW2)
- Camera 360°, radar trước, ultrasonic, máy
- tính mới
- Tăng vùng phủ, thu dữ liệu đa cảm biến.
- 2019 (HW3)
- Máy tính FSD chuyên dụng, hai chip
- Tăng năng lực suy luận mạng và dự phòng
- tính toán.
- 2021–2022
- Tesla Vision; multi-camera video
- AI Day 2021: vector space, temporal; 2022:
- occupancy network.
- 2024 trở đi
- FSD v12+; các cấu hình HW khác nhau
- V12 chuyển city-streets stack sang mạng end-
- to-end; vẫn là FSD Supervised.

### Slide 43

- Ứng dụng · chọn ví dụ
- Track 4 · Day 7
- Tesla AI Day: vì sao vector space và occupancy quan trọng?
- Sơ đồ diễn giải từ hai buổi AI Day (2021, 2022), không phải sơ đồ mã nguồn FSD hiện hành.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 43
- Nguồn: [S4] [S5] [S6]
- 8 camera (2021)
- Video nhiều view
- Đặc trưng
- Hợp nhất không gian
- Temporal
- Lịch sử + chuyển động
- World model
- Vector space /
- occupancy
- Planner
- Dùng thông tin cảnh
- Cải thiện so với 2D
- Xe bị chia cắt giữa hai camera có
- thể được nhận thức trong cùng
- một không gian.
- Occupancy 2022
- Mô tả vật thể hình dạng tùy ý và
- chuyển động, không chỉ danh sách
- class/box.
- Giới hạn
- Camera không đo khoảng cách
- trực tiếp; lóa, che khuất, thời tiết
- và scale vẫn cần kiểm chứng.
- Video: AI Day 2021 từ 48:44; AI Day 2022 từ 1:12:11 (occupancy network).

### Slide 44

- Ứng dụng · chọn ví dụ
- Track 4 · Day 7
- Apple RoomPlan: perception cho AR, kiến trúc và bất động sản
- RoomPlan ra mắt năm 2022, dùng camera và LiDAR trên iPhone/iPad tương thích.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 44
- Nguồn: [S18]
- RGB + LiDAR
- Scan phòng
- Room layout
- Tường, cửa, cửa sổ
- 3D objects
- Đồ nội thất
- Parametric model
- Kích thước và loại
- Ứng dụng
- USD / floor plan
- Giá trị
- Thay việc đo và vẽ phòng thủ công
- bằng mô hình có tham số, hỗ trợ
- nội thất và AR.
- Vì sao cần fusion
- Ảnh cho ngữ nghĩa và đường biên;
- LiDAR hỗ trợ hình học theo mét.
- Cần đánh giá
- Sai số chiều dài, coverage của
- tường, độ hoàn chỉnh và đối tượng
- bị bỏ sót.
- Không nên chỉ chấm ảnh render đẹp; phải đối chiếu với kích thước thật.

### Slide 45

- Ứng dụng · chọn ví dụ
- Track 4 · Day 7
- DJI Air 3S: thêm cảm biến để xử lý môi trường tối
- So với Air 3, Air 3S bổ sung LiDAR phía trước; hệ thống còn có binocular vision và infrared phía dưới.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 45
- Nguồn: [S16] [S17]
- Cảm biến
- Stereo + LiDAR + IR
- Quan sát
- Nhiều hướng / tầm đo
- Ước lượng
- Vùng có vật cản
- Avoidance
- Đánh giá nguy cơ
- Flight logic
- Cảnh báo / tránh
- Điểm mạnh
- LiDAR bổ sung khi camera thiếu
- ánh sáng; binocular vision vẫn có
- lợi khi có texture.
- Điều kiện hãng nêu
- Vision cần bề mặt có hoa văn và
- ánh sáng phù hợp; LiDAR đêm phía
- trước 0,5–25 m, phản xạ >10%.
- Bài học
- Cần đo false-free, tỷ lệ phát hiện
- theo hướng và độ trễ. Không coi
- vật mảnh hoặc kính là đã được bảo
- đảm phát hiện.
- Số đo là thông số hãng dưới điều kiện quy định; không phải đảm bảo phát hiện mọi vật.

### Slide 46

- Kết nối Day 11 · 105–115 phút
- Track 4 · Day 7
- Biết vật thể ở đâu chưa đủ để chọn hành động
- Ví dụ: xe gặp xe giao hàng đỗ sát đường; phía sau xe bị che khuất.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 46
- Nguồn: [S56] [S61]
- Hình học 3D (Day 7)
- Depth và box cho biết khoảng
- cách, hình dạng. Occupancy
- đánh dấu vật cản và vùng
- chưa quan sát được.
- Hiểu ngữ cảnh (Day 11)
- Mô hình có thể nhận ra khả
- năng người đi bộ xuất hiện từ
- vùng bị che khuất. Đó là giả
- thuyết, không phải vật thể đã
- được đo.
- Quyết định và hành động
- Một policy đề xuất giảm tốc
- hoặc quỹ đạo khác. Bộ kiểm
- tra phải xác nhận khoảng
- cách và giới hạn chuyển
- động.
- Không biến suy luận về khả năng có người thành khẳng định đã nhìn thấy người.

### Slide 47

- Kết nối Day 11 · 105–115 phút
- Track 4 · Day 7
- Ba hướng kiến trúc có thể cùng tồn tại
- Sơ đồ phân loại để học, không phải các giai đoạn bắt buộc thay thế nhau.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 47
- Nguồn: [S7] [S10] [S56] [S57]
- Kiến trúc
- Luồng thông tin
- Ưu điểm và giới hạn
- Modular
- Cảm biến
- depth/box/BEV
- prediction
- →
- →
- →
- planner
- controller
- →
- Dễ kiểm tra từng module; có thể mất thông
- tin qua giao diện.
- End-to-end
- Ảnh/video
- mạng học chung
- quỹ đạo
- →
- →
- hoặc điều khiển
- Tối ưu chung; khó truy nguyên và kiểm
- chứng từng bước.
- Reasoning-based VLA
- Ảnh + lệnh + trạng thái
- VLM suy luận +
- →
- action expert
- quỹ đạo
- →
- Khai thác tri thức ngôn ngữ; phải kiểm tra
- sai số hình học, trễ và an toàn.
- End-to-end không nhất thiết là VLA; VLA cũng không nhất thiết bỏ perception truyền thống.

### Slide 48

- Kết nối Day 11 · 105–115 phút
- Track 4 · Day 7
- Alpamayo kết nối hiểu cảnh với dự đoán quỹ đạo
- Sơ đồ diễn giải của bài giảng; kiến trúc cụ thể sẽ học ở Day 11.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 48
- Nguồn: [S56] [S57] [S58]
- Quan sát
- Ảnh nhiều camera
- Ngữ cảnh
- Lệnh, ego history
- VLM
- Đặc trưng + reasoning
- Action expert
- Quỹ đạo ứng viên
- Tầng an toàn
- Kiểm tra / điều khiển
- Super (34B)
- Mô hình phát triển AV: dự đoán
- quỹ đạo, giải thích, grounding 2D
- và auto-label.
- Edge (2B)
- Tối ưu cho DRIVE AGX Thor; suy
- luận ngôn ngữ khi cần để giảm chi
- phí tính toán.
- Không thay thế hình học
- Stack công bố vẫn có
- perception/planning truyền thống,
- policy evaluator và safety
- monitors.
- Mô hình sinh quỹ đạo không đồng nghĩa đã đạt chứng nhận vận hành tự hành.

### Slide 49

- Kết nối Day 11 · 105–115 phút
- Track 4 · Day 7
- VLM và VLA cần được kiểm tra bằng bằng chứng không gian
- Dùng lại depth, point cloud, box và occupancy đã học hôm nay.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 49
- Nguồn: [S56] [S61] [S62]
- Đầu ra mô hình
- Cách kiểm chứng
- Liên hệ khóa học
- “Vật A ở trước vật B”
- Đối chiếu trục tọa độ, độ sâu, vị trí theo frame
- được chỉ định.
- Day 7: hiểu không gian.
- “Có đường đi bên trái”
- Kiểm tra vùng free/unknown, bề rộng và
- clearance.
- Day 7 + 10: map và planning.
- Quỹ đạo / waypoint
- Đối chiếu giới hạn động học, va chạm và thời
- gian.
- Day 10: controller.
- Giải thích quyết định
- So với dữ liệu đo và hành động thực tế; không
- coi văn bản là bằng chứng.
- Day 11 + 13: VLA và closed-loop.
- Day 11 sẽ học alignment, grounding, action representation và robot policy.

### Slide 50

- Tổng kết · 115–120 phút
- Track 4 · Day 7
- Một thiết kế tốt phải bắt đầu từ yêu cầu sản phẩm
- Ví dụ: module cảnh báo vật cản ở hành lang kho, không điều khiển robot thật trong lớp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 50
- Nguồn: [S18] [S31] [S32]
- Bước
- Câu hỏi
- Quyết định minh họa
- 1. Định nghĩa nhiệm vụ
- Cần biết gì và ở khoảng cách nào?
- Vùng free/occupied trong 0–8 m; flag
- unknown khi thiếu dữ liệu.
- 2. Chọn cảm biến
- Chi phí, ánh sáng, vật nhỏ, vị trí lắp?
- RGB-D hoặc stereo; RGB-only chỉ khi sai số
- phù hợp.
- 3. Chọn biểu diễn
- Box, depth, BEV hay occupancy?
- Metric depth
- occupancy cục bộ; box bổ
- →
- sung ngữ nghĩa.
- 4. Chọn phần cứng
- Deadline, memory, nguồn điện?
- So CPU/GPU, FP32/FP16, đo p95 từ input
- đến output.
- 5. Kiểm chứng
- Dữ liệu lỗi, ngưỡng, fallback?
- Replay bình thường/che camera/lệch depth;
- degraded khi không tin cậy.

### Slide 51

- Tổng kết · 115–120 phút
- Track 4 · Day 7
- Day 7 cần bàn giao được trạng thái không gian cho ngày sau
- Ví dụ robot quan sát thùng hàng, hoặc ứng dụng đo đạc kiểm tra kích thước.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 51
- Nguồn: [S0] [S53]
- Giao diện đầu ra
- frame_id, timestamp, đơn vị
- mét, điểm/box/pose, score,
- valid mask. Ghi cả version
- calibration và quy ước box.
- Day 8: tracking
- Dùng box/tâm theo thời gian
- để ghép đối tượng, ước lượng
- chuyển động. Không gán
- track ID chỉ từ một ảnh.
- Day 9 và Day 10
- Day 9 xử lý uncertainty và
- hợp nhất trạng thái theo thời
- gian. Day 10 dùng vị trí/pose
- để lập kế hoạch và điều
- khiển.
- Perception mô tả thế giới; phần quyết định và điều khiển phải biết giới hạn của mô tả đó.

### Slide 52

- Tổng kết · 115–120 phút
- Track 4 · Day 7
- Mini research cá nhân: năm hướng đã được duyệt
- 120 phút. Mỗi học viên chọn một đề tài, chạy baseline và phương án cải tiến, đo cùng điều kiện.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 52
- Nguồn: [S0]
- Đề tài
- Yêu cầu bám Day 7
- Bằng chứng cần nộp
- Depth Completion
- Depth metric
- point cloud; đánh giá điểm giữ
- →
- lại.
- AbsRel/RMSE + sai số 3D.
- Adaptive BEV Fusion
- Căn chỉnh frame, raster hóa BEV, thử sai
- extrinsic hoặc mất điểm.
- BEV IoU + overlay; fusion là mở
- rộng.
- Open-world Occupancy
- Tạo điểm 3D và vùng free/occupied/unknown.
- Recall, IoU và false-free.
- Edge Optimization
- Benchmark trên một đầu ra 3D (depth/point
- cloud/3D detector), CPU/GPU PC được phép.
- p95, memory, chất lượng hình học.
- Perception Reliability
- Phát hiện depth/box/BEV sai do nhiễu, scale
- hoặc hiệu chuẩn.
- AUROC/AUPRC, lỗi theo mức suy
- giảm.

### Slide 53

- 06
- Phụ lục mở rộng và nghiên cứu
- Không thuộc phần bắt buộc của 120 phút lý thuyết. Dùng để học viên đọc
- thêm, thực hành nâng cao hoặc chuẩn bị Day 9.
- VinUni AI20K · Track 4
- 53

### Slide 54

- Đọc thêm · Lịch sử
- Track 4 · Day 7
- Stack truyền thống: chia bài toán thành từng bước
- Ví dụ minh họa: hệ thống kiểm tra một chi tiết trên băng chuyền có ánh sáng ổn định.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 54
- Camera
- Ảnh có trigger
- Xử lý ảnh
- Threshold, edge
- Đo hình học
- Kích thước, vị trí
- Quy tắc
- So với dung sai
- PLC / báo cáo
- Pass, fail
- Ưu điểm
- Có thể kiểm tra từng bước; chạy
- CPU/DSP nhỏ, không cần dữ liệu
- huấn luyện lớn.
- Giới hạn
- Ánh sáng thay đổi hoặc bề mặt
- mới có thể làm ngưỡng cũ mất tác
- dụng.
- Khi nên giữ
- Nếu yêu cầu đo hình học ổn định,
- quy tắc có thể rẻ và đáng tin hơn
- mô hình lớn.
- Đây là kiến trúc minh họa, không phải mô tả sản phẩm cụ thể.

### Slide 55

- Đọc thêm · Lịch sử
- Track 4 · Day 7
- Stack học sâu: mô hình từng cảm biến, hợp nhất đầu ra
- Ví dụ điển hình ở ADAS và hệ thống quan sát nhiều camera.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 55
- Nguồn: [S25] [S26]
- Camera + LiDAR
- Hai luồng dữ liệu
- Detector riêng
- 2D box / 3D box
- Căn chỉnh
- Cùng frame và thời
- gian
- Hợp nhất
- Ghép đối tượng / lọc
- Ứng dụng
- Danh sách vật thể
- Ưu điểm
- Dễ thay từng mô hình; dễ đo riêng
- camera và LiDAR.
- Giới hạn
- Các thông tin bị loại ở detector
- riêng không thể phục hồi sau khi
- hợp nhất.
- Lỗi thường gặp
- Một vật thể thành hai box hoặc bị
- ghép với vật thể khác do
- timestamp lệch.
- Mô-đun độc lập thuận lợi cho bảo trì, nhưng dễ mất thông tin.

### Slide 56

- Đọc thêm · Lịch sử
- Track 4 · Day 7
- Một ví dụ: phần cứng ADAS và edge AI qua các đời
- Số công bố của nhà sản xuất, không phải benchmark chung giữa các hãng.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 56
- Nguồn: [S11] [S13] [S14] [S38]
- Nền tảng
- Thế hệ / thông số công bố
- Ý nghĩa triển khai
- Mobileye EyeQ
- EyeQ6 Lite: 5 DL TOPS; EyeQ6 High: 34 DL
- TOPS, INT8, 7 nm
- Từ camera trước sang perception xung
- quanh xe.
- Tesla FSD computer
- 2019: 144 TOPS tổng hai chip (theo Tesla)
- Thiết kế chuyên cho mạng trên xe, có dự
- phòng; không phải 144 TOPS khả dụng cho
- mỗi bản sao.
- Jetson AGX Thor
- 2025: tối đa 2.070 FP4 TFLOPS, 128 GB; 40–
- 130 W
- Nhiều luồng video, mô hình lớn và nhiều tác
- vụ đồng thời.
- Jetson Thor vs Orin
- NVIDIA công bố 7,5× AI compute, 3,5× hiệu
- quả năng lượng
- Chỉ so trong điều kiện công bố; phải đo
- model thực trên thiết bị đích.
- Không so trực tiếp TOPS INT8 với TFLOPS FP4 hoặc với FPS thực tế.

### Slide 57

- Đọc thêm · Lịch sử
- Track 4 · Day 7
- Tối ưu pipeline quan trọng không kém tối ưu neural network
- Ví dụ phân chia công việc trên một SoC hiện đại; sơ đồ nguyên lý.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 57
- Nguồn: [S15]
- Camera I/O
- DMA vào buffer
- ISP / VIC
- Resize, color
- PVA / OFA
- Stereo, optical flow
- GPU / NPU
- Encoder, fusion
- CPU
- Output, health
- Vì sao cần tách
- Giữ các khối xử lý chạy song song,
- tránh sao chép CPU
- GPU không
- ↔
- cần thiết.
- Ví dụ đã công bố
- NVIDIA VPI: stereo disparity 8
- luồng đạt 30 FPS trên Thor T5000;
- hãng báo khoảng 10× Orin ở cùng
- mức công suất.
- Cần đo gì
- p95 end-to-end, tuổi dữ liệu, peak
- memory, điện năng và frame bị bỏ.
- Kết quả VPI là benchmark của NVIDIA, không suy rộng cho mọi mô hình.

### Slide 58

- Đọc thêm · Kiểm chứng
- Track 4 · Day 7
- Ba cấp độ sensor fusion
- Fusion không nhất thiết phải là một mô hình deep learning.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 58
- Nguồn: [S25] [S26]
- Cấp
- Cách hợp nhất
- Lợi ích / rủi ro
- Early / data-level
- Ghép dữ liệu đã căn chỉnh, ví dụ màu
- RGB vào point cloud
- Giữ nhiều thông tin thô; rất nhạy đồng bộ,
- frame và định dạng.
- Intermediate / feature-
- level
- Encoder từng modality, đưa feature về
- BEV hoặc query chung
- Học tương tác giàu thông tin; huấn luyện và
- suy luận phức tạp.
- Late / decision-level
- Ghép box, track, score hoặc posterior
- của từng mô hình
- Dễ thay module, dễ fallback; mất thông tin
- mà model riêng bỏ đi.
- Hybrid
- Kết hợp nhiều cấp; ví dụ BEV fusion +
- kiểm tra radar độc lập
- Cân bằng hiệu năng và khả năng kiểm tra;
- tăng chi phí tích hợp.

### Slide 59

- Đọc thêm · Kiểm chứng
- Track 4 · Day 7
- BEVFusion dùng một không gian chung cho camera và LiDAR
- Liu et al. (ICRA 2023) học đặc trưng camera và LiDAR trong cùng hệ tọa độ BEV.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 59
- Nguồn: [S25] [S37]
- Camera + LiDAR
- Hai luồng dữ liệu
- Encoder riêng
- RGB + lift / LiDAR +
- voxel
- BEV chung
- Align hai tensor
- Fusion encoder
- Trộn đặc trưng
- Heads
- 3D detection / map
- Thông tin bổ sung
- Camera có ngữ nghĩa dày; LiDAR
- đo hình học trực tiếp nhưng thưa.
- Kết quả công bố
- Trên nuScenes: +1,3 điểm
- mAP/NDS và +13,6 điểm mIoU
- map so với baseline công bố.
- Điều cần nhớ
- Tối ưu BEV pooling giúp tăng tốc
- view transform; không đồng nghĩa
- toàn hệ thống nhanh 40 lần.
- Các kết quả là của bài nghiên cứu trên benchmark cụ thể, không phải của Tesla/Waymo.

### Slide 60

- Đọc thêm · Kiểm chứng
- Track 4 · Day 7
- Fusion phải biết khi nào không nên tin một cảm biến
- Nếu camera bị lóa hoặc LiDAR mất gói, mức độ tin cậy của dữ liệu thay đổi.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 60
- Nguồn: [S26] [S31]
- Fusion theo độ tin cậy
- Ví dụ: hai phép đo độc lập
- cùng đại lượng, Gaussian và
- không bias. Trọng số tỉ lệ
- nghịch phương sai.
- Khi giả định sai
- Hai phép đo có thể cùng bias
- hoặc tương quan; không
- được cộng confidence tùy ý.
- Cần kiểm tra residual, hiệu
- chuẩn.
- Fallback
- Dùng health flag, valid mask,
- timestamp; huấn luyện
- modality dropout nếu phù
- hợp.
- Nếu không đủ dữ liệu, trả
- trạng thái
- degraded/unknown.
- Không được hiểu “có nhiều cảm biến” là chắc chắn có dự phòng an toàn.

### Slide 61

- Đọc thêm · Kiểm chứng
- Track 4 · Day 7
- Một ví dụ số về hợp nhất có trọng số
- Ví dụ một vật cản: camera 12 m (σ = 3 m), LiDAR 10 m (σ = 1 m). Hai phép đo độc lập, không bias.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 61
- Trọng số
- w_cam = 1/9; w_lidar = 1.
- Nguồn có phương sai thấp
- được ưu tiên hơn.
- Khoảng cách sau fusion
- z = (12/9 + 10)/(1/9 + 1) = 10,2
- m.
- Phương sai hợp nhất = 0,9
- m².
- Nếu LiDAR hỏng?
- Giả sử σ_lidar tăng lên 5 m: z
- 11,47 m.
- ≈
- Nếu dữ liệu không hợp lệ, loại
- bỏ thay vì chỉ đổi trọng số.
- Đây là minh họa hợp nhất hai phép đo tĩnh; Bayes/Kalman theo thời gian sẽ học ở Day 9.

### Slide 62

- Đọc thêm · Kiểm chứng
- Track 4 · Day 7
- Khi cảm biến lỗi, benchmark sạch có thể gây hiểu lầm
- RoboBEV (TPAMI 2025): BEVFusion camera-only; NDS trên các điều kiện corruptions công bố.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 62
- Nguồn: [S31]
- Clean
- 0.4122
- Cam crash
- 0.2777
- Frame lost
- 0.2255
- Motion blur
- 0.2788
- Low light
- 0.1076
- Snow
- 0.1461
- Nhận xét
- Low light còn
- khoảng 26% NDS
- sạch.
- Cần thiết kế đánh
- giá theo từng
- điều kiện.
- Số liệu từ repository RoboBEV, không phải đo tại lớp. Các lỗi được tạo theo benchmark.

### Slide 63

- Đọc thêm · Kiểm chứng
- Track 4 · Day 7
- Khi hệ thống sai, hãy kiểm tra theo thứ tự
- Trước khi đổi mô hình, xác định lỗi đến từ cảm biến, dữ liệu, biểu diễn hay runtime.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 63
- Nguồn: [S0] [S31]
- Lớp lỗi
- Ví dụ
- Bằng chứng tối thiểu
- Sensor health
- Camera đen, LiDAR thưa, radar ghost
- Tỷ lệ frame hợp lệ, histogram, density.
- Frame / calibration
- Chiếu 3D lệch; resize sai intrinsic
- Overlay, reprojection error trên tập kiểm tra.
- Time / ego-motion
- Vật đang chạy bị ghost
- Δt, pose, error theo tốc độ; replay trước/sau.
- Model / distribution
- Low light, class lạ, phản xạ
- Metric theo slice, ablation cùng dữ liệu.
- Runtime / output
- Queue dài, kết quả quá cũ
- p95 latency, frame age, drop rate; health flag.

### Slide 64

- Đọc thêm · Ứng dụng
- Track 4 · Day 7
- Waymo: giữ các modality bổ sung nhau
- Thế hệ 6 được giới thiệu 19/08/2024; Waymo công bố bắt đầu vận hành tự hành 12/02/2026.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 64
- Nguồn: [S8] [S9]
- Phần cứng thế hệ 6
- 13 camera, 4 LiDAR, 6 radar
- và cảm biến âm thanh ngoài
- xe (cấu hình công bố 2024).
- Tăng vùng quan sát chồng
- lấn.
- So với thế hệ trước
- Waymo công bố giảm chi phí,
- cải thiện độ phân giải, tầm
- quan sát và năng lực tính
- toán.
- Tối ưu số cảm biến nhưng giữ
- vùng phủ bổ sung.
- Bài học
- Radar hỗ trợ điều kiện thời
- tiết; LiDAR hỗ trợ hình học;
- camera cung cấp ngữ nghĩa.
- Phải kiểm tra theo ODD và
- điều kiện từng modality.
- Waymo 2026 công bố vận hành thế hệ 6, không đồng nghĩa mọi thành phố dùng cấu hình này.

### Slide 65

- Đọc thêm · Ứng dụng
- Track 4 · Day 7
- Tesla, Waymo và Mobileye chọn ba cách tiếp cận
- So sánh triết lý sản phẩm công khai; không xếp hạng an toàn hay suy diễn kiến trúc bí mật.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 65
- Nguồn: [S6] [S7] [S8] [S9] [S11] [S12]
- Hệ thống
- Cách tiếp cận đã công bố
- Bài học thiết kế
- Tesla FSD Supervised
- Camera-centric / video; city-streets v12 end-
- to-end
- Giảm phụ thuộc cảm biến đắt; cần dữ liệu
- và đánh giá tình huống khó. Giám sát
- người lái bắt buộc.
- Waymo Driver gen 6
- Camera, LiDAR, radar, audio; vùng phủ chồng
- lấn
- Đầu vào đa modality phục vụ vận hành tự
- hành trong ODD. Cần hiệu chuẩn, chi phí,
- bảo trì.
- Mobileye SuperVision
- 11 camera, 2 EyeQ5/6 High; REM map, RSS;
- radar tùy cấu hình
- Nhấn mạnh tối ưu SoC và các tầng kiểm
- soát. Hands-off, eyes-on.
- Mobileye Chauffeur /
- Drive
- Cấu hình camera, imaging radar, LiDAR;
- nhiều SoC hơn
- Mở rộng năng lực theo ODD và cấp sản
- phẩm; không phải mọi cấu hình đã triển
- khai giống nhau.

### Slide 66

- Đọc thêm · Ứng dụng
- Track 4 · Day 7
- John Deere: perception điều khiển vòi phun theo từng cây
- See & Spray sử dụng camera trên cần phun và Vision Processing Unit (VPU).
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 66
- Nguồn: [S20] [S21]
- Camera trên cần
- Quan sát ruộng
- VPU / ML
- Phân biệt cỏ / cây
- Vị trí mục tiêu
- Ghép vị trí với vòi
- Nozzle control
- Kích hoạt đúng vòi
- Field data
- Bản đồ, báo cáo
- Cách cũ
- Phun diện rộng không phân biệt
- từng cây; đơn giản nhưng tốn đầu
- vào.
- Cách mới
- Gen 2 dùng vision/ML để phun có
- mục tiêu; hỗ trợ điều chỉnh liều
- theo biến thiên sinh khối.
- Đánh giá thực tế
- Hit rate cỏ dại, tỷ lệ phun nhầm
- cây, latency từ camera đến vòi, hóa
- chất tiêu thụ.
- Sơ đồ diễn giải sản phẩm công khai; thuật toán nội bộ và timing chi tiết không được công bố.

### Slide 67

- Đọc thêm · Ứng dụng
- Track 4 · Day 7
- Amazon Vulcan: perception mở rộng đến xúc giác
- Amazon giới thiệu Vulcan năm 2025 để thao tác trong các ngăn chứa chật hẹp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 67
- Nguồn: [S19]
- Camera + cảm biến
- lực
- Hai nguồn quan sát
- Tín hiệu riêng
- Hình ảnh + tiếp xúc
- State estimate
- Vị trí + tương tác
- Điều khiển
- Điều chỉnh thao tác
- Outcome
- Pick / stow
- Thế hệ trước
- Sparrow, Cardinal, Robin dùng
- computer vision và giác hút để di
- chuyển hàng.
- Thế hệ mới
- Vulcan nhận biết khi chạm và lực
- tác động để điều chỉnh thao tác
- trong không gian chật.
- Bài học
- Perception không chỉ trả lời “nhìn
- thấy gì”; trạng thái tiếp xúc cũng là
- đầu vào quan trọng.
- Sơ đồ là diễn giải chức năng, không xác nhận mô hình fusion nội bộ của Amazon.

### Slide 68

- Đọc thêm · Ứng dụng
- Track 4 · Day 7
- Các ứng dụng khác nhau cần những tiêu chí khác nhau
- Đừng bê nguyên stack của xe tự hành sang một hệ thống kiểm định hoặc AR.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 68
- Nguồn: [S16] [S18] [S19] [S20]
- Ứng dụng
- Biểu diễn nên ưu tiên
- Metric gắn với sản phẩm
- ADAS / robotaxi
- BEV, box, occupancy, track
- Recall vật cản; error theo khoảng cách; tuổi dữ
- liệu; ODD.
- AR / đo phòng
- Depth metric, mesh, plane, object
- Sai số kích thước (cm), độ hoàn chỉnh, ổn định
- theo frame.
- Nông nghiệp
- Detection/segmentation + tọa độ vòi
- Hit rate; phun nhầm; sai lệch vị trí (cm); trễ.
- Drone
- Depth / occupancy cục bộ, ego-
- motion
- Recall vật mảnh, khoảng cách an toàn, latency.
- Kho hàng / kiểm định
- 3D pose, mask, lực hoặc rule hình học
- Pick success / escape rate / false reject; cycle
- time.

### Slide 69

- Đọc thêm · Nghiên cứu
- Track 4 · Day 7
- Depth foundation model: từ ảnh đơn đến nhiều góc nhìn
- Có thể dùng mô hình huấn luyện sẵn làm baseline hoặc tạo tín hiệu hỗ trợ, không mặc định thay được cảm biến
- đo.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 69
- Nguồn: [S28] [S29] [S30]
- Nghiên cứu
- Điểm mới
- Cần kiểm chứng
- Depth Anything V2 (2024)
- Mô hình relative depth và checkpoint metric
- riêng cho indoor/outdoor
- Chọn đúng checkpoint; đo
- AbsRel/RMSE trên dữ liệu mục tiêu.
- Prompt Depth Anything
- (CVPR 2025)
- RGB + depth thưa làm prompt cho depth
- dày
- Thử bỏ 50–90% điểm; đo trên điểm
- giữ lại độc lập.
- Depth Anything 3 (2025)
- Depth, pose, hình học nhiều góc nhìn; có
- biến thể metric
- Đúng công thức focal length của
- checkpoint; VRAM, consistency và
- license.

### Slide 70

- Đọc thêm · Nghiên cứu
- Track 4 · Day 7
- Occupancy 2026: hình học và dữ liệu giám sát
- Ba paper CVPR 2026; đây là hướng nghiên cứu, chưa xác nhận tích hợp thương mại.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 70
- Nguồn: [S33] [S34] [S35]
- Nghiên cứu
- Cách tiếp cận
- Khả năng ứng dụng / giới hạn
- Dr.Occ
- Dùng depth prior từ MoGe-2 để căn chỉnh
- feature 2D
- 3D
- →
- Giảm lỗi hình học; cần kiểm tra bias của
- depth model và chi phí.
- QueryOcc
- Truy vấn 4D độc lập; self-supervision từ
- pseudo point cloud hoặc LiDAR
- Giảm phụ thuộc nhãn 3D thủ công; chất
- lượng supervision ảnh hưởng kết quả.
- ShelfOcc
- Tạo nhãn voxel 3D nhất quán từ video, xử lý
- static/dynamic
- Hữu ích khi thiếu LiDAR; cần đánh giá
- riêng hình học động và scale.

### Slide 71

- Đọc thêm · Nghiên cứu
- Track 4 · Day 7
- End-to-end và mô hình đa phương thức đang thay đổi stack
- Chúng có thể học nhiều đầu ra đồng thời, nhưng không loại bỏ nhu cầu kiểm chứng hệ thống.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 71
- Nguồn: [S7] [S10] [S36]
- Modular stack
- Perception
- prediction
- →
- →
- planning
- control.
- →
- Dễ kiểm thử từng module và
- phân tích lỗi; tối ưu toàn
- chuỗi khó.
- End-to-end / multi-task
- Tesla v12 công bố chuyển
- city-streets stack sang mạng
- end-to-end.
- Waymo EMMA (2024) nghiên
- cứu từ ảnh đến trajectory,
- object và road graph.
- Hướng 2026
- DrivePI (CVPR 2026) nghiên
- cứu hợp nhất 4D occupancy,
- flow, planning với MLLM.
- Kiểm tra latency, lỗi hiếm,
- OOD và khả năng fallback.
- EMMA và DrivePI là nghiên cứu; không khẳng định Waymo Driver hiện hành chạy EMMA.

### Slide 72

- Đọc thêm · Thiết kế
- Track 4 · Day 7
- Tính ngân sách độ trễ trước khi chọn model
- Ví dụ minh họa: pipeline 20 Hz, một chu kỳ 50 ms. Không phải kết quả benchmark.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 72
- Nguồn: [S15] [S32]
- Ngân sách 50 ms
- Capture + decode: 7 ms
- Preprocess: 5 ms
- Depth/encoder: 20 ms
- Fusion + head: 10 ms
- Publish + queue: 8 ms
- Nếu p95 vượt 50 ms
- Hệ thống có thể xử lý dữ liệu
- quá cũ hoặc bỏ frame.
- Cần đo tuổi dữ liệu, không chỉ
- FPS.
- Phương án cải thiện
- Giảm resolution, dùng
- FP16/INT8 khi hỗ trợ, tối ưu
- copy, batching phù hợp hoặc
- thay biểu diễn.
- Đo lại metric chính xác.
- Tổng các mức ngân sách minh họa bằng 50 ms; khi pipeline song song, đo trực tiếp end-to-end.

### Slide 73

- Đọc thêm · Thiết kế
- Track 4 · Day 7
- Thực nghiệm tốt cần có baseline, đối chứng và failure case
- Ví dụ đề tài: RGB-only so với RGB + depth thưa cho vùng hành lang.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 73
- Nguồn: [S28] [S30] [S31]
- Thành phần
- Cách làm
- Bằng chứng
- Baseline
- Chạy model có sẵn, cố định input / split
- Lệnh chạy, checkpoint, seed, số mẫu.
- Ablation
- Chỉ thay một yếu tố (sensor / resolution /
- fusion)
- Bảng trước–sau, cùng điều kiện.
- Stress test
- Mô phỏng mất điểm, thiếu sáng, lệch thời
- gian
- Metric theo 2–3 mức lỗi; clean làm mốc.
- Đánh giá
- AbsRel / IoU / p95 phù hợp tác vụ
- Mask ground truth hợp lệ; số mẫu và
- phần cứng.
- Failure analysis
- Chọn ít nhất 2 mẫu thất bại có nguyên nhân
- Ảnh/overlay, giải thích, đề xuất cải thiện.

### Slide 74

- Đọc thêm · Thiết kế
- Track 4 · Day 7
- Năm câu hỏi cần trả lời trước khi chọn perception stack
- Tự kiểm tra bằng cách giải thích lại một case study mà bạn vừa học.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 74
- Nguồn: [S0]
- Dữ liệu và không gian
- Cảm biến đo gì và dễ sai ở
- đâu?
- Đầu ra cần depth, box, BEV
- hay occupancy?
- Kiến trúc và phần cứng
- Nên hợp nhất ở dữ liệu, đặc
- trưng hay đầu ra?
- Thiết bị đích có đủ latency,
- VRAM và điện năng không?
- Bằng chứng
- Metric nào phản ánh yêu cầu
- sản phẩm?
- Cần test tình huống nào để
- phát hiện failure trước khi
- triển khai?
- Day 8: tracking và data association sẽ dùng lại các trạng thái và độ tin cậy của Day 7.

### Slide 75

- Đọc thêm · VLA
- Track 4 · Day 7
- VLM, VLA và world model khác nhau ở đầu ra
- Cùng sử dụng dữ liệu đa phương thức nhưng mục tiêu học và giao diện khác nhau.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 75
- Nguồn: [S56] [S57] [S62]
- Hướng
- Đầu ra điển hình
- Điều cần lưu ý
- VLM
- Caption, đáp án, box hoặc điểm grounding
- nếu được huấn luyện
- Trả lời ngôn ngữ không bảo đảm khoảng
- cách metric đúng.
- VLA
- Action token, pose mục tiêu, waypoint hoặc
- action chunk
- Cần định nghĩa action space, normalization,
- frame và tần số.
- World model
- Trạng thái hoặc quan sát tương lai có điều
- kiện
- Dùng cho mô phỏng/planning; dự đoán
- video đẹp chưa đủ chính xác về vật lý.
- Các mô hình có thể kết hợp nhiều đầu ra; cần đọc model card thay vì chỉ dựa vào tên gọi.

### Slide 76

- Đọc thêm · VLA
- Track 4 · Day 7
- Wayve LINGO-2 và Waymo EMMA: hai hướng nghiên cứu
- Cả hai dùng ngôn ngữ trong bài toán lái xe, nhưng không phải cùng một thiết kế.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 76
- Nguồn: [S60] [S10] [S61]
- Wayve LINGO-2 (2024)
- Nghiên cứu kết hợp hành
- động lái xe với mô tả bằng
- ngôn ngữ trong thử nghiệm.
- Không suy ra mọi sản phẩm
- Wayve dùng LINGO-2.
- Waymo EMMA (2024)
- Mô hình dựa trên Gemini, xử
- lý ảnh camera và văn bản để
- tạo trajectory, 3D object và
- road graph.
- Giới hạn EMMA
- Waymo nêu chi phí inference,
- lịch sử video ngắn và chưa
- dùng LiDAR/radar. Đây là
- nghiên cứu, không phải xác
- nhận stack sản xuất.
- Cần tách kết quả benchmark nghiên cứu khỏi bằng chứng vận hành trong ODD thực tế.

### Slide 77

- Đọc thêm · VLA
- Track 4 · Day 7
- Super và Edge khác nhau vì yêu cầu triển khai khác nhau
- Thông số và mục đích sử dụng theo tài liệu NVIDIA công bố 2026.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 77
- Nguồn: [S56] [S57] [S58] [S59]
- Phiên bản
- Nhiệm vụ
- Cần đo trước triển khai
- 2 Super · 34B (04/08)
- Mô hình nền tảng, quỹ đạo, reasoning,
- grounding, auto-label.
- VRAM, thời gian sinh token, dữ liệu và
- điều kiện test.
- 2 Edge · 2B (10/11)
- Suy luận thích ứng và tạo quỹ đạo trên
- DRIVE AGX Thor.
- p95, tần suất reasoning, chất lượng
- quỹ đạo theo tình huống.
- 2 Edge for Robotics · 2B
- (03/12)
- Ảnh + lệnh điều hướng
- waypoint (x, y,
- →
- yaw).
- Camera, frame, động học và controller
- đúng embodiment.
- Kích thước tham số không thay cho benchmark; các phiên bản không nhất thiết có cùng tập tác vụ.

### Slide 78

- Đọc thêm · VLA
- Track 4 · Day 7
- Từ xe tự hành sang robot di động: phần nào dùng lại được?
- NVIDIA công bố biến thể điều hướng robot ngày 03/12/2026.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 78
- Nguồn: [S59] [S56]
- Ảnh + lệnh
- Đi đến cửa
- VLA
- Hiểu bố cục
- Waypoint
- x, y, yaw
- Controller
- Theo động học
- Quan sát lại
- Cập nhật đường đi
- Dùng lại
- Tri thức ngữ nghĩa, hiểu cảnh, cách
- học từ dữ liệu và cách dự đoán
- đường đi.
- Phải thích nghi
- Góc đặt camera, chuyển động
- robot, hệ tọa độ, giới hạn bước/độ
- quay và môi trường.
- Phải kiểm chứng
- Goal success, va chạm, clearance
- và độ trễ trong mô phỏng; không
- điều khiển thiết bị thật từ demo.
- Waypoint điều hướng không phải lệnh mô-men động cơ hoặc policy gắp đồ.

### Slide 79

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn chương trình và Tesla
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 79
- [S0]
- Chương trình Track 4 mới do giảng viên cung cấp
- [S1]
- Tesla: Autopilot phần cứng đời đầu
- [S2]
- Tesla 2018 Form 10-K
- [S3]
- Tesla 2019 Form 10-K
- [S4]
- Tesla AI Day 2021, Vision 48:44
- [S5]
- Tesla AI Day 2022, Occupancy 1:12:11
- [S6]
- Tesla FSD (Supervised): yêu cầu giám sát

### Slide 80

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn Tesla, Waymo và Mobileye
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 80
- [S7]
- Tesla release notes v12.5.5 (bản lưu 2024)
- [S8]
- Waymo: giới thiệu phần cứng thế hệ 6, 19/08/2024
- [S9]
- Waymo: bắt đầu vận hành tự hành thế hệ 6, 12/02/2026
- [S10]
- Waymo EMMA (nghiên cứu 2024)
- [S11]
- Mobileye: các thế hệ EyeQ
- [S12]
- Mobileye: SuperVision
- [S38]
- Tesla Autonomy Investor Day 2019 (bản chép lời)

### Slide 81

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn phần cứng và ứng dụng thực tế
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 81
- [S13]
- NVIDIA: Jetson Thor, 25/08/2025
- [S14]
- NVIDIA: Thor specs
- [S15]
- NVIDIA: VPI và tăng tốc perception, 25/11/2025
- [S16]
- DJI Air 3S: cảm biến và điều kiện đo
- [S17]
- DJI Air 3S: so sánh Air 3
- [S18]
- Apple RoomPlan (2022)
- [S19]
- Amazon Vulcan (2025; cập nhật 2026)

### Slide 82

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn ứng dụng, BEV và sensor fusion
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 82
- [S20]
- John Deere: See & Spray Gen 2
- [S21]
- John Deere: Vision Processing Unit
- [S22]
- Lift-Splat-Shoot, ECCV 2020
- [S23]
- BEVFormer, ECCV 2022
- [S24]
- DETR3D, CoRL 2021 / PMLR 2022
- [S25]
- BEVFusion (Liu et al., ICRA 2023)
- [S26]
- BEVFusion (Liang et al., NeurIPS 2022)

### Slide 83

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn occupancy, depth và benchmark
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 83
- [S27]
- SurroundOcc, ICCV 2023
- [S28]
- Depth Anything V2: metric depth
- [S29]
- Depth Anything 3 (2025)
- [S30]
- Prompt Depth Anything, CVPR 2025
- [S31]
- RoboBEV: benchmark độ bền, TPAMI 2025
- [S32]
- NVIDIA: CUDA BEVFusion / TensorRT
- [S37]
- NVIDIA research: BEVFusion, kết quả benchmark

### Slide 84

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn nghiên cứu CVPR 2026
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 84
- [S33]
- Dr.Occ, CVPR 2026
- [S34]
- QueryOcc, CVPR 2026
- [S35]
- ShelfOcc, CVPR 2026
- [S36]
- DrivePI, CVPR 2026
- [S39]
- NVIDIA: so sánh thông số các dòng Jetson

### Slide 85

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn stereo và hình học 3D
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 85
- [S40]
- OpenCV: camera calibration và 3D reconstruction
- [S41]
- OpenCV: StereoSGBM
- [S42]
- RAFT-Stereo, 3DV 2021
- [S43]
- FoundationStereo, CVPR 2025
- [S53]
- ROS REP 103: đơn vị và quy ước hệ tọa độ

### Slide 86

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn xử lý point cloud và mô hình 3D
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 86
- [S44]
- Open3D: point cloud và phân đoạn mặt phẳng
- [S45]
- Open3D: lọc điểm ngoại lai
- [S46]
- Open3D: ICP registration
- [S47]
- PointNet, CVPR 2017
- [S48]
- VoxelNet, CVPR 2018
- [S49]
- PointPillars, CVPR 2019
- [S50]
- CenterPoint, CVPR 2021

### Slide 87

- Tài liệu tham khảo
- Track 4 · Day 7
- Benchmark và công cụ triển khai 3D
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 87
- [S51]
- KITTI 3D object detection benchmark
- [S52]
- nuScenes: 3D object detection metrics
- [S54]
- OpenPCDet: baseline và checkpoint 3D detection
- [S55]
- MMDetection3D: tài liệu và model zoo

### Slide 88

- Tài liệu tham khảo
- Track 4 · Day 7
- Nguồn VLM/VLA và reasoning-based autonomy
- Nguồn công khai; nhấp vào tên tài liệu để mở đường dẫn. Nguồn công khai và chương trình mới do giảng viên
- cung cấp.
- VinUni AI20K · Computer Vision and Robotics
- Day 7
- 88
- [S56]
- NVIDIA Alpamayo Open Platform và Stack (truy cập 06/12/2026)
- [S57]
- Alpamayo 2 Super: VLA 34B và nhiều tác vụ (04/08/2026)
- [S58]
- Alpamayo 2 Edge: adaptive reasoning trên DRIVE AGX Thor (10/11/2026)
- [S59]
- Alpamayo 2 Edge for Robotics (03/12/2026)
- [S60]
- Wayve LINGO-2 (2024): lái xe và ngôn ngữ
- [S61]
- Waymo EMMA: kết quả và giới hạn (30/10/2024)
- [S62]
- Google DeepMind: Gemini Robotics ER 2

---

# PHẦN II — TRANSCRIPT VIDEO ĐẦY ĐỦ


## 1. 1. Mười một phẩy ba mét, hay tám mét?
**File:** 03_1. Mười một phẩy ba mét, hay tám mét?.mp4 | **Duration:** PT4M20S

Thứ Ba, mười sáu giờ bốn mươi, nắng gắt, vỉa hè trước thư viện. Robot giao hàng chạy một phẩy năm mét mỗi giây.

Nó đoán khoảng cách tới người đi bộ bằng một quy tắc cũ: coi mọi người đều cao một phẩy bảy mét, đo chiều cao cái box trong ảnh, rồi suy ra. Anh Tùng, bên đội vận hành, gửi log hai sự cố trong tuần.

Sự cố thứ nhất: một bé cao một phẩy hai mét. Trong ảnh bé cao một trăm hai mươi pixel. Robot tin bé cách mười một phẩy ba mét, mà thật ra chỉ tám mét. Nó giảm tốc chậm hơn cần, suýt chạm bé, người điều khiển phải can thiệp.

Sự cố thứ hai ở tủ khoá. Cánh tay gắp ước độ sâu của gói hàng từ ảnh của một camera, nên lệch một chút.

Kết quả: gắp hụt, gói rơi xuống đất.

Hai chuyện khác nhau mà cùng một gốc: robot đang đoán khoảng cách, chứ chưa hề đo. Thứ Sáu họp nhóm. Em đưa chị phương án nhận thức 3D, gồm bốn yêu cầu. Một, người đi bộ cách bao nhiêu mét, và nguồn nào đáng tin ở khoảng nào.

Hai, hình dạng ra sao: hộp 3D, tức 3D bounding box, dùng detector nào, đo đúng sai bằng gì. Ba, ghép với ảnh thế nào và kiểm hiệu chuẩn ra sao. Bốn, đêm tối thì tin ai. Phải có số, đừng chỉ nói "dùng LiDAR cho chắc".

Chị tính ngồi giảng cho em hai buổi chiều. Chị ơi, cho em tự học trước được không ạ? Em đọc deck, tự tra cứu, hỏi Claude, hỏi GPT, để thứ Sáu em còn có cái mà bảo vệ. Được.

Nhưng nhớ: AI trôi chảy chưa chắc đúng. Tự tay tính lại những chỗ quan trọng. Dạ, em nhận ạ. Tối thứ Ba, Minh mở deck.

Deck nhắc lại buổi sáu: mỗi cảm biến có một hệ toạ độ riêng, hệ camera, hệ LiDAR và hệ thân robot. Ma trận nội tham số K đưa một điểm ba chiều vào pixel. Ma trận T chuyển điểm từ hệ này sang hệ khác.

Nhưng còn thiếu một thứ: pixel chỉ cho hướng nhìn, không cho khoảng cách. Điểm có thể nằm ở bất kỳ chỗ nào trên tia.

Hôm nay đi ngược lại: từ pixel và từ tia laser, về không gian ba chiều tính bằng mét. Deck đặt bài toán bằng số. Robot chạy tối đa hai mét mỗi giây, giảm tốc một phẩy năm mét mỗi giây bình phương, thì quãng phanh, tính từ lúc bắt đầu giảm tốc và chưa tính độ trễ, khoảng một phẩy ba mét. Xe năm mươi ki-lô-mét một giờ, giảm tốc sáu mét mỗi giây bình phương, thì quãng phanh, cũng tính từ lúc bắt đầu giảm tốc, là mười sáu mét.

Còn đây là con số đáng sợ: ở khoảng mười hai mét, đo lệch chỉ một pixel đã sai khoảng một phẩy năm mét, lớn hơn cả quãng phanh của robot. Lát nữa ta sẽ tự tính ra nó. Đoán gần quá thì dừng vô cớ. Đoán xa quá thì va chạm, hoặc gắp hụt.

Không có ai ngồi giảng, Minh mở màn hình tra cứu với ba tab: tìm kiếm trên mạng, hỏi Claude, và hỏi GPT. Hỏi gì, câu trả lời cũng hiện ra rất nhanh, rất trôi chảy, giọng rất chắc.

Chị Lan đã dặn: trôi chảy chưa chắc đúng. Vậy phải có luật.

Luật của mình: câu trả lời nào có số thì tự tính lại bằng chính công thức của chặng. Chỗ nào quan trọng thì hỏi hai nơi, rồi tra tới nguồn. Câu trả lời nào chưa kiểm thì mang nhãn chưa kiểm. Chỉ khi Minh tự tính và khớp, nhãn mới đổi thành đã kiểm.

Từ đây, Minh tự học với deck và màn hình tra cứu. Máy trả lời nhanh, nhưng người kiểm lại là Minh. Mục tiêu hôm nay hiện trên bảng. Minh gói lại thành sáu chặng.

Một, lấy độ sâu từ ảnh. Hai, xử lý point cloud của LiDAR. Ba, chiếu LiDAR sang ảnh. Bốn, box 3D và đo bằng IoU 3D.

Năm, BEV và fusion. Sáu, CenterPoint và BEVFusion. Mỗi chặng xong, Minh điền một dòng vào Phiếu cự ly.

Ca thử vẫn là bé một phẩy hai mét: ở bao xa?

Một lời trung thực: thứ Sáu Minh sẽ có một phương án có số, chưa phải kết quả đo. Theo dõi người qua nhiều khung hình, để buổi tám. Bắt đầu chặng một.

Câu hỏi đầu tiên: vì sao một ảnh không đủ để biết khoảng cách?

---

## 2. 2. Độ sâu từ ảnh
**File:** 04_2. Độ sâu từ ảnh.mp4 | **Duration:** PT10M24S

Chặng một, thứ Tư. Minh bắt đầu từ chính ca thử của mình. Bạn thử trước nhé. Trong ảnh, người lớn cao một phẩy bảy mét và trẻ em cao một phẩy hai mét đều cao một trăm hai mươi pixel.

Tiêu cự tám trăm pixel. Ai gần hơn? Đáp án B, trẻ em gần hơn. Lấy tiêu cự nhân chiều cao thật, chia chiều cao trong ảnh.

Người lớn: tám trăm nhân một phẩy bảy, chia một trăm hai mươi, khoảng mười một phẩy ba mét.

Trẻ em: tám trăm nhân một phẩy hai, chia một trăm hai mươi, đúng tám mét. Nhưng phải biết chiều cao thật mới tính được. Chỉ từ ảnh mà không biết đó là ai, thì không đủ dữ kiện. Mười một phẩy ba và tám mét.

Đúng hai con số trong log của anh Tùng. Lý do nằm ở hình học. Mỗi pixel trong ảnh xác định một tia đi ra từ tâm camera, và mọi điểm nằm trên tia ấy đều rơi vào cùng pixel đó. Bé một phẩy hai mét đứng ở tám mét,

người lớn một phẩy bảy mét đứng ở mười một phẩy ba mét: tỉ lệ cao trên xa đều là không phẩy mười lăm, nên chiếm đúng một trăm hai mươi pixel. Công thức cũ của robot chỉ đúng khi biết chiều cao thật. Robot đã giả định mọi người cao một phẩy bảy mét, nên mới sai với bé. Vậy độ sâu Z là ẩn số thứ ba, ảnh một mình không cho.

Mình cần thêm một nguồn.

Có ba hướng: một camera thứ hai, một kích thước đã biết, hoặc đo trực tiếp. Ta đi từ camera thứ hai trước. Nghĩ như đôi mắt người. Hai camera đặt cách nhau một đoạn gọi là baseline, ký hiệu là b.

Cùng một điểm P sẽ rơi vào hai vị trí pixel khác nhau trên ảnh trái và ảnh phải. Độ lệch ngang giữa hai vị trí ấy gọi là disparity,

ký hiệu d: vị trí trong ảnh trái trừ vị trí trong ảnh phải, đo bằng pixel.

Giống giơ ngón tay trước mũi rồi nhắm mắt trái, mắt phải: ngón tay nhảy sang bên. Đúng thế. Việc còn lại là ghép cặp, tìm cùng một điểm trên hai ảnh, rồi đo độ lệch. Từ độ lệch ra khoảng cách bằng công thức gì?

Deck dựng công thức từ hai tam giác đồng dạng. Điểm P lệch trục camera trái một đoạn X, nên vị trí ngang trong ảnh trái là tiêu cự nhân X chia độ sâu. Sang camera phải, điểm ấy lệch bớt baseline b, nên vị trí là tiêu cự nhân X trừ b, chia độ sâu. Hai vị trí trừ nhau thì X biến mất, còn d bằng f nhân b chia Z.

Đảo lại: Z bằng f nhân b, chia d. Giả định hai ảnh đã được chỉnh hàng, rectify. Minh hỏi GPT một mẹo để nhớ nhanh.

GPT trả lời chắc nịch: disparity càng lớn thì vật càng xa. Bằng chứng đâu?

Thử số: tiêu cự tám trăm, baseline không phẩy mười hai mét, f nhân b là chín mươi sáu. Disparity mười sáu pixel thì chín mươi sáu chia mười sáu là sáu mét. Tám pixel thì mười hai mét. Disparity nhỏ hơn mà vật lại xa hơn.

GPT nói ngược.

Điều đúng là: disparity lớn thì vật gần, disparity nhỏ thì vật xa, và vật rất xa thì disparity gần bằng không. Giống ngón tay sát mũi, nhắm mắt trái rồi mắt phải thì nhảy nhiều nhất. Bài tập cho ca thử. Cặp stereo ở đầu robot đo bé cho disparity mười hai pixel.

Độ sâu bằng chín mươi sáu chia mười hai. Bấm dừng video, tính xong thì bấm tiếp nhé. Chín mươi sáu chia mười hai là tám mét, đúng khoảng cách thật của bé. Một ảnh đoán mười một phẩy ba, stereo đo ra tám.

Còn một chuyện: làm sao tìm cùng một điểm trên hai ảnh? Hỏi Claude xem.

Claude giải thích: lấy một khối bảy nhân bảy pixel quanh điểm ở ảnh trái. Rồi trượt khối ấy dọc theo cùng hàng ở ảnh phải, vì ảnh đã chỉnh hàng, và so độ giống ở mỗi vị trí. Chỗ khác biệt nhỏ nhất cho ta disparity. Nhưng nếu gặp bức tường trơn thì mọi khối trông giống nhau hết.

Đúng chỗ khó, và deck cũng ghi như vậy: tường trơn hay trời tối thì nhiều vị trí giống hệt nhau, và disparity không xác định. Độ sâu tốt ở vùng có vân; vùng trơn cần mạng học, hoặc LiDAR. Đo lệch một pixel thì sai bao nhiêu mét? Lấy đạo hàm của độ sâu theo disparity, giá trị tuyệt đối là f nhân b chia d bình phương.

Thay d bằng f nhân b chia Z, ta được: sai số độ sâu xấp xỉ Z bình phương chia f nhân b, nhân với sai số ghép cặp Δd. Sai số tăng theo bình phương khoảng cách. Với lệch một pixel, ở ba mét là chín chia chín mươi sáu, khoảng không phẩy không chín mét. Ở sáu mét là không phẩy ba tám.

Bài tập: ở mười hai mét, đo lệch một pixel, sai bao nhiêu mét? Bấm dừng video, tính xong thì bấm tiếp nhé. Mười hai bình phương là một trăm bốn mươi bốn, chia chín mươi sáu, được một phẩy năm mét. Đúng con số lúc đầu, còn lớn hơn cả quãng phanh một phẩy ba mét của robot.

Minh hỏi tiếp GPT: ở tầm xa của xe, stereo còn dùng được không?

GPT trả lời trên màn hình, rất tự tin: ở ba mươi mét vẫn chỉ sai vài xăng-ti-mét. Bằng chứng đâu? Ba mươi bình phương là chín trăm, chia chín mươi sáu, xấp xỉ chín phẩy bốn. Chín phẩy bốn mét, không phải vài xăng-ti-mét.

Sai số tăng theo bình phương khoảng cách.

Đúng: tính xấp xỉ ra hơn chín mét. Tính trực tiếp, lệch một pixel về hai phía thì sai khoảng bảy phẩy một hoặc mười ba phẩy sáu mét. Stereo của robot đáng tin ở vài mét, đủ để gắp hàng, và kém ở ba mươi mét, tầm của xe lái. Muốn bớt sai số thì tăng tích f nhân b, nhưng ở tầm xa ta cần nguồn khác.

Một bài tập quyết định: stereo tin được tới đâu? Lệch một pixel sai Z bình phương chia chín mươi sáu mét. Nếu chỉ cho phép sai không quá nửa mét thì Z tối đa là bao nhiêu? Còn nếu cho phép bằng quãng phanh, một phẩy ba mét?

Bấm dừng video nhé. Z bình phương không quá nửa nhân chín mươi sáu, tức bốn mươi tám, nên Z cỡ sáu phẩy chín mét. Với một phẩy ba mét thì Z bình phương tới một trăm hai mươi bốn phẩy tám, Z khoảng mười một phẩy hai mét. Vậy với cặp camera này, giả định lệch một pixel, stereo tin được tới khoảng bảy mét.

Xa hơn mười một mét thì sai còn lớn hơn cả quãng phanh, phải nhờ LiDAR.

Hướng thứ hai: chỉ một ảnh, nhưng để mạng học, gọi là monocular depth. Mạng nhìn kích thước, phối cảnh và chỗ chân vật chạm đất, rồi đoán độ sâu cho từng pixel. Có hai loại.

Tương đối: đúng thứ tự gần xa, chưa có mét.

Tuyệt đối, hay metric: có mét, nhưng phải có cách neo thang mét, chẳng hạn học từ dữ liệu có độ sâu theo mét.

Đo bằng sai số tương đối trung bình, AbsRel: lấy độ lớn sai lệch giữa dự đoán và giá trị thật, chia giá trị thật, rồi lấy trung bình. Ba điểm sâu năm, mười, hai mươi mét, mạng đoán năm rưỡi, chín, hai mươi tư thì sai lệch tương đối là mười phần trăm, mười phần trăm, hai mươi phần trăm; trung bình khoảng mười ba phẩy ba phần trăm. Độ sâu dày đặc, pixel nào cũng có, nhưng thang mét dễ sai ở cảnh lạ. Gom lại trên một thước khoảng cách.

RGB-D dùng hồng ngoại: từ không phẩy ba đến năm mét, sai cỡ xăng-ti-mét, nhưng hỏng ngoài nắng, ở kính và vật đen. stereo tin tới vài mét; monocular depth phủ mọi tầm nhưng sai thang; LiDAR tới một trăm mét, sai cỡ xăng-ti-mét, nhưng thưa ở xa và khó với kính. Vậy cánh tay gắp hàng dùng RGB-D ở nửa mét, còn robot ngoài đường dùng LiDAR cộng stereo. Chọn theo nhiệm vụ, không phải theo cảm biến nào nghe xịn nhất.

Thế thì sự cố gắp hụt hôm trước hiểu rồi: cánh tay đang đoán bằng ảnh một camera, trong khi nửa mét là đất của RGB-D. Có depth map, ta biến mỗi pixel thành một điểm ba chiều bằng cách lấy ngược phép chiếu của buổi sáu. Toạ độ ngang bằng u trừ c x, nhân độ sâu, chia f x. Toạ độ dọc bằng v trừ c y, nhân độ sâu, chia f y.

Hệ camera: x sang phải, y xuống dưới, z ra phía trước.

Mình lấy điểm của buổi sáu: tiêu cự tám trăm, tâm ảnh sáu trăm bốn mươi và ba trăm sáu mươi, pixel bảy trăm tám mươi và bốn trăm linh hai, độ sâu năm phẩy bảy mét.

Ngang: một trăm bốn mươi nhân năm phẩy bảy chia tám trăm, gần đúng một mét.

Dọc: bốn mươi hai nhân năm phẩy bảy chia tám trăm, được không phẩy ba mét.

Đúng điểm của buổi sáu: một, không phẩy ba, năm phẩy bảy mét. Cả depth map biến thành một point cloud. Câu hỏi. Pixel bảy trăm tám mươi, bốn trăm linh hai có độ sâu năm phẩy bảy mét, cho toạ độ ngang một mét.

Nếu độ sâu gấp đôi, lên mười một phẩy bốn mét,

thì toạ độ ngang bằng bao nhiêu: không phẩy năm, một, hai, hay bốn mét?

Đáp án C, hai mét: một trăm bốn mươi nhân mười một phẩy bốn, chia tám trăm, bằng hai. Toạ độ ngang tỉ lệ thuận với độ sâu, và toạ độ dọc cũng gấp đôi, thành không phẩy sáu mét. Cùng một pixel nhưng điểm xa hơn nằm lệch ngang nhiều hơn. Pixel chỉ cho hướng, độ sâu mới cho vị trí.

Dòng một: bé là tám mét chứ không phải mười một phẩy ba, nên đổi sang stereo. Với cặp camera này và giả định lệch một pixel, stereo tin tới khoảng bảy mét, xa hơn thì LiDAR. Cánh tay gắp gói thì dùng RGB-D ở khoảng nửa mét, vậy là đóng sự cố hai. Hai lần GPT trả lời trôi chảy mà sai.

Cả hai lần bắt được nhờ tự tính lại bằng công thức.

Còn ngoài đường, xa hơn bảy mét thì ta hỏi LiDAR: đo thẳng bằng tia laser thì sao?

---

## 3. 3. Đo bằng laser, xử lý hàng chục nghìn điểm
**File:** 05_3. Đo bằng laser, xử lý hàng chục nghìn điểm.mp4 | **Duration:** PT7M35S

Chặng hai, sáng thứ Tư.

Phiếu cự ly của Minh đã có dòng một: stereo đáng tin trong vài mét. Stereo sai xấp xỉ chín phẩy bốn mét ở ba mươi mét, mà robot chạy ngoài đường. Mình cần một cách đo xa hơn.

Kết quả tìm kiếm dẫn tới LiDAR: cảm biến bắn laser ra và đo luôn khoảng cách, không cần ghép hai ảnh, tầm tới khoảng một trăm mét. Nghe hay.

Nhưng chị Lan dặn rồi: chỗ nào quan trọng thì tự tính lại. Bắt đầu từ chuyện nó đo thế nào đã. LiDAR phát một xung laser, rồi bấm giờ xem bao lâu thì xung bật về. Cách đo này gọi là time-of-flight, thời gian bay.

Ánh sáng đi với tốc độ ba nhân mười mũ tám mét mỗi giây. Chữ c này khác chữ c_x trong ma trận K. Xung đi rồi về, nên khoảng cách r bằng c nhân đen-ta tê, chia hai. Ví dụ, sáu mươi sáu phẩy bảy nano-giây cho đúng mười mét.

Đo trực tiếp, không ghép ảnh, nên sai số cỡ xăng-ti-mét và ít đổi theo khoảng cách. Bạn thử nhé. Một xung bật về sau một trăm nano-giây, số này là minh hoạ. Vật cách bao nhiêu mét?

Bấm dừng video, tính xong thì bấm tiếp. Đừng quên một chi tiết nhỏ mà hay bị bỏ sót. Ba nhân mười mũ tám nhân một trăm nano-giây là ba mươi mét. Đó là quãng xung đi và về, nên chia hai, ra mười lăm mét.

Vậy thời gian càng dài thì vật càng xa. Mười mét chỉ cần chưa tới bảy chục nano-giây.

Một xung có ba thứ: khoảng cách r, góc quét θ quanh trục đứng, và góc nâng φ so với mặt ngang. Hai góc này đổi r thành x, y, z bằng ba công thức.

Lưu ý: θ ở đây là góc quét, không phải góc yaw ψ của buổi trước.

Thử số: r bằng mười mét, θ ba mươi độ, φ trừ hai độ. Ra x bằng tám phẩy sáu lăm, y bằng năm, z âm không phẩy ba lăm. Cảm biến có ba mươi hai tia, mỗi vòng một nghìn tám trăm góc, ra chừng năm mươi tám nghìn điểm. Tập điểm đó gọi là point cloud.

Mỗi điểm một hàng: x, y, z và cường độ phản xạ. Một vòng mất một trăm mili-giây. Đây là point cloud thật của một ngã tư, từ cảm biến Ouster. Mỗi chấm là một xung laser phản xạ về.

Mặt đường hiện thành những vòng cung, toà nhà và xe nổi lên thành cụm điểm.

Và sau mỗi chiếc xe là một khoảng trống: laser không xuyên qua được. Ra là nó thấy hình học thật, nhưng chỉ ở mặt hướng về cảm biến. Trong ví dụ minh hoạ này, cùng một người đi bộ, ở mười mét có một trăm bốn mươi điểm LiDAR rơi lên người. Lùi ra hai mươi mét, chỉ còn ba mươi lăm điểm.

Các tia cách nhau ba mươi lăm xăng-ti-mét theo chiều dọc và bảy xăng-ti-mét theo chiều ngang. Điểm thưa đi rất nhanh khi người càng xa. Vật nhỏ và ở xa chỉ còn vài điểm, nên detector phải chịu được dữ liệu thưa. Đến lượt bạn.

Người đi bộ nhận ba mươi lăm điểm ở hai mươi mét. Ở bốn mươi mét, số điểm gần nhất là bao nhiêu? Minh dán câu này vào tab GPT.

Câu trả lời hiện ngay, rất chắc: chọn A, mười bảy điểm, vì số điểm giảm tuyến tính theo khoảng cách. Bằng chứng đâu? Từ mười lên hai mươi mét, khoảng cách gấp đôi mà một trăm bốn mươi xuống ba mươi lăm, tức chia bốn chứ không chia hai. Chia hai mới ra mười bảy.

Trong mô hình này, tia thưa gấp đôi theo mỗi chiều nên ta chia bốn. Vậy GPT sai. Đáp án là B, chín điểm. Số điểm tỉ lệ nghịch với bình phương khoảng cách, không giảm tuyến tính.

Gấp đôi khoảng cách thì tia thưa gấp đôi theo chiều ngang và gấp đôi theo

chiều dọc: ít đi bốn lần, ba mươi lăm chia bốn xấp xỉ chín. Một vòng quét có chừng năm mươi tám nghìn điểm, gần thì dày, xa thì thưa. Ta chia không gian thành ô voxel lập phương cạnh s, giữ một điểm đại diện mỗi ô.

Bước này gọi là voxelization: ít điểm hơn, mật độ đều hơn, để các bước sau kịp chu kỳ một trăm mili-giây. Chỉ số ô bằng toạ độ chia s, làm tròn xuống. Ví dụ x bằng không phẩy mười hai, chia không phẩy một, ra một phẩy hai, làm tròn xuống là một.

Bài tập: s bằng không phẩy một mét. Năm điểm có cùng y và z, chỉ khác x, lần lượt không phẩy không ba, không tám, mười hai, mười lăm, và ba mươi mốt. Chúng rơi vào bao nhiêu voxel, và trọng tâm mỗi voxel ở đâu? Bấm dừng video để tính.

Hai điểm đầu cùng ô không; hai điểm kế cùng ô một, vì không phẩy mười lăm chia không phẩy một là một phẩy năm. Điểm cuối ở ô ba. Vậy là ba voxel.

Trọng tâm là trung bình các điểm trong ô: không phẩy không năm lăm, không phẩy một ba lăm, và không phẩy ba mươi mốt mét. Phần lớn điểm trong một vòng quét là mặt đường,

nên bỏ chúng trước: bước bỏ mặt đất, gọi là ground removal. Cách làm là đo khoảng cách từ mỗi điểm tới mặt phẳng nền. Công thức là tích vô hướng n với p, cộng h không, chia độ dài n; kết quả có dấu, dương nghĩa là cao hơn nền. Cảm biến cách đất h không bằng không phẩy tám mét.

Đất phẳng ngang thì pháp tuyến n bằng không, không, một, hướng lên trong hệ LiDAR. Khi đó dist chỉ còn là z cộng không phẩy tám.

Vậy z bằng âm không phẩy ba cao hơn nền năm mươi xăng-ti-mét: giữ. Còn âm không phẩy bảy tám chỉ cao hơn nền hai xăng-ti-mét,

dưới ngưỡng không phẩy mười lăm: bỏ. Đúng vậy, điểm nằm dưới nền thì dist âm nên cũng không được giữ. Nhưng nền dốc thì mặt phẳng cố định sẽ sai, lúc đó dùng RANSAC. Bốc ba điểm ngẫu nhiên dựng mặt phẳng, đếm điểm nằm sát nó, lặp lại và giữ mặt phẳng có nhiều điểm sát nhất.

Hai hàm này làm đúng hai việc vừa rồi. Hàm đầu chia toạ độ cho s, làm tròn xuống, rồi gom điểm cùng ô và lấy trung bình. Hàm sau tính khoảng cách có dấu tới nền và giữ điểm cao hơn nền không phẩy mười lăm mét. Mình đã tự tính ra ba voxel rồi, code chỉ để kiểm lại.

Chạy thử đúng năm điểm ở trên: cũng ra ba voxel, trọng tâm như bảng. Sau ground removal, các điểm còn lại cần nhóm theo vật.

Clustering Euclid, giống DBSCAN: từ một điểm, lan sang mọi điểm cách dưới ê-xi-lon bằng không phẩy năm mét. Lấy giá trị nhỏ nhất và lớn nhất theo x, y, z của mỗi cụm, ta có một hộp thô bao quanh cụm. Ví dụ cụm có tâm chín phẩy tám, hai phẩy không năm, không phẩy không năm, cỡ không phẩy bốn nhân không phẩy năm nhân một phẩy bảy mét. Nhưng ê-xi-lon cố định thì sao?

Ở bốn mươi mét, hai tia dọc đã cách nhau không phẩy bảy mét, lớn hơn ê-xi-lon.

Đúng vậy: một người bị tách thành nhiều cụm. Khoảng cách tia tăng theo tầm, nên từ khoảng hai mươi chín mét ngưỡng này đã không còn hợp. Xa hơn cần ngưỡng đổi theo khoảng cách, hoặc detector học được.

Dòng hai của Phiếu: LiDAR cho mét, thưa theo bình phương khoảng cách, rồi voxel, ground removal và clustering. Giờ mình có các cụm điểm có mét. Làm sao biết cụm nào ứng với box nào trên ảnh? Phải đặt điểm lên ảnh.

---

## 4. 4. Đặt điểm LiDAR lên ảnh camera
**File:** 06_4. Đặt điểm LiDAR lên ảnh camera.mp4 | **Duration:** PT4M11S

Chặng ba, sáng thứ Năm. Ảnh cho Minh biết đó là người, point cloud cho biết cách bao mét, nhưng hai thứ nằm ở hai hệ toạ độ khác nhau. Minh hỏi Claude.

Claude gợi ý: chiếu các điểm LiDAR lên ảnh, điểm nào rơi vào box thì box mượn khoảng cách của điểm đó. Minh hỏi GPT thứ tự chiếu.

GPT trả lời gọn: nhân K trước cho ra pixel, rồi đổi hệ bằng T. Bằng chứng đâu?

Đưa điểm sáu, âm một, âm không phẩy sáu thẳng vào K: ra u khoảng âm bảy nghìn, v khoảng một nghìn bảy. Ảnh chỉ rộng một nghìn hai trăm tám mươi pixel. Điểm bay ra ngoài khung, vì K coi z là hướng nhìn, mà z của LiDAR là chiều cao. GPT đảo thứ tự.

K, tức intrinsics, chỉ hiểu hệ camera. Đúng là T trước, K sau. T, tức extrinsics, đưa điểm sang hệ camera. Rồi chia cho Z, nhân K, ra pixel.

Đảo thứ tự thì K nhận một điểm sai hệ và cho ra pixel vô nghĩa.

Lấy lại điểm của buổi sáu: sáu, âm một, âm không phẩy sáu mét trong hệ LiDAR.

Bước một, từ LiDAR sang thân: cộng độ dịch không phẩy chín theo z, ra sáu, âm một, không phẩy ba. Bước hai, từ thân sang camera. Trừ vị trí camera, rồi đổi trục như buổi sáu. Hướng trước thành Z, sang trái thành âm X, lên trên thành âm Y.

Kết quả: X bằng một, Y bằng không phẩy ba, Z bằng năm phẩy bảy mét. Trong thực tế đó là một phép nhân ma trận bốn nhân bốn. Bạn tự chiếu nhé. Điểm trong hệ camera là một, không phẩy ba, năm phẩy bảy mét.

Tiêu cự tám trăm pixel, tâm ảnh sáu trăm bốn mươi, ba trăm sáu mươi. Chia cho Z, nhân tiêu cự, cộng tâm ảnh. Bấm dừng video để tính ra u và v. Một chia năm phẩy bảy nhân tám trăm là một trăm bốn mươi,

cộng sáu trăm bốn mươi: u xấp xỉ bảy trăm tám mươi. Không phẩy ba chia năm phẩy bảy nhân tám trăm là bốn mươi hai,

cộng ba trăm sáu mươi: v xấp xỉ bốn trăm linh hai. Điểm nằm thấp hơn tâm ảnh và khớp với điểm ở phần depth map. Đây là cả phép chiếu trong tám dòng. Dòng đầu nhân T với điểm thêm số một,

lấy ba số đầu: X, Y, Z trong hệ camera. Dòng sau chia X, Y cho Z rồi nhân K.

Chạy thử: ra bảy trăm tám mươi, bốn trăm linh hai, đúng số mình vừa tự tính. Thứ tự trong code là T trước, K sau; sau này ai đảo, mình biết ngay chỗ nào sai. Giờ ghép được rồi. Các cụm điểm của chặng hai, sau khi chiếu lên ảnh, cho biết cụm nào nằm trong box nào.

Nhưng box chữ nhật luôn lẫn nền phía sau, như bức tường, và đôi khi nền nhiều hơn người.

Ví dụ minh hoạ: ba điểm trên người có Z là bảy phẩy chín, tám, tám phẩy một; bốn điểm tường từ mười ba phẩy chín đến mười bốn phẩy một. Trung vị cả box là mười ba phẩy chín, sai hẳn.

Vì vậy lấy cụm gần nhất rơi vào box, rồi lấy trung vị Z của nó: tám mét. Z ở đây là depth, độ sâu theo hướng nhìn của camera.

Đây rồi: bé cách tám mét, đúng con số thật, không phải mười một phẩy ba như quy tắc cũ. Một cảnh báo từ buổi sáu. Chỉ cần calibration sai góc một độ, điểm rơi lệch mười bốn pixel trên ảnh. Ở hai mươi mét, đó là lệch ngang ba mươi lăm xăng-ti-mét.

Lệch mốc thời gian cũng thế: xe chạy mười lăm mét mỗi giây, lệch một trăm mili-giây là lệch một mét rưỡi. Cách kiểm đơn giản là vẽ điểm lên ảnh, xem chúng có bám đúng vật không.

Dòng ba của Phiếu: T trước K sau, gán khoảng cách bằng trung vị của cụm gần nhất, và luôn vẽ điểm lên ảnh để kiểm. Có khoảng cách rồi. Nhưng để phanh và gắp đúng, mình cần cả hình dạng và hướng của vật. Cái gì cho mình một hộp ba chiều, và đo hộp đó đúng hay sai bằng gì?

---

## 5. 5. Từ point cloud đến box 3D
**File:** 07_5. Từ point cloud đến box 3D.mp4 | **Duration:** PT6M27S

Thứ Năm.

Phiếu cự ly của Minh đã có ba dòng: độ sâu, point cloud, và cách chiếu điểm LiDAR lên ảnh. Cụm điểm của bé nhỏ đã có, khoảng cách tám mét cũng đã gán cho box trong ảnh. Có cụm rồi, nhưng nó vẫn chỉ là đám điểm. Robot cần biết vật to cỡ nào, quay về đâu.

Hộp min–max chỉ là khung thẳng hàng, chưa có hướng. Minh cần một hộp 3D có hình dạng. Minh tìm trên mạng.

Kết quả dẫn tới ba thứ: 3D bounding box, IoU 3D để đo hộp đúng chưa, và một detector tên PointPillars để mạng tự học ra hộp. Ba thứ cần học. Chỗ nào có số, mình tự tính lại.

Một hộp 3D, tức 3D bounding box, gồm bảy số: ba số tâm x, y, z, rồi ba số kích thước dài, rộng, cao.

Số cuối là góc hướng ψ, hay yaw: góc xoay quanh trục z như Buổi 06, cho biết hộp quay mặt về đâu. Hỏi Claude một ví dụ số xem.

Claude đưa ví dụ: tâm ở mười mét phía trước, lệch trái hai mét, z âm không phẩy không năm. Xe bốn nhân hai nhân một phẩy năm mét, xoay ba mươi độ. Để mình kiểm. Z tâm âm không phẩy không năm, trừ nửa chiều cao bảy mươi lăm xăng-ti-mét, đáy hộp ở âm không phẩy tám mét.

Đúng mặt đất đã bỏ ở chặng hai. Hộp đứng trên đất, hợp lý.

Cảnh báo: mỗi bộ dữ liệu quy ước yaw một kiểu. Chọn nhầm thì box 3D quay sai, mAP gần không.

Cách kiểm: vẽ box lên point cloud rồi nhìn. Hộp dự đoán gần hộp thật đến đâu?

Dùng lại IoU của Buổi 03, nhưng lần này tính trên thể tích: IoU 3D. Tử số là thể tích phần giao.

Mẫu số là hợp: hai thể tích cộng lại, trừ một lần phần giao vì nó bị đếm hai lần. Thử với hai xe bốn nhân hai nhân một phẩy năm, lệch nhau một mét theo x. Phần chung là chín, mỗi hộp là mười hai. Hỏi GPT xem IoU bao nhiêu.

GPT trả lời chắc nịch: chín trên mười hai, không phẩy bảy lăm, vì còn chồng ba phần tư chiều dài. Bằng chứng đâu? Theo công thức, mẫu là V_A cộng V_B trừ V giao. GPT chia cho một hộp.

Mẫu phải là hợp của hai hộp: mười hai cộng mười hai trừ chín, bằng mười lăm. Ra chín trên mười lăm, bằng không phẩy sáu. Lệch có một mét mà IoU đã tụt từ một xuống không phẩy sáu. IoU 3D so thể tích, không so chiều dài.

Với hộp xoay thì giao hai hình chữ nhật xoay trong mặt phẳng x–y, rồi nhân với đoạn giao theo chiều cao. Đến lượt bạn. Hai box 3D của xe bốn nhân hai nhân một phẩy năm, lệch một mét theo x và nửa mét theo z. IoU 3D khoảng bao nhiêu?

Đáp án C. Phần chung ba nhân hai nhân một bằng sáu. Phần hợp mười hai cộng mười hai trừ sáu bằng mười tám. IoU là sáu trên mười tám, khoảng không phẩy ba ba.

Lệch thêm nửa mét độ cao, IoU tụt từ không phẩy sáu xuống không phẩy ba ba. KITTI đòi ngưỡng không phẩy bảy cho xe, không phẩy năm cho người. Còn nuScenes không dùng IoU mà so khoảng cách giữa hai tâm. Điểm LiDAR không nằm trên lưới đều như pixel.

Làm sao đưa vào CNN của Buổi 02? Hỏi Claude xem. Claude giải thích có bốn cách.

Một: giữ nguyên điểm, mỗi điểm qua một MLP nhỏ rồi lấy max, gọi là PointNet. Giữ chi tiết nhưng chậm.

Hai: voxel, lưới ba chiều, chỉ tính ở ô có điểm bằng sparse conv. Chính xác, nhưng tốn bộ nhớ.

Ba: pillar, tức cột đứng. Chia mặt phẳng x–y thành ô, mỗi ô là một pillar. Nhanh, dùng được CNN hai chiều, nhưng thô theo chiều đứng.

Bốn: ảnh khoảng cách, hay range view, mỗi pixel là một tia laser, giá trị là r. Nhẹ, nhưng hình méo. Robot vỉa hè thì chọn cách nào?

Deck chọn pillar: nhanh, mà nhìn từ trên xuống là thành bản đồ luôn. Bản đồ đó để chặng năm, phần BEV.

Mỗi điểm p_i trong pillar được viết thành chín số: x, y, z, cường độ, ba số lệch trọng tâm các điểm trong pillar, và hai số lệch tâm pillar. Mỗi điểm qua cùng một mạng nhỏ h.

Giả sử h trả hai kênh: một không, ba hai, và hai năm.

Rồi lấy max theo từng kênh, tức max pooling: kênh một lớn nhất là ba, kênh hai là năm. Đặc trưng của pillar là ba, năm.

Mình thử đảo thứ tự: hai năm, một không, ba hai. Vẫn ra ba, năm. Đúng. Max không phụ thuộc thứ tự điểm, rất hợp vì LiDAR không trả điểm theo thứ tự cố định.

PointPillars ghép các mảnh vừa rồi: point cloud N nhân bốn chia vào lưới pillar, ô cạnh không phẩy mười sáu mét. Mỗi pillar qua PointNet, ra vector sáu mươi bốn số. Xếp các vector đúng vị trí pillar, ta được một pseudo-image nhiều kênh. Pseudo-image đi vào backbone CNN hai chiều.

Phần head có anchor như SSD ở Buổi 03: mỗi hộp cho một lớp và bảy số. Với cấu hình tái lập cho lớp xe của KITTI, vùng sáu mươi chín phẩy mười hai nhân bảy mươi chín phẩy ba mươi sáu mét, ô không phẩy mười sáu, ra lưới bốn trăm ba mươi hai nhân bốn trăm chín mươi sáu. Bài báo gốc báo cáo sáu mươi hai héc trên GPU, ở cấu hình thử nghiệm của tác giả. Robot vỉa hè của Minh nhìn vùng hai mươi mét nhân hai mươi mét, ô pillar cạnh không phẩy một mét.

Lưới có bao nhiêu ô? Bấm dừng video, tính xong thì bấm tiếp nhé. Hai mươi chia không phẩy một là hai trăm ô mỗi chiều, lưới bốn mươi nghìn ô, nhỏ hơn nhiều lưới cấu hình KITTI vừa rồi.

Dòng thứ tư của Phiếu: box 3D bảy số; IoU 3D tính bằng thể tích, ngưỡng KITTI không phẩy bảy cho xe, không phẩy năm cho người. Box 3D từ LiDAR cho mình vị trí và hình dạng, nhưng không cho biết đó là ai. Ảnh thì có màu, có ngữ nghĩa. Hai thứ cần một chỗ chung để gặp nhau.

---

## 6. 6. Một bản đồ cho mọi cảm biến
**File:** 08_6. Một bản đồ cho mọi cảm biến.mp4 | **Duration:** PT4M48S

Thứ Năm chiều.

Minh đặt hai kết quả cạnh nhau: ảnh camera và các box từ LiDAR. Camera cho mình biết đó là gì. LiDAR cho mình biết nó ở đâu, hình dạng ra sao. Hai thứ cần gặp nhau ở cùng một chỗ.

Kết quả tìm kiếm dẫn tới BEV, bird's-eye view: mọi cảm biến đưa kết quả vào một bản đồ nhìn từ trên xuống. Trong ảnh, vật càng xa càng nhỏ, nên cùng một người mà có thể chiếm nhiều hay ít pixel tuỳ khoảng cách.

BEV thì khác: mỗi ô có kích thước mét cố định, hai người ở gần hay xa đều chiếm số ô như nhau. Ô không phẩy một mét, người rộng bốn mươi, sâu năm mươi xăng-ti-mét thì chiếm bốn nhân năm, hai mươi ô. Ở đâu cũng vậy. Cỡ ô không phẩy một mét là Minh chọn cho robot vỉa hè.

CenterPoint ở chặng sau dùng ô không phẩy sáu mét cho vùng cộng trừ năm mươi tư mét. Camera và LiDAR cùng đưa kết quả vào bản đồ này, và bước lập kế hoạch ở Buổi mười cũng làm việc trên đó. Minh hỏi Claude về Lift–Splat.

Claude giải thích: mỗi pixel chỉ cho một tia, biết hướng mà chưa biết độ sâu. Nên lift đặt điểm ở nhiều độ sâu giả định trên tia ấy. Mỗi mức Z_j cho một điểm ba chiều.

X tính như lúc đổi depth map sang điểm: u trừ c_x, nhân Z_j, chia f_x.

Mình thử với pixel bảy trăm tám mươi: một trăm bốn mươi chia tám trăm là không phẩy một bảy lăm. Nhân năm mét ra không phẩy tám bảy lăm; mười mét ra một phẩy bảy lăm; mười lăm mét hai phẩy sáu hai lăm; hai mươi mét ba phẩy năm. Khớp. Cùng một pixel, càng xa càng lệch ngang, đúng như câu hỏi ở chặng một.

Rồi T đưa các điểm sang hệ thân robot, mỗi điểm rơi vào một ô BEV. Bước splat cộng đặc trưng của mọi điểm rơi vào cùng một ô. Ta đặt đặc trưng lên mọi mức, rồi để mạng chọn mức đúng. Mạng không rải đặc trưng đều nhau.

Nó cho mỗi mức một trọng số α, là xác suất độ sâu ở mức ấy, tính bằng softmax. Xác suất thì phải cộng bằng một. Mười, bảy mươi, mười lăm, năm phần trăm, đúng một trăm. Đặc trưng của pixel là z_pix.

Đặc trưng đặt tại mức j là F j bằng α j nhân z_pix. Với z_pix bằng hai, một, ở mười mét α là không phẩy bảy, nên F bằng một phẩy bốn, không phẩy bảy. Mạng tự học α để đưa đặc trưng camera vào đúng ô BEV. Bài tập.

Vẫn α là không phẩy mười, không phẩy bảy mươi, không phẩy mười lăm, không phẩy không năm, và z_pix bằng hai, một. Tính đặc trưng F tại mức mười lăm mét. Mức mười lăm mét có α bằng không phẩy mười lăm. Nhân với hai, một, ra không phẩy ba, không phẩy mười lăm.

Mức năm mét được không phẩy hai, không phẩy một; mức hai mươi mét được không phẩy một, không phẩy không năm. Camera có màu và ngữ nghĩa, LiDAR có hình học chính xác.

Ghép hai thứ gọi là fusion, có ba mức: early, middle và late fusion.

Early fusion, ghép sớm: lấy điểm số lớp từ segmentation của ảnh, gắn vào từng điểm LiDAR. Đây là PointPainting.

Middle fusion, ghép giữa: mỗi cảm biến đi qua nhánh riêng thành một bản đồ BEV, rồi ghép hai bản đồ. Đây là BEVFusion, chặng sau mổ xẻ kỹ.

Late fusion, ghép muộn: mỗi bên chạy detector riêng cho ra box,

rồi ghép: chiếu box LiDAR lên ảnh và so IoU hai chiều với box ảnh, hoặc đưa cả hai về box ba chiều cùng hệ rồi so IoU ba chiều hay khoảng cách tâm. Vậy middle fusion là để màu của ảnh với hình học LiDAR gặp nhau trên bản đồ, trước khi ra box? Đúng thế. BEVFusion giữ cả hai nhánh đến tận BEV chung, nên không bên nào phải thua từ sớm.

Dòng thứ năm của Phiếu: BEV là bản đồ từ trên xuống tính bằng mét, Lift–Splat rải đặc trưng theo trọng số độ sâu, và ba mức fusion. Minh kéo thử hai khung BEV liên tiếp, khung t và khung t cộng một. Mỗi khung có danh sách box của riêng nó. Box ở khung này và box ở khung sau có phải cùng một bé không?

Danh sách box không có số nhận dạng nào cả. Đúng vậy. Mỗi khung, detector làm lại từ đầu, box khung này và khung sau không nối với nhau. Mình ghi lại một dấu hỏi bên lề.

Còn hai việc cho sáng mai: detector thật nào đọc BEV ra box, và đêm tối thì tin nhánh nào?

---

## 7. 7. Hai detector 3D tiêu biểu
**File:** 09_7. Hai detector 3D tiêu biểu.mp4 | **Duration:** PT7M57S

Chặng sáu, sáng thứ Sáu, chỉ còn vài giờ trước buổi họp. Phiếu cự ly của Minh đã có năm dòng. Middle fusion là gì thì mình hiểu rồi, nhưng chưa thấy nó chạy ra sao. Phải xem hai detector cụ thể. Kết quả tìm kiếm dẫn tới một bảng tổng hợp bốn mô hình,

chọn theo cảm biến đầu vào: PointPillars và CenterPoint chỉ LiDAR, BEVFormer chỉ camera, BEVFusion dùng cả hai.

Cột cuối là NDS, điểm tổng hợp của nuScenes: vừa chấm phát hiện đúng, vừa chấm vị trí, kích thước, hướng, vận tốc và thuộc tính.

Minh mở bài báo gốc để đối chiếu: số trên hình lấy từ bài báo của từng mô hình, riêng PointPillars lấy từ bảng nuScenes. Mỗi bài khác tập huấn luyện và cấu hình, nên chỉ để tham khảo, không quy điểm tăng cho riêng một ý tưởng. Bảng cho mình biết mỗi detector nhận dữ liệu gì và công bố điểm nào. Hôm nay mổ xẻ hai hàng sáng.

Deck vẽ CenterPoint thế này: point cloud đi qua một encoder 3D. Ta lấy cấu hình VoxelNet trong repo, cạnh voxel trên mặt ngang không phẩy không bảy mươi lăm mét. Ra bản đồ BEV lưới một trăm tám mươi nhân một trăm tám mươi ô. Với stride tám, mỗi ô BEV bằng tám ô voxel.

Tám nhân không phẩy không bảy mươi lăm là không phẩy sáu mét một ô. Một trăm tám mươi ô là một trăm lẻ tám mét, tức cộng trừ năm mươi tư mét quanh xe. Đúng. Ở chặng năm, ô không phẩy một mét chỉ là ví dụ cho robot vỉa hè.

CenterPoint thiết kế cho nuScenes nên ô tới không phẩy sáu mét, người chưa chiếm hết một ô, vì vậy mới cần offset.

Heatmap là bản đồ xác suất: mỗi ô cho biết "ô này có tâm của một vật không". Mỗi vật là một đỉnh sáng, và không có anchor xoay.

Sáu nhánh của head cùng đọc một bản đồ: heatmap, offset hai số, cao z một số, kích thước ba số, yaw hai số là sin và cos, và vận tốc hai số. Heatmap cho các ứng viên tâm; từ đó giải mã box, rồi NMS lọc những box trùng. Không cần anchor xoay, nhưng hậu xử lý vẫn còn. Giải mã gồm ba việc.

Một: tìm ứng viên tâm, tức ô lớn nhất cục bộ trong cửa sổ ba nhân ba, để minh hoạ. Mỗi ứng viên cho một box.

Hai: tại đúng ô đó, tâm bằng ô cộng offset, nhân không phẩy sáu mét mỗi ô, trừ năm mươi tư. Ô là chỉ số nguyên, offset là phần lẻ trong ô, vì ô rộng tới sáu chục xăng-ti-mét.

Ba: kích thước lấy hàm mũ của đầu ra, nên luôn dương. Yaw lấy a-tan-hai của sin và cos, nên không bị nhảy ở ba trăm sáu mươi độ. Ba số tâm, ba số kích thước, một yaw. Đúng box 3D bảy số ở chặng bốn.

Thêm hai số vận tốc, rồi NMS loại box trùng là xong. Đỉnh nằm ở ô x một trăm hai mươi, offset không phẩy ba. Hãy tính x theo mét.

Thêm một việc nhẩm được: sin không phẩy năm, cos không phẩy tám bảy thì yaw bao nhiêu độ? Bấm dừng video, tính xong thì bấm tiếp nhé. Một trăm hai mươi phẩy ba nhân không phẩy sáu là bảy mươi hai phẩy mười tám. Trừ năm mươi tư ra mười tám phẩy hai mét.

Yaw là ba mươi độ. Hàm mũ của kích thước ra rộng một phẩy bảy, dài bốn phẩy sáu, cao một phẩy năm. Viết theo thứ tự dài, rộng, cao là bốn phẩy sáu nhân một phẩy bảy nhân một phẩy năm mét. Box này còn hai số vận tốc, detector ước lượng ngay tại mốc này.

Nhưng sang mốc sau mình vẫn phải ghép box để biết có cùng người không. Khung sau ra danh sách box khác, và detector chưa biết box nào là cùng một người. Đúng, chưa có danh tính. Minh ghi câu hỏi đó ở lề Phiếu.

BEVFusion cho hai nhánh chạy riêng, đến BEV mới ghép.

Nhánh ảnh: sáu camera qua backbone Swin-T và FPN, rồi view transform, tức biến đặc trưng ảnh sang BEV, kiểu Lift–Splat. Ra bản đồ BEV camera, mang ngữ nghĩa.

Nhánh điểm: encoder 3D thưa, rồi nén chiều cao, tức gộp cột đứng thành một ô. Ra bản đồ BEV LiDAR, mang hình học chính xác. Hai bản đồ được nối, qua vài lớp conv, rồi head TransFusion đọc ra box 3D. Bản fusion được huấn luyện từ các trọng số khởi tạo sẵn.

Vậy đây đúng là middle fusion của chặng năm. Đúng thế. Ghép ở giữa, sau khi mỗi nhánh đã thành bản đồ, trước khi head đọc ra box. Nút thắt của nhánh camera là view transform.

Nhớ phần lift: mỗi pixel thành nhiều điểm ảo ở nhiều mức độ sâu. Ở đây có sáu ảnh. Mỗi ảnh có bản đặc trưng ba mươi hai nhân tám mươi tám, và một trăm mười tám mức độ sâu. Sáu nhân ba mươi hai nhân tám mươi tám được gần mười bảy nghìn vị trí.

Nhân một trăm mười tám mức ra gần hai triệu điểm ảo. Mỗi điểm rơi vào một ô BEV, đặc trưng cộng theo ô, bằng α nhân z-pix như chặng năm. Bước này gọi là BEV pooling. Trong benchmark của bài báo, toàn bước đổi đặc trưng ảnh sang BEV mất khoảng năm trăm mười hai mili giây.

Nhờ tối ưu pooling, còn mười hai. Chu kỳ LiDAR là một trăm mili giây, nên năm trăm thì quá chậm. Nhưng mười hai mili giây chỉ là bước đổi sang BEV, cả mạng còn nhiều khâu khác. Đúng.

View transform là nút thắt tốc độ của nhánh camera. Bước cuối là ghép.

Hai bản đồ BEV nối theo kênh: camera tám mươi kênh, LiDAR hai trăm năm mươi sáu kênh. Tám mươi cộng hai trăm năm mươi sáu là ba trăm ba mươi sáu kênh. Số này cố định, hay chỉ là ví dụ?

Claude trả lời: đó là ví dụ, số kênh tuỳ cấu hình. Rồi vài lớp conv ba nhân ba phối hợp tín hiệu ô lân cận, đưa về hai trăm năm mươi sáu kênh trong cấu hình này. Sao lại lệch nhỉ? Camera ước lượng depth kém, nên đặc trưng rơi lệch ô.

LiDAR thì đúng vị trí. Conv ba nhân ba nhìn cả ô hàng xóm, nên bù được phần nào lệch cục bộ. Cuối cùng head TransFusion đọc bản đồ đã fusion ra box 3D.

Hỏi GPT xem: nếu đêm tối, đèn đường hỏng, thì hệ camera–LiDAR nên tin nhánh nào hơn?

GPT trả lời trên màn hình, giọng rất chắc: đêm không đèn thì tin camera hơn, vì camera có màu. Trôi chảy quá. Bằng chứng đâu? Mình đặt nó thành câu hỏi trắc nghiệm rồi kiểm.

Bạn thử trả lời trước nhé.

Đêm không đèn, nhánh nào cần được tin hơn khi phát hiện người đi bộ: camera, LiDAR, hay như nhau? Đáp án là B, LiDAR. Nó tự phát laser nên không cần ánh sáng ngoài để đo. Thử vẽ ra xem.

Tắt đèn thì ảnh còn lại gì? GPT nói camera có màu, nhưng màu thì cần ánh sáng. Vậy GPT sai đúng chỗ quan trọng. Camera mang ngữ nghĩa, LiDAR mang hình học, và đêm tối thì ảnh tối đi, còn LiDAR vẫn nhận được phản hồi nếu tia chạm người và quay về.

Bảng chọn nguồn cũng ghi sẵn: stereo hỏng khi trời tối, còn LiDAR đo bằng thời gian bay của tia laser nó tự phát ra. Ngược lại, trong sương mù dày hay bụi, tia laser bị tán xạ nên LiDAR suy giảm, camera hoặc radar bù. Không nguồn nào thắng ở mọi điều kiện.

Dòng sáu: CenterPoint lấy ứng viên tâm từ heatmap rồi giải mã box, BEVFusion ghép hai nhánh ở BEV, đêm tối thì tin LiDAR, và fusion phải đánh giá theo từng điều kiện. Theo phương án, bé một phẩy hai mét không còn bị đoán là mười một phẩy ba mét, mà sẽ được đo ở khoảng tám mét. Sáu dòng đủ rồi. Giờ phải trình trước chị Lan, và trả lời bằng số, chứ không chỉ nói dùng LiDAR cho chắc.

---

## 8. 8. Thứ Sáu chiều: báo cáo với chị Lan
**File:** 10_8. Thứ Sáu chiều: báo cáo với chị Lan.mp4 | **Duration:** PT3M17S

Thứ Sáu, buổi chiều. Phiếu cự ly đủ sáu dòng hiện trên màn hình phòng họp.

Em xin nói trước: đây là phương án, chưa phải kết quả đo. Em gói sáu dòng thành một bảng quyết định theo khoảng cách.

Câu một: người đi bộ cách bao nhiêu mét? Nguồn nào đáng tin ở khoảng nào? Ở khoảng nửa mét, cánh tay gắp dùng RGB-D. Tuần trước nó gắp hụt gói vì ước độ sâu từ một ảnh.

Với cặp camera này, giả định lệch một pixel, tới khoảng bảy mét thì stereo còn sai không quá nửa mét. Xa hơn thì dùng LiDAR, sai cỡ xăng-ti-mét. Ở mười hai mét stereo sai một phẩy năm mét, lớn hơn quãng phanh một phẩy ba mét của robot. Còn xe ngoài đường, tính từ lúc bắt đầu giảm tốc và chưa tính độ trễ, cần cỡ mười sáu mét để phanh; LiDAR có tầm danh định khoảng một trăm mét.

Ca bé một phẩy hai mét: đoán từ ảnh là mười một phẩy ba mét, sai. Theo tính toán thì khoảng tám mét; ở đó stereo sai chừng bảy phần mười mét, nên chốt bằng LiDAR.

Câu hai: hình dạng ra sao? Dùng detector nào, đo đúng sai bằng gì? Box 3D bảy số. Chỉ có LiDAR thì dùng CenterPoint, có cả camera thì dùng BEVFusion.

Đo bằng IoU 3D, ngưỡng không phẩy bảy cho xe, không phẩy năm cho người.

Câu ba: ghép với ảnh và kiểm calibration thế nào? Đổi hệ bằng T trước, chiếu bằng K sau, rồi gán cho box trung vị Z của cụm gần nhất. Em vẽ điểm LiDAR lên ảnh để kiểm, lệch một độ là lệch mười bốn pixel.

Câu bốn: đêm tối, em tin ai? Tin LiDAR, vì nó tự phát laser. Sương mù hay bụi thì LiDAR suy giảm, nên em đánh giá fusion theo từng điều kiện. Hôm thứ Ba chị dặn tự tay tính lại.

Chỗ nào em đã bắt được? Sáu chỗ GPT trả lời rất chắc mà sai ạ. Disparity lớn là gần chứ không phải xa. Stereo ở ba mươi mét sai cỡ chín mét, tính trực tiếp thì từ bảy tới mười bốn mét.

Số điểm tỉ lệ một chia Z bình phương, ở bốn mươi mét chỉ chín điểm. Rồi T trước, K sau. IoU 3D phải chia cho phần hợp, ra không phẩy sáu. Và đêm không đèn thì tin LiDAR.

Tra cứu giúp em đi nhanh, nhưng số trên Phiếu là số em tự tính lại. Phương án có số, và nói rõ chỗ chưa đo. Chị duyệt để em bắt đầu làm. Trên pipeline của cả khoá, buổi bảy cho vị trí và hình dạng, nhưng chưa có danh tính theo thời gian.

Em còn một lỗ hổng. CenterPoint cho box và vận tốc tại từng mốc, nhưng sang mốc sau em vẫn phải ghép box mới biết có cùng người không. Đó là Buổi 08.

Bài về nhà: box ở khung t và khung t cộng một có phải cùng một người không, và người ấy sẽ đi đâu trong ba giây tới? Tài liệu đọc thêm đang hiện trên màn hình, mời bạn đọc sau. Chị Lan duyệt rồi, nhờ tính lại từng chỗ. Tìm kiếm, Claude hay GPT giúp Minh đi nhanh.

Nhưng có số thì tự tính lại, chỗ quan trọng thì hỏi hai nơi, tra nguồn. Bài về nhà mình tự đọc trước, rồi mới hỏi Claude, hỏi GPT, và tính lại. Tự học là biết kiểm lại điều mình vừa nghe, bằng chính con số của mình.

---
