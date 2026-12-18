# Day 16: Neural Network Foundation

> Khóa: AI.20K - cohort 5 (L3-4) · Track 4 · Perception
> Buổi: CS01 · Thứ 2 30/11/2026 · Sáng 09:00 - 13:00
> Nguồn: aithucchien.vinuni.edu.vn (crawl transcript video để học với NotebookLM)

## Mục lục Day 16

- [1. Robot dừng trước một cái biển báo] (#-1) — 03:20
- [2. Học từ dữ liệu là gì?] (#-2) — 04:52
- [3. Bên trong mạng: nơ-ron, lớp, kích hoạt] (#-3) — 09:52
- [4. Đo mức sai: hàm mất mát] (#-4) — 06:03
- [5. Đi hướng nào để bớt sai: hạ gradient] (#-5) — 08:30
- [6. Công tắc nào ảnh hưởng bao nhiêu: lan truyền ngược] (#-6) — 10:09
- [7. Huấn luyện thật: lô, bộ tối ưu, quá khớp] (#-7) — 10:05
- [8. Robot tự học ranh giới] (#-8) — 03:54

Slide bài giảng: 0 Pages (không có nội dung). Lab Assignment: 0 questions (trống).
Nội dung chính nằm ở 8 video dưới đây (transcript đầy đủ).

---

## 1. 1. Robot dừng trước một cái biển báo
**Video:** 03_1. Robot dừng trước một cái biển báo.mp4 | **Thời lượng:** PT3M21S

Bảy giờ bốn mươi lăm sáng thứ Hai. Trên vỉa hè khuôn viên trường, robot giao hàng R-07 đang chở một gói bưu phẩm tới tủ khoá. Đột nhiên robot phanh gấp. Trước mặt nó không có ai cả, chỉ có một cái biển báo.

Nhưng màn hình của robot ghi: người đi bộ. Vài giây sau, một em bé đeo cặp chạy băng qua.

Lần này thì ngược lại: robot không nhận ra em là người, và phanh rất muộn. May mà em đã qua an toàn. Một lỗi làm trễ chuyến. Lỗi kia có thể gây tai nạn.

Lạ thật. Xe tự lái ngoài phố nhận ra người đi bộ ngay cả lúc đêm mưa. Cánh tay robot trong nhà máy gắp đúng từng cái hộp. Còn ChatGPT thì viết code giúp mình mỗi ngày.

Ai cũng nói: AI thông minh vì nó học từ dữ liệu. Nhưng học là học thế nào? Một cái máy thì đọc dữ liệu kiểu gì, để từ chỗ sai trở thành đúng? Phase 1, mình gọi API của GPT cả chục nghìn lần, mà chưa một lần mở chiếc hộp đó ra xem bên trong có gì.

Chào Minh, ngày đầu vào nhóm robot mà R-07 đã cho em xem hai lỗi rồi nhỉ. Em lại đây xem nó đang quyết định thế nào.

Đây là luật của R-07: vật cao từ một mét rưỡi tới hai mét, rộng dưới tám mươi phân, thì là người. Luật này do nhóm cũ viết tay. À, vậy bạn Mai chỉ cao một mét mốt nên bị loại. Còn cái biển báo cao một mét bảy, mảnh, nên lọt vào vùng người.

Để em thêm luật cho trẻ em. Ơ, thêm luật trẻ em xong thì cái thùng rác, cây cọc tiêu, cả chiếc xe máy đỗ lại thành người. Sửa chỗ này thì hỏng chỗ khác. Đúng rồi.

Thôi đừng viết luật nữa.

Mục tiêu hôm nay của em: đến năm giờ chiều, cho R-07 tự học cách phân biệt từ dữ liệu. Nhưng trước tiên, em phải hiểu học nghĩa là gì. Cho robot tự học. Vậy trước hết, học khác viết luật ở chỗ nào?

Người ta hay nói mạng nơ-ron. Bên trong nó thật ra là những phép tính gì? Muốn học từ cái sai thì phải đo được mình sai bao nhiêu. Rồi phải biết sửa theo hướng nào cho bớt sai.

Mà GPT có hàng tỉ tham số. Làm sao biết mỗi tham số phải sửa bao nhiêu? Và khi huấn luyện thật thì vòng lặp chạy thế nào? Minh ghi sáu câu hỏi ấy vào sổ, theo đúng thứ tự cần trả lời.

Đó cũng là con đường của buổi học hôm nay. Đây là bản đồ của buổi hôm nay, sáu chặng.

Một: học là gì.

Hai: bên trong mạng.

Ba: đo mức sai.

Bốn: đi hướng nào cho bớt sai.

Năm: lan truyền ngược, tính gradient cho hàng triệu tham số.

Sáu: huấn luyện thật.

Đó là Track bốn, buổi một: mạng nơ-ron và huấn luyện. Bài này nhiều toán, nên ta sẽ đi chậm, mỗi công thức đều có một ví dụ bằng số. Minh không bắt đầu từ số không. Mô hình ngôn ngữ lớn gọi qua API ở Phase một là một mạng nơ-ron đã huấn luyện.

Vector embedding trong RAG là đầu ra của mạng. Còn thói quen đánh giá trên tập riêng sẽ quay lại ở chặng sáu. Hôm nay ta mở chiếc hộp đen đó ra. Cùng một cách huấn luyện dùng cho LLM, cho bộ phát hiện vật thể, và cho chính sách điều khiển robot học bắt chước.

---

## 2. 2. Học từ dữ liệu là gì?
**Video:** 04_2. Học từ dữ liệu là gì?.mp4 | **Thời lượng:** PT4M53S

Chặng một.

Minh mở nhật ký của R-07: mỗi vật thể robot gặp đều được đo chiều rộng, chiều cao, và có người gán nhãn là người hay không phải người.

Đặt lên một biểu đồ: trục ngang là chiều rộng, trục dọc là chiều cao.

Chấm xanh là người, ô vuông xám là các thứ khác: cột điện, biển báo, thùng rác, xe đạp đỗ. Luật viết tay là một hình chữ nhật cố định. Bạn Mai và một em nhỏ khác nằm dưới hình chữ nhật. Người cầm ô thì quá rộng.

Còn cái biển báo lại nằm gọn bên trong. Ba lần bỏ sót, một lần nhận nhầm. Thêm một hình chữ nhật cho trẻ em thì thùng rác, cọc tiêu và xe máy đỗ lại bị kéo vào. Dữ liệu thật không xếp thành hình chữ nhật.

Mỗi luật mới sửa một lỗi và sinh ra lỗi khác. Thay vì viết luật, ta đổi cách nghĩ.

Hãy hình dung một chiếc máy: bên trái nhận vào số đo của vật thể, bên phải trả ra một con số, mức giống người. Đưa bạn Mai vào. Kim chỉ "không phải người".

Nhưng nhãn do con người gán thì ghi: đây là người. Máy đang sai. Mặt trước máy có các công tắc. Vặn công tắc thì kim đổi theo.

Học, nói gọn lại, là tìm vị trí của các công tắc sao cho câu trả lời khớp với nhãn, không chỉ cho bạn Mai mà cho mọi vật thể.

Viết bằng ký hiệu: ŷ bằng f của x, với tham số θ. x là đầu vào, ŷ là dự đoán, còn θ chính là các công tắc, hay còn gọi là tham số. Người không vặn công tắc bằng tay; thuật toán tự vặn. Chiếc máy học theo một vòng lặp năm bước, gọi là học có giám sát, vì mỗi mẫu dữ liệu đều có sẵn đáp án do con người gán.

Bước một: lấy dữ liệu.

Mỗi mẫu là một cặp (x, y): x là đầu vào, như chiều rộng và chiều cao của vật thể, còn y là nhãn đúng do người gán.

Bước hai: cho x chạy qua mô hình f với các công tắc θ. Đi từ đầu vào ra tới dự đoán như vậy gọi là truyền xuôi.

Bước ba: mô hình trả ra dự đoán ŷ; dấu mũ để phân biệt với nhãn đúng.

Bước bốn: so ŷ với y, ra một con số gọi là mất mát L. Mất mát càng lớn, mô hình càng sai.

Bước năm: vặn các công tắc theo hướng làm mất mát giảm: θ ← θ − η∇L. Trong đó η là tốc độ học, mỗi lần vặn một đoạn dài bao nhiêu. Còn ∇L là gradient, cho biết vặn theo hướng nào; ta sẽ học kỹ ở chặng bốn. Rồi lặp lại, hàng nghìn, hàng triệu lần, cho tới khi mất mát đủ nhỏ.

Đây là câu trả lời đầu tiên cho thắc mắc của Minh: xe tự lái, robot học bắt chước, hay GPT đều chạy đúng vòng lặp này. Chỉ khác mô hình f, dữ liệu và cách đo mất mát.

Mục tiêu của huấn luyện viết thành công thức: θ* = argmin L(θ). θ* là bộ công tắc tốt nhất ta đang đi tìm.

Còn argmin đọc là: giá trị của θ làm cho L nhỏ nhất.

Mất mát tính bằng công thức: L(θ) = (1/N) Σ ℓ(f_θ(xᵢ), yᵢ). Trong đó ℓ là sai số của một mẫu. Σ là phép cộng nhiều số, từ mẫu thứ nhất đến mẫu thứ N.

Rồi nhân với một phần N, tức chia cho N: L là trung bình sai số của cả tập dữ liệu. Ví dụ ba mẫu, N bằng ba, với sai số 0,2, 0,5 và 0,8.

Bước một, cộng lại: 0,2 cộng 0,5 bằng 0,7, cộng 0,8 được 1,5.

Bước hai, chia cho ba: 1,5 chia ba bằng 0,5. Vậy mất mát L bằng 0,5; huấn luyện là làm con số này nhỏ dần. Cuối cùng, phân biệt hai loại con số. Tham số, gồm trọng số W và hệ số tự do b, do máy tự chỉnh.

Siêu tham số, như tốc độ học η, số lớp, kích thước lô, do người chọn trước khi huấn luyện.

Câu hỏi nhanh: trong bốn đại lượng này, hai cái nào do người chọn trước khi huấn luyện? Dừng lại vài giây nhé.

Đáp án là B và C: tốc độ học và số lớp. Trọng số W và hệ số tự do b là tham số, thuật toán tự điều chỉnh. Còn tốc độ học và số lớp thì phải chọn trước, rồi thử trên một tập dữ liệu riêng. Chặng một xong.

Giờ Minh mở chiếc máy ra, xem bên trong có gì.

---

## 3. 3. Bên trong mạng: nơ-ron, lớp, kích hoạt
**Video:** 05_3. Bên trong mạng: nơ-ron, lớp, kích hoạt.mp4 | **Thời lượng:** PT9M52S

Chặng hai.

Minh mở nắp chiếc máy ra: bên trong là hàng trăm cái nút tròn nối với nhau, mỗi nút là một nơ-ron. Ta phóng to vào một nút.

Một nơ-ron làm ba việc: nhân, cộng, rồi bẻ cong. Ta bắt đầu với nhân và cộng. Đầu vào là số đo của anh Tuấn. x₁ là chiều rộng, 0,5 mét.

x₂ là chiều cao, 1,7 mét. Mỗi đầu vào đi qua một cạnh có trọng số. w₁ bằng −3, w₂ bằng hai, và hệ số tự do b bằng −1. Ta chọn tay các số này cho dễ tính.

Nơ-ron tính s theo công thức: s = w₁x₁ + w₂x₂ + b. Nghĩa là nhân từng đầu vào với trọng số, cộng lại, rồi cộng hệ số tự do.

Tích thứ nhất: trừ ba nhân 0,5 bằng trừ 1,5.

Tích thứ hai: hai nhân 1,7 bằng 3,4.

Cộng lại: trừ 1,5 cộng 3,4 bằng 1,9. Cộng thêm hệ số tự do trừ một, được 0,9. Vậy s bằng 0,9. Trọng số cho biết đầu vào nào quan trọng,

dấu cho biết kéo về phía nào: chiều cao kéo kết quả lên, chiều rộng kéo xuống. Con số s có thể là số bất kỳ. Để đọc nó như một mức độ từ không tới một, nơ-ron đưa s qua hàm kích hoạt. Ở đây là hàm sigmoid, hình chữ S.

Công thức: h = σ(s) = 1 / (1 + e^(−s)). Xích-ma là tên hàm sigmoid, hát là đầu ra của nơ-ron. Chữ e là hằng số khoảng 2,718. Ét càng lớn thì e mũ âm ét càng nhỏ, nên hát càng gần một.

Thay ét bằng 0,9.

Bước một: e mũ âm 0,9 khoảng 0,41.

Bước hai: một cộng 0,41 bằng 1,41.

Bước ba: một chia 1,41 được 0,71. Vậy anh Tuấn giống người bảy mươi mốt phần trăm. Giờ thử cái biển báo, rộng 0,25, cao 1,7. Ét bằng trừ ba nhân 0,25, cộng hai nhân 1,7,

trừ một: trừ 0,75 cộng 3,4 trừ một, bằng 1,65. Qua sigmoid được 0,84. Biển báo còn giống người hơn cả anh Tuấn! Vì trọng số do ta chọn tay, nên đó chỉ là một luật viết tay khác.

Việc của huấn luyện là tìm w và b tốt từ dữ liệu.

Và nhớ: một nơ-ron vẫn chỉ cắt bằng một đường thẳng, đường s bằng không. Một nơ-ron thì còn yếu, nên ta xếp nhiều nơ-ron cạnh nhau, cùng đọc một đầu vào. Đó là một lớp. Ta gom trọng số thành ma trận W viết hoa,

mỗi hàng là trọng số của một nơ-ron: hàng một là trừ ba và hai, hàng hai là một và một, hàng ba là trừ hai và 0,5.

Công thức cho cả lớp: s = Wx + b,

với x là hai số 0,5 và 1,7, còn b là ba số: trừ một, không, và trừ một.

Hàng một chính là nơ-ron vừa rồi: trừ ba nhân 0,5, cộng hai nhân 1,7, trừ một, ra 0,9.

Hàng hai: một nhân 0,5 bằng 0,5, một nhân 1,7 bằng 1,7, cộng hệ số không, được 2,2.

Hàng ba: trừ hai nhân 0,5 bằng trừ một, 0,5 nhân 1,7 bằng 0,85. Trừ một, cộng 0,85, trừ một nữa, được trừ 1,15.

Lớp ẩn thường dùng hàm ReLU: ReLU(s) = max(0, s). Số dương giữ nguyên, số âm thành không.

Vậy 0,9 và 2,2 giữ nguyên, trừ 1,15 thành không: h bằng 0,9, 2,2, và không. Lớp này có sáu trọng số và ba hệ số tự do, tổng cộng chín tham số. Nối nhiều lớp như vậy, ta có một MLP, mạng nơ-ron nhiều lớp.

Câu hỏi: xếp mười lớp chỉ gồm phép W nhân x cộng b, không có hàm kích hoạt nào ở giữa. Mạng đó biểu diễn được gì hơn một lớp?

Đáp án A: hàm cong phức tạp hơn.

Đáp án B: vẫn chỉ là một phép biến đổi tuyến tính.

Đáp án C: chính xác hơn khi có thêm dữ liệu. Đáp án B. Mười lớp tuyến tính chồng lên nhau vẫn chỉ là một phép biến đổi tuyến tính. Ta kiểm tra bằng đại số ngay sau đây.

Ta kiểm tra bằng đại số. Lớp một cho W₁x + b₁.

Lớp hai lấy kết quả đó làm đầu vào: W₂(W₁x + b₁) + b₂.

Bước một: nhân W₂ vào từng số hạng trong ngoặc: W₂W₁x + W₂b₁ + b₂.

Bước hai: hai số hạng đầu có chung x, ta gom lại: (W₂W₁)x + (W₂b₁ + b₂). Cụm đầu là ma trận mới W′, cụm sau là vectơ mới b′.

Hai lớp gộp lại chỉ còn W′x + b′: đúng một lớp.

Ví dụ số: lớp một chỉ nhân đôi, lớp hai chỉ nhân ba.

Số một qua lớp một thành hai, qua lớp hai thành sáu: cả hai lớp gộp lại là một lớp nhân sáu.

Với robot: mạng tuyến tính chỉ vẽ được một đường thẳng chia người với không phải người, gọi là ranh giới quyết định. Bạn Mai và biển báo luôn bị phân sai.

Xen hàm kích hoạt phi tuyến vào giữa các lớp thì không gộp được nữa: ranh giới uốn cong, ôm lấy vùng của người. Chỗ bẻ cong nhỏ bé ấy làm mạng sâu trở nên mạnh. Ba hàm kích hoạt bạn sẽ gặp hoài.

Thứ nhất là ReLU, max(0, s): ét bằng trừ hai ra không, ét bằng hai ra hai. Rất rẻ, nên là mặc định cho lớp ẩn. Thứ hai là sigmoid, ép mọi số vào khoảng không tới một,

đọc như xác suất: ét bằng hai cho khoảng 0,88.

Thứ ba là tanh, hình chữ S đi từ trừ một tới một: ét bằng hai cho khoảng 0,96.

Lớp cuối chọn theo bài toán: có hay không thì dùng sigmoid, nhiều lớp thì dùng softmax, còn dự đoán con số như khoảng cách thì không cần kích hoạt.

R-07 còn phải nhường xe đạp kiểu khác, nên lớp ra có ba nút: người đi bộ, xe đạp và cột. Mỗi nút cho một điểm số thô, gọi là logit.

Mạng nhiều lớp của nhóm cho bạn Mai: người đi bộ hai, xe đạp một, cột 0,1. Điểm số thô chưa phải xác suất, vì không cộng lại bằng một và có thể âm. Hàm biến chúng thành xác suất là softmax.

Công thức: pₖ = e^(sₖ) / Σⱼ e^(sⱼ). Ét ca là điểm số lớp thứ ca, pê ca là xác suất của lớp đó.

Bước một: lấy e mũ từng điểm số, để mọi số đều dương: e mũ hai khoảng 7,389, e mũ một khoảng 2,718, e mũ 0,1 khoảng 1,105.

Bước hai: cộng ba số lại: 7,389 cộng 2,718 cộng 1,105 bằng 11,212.

Bước ba: chia từng số cho tổng. 7,389 chia 11,212 được 0,659. 2,718 chia cho tổng được 0,242, và 1,105 chia cho tổng được 0,099.

Cộng lại: 0,659 cộng 0,242 cộng 0,099 bằng đúng một.

Robot đọc: bạn Mai là người đi bộ với xác suất sáu mươi sáu phần trăm, còn ba mươi tư phần trăm chia cho các lớp khác. Con số này sẽ theo ta sang chặng ba. Đến lượt bạn.

Vẫn nơ-ron đó: w₁ bằng âm ba, w₂ bằng hai, b bằng âm một, kích hoạt sigmoid.

Đưa bạn Mai vào: rộng 0,4 mét, cao 1,1 mét. Tính s rồi h. Bấm dừng video, lấy giấy bút ra nhé. Ta cùng giải.

Bước một: trừ ba nhân 0,4 bằng trừ 1,2.

Bước hai: hai nhân 1,1 bằng 2,2.

Bước ba: trừ 1,2 cộng 2,2 bằng một; một cộng trừ một bằng không. Vậy s bằng đúng không.

Bước bốn: e mũ âm không là e mũ không, bằng một. Một cộng một bằng hai, một chia hai bằng 0,5.

Vậy h bằng 0,5: nơ-ron chọn tay phân vân năm mươi năm mươi với bạn Mai. Chị ơi, R-07 có cả camera mà. Sao mình chỉ cho mạng hai con số rộng với cao? Cho thẳng cả bức ảnh vào không được ạ?

Câu hỏi hay đấy. Em ghi lại đi, cuối ngày mình tính thử xem cho cả bức ảnh vào thì mạng to cỡ nào. Giờ quay lại chuyện đo xem máy sai bao nhiêu đã. Chặng hai xong.

Ta đã biết trong máy có gì. Giờ cần đo nó sai bao nhiêu.

---

## 4. 4. Đo mức sai: hàm mất mát
**Video:** 06_4. Đo mức sai: hàm mất mát.mp4 | **Thời lượng:** PT6M3S

Chặng ba. Muốn máy học từ cái sai, trước hết phải đo cái sai thành một con số. Ví dụ R-07 ước lượng khoảng cách tới vật cản. Đầu ra là một số thực, nên đây gọi là bài toán hồi quy. Ba vật cản có khoảng cách thật là 5,0 mét,

3,0 mét và 2,0 mét: đó là đáp án y.

Mạng đoán 4,2 mét, 3,5 mét và 2,0 mét: đó là ŷ. Sai số mỗi vật bằng dự đoán trừ đáp án, tức ŷ trừ y.

Vật thứ nhất: 4,2 trừ 5,0, bằng âm 0,8.

Vật thứ hai: 3,5 trừ 3,0, bằng 0,5.

Vật thứ ba: 2,0 trừ 2,0, bằng không.

Cộng thẳng ba sai số được âm 0,3: lỗi âm và lỗi dương triệt tiêu nhau, nhìn như sai rất ít. Nên ta bình phương từng sai số trước khi cộng.

Công thức sai số bình phương trung bình, viết tắt là MSE: L = (1/N) Σ (ŷᵢ − yᵢ)². Xích-ma lớn là ký hiệu phép cộng nhiều số, từ mẫu thứ nhất đến mẫu thứ N. Một phần N là chia cho số mẫu, để lấy trung bình. Ở đây N bằng ba.

Bình phương từng sai số.

Vật thứ nhất: âm 0,8 nhân âm 0,8, âm nhân âm ra dương, bằng 0,64.

Vật thứ hai: 0,5 bình phương bằng 0,25.

Vật thứ ba: không bình phương bằng không.

Cộng lại: 0,64 cộng 0,25 cộng không, bằng 0,89. Chia cho ba mẫu, được khoảng 0,297, đơn vị là mét vuông.

0,64 chia 0,89, khoảng 0,72: riêng lỗi tám mươi phân chiếm bảy mươi hai phần trăm mất mát. Nên mô hình ưu tiên sửa lỗi lớn trước. Nhiều tài liệu nhân thêm một phần hai để đạo hàm gọn hơn. Chặng năm ta sẽ dùng dạng này.

Chặng ba, phần hai. Với bài toán phân loại, đầu ra của mạng không còn là một số đo như mét, mà là xác suất cho từng lớp. Ta cần một hàm mất mát mới cho loại đầu ra này. Hàm đó tên là cross-entropy.

Ý tưởng rất đơn giản: ta chỉ nhìn vào xác suất mà mạng gán cho lớp đúng, rồi biến nó thành một con số đo mức sai.

Công thức là: L = −ln p_y. Ở đây p_y là xác suất mà mạng gán cho lớp đúng, và L là mất mát. Chữ ln đọc là lô-ga-rít Nê-pe, hay lô-ga-rít tự nhiên, viết tắt là lờ-en. Nó là phép ngược của phép e mũ.

Ở đây e là một hằng số, khoảng hai phẩy bảy một tám.

Ví dụ: e mũ âm 2,303 bằng 0,1. Nên ngược lại, lô-ga-rít Nê-pe của 0,1 bằng âm 2,303. Xác suất thì luôn nhỏ hơn hoặc bằng một. Nên lô-ga-rít của nó luôn âm hoặc bằng không.

Vì vậy ta đặt thêm dấu trừ phía trước, để mất mát luôn là số dương. Bây giờ ta thử vài giá trị. Trước hết, mạng rất chắc, gán cho lớp đúng chín mươi phần trăm, tức p bằng 0,9. Ta lấy lô-ga-rít Nê-pe của 0,9, được âm 0,105.

Đổi dấu, mất mát bằng 0,105. Rất nhỏ, vì mạng chắc chắn và đúng. Tiếp theo, mạng phân vân năm mươi năm mươi, p bằng 0,5. Lô-ga-rít Nê-pe của 0,5 bằng âm 0,693.

Đổi dấu: mất mát 0,693. Cuối cùng, mạng chỉ gán cho lớp đúng mười phần trăm, p bằng 0,1. Lô-ga-rít Nê-pe của 0,1 bằng âm 2,303. Mất mát là 2,303.

Cứ chắc chắn mà sai, mất mát vọt lên rất nhanh. Quay lại bạn Mai. Ở chặng hai, mạng cho lớp người đi bộ xác suất 0,659.

Bước một: ta lấy lô-ga-rít Nê-pe của 0,659. Bấm máy tính, được âm 0,417.

Bước hai: đổi dấu. Trừ của trừ là cộng, nên mất mát bằng 0,417. Số này nhỏ, vì mạng đã khá chắc đây là người, nhưng vẫn khác không, nên còn chỗ để học. Khi chỉ có hai lớp, người hay không phải người, mạng dùng một nút sigmoid và vẫn là hàm này.

Tên gọi là cross-entropy nhị phân. Chiều nay R-07 sẽ học bằng chính nó. Và đây là một mảnh cho thắc mắc ban sáng của Minh. Mô hình GPT ở Phase một được huấn luyện để đoán từ kế tiếp bằng đúng hàm cross-entropy này.

Chỉ khác là có hàng chục nghìn lớp, mỗi lớp là một từ. Câu hỏi. Mạng gán cho lớp đúng, người đi bộ, xác suất p bằng 0,01. Biết khi p bằng 0,1 thì mất mát là 2,30.

Hỏi với 0,01, mất mát khoảng bao nhiêu?

A: khoảng 2,31.

B: khoảng 4,61.

C: khoảng 23,0.

D: khoảng 0,23. Đáp án là B. Trước hết, 0,01 bằng 0,1 nhân 0,1. Lô-ga-rít Nê-pe của một tích bằng tổng các lô-ga-rít Nê-pe.

Vậy lô-ga-rít Nê-pe của 0,01 bằng âm 2,303 cộng âm 2,303, tức âm 4,606.

Đổi dấu: mất mát bằng 4,606, khoảng 4,61.

Cứ giảm xác suất mười lần, mất mát cộng thêm 2,303: phạt tăng theo lô-ga-rít, chứ không gấp mười như đáp án C. Chặng ba xong. Ta đã có một con số L đo mức sai của cả mô hình.

Câu hỏi tiếp theo: vặn công tắc theo hướng nào để L nhỏ đi?

---

## 5. 5. Đi hướng nào để bớt sai: hạ gradient
**Video:** 07_5. Đi hướng nào để bớt sai: hạ gradient.mp4 | **Thời lượng:** PT8M30S

Chặng bốn. Hãy tưởng tượng bạn đứng trên sườn núi, sương mù dày đặc, và muốn xuống tới đáy thung lũng. Bạn không nhìn thấy đáy ở đâu. Nhưng bạn cảm được mặt đất dưới chân dốc về phía nào.

Cứ bước một bước nhỏ theo hướng dốc xuống, rồi lại cảm, rồi lại bước. Đó chính xác là cách mạng nơ-ron học. Thung lũng chính là mất mát L, vẽ theo các tham số. Mạng của R-07 có hàng chục tham số, tức một thung lũng nhiều chiều không vẽ được.

Để dễ nhìn, lấy một tham số w, với L bằng w trừ ba, tất cả bình phương. Đáy ở w bằng ba. Ta đang đứng ở w bằng một. Độ dốc dưới chân, trong toán học, gọi là đạo hàm.

Ta hiểu nó bằng cách nhích thử: nhích w một chút, xem mất mát đổi bao nhiêu. Tại w bằng một, mất mát là một trừ đi ba,

bình phương: âm hai bình phương, bằng bốn.

Nhích w lên 1,01: mất mát là âm 1,99 bình phương, được 3,9601. Độ thay đổi của w là Δw, bằng 0,01.

Độ thay đổi của mất mát là ΔL: 3,9601 trừ đi bốn, tức âm 0,0399.

Chia Δ lờ cho Δ w: âm 0,0399 chia 0,01, được âm 3,99, xấp xỉ âm bốn. Đạo hàm chính là tỉ số đó khi bước nhích gần như bằng không. Tại w bằng một, đạo hàm bằng đúng âm bốn, cũng là độ dốc của tiếp tuyến màu đỏ.

Với hàm bình phương có công thức sẵn: đạo hàm của một biểu thức bình phương là hai nhân biểu thức đó, nhân đạo hàm của biểu thức bên trong. Bên trong là w trừ ba, đạo hàm của nó bằng một. Vậy dL/dw bằng 2(w − 3).

Thay w bằng một: hai nhân, một trừ ba, bằng hai nhân âm hai, bằng âm bốn. Khớp với lần nhích thử.

Vậy quy tắc là: đi ngược dấu của đạo hàm. Đạo hàm âm thì tăng w, đạo hàm dương thì giảm w. Độ lớn cho biết dốc nhiều hay ít.

Biến quy tắc đó thành công thức, ta có hạ gradient: θ ← θ − η∇L(θ). Thê-ta là tham số, tức công tắc; trong ví dụ chỉ có một công tắc, là w. Ê-ta là tốc độ học, độ dài mỗi bước; ta chọn η bằng 0,1.

Na-bla lờ là gradient: vector các đạo hàm của mất mát theo từng tham số.

Mỗi phần tử là một đạo hàm riêng, ký hiệu chữ đê cong: độ dốc theo một công tắc khi các công tắc khác đứng yên. Ví dụ có một công tắc, nên gradient chính là đạo hàm.

Bước không: w bằng một, đạo hàm âm bốn, mất mát bằng bốn. Bước một.

Ê-ta nhân đạo hàm: 0,1 nhân âm bốn, bằng âm 0,4.

w mới bằng w cũ trừ đi bước nhảy: một trừ đi âm 0,4, tức một cộng 0,4, bằng 1,4. Chấm vàng nhảy sang 1,4.

Mất mát tại 1,4: một phẩy bốn trừ đi ba, bằng âm 1,6. Bình phương lên, được 2,56. Bước hai.

Đạo hàm tại 1,4: hai nhân, một phẩy bốn trừ đi ba, bằng hai nhân âm 1,6, bằng âm 3,2.

Bước nhảy: 0,1 nhân âm 3,2, bằng âm 0,32. w mới bằng một phẩy bốn trừ đi âm 0,32, tức 1,72.

Mất mát tại 1,72: một phẩy bảy hai bớt đi ba, bằng âm 1,28. Bình phương lên, khoảng 1,638. Bước ba.

Đạo hàm tại 1,72: hai nhân, một phẩy bảy hai trừ đi ba, bằng hai nhân âm 1,28, bằng âm 2,56.

Bước nhảy: 0,1 nhân âm 2,56, bằng âm 0,256. w mới bằng một phẩy bảy hai cộng 0,256, tức 1,976.

Mất mát tại 1,976: một phẩy chín bảy sáu trừ đi ba, bằng âm 1,024. Bình phương lên, khoảng 1,049. Đạo hàm tại đây là âm 2,048.

Để ý độ dài ba bước: 0,4, 0,32, 0,256, ngắn dần. Bước nhảy là η nhân đạo hàm, mà gần đáy thì đạo hàm nhỏ. Đến lượt bạn.

Ta đang ở bước ba: w bằng 1,976, đạo hàm bằng âm 2,048, η vẫn bằng 0,1. Hãy tính w mới ở bước bốn, rồi tính mất mát mới.

Nhắc lại: w mới bằng w cũ trừ đi η nhân đạo hàm; mất mát bằng, mở ngoặc, w trừ đi ba, đóng ngoặc, bình phương. Hãy bấm dừng video và tính. Ê-ta nhân đạo hàm bằng 0,1 nhân âm 2,048, bằng âm 0,2048. w mới bằng 1,976 trừ âm 0,2048, tức là cộng, bằng 2,1808, làm tròn 2,181.

Mất mát: hai phẩy một tám một trừ ba, bằng âm 0,819; bình phương, khoảng 0,671.

Quay về chiếc máy: mỗi bước hạ gradient là vặn công tắc một nấc, theo hướng làm kim mất mát hạ xuống. Tốc độ học là siêu tham số quan trọng bậc nhất.

Ví dụ tính tay: mất mát L = w², bắt đầu từ w bằng một. Đạo hàm của w bình phương là hai nhân w. Nên mỗi bước, w mới bằng w cũ bớt đi η nhân hai w, tức mở ngoặc, một bớt đi hai η, đóng ngoặc, nhân w cũ.

Mỗi bước w bị nhân với hệ số cố định: một trừ hai η.

Trường hợp một: η bằng 0,01. Hệ số là một bớt đi hai nhân 0,01, bằng 0,98.

w đi: một, rồi 0,98, rồi 0,96: nhích rất ít. Sau hai mươi bước, mất mát còn khoảng 0,45. Đi mãi mới tới đáy.

Trường hợp hai: η bằng 0,1. Hệ số là một trừ 0,2, bằng 0,8.

w đi: một, 0,8, 0,64, 0,51: xuống đều và nhanh. Sau hai mươi bước, mất mát nhỏ hơn một phần nghìn.

Trường hợp ba: η bằng 1,05. Hệ số là một trừ hai phẩy một, bằng âm 1,1.

w đi: một, âm 1,1, 1,21, âm 1,33.

Đổi dấu liên tục, độ lớn tăng: nhảy qua đáy, mỗi lần cao hơn. Mất mát nhân với 1,21 mỗi bước, nên sau hai mươi bước đã từ một lên khoảng bốn mươi lăm. Cứ để chạy đủ lâu, con số vượt sức chứa của máy và thành NaN.

Tóm lại: hệ số có giá trị tuyệt đối nhỏ hơn một thì w co dần về không và mạng học được; lớn hơn một thì phân kỳ. Với ví dụ này, η phải nhỏ hơn một.

Câu hỏi: bạn đang huấn luyện, mất mát cứ tăng dần rồi thành NaN sau vài trăm bước. Việc đầu tiên nên làm là gì?

A: tăng tốc độ học gấp mười lần.

B: giảm tốc độ học.

C: tăng số epoch.

D: thêm dữ liệu.

Đáp án B: giảm tốc độ học. Như trường hợp ba vừa tính, η quá lớn làm mỗi bước nhảy vượt qua đáy và rơi xa hơn, nên mất mát tăng.

Cách làm: chia η cho mười rồi chạy lại. Các lựa chọn còn lại không sửa được một bước nhảy đã quá dài. Chặng bốn xong. Với một tham số thì đạo hàm dễ tính.

Nhưng mạng thật có hàng triệu tham số, nối với nhau qua nhiều lớp. Tính đạo hàm cho từng cái thế nào đây?

---

## 6. 6. Công tắc nào ảnh hưởng bao nhiêu: lan truyền ngược
**Video:** 08_6. Công tắc nào ảnh hưởng bao nhiêu: lan truyền ngược.mp4 | **Thời lượng:** PT10M9S

Một triệu tham số thì đừng sợ. Mình bắt đầu từ mạng nhỏ nhất có thể, chỉ hai trọng số thôi. Em tính truyền xuôi trước đi. Mạng chỉ có một đầu vào x bằng 2. Nhãn đúng, tức đáp án mong muốn, ký hiệu y, bằng 1.

Bước một: nhân đầu vào với trọng số thứ nhất, s = w₁x. Với w₁ bằng 0,5, s bằng 0,5 nhân 2, bằng 1.

Bước hai: qua hàm ReLU, h = ReLU(s), tức max giữa không và s. s bằng một, là số dương, nên h bằng 1.

Bước ba: nhân với trọng số thứ hai, ŷ = w₂h. Với w₂ bằng 3, ŷ bằng 3 nhân 1, bằng 3.

Bước bốn: đo mức sai bằng hàm mất mát L = ½(ŷ − y)².

Thay số: ba trừ một bằng hai. Hai bình phương bằng bốn. Một phần hai nhân bốn bằng hai.

Mất mát L bằng 2: sai khá nhiều.

Câu hỏi bây giờ: nếu vặn nhẹ w₁, mất mát thay đổi bao nhiêu? Trọng số w₁ nằm tận đầu chuỗi, cách L ba bước.

Ta dùng ý quen thuộc: chuỗi bánh răng. Tỉ số cả chuỗi bằng tích các tỉ số từng cặp răng. Đó là quy tắc chuỗi.

Đạo hàm riêng của L theo w₁ bằng tích bốn tỉ số: ∂L/∂ŷ, nhân ∂ŷ/∂h, nhân ∂h/∂s, nhân ∂s/∂w₁.

Tỉ số thứ nhất, từ mất mát về ŷ: đạo hàm của một bình phương là hai nhân chính số trong ngoặc. Hai nhân một phần hai bằng một, nên còn ŷ trừ y, đó là lý do có hệ số một phần hai.

Thay số: ba trừ một bằng 2. Tỉ số thứ hai, từ ŷ về h. Vì ŷ bằng w₂ nhân h, nên tỉ số bằng w₂, tức 3. Tỉ số thứ ba, từ h về s.

Khi s dương, ReLU là đường thẳng đi lên đều, độ dốc bằng một. Ở đây s bằng một, nên tỉ số là 1. Tỉ số thứ tư, từ s về w₁. Vì s bằng w₁ nhân x, tỉ số là x, bằng 2.

Giờ nhân cả chuỗi, từ cuối về đầu. Bắt đầu với 2, nhân 3 được 6, nhân 1 vẫn là 6. Nhân với 2, được 12.

Vậy đạo hàm riêng của L theo w₁ bằng 12: vặn w₁ thêm một chút, mất mát tăng gấp mười hai lần chừng đó.

Kiểm tra: tăng w₁ thêm 0,001, chạy lại cả mạng, mất mát tăng 12,02 lần mức đó.

Gần 12: khớp. Khác bánh răng thật, các tỉ số chỉ đúng tại điểm đang đứng.

Và nếu s âm, ReLU có độ dốc bằng không: bánh nhả khớp, gradient không truyền qua được.

Giờ ta lớn hơn một chút: mạng hai, hai, một. Hai đầu vào, một lớp ẩn hai nơ-ron dùng ReLU, một đầu ra, không có hệ số tự do b. Đầu vào x₁ bằng 1, x₂ bằng 2, nhãn y bằng 1. Nút ẩn thứ nhất lấy tổng có trọng số của hai đầu vào.

0,5 nhân 1 bằng 0,5. 0,5 nhân 2 bằng 1. Cộng lại, s₁ bằng 1,5.

Nút ẩn thứ hai làm tương tự, trọng số thứ hai là 0,25: 0,5 nhân một bằng 0,5, 0,25 nhân hai cũng bằng 0,5. Cộng lại, s₂ bằng 1. Cả hai dương, ReLU giữ nguyên.

Nút ra cũng là tổng có trọng số: một nhân 1,5 bằng 1,5, 0,5 nhân một bằng 0,5. Cộng lại, dự đoán ŷ bằng 2.

Mất mát: hai trừ một bằng một, bình phương vẫn là một, nhân một phần hai, L bằng 0,5. Mạng đoán quá tay. Với sáu trọng số, nhích cái nào thì mất mát đổi nhiều nhất?

Lan truyền ngược bắt đầu từ cuối, và đo một thứ gọi là độ nhạy: nhích một con số lên một chút thì mất mát đổi bao nhiêu.

Bước một, tại đầu ra: ∂L/∂ŷ = ŷ − y. Hai trừ một bằng 1. Nhích ŷ lên một chút thì mất mát tăng bằng chừng đó.

Bước hai, hai trọng số lớp ra: lấy độ nhạy ở đầu ra nhân với giá trị nút ẩn mà cạnh xuất phát.

Cạnh trên: một nhân 1,5 bằng 1,5.

Cạnh dưới: một nhân một bằng một. Tín hiệu lớn hơn thì nhạy hơn.

Bước ba, về lớp ẩn: lấy độ nhạy ở đầu ra nhân với trọng số của cạnh đi ra khỏi nút ẩn.

Nút ẩn một: một nhân một bằng một.

Nút ẩn hai: một nhân 0,5 bằng 0,5. Cả hai đang dương nên qua ReLU giữ nguyên.

Bước bốn, bốn trọng số lớp một: lấy độ nhạy của nút ẩn mà cạnh đi vào, nhân với giá trị đầu vào mà cạnh xuất phát.

Hàng một, nút ẩn một: một nhân một bằng một, và một nhân hai bằng hai.

Hàng hai, nút ẩn hai, độ nhạy 0,5: 0,5 nhân một bằng 0,5, và 0,5 nhân hai bằng một.

Một quy tắc lặp lại: gradient của cạnh bằng gradient ở đầu mũi tên, phía đầu ra, nhân giá trị ở gốc mũi tên, phía đầu vào.

Đây là độ nhạy, không phải chia bánh: hai cạnh lớp ra là 1,5 và một, cộng được 2,5. Câu hỏi. Giả sử trọng số từ nút ẩn hai tới đầu ra, ký hiệu W⁽²⁾₂, bằng không. Khi đó gradient tại nút ẩn hai, tức ∂L/∂s₂, bằng bao nhiêu?

Bốn lựa chọn.

A: 0,5.

B: 1.

C: 0.

D: không tính được. Hãy dùng đúng quy tắc vừa học. Đáp án là C. Ta lấy độ nhạy ở đầu ra, nhân với trọng số của cạnh đi ra khỏi

nút ẩn hai: ∂L/∂ŷ nhân W⁽²⁾₂.

Thay số: một nhân không bằng 0. Nút ẩn hai lúc này không ảnh hưởng gì tới đầu ra, nên nhích nó cũng chẳng đổi được mất mát. Vì thế hai cạnh đi vào nút ẩn hai cũng có gradient bằng không. Gradient chỉ chảy theo những đường có ảnh hưởng tới đầu ra.

Có gradient rồi, ta cập nhật như ở chặng bốn: θ ← θ − η · gradient, với η bằng 0,1.

Làm mẫu: một trừ đi 0,1 nhân 1,5 còn 0,85.

Đến lượt bạn: tính trọng số mới của hai cạnh tô vàng. Cạnh thứ nhất, W⁽¹⁾₁₂, đang bằng 0,5, gradient hai. Cạnh thứ hai, W⁽¹⁾₂₂, đang bằng 0,25, gradient một. Dùng η bằng 0,1.

Bấm dừng video nhé.

Cạnh thứ nhất: 0,1 nhân hai bằng 0,2, 0,5 trừ 0,2 còn 0,3.

Cạnh thứ hai: 0,1 nhân một bằng 0,1, 0,25 trừ 0,1 còn 0,15. Bốn cạnh còn lại làm tương tự. Truyền xuôi lại.

Nút ẩn thứ nhất: 0,4 cộng 0,3 nhân hai, bằng một.

Nút ẩn thứ hai: 0,45 cộng 0,15 nhân hai, bằng 0,75.

Nút ra: 0,85 nhân một cộng 0,4 nhân 0,75, bằng 1,15.

Mất mát: 0,15 bình phương là 0,0225, nhân một phần hai, còn khoảng 0,011, so với 0,5. Chỉ một bước! Nhưng đó chỉ là một mẫu. Cả tập có hàng nghìn mẫu, mỗi mẫu kéo các công tắc một hướng, nên cần hàng nghìn bước.

Câu hỏi. Cách kiểm tra ở cảnh bánh răng là nhích một tham số rồi chạy lại cả mạng để đo. Nếu mạng có một triệu tham số mà tính gradient theo cách đó, cần khoảng bao nhiêu lượt truyền xuôi? Bốn lựa chọn.

A: một lượt.

B: hai lượt.

C: khoảng một triệu lượt.

D: khoảng một nghìn lượt. Đáp án C. Một lượt gốc để biết mất mát ban đầu,

rồi mỗi tham số một lượt nữa để đo khi nó nhích một chút: một cộng một triệu, là một triệu lẻ một lượt. Với mạng hàng tỉ tham số như GPT, như vậy là không thể.

Lan truyền ngược giải quyết đúng vấn đề này: một lượt xuôi, một lượt ngược là có mọi gradient, cỡ hai đến ba lần chi phí một lượt xuôi. Đổi lại, máy phải giữ mọi giá trị trung gian trong bộ nhớ. Còn một cái bẫy. Đạo hàm của sigmoid không bao giờ vượt quá 0,25, nên mỗi lớp sigmoid tín hiệu đi ngược qua đều bị nhân với một số không lớn hơn thế.

Giả sử trọng số cỡ một.

Qua hai lớp: 0,25 nhân 0,25 bằng 0,0625. Qua ba lớp, khoảng 0,016. Qua bốn lớp, khoảng 0,004. Qua mười lớp, chỉ còn khoảng một phần triệu, tức mười mũ âm sáu.

Các lớp đầu gần như không học được gì: đó là gradient biến mất. ReLU có đạo hàm bằng một khi s dương, nên tín hiệu không bị bóp nhỏ; khi s âm thì chặn hẳn, nhưng chỉ ở những nơ-ron đó. Đó là một lý do ReLU thành mặc định. Nhờ lan truyền ngược, mạng hàng tỉ tham số mới huấn luyện được.

Minh nhìn lại chip vàng trong sổ: một triệu tham số đã là nhiều, vậy cả bức ảnh thì sao? Chặng năm xong.

---

## 7. 7. Huấn luyện thật: lô, bộ tối ưu, quá khớp
**Video:** 09_7. Huấn luyện thật: lô, bộ tối ưu, quá khớp.mp4 | **Thời lượng:** PT10M6S

Chặng sáu, chặng cuối cùng. Từ đầu bài tới giờ, ta mới tính gradient trên đúng một mẫu.

Nhưng dữ liệu thật rất lớn: bộ phát hiện người ở buổi ba thường học trên cỡ 100.000 ảnh. Tính gradient trên cả chừng ấy ảnh cho mỗi bước thì quá chậm. Nên ta múc ra một lô nhỏ, ví dụ 32 ảnh.

Số ảnh trong lô gọi là kích thước lô, ký hiệu chữ B: B = 32.

Gradient trên lô là: g = (1/B) Σ ∇θ ℓ(f_θ(xᵢ), yᵢ).

Xích-ma lớn là cộng gradient của từng mẫu trong lô, rồi chia cho B: lấy trung bình.

Rồi cập nhật như cũ: θ ← θ − η g. Cách này gọi là mini-batch SGD. Duyệt hết một trăm nghìn ảnh cần bao nhiêu bước? Một trăm nghìn chia ba mươi hai bằng 3.125.

Một lượt duyệt hết như vậy gọi là một epoch. Lô nhỏ cho gradient hơi nhiễu, nhưng mỗi bước rất rẻ; kích thước lô thường bị giới hạn bởi bộ nhớ GPU.

Hỏi nhanh: nếu tăng kích thước lô lên sáu mươi tư, vẫn một trăm nghìn ảnh, thì mỗi epoch còn bao nhiêu bước? Một trăm nghìn chia sáu mươi tư được 1.562,5. Làm tròn lên, 1.563 bước.

Lô to thì ít bước hơn, nhưng mỗi bước tốn bộ nhớ hơn.

Thung lũng thật hiếm khi tròn trịa: thường là khe hẹp và dài, rất dốc theo một hướng, rất thoải theo hướng kia.

Đây là một khe như vậy: L = ½(w₁² + 50·w₂²). Theo w hai, thung lũng dốc gấp năm mươi lần. Ta xuất phát ở (4; 1), với η = 0,03.

Hạ gradient thuần tuý: gradient là 4 và 50. Vê kép một mới bằng bốn trừ đi 0,03 × 4, được 3,88. Vê kép hai bằng một trừ đi 0,03 × 50,

được âm 0,5: nó nhảy qua đáy, sang vách bên kia. Cứ thế, nó lắc vài bước rồi bò dọc lòng khe, mỗi bước chỉ giảm ba phần trăm. Phải mất 152 bước mới tới gần đáy. Bây giờ tới động lượng, momentum.

Ta thêm vận tốc u, lúc đầu bằng không: u ← βu + g, với β = 0,9, tức giữ lại chín mươi phần trăm vận tốc cũ.

Cập nhật bằng vận tốc: θ ← θ − ηu.

Bước một giống hệt, vì u chỉ bằng gradient: u bằng bốn và năm mươi, nên w một bằng 3,88, w hai bằng âm 0,5. Bước hai. Trước hết, gradient tại điểm mới. Theo w một, gradient là chính 3,88.

Theo w hai, gradient là năm mươi nhân âm 0,5, tức âm 25.

Vận tốc mới theo w một: 0,9 × 4, tức 3,6, cộng 3,88, bằng 7,48.

Theo w hai: 0,9 × 50, tức bốn mươi lăm, cộng âm 25, bằng 20. Vê kép một mới bằng 3,88 trừ đi 0,03 × 7,48, tức 3,6556.

Vê kép hai bằng âm 0,5 trừ đi 0,6, tức âm 1,1: nó lắc sâu hơn. Dọc lòng khe, các bước luôn cùng hướng nên đà dồn lại, viên bi lao đi rất nhanh. Bù lại, nó lắc qua vách nhiều hơn, chứ không ít hơn. Cùng tốc độ học, nó tới gần đáy chỉ sau 47 bước, so với một trăm năm mươi hai.

Đổi lại, viên bi vượt qua đáy khá xa rồi mới quay về, và trên thung lũng tròn nó chẳng nhanh hơn. Momentum có lợi ở những khe hẹp, mà mạng nơ-ron đầy khe như thế.

Vấn đề tiếp theo: các công tắc có độ dốc rất khác nhau, ví dụ gradient 0,5 ở công tắc θ một và 50 ở công tắc θ hai.

Với η 0,001, bước của hai công tắc là 0,0005 và 0,05: lệch một trăm lần. Adam giữ hai trung bình trượt cho mỗi tham số.

Cái thứ nhất là chữ mờ: m ← β₁m + (1 − β₁)g, với β₁ = 0,9. Nó cho biết hướng đi.

Cái thứ hai là chữ vê: v ← β₂v + (1 − β₂)g², với β₂ = 0,999. Nó cho biết độ lớn. Bước đầu cho công tắc θ một, gờ bằng 0,5; mờ và vê bắt đầu từ không. Mờ bằng 0,9 × 0 cộng 0,1 × 0,5, tức 0,05.

Vê bằng 0,999 × 0 cộng 0,001 × 0,25, tức 0,00025. Mờ và vê bắt đầu từ không nên bị nhỏ,

vì thế Adam chia bù: m̂ = m / (1 − β₁ᵗ), và v̂ = v / (1 − β₂ᵗ). Ở bước đầu, tê bằng một.

Mẫu số thứ nhất: một trừ đi β một mũ một, tức một trừ đi 0,9, bằng 0,1.

Mẫu số thứ hai: một trừ đi β hai mũ một, tức một trừ đi 0,999, bằng 0,001. Vậy mờ mũ bằng 0,05 chia 0,1, được 0,5. Còn vê mũ bằng 0,00025 chia 0,001, được 0,25. Bước cập nhật là θ ← θ − η m̂ / (√v̂ + ε).

Ép-xi-lon là số rất nhỏ, ta bỏ qua. Căn bậc hai của 0,25 là 0,5. Mờ mũ chia căn vê mũ bằng 0,5 chia 0,5, tức một. Bước của công tắc một là 0,001.

Công tắc θ hai, gờ bằng 50: mờ bằng 5, vê bằng 2,5. Chia bù, mờ mũ là 50 và vê mũ là 2.500. Căn bậc hai của hai nghìn năm trăm là năm mươi, nên thương bằng năm mươi chia năm mươi, tức một. Bước của công tắc hai cũng là 0,001.

Cả hai công tắc cùng nhích 0,001, dù gradient chênh nhau một trăm lần. Hầu hết mạng hiện đại, kể cả GPT, dùng Adam. Ta gom tất cả vào một đoạn PyTorch, đúng đoạn Minh sẽ chạy cho R-07.

Dòng đầu tạo mạng: lớp tuyến tính hai đầu vào tám nơ-ron,

ReLU, rồi lớp tám đầu vào một đầu ra: mạng hai, tám, một. Dòng hai chọn hàm mất mát cross-entropy nhị phân, đã gộp sẵn sigmoid bên trong. Dòng ba chọn bộ tối ưu Adam, tốc độ học 0,01. Vòng ngoài chạy 200 epoch; vòng trong lấy từng lô ba mươi hai mẫu.

Chú ý: nhãn y phải là số thực, hình dạng bê nhân một, khớp đầu ra của mạng. Truyền xuôi lô qua mô hình, được ŷ; rồi tính mất mát L. Dòng zero_grad xoá gradient của bước trước; quên nó, gradient các lô cộng dồn và mạng đi lệch. Backward là lan truyền ngược; step là bước cập nhật θ, do Adam thực hiện.

Sau mỗi epoch, ta đo mất mát trên tập kiểm định, chỉ đo, không tính gradient. Dòng này sẽ cứu ta ở cảnh sau. Dữ liệu chia làm ba phần. Tập huấn luyện dùng để cập nhật tham số θ.

Tập kiểm định dùng để chọn siêu tham số và lúc dừng. Tập kiểm tra chỉ dùng một lần, để báo cáo cuối, giống bộ đánh giá bạn để riêng ở Phase một. Nhìn hai đường cong theo epoch. Đường huấn luyện giảm mãi.

Đường kiểm định giảm tới epoch mười hai rồi quay lên,

hai đường tách nhau: đó là quá khớp.

Quá khớp là học thuộc lòng cả nhiễu của tập huấn luyện: ranh giới vặn vẹo ôm từng điểm, kể cả điểm gán nhãn sai. Với robot, đó là nhận đúng mọi người từng thấy ở khuôn viên này, rồi bỏ sót người ở khuôn viên khác. Ngược lại, nếu cả hai đường cùng nằm cao,

đó là chưa khớp: mô hình còn quá đơn giản, hoặc học chưa đủ. Đến lượt bạn làm bác sĩ. Ba lần huấn luyện cho ra ba đồ thị mất mát theo epoch.

Đồ thị A: hai đường, huấn luyện và kiểm định, cùng nằm cao và gần như ngang.

Đồ thị B: huấn luyện giảm, kiểm định tăng từ epoch mười hai.

Đồ thị C: mất mát tăng dần, rồi thành NaN. Mỗi đồ thị bị bệnh gì, sửa thế nào? Bấm dừng video để chẩn đoán.

Đồ thị A: cả hai đường cùng cao, nghĩa là mô hình chưa học được nhiều: chưa khớp. Trước hết kiểm tra lỗi code và tốc độ học,

rồi thử cho mạng học thuộc một lô nhỏ: không thuộc nổi là có lỗi. Nếu không, dùng mạng lớn hơn hoặc học lâu hơn.

Đồ thị B: huấn luyện giảm, kiểm định tăng từ epoch mười hai: quá khớp.

Cách sửa: dừng sớm quanh epoch mười hai và thêm dữ liệu. Chống quá khớp sẽ học kỹ ở buổi bốn và năm.

Đồ thị C: mất mát tăng rồi thành NaN là tốc độ học quá lớn, như ở chặng bốn. Giảm η, ví dụ chia cho mười, rồi chạy lại. Chặng sáu xong. Minh đã có đủ mọi mảnh.

Đến lúc cho R-07 tự học.

---

## 8. 8. Robot tự học ranh giới
**Video:** 10_8. Robot tự học ranh giới.mp4 | **Thời lượng:** PT3M54S

Ba giờ chiều. Minh gom bốn trăm vật thể đã gán nhãn, cùng các loại vật như trên biểu đồ ban sáng. Tách riêng tám mươi cái làm tập kiểm định, ba trăm hai mươi cái còn lại để huấn luyện. Rộng và cao được chuẩn hoá về cùng thang đo trước khi đưa vào mạng. Rồi chạy đúng đoạn code ban nãy. Lúc đầu, các công tắc được đặt ngẫu nhiên. Ranh giới chỉ là một nhát cắt chéo, chẳng liên quan gì tới dữ liệu.

Mỗi epoch là mười bước, mỗi bước một lô ba mươi hai vật thể: truyền xuôi, đo mất mát, lan truyền ngược, Adam vặn các công tắc. Ranh giới xoay dần, uốn cong, ôm lấy vùng của người. Minh canh đường kiểm định. Lần này nó giảm cùng đường huấn luyện tới tận epoch hai trăm,

không quay đầu: chưa có dấu hiệu quá khớp.

Kết quả: bạn Mai nằm trong vùng người, chín mươi chín phần trăm. Cái biển báo bị loại ra ngoài. Trên tám mươi vật thể mạng chưa từng học, nó đoán đúng bảy mươi tám. Không ai viết tay đường ranh giới này.

Chị ơi, nó tự uốn được thật. Mà nếu mai gặp một ca lạ, em không phải thêm luật, chỉ cần thêm dữ liệu cho ca đó rồi huấn luyện lại, đúng không chị? Đúng rồi. Sửa lỗi bằng dữ liệu, không bằng luật.

Em thấy hai lỗi kiểm định nằm đúng chỗ người cầm ô chưa? Ít mẫu thì mạng còn phân vân. Và tập kiểm định này cùng khuôn viên; sang khuôn viên khác là phải đo lại. Năm giờ rồi.

Sáng nay em hỏi AI học thế nào. Giờ em giải thích lại cho chị trong một phút xem. Dạ. Mô hình là một hàm có rất nhiều công tắc; học là tìm vị trí các công tắc làm mất mát nhỏ nhất.

Bên trong là các nơ-ron: nhân, cộng, rồi bẻ cong bằng hàm kích hoạt.

Muốn học phải đo được sai: MSE cho khoảng cách, cross-entropy cho phân loại, giống hệt cách GPT đoán từ kế tiếp. Rồi đi ngược đạo hàm từng bước nhỏ, với tốc độ học vừa phải. Lan truyền ngược tính gradient cho mọi công tắc chỉ trong một lượt ngược. Huấn luyện thật thì học theo từng lô, dùng Adam, và canh đường kiểm định để không quá khớp.

Tóm lại một câu: AI học bằng cách đo mình sai bao nhiêu, tìm hướng để bớt sai, vặn các công tắc một chút, rồi lặp lại hàng triệu lần. Đây là pipeline của robot mà cả Track bốn sẽ xây, từ cảm biến tới điều khiển.

Hôm nay là viên gạch nền: mạng nơ-ron và vòng huấn luyện. Bộ phát hiện vật thể, bộ theo dõi, chính sách hành động sau này đều chạy lại đúng vòng lặp này. Thứ thay đổi chỉ là kiến trúc, dữ liệu và hàm mất mát.

Còn câu hỏi ban sáng của em: cho thẳng ảnh camera vào mạng. Mình tính thử xem mạng sẽ to cỡ nào nhé. Ảnh đưa vào mạng thu nhỏ còn 640 × 480 điểm ảnh,

mỗi điểm có ba kênh màu: đỏ, xanh lá và xanh dương. Sáu trăm bốn mươi nhân bốn trăm tám mươi bằng 307.200.

Nhân với ba kênh màu: 307.200 × 3 bằng 921.600 giá trị đầu vào. Lớp ẩn đầu tiên có một nghìn nơ-ron, mỗi nơ-ron nối với mọi giá trị đầu vào.

Số trọng số là 921.600 × 1.000, bằng 921.600.000, khoảng 9,2 × 10⁸. Mỗi trọng số bốn byte, nên riêng lớp này nặng khoảng 3,7 GB.

Khi huấn luyện còn giữ gradient và hai trung bình trượt mờ,

vê của Adam: gấp bốn, khoảng 15 GB. Chỉ cho một lớp! Mà mạng kiểu này coi mỗi điểm ảnh là một đầu vào riêng, không biết hai điểm ảnh nằm cạnh nhau. Bạn Mai đứng góc trái hay góc phải, nó phải học lại từ đầu bằng một bộ trọng số khác.

Chính xác. Ta cần những kiến trúc dùng chung trọng số và khai thác cấu trúc không gian,

thời gian của dữ liệu: tích chập cho ảnh, mạng hồi tiếp và attention cho chuỗi cảm biến. Đó là chuyện của buổi sau.

Buổi hai: kiến trúc mạng nơ-ron. Hẹn gặp lại bạn, cùng Minh và R-07.

---

## Ghi chú cho NotebookLM
- Day 16 = Track 4 buổi 1: Mạng nơ-ron và huấn luyện (Neural Network Foundation).
- 6 câu hỏi dẫn dắt: (1) Học khác viết luật chỗ nào? (2) Bên trong mạng là phép tính gì? (3) Đo sai thế nào? (4) Sửa theo hướng nào? (5) Mỗi tham số sửa bao nhiêu (lan truyền ngược)? (6) Vòng lặp huấn luyện thật chạy thế nào?
- Công thức trọng tâm: ŷ=f(x;θ), L(θ)=(1/N)Σℓ, MSE, Cross-entropy L=-ln p_y, Gradient descent θ←θ-η∇L, neuron s=Wx+b + activation (ReLU/sigmoid/tanh/softmax).