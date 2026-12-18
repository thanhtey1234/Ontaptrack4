# Day 17: Neural Network Architectures

 > Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception
> Buổi: CS02 · Thứ 3 01/12/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (crawl transcript video để học với NotebookLM)

## Mục lục

- 1. Tấm ảnh từ ngã tư
- 2. Ảnh là con số
- 3. Bộ lọc trượt
- 4. Nhìn rộng, xếp sâu
- 5. Nhớ theo thời gian
- 6. Chú ý
- 7. Chọn kiến trúc
- 8. Báo cáo thứ Sáu

Slide: 0 Pages. Lab: 0 questions. Nội dung chính là 8 video.

---

## 1. 1. Tấm ảnh từ ngã tư
**File:** 03_1. Tấm ảnh từ ngã tư.mp4 | **Duration:** PT2M35S

Chủ nhật, chín giờ tối. Minh chạy xe máy về nhà, còn cách ngõ đúng hai mươi mét. Đường vắng, Minh đi tắt vào làn ngược chiều. Minh không để ý một chiếc camera nhỏ trên cột đèn.

Nó đã nhìn thấy tất cả. Sáng thứ Hai. Minh vừa chuyển sang nhóm robot giao hàng trong khuôn viên trường. Điện thoại rung lên.

Một thông báo phạt nguội.

Trong ảnh là chiếc xe đỏ của Minh, biển số rõ từng chữ, kèm dòng: đi ngược chiều. Ơ, hai mươi mét thôi mà. Mà khoan, lúc đó trời tối, không có ai đứng đấy cả. Ai đã đọc biển số xe mình?

Đầu tiên, máy phải nhìn một bức ảnh, biết đâu là chiếc xe, rồi đọc được biển số. Nhưng một bức ảnh đứng yên thì đâu biết xe đi chiều nào. Máy phải xem nhiều khung hình theo thứ tự.

Còn nếu cán bộ gõ: tìm xe máy đỏ đi ngược chiều tối qua, thì máy phải hiểu được câu chữ nữa. Ba câu hỏi là ba loại dữ liệu mà mọi hệ thống AI nhìn thế giới

đều phải nhận: ảnh, chuỗi thời gian, và ngôn ngữ. Phạt nguội à em? Đừng buồn. Chiếc camera ấy làm đúng những việc mà robot nhà mình cũng phải làm đấy.

Robot nhận ảnh từ camera trước, ba mươi khung mỗi giây. Nhận chuỗi số từ cảm biến quán tính, để biết bánh có trượt trên vỉa hè ướt không.

Và nhận câu lệnh: lấy gói hàng màu đỏ. Ba loại dữ liệu, giống hệt camera ngã tư. Vậy dùng chung một kiểu mạng được không chị? Đó chính là câu hỏi của tuần này.

Thứ Sáu nhóm chọn kiến trúc.

Em trả lời đủ ba câu em vừa tự hỏi: camera nhận ra xe em thế nào, biết đi ngược chiều thế nào, và tìm bằng câu chữ thế nào. Rồi đề xuất kiến trúc cho ba luồng dữ liệu của robot. Nhớ là phải có con số. Dạ, em nhận ạ.

Minh biến ba câu hỏi thành một bản đồ sáu chặng. Ba chặng đầu dành cho ảnh, phần nặng nhất của hôm nay.

Một: ảnh trong máy chỉ là một bảng số.

Hai: bộ lọc trượt, hay phép tích chập.

Ba: nhìn rộng dần và xếp mạng thật sâu.

Bốn: mạng có trí nhớ cho chuỗi thời gian.

Năm: cơ chế chú ý, hay attention, cho ngôn ngữ.

Sáu: chọn kiến trúc nào cho robot, trong ba mươi ba mili giây. Cách để mạng học, tức hàm mất mát, lan truyền ngược và Adam, Minh đã có từ Buổi 01.

Hôm nay, Buổi 02, ta học hình dạng của mạng: kiến trúc. Nhưng Buổi 01 chỉ dạy mạng MLP, nối mọi đầu vào với mọi nơ-ron. Đem nó nhìn ảnh thì sao nhỉ? Thử xem.

---

## 2. 2. Ảnh là con số
**File:** 04_2. Ảnh là con số.mp4 | **Duration:** PT2M12S

Chặng một. Với máy tính, khung hình số bốn một hai không phải là một bức ảnh. Phóng thật to vào biển số, ta thấy những ô vuông nhỏ gọi là điểm ảnh, hay pixel. Mỗi ô chỉ là con số độ sáng, từ không là đen, tới hai trăm năm mươi lăm là trắng.

Ảnh màu có ba lớp số như vậy, cho đỏ, xanh lá và xanh dương. Mỗi lớp gọi là một kênh. Camera chụp mười hai tám mươi nhân bảy hai mươi điểm ảnh, ba mươi khung mỗi giây. Để chạy kịp, mạng nhận ảnh thu nhỏ còn sáu trăm bốn mươi nhân bốn trăm tám mươi.

Vậy một khung là chín trăm hai mươi mốt nghìn sáu trăm con số. Thử dùng đúng mạng MLP của Buổi 01. Đầu tiên ta duỗi bảng số thành một cột dài, rồi nối với một nghìn nơ-ron ở lớp đầu. Mỗi đầu vào nối với mọi nơ-ron.

Vậy là chín trăm hai mươi mốt nghìn nhân một nghìn: gần một tỉ trọng số.

Mỗi trọng số bốn byte: chỉ riêng lớp đầu đã nặng ba phẩy bảy gigabyte. Nhiều trọng số mà dữ liệu có hạn thì mạng dễ quá khớp, như Buổi 01 đã cảnh báo. Vấn đề không chỉ là nặng. Hãy nhìn chữ tám trên biển số.

Nếu chiếc xe đứng lệch sang phải, chữ tám xuất hiện ở chỗ khác trong ảnh. Với MLP, mỗi vị trí điểm ảnh có bộ trọng số riêng. Chữ tám bên trái và chữ tám bên phải là hai thứ phải học riêng. Trong khi ảnh có hai tính chất rất tự nhiên.

Một: tính cục bộ. Để nhận ra một nét chữ, chỉ cần nhìn một vùng nhỏ quanh nó, không cần nhìn cả bức ảnh.

Hai: một mẫu có ý nghĩa ở mọi chỗ. Cách nhận ra chữ tám bên trái cũng dùng được cho chữ tám bên phải. Ta gọi là dùng chung trọng số.

Trước khi sang chặng hai, bạn thử đoán: lớp mạng cho ảnh nên được thiết kế thế nào? Dừng lại vài giây nhé.

Đáp án là B: một bộ trọng số nhỏ, chỉ nhìn vùng nhỏ, và dùng lại ở mọi vị trí. Đó chính là ý tưởng của phép tích chập, trái tim của mạng CNN. Chặng một xong. Khung hình số bốn một hai giờ là chín trăm hai mươi mốt nghìn sáu trăm con số.

Giờ ta cần một cách đọc chúng thông minh hơn.

---

## 3. 3. Bộ lọc trượt
**File:** 05_3. Bộ lọc trượt.mp4 | **Duration:** PT6M20S

Chặng hai, sáng thứ Ba.

Minh tìm hiểu cách mạng CNN đọc ảnh: bằng một chiếc kính lúp nhỏ. Chiếc kính lúp ấy là một bộ lọc ba nhân ba, gồm chín trọng số. Đặt nó lên một cửa sổ ba nhân ba của ảnh, nhân từng ô với nhau rồi cộng lại, ta được đúng một con số. Rồi trượt bộ lọc sang một ô, làm lại.

Trượt hết mọi vị trí, ta có một bảng số mới. Phép nhân cộng trượt khắp ảnh này gọi là tích chập.

Mỗi ô đầu ra chỉ nhìn một vùng nhỏ: tính cục bộ.

Chín trọng số dùng lại ở mọi vị trí: dùng chung trọng số. Hai điều MLP bỏ phí, tích chập lấy lại cả hai. Làm thử với số thật.

Đây là một ảnh nhỏ năm nhân năm: ba cột bên trái sáng, giá trị chín; hai cột bên phải tối, giá trị không. Bộ lọc của ta có cột trái là một, cột giữa là không, cột phải là âm một.

Nói cách khác: nó lấy bên trái trừ bên phải. Đặt cửa sổ ở góc trên bên trái.

Cả ba cột đều sáng: cột trái cộng được hai mươi bảy, cột phải cũng hai mươi bảy. Trừ nhau ra không. Vùng phẳng, không có gì. Giờ đặt cửa sổ ở giữa.

Cột trái vẫn là chín cộng chín cộng chín, bằng hai mươi bảy.

Nhưng cột phải nằm trong vùng tối: không cộng không cộng không.

Kết quả: hai mươi bảy. Điền hết, mọi hàng đều là không, hai mươi bảy, hai mươi bảy. Số lớn xuất hiện đúng chỗ ảnh chuyển từ sáng sang tối. Bộ lọc này là một máy dò cạnh dọc.

Đến lượt bạn.

Đây là ảnh ngược lại: hai cột trái tối, ba cột phải sáng. Dùng đúng bộ lọc cũ, hãy tính ô hàng không, cột một. Cửa sổ phủ cột một, hai và ba. Bấm dừng video, lấy giấy ra tính nhé.

Cột trái của cửa sổ là cột một, tối, cộng được không. Cột phải là cột ba, sáng, cộng được hai mươi bảy. Không trừ hai mươi bảy bằng âm hai mươi bảy. Độ lớn vẫn là hai mươi bảy, vì vẫn có cạnh.

Còn dấu âm cho biết chiều của cạnh: lần này là từ tối sang sáng. Giờ chạy bộ lọc cạnh dọc trên chính khung hình số bốn một hai.

Kết quả: những nét đứng của chữ số trên biển sáng rực lên.

Xoay bộ lọc nằm ngang, ta có máy dò cạnh ngang: mép trên và mép dưới của tấm biển hiện ra. Còn nếu cả chín ô đều là một phần chín, bộ lọc chỉ lấy trung bình, làm mờ ảnh và xoá bớt nhiễu của camera ban đêm. Mỗi bộ lọc dò một kiểu mẫu. Một lớp tích chập thật dùng nhiều bộ lọc cùng lúc, và mỗi bộ lọc cho ra một bản đồ, gọi là một kênh của bản đồ đặc trưng.

Ba ảnh này được tạo bằng đúng phép tính vừa học, chỉ vài dòng numpy.

Hàm này chỉ có hai vòng lặp qua chín ô của bộ lọc: lấy một lát ảnh, nhân với trọng số, rồi cộng dồn, đúng như ta vừa làm bằng tay trên lưới năm nhân năm.

Viết thành công thức: ô đầu ra ở vị trí i, j bằng tổng các tích của trọng số bộ lọc với vùng ảnh tương ứng, với u, v chạy khắp chín ô của bộ lọc, cộng thêm một hệ số tự do b. Đầu ra lớn bao nhiêu? Ở ví dụ vừa rồi, trên mỗi hàng, cửa sổ ba ô chỉ đặt được ba vị trí trong năm ô, nên đầu ra là ba nhân ba.

Công thức tổng quát: lấy cỡ ảnh H, cộng hai lần độ đệm p, trừ cỡ bộ lọc k, chia cho bước trượt s, rồi cộng một.

Thử lại: năm cộng không, trừ ba, chia một, cộng một: đúng bằng ba. Muốn giữ nguyên kích thước, ta đệm thêm một vòng số không quanh ảnh, tức p bằng một.

Năm cộng hai, trừ ba, cộng một: bằng năm. Cửa sổ giờ đặt được năm vị trí. Còn nếu cho cửa sổ nhảy hai ô một lần,

tức bước trượt s bằng hai: bốn chia hai, cộng một, bằng ba. Đầu ra nhỏ đi gần một nửa. Với ảnh thật cao bốn trăm tám mươi, bộ lọc ba,

đệm một: bước trượt một cho bốn trăm tám mươi, bước trượt hai cho hai trăm bốn mươi. Đệm để giữ kích thước, bước trượt để thu nhỏ.

Ảnh thật có ba kênh màu, nên mỗi bộ lọc cũng có chiều sâu ba: ba nhân ba nhân ba, là hai mươi bảy trọng số, cộng một hệ số tự do. Hai mươi tám tham số. Ví dụ một lớp đầu kiểu mạng VGG dùng sáu mươi tư bộ lọc như vậy.

Sáu mươi tư nhân hai mươi tám: một nghìn bảy trăm chín mươi hai tham số. So với gần một tỉ trọng số của MLP, ít hơn khoảng năm trăm nghìn lần.

Công thức chung: số kênh ra nhân với, số kênh vào nhân k bình phương, cộng một. Và điều tuyệt vời là con số này không phụ thuộc cỡ ảnh. Ảnh nhỏ hay ảnh 4K, lớp này vẫn chỉ có một nghìn bảy trăm chín mươi hai tham số.

Nhưng cẩn thận: ít tham số không có nghĩa là ít phép tính. Bộ lọc phải trượt qua ba trăm nghìn vị trí, nên lớp này vẫn cần khoảng năm phẩy ba trăm triệu phép nhân cộng. Chi phí tính toán, ta sẽ đo ở chặng sáu.

Câu hỏi: một lớp tích chập có ba kênh vào, mười sáu bộ lọc cỡ năm nhân năm, có hệ số tự do. Lớp này có bao nhiêu tham số? Bấm dừng nếu cần thêm thời gian. Đáp án là A, một nghìn hai trăm mười sáu.

Mỗi bộ lọc có ba nhân hai mươi lăm là bảy mươi lăm trọng số, cộng một bằng bảy mươi sáu; nhân mười sáu bộ lọc. Nếu bạn chọn B là quên hệ số tự do; C là quên ba kênh vào.

Câu hỏi tiếp theo của Minh: ai chọn những con số trong bộ lọc? Bộ lọc dò cạnh vừa rồi là do người viết tay. Trong mạng CNN, chín con số ấy chính là trọng số.

Mạng tự học chúng bằng đúng vòng lặp của Buổi 01: dự đoán, tính hàm mất mát, lan truyền ngược, rồi cập nhật bằng Adam. Sau khi học trên hàng triệu ảnh, các bộ lọc ở lớp đầu tự trở thành máy dò cạnh theo đủ mọi hướng, và máy dò đốm màu. Không ai phải viết tay chúng. Vậy là lớp đầu thấy được nét chữ.

Nhưng một bộ lọc ba nhân ba chỉ thấy chín điểm ảnh. Làm sao nó nhận ra cả một tấm biển số, hay cả chiếc xe?

---

## 4. 4. Nhìn rộng, xếp sâu
**File:** 06_4. Nhìn rộng, xếp sâu.mp4 | **Duration:** PT5M23S

Chặng ba. Để nhìn được vùng rộng hơn, cách đầu tiên là thu nhỏ bản đồ đặc trưng, mà vẫn giữ lại điều quan trọng. Đây là một bản đồ bốn nhân bốn. Chia nó thành bốn ô hai nhân hai, rồi trong mỗi ô chỉ giữ lại số lớn nhất.

Ô trên trái giữ sáu, ô trên phải giữ năm, hai ô dưới giữ bảy và tám. Bốn nhân bốn thành hai nhân hai. Phép này gọi là gộp cực đại, hay max pooling. Nó không có tham số nào phải học.

Nếu nét chữ dịch đi một điểm ảnh nhưng vẫn nằm trong cửa sổ, đầu ra không đổi. Mạng ổn định hơn với rung lắc nhỏ; dịch qua ranh giới cửa sổ thì vẫn đổi. Đổi lại, ta mất bớt thông tin vị trí chính xác. Hãy nhớ điều này, nó sẽ quay lại cuối chặng.

Hãy theo dõi một nơ-ron ở lớp thứ hai. Nó nối với ba nơ-ron ở lớp một. Mỗi nơ-ron lớp một lại nhìn ba điểm ảnh, nhưng chúng gối lên nhau. Gộp lại, nơ-ron lớp hai nhìn được năm điểm ảnh.

Vùng điểm ảnh ảnh hưởng tới một nơ-ron gọi là trường tiếp nhận. Thêm lớp thứ ba, vùng nhìn mở ra bảy điểm ảnh. Mạng càng sâu, trường tiếp nhận càng rộng, giống như lùi dần ra xa để thấy cả bức tranh. Có một công thức để tính.

Trường tiếp nhận của lớp l, ký hiệu r, bằng của lớp trước, cộng k trừ một, nhân với j. j là khoảng cách giữa hai đầu ra liền kề của lớp trước, tính bằng điểm ảnh. Khi mọi bước trượt bằng một, j luôn bằng một,

nên mỗi lớp chỉ thêm hai: ba, năm, bảy. Giờ cho lớp hai bước trượt bằng hai.

Lớp một: r bằng ba.

Lớp hai: r bằng năm, nhưng các đầu ra của nó giờ cách nhau hai điểm ảnh, tức j bằng hai.

Lớp ba: r bằng năm cộng hai nhân hai, bằng chín, thay vì bảy. Nhờ bước trượt nhân đôi j, các lớp sau mở rộng vùng nhìn nhanh hơn hẳn. Nhưng chín điểm ảnh vẫn quá nhỏ. Tấm biển số trong khung hình rộng khoảng sáu mươi điểm ảnh, chiếc xe còn rộng hơn nhiều.

Muốn thấy cả chiếc xe, ta cần nhiều lớp và nhiều lần bước trượt hai.

Thử nhanh nhé: xếp bốn lớp tích chập ba nhân ba, bước trượt đều bằng một. Nơ-ron ở lớp cuối nhìn vùng rộng bao nhiêu điểm ảnh mỗi cạnh? Đáp án B, chín.

Bước trượt bằng một nên j luôn là một, mỗi lớp chỉ thêm hai: ba, năm, bảy, chín. Khi bước trượt bằng một, vùng nhìn lớn lên rất chậm. Vậy cứ xếp thật nhiều lớp là xong?

Cuối năm 2015, nhóm của Kaiming He thấy một điều lạ: trên tập ảnh nhỏ CIFAR-10, mạng thường năm mươi sáu lớp lại có lỗi huấn luyện cao hơn mạng hai mươi lớp. Không phải quá khớp, mà là học không nổi. Lời giải là khối dư, hay khối residual. Thay vì bắt hai lớp tích chập tạo ra cả đầu ra, ta cộng thêm chính đầu vào qua một đường tắt.

Hai lớp chỉ cần học phần dư, phần cần sửa thêm. Vì sao nó giúp?

Nhìn đạo hàm: có thêm số hạng cộng một. Dù F học được rất ít, gradient vẫn đi thẳng qua đường tắt về các lớp trước. Nhờ vậy, ta xếp được hàng trăm lớp. Hãy nhớ dấu cộng này, ta sẽ gặp lại nó hai lần nữa.

Câu hỏi nhanh: nếu hai lớp tích chập trong khối dư học được F bằng không, khối này làm gì với đầu vào?

Đáp án B: y bằng x, giữ nguyên. Nghĩa là thêm một khối thừa cũng không làm mạng tệ đi, nó chỉ việc học F gần bằng không. Mạng thường thì khó học được việc giữ nguyên đó, nên càng sâu càng tụt. Khối dư sửa cả chuyện này, không chỉ chuyện gradient.

Ghép tích chập, gộp và khối dư lại, ta có một backbone, xương sống trích đặc trưng của ảnh. Nổi tiếng nhất là ResNet-50. Qua mỗi giai đoạn, bản đồ thu nhỏ một nửa mỗi chiều, còn số kênh tăng gấp đôi. Từ ảnh sáu trăm bốn mươi nhân bốn trăm tám mươi, tới giai đoạn cuối chỉ còn hai mươi nhân mười lăm ô, nhưng mỗi ô có hai nghìn không trăm bốn mươi tám kênh.

Càng lên cao, thứ mạng nhận ra càng trừu tượng: tầng thấp thấy cạnh, rồi đến nét cong và góc, rồi chữ số, đèn pha, bánh xe, và ở tầng cuối là cả chiếc xe máy.

Tổng cộng năm mươi lớp: một lớp bảy nhân bảy ở đầu, mười sáu khối dư chia ba, bốn, sáu, ba, mỗi khối ba lớp, và một lớp phân loại ở cuối. Các ô của giai đoạn cuối cách nhau ba mươi hai điểm ảnh. Nhưng vùng mà mỗi ô nhìn thấy, tức trường tiếp nhận,

lớn hơn nhiều: tới hàng trăm điểm ảnh, đủ để bao cả chiếc xe. Vector hai nghìn không trăm bốn mươi tám số của ô ấy mô tả vùng đó trông như thế nào, giống như một embedding của Phase 1. Một xe máy ở xa, rộng chừng hai mươi điểm ảnh, chỉ chiếm vỏn vẹn một ô. Chị ơi, em hiểu rồi.

Camera chạy một backbone như ResNet, ra một bản đồ đặc trưng. Ô nào giống chiếc xe máy thì sáng lên. Đúng rồi. Nhưng đặc trưng chỉ nói vùng đó trông thế nào.

Qua bao nhiêu lần gộp và bước trượt, vị trí chính xác đã bị làm mờ. Nó chưa vẽ được cái khung quanh tấm biển số. Ghi lại câu hỏi đó, buổi sau mình giải. Dạ.

Còn câu thứ hai em tự hỏi hôm thứ Hai: từ một khung hình đứng yên, làm sao biết xe em đi ngược chiều?

---

## 5. 5. Nhớ theo thời gian
**File:** 07_5. Nhớ theo thời gian.mp4 | **Duration:** PT6M17S

Chặng bốn, thứ Tư.

Câu hỏi thứ hai của Minh: một khung hình đứng yên không cho biết chiếc xe đang tiến hay đang lùi. Phải xem nhiều khung theo thứ tự. Camera ba mươi khung mỗi giây, trong hai giây có sáu mươi khung. Lấy vị trí tâm chiếc xe ở mỗi khung, ta có một chuỗi sáu mươi bước.

Chuỗi ấy đi ngược mũi tên chiều đường.

Robot của Minh cũng vậy: cảm biến quán tính, hay IMU, đo sáu kênh, hai trăm lần mỗi giây. Bánh có trượt hay không, phải nhìn cả chuỗi mới biết. Ý nghĩa nằm ở thứ tự. Ta cần một mạng đọc từng bước, và mang theo trí nhớ.

Mạng hồi quy, hay RNN, làm đúng việc đó. Nó có một vector trạng thái ẩn h, đóng vai trí nhớ. Ở mỗi bước, mạng lấy trí nhớ cũ h t trừ một, trộn với đầu vào mới x t, cho qua hàm tanh, ra trí nhớ mới h t.

Điểm quan trọng: cùng một bộ trọng số được dùng ở mọi bước. Giống như bộ lọc dùng chung theo không gian ở chặng hai, RNN dùng chung trọng số theo thời gian. Chuỗi dài bao nhiêu, số tham số vẫn vậy. Nhưng RNN có một điểm yếu.

Thử với số: trọng số đầu vào không phẩy năm, trọng số trí nhớ không phẩy tám. Đầu vào là một xung bằng một ở bước đầu, các bước sau bằng không. Bước một, h bằng tanh của không phẩy năm, khoảng không phẩy bốn sáu. Bước hai còn không phẩy ba lăm.

Rồi không phẩy hai tám, không phẩy hai hai. Khi huấn luyện còn tệ hơn. Gradient lan ngược qua mỗi bước bị nhân với trọng số trí nhớ không phẩy tám, lại nhân thêm đạo hàm của tanh, không lớn hơn một.

Qua hai mươi bước: không phẩy tám mũ hai mươi, chỉ còn khoảng một phần trăm.

Đó là gradient biến mất: mạng gần như không học được điều xảy ra từ hai mươi bước trước, chưa tới một giây với camera.

Câu hỏi nhanh: nếu trọng số trí nhớ là không phẩy chín thay vì không phẩy tám, sau hai mươi bước tín hiệu còn khoảng bao nhiêu? Đáp án B, khoảng không phẩy mười hai. Vẫn mờ dần, chỉ chậm hơn. Mà hệ số này bị khoá vào chính trọng số của mạng.

Cần một cơ chế để mạng tự quyết định giữ lại bao nhiêu. Đó là LSTM. Năm 1997, Hochreiter và Schmidhuber đề xuất mạng LSTM; cổng quên được bổ sung vài năm sau và trở thành chuẩn.

Ý tưởng chính: thêm một đường nhớ riêng, gọi là ô nhớ, chạy thẳng qua các bước như một băng chuyền. Trên băng chuyền có ba cái cổng. Cổng quên quyết định giữ lại bao nhiêu trí nhớ cũ. Cổng vào quyết định ghi thêm bao nhiêu nội dung mới.

Cổng ra quyết định đưa bao nhiêu trí nhớ ra ngoài làm đầu ra. Mỗi cổng là một hàm sigmoid, cho số từ không, đóng hẳn, đến một, mở hết. Và mạng tự học khi nào mở, khi nào đóng. Viết ra thành công thức.

Ba cổng đều tính bằng sigmoid từ cùng một đầu vào: đầu ra cũ ghép với đầu vào mới, nhưng mỗi cổng có bộ trọng số riêng. Nội dung mới đi qua hàm tanh. Rồi ô nhớ mới bằng cổng quên nhân ô nhớ cũ, cộng cổng vào nhân nội dung mới. Phép nhân ở đây là nhân từng phần tử.

Cuối cùng, đầu ra h bằng cổng ra nhân với tanh của ô nhớ. Để ý dấu cộng trên băng chuyền. Nó chính là ý tưởng của khối dư ở chặng ba,

nhưng theo thời gian: trí nhớ cũ được cộng thẳng sang bước sau, không phải đi qua một phép biến đổi. Thử một bước với số. Ô nhớ cũ bằng hai. Cổng quên không phẩy chín, cổng vào không phẩy năm, nội dung mới không phẩy bốn, cổng ra không phẩy tám.

Ô nhớ mới: không phẩy chín nhân hai là một phẩy tám, cộng không phẩy năm nhân không phẩy bốn là không phẩy hai. Tổng bằng hai. Đầu ra h bằng không phẩy tám nhân tanh của hai, khoảng không phẩy bảy bảy. Bí mật nằm ở phép cộng.

Khi lan ngược, gradient qua ô nhớ chỉ nhân với cổng quên. Ở RNN, hệ số ấy bị khoá vào trọng số và hàm tanh. Còn ở LSTM, cổng quên là thứ mạng tự học, và có thể học sát bằng một. Với f bằng không phẩy chín chín, sau hai mươi bước còn tới không phẩy tám hai.

Đến lượt bạn. Giữ nguyên mọi số, chỉ đổi cổng quên thành không phẩy năm. Ô nhớ mới và đầu ra bằng bao nhiêu?

Gợi ý: tanh của một phẩy hai khoảng không phẩy tám ba. Bấm dừng video nhé.

Không phẩy năm nhân hai là một, cộng không phẩy hai: ô nhớ còn một phẩy hai, thấp hơn hẳn lần trước. Đầu ra khoảng không phẩy sáu bảy. Cổng quên mở một nửa thì trí nhớ cũ mất một nửa.

Câu hỏi: tại một bước, cổng quên bằng không và cổng vào cũng bằng không. Ô nhớ lúc này bằng bao nhiêu? Đáp án B, bằng không.

Không giữ gì cũ, không ghi gì mới: trí nhớ bị xoá sạch. Mạng dùng chính cơ chế này khi một chiếc xe rời khỏi khung hình, hay khi robot bắt đầu một đoạn đường mới.

Ghép lại: chuỗi vị trí chiếc xe qua sáu mươi khung đi vào một LSTM đã được huấn luyện trên nhiều đoạn video có gắn nhãn đúng, sai chiều. Trí nhớ trên băng chuyền tích lại hướng đi,

và cuối chuỗi, mạng kết luận: xe đang đi ngược chiều.

Nói thật thà: với một đường thẳng, chỉ cần lấy vị trí cuối trừ vị trí đầu cũng biết hướng.

Mạng có trí nhớ thật sự đáng giá khi hành vi phức tạp hơn: rẽ, dừng lại, rồi quay đầu. Trong hệ thống thật, để có chuỗi vị trí ấy, máy còn phải tìm xe trong từng khung và giữ đúng danh tính của nó qua các khung. Đó là việc của Buổi 03 và Buổi 08. Tốt.

Vậy với IMU của robot, em chọn gì? Dạ, cửa sổ hai giây là bốn trăm bước, sáu kênh. Nhưng dấu hiệu bánh trượt chỉ kéo dài vài chục bước, nên em dùng tích chập một chiều trượt theo thời gian, hoặc một LSTM nhỏ. Cả hai đều nhẹ ạ.

Hay.

Còn câu thứ ba của em: máy hiểu câu chữ thế nào? Mai tìm hiểu tiếp nhé.

---

## 6. 6. Chú ý
**File:** 08_6. Chú ý.mp4 | **Duration:** PT6M7S

Chặng năm, thứ Năm, câu hỏi thứ ba của Minh.

Cán bộ trực gõ: tìm xe máy đỏ. Giả sử mỗi cụm từ là một token.

Để hiểu câu này, chữ đỏ phải biết nó mô tả cái gì: chiếc xe máy, chứ không phải hành động tìm. Cơ chế chú ý làm như sau. Từ đỏ đưa ra một câu hỏi, gọi là query. Mỗi từ trong câu có một chiếc khoá, gọi là key.

So câu hỏi với từng khoá, ta được điểm khớp,

rồi đổi thành trọng số chú ý: xe máy khớp nhất, trọng số không phẩy bảy. Rồi mỗi từ đóng góp nội dung của nó, gọi là value, theo đúng tỉ lệ khớp. Vector mới của từ đỏ giờ mang thông tin về chiếc xe máy. Nghe quen không?

Đây chính là truy hồi trong RAG ở Phase 1. Khác ở chỗ nó mềm, lấy trung bình có trọng số, và do mạng tự học.

Và khác RNN: mỗi từ nhìn thẳng vào mọi từ khác, xa mấy cũng được. Đây là công thức trong bài báo năm 2017 của Vaswani và cộng sự, nền móng của Transformer. Mỗi token là một hàng của ma trận X.

Nhân X với ba ma trận trọng số, ta được ba bản: Q, K và V. Nhân Q với K chuyển vị cho ta điểm khớp của mọi cặp token. Chia cho căn bậc hai của d k, số chiều của key; lát nữa ta sẽ thấy vì sao. Hàm softmax đổi điểm thành trọng số dương, cộng lại bằng một.

Cuối cùng nhân với V để lấy trung bình có trọng số. Khi Q, K, V cùng đến từ một chuỗi, ta gọi là tự chú ý, self-attention.

Và token không nhất thiết là từ: nó có thể là một mảnh ảnh, hay một mẫu cảm biến. Làm thử với số. Ba token, mỗi vector hai chiều.

Để đơn giản, chọn q bằng k: token một là một không, token hai là không một, token ba là một một.

Còn giá trị v của ba token lần lượt là: một không, không hai, và một một. Hãy ghi lại bảng này, lát nữa bạn sẽ cần. Tính cho token một. Tích vô hướng của nó với ba khoá lần lượt là một, không, một.

Chia cho căn hai: không phẩy bảy mốt, không, không phẩy bảy mốt.

Qua softmax: không phẩy bốn, không phẩy hai, không phẩy bốn. Token một chú ý nhiều nhất vào chính nó và token ba, những token giống nó. Đầu ra bằng không phẩy bốn nhân v một, cộng không phẩy hai nhân v hai, cộng không phẩy bốn nhân v ba.

Kết quả: không phẩy tám, không phẩy tám. Đến lượt bạn. Vẫn ba token đó, hãy tính trọng số chú ý và đầu ra cho token hai, với q bằng không một.

Gợi ý: e mũ không phẩy bảy mốt khoảng hai phẩy không ba. Bấm dừng video, cần bao lâu cũng được, và làm theo bốn bước vừa rồi nhé. Tích vô hướng với ba khoá là không, một, một. Chia căn hai được không, không phẩy bảy mốt, không phẩy bảy mốt.

Qua softmax: một chia năm phẩy không sáu, rồi hai phẩy không ba chia năm phẩy không sáu, tức không phẩy hai, không phẩy bốn, không phẩy bốn. Đầu ra bằng không phẩy hai nhân một không, cộng không phẩy bốn nhân không hai, cộng không phẩy bốn nhân một một.

Kết quả: không phẩy sáu, một phẩy hai. Bạn làm đúng chưa? Vì sao phải chia căn bậc hai của d k? Giả sử các thành phần của q và k độc lập, trung bình không, phương sai một.

Khi vector có sáu mươi tư chiều, tích vô hướng là tổng sáu mươi tư số

hạng, nên dao động rất mạnh: độ lệch chuẩn bằng căn sáu mươi tư, tức tám. Softmax của tám, không, âm tám gần như chọn đúng một token, và gradient gần bằng không. Chia cho căn sáu mươi tư, tức là tám, điểm chỉ còn một, không, âm một. Softmax cho không phẩy sáu bảy, không phẩy hai tư,

không phẩy không chín: phân phối mềm, mạng còn học được. Một câu có nhiều kiểu quan hệ. Vì vậy Transformer dùng nhiều đầu chú ý chạy song song. Tám đầu, mỗi đầu có bộ trọng số riêng, chiếu năm trăm mười hai chiều xuống sáu mươi tư.

Ví dụ, một đầu nối đỏ với xe máy, đầu khác nối tìm với xe máy. Thực tế các đầu không gọn gàng như vậy, nhưng mỗi đầu có cơ hội học một kiểu quan hệ. Ghép tám đầu lại, tám nhân sáu mươi tư lại là năm trăm mười hai, rồi chiếu thêm một lần. Giờ ghép thành một khối Transformer.

Vì attention không biết thứ tự, trước hết ta cộng vào mỗi token một vector mã hoá vị trí.

Khối gồm hai tầng: chú ý nhiều đầu để trộn thông tin giữa các token, rồi một mạng hai lớp xử lý riêng từng token. Mỗi tầng có một đường cộng tắt. Đây là lần thứ ba ta gặp dấu cộng ấy, sau khối dư và băng chuyền LSTM. Kèm theo là một bước chuẩn hoá, đưa mỗi token về trung bình không, phương sai một.

Và LLM mà bạn dùng suốt Phase 1? Chính là một chồng khối này, cộng thêm mặt nạ để mỗi từ chỉ nhìn các từ đứng trước. Giờ Minh hiểu được cả chuyện đọc biển số.

Một cách làm phổ biến: cắt tấm biển từ ảnh gốc độ phân giải cao, cho qua CNN thành một dải đặc trưng, mỗi cột là một token. Cơ chế chú ý giúp mỗi ký tự cần đọc nhìn đúng vào nét chữ của nó. Kết quả là chuỗi ký tự hai chín X một, sáu một tám chấm hai chín. Còn câu tìm kiếm của cán bộ trực, xe máy đỏ đi ngược chiều, đi qua một Transformer chữ.

Muốn so nó với đặc trưng ảnh, cần một mô hình được huấn luyện cho cả chữ lẫn ảnh, ta sẽ học ở Buổi 11. Kết hợp với mũi tên đỏ của chặng bốn, chiếc xe của Minh hiện ra. Nhưng trước khi đọc, máy phải cắt đúng tấm biển ra khỏi khung hình. Lại là câu hỏi ở đâu.

Câu hỏi đó vẫn nằm trong sổ của Minh. Vừa rồi, Transformer đọc đặc trưng do CNN rút ra.

Còn một chặng: nếu bỏ hẳn CNN, dùng Transformer cho cả ảnh thì sao?

---

## 7. 7. Chọn kiến trúc
**File:** 09_7. Chọn kiến trúc.mp4 | **Duration:** PT3M59S

Chặng sáu.

Năm 2021, Dosovitskiy và cộng sự hỏi: nếu Transformer đọc được câu, sao không coi ảnh là một câu?

Ý tưởng của ViT: cắt ảnh thành những mảnh vuông mười sáu nhân mười sáu. Ảnh hai trăm hai mươi tư điểm ảnh mỗi cạnh cho một trăm chín mươi sáu mảnh. Mỗi mảnh là bảy trăm sáu mươi tám con số, được chiếu thành một token. Thêm một token đặc biệt ở đầu dãy, gọi là CLS, cộng mã hoá vị trí, rồi cho qua mười hai khối Transformer.

Vector cuối của token CLS là đặc trưng của cả bức ảnh. Có một cái giá. CNN được thiết kế sẵn để nhìn cục bộ; ta gọi đó là thiên kiến quy nạp. ViT thì không, nó phải tự học cấu trúc của ảnh, nên cần nhiều dữ liệu hơn hẳn.

Câu hỏi: ảnh hai hai bốn cho một trăm chín mươi sáu token. Ảnh sáu trăm bốn mươi nhân bốn trăm tám mươi của camera cho một nghìn hai trăm token. Ma trận chú ý lớn gấp bao nhiêu lần? Ước lượng nhẩm cũng được.

Đáp án B, khoảng ba mươi bảy lần. Mỗi token nhìn mọi token, nên chi phí tỉ lệ với bình phương số token. Số token tăng sáu lần, sáu bình phương là ba mươi sáu, chi phí tăng ba mươi bảy lần. Đó là lý do ảnh độ phân giải cao rất đắt với Transformer.

Giờ Minh có thể trả lời câu hỏi của chị Lan.

Nguyên tắc rất gọn: cấu trúc của dữ liệu quyết định kiến trúc.

Khung hình là lưới hai chiều: dùng CNN hoặc ViT.

Chuỗi cảm biến có thứ tự: LSTM hoặc tích chập một chiều.

Câu lệnh là chuỗi token: Transformer, ta sẽ gặp lại ở Buổi 11. Còn đám mây điểm LiDAR không có thứ tự, cần mạng riêng ở Buổi 07. Thiết kế đúng cấu trúc thì mạng học từ ít dữ liệu hơn. Chọn backbone nào?

Đây là bốn mô hình kinh điển, đo độ chính xác trên ImageNet, một nghìn lớp. MobileNetV2 nhẹ nhất, chỉ không phẩy ba tỉ phép nhân cộng, đúng bảy mươi hai phần trăm. ResNet-50 cần bốn phẩy một tỉ, đúng bảy mươi sáu phần trăm. ConvNeXt, một mạng tích chập học theo thiết kế của ViT, cần bốn phẩy năm tỉ và đạt tám mươi hai phẩy năm.

Còn ViT-B cần tới mười bảy phẩy sáu tỉ phép nhân cộng, mà chỉ đạt tám mươi mốt phẩy một. Vậy đắt hơn không phải lúc nào cũng chính xác hơn. Trên một triệu ảnh này, ViT thiếu thiên kiến quy nạp nên chưa phát huy hết.

Câu hỏi thật sự là: robot chịu được bao nhiêu phép tính? Camera chụp ba mươi khung mỗi giây. Muốn không bỏ khung nào, mọi xử lý cho một khung phải xong trong ba mươi ba mili giây. Tính cho ResNet-50.

Ảnh sáu trăm bốn mươi nhân bốn trăm tám mươi lớn gấp sáu phẩy một hai lần ảnh hai hai bốn, nên cần khoảng hai mươi lăm tỉ phép nhân cộng, tức năm mươi tỉ phép tính. Mỗi phép nhân cộng tính là hai phép tính. Giả sử máy tính trên robot chạy hiệu dụng hai nghìn tỉ phép tính mỗi giây,

con số này tuỳ phần cứng: mất khoảng hai mươi lăm mili giây. Còn khoảng tám mili giây cho các bước phía sau.

Tính tương tự: MobileNetV2 chỉ khoảng hai mili giây. ConvNeXt khoảng hai mươi bảy phẩy năm, chỉ chừa năm mili giây rưỡi. Còn ViT-B cần khoảng một trăm lẻ tám mili giây, gấp ba lần ngân sách, chưa kể chi phí bình phương của nhiều token hơn. Các con số này chỉ là ước lượng thô; trên máy thật phải đo lại.

Nhưng bài học không đổi: chọn backbone theo ngân sách thời gian trước, rồi mới tới độ chính xác. Cuối cùng, backbone chỉ trích đặc trưng. Phía sau nó, ta gắn một phần đầu, gọi là head, cho từng nhiệm vụ cụ thể. Muốn phân loại, chỉ cần lấy trung bình bản đồ theo hai mươi nhân mười lăm vị trí, ra một vector hai nghìn không trăm bốn mươi tám chiều, giống hệt một embedding.

Nhưng muốn biết tấm biển số nằm ở đâu, phải giữ nguyên bản đồ để còn vị trí. Chip vàng ở đâu của Minh chính là chỗ này.

---

## 8. 8. Báo cáo thứ Sáu
**File:** 10_8. Báo cáo thứ Sáu.mp4 | **Duration:** PT2M46S

Thứ Sáu. Khung hình số bốn một hai giờ đã được Minh giải mã, từng lớp một.

Một: ảnh là chín trăm hai mươi mốt nghìn sáu trăm con số.

Hai: bộ lọc nhỏ trượt khắp ảnh và dùng chung trọng số.

Ba: gộp và xếp sâu với khối dư, ra bản đồ đặc trưng.

Bốn: LSTM nhớ hướng đi qua sáu mươi khung.

Năm: attention đọc ra chuỗi biển số.

Sáu: chọn kiến trúc theo cấu trúc dữ liệu và ngân sách ba mươi ba mili giây. Chị ơi, với camera trước, em đề xuất backbone ResNet-50. Ở sáu trăm bốn mươi nhân bốn trăm tám mươi, nó mất khoảng hai mươi lăm mili giây, còn tám mili giây. ConvNeXt chính xác hơn nhưng chỉ chừa năm mili giây rưỡi.

Nếu phần phát hiện ở sau cần nhiều thời gian hơn, em đổi sang MobileNet, chỉ khoảng hai mili giây. Với IMU, cửa sổ hai giây là bốn trăm bước,

sáu kênh, nhưng dấu hiệu trượt chỉ kéo dài vài chục bước: tích chập một chiều hoặc một LSTM nhỏ là đủ. Còn câu lệnh lấy gói hàng đỏ thì dùng Transformer, để chữ đỏ chú ý đúng vào gói hàng. Rất tốt, có số đàng hoàng. Còn vì sao không dùng ViT cho camera?

Dạ, ở độ phân giải này nó cần một nghìn hai trăm token, chi phí chú ý gấp ba mươi bảy lần ảnh nhỏ, lại cần nhiều dữ liệu hơn. Mình có thể thử sau, khi có máy mạnh hơn ạ. Đồng ý.

Nhưng em nhớ câu hỏi còn treo đó: đặc trưng mới nói xe trông thế nào. Camera kia vẽ được cái khung quanh biển số của em bằng cách nào? Đó là câu hỏi Minh mang sang tuần sau. Backbone cho ta đặc trưng, nhưng chưa cho ta cái hộp bao quanh chiếc xe hay tấm biển số.

Buổi 03, ta sẽ đặt phần đầu phát hiện vật lên backbone: hộp bao, độ trùng khớp IoU, các họ mô hình như YOLO và DETR, rồi phân vùng từng điểm ảnh. Ba câu hỏi về nhà cho bạn.

Một: lớp tích chập sáu mươi tư kênh vào, một trăm hai mươi tám bộ lọc ba nhân ba,

có hệ số tự do: bao nhiêu tham số?

Hai: thêm lớp thứ tư, bộ lọc ba, bước trượt hai,

vào bảng trường tiếp nhận: r bằng bao nhiêu?

Ba: robot được gắn thêm micro, bạn chọn kiến trúc gì, vì sao? Hãy bấm dừng, làm xong rồi mới xem đáp án.

Đáp án câu một: bảy mươi ba nghìn tám trăm năm mươi sáu tham số.

Câu hai: r bằng chín cộng hai nhân hai, bằng mười ba. Câu ba không có đáp án duy nhất, miễn là bạn lập luận từ cấu trúc của dữ liệu. Còn Minh, từ hôm đó đi đúng chiều. Vì giờ Minh biết rõ chiếc camera kia nhìn thấy những gì.

Hẹn gặp bạn ở Buổi 03.

---