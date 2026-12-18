# Day 18: 2D Visual Perception

 > Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception
> Buổi: CS03 · Thứ 4 02/12/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (crawl transcript video để học với NotebookLM)

## Mục lục

- 1. Nhật ký chạy thử
- 2. Một nhãn cho cả ảnh
- 3. Object detection
- 4. Chấm điểm detector
- 5. Từng pixel: segmentation
- 6. Keypoint detection và pose
- 7. Ngân sách 33 ms
- 8. Báo cáo thứ Sáu

Slide: 0 Pages. Lab: 0 questions. Nội dung chính là 8 video.

---

## 1. 1. Nhật ký chạy thử
**File:** 03_1. Nhật ký chạy thử.mp4 | **Duration:** PT4M12S

Sáng thứ Hai. Minh mở nhật ký chạy thử cuối tuần của robot giao hàng, và thấy hai dòng màu đỏ.

Dòng thứ nhất, hai giờ bảy phút: robot dừng khựng bốn giây.

Lý do ghi trong nhật ký: phát hiện người, với điểm tin cậy không phẩy tám mươi mốt. Nhưng ảnh chụp cho thấy đó chỉ là cái bóng của cột đèn.

Dòng thứ hai, hai giờ hai mươi mốt phút: một chiếc xe đạp chạy ra từ bên trái. Robot chỉ phản ứng khi nó đã quá gần, và phải phanh gấp. Minh phát lại khung hình lỗi và xem đầu ra thô của mạng, trước khi lọc theo ngưỡng. Hoá ra mạng có thấy xe đạp, nhưng chỉ với điểm không phẩy ba mốt, thấp hơn ngưỡng không phẩy năm nên bị lọc mất.

Một lần thấy người ở chỗ chỉ có cái bóng, với điểm cao hẳn. Một lần thấy xe đạp mà điểm thấp quá nên bị bỏ. Hai lỗi ngược nhau. Chuyện gì đang xảy ra vậy?

Chị đã xem rồi. Đây không phải lỗi phần cứng. Đây là lỗi nhận thức, và thứ Sáu hội đồng an toàn sẽ hỏi thẳng chuyện này. Em lập cho chị một phiếu.

Ô một: robot cần những đầu ra nào từ ảnh camera, ví dụ đếm người, tìm vùng đi được, tìm tay cầm của gói hàng.

Ô hai: vì sao xảy ra hai dòng đỏ kia, và ta đo lỗi bằng thước nào.

Ô ba: cả bộ nhận thức có kịp ba mươi ba phẩy ba mili giây một khung hình không. Dạ.

Em nhớ Buổi hai chị chỉ vào câu hỏi: backbone nói xe trông thế nào, nhưng chưa nói nó ở đâu. Đúng, đó chính là câu hỏi tuần này. Nhớ là phải có con số. Thứ Sáu chị cần một phiếu mà hội đồng đọc xong là quyết định được.

Dạ, em nhận. Trước hết, robot cần biết những gì? Chỉ biết là trong ảnh có người thì chưa đủ. Người ở bên trái hay bên phải mới quyết định nó rẽ đường nào.

Hai lỗi này khác nhau. Một lỗi là thấy cái không có. Một lỗi là không thấy cái có. Làm sao biết lỗi nào nặng hơn, và đo chúng bằng con số nào?

Rồi còn thời gian. Robot đi liên tục, ảnh đến ba mươi lần mỗi giây. Không kịp thì dù đúng cũng vô ích.

Ba câu hỏi ấy chính là ba phần của bài hôm nay: nhận thức hai chiều trả lời cái gì và ở đâu, các thước đo cho biết tốt đến đâu, và ngân sách thời gian cho biết có kịp không. Nối lại với hai buổi trước.

Buổi 01: mạng nơ-ron học từ dữ liệu bằng gradient descent.

Buổi 02: backbone biến ảnh thành bản đồ đặc trưng. Nhưng bản đồ ấy chưa nói người đứng ở đâu, và chiếm những điểm ảnh nào. Hôm nay ta gắn các đầu ra, gọi là head, lên backbone để trả lời câu hỏi đó. Bối cảnh là chiếc robot khoảng năm mươi ký, chạy một phẩy năm mét mỗi giây giữa vỉa hè đông người.

Phanh với gia tốc một phẩy năm mét trên giây bình phương, nó cần bảy mươi lăm xăng-ti-mét để dừng. Một nhãn cho cả ảnh, kiểu vỉa hè có người, không cho biết người ở trái hay phải. Bỏ sót một người là va chạm. Bỏ sót xe đạp đang tới thì robot không kịp nhường đường.

Và nhớ rằng, theo quy ước của deck, mạng nhận ảnh camera đã thu nhỏ từ một nghìn hai trăm tám mươi nhân bảy trăm hai mươi xuống sáu trăm bốn mươi nhân bốn trăm tám mươi. Cuối buổi, bạn sẽ phân biệt được năm kiểu đầu ra hai chiều, tính được IoU, precision, recall, mIoU, OKS bằng tay, hiểu anchor và vì sao DETR bỏ được NMS, và ước lượng được ngân sách thời gian trên robot. Minh biến ba câu hỏi thành bản đồ sáu chặng.

Một: một nhãn cho cả ảnh, chỗ bắt đầu và cũng là chỗ bất lực.

Hai: tìm vật, tức object detection, với hộp bao, độ trùng khớp, anchor và DETR.

Ba: chấm điểm object detector bằng precision, recall và AP.

Bốn: đi xuống từng điểm ảnh với segmentation.

Năm: keypoint detection, hay pose estimator, tức tư thế của người.

Sáu: ngân sách thời gian, để chạy được trên robot thật. Trong cả pipeline của robot, hôm nay ta ở khối nhận thức hai chiều. Đầu ra của nó sẽ nuôi phần theo dõi ở Buổi 08, phần ba chiều ở Buổi 07 và phần điều khiển ở Buổi 10.

---

## 2. 2. Một nhãn cho cả ảnh
**File:** 04_2. Một nhãn cho cả ảnh.mp4 | **Duration:** PT3M25S

Chặng một. Với cùng một bức ảnh vỉa hè, máy có thể trả lời theo năm kiểu khác nhau.

Kiểu thứ nhất: phân loại, một nhãn cho cả ảnh.

Kiểu thứ hai: object detection, một danh sách các hộp, mỗi hộp có lớp và điểm tin cậy.

Kiểu thứ ba: semantic segmentation, mỗi điểm ảnh một lớp.

Kiểu thứ tư: instance segmentation, mỗi người, mỗi xe một mặt nạ riêng.

Kiểu thứ năm: keypoint detection, hay pose estimator, mười bảy điểm trên cơ thể mỗi người. Keypoint không chỉ dành cho người, mà cả cho điểm trên vật, như góc hay tay cầm của gói hàng. Từ trái sang phải, đầu ra càng chi tiết thì càng lớn, và nhãn do con người gán càng đắt. Vậy khi nào dùng loại nào?

Cách chọn là hỏi xem robot cần biết điều gì, rồi chọn loại rẻ nhất vẫn trả lời được. Nếu chỉ cần biết cả bức ảnh thuộc loại gì, ví dụ camera đang bị bẩn, trời đang mưa hay trời tối,

thì dùng classification: một nhãn, rẻ nhất, thường dùng để lọc khung hình trước khi đưa vào mô hình nặng hơn. Nếu cần biết có những vật nào, ở đâu và có bao nhiêu cái, ví dụ có chiếc xe đạp nào đang tới và từ bên nào,

thì dùng object detection: mỗi vật một hộp, kèm lớp và điểm tin cậy. Nếu hộp chữ nhật quá thô, cần biết đúng hình dạng và vùng chiếm của vật, ví dụ vũng nước hay vết nứt trên vỉa hè, thì dùng segmentation. Semantic cho một vùng, instance khi phải tách từng vật. Nếu cần biết cấu trúc bên trong của một vật, ví dụ người đi bộ đang ngoái đầu hay sắp ngã, thì dùng keypoint detection, còn với người gọi là pose estimator.

Đi từ trên xuống, mỗi bậc cho nhiều chi tiết hơn, nhưng nhãn đắt hơn và chạy chậm hơn.

Quy tắc: chọn bậc thấp nhất mà vẫn trả lời được câu hỏi của robot. Hãy giữ cái thang này trong đầu, vì câu hỏi tiếp theo chính là dùng nó. Mạng phân loại cho ra, với mỗi lớp, một điểm thô gọi là logit. Giả sử với ba lớp người, xe đạp và cột đèn, ta có hai, một và không phẩy một.

Hàm softmax biến chúng thành xác suất, có tổng bằng một: không phẩy sáu mươi sáu cho người, không phẩy hai mươi tư cho xe đạp, không phẩy mười cho cột đèn. Nếu đáp án là người, hàm mất mát cross-entropy ở Buổi 01 bằng trừ logarit của không phẩy sáu mươi sáu, tức khoảng 0,42. Nhưng nhãn người không phẩy sáu mươi sáu cho cả ảnh không nói người đứng bên nào. Muốn biết vị trí, ta cần object detection.

Một câu hỏi để bạn đoán trước.

Robot cần ba việc: một, đếm người trước mặt. Hai, biết vùng vỉa hè đi được. Ba, lấy vị trí tay cầm của gói hàng. Bộ đầu ra nào phù hợp?

Dừng lại vài giây nhé. Bạn hãy giữ lựa chọn của mình trong đầu. Ta sẽ quay lại kiểm tra ở cuối buổi, khi đã biết mỗi đầu ra làm được gì. Nếu robot chỉ phân loại cả ảnh thì nó biết có người, nhưng không biết tránh bên nào.

Vậy hai dòng đỏ chưa giải thích được bằng phân loại. Đúng. Muốn tránh người thì phải biết người ở đâu, nên bước tiếp theo là tìm từng vật và vẽ hộp quanh nó. Chặng một xong.

Một nhãn cho cả ảnh là chỗ khởi đầu, nhưng chưa đủ để robot hành động.

Sang chặng hai: tìm vật.

---

## 3. 3. Object detection
**File:** 05_3. Object detection.mp4 | **Duration:** PT8M9S

Chặng hai: tìm vật. Số vật trong ảnh không biết trước, có thể không ai, có thể mười người. Nên đầu ra của object detector là một danh sách. Mỗi phần tử là một hộp bao quanh vật, kèm tên lớp và một điểm tin cậy từ không đến một.

Các điểm trong hình là số minh hoạ. Hộp được cho bằng bốn số, toạ độ góc trên trái và góc dưới phải, tính bằng điểm ảnh. Gốc toạ độ nằm ở góc trên trái của ảnh. Nhờ hộp, robot biết hướng và cỡ tương đối của người đi bộ.

Làm sao biết hộp dự đoán có khớp với hộp đáp án? Ta dùng giao trên hợp, viết tắt là IoU. Lấy diện tích phần giao của hai hộp, chia cho diện tích phần hợp. Hộp A là dự đoán, hộp B là đáp án chuẩn.

Phần hợp bằng diện tích A cộng diện tích B, trừ đi phần giao, để khỏi đếm phần giao hai lần. Kết quả luôn từ không đến một. IoU xuất hiện ở ba nơi. Lúc huấn luyện, nó giúp ghép dự đoán với vật thật.

Lúc suy luận, nó là ngưỡng để loại các hộp trùng nhau. Lúc đánh giá, một dự đoán được tính là đúng nếu IoU từ không phẩy năm trở lên. Một ví dụ bằng số.

Hộp A rộng tám mươi, cao một trăm sáu mươi: mười hai nghìn tám trăm điểm ảnh vuông. Hộp B lệch sang phải hai chục điểm ảnh,

xuống dưới hai chục, và rộng hơn: mười sáu nghìn. Phần giao rộng sáu mươi, cao một trăm bốn mươi, vậy tám nghìn bốn trăm. Phần hợp bằng mười hai nghìn tám trăm cộng mười sáu nghìn, trừ tám nghìn bốn trăm, còn hai mươi nghìn bốn trăm.

IoU bằng khoảng 0,41, thấp hơn ngưỡng không phẩy năm: không khớp. Chỉ lệch hai chục điểm ảnh mỗi chiều, với người cao một trăm sáu mươi, đã bị tính là sai. Hãy nhớ điều này khi ta bàn tới thước đo. Bạn thử tính.

Hai hộp cùng cao một trăm điểm ảnh. Hộp A từ không đến một trăm theo chiều ngang, hộp B từ năm mươi đến một trăm năm mươi. IoU bằng bao nhiêu? Dừng lại nhé.

Đáp án là B.

Phần giao rộng năm mươi, cao một trăm: năm nghìn.

Phần hợp: mười nghìn cộng mười nghìn trừ năm nghìn, bằng mười lăm nghìn. Năm nghìn chia mười lăm nghìn là không phẩy ba ba. Sai lầm thường gặp là chia cho diện tích của một hộp, ra không phẩy năm. Làm sao mạng nói ra bốn số của hộp?

Cách cổ điển: cho sẵn các hộp mẫu gọi là anchor, và mạng chỉ học độ lệch so với hộp mẫu, việc dễ hơn là đoán toạ độ tuyệt đối. Tâm hộp dự đoán bằng tâm anchor cộng t x nhân bề rộng anchor. Bề rộng bằng bề rộng anchor nhân e mũ t w. Dùng mũ để bề rộng luôn dương.

Với anchor tâm ba trăm hai mươi, rộng sáu mươi bốn,

và đầu ra của mạng là không phẩy hai mươi lăm và không phẩy năm: tâm mới ở ba trăm ba mươi sáu, bề rộng sáu mươi bốn nhân e mũ không phẩy năm, khoảng một trăm lẻ năm phẩy năm điểm ảnh. Hiện nay hầu hết object detector chạy theo kiểu một giai đoạn, ví dụ họ YOLO. Ảnh đi qua backbone ở Buổi hai, rồi qua một khối trộn các mức độ phân giải gọi là neck, cho ra ba lưới.

Lưới thứ nhất tám mươi nhân tám mươi: sáu nghìn bốn trăm ô.

Lưới thứ hai bốn mươi nhân bốn mươi: một nghìn sáu trăm.

Lưới thứ ba hai mươi nhân hai mươi: bốn trăm. Tổng cộng tám nghìn bốn trăm ô, mỗi ô là một dự đoán. Mỗi dự đoán gồm bốn số của hộp, cộng một điểm cho từng lớp. Với tám mươi lớp của bộ dữ liệu COCO, đó là tám mươi bốn số.

Kiểu không dùng anchor như YOLOv8 cho mỗi ô dự đoán khoảng cách từ tâm ô tới bốn cạnh hộp. Kiểu dùng ba anchor mỗi ô thì thành hai mươi lăm nghìn hai trăm dự đoán. Còn kiểu hai giai đoạn như Faster R-CNN đề xuất vùng trước rồi mới phân loại. Kiểu này từng chính xác hơn, nhưng chậm hơn; các bộ một giai đoạn hiện đại đã bắt kịp về độ chính xác.

Robot cần nhanh, nên ta chọn một giai đoạn. Hãy xem lưới ấy trên khung hình thật. Ảnh camera một nghìn hai trăm tám mươi nhân bảy trăm hai mươi được thu nhỏ còn sáu trăm bốn mươi nhân bốn trăm tám mươi, rồi đệm thành hình vuông sáu trăm bốn mươi nhân sáu trăm bốn mươi trước khi vào mạng. Ở lưới hai mươi nhân hai mươi, mỗi ô ứng với ba mươi hai nhân ba mươi hai điểm ảnh, đúng con số stride ở Buổi hai.

Ô nào chứa tâm của người thì ô đó chịu trách nhiệm dự đoán hộp cho người ấy. Đây là bản đơn giản; các detector thật có quy tắc gán ô phức tạp hơn một chút. Giờ nhìn chiếc xe đạp ở xa. Nó nhỏ, chỉ chiếm vài ô của lưới mịn nhất.

Ở các lưới thô, nó gần như lọt vào trong một ô duy nhất.

Vì vậy neck trộn các mức: stride tám lo vật nhỏ ở xa, stride ba mươi hai lo vật lớn ở gần. Đây có thể là một mảnh của câu trả lời cho dòng đỏ thứ hai. Vật càng nhỏ trong ảnh thì càng ít ô phủ lên nó, tín hiệu càng yếu, nên điểm tin cậy dễ thấp, như điểm không phẩy ba mốt của chiếc xe đạp. Detector học từ hai hàm mất mát cộng lại.

Hàm thứ nhất là cross-entropy phân loại, cái ta đã biết ở Buổi 01. Hàm thứ hai đo sai lệch của hộp, thường là hiệu tuyệt đối giữa độ lệch dự đoán và độ lệch đáp án. Số lam-đa là trọng số cân hai hàm. Chỉ những dự đoán có IoU từ không phẩy năm trở lên với một vật thật mới tính cả hai hàm.

Hàng nghìn dự đoán còn lại chỉ phải học một điều: đây là nền.

Chính ví dụ anchor lúc nãy cho ta độ lệch đáp án: mười sáu chia sáu mươi bốn bằng không phẩy hai mươi lăm, và logarit tự nhiên của một trăm lẻ năm phẩy năm chia sáu mươi bốn bằng khoảng không phẩy năm. Một ô lưới không phải là ô duy nhất dự đoán ra vật. Các ô lân cận cũng dự đoán, nên quanh một người thường có nhiều hộp chồng lên nhau.

Ta lấy bốn hộp minh hoạ: A và B cùng bao người thứ nhất, C bao người thứ hai đứng xa, D bao người thứ ba đứng sát người thứ nhất. Thuật toán loại hộp trùng gọi là NMS. Ngưỡng thường dùng là không phẩy năm. Sắp theo điểm giảm dần.

Giữ hộp A. IoU của B với A là không phẩy sáu mươi chín, cao hơn ngưỡng, nên xoá B. Hộp C chỉ có IoU không phẩy mười với A, bao một người khác, giữ lại. Hộp D có IoU không phẩy ba lăm, thấp hơn không phẩy năm, cũng giữ lại.

Ta ra ba hộp cho ba người. Nhưng nếu hạ ngưỡng xuống không phẩy ba, hộp D với không phẩy ba lăm lại cao hơn ngưỡng, và người đứng sát bị xoá nhầm. Đặt cao quá thì hộp trùng còn lại, robot đếm thừa. Ngoài ra NMS chạy riêng cho từng lớp, nên người và xe đạp không xoá nhau.

Đây không phải nguyên nhân của dòng đỏ thứ hai, vì chỉ có một chiếc xe đạp. Nhưng vỉa hè đông người thì ngưỡng NMS là chỗ phải kiểm tra. DETR, năm hai nghìn không trăm hai mươi, đi một hướng khác. Nó dùng Transformer ở Buổi hai.

Thay vì hàng nghìn ô lưới, nó có một trăm truy vấn đối tượng,

mỗi truy vấn là một vector học được, như một câu hỏi: ở đây có vật nào không? Mỗi truy vấn trả về một hộp và một lớp, hoặc trả lời không có vật. Lúc huấn luyện, mỗi vật thật được ghép đúng một dự đoán. Những dự đoán còn lại phải học nói không có vật.

Vì hộp trùng bị phạt ngay khi huấn luyện, lúc suy luận ta không cần NMS. Năm hai nghìn không trăm hai mươi tư, YOLOv10 cũng đạt dự đoán một–một trên kiến trúc tích chập. Ví dụ nhỏ cho dễ thấy. Có hai người thật và ba dự đoán.

Dự đoán một khớp người một, dự đoán hai khớp người hai. Dự đoán ba chồng lên người một, nhưng người một đã có chủ. Ta chọn cách ghép sao cho tổng chi phí nhỏ nhất, chi phí là một trừ IoU cộng lỗi lớp. Thuật toán Hungarian, sẽ gặp lại ở Buổi 08, làm việc này.

Dự đoán ba không được ghép, nên nếu nó vẫn nói người, nó bị phạt, và nó học cách im lặng. Chặng hai xong. Bây giờ robot có một danh sách hộp, mỗi hộp có lớp và điểm.

Câu hỏi tiếp theo là: danh sách ấy tốt đến đâu?

---

## 4. 4. Chấm điểm detector
**File:** 06_4. Chấm điểm detector.mp4 | **Duration:** PT4M19S

Chặng ba: chấm điểm. Hãy đếm mọi dự đoán thành ba loại. Đúng, gọi là TP, tức dự đoán có IoU từ không phẩy năm với một vật thật. Hộp ma, gọi là FP, là hộp không có vật thật.

Và vật thật bị bỏ sót, gọi là FN. Ví dụ có mười người thật.

Mạng đưa ra mười hai hộp: chín hộp đúng, ba hộp ma. Và vì có mười người mà chỉ chín hộp đúng, một người bị sót.

Precision, độ chuẩn xác, hỏi: trong các hộp mạng đưa ra, bao nhiêu phần là đúng? Chín chia mười hai, không phẩy bảy mươi lăm.

Recall, độ phủ, hỏi: trong các vật thật, mạng tìm được bao nhiêu phần? Chín chia mười, không phẩy chín mươi. Vậy dòng đỏ thứ nhất, cái bóng cột đèn, là một hộp ma, làm precision giảm. Còn chiếc xe đạp bị sót là một vật thật không được tìm thấy, làm recall giảm.

Một detector tốt không chỉ tốt ở một ngưỡng điểm. Ta xếp mọi dự đoán theo điểm giảm dần rồi tính precision và recall dồn dần. Có bốn vật thật, năm dự đoán.

Hai dự đoán đầu đúng: precision một, recall tăng tới không phẩy năm. Dự đoán thứ ba là hộp ma, precision rơi xuống không phẩy sáu bảy.

Dự đoán thứ tư lại đúng: recall lên không phẩy bảy lăm. Dự đoán thứ năm sai. Vật thật thứ tư không bao giờ được tìm ra, nên recall dừng ở không phẩy bảy lăm.

Quy ước làm phẳng: với mỗi mức recall, lấy precision lớn nhất ở recall bằng hoặc cao hơn. Vì thế đoạn từ không phẩy năm tới không phẩy bảy lăm dùng không phẩy bảy lăm, chứ không phải không phẩy sáu bảy.

Diện tích dưới đường ấy gọi là AP: không phẩy hai lăm nhân một, cộng không phẩy hai lăm nhân một, cộng không phẩy hai lăm nhân không phẩy bảy lăm, bằng không phẩy sáu tám bảy lăm. Đây là cách tính đơn giản; bộ dữ liệu COCO nội suy tại một trăm lẻ một điểm recall, nhưng ý tưởng giống hệt. Mỗi lớp có AP riêng. Lấy trung bình qua các lớp ta được mAP.

Với người không phẩy sáu chín, xe đạp không phẩy năm lăm, ô tô không phẩy tám, mAP bằng hai phẩy không bốn chia ba, tức không phẩy sáu tám. Trong ví dụ này xe đạp thấp nhất. Nếu số thật của robot cũng thế thì khớp với dòng đỏ thứ hai. Nhưng đó là việc phải đo, chứ chưa phải kết luận.

Còn một chi tiết. AP năm mươi tính một hộp là đúng khi IoU từ không phẩy năm. AP bảy mươi lăm đòi hộp khít hơn, từ không phẩy bảy lăm. Bộ dữ liệu COCO lấy trung bình của mười ngưỡng từ không phẩy năm đến không phẩy chín lăm.

Nếu AP năm mươi cao mà AP bảy mươi lăm thấp, robot vẫn tránh được vật, nhưng hộp lệch, chưa đủ chính xác để sau này ước lượng khoảng cách. Bạn thử đoán. Ta hạ ngưỡng điểm của lớp người đi bộ từ không phẩy năm xuống không phẩy hai, tức giữ cả những hộp mạng chưa chắc chắn lắm. Precision và recall thay đổi thế nào?

Dừng lại nhé. Đáp án là A. Giữ thêm nhiều hộp thì bỏ sót ít hơn, nên recall tăng. Nhưng cũng thêm hộp ma, nên precision giảm.

Em hiểu rồi chị ơi.

Dòng thứ hai: mạng thấy xe đạp, nhưng điểm không phẩy ba mốt nên bị lọc. Hạ ngưỡng cho xe đạp thì cứu được. Còn dòng thứ nhất, cái bóng được tới không phẩy tám mươi mốt, ngưỡng nào hợp lý cũng không loại được nó. Đúng.

Hộp ma làm robot khựng, nhưng bỏ sót xe đạp thì có thể va chạm, nên với người và xe đạp mình ưu tiên recall, hạ ngưỡng. Nhưng đừng hạ bừa, vì vỉa hè đông thì mỗi hộp ma là một lần khựng. Ngưỡng là quyết định theo chi phí của hai loại lỗi. Còn cái bóng điểm cao thì không thể chữa bằng ngưỡng.

Mô hình học nhầm bóng cột đèn thành người, ta phải cho nó xem thật nhiều bóng được gán nhãn là không phải người. Chuyện ấy của dữ liệu. Dạ.

Em ghi vào phiếu: chọn ngưỡng theo chi phí, đo AP theo từng lớp trên chính nhật ký chạy thử, và chuyển dòng bóng cột đèn sang chuyện dữ liệu. Chặng ba xong. Từ giờ, thước đo của Minh là precision, recall, AP và mAP. Nhưng hộp chữ nhật vẫn chưa nói được hình dạng của vùng đi được.

Muốn thế, ta phải xuống từng điểm ảnh.

---

## 5. 5. Từng pixel: segmentation
**File:** 07_5. Từng pixel: segmentation.mp4 | **Duration:** PT3M53S

Chặng bốn: từng điểm ảnh. Semantic segmentation gán một lớp cho mỗi điểm ảnh. Vỉa hè một màu, đường một màu, người một màu. Với mỗi điểm ảnh, mạng cho điểm cho từng lớp.

Nếu ba điểm là ba phẩy một, không phẩy hai, và âm một cho đường, vỉa hè và người,

thì lấy lớp có điểm lớn nhất: đường. Với ảnh sáu trăm bốn mươi nhân bốn trăm tám mươi đi vào mạng segmentation, có hơn ba trăm nghìn nhãn cần dự đoán cho mỗi ảnh. Ở chặng hai, detector đệm thêm ảnh thành hình vuông; ở đây ta giữ cỡ bốn ba cho đơn giản. Mỗi điểm ảnh là một bài phân loại như ở chặng một.

Dùng softmax và cross-entropy, rồi lấy trung bình trên toàn bộ ba trăm nghìn điểm ảnh. Có ba kiểu segmentation.

Semantic: hai người đứng sát được tô cùng một màu, không biết đâu là người nào. Đầu ra là một bảng nhãn cho cả ảnh, hợp để tìm vùng đi được.

Instance segmentation: mỗi người, mỗi gói hàng một mặt nạ riêng, hợp để đếm và tách từng vật.

Panoptic segmentation gộp cả hai: mỗi điểm ảnh có lớp và, nếu là vật đếm được, thêm một mã định danh. Chữ nghề gọi vật đếm được như người, xe là things, và vùng nền như đường, trời là stuff. Làm sao mạng cho ra nhãn ở từng điểm ảnh, trong khi backbone ở Buổi hai càng sâu thì ảnh càng nhỏ?

Cách làm: nửa đầu mã hoá, giảm độ phân giải để lấy ngữ cảnh rộng, như backbone.

Nửa sau giải mã: phóng to gấp đôi bằng nội suy, rồi tích chập, lặp lại cho tới khi về đúng cỡ ảnh.

Có một mẹo để giữ biên sắc nét: kết nối tắt. Feature map ở nhánh mã hoá được ghép kênh vào feature map cùng cỡ ở nhánh giải mã. Khác khối dư ở Buổi hai, ở đây ta ghép chứ không cộng. Hình dạng chữ U cho kiến trúc cái tên U-Net.

Thước đo cho segmentation là IoU tính trên điểm ảnh,

cho từng lớp: đúng chia cho đúng, cộng thừa, cộng thiếu. Bảng rút gọn, chỉ ba lớp, cộng dồn trên cả tập kiểm thử chứ không phải một ảnh, tính bằng nghìn điểm ảnh. Lớp đường được không phẩy bảy mươi lăm. Vỉa hè không phẩy sáu mươi bảy.

Lớp người chỉ được không phẩy ba mươi. Trung bình các lớp, ta có mIoU khoảng không phẩy năm mươi bảy.

Lưu ý: mIoU trung bình đều theo lớp, nên lớp người chỉ được không phẩy ba mươi kéo con số xuống, dù đó là lớp nguy hiểm nhất. Và ngược lại, một con số trung bình đẹp có thể che một lớp yếu. Câu hỏi cho bạn. Robot cần vùng vỉa hè đi được, tách từng người trong đám đông, và hình dạng riêng của gói hàng.

Chọn loại segmentation cho từng việc. Dừng lại vài giây. Đáp án là A. Vùng đi được là một vùng liên tục, không cần tách từng mảnh vỉa hè, nên semantic.

Còn tách từng người và hình dạng gói hàng cần phân biệt từng thực thể, nên instance. Phương án C sai vì semantic segmentation gộp mọi người thành một vùng, mất ranh giới giữa hai người đứng sát nhau.

Thực thể khác ngữ nghĩa ở chỗ này: hai người đứng sát nhau, mỗi người có mặt nạ riêng. Có ba họ phổ biến.

Mask R-CNN, hai giai đoạn: tìm hộp trước, rồi với mỗi hộp dự đoán một mặt nạ hai mươi tám nhân hai mươi tám, phóng về cỡ hộp.

YOLO-seg, một giai đoạn: ghép mặt nạ từ vài mẫu dùng chung, nhanh nhưng biên thô hơn.

Và SAM, năm hai nghìn không trăm hai mươi ba: bạn chỉ vào một điểm hoặc vẽ một hộp, gọi là prompt, nó trả về mặt nạ.

Một lưu ý: tâm của mặt nạ chỉ là trung bình toạ độ điểm ảnh. Muốn có mét, ta phải chờ hiệu chỉnh camera và ba chiều ở Buổi 06 và Buổi 07. Chặng bốn xong.

---

## 6. 6. Keypoint detection và pose
**File:** 08_6. Keypoint detection và pose.mp4 | **Duration:** PT3M54S

Chặng năm: keypoint detection và tư thế người, còn gọi là pose estimator.

Một keypoint, hay điểm mốc, là điểm có nghĩa trên người hay vật: cổ tay, khuỷu, gối, hay góc của gói hàng.

Mỗi keypoint gồm ba số: toạ độ ngang, toạ độ dọc, và cờ nhìn thấy v. V bằng không là chưa gán nhãn, một là bị che, hai là nhìn rõ. Bộ dữ liệu COCO dùng mười bảy điểm cho một người. Tư thế hai chiều chính là mười bảy điểm ấy của một người, khác với tư thế của robot ở Buổi 06.

Từ vai, hông và cổ tay, robot suy ra hướng đi và cử chỉ của người đi bộ. Làm sao mạng dự đoán một điểm? Không dự đoán trực tiếp hai số, mà dự đoán cả một bản đồ nhiệt.

Nhãn của keypoint là một đồ thị hình chuông: cao nhất bằng một ở đúng vị trí thật, giảm dần ra xa, với độ rộng xích-ma bằng một ô. Mỗi keypoint có một bản đồ nhiệt riêng. Mạng dự đoán mười bảy bản đồ, học bằng sai số bình phương trung bình như ở Buổi 01. Khi suy luận, vị trí keypoint là ô có giá trị lớn nhất.

Ví dụ: bản đồ nhiệt cao sáu mươi bốn, rộng bốn mươi tám, bước nhảy bốn. Đỉnh ở cột ba mươi, hàng hai mươi, nhân bốn thành một trăm hai mươi và tám mươi điểm ảnh trong ảnh cắt theo hộp quanh người. Khi có nhiều người, có hai cách.

Cách thứ nhất, từ trên xuống: tìm người bằng detector ở chặng hai, rồi chạy bộ pose estimator trên từng hộp. Chính xác khi ít người.

Cách thứ hai, từ dưới lên: mạng chạy đúng một lần, tìm mọi keypoint trong ảnh, rồi ghép các điểm thành từng người. Thời gian ít phụ thuộc vào số người. Vỉa hè đông thì cách thứ hai có lợi. Với hộp ta có IoU.

Với tư thế, thước tương ứng là OKS.

Mỗi keypoint được chấm theo sai lệch d của nó: sai lệch càng lớn thì điểm càng thấp, theo hàm mũ. Sai lệch được chia cho cỡ người, nên người to cho phép sai nhiều điểm ảnh hơn người nhỏ. Ví dụ diện tích người mười nghìn điểm ảnh vuông, hằng số k bằng không phẩy một. Ba điểm lệch năm, mười và hai mươi điểm ảnh cho ba điểm số không phẩy tám tám, không phẩy sáu mốt, và không phẩy mười bốn.

Trung bình ba điểm là khoảng không phẩy năm mươi bốn.

OKS thay cho IoU khi tính AP của tư thế: một tư thế đúng nếu OKS từ không phẩy năm. Câu hỏi cuối của phần này. Robot cần biết người đi bộ có giơ tay ra hiệu dừng hay không. Đầu ra hai chiều nào trả lời trực tiếp nhất?

Dừng lại nhé. Đáp án là C. Trong ảnh, trục dọc hướng xuống, nên cổ tay có y nhỏ hơn vai nghĩa là cổ tay cao hơn vai, tức tay giơ lên. Hộp chỉ cho vị trí và cỡ.

Mặt nạ vỉa hè không phân biệt chi tiết cơ thể. Nhãn cả ảnh không có vị trí. Điều kiện là người đủ lớn trong ảnh để cổ tay nhìn rõ. Em để ý một điều.

Keypoint không chỉ dành cho người. Tay cầm của gói hàng, bốn góc của gói hàng, cũng là những điểm có nghĩa, ta định nghĩa chúng như một bộ keypoint riêng. Đúng.

Chỉ cần đổi danh sách điểm: mười bảy điểm cho người thành năm điểm cho gói hàng, còn lại giữ nguyên, heatmap, hàm mất mát, cách giải mã. Ta còn phải định nghĩa hằng số k cho thước đo, và bốn góc gói hàng có tính đối xứng cần xử lý riêng. Nhưng cái khó thật nằm ở chuyện gán nhãn đủ nhiều gói hàng ở đủ nhiều góc nhìn. Lại một mảnh dẫn về dữ liệu.

Muốn mô hình tìm được tay cầm, ai đó phải gán nhãn tay cầm trên hàng nghìn ảnh. Chặng năm xong. Từ nhãn cho cả ảnh, hộp, mặt nạ, tới keypoint, mỗi tầng cho robot một lớp hiểu biết chi tiết hơn, và đòi hỏi nhãn tốn kém hơn.

---

## 7. 7. Ngân sách 33 ms
**File:** 09_7. Ngân sách 33 ms.mp4 | **Duration:** PT2M7S

Chặng sáu, chặng cuối. Camera đưa ảnh ba mươi lần mỗi giây, nên bộ nhận thức có đúng một phần ba mươi giây, tức ba mươi ba phẩy ba mili giây, cho mỗi khung hình.

Nếu Minh chạy ba model riêng: object detection mười lăm, segmentation mười hai, pose estimator tám, tổng ba mươi lăm mili giây. Vượt ngân sách, robot mất khung. Nhưng cả ba đầu ra đều cần đặc trưng ảnh.

Dùng chung một backbone, mất mười mili giây, rồi ba head nhỏ cộng lại bảy: tất cả mười bảy mili giây, còn dư gần một nửa ngân sách. Mỗi model riêng thì có backbone riêng, nhỏ hơn; dùng chung thì backbone lớn hơn nhưng chỉ trả tiền một lần. Vì sao quan trọng? Ở một phẩy năm mét mỗi giây, trong ba mươi ba mili giây robot đi thêm năm xăng-ti-mét mà chưa có kết quả mới.

Năm xăng-ti-mét ấy bằng khoảng một phần mười lăm quãng dừng bảy mươi lăm xăng-ti-mét. Lưu ý, ba mươi ba phẩy ba mili giây là chu kỳ của ảnh, còn độ trễ từ lúc chụp tới lúc quyết định còn dài hơn. Các con số thời gian ở đây chỉ là giả định cho GPU nhúng, nên Minh sẽ phải đo trên robot thật.

Cách làm gọn là học đa nhiệm: một backbone dùng chung, nhiều đầu ra nhỏ gắn lên. Backbone là khối đắt nhất, khoảng mười mili giây trong ví dụ này, còn ba head cộng lại bảy. Head segmentation nặng hơn vì phải giải mã về cỡ ảnh. Lúc huấn luyện, ta cộng các hàm mất mát của từng head, mỗi cái nhân một trọng số.

Đặc trưng ảnh học ra phục vụ cả ba việc, thường có lợi, nhưng các việc cũng có thể kéo nhau, nên phải cân trọng số cẩn thận. Còn pose từ trên xuống thì tốn thời gian theo số người, nên đông người thì ngân sách này phải tính lại. Nhưng đừng quên các khối ngoài mạng. Thu ảnh, thu nhỏ và đệm ảnh, rồi hậu xử lý như NMS, đều ăn vào cùng ba mươi ba phẩy ba mili giây.

Vì vậy Minh sẽ đo cả chuỗi, trên chính phần cứng của robot, chứ không tin con số trên giấy. Ba ô trong phiếu đã có đủ.

Còn một việc: ghép lại thành một bản báo cáo mà người ngoài nhóm cũng đọc được. Sáu chặng đã đi hết. Đến lúc Minh nhìn lại khung hình số không bảy ba mốt, lớp này chồng lên lớp kia.

---

## 8. 8. Báo cáo thứ Sáu
**File:** 10_8. Báo cáo thứ Sáu.mp4 | **Duration:** PT4M31S

Thứ Sáu. Khung hình số không bảy ba mốt đã được giải mã từng lớp.

Một: một nhãn cho cả ảnh, không có vị trí.

Hai: hộp, lớp và điểm; IoU để so hộp; anchor hoặc truy vấn để dự đoán; NMS hoặc ghép một–một để bỏ hộp trùng.

Ba: precision, recall, AP, mAP để chấm điểm.

Bốn: mỗi điểm ảnh một nhãn, đo bằng mIoU.

Năm: mười bảy keypoint trên người, đo bằng OKS.

Sáu: dùng chung backbone để cả bộ chạy kịp một phần ba mươi giây. Bây giờ trở lại câu hỏi đầu buổi.

Đếm người: object detection, đếm hộp.

Vùng đi được: semantic segmentation, vì đó là vùng điểm ảnh chứ không phải hộp.

Tay cầm gói hàng: keypoint detection, định nghĩa như một keypoint tuỳ chỉnh. Đáp án là A. Phương án D sai, vì hộp không cho hình dạng vùng đi được.

Lưu ý: các con số trong phiếu như precision không phẩy bảy lăm, mIoU không phẩy năm bảy là số của ví dụ trong bài để học cách tính; số thật của robot, Minh sẽ đo trên nhật ký chạy thử.

Chị ơi, ô một: robot cần object detection cho người và xe đạp, semantic segmentation cho vùng đi được, và keypoint detection cho cử chỉ giơ tay hay tay cầm gói hàng. Ô hai. Dòng thứ nhất là hộp ma của cái bóng cột đèn, điểm cao tới không phẩy tám mốt, nên ngưỡng không cứu được, cần thêm dữ liệu. Dòng thứ hai là xe đạp điểm không phẩy ba mốt, thấp hơn ngưỡng.

Có thể là vì xe đạp ở xa chỉ chiếm ít ô lưới, nên tín hiệu yếu; em sẽ kiểm tra bằng cách đo điểm theo khoảng cách. Em đề xuất hạ ngưỡng cho xe đạp theo chi phí lỗi, rồi đo AP theo từng lớp, cả AP năm mươi lẫn AP bảy mươi lăm, trên chính nhật ký chạy thử. Các số như không phẩy năm lăm trong bài là số ví dụ, chưa phải số của robot mình.

Ô ba: dùng chung backbone, mười bảy trên ba mươi ba phẩy ba mili giây. Số này là giả định, nên em sẽ đo cả chuỗi trên robot thật trước khi chốt. Rất tốt, có số đàng hoàng.

Nhưng em thử nói thật: nếu tuần sau chỉnh ngưỡng, robot có hết lỗi không? Dạ… chưa chắc. Chỉnh ngưỡng chỉ chia lại giữa hai kiểu lỗi. Còn những tình huống mô hình chưa từng thấy đủ, như cái bóng, tối, ngược sáng, trẻ em nhỏ trong ảnh, vũng nước phản chiếu, thì nó không tự biết.

Đúng. Nên câu hỏi tiếp theo không phải là sửa mô hình, mà là sửa dữ liệu. Đó là câu hỏi Minh mang sang tuần sau. Robot đã biết cái gì và ở đâu trong ảnh.

Nhưng một mô hình chỉ giỏi bằng dữ liệu nó đã học. Bóng cột đèn, hộp ma với điểm cao. Ban đêm hay ngược sáng, recall giảm. Trẻ em, nhỏ trong ảnh, hộp bị bỏ sót.

Mưa và vũng nước phản chiếu, hộp ma. Đây là lỗi của dữ liệu chứ không chỉ của kiến trúc. Buổi 04, ta sửa dữ liệu chứ không chỉ sửa mô hình. Và nhớ rằng mọi hộp hôm nay tính bằng điểm ảnh.

Muốn có mét, ta chờ Buổi 06 và Buổi 07. Ba câu hỏi về nhà cho bạn.

Một: hộp A từ không đến tám mươi theo chiều ngang, hộp B từ hai mươi đến một trăm, cả hai cao một trăm. IoU bằng bao nhiêu?

Hai: tám vật thật, mười dự đoán, sáu đúng, bốn hộp ma. Precision và recall bằng bao nhiêu?

Ba: robot thêm việc nhận diện biển báo. Chọn đầu ra hai chiều phù hợp và giải thích vì sao.

Đáp án câu một: phần giao sáu nghìn, phần hợp tám nghìn cộng tám nghìn trừ sáu nghìn là mười nghìn, IoU bằng không phẩy sáu.

Câu hai: precision sáu chia mười, không phẩy sáu; recall sáu chia tám, không phẩy bảy lăm. Câu ba không có đáp án duy nhất; một đáp án mẫu là phát hiện hộp biển báo rồi phân loại loại biển trong hộp, nhưng lưu ý biển ở xa rất nhỏ. Miễn là bạn lập luận từ việc robot cần biết gì, ở đâu, và hình dạng hay chỉ vị trí.

Để đọc thêm, hãy xem các bài gốc: Faster R-CNN, YOLO, DETR, Mask R-CNN và SAM, cùng phần đánh giá của bộ dữ liệu COCO. Còn Minh, từ hôm đó đọc nhật ký chạy thử bằng một con mắt khác.

Hai dòng đỏ không còn là bí ẩn: một bên là hộp ma điểm cao cần dữ liệu, một bên là vật điểm thấp cần ngưỡng và thước đo. Hẹn gặp bạn ở Buổi 04.

---