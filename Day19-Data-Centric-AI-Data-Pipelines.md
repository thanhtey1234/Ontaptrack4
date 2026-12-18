# Day 19: Data-Centric AI & Data Pipelines

 > Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception
> Buổi: CS04 · Thứ 5 03/12/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (crawl transcript video để học với NotebookLM)

## Mục lục

- 1. Một detector giỏi trung bình, yếu ở một nhóm ảnh
- 2. Sửa dữ liệu trước
- 3. Thu đúng khung
- 4. Nhãn sai thì mọi bước sau sai
- 5. Điểm cao giả và điểm thật
- 6. Tăng cường và dữ liệu tổng hợp
- 7. Chọn ảnh đáng gán, giữ dữ liệu có phiên bản
- 8. Tổng kết và kế hoạch đo

Slide: 0 Pages. Lab: 0 questions. Nội dung chính là 8 video.

---

## 1. 1. Một detector giỏi trung bình, yếu ở một nhóm ảnh
**File:** 03_1. Một detector giỏi trung bình, yếu ở một nhóm ảnh.mp4 | **Duration:** PT2M34S

Hãy bắt đầu bằng một bài toán quen: đưa vào một ảnh, detector trả ra các hộp quanh vật cần tìm. Giả sử ta có sáu mươi nghìn ảnh phố,

năm lớp vật: người đi bộ, xe đạp, ô tô, xe đẩy và xe lăn. Nhưng ngoài đời còn nhiều thứ khác, ví dụ xe scooter điện, và detector hay lướt qua mà không vẽ một hộp nào. Trong ảnh, người và ô tô được bắt đủ; quanh chiếc scooter thì trống trơn.

Một vật có mặt rõ ràng trong khung hình mà mô hình không thấy: loại lỗi này đáng để ta xem kỹ.

Dữ liệu thật hay đến dưới dạng video: camera ghi liên tục, mỗi giây ba mươi khung hình.

Hãy tua từng khung của một đoạn ghi lúc thiếu sáng: người dắt xe đạp hiện rõ ở giữa hình, ngay cả trong ba khung liên tiếp. Detector bám vào cột đèn và biển báo, nhưng quanh người ấy không có hộp nào. Nó sót cả chuỗi khung chứ không chỉ một khung lẻ,

và có vẻ lỗi gắn với một kiểu ảnh nhất định: ảnh thiếu sáng.

Detector trong bài chính là mô hình ở Buổi 03: ảnh vào, box ra. mAP trên toàn tập kiểm tra là không phẩy tám mươi mốt. Nhưng nếu chỉ chấm riêng nhóm ảnh thiếu sáng, mAP còn không phẩy bốn mươi bảy. Hai con số cùng một mô hình, chênh nhau rất xa.

Câu hỏi nằm ngay đây: muốn kéo nhóm yếu lên, ta nên sửa mô hình, hay sửa dữ liệu? Bài hôm nay trả lời câu hỏi đó, và mỗi bước ta làm sẽ được ghi vào một tờ Phiếu kế hoạch dữ liệu.

Nguyên tắc đi kèm rất đơn giản: không kết luận trước khi có bằng chứng, chứ không chọn theo phản xạ.

Để không chọn theo phản xạ, ta cần trả lời năm câu hỏi: lỗi nằm ở đâu, phải thu gì, nhãn có tin được không, kiểm bằng gì cho khỏi tự lừa mình, và làm sao biết đã chữa đúng chỗ. Ta dựng một tấm bảng.

Bên trái là đồng hồ: mAP của nhóm ảnh yếu nhất, không phẩy bốn mươi bảy, kim đỏ.

Bên phải là Phiếu kế hoạch dữ liệu: sáu dòng, đang trống. Ta chia việc thành sáu chặng. Một, sửa dữ liệu trước. Hai, thu đúng khung.

Ba, nhãn tin được. Bốn, chia không rò rỉ. Năm, thêm ca hiếm. Sáu, gán đúng ảnh và giữ phiên bản dữ liệu.

Mỗi chặng xong, ta điền một dòng vào Phiếu.

Một điều nói trước cho trung thực: hôm nay là lập kế hoạch và cách đo. Con số mAP trên bảng là của Buổi 03; sau khi sửa thì chưa có con số mới nào, chỉ có mục tiêu.

---

## 2. 2. Sửa dữ liệu trước
**File:** 04_2. Sửa dữ liệu trước.mp4 | **Duration:** PT4M34S

Chặng một. Khi một detector có điểm thấp, phần lớn kỹ sư AI có sẵn một đề xuất trong đầu.

Đề xuất ấy nghe rất hợp lý: detector bỏ sót, vậy là mạng chưa đủ mạnh, đổi backbone lớn gấp đôi chắc sẽ khá hơn.

Đó là phản xạ rất phổ biến: có lỗi thì sửa mô hình.

Nhưng trước khi đổi, hãy tự hỏi một câu: mạng to hơn thì nhìn rõ hơn, điều đó đúng, nhưng nó có sửa đúng chỗ đang sai không? Điểm tổng là không phẩy tám mươi mốt. Vậy detector sai đều ở mọi cảnh, hay sai dồn vào một chỗ? Nếu mới chỉ nhìn con số trung bình thì ta chưa biết, và chưa nên quyết định gì.

Việc đúng là mở điểm theo từng nhóm ra xem.

Có câu trả lời rồi hẵng chọn: sửa mô hình, hay sửa dữ liệu. Có hai cách cải thiện một hệ thống.

Cách thứ nhất là model-centric: giữ nguyên dữ liệu,

thay đổi mô hình, và hỏi: mạng nào tốt hơn?

Cách thứ hai là data-centric: giữ nguyên mô hình,

sửa dữ liệu có bài bản, và hỏi: dữ liệu nào đang thiếu hoặc sai? Cách gọi này do Andrew Ng phổ biến năm hai nghìn không trăm hai mươi mốt.

Cách nào hợp, tuỳ lỗi nằm ở đâu: nếu lỗi trải đều, hãy thử đổi mạng; nếu lỗi dồn vào vài nhóm, hãy sửa dữ liệu.

Vì thế câu cần hỏi trước tiên là: sai đều, hay sai dồn? Ta mở điểm theo nhóm. Trên toàn tập kiểm tra, mAP là không phẩy tám mươi mốt. Tập này là ảnh thực địa, chia theo lần quay, nên đáng tin.

Nhưng riêng nhóm ảnh thiếu sáng chỉ được không phẩy bốn mươi bảy. Lỗi không đều, lỗi dồn vào một nhóm. Con số chung là mAP của mọi lớp trên toàn tập. Khi chỉ chấm riêng các ảnh thiếu sáng, mAP còn không phẩy bốn mươi bảy.

Nhóm này ít ảnh, nên con số chung không để lộ chỗ yếu ấy. Vậy phải báo cáo mAP theo từng nhóm, không chỉ con số tổng. Dấu vết thứ nhất là thiếu mẫu. Trong sáu mươi nghìn ảnh chỉ có chừng một trăm hai mươi box xe scooter điện, tức hai phần nghìn, cứ năm trăm ảnh mới có một box.

Số này là minh hoạ.

Dấu vết thứ hai: lớp hiếm vẫn được tính vào mAP, nhưng có ít ví dụ nên mô hình ít được học nó, và điểm của lớp ấy dao động mạnh.

Dấu vết thứ ba: mạng to hơn nhìn kỹ hơn, nhưng không thêm được thông tin nào về ảnh thiếu sáng mà dữ liệu chưa có.

Có người sẽ hỏi: biết đâu ảnh thiếu sáng chỉ đơn giản là nhóm khó hơn. Hai chuyện ấy phân biệt thế nào? Cách đầu tiên là đếm mẫu. Nếu nhóm ấy gần như vắng trong dữ liệu, thì khó là vì mô hình chưa từng được thấy nó.

Nhưng đó chưa phải chứng minh, mới là nghi ngờ có cơ sở. Cách kiểm là thí nghiệm đối chứng, để dành cho Buổi 05.

Sửa dữ liệu là một vòng lặp: mô hình ra hiện trường, lỗi được phát hiện từ log, ta thu thập ca khó rồi gán nhãn và kiểm chất lượng. Sau đó là huấn luyện lại, việc của Buổi 05, rồi đánh giá theo nhóm. Mỗi vòng chỉ thêm đúng cái mô hình đang thiếu.

Bước hai ta đã có: đoạn clip log thiếu sáng vừa tua ở trên. Thu thập là chặng hai, gán nhãn là chặng ba và sáu, đánh giá là chặng bốn. Đến lúc bạn thử sức. Mô hình có mAP chung không phẩy tám mươi mốt, nhưng nhóm ảnh thiếu sáng chỉ không phẩy bốn mươi bảy.

Bước hợp lý tiếp theo là gì?

Đáp án là C: thu thập và gán nhãn thêm ảnh thiếu sáng. Vì lỗi dồn vào một nhóm dữ liệu còn thiếu.

Đáp án A sai: ngưỡng NMS chỉ lọc bớt box trùng nhau, nó không thể tạo ra box cho một vật mà mô hình chưa từng được học.

Muốn kiểm, xem đầu ra trước NMS: nếu quanh vật ấy đã chẳng có hộp ứng viên nào thì chỉnh NMS cũng không cứu được.

Đáp án B cũng sai: backbone lớn gấp đôi làm mô hình chậm hơn, trong khi ngân sách chỉ có ba mươi ba phẩy ba mili giây mỗi khung, mà không thêm thông tin nào về ảnh thiếu sáng.

Ta gỡ tờ giấy nhớ xuống: chưa có bằng chứng cho backbone gấp đôi.

Dòng thứ nhất của Phiếu: lỗi dồn vào nhóm ảnh thiếu sáng và lớp hiếm là xe scooter điện; sửa dữ liệu, không đổi backbone. Đây là giả thuyết có cơ sở, chưa phải kết quả. Đồng hồ vẫn chỉ không phẩy bốn mươi bảy. Chưa chữa gì, nhưng ta đã biết chữa ở đâu.

Câu tiếp theo: muốn chữa thì phải có dữ liệu thiếu sáng. Camera ghi liên tục cả ngày, vậy ta thu bằng cách nào? Để trả lời, hãy tính trước xem một ngày camera ghi được bao nhiêu.

---

## 3. 3. Thu đúng khung
**File:** 05_3. Thu đúng khung.mp4 | **Duration:** PT5M54S

Chặng hai: thu dữ liệu. Muốn chữa nhóm ảnh yếu thì phải có thêm đúng loại ảnh đó. Nhưng một camera giám sát ghi lại bao nhiêu mỗi ngày? Mỗi khung hình rộng một nghìn hai trăm tám mươi, cao bảy trăm hai mươi điểm ảnh.

Mỗi điểm có ba kênh màu, mỗi kênh một byte, và chưa nén. Camera chạy ba mươi khung mỗi giây. Nhân tất cả lại, ta được khoảng tám mươi hai phẩy chín mê-ga-bai mỗi giây. Vậy một giờ, rồi một ca tám giờ, là bao nhiêu?

Bạn tự tính nhé. Một khung hình là hai triệu bảy trăm sáu mươi tư nghìn tám trăm byte, khoảng hai phẩy bảy sáu mê-ga-bai. Nhân ba mươi khung là tám mươi hai phẩy chín mê-ga-bai mỗi giây. Hãy tính một giờ, tức ba nghìn sáu trăm giây, ra bao nhiêu gi-ga-bai.

Bấm dừng video, tính xong thì bấm tiếp nhé. Tám mươi hai phẩy chín nhân ba nghìn sáu trăm là gần hai trăm chín mươi chín nghìn mê-ga-bai. Giữ đủ chữ số thì ra khoảng hai trăm chín mươi chín gi-ga-bai một giờ; ta làm tròn là ba trăm. Nhân tám giờ, ta được hai phẩy bốn tê-ra-bai, cho một camera, một ca.

Đó là số thô chưa nén; video nén nhỏ hơn nhiều, nhưng băng thông tải lên và công gán nhãn vẫn là nút thắt. Ta cần một quy tắc chọn khung.

Cách chọn khung là đặt một trigger ngay trên thiết bị thu: điều kiện tự động quyết định khung nào đáng giữ.

Điều kiện một: score của detector, như ở Buổi 03, thấp hơn không phẩy năm, tức mô hình đang phân vân. Điều kiện này chỉ chạy khi đã có box để chấm.

Điều kiện hai: mô hình nhỏ chạy trên thiết bị và mô hình lớn trên server cùng nhìn một khung mà cho hai kết quả khác nhau. Điều kiện này bắt được cả lúc không ai can thiệp.

Điều kiện ba và bốn: người vận hành phải can thiệp hay báo lỗi, hoặc hệ thống phát một sự kiện dừng, một cảnh báo khẩn. Đó là lúc con người nói rằng máy đang sai.

Điều kiện năm: khu vực hoặc bối cảnh hiếm, nhận ra nhờ thông tin kèm theo như giờ, thời tiết, vị trí, chứ không nhờ nhãn của detector. Còn "lớp hiếm" chỉ dùng được khi đã có ít mẫu, hoặc có nguồn ngoài như nhật ký can thiệp. Chỉ khoảng một phần trăm số khung thô lọt qua, tương đương ba gi-ga-bai mỗi giờ, thay vì ba trăm. Có một chi tiết sống còn.

Cảnh báo khẩn chỉ bật sau khi sự cố đã xảy ra, mà vật gây ra nó đã xuất hiện trong khung vài giây trước đó. Vì vậy thiết bị luôn giữ một bộ đệm vòng, lưu mười đến ba mươi giây gần nhất. Khi trigger bật, ta lấy cả những khung trước lúc cảnh báo.

Còn một điểm yếu: trigger ba và bốn chỉ bắt được lỗi mà có người nhìn thấy. Nên ta thêm một mẫu ngẫu nhiên rất nhỏ, chừng một phần nghìn số khung, lấy ngẫu nhiên từ luồng đang ghi, làm nền. Giả sử một khung thiếu sáng mà detector không vẽ một box nào quanh người đi xe đạp. Trigger nào chắc chắn giữ được khung ấy?

Dừng lại vài giây nhé. Đáp án là A. Khi người vận hành can thiệp hay hệ thống phát cảnh báo khẩn, hai trigger cùng bật, bất kể detector đã thấy gì.

Đáp án B không chắc: nếu detector không thấy người đó thì không có box nào để chấm score, nên trigger score thấp có thể im lặng. Còn nếu lần ấy không ai bấm gì, chỉ trigger hai, trigger năm theo bối cảnh thiếu sáng, hoặc mẫu nền mới có cơ may giữ lại. Còn C không phải điều kiện chọn khung. Ổ cứng còn trống chỉ cho biết ta còn chỗ để lưu, chứ không nói khung nào đáng lưu.

Ngoài dữ liệu ta tự thu còn vài nguồn khác.

Một là tập công khai như KITTI và nuScenes: miễn phí, có nhãn sẵn, nhưng quay từ ô tô trên đường phố. Hai là dữ liệu điều khiển từ xa, teleop,

hay nhật ký can thiệp: những lúc con người xen vào và chỉ cho hệ thống hành động đúng.

Ba là dữ liệu tổng hợp, tức synthetic data: dựng bằng máy những cảnh ngoài đời hiếm gặp. Chặng năm sẽ nói kỹ.

Nhưng tất cả chỉ để bổ sung: những ca khó ngay trong môi trường thật của ta vẫn không gì thay được. Làm sao biết nên thu cái gì?

Ta vẽ ma trận độ phủ, coverage: hàng là thời điểm trong ngày, cột là thời tiết, mỗi ô là số khung ta đã có, tính bằng nghìn. Ban ngày nắng có hai mươi bốn nghìn khung, ban ngày mây mười tám nghìn. Dữ liệu dày ở những chỗ dễ.

Nhưng nhìn góc dưới bên phải: ban đêm có mưa chỉ có không phẩy hai nghìn khung, tức hai trăm khung, từ ba lần quay. Quá ít để vừa huấn luyện vừa kiểm tra. So với ban ngày nắng, chỉ bằng một phần một trăm hai mươi. Đây là ô trống nhất của ma trận, và kế hoạch là thu thêm bằng trigger và các lần quay mới.

Số liệu này là minh hoạ.

Nguyên tắc rất đơn giản: lấp ô còn thiếu trước, đừng thu thêm vào ô đã đầy. Thêm một nghìn khung ban ngày nắng gần như không thay đổi gì.

Còn một chỗ ma trận không thấy: nó chỉ chia theo ánh sáng và thời tiết. Ô ban ngày nắng có hai mươi bốn nghìn khung, mà trong đó có thể chỉ vài khung có người ngồi xe lăn. Với những nhóm như người ngồi xe lăn, trẻ em hay xe scooter điện, ta lập một danh sách đếm riêng. Chỗ nào ít khung, chỗ đó là chỗ phải thu thêm.

Nói gọn: ma trận cho ta biết điều kiện nào còn thiếu, danh sách riêng cho ta biết đối tượng nào còn thiếu. Và vì ta thu hình người, phải che mặt, che biển số, chỉ lưu có thời hạn, đúng quy định về quyền riêng tư.

Dòng thứ hai của Phiếu kế hoạch dữ liệu: trigger năm điều kiện, bộ đệm vòng, mẫu nền, ma trận độ phủ, danh sách riêng cho các nhóm hiếm. Số vẫn là không phẩy bốn mươi bảy cho nhóm yếu, nhưng ta đã biết thu gì mà khỏi lưu hai phẩy bốn tê-ra-bai mỗi ca.

---

## 4. 4. Nhãn sai thì mọi bước sau sai
**File:** 06_4. Nhãn sai thì mọi bước sau sai.mp4 | **Duration:** PT9M57S

Giả sử ta mở kho ảnh cũ ra xem. Trong đó có sẵn vài khung phố, người dắt xe đạp băng qua đường, đã được gán nhãn từ trước. Nhìn kỹ thì có chuyện. Cùng một người dắt xe đạp, mà khung này gán là người đi bộ, khung kia gán là xe đạp, khung thứ ba thì chẳng có nhãn nào.

Thử hỏi model học từ ba đáp án đó thì sẽ học được gì? Học nhầm cả ba. Dữ liệu đã thu đúng khung rồi, mà nhãn lại không đáng tin. Nhãn là đáp án chuẩn của mô hình.

Đáp án sai ở đây thì mọi bước sau đều sai. Bốn loại nhãn.

Rẻ nhất là hộp bao hai chiều: bấm bốn điểm cực, tức trên, dưới, trái, phải của vật, khoảng bảy giây; vẽ tay khoảng ba mươi lăm giây.

Mặt nạ tô theo viền vật: khoảng bảy mươi chín giây mỗi vật.

Nhãn ngữ nghĩa tô từng điểm ảnh: hơn một tiếng rưỡi một ảnh. Hộp ba chiều lâu nhất, cần cả LiDAR, để Buổi bảy.

Nguyên tắc: chọn loại nhãn rẻ nhất mà vẫn đủ cho quyết định. Nếu hệ thống chỉ cần biết có người trong đường đi hay không, thì hộp bao hai chiều là đủ; khoảng cách lấy từ cảm biến khác. Nhãn rẻ mà đúng, hơn nhãn đắt mà chẳng ai dám tin. Guideline phải xử lý ca khó.

Người bị che một phần: gán phần thấy, đánh dấu là bị che.

Vật bị cắt ở mép ảnh: vẫn gán, đánh dấu bị cắt. Vật cao dưới mười điểm ảnh vào vùng bỏ qua, mô hình đoán ở đó không bị tính đúng sai.

Người dắt xe đạp: hai hộp riêng, một cho người, một cho xe. Quy tắc không viết ra thì mỗi người gán một kiểu. Câu hỏi cho bạn. Một người đi xe scooter điện xuất hiện trên ảnh phố, thì nên xếp vào đâu trong guideline?

Phương án A: bỏ qua vì hiếm quá.

Phương án B: lớp người đi bộ.

Phương án C: lớp riêng, xe scooter điện. Đáp án là C. Người đi scooter nhanh hơn người đi bộ và đổi hướng khác, nên hệ thống cần xử lý khác. Phương án B cũng chấp nhận được, nếu thêm thuộc tính có phương tiện.

Còn phương án A sai: ca hiếm lại là ca đắt nhất, đúng ca mà model dễ bỏ sót nhất.

Kiểu thứ nhất là sai lớp: có box đúng chỗ, nhưng gọi người là xe đạp.

Kiểu thứ hai là hộp lệch: lớp đúng, nhưng hộp trùng với vật thật rất ít, tức chỉ số IoU thấp.

Kiểu thứ ba là thiếu nhãn: vật có thật, mà không có hộp nào. Đây là kiểu nguy hiểm nhất. Hai kiểu đầu, mô hình học sai một chút. Thiếu nhãn thì mô hình học rằng người đó là nền, và lờ đi những người như vậy.

Sáu vạn ảnh thì ai kiểm nổi từng ảnh, nên ta nhờ chính mô hình chỉ chỗ. Chia ảnh theo lần quay thành ba cụm; mỗi lượt mô hình học hai cụm rồi chấm cụm còn lại, nên nó chưa từng thấy ảnh mình chấm. Rồi xếp mẫu theo loss giảm dần. Nhãn nào mà mô hình rất tự tin, từ chín mươi phần trăm trở lên, rằng đó là lớp khác, thì nghi nhãn sai.

Kiểm trước một phần trăm loss cao nhất: sáu trăm ảnh.

Nhãn thiếu thì bắt ngược lại: tìm box mà mô hình rất tự tin, nhưng không nhãn nào khớp. Riêng ca mô hình mù hẳn thì không có box nào để bắt, nên người phải rà các khung quanh những lần người vận hành can thiệp. Nhớ rằng mô hình chỉ gợi ý, quyết định vẫn là người gán nhãn. Mô hình cũng có thể sai, nên nó chỉ khoanh ra mẫu cần người kiểm, không tự sửa.

Thử một thí nghiệm nhỏ: hai người cùng vẽ hộp quanh một người đi bộ trên ảnh. Bạn đoán hai hộp trùng nhau tới đâu? Nhiều người sẽ nói trùng gần hết, vì mắt thường nhìn gần như giống nhau.

Hộp thứ nhất rộng một trăm, cao hai trăm: hai mươi nghìn điểm ảnh.

Hộp thứ hai rộng một trăm linh năm, cao một trăm chín mươi: mười chín nghìn chín trăm năm mươi. Mỗi cạnh lệch chừng mười đến hai mươi điểm.

Phần cùng phủ rộng chín mươi, cao một trăm tám mươi: mười sáu nghìn hai trăm. Phần hợp và IoU, mời bạn tự tính. Đến lượt bạn. Ba số đã nằm trên hình.

Hãy tính hợp, rồi IoU. Bấm dừng video, lấy giấy ra nhé. Hợp là hai hộp cộng lại, rồi trừ phần giao một lần, vì phần giao bị đếm hai lần. Được hai mươi ba nghìn bảy trăm năm mươi.

IoU bằng mười sáu nghìn hai trăm chia số đó, khoảng không phẩy sáu tám. Dưới ngưỡng không phẩy bảy lăm của Buổi 03. Cả hai người đều vẽ hợp lý, vậy mà hộp A thành dương tính giả nếu hộp B là chuẩn. Ranh giới vật thật vốn mờ, và vật càng nhỏ thì vài điểm ảnh lệch càng thành một phần lớn.

Nhãn của người cũng chỉ là một phép đo có sai số. Hai người không nhìn gì, chỉ tung hai đồng xu, vẫn trùng nhau chừng một nửa số lần. Nên hai người gán trùng nhau tám mươi lăm phần trăm cũng chưa nói hết sự

thật: đã lẫn phần trùng do may. Kappa của Cohen cắt phần may ấy ra. p_o là tỉ lệ hai người gán cùng lớp. p_e là tỉ lệ trùng nếu mỗi người gán ngẫu nhiên theo đúng tỉ lệ lớp của mình.

Với phát hiện vật, ta ghép hộp hai người trước, theo IoU từ không phẩy năm trở lên, rồi chỉ so lớp trên các cặp đã ghép.

Ví dụ một trăm cặp đã ghép, hai lớp: người và xe đạp. Cùng gán người bốn mươi cặp, cùng gán xe đạp bốn mươi lăm cặp, bất đồng mười lăm cặp. Vậy p_o bằng không phẩy tám lăm. A gán người bốn mươi lăm phần trăm, B năm mươi.

Từ đó bạn tự tính p_e, rồi kappa. Đến lượt bạn. Tính p_e, rồi kappa, từ các tỉ lệ trên hình. Bấm dừng video, xong thì bấm tiếp nhé.

Trùng ngẫu nhiên có hai cách.

Cùng chọn người: không phẩy bốn lăm nhân không phẩy năm, được không phẩy hai hai lăm.

Cùng chọn xe đạp: không phẩy năm lăm nhân không phẩy năm, được không phẩy hai bảy lăm. Cộng lại, p_e bằng không phẩy năm. Kappa bằng không phẩy tám lăm trừ không phẩy năm,

chia một trừ không phẩy năm: không phẩy ba lăm chia không phẩy năm, được không phẩy bảy. Đồng thuận thô tám mươi lăm phần trăm, nhưng nếu hai người chọn ngẫu nhiên theo tỉ lệ riêng của mình, ta đã kỳ vọng trùng một nửa. Kappa đọc theo thang rút gọn từ Landis và Koch. Dưới không phẩy bốn là yếu, tới không phẩy sáu là trung bình, tới không phẩy tám là tốt, trên đó là rất tốt.

Ví dụ một trăm cặp, kappa không phẩy bảy, rơi vào mức tốt. Còn trong một bộ nhãn thực tế, thường các lớp phổ biến như người đi bộ, ô tô đều trên không phẩy tám, riêng lớp xe scooter điện chỉ có không phẩy

ba hai: đồng thuận yếu. Lớp hiếm ít cặp thì kappa còn dao động mạnh, nên xem cả số cặp. Câu hỏi thứ hai. Kappa của lớp xe scooter điện chỉ không phẩy ba hai, các lớp khác trên không phẩy tám.

Việc đầu tiên nên làm là gì?

Phương án A: bỏ lớp này.

Phương án B: viết lại guideline cho lớp này, thêm ví dụ.

Phương án C: thay người gán nhãn. Đáp án là B. Cùng những người ấy gán các lớp khác vẫn đồng thuận, nên lỗi nằm ở định nghĩa lớp chưa rõ. Thay người không chữa nguyên nhân; bỏ lớp, phương án A, thì bỏ đúng lớp hiếm mà model cần học nhất.

Làm sao biết mỗi lô gán mới có đáng tin? Trộn vào mỗi lô khoảng năm phần trăm khung đã có nhãn chuẩn, gọi là golden set. Người gán không biết khung nào là khung chuẩn. Gán xong, so từng khung chuẩn bằng IoU, rồi lấy trung bình.

Trung bình rơi dưới không phẩy bảy, cả lô bị kiểm lại; ở ví dụ này là không phẩy sáu sáu. Khung chuẩn còn đếm cả vật bị bỏ sót,

hộp thừa và sai lớp: thiếu một vật trong khung chuẩn là cả lô bị kiểm lại. Hai ngưỡng khác việc. Không phẩy bảy lăm để chấm một hộp dự đoán; không phẩy bảy cho trung bình cả lô. Một cặp lệch không phẩy sáu tám chưa làm lô trượt, nhưng cả lô quanh mức đó thì phải sửa guideline.

Vậy là chất lượng nhãn được đo liên tục, chứ không chỉ một lần cuối cùng. Giả sử ta kiểm n khung và không thấy lỗi nào. Vậy là hết lỗi? Chưa chắc.

Gọi p là tỉ lệ lỗi thật. Nếu các khung độc lập, xác suất n khung đều sạch là một trừ p, mũ n. Đặt xác suất này bằng năm phần trăm, giải ra p lớn nhất còn chấp nhận

được: gần đúng ba chia n. Sạch n khung chỉ cho phép nói lỗi thật dưới khoảng ba trên n. Sạch năm mươi khung, lỗi thật vẫn có thể tới năm phẩy tám phần trăm; một trăm khung, dưới ba phần trăm; hai trăm khung, dưới một phẩy năm. Phải ba trăm khung sạch, mới dám nói lỗi dưới một phần trăm.

Nhưng phải là ba trăm khung gần độc lập: rút ngẫu nhiên từ kho chung, cách nhau ít nhất mười giây, nhiều lần quay. Ba trăm khung liên tiếp chỉ là mười giây, đáng giá vài khung thôi. Quy tắc này áp cho kho chung.

Nhóm hiếm như ảnh thiếu sáng, mới hai trăm khung, chưa đủ: phải thu thêm lần quay. Cho nên đừng nhìn qua mười khung rồi bảo là ổn. Đến lúc mở Phiếu kế hoạch dữ liệu và điền dòng ba. Hộp bao hai chiều, đủ để bắt đầu quyết định.

Thêm lớp xe scooter điện. Kappa từ không phẩy tám trở lên, golden set năm phần trăm với IoU trung bình từ không phẩy bảy. Và ba trăm khung độc lập sạch, để nói lỗi dưới một phần trăm. Vậy là nhãn đã tin được trên giấy.

Bước kế tiếp là chia dữ liệu cho khéo, kẻo điểm số lại tự dối mình. Chặng ba xong. Nhãn đã tin được, nhưng điểm số chỉ đáng tin nếu ta chia dữ liệu đúng cách. Đó là chặng bốn.

---

## 5. 5. Điểm cao giả và điểm thật
**File:** 07_5. Điểm cao giả và điểm thật.mp4 | **Duration:** PT7M36S

Nhãn đã tạm ổn, giờ ta chia dữ liệu. Giả sử bạn chia ngẫu nhiên theo từng khung, tám phần huấn luyện, một phần kiểm định, một phần kiểm tra, rồi huấn luyện một model thí nghiệm.

Kết quả: mAP trên tập val là không phẩy chín mươi mốt. Đẹp quá. Ta từng đo được không phẩy tám mươi mốt trên tập toàn bộ, với model đã chạy ngoài thực địa. Sao một thí nghiệm đơn giản lại cho điểm cao hơn nhiều thế?

Hãy đem model thí nghiệm ra một bộ video mới, quay ở nơi mà ta chưa thu khung nào, chạy thử xem. Trên bộ video chưa từng có trong dữ liệu, con số rơi xuống không phẩy sáu mươi. Hai con số cũ, không phẩy tám mươi mốt toàn tập và không phẩy bốn mươi bảy của nhóm ảnh thiếu sáng, đo trên tập thực địa chia theo lần quay, nên đáng tin hơn. Còn không phẩy chín mươi mốt kia đo cái gì?

Hai khung liên tiếp của camera ba mươi hertz cách nhau ba mươi ba mili giây.

Một người đi bộ với một phẩy năm mét mỗi giây chỉ nhích khoảng năm xăng-ti-mét: hai khung gần như trùng nhau. Nếu khung thứ nhất rơi vào huấn luyện, khung thứ hai rơi vào kiểm định, thì model đã học thuộc khung thứ nhất, và khung thứ hai chẳng khác gì ra đề đúng bài cũ. Điểm cao lúc ấy chỉ cho biết model nhớ tốt. Hiện tượng này gọi là rò rỉ dữ liệu.

Ta tính rò rỉ nặng cỡ nào. Mỗi khung kiểm định có hai khung kề, một ngay trước, một ngay sau. Chia ngẫu nhiên tám mươi, mười, mười, thì mỗi khung kề vào huấn luyện với xác suất không phẩy tám, nên nằm ngoài với xác suất không phẩy hai. Để cả hai khung kề đều ngoài huấn luyện,

cần cả hai cùng không may: không phẩy hai nhân không phẩy hai, bằng không phẩy không bốn. Vậy xác suất có ít nhất một khung kề nằm trong huấn luyện là một trừ không phẩy không bốn, bằng không phẩy chín mươi sáu. Chín mươi sáu phần trăm khung kiểm định, theo ước lượng gần đúng này, có bản sao gần như y hệt trong huấn luyện. Hèn gì mAP đẹp thế.

Cái ta đo được là trí nhớ chứ không phải sức hiểu. Cách chữa là chia theo cả đoạn, không chia theo từng khung. Chia ngẫu nhiên theo khung thì khung xanh và khung cam nằm sát nhau trên cùng một video. Một lần quay là một đoạn video ghi liên tục.

Ta cho mỗi video thuộc đúng một tập. Khung kiểm định không còn anh em ruột trong huấn luyện. Cũng có thể chia theo ngày, hoặc theo địa điểm. Chia càng gần cách model gặp thế giới mới, con số càng gần thực địa.

Câu hỏi: điểm kiểm định không phẩy chín mươi mốt, nhưng trên bộ video mới chỉ không phẩy sáu mươi. Nguyên nhân khả dĩ nhất là gì? Đáp án là A. Khung kiểm định gần như trùng khung huấn luyện, nên điểm cao là điểm giả.

Đổi GPU hay ngưỡng NMS khó mà giải thích được cú rơi từ không phẩy chín mươi mốt xuống không phẩy sáu mươi. Ở đây ta đã thấy khung gần trùng lọt qua hai tập, nên chữa cách chia trước. Bộ video mới cũng có thể khác miền thật, nhưng nếu điểm kiểm định đã giả thì phải chữa cách chia trước. Chia theo video mới chữa nửa bệnh.

Tập kiểm tra còn phải trả lời đúng câu hỏi ta quan tâm: detector có thấy người đi xe scooter điện trong ảnh thiếu sáng và trời mưa không.

Vì vậy ta cắt nó thành các nhóm: toàn bộ bốn nghìn khung, thiếu sáng sáu trăm, trời mưa năm trăm, xe nhỏ ba trăm. Các nhóm có thể chồng lên nhau. Mỗi nhóm báo một con số mAP riêng. Con số toàn bộ là trung bình trên mọi lớp và mọi cảnh, nên che mất nhóm yếu, như không phẩy tám mươi mốt đã che nhóm ảnh thiếu sáng.

Chia theo video cũng chưa đủ chặt: hai video liền nhau, cùng góc quay, cùng buổi tối, vẫn gần như anh em. Test nên tránh trùng địa điểm, ngày và điều kiện với huấn luyện; test thiếu sáng và mưa cần các video riêng, chưa từng dùng để huấn luyện. Tập thực địa cũng nên kiểm lại theo ngày và địa điểm.

Lưu ý: ba trăm khung ở bảng là số mục tiêu. Kho hiện mới có một trăm hai mươi box xe scooter điện, nên ta phải đi thu thêm. Và nhóm càng nhỏ, mAP càng dao động, nên ta báo kèm khoảng dao động, chứ không báo một con số trơn. Cuối bài ta sẽ chốt cách đo.

Còn một luật nữa phải nhớ: tập kiểm tra không được dùng để chỉnh model. Hễ chỉnh model theo điểm test, test thành một phần của huấn luyện, và ta lại có thêm một điểm cao giả. Test bất biến nghĩa là một phiên bản test thì không đổi. Khi thu thêm video, ta ra phiên bản test mới, và không so điểm giữa hai phiên bản như cùng một thước.

Giờ nhìn kho dữ liệu của detector theo từng lớp. Trục này là thang logarit, mỗi vạch gấp mười lần vạch trước. Người đi bộ năm mươi hai nghìn box. Xe đạp chín nghìn, ô tô bảy nghìn.

Rồi tụt xuống: xe đẩy hàng tám trăm, xe lăn bốn trăm. Và xe scooter điện chỉ có một trăm hai mươi. Người đi bộ nhiều gấp hơn bốn trăm lần. Đây là đuôi dài.

Lớp hiếm vẫn được tính vào mAP, nhưng nó có ít ví dụ, nên điểm của nó dao động mạnh và model ít được học nó.

Những lỗi nguy hiểm nhất lại hay nằm ở nhóm ít mẫu này: một người đi scooter điện bị bỏ sót còn nghiêm trọng hơn một người đi bộ bị bỏ sót, vậy mà dữ liệu của nó mỏng nhất. Cách đơn giản để bù là cho mỗi lớp một trọng số. Lấy tổng số mẫu, chia cho số lớp nhân số mẫu của lớp đó. Ví dụ ba lớp, mười nghìn mẫu.

Người đi bộ có chín nghìn: mười nghìn chia cho ba nhân chín nghìn, được không phẩy ba mươi bảy. Xe đạp có chín trăm, trọng số ba phẩy bảy mươi. Lấy căn bậc hai của hai trọng số ấy ta được không phẩy sáu mươi mốt và một phẩy chín mươi hai. Nhân trọng số gốc với số mẫu thì mỗi lớp đóng góp đều nhau, khoảng ba nghìn ba trăm ba mươi ba; bản lấy căn chỉ cân bằng một phần.

Lớp hiếm được trọng số lớn để cân bằng với lớp đông. Còn hàng cuối, lớp hiếm nhất chỉ có một trăm mẫu, xin để bạn tự tính. Đến lượt bạn. Lớp xe scooter điện, hàng cuối của bảng, có một trăm mẫu trong mười nghìn, ba lớp.

Hãy tính trọng số, rồi lấy căn bậc hai của nó. Bấm dừng video, lấy máy tính ra. Mười nghìn chia cho ba nhân một trăm, tức chia ba trăm, ra ba mươi ba phẩy ba. Căn bậc hai của ba mươi ba phẩy ba là năm phẩy bảy mươi bảy.

So với người đi bộ, ảnh xe scooter điện nặng gấp chừng chín mươi lần. Còn sau khi lấy căn bậc hai, năm phẩy bảy mươi bảy so với không phẩy sáu mươi mốt, chỉ còn chừng chín phẩy năm lần. Trọng số này đi vào hàm mất mát. Cross-entropy của Buổi 01 là trừ logarit xác suất của lớp đúng; giờ ta nhân thêm trọng số của lớp đúng.

Giả sử model đều cho lớp đúng xác suất không phẩy hai, trừ logarit được một phẩy sáu mốt. Ảnh người đi bộ ra không phẩy sáu, ảnh xe scooter điện ra năm mươi ba phẩy sáu. Trọng số của ảnh hiếm lớn gấp khoảng chín mươi lần, và nó nhân vào gradient của chính ảnh ấy, nên một ảnh hiếm có thể làm tham số nhảy mạnh.

Hai cách làm dịu: dùng căn bậc hai của trọng số, chênh còn chín phẩy năm lần; hoặc thu thêm dữ liệu thật của lớp hiếm. Nhớ là ảnh hiếm mà gán nhãn sai thì cũng bị nhân lên ba mươi ba lần, hoặc khoảng năm phẩy tám lần nếu lấy căn. Nên chặng nhãn trước không phải chuyện phụ. Giờ ta điền dòng thứ tư vào Phiếu kế hoạch dữ liệu.

Chia theo video hoặc lần quay, thêm theo ngày và địa điểm. Test chia nhóm, không dùng test để chỉnh model. Trọng số lớp lấy căn bậc hai.

Lưu ý: mAP của nhóm yếu vẫn là không phẩy bốn mươi bảy. Ta chưa có kết quả mới nào, chỉ có cách đo cho trung thực.

---

## 6. 6. Tăng cường và dữ liệu tổng hợp
**File:** 08_6. Tăng cường và dữ liệu tổng hợp.mp4 | **Duration:** PT4M2S

Giờ ta thêm ca hiếm.

Cách rẻ nhất là tăng cường dữ liệu: lấy ảnh có sẵn, biến đổi một chút để thành ảnh mới. Nhưng có một cái bẫy. Lật ảnh sang phải, mà box vẫn nằm bên trái, thì nhãn đang chỉ vào khoảng không. Ảnh biến đổi thế nào, nhãn phải biến đổi đúng như vậy.

Với box, ta cần công thức. Ảnh rộng một nghìn hai trăm tám mươi điểm ảnh. Box đang nằm từ hai trăm đến năm trăm tính từ mép trái. Sau khi lật, mép phải cũ thành mép trái.

Khoảng cách từ mép phải ảnh tới cạnh phải cũ là một nghìn hai trăm tám mươi trừ năm trăm, bằng bảy trăm tám mươi. Đó là cạnh trái mới. Tương tự, cạnh phải mới là một nghìn hai trăm tám mươi trừ hai trăm, bằng một nghìn không trăm tám mươi. Hai công thức là x một phẩy bằng W trừ x hai, và x hai phẩy bằng W trừ x một.

Chữ W ở đây là chiều rộng ảnh, không phải ma trận trọng số mà ta đã dùng. Còn toạ độ dọc giữ nguyên, vì lật ngang không đổi chiều cao.

Kiểm nhanh: độ rộng sau lật vẫn là ba trăm. Ở bài về nhà cuối buổi, bạn sẽ tự lật một box khác. Không phải phép biến đổi nào cũng đúng. Lật ngang dùng được, nhưng chữ và biển báo bị lật gương thì vô nghĩa, chiều làn cũng đổi, và nếu model dự đoán hướng đi thì phải tắt phép lật.

Đổi độ sáng, làm mờ, nhiễu thì dùng được: chúng giả lập chiều tối, camera rung. Còn xoay chín mươi độ thì không. Camera gắn cố định, mặt đường không bao giờ dựng đứng, nên ảnh xoay là cảnh không có thật.

Tức là mỗi phép tăng cường phải trả lời hai câu hỏi: nhãn có còn đúng không, và ngoài đời có thật sự gặp cảnh này không. Và một giới hạn nữa. Từ một ảnh, ta lật, đổi sáng, làm mờ, ra thêm bốn năm ảnh, nhưng cả nhóm vẫn là cùng một người, cùng một buổi, cùng một góc. Người mặc áo mưa vàng, mặt đường loáng nước phản chiếu đèn, hay góc nhìn lạ, thì lật và đổi sáng không tạo ra được.

Ca hiếm thật sự mới phải dựng ra từ nguồn khác. Khi thực địa hiếm cho ca nào đó, ta dựng ca ấy. Có ba cách. Mô phỏng ba chiều dựng ngã tư, người đi scooter điện và cơn mưa.

Hai là lấy khung video thật rồi đổi thời tiết. Ba là dùng mô hình sinh ảnh tạo cảnh từ một câu mô tả; mô phỏng thì có nhãn sẵn, còn ảnh sinh ra phải có người kiểm nhãn. Ảnh dựng ra đi vào huấn luyện, trộn với dữ liệu thật.

Bằng chứng là bộ CamVid: chỉ một phần ba dữ liệu thật cộng ảnh từ trò chơi GTA V đã vượt kết quả dùng toàn bộ dữ liệu thật. Nhưng ảnh dựng vẫn khác ảnh thật ở chi tiết, gọi là khoảng cách miền. Buổi mười hai sẽ quay lại chuyện này.

Câu hỏi: chỉ có hai trăm khung thật của nhóm thiếu sáng và trời mưa, từ ba lần quay. Nhóm định thêm năm nghìn ảnh tổng hợp cùng điều kiện vào tập kiểm tra. Nên làm gì? Đáp án là C.

Lẫn ảnh sinh vào test, dù một nửa hay toàn bộ, model được đo trên phân phối của bộ sinh ảnh, không phải trên dữ liệu thật. Ảnh tổng hợp chỉ dùng để huấn luyện. Muốn test nhóm này tốt hơn thì phải đi thu thêm ảnh thật, từ những lần quay mới, và đó sẽ là một phiên bản test mới. Giờ ta điền dòng năm vào Phiếu kế hoạch dữ liệu.

Tăng cường đúng nhãn: lật ngang, đổi sáng, nhiễu. Dữ liệu tổng hợp chỉ vào huấn luyện. Tập kiểm tra chỉ dùng dữ liệu thật. Nhưng tính ra ta chỉ có hai trăm khung thật của nhóm thiếu sáng và trời mưa.

Còn kho video thì nhiều cả terabyte, chưa ai gán nhãn.

Mà hai trăm khung ấy còn phải chia: ít nhất một lần quay giữ làm test, phần còn lại mới cho huấn luyện. Muốn test cho ra hồn thì phải thu thêm video mới, thành một phiên bản test mới; điểm hai phiên bản không so như cùng một thước. Ca hiếm thì vẫn hiếm. Tăng cường và dữ liệu dựng giúp được một phần, nhưng đâu phải cả đường.

Có dữ liệu rồi mà chưa biết huấn luyện thế nào với hai trăm khung; việc ấy để buổi sau.

Trước hết còn một chặng nữa: gán nhãn sao cho đúng ảnh.

---

## 7. 7. Chọn ảnh đáng gán, giữ dữ liệu có phiên bản
**File:** 09_7. Chọn ảnh đáng gán, giữ dữ liệu có phiên bản.mp4 | **Duration:** PT6M24S

Chặng cuối. Phiếu kế hoạch dữ liệu đã có năm dòng, còn dòng cuối để trống. Trong kho, các khung video chất thành hàng terabyte, và gần như chưa có nhãn nào. Trigger đã lọc rồi, guideline đã có. Nhưng mười nghìn box mà vẽ tay thì gần một trăm giờ công của một người.

Câu hỏi của chặng cuối: trong cả kho ấy, ảnh nào đáng gán trước, và gán thế nào cho rẻ?

Ý thứ nhất: một camera đứng yên trước cảnh tĩnh, như ngã tư lúc chờ đèn đỏ mười giây, ghi ba trăm khung gần như giống hệt nhau. Gán cả ba trăm thì phí. Nhưng so từng điểm ảnh thì chỉ cần ánh sáng nhấp nháy khác đi là hai khung khác hẳn. Ta cần so cái khung ấy chứa gì.

Mỗi khung đi qua backbone của Buổi 02, rồi gộp trung bình toàn cục ra một vector z. Đó là embedding của cả khung. Hai khung giống nhau thì hai vector gần cùng hướng. Đây chính là phép đo bạn đã dùng khi tìm kiếm vector ở Phase một.

Lấy z một bằng một, hai, hai và z hai bằng hai, bốn, ba. Tích vô hướng là mười sáu, độ dài là ba và năm phẩy ba chín, nên cô-sin bằng 0,99. Trên 0,95 ta nghi là gần trùng và chỉ giữ một khung để rà. Số khung cần gán giảm ngay trước khi gán.

Nhưng một vật nhỏ như chiếc xe scooter điện ở xa gần như không làm vector cả khung đổi. Hai khung chỉ khác nhau ở chiếc xe ấy vẫn có cô-sin rất cao, và bị gộp nhầm. Nên ngưỡng chỉ loại khung gần-giống, còn khung nào có trigger thì luôn được giữ. Ngưỡng cũng phải đo lại trên mẫu thật, xem khung có xe nhỏ ấy có bị gộp mất không.

Ý thứ hai: sau khi bỏ trùng, ảnh nào gán trước? Ảnh mà model đã chắc chắn thì gán cũng dạy thêm được ít. Ảnh model phân vân mới đáng giá. Đó là học chủ động, hay active learning.

Ta đo độ phân vân bằng entropy: H bằng trừ tổng của p nhân log hai của p, đơn vị là bit. Với ba lớp, lớn nhất là một phẩy năm tám lăm, khi cả ba lớp ngang nhau.

Ảnh A chắc chắn: không phẩy chín nhân không phẩy mười lăm, cộng hai lần không phẩy không năm nhân bốn phẩy ba hai, ra 0,57. Ảnh B ra một phẩy ba, ảnh C ra một phẩy năm tám, gần mức tối đa. Ta gán C trước, vì đó là chỗ model cần người chỉ nhiều nhất. Detector không cho một xác suất mà cho nhiều box trong một ảnh.

Vậy điểm của cả ảnh là gì? Ta lấy entropy lớn nhất trong các box. Nếu lấy trung bình, một chiếc xe scooter điện mà model phân vân sẽ bị chìm giữa mười người đi bộ mà model đã chắc chắn.

Rồi ghép với bước trước: bỏ khung gần-giống, xếp phần còn lại theo điểm H, và gán từ trên xuống.

Hãy nhớ: model mới chỉ giúp chọn ảnh để gán, ta chưa huấn luyện lại gì cả. Nhưng cách này chỉ chấm được ảnh mà model đã vẽ box. Vậy nếu model không thấy gì thì sao? Còn một chỗ mà entropy và pre-label đều mù, đúng chỗ model mù.

Ca model bỏ sót hẳn chiếc xe scooter điện thì không có box nào quanh nó, dù ảnh vẫn có box của những vật khác. Không có box quanh vật bị bỏ sót thì không có score, không có entropy của vật đó, nên vật ấy không góp điểm nào. Khung vẫn có thể xếp cao nhờ một box khác, vì vậy ta cần thêm khung quanh sự cố và mẫu ngẫu nhiên. Pre-label cũng không vẽ sẵn được gì.

Vậy ca hiếm phải đến từ nguồn khác, nhận ra nhờ người chứ không nhờ model: lúc người vận hành can thiệp hay báo lỗi, hoặc khi có sự kiện dừng khẩn cấp, cùng khung quanh sự cố vài giây. Thêm một mẫu ngẫu nhiên nhỏ làm nền, và người vẽ tay các ca hiếm đầu tiên. Trigger thứ năm, lớp hiếm, chỉ chạy được khi đã có vài mẫu, hoặc lấy từ nguồn ngoài như log hệ thống và tìm bằng embedding. Entropy và pre-label tiết kiệm công cho những lớp model đã thấy.

Mẫu chọn theo entropy bị lệch, nên tập test luôn lấy ngẫu nhiên hoặc theo nhóm.

Ý thứ ba: đừng bắt người vẽ từ trắng. Cho máy gán sẵn, gọi là pre-label, người rà cả ảnh, sửa hộp lệch, xoá hộp thừa và vẽ thêm vật máy bỏ sót. Với mười nghìn box, vẽ tay ba mươi lăm giây mỗi box là chín mươi bảy phẩy hai giờ. Click bốn điểm cực của vật, là trái, phải, trên, dưới, bảy giây mỗi box, còn mười chín phẩy bốn giờ.

Sửa một box máy đã vẽ sẵn, giả định ba giây, còn tám phẩy ba giờ. Giảm khoảng mười hai lần so với vẽ tay. Nhưng con số ấy chỉ đúng với lớp model đã thấy; ca hiếm như xe scooter điện, đợt đầu vẫn vẽ tay. Ba giây chỉ là giả định; hộp vẽ sẵn dễ khiến người gán bỏ qua vật chưa có hộp, nên người gán phải rà cả ảnh, và pre-label vẫn qua QC.

Ghép tất cả thành một pipeline năm khối, log lại là nguồn thu thập cho vòng sau. Khối ở giữa, đóng phiên bản, là khối dễ bị bỏ qua nhất. Thẻ phiên bản có id v0930, hash danh sách ảnh,

hash tệp nhãn, guideline ba, và phần chia: lần quay nào vào train, val, test.

Mỗi model ghi đúng một dòng: phiên bản dữ liệu là v0930. Model mới tệ đi thì so hai thẻ, thấy ngay lô hay guideline nào đổi. Đó là data lineage.

Tập test bất biến trong một phiên bản: thêm dữ liệu train thì test không đổi. Muốn thêm lần quay ảnh thiếu sáng vào test thì ra một phiên bản test mới, ghi trong thẻ, và điểm của hai phiên bản test không so như cùng một thước. Khung mới có cô-sin trên không phẩy chín lăm so với khung test thì đưa ra khỏi train. Phép này chỉ để kiểm rò rỉ; với hai trăm khung thiếu sáng, vài khung bị loại là chấp nhận được, vẫn chia theo lần quay.

Công cụ thường dùng là DVC, Label Studio, CVAT và Hugging Face Datasets. Một câu hỏi nhanh. Model mới tệ hơn ở nhóm ảnh thiếu sáng. Điều gì giúp bạn truy lại nguyên nhân từ phía dữ liệu?

Dừng lại vài giây nhé. Đáp án là C. Chỉ khi mỗi model gắn với đúng một phiên bản dữ liệu, ta mới so được hai phiên bản và chỉ ra lô nào đổi.

Dòng sáu của phiếu: bỏ khung gần-giống nhưng giữ khung trigger, gán ảnh entropy cao trước, ca hiếm đợt đầu vẽ tay, và đóng phiên bản dữ liệu. Phiếu đã đủ sáu dòng. Nhưng thước đo vẫn đứng ở 0,47, vì mới chỉ lập kế hoạch, chưa có gì để đo lại.

---

## 8. 8. Tổng kết và kế hoạch đo
**File:** 10_8. Tổng kết và kế hoạch đo.mp4 | **Duration:** PT4M26S

Tổng kết bằng Phiếu. mAP toàn tập là 0,81, nhưng riêng nhóm ảnh thiếu sáng chỉ 0,47. Lỗi dồn vào một nhóm, nên ta chưa đổi backbone mà sửa dữ liệu.

Sáu việc: thu khung bằng trigger, đặt mục tiêu nhãn lớp xe scooter điện có κ từ không phẩy tám trở lên, chia theo lần quay, tổng hợp chỉ vào train, rồi chọn ảnh gán và giữ phiên bản. Nhưng nói chữa được thì cần số. Đo lại bằng cách nào, và đạt là bao nhiêu? Ta viết kế hoạch đo trước khi huấn luyện, để không chọn số sau khi đã thấy kết quả.

Một: tập test toàn dữ liệu thật, nhóm ảnh thiếu sáng trời mưa có người đi xe nhỏ, chia theo lần quay, không có ảnh tổng hợp. Chỉ số chính là AP của lớp hiếm trong nhóm yếu, bên cạnh mAP nhóm.

Hai: mốc 0,47 hiện là toàn nhóm ảnh thiếu sáng, mọi lớp. Nên ta phải chấm lại mô hình cũ trên đúng tập test này để lập mốc mới, cùng định nghĩa đối tượng, rồi mới so.

Ba: luật đạt. Điểm ước lượng mAP nhóm yếu phải từ 0,70 trở lên, và đầu dưới của khoảng dao động từ 0,60 trở lên. Còn mAP toàn tập không được tụt dưới 0,80. Không phẩy bảy mươi là nhóm tự đặt để bắt đầu; người duyệt kế hoạch sẽ chốt ngưỡng cuối.

Tất cả là mục tiêu minh hoạ, không phải kết quả đã đo. Nhóm ảnh thiếu sáng nhỏ lắm. Một con số mAP thì tin được không? Ta báo kèm khoảng dao động, rút lại các lần quay nhiều lần rồi tính mAP.

Nhưng ba lần quay thì rút lại gần như vô nghĩa. Nên nhóm này cần tối thiểu chừng mười lần quay riêng cho test, đó là số minh hoạ. Ít hơn thế thì báo chưa đủ bằng chứng, chứ không báo đạt.

Bốn: thước thực tế, là số lần có người can thiệp hoặc báo lỗi mỗi giờ vận hành trong điều kiện thiếu sáng. Mục tiêu minh hoạ là giảm một nửa so với log hiện tại. Cái thước cuối này mới là điều hệ thống thật sự cần. Vậy là có kế hoạch đo, nhưng thước vẫn đứng ở 0,47, vì chưa huấn luyện lại bằng bộ dữ liệu theo kế hoạch này.

Dữ liệu và nhãn nuôi mọi khối có học của một hệ thống tự hành: nhận thức, theo dõi, ước lượng, chính sách. Bởi vậy Buổi 04 là nền cho phần còn lại.

Và nó là một vòng: ở Buổi 12 và 13, lỗi tìm ra lại quay về dữ liệu để thu thêm đúng ca đó. Có kế hoạch dữ liệu rồi. Nhưng ngoài kia ta chỉ có hai trăm khung thật thiếu sáng, từ ba lần quay, còn hàng terabyte khung video thì chưa có nhãn. Huấn luyện một model từ chừng đó dữ liệu thế nào?

Rồi model ấy còn phải chạy trong ba mươi ba phẩy ba mili giây cho mỗi khung, vì video ba mươi hertz. Và trong lúc chờ, hệ thống không đợi model. Ở vùng thiếu sáng, cho nó chạy chậm lại và để người vận hành theo dõi. Đó là câu hỏi ta mang sang Buổi 05.

Gán nhãn giả cho kho khung, tinh chỉnh một backbone học sẵn thay vì học từ đầu, và tối ưu suy luận để vừa ba mươi ba phẩy ba mili giây. Dataset đã có kế hoạch. Biến nó thành một model chạy tốt ở nhiều môi trường là việc của buổi sau. Bốn câu hỏi về nhà.

Một: z một là một, không, một và z hai là không, một, một; tính cô-sin và cho biết có coi là trùng không.

Hai: hai mươi nghìn box, vẽ tay ba mươi lăm giây hay sửa pre-label ba giây mỗi box thì mất bao nhiêu giờ?

Ba: ảnh rộng một nghìn hai trăm tám mươi điểm, box có x một bằng ba trăm năm mươi và x hai bằng sáu trăm hai mươi; lật ngang thì hai toạ độ mới là bao nhiêu?

Bốn: một ảnh có xác suất ba lớp là không phẩy năm, không phẩy năm và không; tính entropy theo bit.

Câu một: không phẩy năm, chưa tới không phẩy chín lăm, giữ cả hai khung.

Câu hai: một trăm chín mươi tư phẩy bốn giờ so với mười sáu phẩy bảy giờ.

Câu ba: x một mới là sáu trăm sáu mươi, x hai mới là chín trăm ba mươi.

Câu bốn: đúng một bit, vì hai lớp bằng nhau, lớp còn lại bằng không. Phiếu đã đủ sáu dòng, nhưng thước vẫn chờ một lần đo thật theo kế hoạch đã viết. Hẹn gặp bạn ở Buổi 05.

---