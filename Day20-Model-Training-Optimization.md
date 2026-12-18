# Day 20: Model Training & Optimization

 > Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception
> Buổi: CS05 · Thứ 6 04/12/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (crawl transcript video để học với NotebookLM)

## Mục lục

- 1. Dữ liệu ngon rồi, sao xe vẫn đâm?
- 2. Hai nghìn ảnh có nhãn, ba trăm nghìn ảnh chưa nhãn
- 3. Chặng 2: Chống quá khớp
- 4. Chặng 3: Đánh giá đúng
- 5. Siêu tham số
- 6. Mất mát lệch
- 7. Ổn định
- 8. Chiến lược
- 9. Chạy kịp ba mươi hertz
- 10. Tổng kết

Slide: 0 Pages. Lab: 0 questions. Nội dung chính là 10 video.

---

## 1. 1. Dữ liệu ngon rồi, sao xe vẫn đâm?
**File:** 03_1. Dữ liệu ngon rồi, sao xe vẫn đâm?.mp4 | **Duration:** PT4M2S

Hehe, dữ liệu ngon rồi nhé.

Vừa học xong Buổi bốn: thu đúng ảnh, nhãn tin được, chia tập không rò rỉ. Giờ chỉ việc đưa vào huấn luyện là có mô hình ngon.

Minh nghĩ rất đơn giản: dữ liệu tốt thì mô hình tốt. Hai nghìn ảnh có nhãn, ba trăm nghìn ảnh chưa gán nhãn, tất cả đã được sửa bài bản ở Buổi bốn. Bấm huấn luyện thôi. Dữ liệu đi vào, máy huấn luyện chạy, mất mát giảm đều qua từng epoch.

Xong rồi! Mô hình ra lò, trông khoẻ ghê chưa.

Và đây là mô hình: một neural network, nhiều nơ-ron nối với nhau, vừa học xong từ dữ liệu của Minh. Minh cho mô hình lên xe chạy thử. Một ngã tư, đèn đang đỏ. Khoan!

Đèn đỏ mà! Dừng lại, dừng lại! Mô hình không dừng. Nó vượt đèn đỏ, húc thùng rác, quệt biển báo, đâm cột đèn, suýt tông một người đi bộ.

Đâm hết chỗ này đến chỗ khác. Dữ liệu vừa sửa xong, mất mát giảm đẹp, vậy mà xe vẫn lái loạn xạ. Ủa, tại sao nhỉ? Ủa, tại sao nhỉ?

Log nói độ phủ chung chín mươi phẩy năm phần trăm, nghe đẹp lắm mà. Đẹp ở con số chung.

Mở theo nhóm thì ảnh ngược sáng chỉ sáu mươi hai: cứ một trăm người đi bộ bị ngược sáng, mô hình bỏ sót ba mươi tám. Thêm nữa, mỗi khung mất bốn mươi lăm mili giây, tức hai mươi hai héc, trong khi robot cần ba mươi. Độ phủ, hay recall, là tỉ lệ người thật mà mô hình tìm thấy. Từ giờ, để quyết định phanh, ta đọc độ phủ theo nhóm chứ không đọc con số tổng.

Dữ liệu mình đã sửa rồi.

Vậy phần còn lại nằm ở chính mô hình: nó học thế nào, mình đo nó ra sao, và nén nó thế nào cho chạy kịp.

Buổi bốn là data-centric: giữ nguyên mô hình, sửa dữ liệu.

Hôm nay đi theo chiều ngược lại, model-centric: giữ nguyên dữ liệu hiện có, và thay đổi cách huấn luyện, cách đánh giá, cách tối ưu mô hình.

Đó là bài của buổi này: huấn luyện và tối ưu mô hình.

Phản xạ đầu tiên: tăng backbone gấp đôi. Khoan. Mạng gấp đôi thì chạy chậm hơn, mà mình cần nhanh hơn, và hai nghìn ảnh có nhãn cũng không đủ nuôi mạng to.

Mình chưa biết mình chưa biết gì: nhãn ít thì học sao, đo sao, nén sao.

Minh vừa làm đúng điều cần làm: dừng lại trước khi đổi mô hình, và tự hỏi mình đang thiếu cái gì. Chọn đúng đòn bẩy cho đúng triệu chứng quan trọng hơn là cứ làm mô hình to hơn. Vậy mình tự học. Tám chặng, mỗi chặng một vấn đề và một đòn bẩy.

Học xong chặng nào, thử chặng đó, và đo cho đúng.

Luật chơi: chỉ dùng dữ liệu hiện có, tập test để riêng, không đụng khi chỉnh mô hình. Lần này không có ai ngồi cạnh dạy từng bước.

Minh tự tra: tìm trên internet, hỏi Claude, hỏi GPT, rồi tự đọc từng phần kiến thức hiện lên trên màn hình. Nhưng mình không tin hết đâu. Chatbot trả lời trôi chảy, mà trôi chảy chưa chắc đúng. Chỗ nào có số, mình tự tính lại; chỗ nào quan trọng, mình hỏi hai nơi rồi tra nguồn gốc.

Đây cũng là thói quen nên học: câu trả lời của chatbot là ứng viên cần kiểm chứng, không phải kết luận. Mỗi lần Minh nghi ngờ, trên màn hình sẽ có một pill nhỏ ghi "chưa kiểm", rồi đổi thành "đã kiểm" khi Minh tự tính lại hoặc đối chiếu nguồn. Mọi số trong buổi là số minh hoạ để tính tay, không phải kết quả đo thật. Tám chặng.

Một, nhãn ít. Hai, quá khớp. Ba, đo đúng. Bốn, siêu tham số. Năm, mất mát cho dữ liệu lệch.

Sáu, ổn định huấn luyện. Bảy, chọn chiến lược. Tám, nén cho robot.

Cờ đích: mô hình học đúng, đo đúng, và chạy kịp. Cuối buổi, bạn sẽ chọn được cách học khi nhãn ít, chẩn đoán quá khớp, đọc kết quả theo nhóm, nâng nhóm yếu bằng mất mát và chiến lược, rồi nén mô hình theo ngân sách độ trễ. Hai nghìn ảnh có nhãn, ba trăm nghìn ảnh chưa nhãn.

Chặng một: mình tra trước đã.

---

## 2. 2. Hai nghìn ảnh có nhãn, ba trăm nghìn ảnh chưa nhãn
**File:** 04_2. Hai nghìn ảnh có nhãn, ba trăm nghìn ảnh chưa nhãn.mp4 | **Duration:** PT5M57S

Chặng một. Có ba kiểu học, khác nhau ở tín hiệu học.

Có giám sát: tín hiệu là nhãn do người gán, như box quanh người đi bộ.

Bán giám sát: thêm nhãn giả, tức dự đoán của chính mô hình dùng như nhãn.

Self-supervised: không cần nhãn, tín hiệu lấy từ cấu trúc dữ liệu, như kéo hai bản biến đổi của cùng một ảnh lại gần nhau. Càng ít nhãn, càng phải tận dụng dữ liệu chưa nhãn. Hai nghìn ảnh quá ít để học từ con số không.

Cách thường dùng là transfer learning: lấy backbone đã tiền huấn luyện, như ở Buổi 02, cho đặc trưng z = f_θ(x), rồi gắn đầu mới và dạy bằng nhãn của mình. Đó là fine-tuning.

Ba mức: đóng băng backbone; mở vài lớp cuối; hoặc cho cả backbone học nhưng với tốc độ học nhỏ, vì cạnh và kết cấu đã học sẵn không nên bị cập nhật mạnh tay. Vậy mình bắt đầu từ đâu? Hỏi GPT thử xem.

GPT trả lời trên màn hình: hai nghìn ảnh là đủ rồi. Huấn luyện từ đầu cho sạch, khỏi mang thiên kiến từ ImageNet. Khoan, bằng chứng đâu? Hai nghìn ảnh mà mạng có hàng chục triệu tham số.

Mình sẽ kiểm trước khi tin.

Lớp càng gần ảnh càng học chậm: η_l = η₀·γ^(L−l). Chú ý ga-ma ở đây là hệ số giảm theo lớp, khác ga-ma của focal loss ở chặng năm.

Bài tập: L bằng bốn, ga-ma không phẩy bảy mươi lăm, ê-ta không bằng mười mũ trừ ba. Tính tốc độ học lớp một, hai, ba. Lớp bốn có số mũ bằng không, nên bằng đúng ê-ta không. Lớp ba nhân không phẩy bảy mươi lăm một lần, ra bảy phẩy năm nhân mười mũ trừ bốn.

Lớp hai nhân bình phương, năm phẩy sáu. Lớp một nhân lập phương, bốn phẩy hai. Lớp sát ảnh học chậm nhất, chỉ bằng khoảng bốn mươi hai phần trăm lớp cuối. Trong code, mỗi lớp là một nhóm tham số có tốc độ học riêng.

Đến lượt bạn. Robot có hai nghìn ảnh có nhãn. Bước đầu tiên nào hợp lý nhất? A, huấn luyện từ đầu.

B, fine-tuning backbone, tốc độ học nhỏ. C, đóng băng backbone và bỏ hết ảnh chưa nhãn. D, gán nhãn hết ba trăm nghìn ảnh trước. Đáp án B.

Hai nghìn ảnh quá ít để học từ đầu, A dễ quá khớp. C bỏ phí ảnh chưa nhãn, D tốn kém; dữ liệu chưa nhãn dùng sau bằng nhãn giả hoặc self-supervised.

Mình kiểm lại bằng Claude và bài gốc về transfer learning: fine-tuning với tốc độ học nhỏ mới đúng. Còn thiên kiến ImageNet thì GPT nói quá. Ba trăm nghìn ảnh chưa nhãn vẫn dạy được backbone.

Cách thứ nhất là self-supervised: không cần nhãn.

Lấy một ảnh, chẳng hạn ảnh một chú chó, tạo hai bản biến đổi: đổi màu và cắt. Hai bản phải có embedding gần nhau, còn ảnh của một con vật khác phải xa. Mất mát tương phản đo việc đó bằng độ tương đồng cosine s và nhiệt độ T. Với T bằng không phẩy năm, s bằng không phẩy chín cho cặp đúng,

không phẩy hai và không phẩy một: chia T, lấy e mũ, được sáu phẩy không năm, một phẩy bốn chín, một phẩy hai hai, tổng tám phẩy bảy sáu. Mất mát bằng trừ lô-ga-rit của sáu phẩy không năm chia tám phẩy bảy sáu, ra không phẩy ba bảy. Chính là cross-entropy của Buổi 01 trên s chia T; cặp đúng áp đảo thì mất mát nhỏ.

Semi-supervised learning học cùng lúc từ hai loại dữ liệu: dữ liệu có nhãn, ta gọi là L, và dữ liệu không nhãn, ta gọi là U. Ở đây L là hai nghìn ảnh, U là ba trăm nghìn ảnh, nhiều hơn một trăm năm mươi lần. Làm sao dùng được U? Bước một, huấn luyện một mô hình teacher chỉ trên L.

Bước hai, cho teacher dự đoán trên U; những dự đoán đủ tin cậy trở thành nhãn giả, tức pseudo-label.

Bước ba, huấn luyện mô hình student trên cả hai: nhãn thật của L và nhãn giả của U. Student được thấy nhiều dữ liệu hơn teacher rất nhiều, nên thường học tốt hơn. Bước bốn, student trở thành teacher mới, dự đoán lại trên U, và vòng lặp tiếp tục. Mục tiêu là vượt mô hình supervised chỉ học trên L.

Vậy nhãn giả là cây cầu đưa U vào huấn luyện. Nhưng nhãn giả không phải nhãn thật, nên mình phải xem nó khác pre-label ở Buổi 04 chỗ nào. Nhãn giả chính là chỗ teacher và student gặp nhau. Teacher gán nhãn cho ba trăm nghìn ảnh, ta chỉ giữ dự đoán có xác suất từ ngưỡng trở lên.

Student học nhãn người cộng nhãn giả, rồi thành teacher mới. Nghe giống pre-label ở Buổi 04. Gần giống, nhưng pre-label có người sửa trước khi dùng. Nhãn giả đi thẳng vào huấn luyện, nên phải lọc bằng ngưỡng.

Giả sử mô hình teacher dự đoán mười nghìn ảnh. Ngưỡng không phẩy năm giữ sáu nghìn, sai một nghìn hai trăm, hai mươi phần trăm. Không phẩy bảy giữ ba nghìn năm trăm, sai ba trăm năm mươi, mười phần trăm. Không phẩy chín giữ một nghìn hai trăm, sai ba mươi sáu, ba phần trăm.

Ngưỡng càng cao, nhãn càng ít nhưng càng sạch. Mình bắt đầu ở không phẩy chín, thiếu nhãn thì hạ dần. Hai rủi ro. Nhãn giả sai bị học lại, mô hình càng tin vào cái sai của mình.

Và ngưỡng cao cũng loại đúng những người khó thấy nhất, như người đi bộ bị ngược sáng, nên nhãn giả thiên về ca dễ. Vì vậy tập kiểm tra chỉ dùng nhãn người gán, và phải đo theo nhóm. Nhưng học xong, mô hình có khi lại thuộc lòng hai nghìn ảnh.

Qua chặng hai: mình tra xem quá khớp là gì.

---

## 3. 3. Chặng 2: Chống quá khớp
**File:** 05_3. Chặng 2: Chống quá khớp.mp4 | **Duration:** PT4M26S

Chặng hai. Có một mô hình học tốt trên dữ liệu đã thấy mà vẫn hỏng với ảnh mới. Minh fine-tuning mô hình trên hai nghìn ảnh có nhãn, chia thành tập huấn luyện và tập kiểm định. Mất mát huấn luyện giảm đều, nhưng mất mát kiểm định lại nhích lên. Hai đường tách nhau rồi.

Claude trả lời: mô hình đang thuộc lòng hai nghìn ảnh, nhớ từng bức chứ chưa học quy luật. Vậy mình phải nhận ra lúc nó bắt đầu thuộc lòng, và biết chữa thế nào.

Đây là quá khớp: mô hình nhớ tập huấn luyện thay vì học quy luật. Đáy của đường kiểm định nằm ở epoch tám, đó là bản tốt nhất. Dừng sớm là đợi thêm ba epoch mà kiểm định không khá hơn thì ngừng, ở đây là epoch mười một. Rồi nạp lại checkpoint, bản lưu của epoch tám.

Việc chọn này dùng tập kiểm định, không đụng tập test. Đọc trạng thái bằng cặp lỗi huấn luyện và kiểm định.

Mô hình quá đơn giản, chưa khớp: mười lăm phần trăm và mười sáu, cả hai cùng cao.

Vừa khớp: năm và bảy.

Quá khớp: huấn luyện chỉ nửa phần trăm nhưng kiểm định mười tám. Chênh lệch lớn như thế là dấu hiệu của quá khớp. Sai số kiểm định tách thành độ chệch bình phương, phương sai và nhiễu nhãn. Độ chệch là sai lệch của mô hình quá đơn giản; phương sai là mức dao động khi đổi tập huấn luyện.

Mô hình đơn giản tổng không phẩy mười hai vì độ chệch lớn; mô hình phức tạp không phẩy mười lăm vì phương sai lớn. Mô hình vừa chỉ không phẩy không bảy, đó là điểm vừa khớp.

Cách thứ nhất là phạt tham số lớn: cộng vào mất mát một khoản lam-đa nhân bình phương độ dài của θ. Khi cập nhật, gradient được cộng thêm hai lam-đa nhân thê-ta. Thê-ta bằng ba và âm bốn, gradient không phẩy năm và không phẩy hai, ê-ta không phẩy một, lam-đa không phẩy không một. Không có lam-đa ta được hai phẩy chín năm và âm bốn phẩy không hai.

Hãy tính khi có lam-đa. Bấm dừng video. Gradient thành không phẩy năm sáu và không phẩy mười hai. Trừ ê-ta nhân hai số ấy, thê-ta mới là hai phẩy chín bốn bốn và âm bốn phẩy không một hai, co về không nhẹ hơn.

Với Adam của Buổi 01 hãy dùng AdamW. Adam chia gradient cho căn của trung bình bình phương gradient, nên nếu phần phạt nằm trong gradient, nó cũng bị chia theo. AdamW trừ phần suy giảm trực tiếp khỏi tham số, không qua phép chia đó.

Cách thứ hai là dropout: mỗi bước huấn luyện, tắt ngẫu nhiên một số nơ-ron, ở đây xác suất tắt là một nửa. Mặt nạ m bằng một nếu giữ, bằng không nếu tắt. Với h bằng hai, bốn, sáu, tám và mặt nạ một, không, một, không, ta chia thêm cho một trừ p, tức nhân đôi, được bốn, không, mười hai, không. Chia như vậy để giữ nguyên giá trị trung bình của đầu ra.

GPT trả lời trên màn hình: lúc suy luận cứ tắt ngẫu nhiên nửa nơ-ron luôn cho đồng bộ với lúc học. Bằng chứng đâu?

Mình đọc lại công thức: chia cho một trừ p là để lúc học, trung bình đầu ra đã bằng h. Còn nếu suy luận cũng tắt ngẫu nhiên, cùng một ảnh chạy hai lần sẽ cho hai đáp án khác nhau.

Hỏi lại Claude và tra tài liệu thì ra: khi suy luận phải tắt dropout, dùng đủ mọi nơ-ron. GPT nhầm. Dropout giảm quá khớp vì không nơ-ron nào được dựa hẳn vào nơ-ron khác, giống huấn luyện nhiều mạng con rồi lấy trung bình. Tăng cường dữ liệu ở Buổi 04 cũng là chính quy hoá, vì mô hình thấy nhiều phiên bản mà nhãn không đổi.

Đổi độ sáng và tương phản mô phỏng nắng gắt hoặc ngược sáng, làm mờ và nhiễu mô phỏng mưa; riêng ảnh có chữ hoặc biển chỉ hướng thì không lật. Đến lượt bạn. Bộ phát hiện người đạt chín mươi chín phần trăm trên huấn luyện nhưng bảy mươi tám trên kiểm định. Nên thử gì trước?

Đáp án là B. Chênh hai mươi mốt điểm là phương sai cao, tức quá khớp, nên cần chính quy hoá hoặc thêm dữ liệu. A và D làm quá khớp nặng hơn; C không đụng đến nguyên nhân. Chữa được quá khớp rồi, nhưng mình vẫn chưa biết con số kiểm định này đáng tin đến đâu.

Chặng ba: học cách đọc kết quả cho đúng.

---

## 4. 4. Chặng 3: Đánh giá đúng
**File:** 06_4. Chặng 3: Đánh giá đúng.mp4 | **Duration:** PT3M43S

Chặng ba: đo cho đúng.

Một quy tắc trước: tập kiểm định dùng để chọn mô hình, còn tập test giữ riêng, không đụng vào khi chỉnh. Mọi kết luận cuối cùng đo trên tập test.

Giả sử mô hình xét một nghìn vùng ứng viên: chín mươi vùng có người được phát hiện đúng, ba mươi vùng có người bị bỏ sót, mười vùng báo nhầm, tám trăm bảy mươi vùng bỏ qua đúng. Độ chuẩn xác P là chín mươi chia chín mươi cộng mười, được không phẩy chín. Độ phủ R là chín mươi chia chín mươi cộng ba mươi, được không phẩy bảy mươi lăm.

GPT trả lời trên màn hình: chín mươi cộng tám trăm bảy mươi là chín trăm sáu mươi, chia một nghìn, độ chính xác chín mươi sáu phần trăm. Tuyệt vời, phát hành thôi. Câu đó là tín hiệu để mình kiểm.

Mình tính độ phủ: chín mươi chia một trăm hai mươi, ra không phẩy bảy mươi lăm. Cứ bốn người thật thì bỏ sót một. Độ chính xác đẹp vì tám trăm bảy mươi vùng nền áp đảo.

Tra lại thì thấy: độ chính xác tính trên mọi vùng nên che mất việc bỏ sót. GPT nhầm.

Để gom hai chỉ số, người ta dùng F1: hai nhân P nhân R chia P cộng R, ở đây một phẩy ba lăm chia một phẩy sáu lăm, được không phẩy tám hai. F1 thấp khi P hoặc R thấp. Mỗi ngưỡng điểm số cắt ra một ma trận khác, vẽ tất cả lên một đồ thị ta được đường PR; diện tích dưới đường là AP của Buổi 03. Chấm xanh dương là ma trận vừa rồi.

Hạ ngưỡng xuống không phẩy năm, độ phủ lên không phẩy chín, độ chuẩn xác còn không phẩy bảy mươi tám. Với người đi bộ ta chọn điểm này làm ngưỡng vận hành, chấp nhận thêm vài lần phanh nhầm. Vì thế báo cáo phải có cả P, tức mức phanh nhầm, chứ không chỉ độ phủ.

Mở độ phủ ra theo nhóm, hay slice: nắng chín mươi lăm, âm u chín mươi hai, sương mù tám mươi, ngược sáng sáu mươi hai, mưa sáu mươi sáu. Cộng lại là chín mươi phẩy năm phần trăm, con số chung đã che sáu mươi hai. Mỗi số có sai số lấy mẫu. Khoảng tin cậy chín mươi lăm phần trăm xấp xỉ một phẩy chín sáu nhân căn của R nhân một trừ R chia n.

Nhóm ngược sáng, sáu trăm mẫu, là cộng trừ ba phẩy chín điểm.

Nhóm ngược sáng: không phẩy sáu hai nhân không phẩy ba tám, chia sáu trăm, lấy căn, nhân một phẩy chín sáu, ra khoảng ba phẩy chín điểm.

Bạn hãy làm tương tự cho nhóm mưa: không phẩy sáu mươi sáu, ba trăm mẫu. Bấm dừng video. Không phẩy sáu sáu nhân không phẩy ba bốn là không phẩy hai hai bốn bốn; chia ba trăm, lấy căn, nhân một phẩy chín sáu, ra khoảng năm phẩy bốn điểm. Nhóm mưa chỉ có ba trăm mẫu, bằng một nửa nhóm ngược sáng, nên khoảng tin cậy rộng hơn.

Bản mới có độ phủ chung tăng từ chín mươi phẩy năm lên chín mươi mốt phẩy năm, nhưng nhóm ngược sáng tụt từ sáu mươi hai xuống năm mươi hai. Quyết định nào hợp lý? Đáp án là B. Ngược sáng là nhóm an toàn, vì người đi bộ khó thấy nhất ở đó, và mức giảm mười điểm vượt rõ khoảng tin cậy gần cộng trừ bốn.

A sai vì số chung che nhóm; C chấp nhận rủi ro rồi mới giám sát.

Luật nên ghi lại: nhóm an toàn có ngưỡng chặn riêng. Đọc kết quả cho đúng rồi. Giờ mình phải chọn các nút vặn của quá trình học sao cho đỡ mò mẫm.

Chặng bốn: siêu tham số!

---

## 5. 5. Siêu tham số
**File:** 07_5. Siêu tham số.mp4 | **Duration:** PT3M8S

Chặng bốn. Mô hình đã có cách học, đã có cách đo; giờ là những nút vặn mà ta phải đặt trước khi bấm huấn luyện. Mỗi lần huấn luyện tốn nhiều giờ GPU. Mình chỉ đủ khoảng hai mươi lần thử cho cả dự án.

Hai mươi lần mà đoán bừa tốc độ học thì phí lắm. Cần một lịch tốc độ học chạy ổn, và một cách rải lần thử cho khéo. Mình tra xem người ta làm thế nào. Siêu tham số là giá trị đặt trước khi huấn luyện, như tốc độ học hay hệ số suy giảm trọng số.

Lịch tốc độ học có hai nửa.

Nửa đầu là warmup: sáu epoch đầu tăng dần tốc độ học, vì trọng số còn gần ngẫu nhiên, bước lớn quá dễ văng khỏi vùng tốt.

Nửa sau giảm theo cosine: η_t = η_min + ½(η_max − η_min)(1 + cos(π·t/T)). Ở đây t là số epoch sau warmup, T là số epoch còn lại.

Cho ê-ta min bằng không: tới một phần tư chặng còn không phẩy tám năm tư lần ê-ta max, tới nửa chặng còn đúng một nửa. Cuối huấn luyện, bước nhỏ giúp tham số dừng gần đáy. Đến lượt bạn. Cho ê-ta max bằng mười mũ trừ ba, ê-ta min bằng không.

Tính tốc độ học tại một phần tư chặng, rồi tại ba phần tư chặng.

Gợi ý: cô-sin của pi phần tư là không phẩy bảy không bảy, của ba pi phần tư là âm không phẩy bảy không bảy.

Tại một phần tư: một phần hai nhân một cộng không phẩy bảy không bảy, được không phẩy tám năm tư, tức tám phẩy năm tư nhân mười mũ trừ bốn.

Tại ba phần tư: một phần hai nhân một trừ không phẩy bảy không bảy, được không phẩy một bốn sáu, tức một phẩy bốn sáu nhân mười mũ trừ bốn, chừng một phần bảy tốc độ học lớn nhất.

Giả sử có hai siêu tham số: tốc độ học ê-ta, quan trọng, và hệ số suy giảm lam-đa, ít quan trọng. Chín lần thử theo lưới chỉ cho ê-ta ba giá trị khác nhau.

Tìm ngẫu nhiên cho ê-ta chín giá trị: cùng chín lần chạy, chiều quan trọng được phủ gấp ba. Bergstra và Bengio đã chỉ ra điều này.

Thêm mẹo: bốc theo thang lôgarit. Ta bốc số mũ u đều từ âm năm tới âm một rồi lấy ê-ta bằng mười mũ u; u bằng âm ba phẩy hai cho sáu phẩy ba nhân mười mũ trừ bốn, và bậc nào cũng được một phần tư số lần thử. Chín lần thử, chỉ tốc độ học là quan trọng. Lưới và ngẫu nhiên, mỗi cách thử được bao nhiêu giá trị tốc độ học khác nhau?

Đáp án B: lưới ba nhân ba lặp lại ba giá trị, ngẫu nhiên cho chín giá trị khác nhau.

Chặng bốn xong: warmup cộng cosine, tìm ngẫu nhiên theo thang lôgarit, chừng hai mươi lần thử. Đây là cách rải ngân sách ít ỏi cho khéo.

---

## 6. 6. Mất mát lệch
**File:** 08_6. Mất mát lệch.mp4 | **Duration:** PT5M49S

Chặng năm.

Có một tình huống rất hay gặp: đường mất mát đi xuống rất đẹp, nhưng chỉ số của nhóm khó thì không nhúc nhích. Mất mát giảm đều, mà độ phủ của nhóm ảnh ngược sáng vẫn sáu mươi hai. Không nhúc nhích. Minh mở một ảnh đường phố ngược nắng ra xem.

Hầu như toàn bộ ô là nền: chừng một nghìn ô nền mà chỉ một ô người. Vậy mô hình chỉ cần đoán nền ở mọi nơi là mất mát đã thấp. Hàm mất mát đang nghe ai nhiều nhất? Mình tính thử xem.

Cross-entropy của Buổi 01: mất mát một ô bằng trừ lô-ga-rít tự nhiên của p_t, xác suất mô hình gán cho lớp đúng. Một nghìn ô nền, p_t bằng không phẩy chín, mỗi ô mất không phẩy một không năm. Còn một ô người, p_t chỉ không phẩy một, nên mất hai phẩy ba không ba. Cộng lại, các ô nền được một trăm linh năm phẩy bốn, ô người chỉ hai phẩy ba.

Nền chiếm chín mươi bảy phẩy chín phần trăm tổng mất mát, nên gradient gần hết đến từ ô nền. Focal loss nhân thêm hệ số một trừ p_t, mũ gam-ma, để hạ trọng số các ô dễ. Gam-ma bằng không thì trở về cross-entropy. Gam-ma này khác gam-ma hệ số giảm theo lớp lúc fine-tuning, chỉ trùng ký hiệu.

Lấy gam-ma bằng hai.

Ô nền p_t bằng không phẩy chín: một trừ p_t là không phẩy một, bình phương là không phẩy không một, mất mát còn một phần trăm.

Ô người p_t bằng không phẩy một: không phẩy chín bình phương là không phẩy tám mươi mốt, gần như giữ nguyên. Đến lượt bạn, dùng hệ số vừa tính. Tính focal loss của từng ô, tổng cho một nghìn ô nền và cho một ô người, rồi phần trăm của người.

Ô nền: không phẩy một không năm nhân không phẩy không một, nhân một nghìn ô được một phẩy không năm.

Ô người: hai phẩy ba không ba nhân không phẩy tám mươi mốt, được một phẩy tám sáu năm. Người chiếm một phẩy tám sáu năm chia hai phẩy chín một năm, khoảng sáu mươi bốn phần trăm. Từ hai phẩy một lên sáu mươi bốn mà không đổi một ảnh nào. Đây là mất mát theo p_t.

Đường cao nhất, gam-ma bằng không, là cross-entropy. Tăng gam-ma thì đường tụt xuống, ô dễ bị giảm trọng số mạnh hơn.

GPT trả lời trên màn hình: gam-ma càng to càng tốt, đặt luôn năm, ô dễ tắt tiếng hết! Câu trả lời này mình phải kiểm. Bằng chứng đâu? Ô trung bình, p_t bằng không phẩy năm, thì sao?

Hệ số là một trừ p_t, mũ gam-ma. Gam-ma bằng hai thì ô trung bình còn không phẩy hai lăm; gam-ma bằng năm chỉ còn khoảng không phẩy không ba một. Vậy gam-ma năm bỏ qua cả những ô chưa chắc, đúng ô mô hình cần học thêm. GPT sai rồi.

Sửa lại: gam-ma bằng hai là mặc định của RetinaNet; quá lớn thì bỏ qua cả ô trung bình. Cứ bắt đầu từ hai, thử vài giá trị quanh đó, đo lại theo nhóm.

Cách thứ hai là chỉnh theo lớp: trọng số lớp c bằng N chia K nhân số ô lớp c. Với một trăm nghìn ô, nền chín mươi tám nghìn được khoảng không phẩy năm mốt, người hai nghìn được hai mươi lăm, nặng gần gấp năm mươi lần. Trọng số nhân thẳng vào mất mát, quá lệch thì gradient dao động. Lấy mẫu lại thì lặp ảnh có người đi bộ ngược sáng, rủi ro là mô hình học thuộc ảnh bị lặp.

Dùng cả focal lẫn trọng số lớp thì có đếm đôi không? Cả hai đều đẩy ô hiếm lên. Có thể, nên không bật hết một lúc. Chỉnh từng thứ một, rồi đo lại độ phủ theo nhóm xem cái nào thật sự giúp nhóm khó như ngược sáng.

Cách thứ ba là khai thác mẫu khó, OHEM: trong mỗi lô, chỉ lan truyền ngược từ k mẫu có mất mát lớn nhất. Lô tám mẫu có tổng năm phẩy hai mốt; chọn k bằng ba thì giữ hai phẩy ba, một phẩy chín và không phẩy tám, cộng lại đúng năm, chiếm chín mươi sáu phần trăm. Nhưng mẫu mất mát lớn đôi khi không khó mà là nhãn sai. Đúng, nên ta duyệt lại nhãn như ở Buổi 04 trước khi tin mẫu khó.

Hai mẹo nhỏ. Nhãn ở ảnh ngược sáng, mờ biên vốn nhiễu, nên label smoothing đổi nhãn một-không thành không phẩy chín lăm, không phẩy không năm, còn mixup trộn hai ảnh và trộn nhãn cùng tỉ lệ, như không phẩy bảy, không phẩy ba. Mẹo còn lại là mất mát cho hộp. Hai hộp rời nhau cho IoU bằng không, hết dốc để kéo lại.

GIoU trừ thêm phần trống của hộp C bao cả hai: với A và B trong hình, IoU không phẩy một bốn ba, GIoU âm không phẩy không bảy chín. Nếu B rời hẳn, IoU bằng không nhưng GIoU âm không phẩy ba ba ba, vẫn có dốc để kéo B về phía A. Câu hỏi cho bạn. Hầu như toàn bộ ô trong ảnh là nền, và nền chiếm chín mươi bảy phẩy chín phần trăm mất mát.

Mất mát huấn luyện giảm đều, nhưng độ phủ của nhóm ảnh ngược sáng vẫn đứng yên ở sáu mươi hai. Nên thử gì trước?

Đáp án B: focal loss hoặc trọng số lớp. Mất mát bị ô nền dễ chi phối nên giảm đều mà người hiếm không được học thêm. Thêm epoch chỉ kéo dài tình trạng đó, dropout tám phần mười làm chưa khớp, INT8 chỉ nén mô hình.

Chặng năm xong: focal gam-ma hai, trọng số lớp, mẫu khó có duyệt nhãn, nhãn mềm, GIoU. Nhớ là chỉnh từng thứ một rồi đo lại theo nhóm, đừng bật hết một lúc.

---

## 7. 7. Ổn định
**File:** 09_7. Ổn định.mp4 | **Duration:** PT4M19S

Chặng sáu.

Ai huấn luyện mô hình thật cũng gặp: lần chạy đang đi xuống đẹp thì mất mát nhảy vọt, rồi hiện ra ba chữ NaN.

Mình soi log rồi: chuẩn gradient có một đỉnh nhọn đúng lúc đó. Một bước cập nhật quá hung.

Vậy mình xử lý ba thứ: bước cập nhật, chuẩn hoá khi lô nhỏ, và bộ nhớ GPU. Cùng mô hình, cùng dữ liệu, chỉ đổi cách huấn luyện.

SGD động lượng giữ vận tốc v: v mới bằng mu nhân v cũ cộng g. Nếu g luôn bằng một và mu bằng không phẩy chín, v là một, một phẩy chín, hai phẩy bảy mươi mốt, rồi tiến tới mười. Bước đi nhân lên tối đa mười lần. Adam chia g cho độ lớn gần đây của nó, nên chiều gradient bé vẫn bước được, hội tụ nhanh.

AdamW trừ suy giảm trọng số riêng ra, ngoài bước Adam. Nếu nhét nó vào gradient, Adam sẽ chia luôn nó theo độ lớn gần đây và làm co lệch. SGD động lượng vẫn rất mạnh cho mạng tích chập huấn luyện dài. Khi fine-tuning thì AdamW là điểm xuất phát dễ chịu.

Chuẩn hoá đưa mỗi đặc trưng về trung bình không, phương sai một. Lô hai, bốn, sáu, tám có mu bằng năm, sigma bình bằng năm, nên x mũ là âm một phẩy ba bốn, âm không phẩy bốn lăm, không phẩy bốn lăm, một phẩy ba bốn. BatchNorm lấy mu và sigma bình từ cả lô. Lô vài ảnh thì mỗi bước một khác, nhiễu.

GroupNorm tính trên nhóm kênh của một ảnh, nên không phụ thuộc lô.

Vậy mình hoặc đóng băng BatchNorm: giữ thống kê đã học, chạy ở chế độ suy luận. Hoặc đổi sang GroupNorm, nhưng backbone tiền huấn luyện thì thống kê phải học lại, nên tốn thêm công. Đỉnh nhọn của gradient ở trên là thủ phạm.

Cắt gradient giữ nguyên hướng, chỉ giới hạn độ dài: g mới bằng g nhân min của một và c chia chuẩn của g. Thử với g bằng ba, bốn và c bằng một. Bấm dừng video, tính xong thì bấm tiếp. Chuẩn của g là căn của chín cộng mười sáu, bằng năm.

C chia chuẩn bằng không phẩy hai, nên g mới là không phẩy sáu,

không phẩy tám: độ dài bằng một, hướng không đổi. Còn đặt c bao nhiêu?

Đừng đoán: ghi chuẩn gradient mỗi bước, rồi đặt c gần phân vị chín mươi.

Chuyện bộ nhớ chật: độ chính xác hỗn hợp tính bằng mười sáu bit, giữ trọng số chính bằng ba mươi hai bit. FP16 tối đa sáu mươi lăm nghìn năm trăm linh bốn, số dương nhỏ nhất cỡ sáu nhân mười mũ trừ tám. BF16 có dải như FP32, nhỏ nhất cỡ mười mũ trừ ba mươi tám.

GPT trả lời trên màn hình: bật FP16 là xong, khỏi cần loss scaling. Mình kiểm đã. Bảng nói FP16 nhỏ nhất cỡ sáu nhân mười mũ trừ tám, mà gradient của mình cỡ hai nhân mười mũ trừ tám, nên tròn về không. GPT nhầm.

FP16 cần loss scaling: nhân mất mát với một nghìn không trăm hai mươi bốn trước khi lan truyền ngược, gradient thành hai nhân mười mũ trừ năm, rồi chia lại khi cập nhật. BF16 thì không cần. BF16 đổi dải rộng lấy ít chữ số hơn và cần GPU từ Ampere trở lên.

Trong code chỉ cần bốn dòng này: autocast, scaler, unscale, rồi cắt gradient. GPU nhỏ mà muốn lô lớn? Tích luỹ gradient cộng gradient của vài bước nhỏ rồi mới cập nhật một lần. Với b bằng tám, k bằng bốn, G bằng bốn, lô hiệu dụng là một trăm hai mươi tám; một GPU thì tích luỹ mười sáu bước cũng ra chừng đó.

Lô gấp bốn lần lô ba mươi hai nên ê-ta gấp bốn, thành hai nhân mười mũ trừ ba. Coi đó là điểm xuất phát rồi tìm lại, và nhớ kèm warmup.

EMA giữ trung bình trượt của trọng số: theta EMA mới bằng beta nhân theta EMA cũ cộng một trừ beta nhân theta. Beta không phẩy chín chín chín, EMA là một, theta là hai, thì EMA mới là một phẩy không không một. Ta đánh giá và xuất mô hình bằng bản EMA.

---

## 8. 8. Chiến lược
**File:** 10_8. Chiến lược.mp4 | **Duration:** PT2M28S

Tới giờ mình đã sửa dữ liệu, cách học, cách đo, cách huấn luyện.

Còn một câu hỏi lớn: nên chọn kiến trúc nào, và có nên đổi cả backbone không? ConvNeXt-Tiny Top-1 cao nhất, nhưng mình phải xem ngân sách trước đã. Chọn theo ngân sách, không theo Top-1. ResNet-18 nặng gấp tám lần MobileNetV3-Large về GFLOPs mà Top-1 lại thấp hơn bốn phẩy hai điểm.

ConvNeXt-Tiny điểm cao nhất, nhưng nặng hơn hai mươi lần.

Và GFLOPs không bằng độ trễ: nó không đếm việc đọc ghi bộ nhớ, nên hai mạng cùng FLOPs vẫn có thể chạy khác nhau. Phải đo từng ứng viên trên GPU của robot, với ngân sách ba mươi ba phẩy ba mili giây. Đa nhiệm dùng một backbone cho nhiều đầu. Mất mát phát hiện không phẩy tám, phân đoạn không phẩy năm,

độ sâu hai: lambda đều bằng một thì độ sâu chiếm sáu mươi mốt phần trăm. Đặt lambda của nó bằng không phẩy hai lăm thì còn hai mươi tám. Nhiều giai đoạn đi từ dữ liệu dễ đến khó và hạ ê-ta dần. Ví dụ bắt đầu với ảnh nắng dễ, rồi trộn nắng với ngược sáng một một, cuối cùng ảnh ngược sáng khó.

Giai đoạn cuối vẫn giữ hai mươi phần trăm ảnh nắng,

kẻo mô hình quên điều kiện cũ: catastrophic forgetting.

Với robot của Minh: đa nhiệm không hợp vì robot chỉ cần phát hiện. Self-supervised và nhiều giai đoạn để dành, vì cần thêm dữ liệu hoặc thời gian. Ensemble và TTA nhân chi phí suy luận, nên chỉ làm thầy để distillation ở chặng sau.

Mình phải thừa nhận: mình bật nhiều kỹ thuật cùng lúc, trái với một thay đổi mỗi lần.

Nên có một việc nợ: thử bỏ từng kỹ thuật để xem cái nào thật sự đóng góp. Đi từ triệu chứng. Hai lỗi đều cao thì thử backbone lớn hơn.

Huấn luyện thấp, kiểm định cao: chính quy hoá, thêm dữ liệu.

Nhóm hiếm kém: focal loss, trọng số lớp.

Mất mát nhảy hoặc NaN: cắt gradient, giảm ê-ta.

Hết bộ nhớ: AMP, tích luỹ gradient. Mỗi lần chỉ một thay đổi, và giữ nó nếu nhóm yếu tăng mà các nhóm khác không giảm. Lỗi huấn luyện thấp, lỗi kiểm định cao hơn nhiều. Thử gì trước?

A: backbone lớn hơn.

B: chính quy hoá và thêm dữ liệu.

C: cắt gradient.

Đáp án là B: khoảng cách này là quá khớp, như Chặng hai. A làm nó nặng hơn; C dành cho mất mát nhảy hoặc NaN.

---

## 9. 9. Chạy kịp ba mươi hertz
**File:** 11_9. Chạy kịp ba mươi hertz.mp4 | **Duration:** PT5M15S

Mô hình giờ đã học khá tốt: nhóm ảnh ngược sáng lên tám mươi ba phần trăm, số minh hoạ. Nhưng robot không chỉ cần mô hình đúng, mà còn phải chạy kịp. Nhưng nó vẫn chạy bốn mươi lăm mili giây mỗi khung, mà robot cần ba mươi khung mỗi giây, tức mỗi khung chỉ có ba mươi ba phẩy ba mili giây. Robot chạy một phẩy năm mét mỗi giây.

Một trăm mili giây là mười lăm xăng-ti-mét; phần thừa mười một phẩy bảy mili giây cũng là gần hai xăng-ti-mét đi mà chưa kịp nhìn khung mới. Mô hình tốt mà chậm thì như tài xế giỏi mà phản xạ chậm vậy đó. Phải nén nó. Nén mà không để tụt độ phủ.

Nhóm hiếm là chỗ dễ mất nhất. Ba mươi hertz cho mỗi khung ba mươi ba phẩy ba mili giây. Mô hình bốn mươi lăm mili giây chỉ chạy được khoảng hai mươi hai khung mỗi giây, rơi mất tám khung. Và phải đo trên thiết bị đích, tính cả tiền xử lý ảnh lẫn hậu xử lý như NMS, chứ không chỉ phần mạng.

Quantization là lưu trọng số bằng số nguyên tám bit thay vì số thực ba mươi hai bit. Thang s bằng giá trị lớn nhất chia một trăm hai mươi bảy, vì tám bit có tầm từ âm một trăm hai mươi bảy đến một trăm hai mươi bảy. Giá trị lớn nhất bằng một thì s bằng không phẩy không không bảy tám bảy. Với x bằng không phẩy ba, q là ba mươi tám; khôi phục lại được không phẩy hai chín chín hai, lệch chưa tới một phần nghìn.

Bộ nhớ giảm bốn lần. Activation cũng được quantization, với thang s đo trên ảnh mẫu, và phép nhân số nguyên nhanh hơn trên GPU. Bạn thử nhé.

Vẫn s bằng không phẩy không không bảy tám bảy: quantization x bằng không phẩy bảy mươi lăm, tìm q rồi giá trị khôi phục. Chia ra chín mươi lăm phẩy hai lăm, q bằng chín mươi lăm, khôi phục được khoảng không phẩy bảy trăm bốn mươi tám, lệch chừng hai phần nghìn. PTQ quantization sau khi đã huấn luyện, rất nhanh nhưng có thể mất điểm. QAT cho thêm vài epoch để bù.

Với EfficientNet, PTQ rớt từ bảy mươi sáu phẩy tám lăm xuống bảy mươi hai phẩy không sáu, còn QAT giữ bảy mươi sáu phẩy chín lăm.

Có một bước hay bị quên: hiệu chuẩn. Thang s của activation lấy từ ảnh mẫu; nếu mẫu toàn ảnh nắng đều, thang sẽ sai với ảnh ngược sáng. Nên mẫu phải gồm cả ảnh ngược sáng. Pruning bỏ những trọng số hoặc kênh có giá trị tuyệt đối nhỏ nhất, rồi fine-tuning lại.

Cắt từng trọng số cho ma trận thưa, giảm bộ nhớ nhưng GPU vẫn nhân cả ma trận. Cắt cả kênh mới làm ma trận nhỏ lại và giảm độ trễ. Con số hai trăm bốn mươi xuống sáu phẩy chín MB của AlexNet là nhờ pruning kết hợp quantization và mã hoá, chứ không riêng pruning.

Ensemble chạy chậm gấp mấy lần, nên ta cho nó làm thầy: mô hình nhỏ, gọi là trò, học từ đầu ra mềm của thầy.

Đó là chỗ ensemble thật sự có ích: làm thầy, không phải chạy trên robot. Với logit hai, một, không phẩy một, nhiệt độ T bằng một cho không phẩy sáu năm chín, hai bốn hai, không chín chín.

Nâng T lên ba, đầu ra mềm hẳn: bốn bốn năm, ba một chín, hai ba sáu. Trò thấy người đi bộ giống người đi xe đạp hơn cột đèn. Mất mát distillation là độ phân kỳ KL giữa thầy và trò ở nhiệt độ T, bằng không khi hai phân phối trùng, cộng CE với nhãn thật. Alpha cân bằng hai hạng tử, còn T bình phương giữ cho gradient không nhỏ đi.

Xuất mô hình sang ONNX, rồi TensorRT biên dịch thành engine tối ưu cho đúng GPU đích. Lệnh trtexec làm việc đó; thêm cờ fp16 hoặc int8 kèm tệp hiệu chuẩn. Chạy thử mười đến hai mươi lần để làm nóng GPU rồi mới đo, và báo p50, trung vị, cùng p95, tức chín mươi lăm phần trăm khung nhanh hơn mức đó. Robot phải kịp cả khung chậm, nên p chín mươi lăm mới so với ngân sách.

Minh biên dịch FP16 bằng TensorRT. P chín mươi lăm của mô hình rơi từ bốn mươi lăm xuống hai mươi lăm mili giây, độ phủ nhóm ngược sáng vẫn tám mươi ba. Rồi Minh thử INT8.

GPT trả lời trên màn hình: INT8 giảm bộ nhớ bốn lần, độ phủ giữ nguyên, khỏi đo lại luôn. Bằng chứng đâu? Mình chưa thấy ai đo độ phủ nhóm ngược sáng sau INT8. Câu hỏi cho bạn.

Sau INT8, mAP chung giảm không phẩy năm điểm, độ trễ còn mười lăm mili giây. Cần kiểm tra thêm gì?

Đáp án B: đo độ phủ theo nhóm, nhất là nhóm ngược sáng. Số chung che nhóm hiếm, và quantization thường hại nhóm ít mẫu như ảnh ngược sáng nhiều hơn; hiệu chuẩn cũng phải có ảnh ngược sáng. GPT sai rồi. Độ phủ không tự giữ nguyên, phải đo.

Mình hiệu chuẩn bằng ảnh ngược sáng rồi đo lại theo nhóm: nhóm ngược sáng tám mươi hai, mất một điểm. Mười lăm là p chín mươi lăm của riêng mô hình. Còn mười tám phẩy ba mili giây cho phần còn lại mà mình chưa đo, và box ra vẫn là pixel.

---

## 10. 10. Tổng kết
**File:** 12_10. Tổng kết.mp4 | **Duration:** PT3M19S

Ta đã đi hết tám chặng.

Câu hỏi chung của cả bài là: mô hình chưa tốt thì sửa gì? Mỗi chặng trả lời bằng một triệu chứng, một đòn bẩy, và một cách đo để biết đòn bẩy đó có thật sự giúp. Nhãn ít thì tinh chỉnh backbone đã tiền huấn luyện, thêm nhãn giả. Quá khớp thì chính quy hoá và dừng sớm.

Số tổng đẹp mà nhóm yếu thì đọc theo nhóm, kèm khoảng tin cậy. Siêu tham số thì warmup, cosine và tìm ngẫu nhiên theo thang log. Nền lấn át mất mát thì focal loss, trọng số lớp, mẫu khó. Mất ổn định thì AdamW, cắt gradient, BF16, EMA.

Chọn chiến lược thì theo ngân sách và mỗi lần một thay đổi. Cuối cùng chạy chậm thì nén, bằng TensorRT, quantization, distillation. Mô hình học đúng, đo đúng, chạy kịp.

Và có một việc nợ Minh đã ghi từ Chặng bảy: sau khi bật nhiều kỹ thuật cùng lúc, cần thử bỏ từng cái để biết cái nào thật sự đóng góp. Khi bạn gặp một mô hình chạy chưa tốt, hãy đi theo triệu chứng. Chưa biết yếu ở đâu thì đo theo nhóm trước. Nhãn ít thì fine-tuning với tốc độ học từng lớp, thêm nhãn giả, và đo trên tập kiểm định.

Huấn luyện thấp mà kiểm định cao thì chính quy hoá và dừng sớm. Nhóm hiếm kém thì focal loss và trọng số lớp, đo nhóm yếu có tăng mà nhóm khác không giảm. Loss nhảy hay hết bộ nhớ thì cắt gradient, BF16. Chậm thì nén, đo p chín mươi lăm.

Còn ba câu hỏi thật chưa trả lời: đo độ trễ đầu đến cuối trên robot, ngưỡng vận hành nào và chấp nhận phanh nhầm bao nhiêu, và thêm mẫu cho nhóm hiếm như ngược sáng và mưa để khoảng tin cậy hẹp lại. Trên sơ đồ pipeline, khối nhận thức giờ đã có mô hình huấn luyện được và nén được. Nhưng đầu ra của nó vẫn là pixel. Mô hình của mình trả lời bằng pixel, mà lệnh phanh cần mét.

Muốn ra mét mình phải biết camera gắn ở đâu, nhìn hướng nào, và khung hình chụp lúc nào so với LiDAR. Đó là Buổi sáu. Muốn đào sâu, bạn đọc bài A Recipe của Karpathy và hai bài gốc về distillation và quantization. Minh tra cứu nhiều chỗ, và có sáu chỗ câu trả lời sai, nhưng lần nào Minh cũng tự kiểm lại.

Giữ thói quen đó nhé.

Hẹn gặp bạn ở Buổi sáu: từ pixel ra mét. Bốn câu về nhà.

Một: s bằng không phẩy không không bảy tám bảy, quantization x bằng không phẩy một, tìm q và x mũ.

Hai: p chín mươi lăm hai mươi lăm và mười lăm mili giây chạy tối đa mấy hertz?

Ba: nhóm sương mù sáu trăm mẫu, độ phủ tám mươi phần trăm, khoảng tin cậy cộng trừ bao nhiêu điểm?

Bốn: focal loss gamma bằng hai, hệ số một trừ p t mũ gamma tại p t bằng không phẩy chín và không phẩy một? Đáp án trên hình. Chú ý hai mươi lăm và mười lăm chỉ là của mô hình, chưa tính tiền và hậu xử lý. Với focal loss, ô nền dễ bị nhân với không phẩy không một, còn ô người khó vẫn giữ không phẩy tám mốt.

Mô hình học đúng, đo đúng, chạy kịp: đó là đích của cả tám chặng. Hẹn gặp bạn ở Buổi sáu.

---