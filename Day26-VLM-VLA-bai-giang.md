# Lý thuyết VLM & VLA cho người không chuyên thị giác máy tính

**AI Thực chiến · Giai đoạn 2 · Track 4: Perception — VinUniversity**
**Ngày 26 · Tám mô hình dễ nhớ**

> Nguồn: [Slide bài giảng — Ngày 26 (Buổi 11), 37 slide](https://aithucchien.vinuni.edu.vn/path-player?courseid=ai20k-cohort-5-l34-t4&unit=6b0815bfc295a5acb2010aecUnit)
> Tài liệu gốc: `1-Bai-giang-Ngay26-Buoi11-VLM-VLA.pdf` · Trích xuất toàn văn ngày 12/12/2026.

---

## Mục lục

- [Phần mở đầu](#phần-mở-đầu)
  - [Bức tranh lớn: câu nói đi qua ba tầng](#bức-tranh-lớn-câu-nói-đi-qua-ba-tầng)
  - [Bốn khối, bốn kiểu đầu ra](#bốn-khối-bốn-kiểu-đầu-ra)
  - [Tám mô hình dễ nhớ của Ngày 26](#tám-mô-hình-dễ-nhớ-của-ngày-26)
- [Phần 01 — Thị giác + ngôn ngữ (Mô hình 1–4)](#phần-01--thị-giác--ngôn-ngữ-mô-hình-14)
- [Phần 02 — Từ demo tới hành động (Mô hình 5–6)](#phần-02--từ-demo-tới-hành-động-mô-hình-56)
- [Phần 03 — Vận hành an toàn (Mô hình 7–8)](#phần-03--vận-hành-an-toàn-mô-hình-78)
- [Phần 04 — Tổng kết](#phần-04--tổng-kết)
- [Phần 05 — Thực hành](#phần-05--thực-hành)

---

## Phần mở đầu

### Bức tranh lớn: câu nói đi qua ba tầng

*Slide 2/37 · mục "BỨC TRANH LỚN"*

Luồng xử lý đi từ câu lệnh + ảnh → hiểu → hành động → tay máy:

| Bước | Khối | Nhận vào / làm gì | Ghi chú |
|---|---|---|---|
| 1 | **Câu lệnh + ảnh** | câu của chị Hà, ảnh camera | đầu vào |
| 2 | **VLM** | nhìn + đọc | Mô hình 1, 3 |
| 3 | **Box trong ảnh** | chỉ đúng vật | Mô hình 2 |
| 4 | **Điểm 3D** | pixel + độ sâu | Mô hình 2 |
| 5 | **VLA** | ra đoạn hành động | Mô hình 6 |
| 6 | **Guard** | kiểm trước khi chạy | Mô hình 8 |
| 7 | **Bộ điều khiển** | IK, PID (Buổi 10), hàng trăm lần/giây | — |
| 8 | **Tay máy** | motor sáu khớp, giao gói hàng | — |
| 9 | **Người cầm lái** | giành rồi trả quyền | Mô hình 8 |
| 10 | **Demo có nhãn** | VLM viết, người duyệt | Mô hình 4, 5 |

Nhánh quay lui: Guard **từ chối** → Người cầm lái; Người cầm lái gửi lệnh thẳng xuống bộ điều khiển, xong việc thì trả quyền cho VLA; Demos **dạy** ngược lại VLA.

> **Mỗi tầng một nhịp:** VLM vài lần/giây · VLA 5–10 lần/giây · bộ điều khiển hàng trăm lần/giây (Mô hình 7).

### Bốn khối, bốn kiểu đầu ra

*Slide 3/37*

| Khối | Nhận vào | Trả ra |
|---|---|---|
| LLM | chữ | chữ (ví dụ: chia câu thành 3 bước) |
| VLM | ảnh + chữ | chữ hoặc box (khoanh carton đỏ tầng 2) |
| VLA | ảnh + lệnh + trạng thái robot | hành động (đoạn dịch đầu kẹp + lệnh kẹp) |
| Bộ điều khiển | hành động mục tiêu + trạng thái | tín hiệu motor (IK, PID chạy sáu khớp) |

> **Hỏi nhanh:** một VLM in ra JSON toạ độ gói hàng. Đó đã là VLA chưa? **Chưa** — VLA phải học trên dữ liệu hành động; toạ độ một vật chỉ là đích đến, chưa phải chuyển động.

### Tám mô hình dễ nhớ của Ngày 26

*Slide 4/37 · mục "LỘ TRÌNH"*

| # | Tên | Nội dung |
|---|---|---|
| 1 | Ảnh thành "chữ" | VLM đọc ảnh thế nào, tốn bao nhiêu token? |
| 2 | Nối chữ với ảnh | Từ câu nói tới box, từ box tới điểm 3D |
| 3 | VLM được dạy | Khoá trước mở sau; vì sao vẫn bịa? |
| 4 | Viết – kiểm – quyết | Dùng VLM gán nhãn dữ liệu an toàn |
| 5 | Thấy o thì làm a | Robot học bắt chước từ demo |
| 6 | Hành động là tiếng | VLA sinh hành động theo ba cách |
| 7 | Nhanh và chậm | Vì sao mỗi tầng chạy một nhịp? |
| 8 | Ai được quyết | Bất định, guard, người cầm lái |

*Phần 01 (xanh): thị giác + ngôn ngữ · Phần 02 (đỏ): từ demo tới hành động · Phần 03 (xanh đậm): vận hành an toàn.*

---

## Phần 01 — Thị giác + ngôn ngữ (Mô hình 1–4)

> **01**
> Mô hình 1–4 · ảnh thành token, nối chữ với ảnh, VLM được dạy thế nào, dùng VLM gán nhãn

### Mô hình 1 · Một VLM gồm ba khối

*Slide 6/37 · mục "MÔ HÌNH 1 · ẢNH THÀNH CHỮ"*

Chuỗi xử lý:

**Ảnh camera** (cắt thành ô 16 × 16 px) → **Vision encoder** (mỗi ô → một dãy số) → **Projector** (gộp 2 × 2 ô → 1 token) → **LLM** (token ảnh + token chữ) → **Câu trả lời** (từng chữ, như chat)

**So sánh đời thường.** Tả một bức tranh cho bạn qua điện thoại: chia tranh thành lưới, nói lần lượt từng ô. Người nghe chỉ nghe lời, không thấy tranh. LLM cũng vậy — nó chỉ đọc được token.

**Vị trí cũng phải được "nói ra".** Khi ảnh thành một hàng token, mô hình không tự biết ô nào trên, ô nào dưới. Mỗi token được gắn toạ độ theo ba trục: thời gian, hàng, cột. Nhờ đó "kệ thứ hai" mới có nghĩa.

> **Ý chính:** VLM không nhìn như người — nó đổi ảnh thành token rồi "đọc" như đọc chữ.

### Mô hình 1 · Đếm token: ô 32 × 32 px ≈ 1 token

*Slide 7/37*

Công thức: **số token ≈ ⌈rộng ÷ 32⌉ × ⌈cao ÷ 32⌉**

| Ảnh | Số token (ước) |
|---|---|
| 640 × 480 | 20 × 15 = 300 |
| 1280 × 720 | 40 × 23 ≈ 900 |
| 1920 × 1080 | 60 × 34 ≈ 2.000 |

**Bẫy hay gặp: ô ≠ token.** Ảnh 1280 × 720, tab GPT trả lời: "80 × 45 = 3.600 token". 80 × 45 là số ô 16 × 16 (**patch**). Projector gộp 4 ô thành 1 token → ≈ 900 token. Nhầm chỗ này là ước chi phí sai gấp 4 lần.

> **Token là tiền và thời gian:** gửi ảnh rộng độ phân giải thấp để biết bối cảnh, kèm một ảnh cắt (crop) đúng vùng cần soi kỹ.

### Mô hình 2 · CLIP: trò ghép thẻ ảnh với chữ

*Slide 8/37 · mục "MÔ HÌNH 2 · GROUNDING"*

Ma trận điểm giống (minh hoạ) — đường chéo là cặp đúng:

| Ảnh \ Chữ | "carton đỏ" | "carton xanh" | "tủ số 3" |
|---|---|---|---|
| ảnh carton đỏ | **cao** | thấp | thấp |
| ảnh carton xanh | thấp | **cao** | thấp |
| ảnh tủ | thấp | thấp | **cao** |

Cách hoạt động:

1. **Ảnh → vector:** bộ mã hoá ảnh biến mỗi ảnh thành một dãy số.
2. **Chữ → vector:** bộ mã hoá chữ làm tương tự với câu mô tả.
3. **So hướng:** hai vector cùng hướng = điểm giống cao.
4. **Học:** đẩy cặp đúng lên, kéo cặp sai xuống.

> **Nhớ hai điều:** điểm 0,9 không có nghĩa "90% có vật" — chỉ so tương đối giữa các câu ta đưa vào; và CLIP biết ảnh–chữ liên quan, nhưng **không biết vật ở pixel nào**.

### Mô hình 2 · Ba mức "nhìn" và quy ước box

*Slide 9/37*

| Mức | Câu hỏi | Đầu ra |
|---|---|---|
| 1 · Phân loại | "Ảnh có carton không?" | một nhãn cho cả ảnh |
| 2 · Phát hiện | "Có những vật gì, ở đâu?" | một box cho mỗi vật |
| 3 · Chỉ đúng vật | "Carton đỏ trên kệ thứ hai?" | đúng một vật trong nhiều vật |

Quy ước toạ độ box:

| Họ mô hình | Box trả ra | Đổi 0–1000 → pixel (ảnh 1280 × 720) |
|---|---|---|
| Qwen2.5-VL | pixel thật | (500, 350, 600, 600) → (640, 252, 768, 432) |
| Qwen3-VL, GLM-4.5V | thang 0–1000 | `x × 1280 ÷ 1000`, `y × 720 ÷ 1000` |

> **Quy tắc:** mỗi lần đổi mô hình, vẽ thử một box lên ảnh trước. Vẽ nhầm thang 0–1000 như pixel là robot lấy nhầm gói — mà không ai báo lỗi.

### Mô hình 2 · Từ pixel tới điểm 3D

*Slide 10/37*

Công thức chiếu ngược (pinhole):

```
X = (u − cx) · Z ÷ fx        Y = (v − cy) · Z ÷ fy
```

Ví dụ: `fx = fy = 600 px` · tâm `(320, 240)` · pixel `(380, 270)` · `Z = 0,8 m`

| | Tính |
|---|---|
| X | (380 − 320) × 0,8 ÷ 600 = **0,08 m** |
| Y | (270 − 240) × 0,8 ÷ 600 = **0,04 m** |
| Điểm | trong hệ camera: **(0,08; 0,04; 0,80) m** |

**Cẩn thận**

- Tâm box có thể rơi vào khe giữa hai gói hoặc lên vật che.
- Lấy nhiều mẫu độ sâu trên mặt gói nhìn thấy.
- Độ sâu chưa chắc thì tay đứng yên, nhìn lại.
- Lẫn mm với m là tay đi sai cả mét.

> **Đời thường:** một điểm trên ô cửa kính chỉ cho biết hướng nhìn — cần thêm khoảng cách mới biết vật ở đâu.

### Mô hình 3 · VLM học theo lộ trình: khoá trước, mở sau

*Slide 11/37 · mục "MÔ HÌNH 3 · HUẤN LUYỆN"*

| Bước | Nội dung |
|---|---|
| 1 · Căn chỉnh | chỉ projector học |
| 2 · Tiền huấn luyện | ~1.000 tỉ token |
| 3 · Kéo dài ngữ cảnh | tới 256 nghìn token |
| 4 · SFT | ~1,2 triệu mẫu hỏi–đáp |
| 5 · RL | có bộ chấm tự động |

*Số liệu là ví dụ của Qwen3-VL; họ mô hình khác có lịch khác nhưng cùng thứ tự "khoá trước, mở sau".*

**So sánh đời thường.** Tuần đầu chỉ dạy "người chuyển lời" (projector) nói lại cho phiên dịch (LLM) hiểu cái người quan sát (encoder) thấy. Bắt cả ba đổi cùng lúc thì phiên dịch quên cả tiếng Anh.

**SFT và RL khác nhau thế nào?**

- **SFT:** học theo mẫu hỏi–đáp; dạy cách trả lời, không thêm kiến thức.
- **RL:** trả lời → bộ chấm cho điểm → được đẩy về phía câu điểm cao.

> **Hỏi:** vì sao không mở hết từ đầu? — Projector chưa học gì có thể kéo lệch cả một LLM đang giỏi.

### Mô hình 3 · Bộ chấm IoU, chuyện bịa và chọn VLM

*Slide 12/37*

**IoU = giao ÷ hợp**

```
Giao = 50 × 100 = 5.000
Hợp  = 10.000 + 10.000 − 5.000 = 15.000
IoU  = 5.000 ÷ 15.000 = 1/3
```

**Hallucination: VLM bịa.** VLM có thể nói ra thứ không có trong ảnh. Các nhóm chặn bằng caption sạch, lọc mẫu xấu, luyện riêng việc dễ bịa như đếm vật — nhưng chưa cách nào đưa tỷ lệ bịa về không.

**Thinking: chậm.** ~31,5 s/khung (bản 30B, RTX 3090) so với 0,2 s của CLIP → chỉ bật cho ca khó.

Chọn mô hình:

| Mô hình | Giấy phép | Ghi chú |
|---|---|---|
| Qwen3-VL | Apache | nhiều cỡ 2B–235B, box 0–1000 |
| GLM-4.5V | MIT | có công tắc thinking |
| Gemini, Claude | API đóng | trả phí theo token |

> **Chọn VLM:** giấy phép, định dạng box, chi phí token trước — điểm benchmark sau.

### Mô hình 4 · VLM giỏi viết, kém chấm

*Slide 13/37 · mục "MÔ HÌNH 4 · GÁN NHÃN"*

| Vai của VLM | Ví dụ | Làm tốt? |
|---|---|---|
| Tạo nhãn khởi đầu | viết câu lệnh và bước con cho từng demo | tốt |
| Tìm cảnh bằng câu nói | "tìm các đoạn có người đi ngang" | khá |
| Viết lập luận | giải thích vì sao xe phanh | khá |
| Chấm nhãn | "demo này thành công chưa?" | **kém** |

**So sánh đời thường.** Một sinh viên viết văn rất trôi chảy nhưng hay "chém". Để cậu viết bản nháp thì nhanh. Để cậu tự chấm bài mình thì không được.

**Hindsight labeling.** Xem lại việc robot đã làm rồi viết câu lệnh khớp. Embodied-CoT gán cả Bridge v2 trong 7 ngày; OpenVLA tăng 28 điểm % ở tác vụ khó.

### Mô hình 4 · Phép thử ảnh đen: mô hình có thật sự nhìn?

*Slide 14/37*

| Con số | Ý nghĩa |
|---|---|
| ≈ 33% | đoán bừa (3 lựa chọn) |
| 59,5% | đúng khi ảnh là ô đen |

Ba tình huống kiểm:

- **Có vật** — cảnh bình thường, mô hình phải tìm ra.
- **Vắng vật** — câu đúng là "không có".
- **Nhập nhằng** — hai vật cùng khớp → hỏi lại.

**Kết luận:** mô hình chủ yếu đoán từ gợi ý trong câu hỏi, không phải từ ảnh. Chữ trôi chảy không chứng minh mô hình đã nhìn.

> **JSON đúng khuôn ≠ nội dung đúng:** vẫn có thể ghi "kẹp ở giây 47" cho video 9 giây. Cho phép `null`, kiểm mọi giá trị bằng code.

### Mô hình 4 · Dây chuyền: VLM viết, máy khác kiểm, người quyết

*Slide 15/37*

**Chọn dữ liệu cần gán** → **Hình học** (box từ detector) → **VLM viết** (JSON, được trả `null`) → **Kiểm tự động** (detector, ảnh đen, cảm biến) → **Bất đồng** (chuyển thẳng cho người) → **Người soát** (rút 10–20%) → **Ghi phiên bản** (mô hình + prompt)

> **Đổi prompt là đổi nhãn:** luôn ghi lại phiên bản mô hình và câu lệnh đã dùng.
>
> **Nguyên tắc vàng:** thành công hay thất bại lấy từ cảm biến (mã gói, ô tủ, trạng thái kẹp) — **không hỏi VLM**.

---

## Phần 02 — Từ demo tới hành động (Mô hình 5–6)

> **02**
> Mô hình 5–6 · học bắt chước, action token, action chunk, flow matching

### Mô hình 5 · Thấy o thì làm a

*Slide 17/37 · mục "MÔ HÌNH 5 · HỌC TỪ DEMO"*

**Policy π(a | o) — khi thấy o thì làm a**

| Quan sát `o` | Hành động `a*` |
|---|---|
| ảnh camera | lệnh người điều khiển gửi đúng lúc đó |
| trạng thái các khớp tay máy | mô hình học để khớp với `a*`, từng bước |
| câu lệnh | |

> **Đời thường:** học lái xe bằng cách ngồi cạnh thầy, ghi lại "thầy thấy gì" và "thầy làm gì". Đủ nhiều buổi thì thuộc: thấy đèn đỏ thì phanh, thấy đường cong thì đánh lái.

### Mô hình 5 · Ba lỗi dữ liệu và bẫy lệch cộng dồn

*Slide 18/37*

| Lỗi | Mô tả |
|---|---|
| **Lệch thời gian** | Lệnh đóng kẹp ghép với khung ảnh sớm vài trăm ms → robot đóng kẹp khi còn cách gói. |
| **Chia dữ liệu sai** | Chia ngẫu nhiên từng khung → khung gần giống hệt ở hai tập → điểm cao giả. **Chia theo episode.** |
| **Không khớp robot** | Kho chung >1 triệu episode từ 22 kiểu robot, nhưng hệ trục, camera khác → phải tinh chỉnh trên robot mình. |

**Bẫy lệch cộng dồn:** lệch một chút → tư thế lạ chưa từng thấy → chọn tệ hơn → lệch xa dần.

> **Cách đỡ:** thu thêm demo phục hồi (cố ý lệch rồi sửa), hoặc cho robot dừng và gọi người khi ra ngoài phạm vi đã kiểm — chính là ý của Mô hình 8.

### Mô hình 6 · Cách 1: biến hành động thành token

*Slide 19/37 · mục "MÔ HÌNH 6 · HÀNH ĐỘNG"*

Phép so sánh: thước chỉ có vạch milimet — 10,2 mm hay 10,8 mm cũng chỉ đọc được "ô 10–11 mm".

| Ô | 136 | 137 | 138 | 139 | 140 |
|---|---|---|---|---|---|
| Khoảng | 8–9 mm | 9–10 mm | 10–11 mm | 11–12 mm | 12–13 mm |

Cả 10,2 mm và 10,8 mm đều rơi vào ô 138 → giải mã 10,5 mm.

| Ưu điểm | Nhược điểm |
|---|---|
| Dùng lại nguyên cách VLM sinh chữ (7 chiều = 7 token); mang hiểu biết từ dữ liệu ảnh–chữ trên web sang điều khiển. | Sinh từng token thì chậm; có sai số lượng tử hoá; mỗi token chỉ có nghĩa với đúng robot và đúng thang. |

> **Hành động là hợp đồng:** hệ trục, đơn vị, thời điểm áp dụng — sai một điều là tay đi sai mà không báo lỗi.

### Mô hình 6 · Cách 2: dự đoán cả đoạn (action chunk)

*Slide 20/37*

Ví như đi bộ theo bản đồ: nhìn trước 4 bước, đi 2 bước, rồi ngẩng lên nhìn lại.

- `H = 4` bước dự đoán (400 ms) — bước 1..4, mỗi bước 100 ms
- `K = 2` bước chạy thật
- Tốc độ dự đoán lại: `1 ÷ (K × 100 ms)` = **5 lần/giây**

| Ký hiệu | Nghĩa | Trong LeRobot |
|---|---|---|
| **H** | số bước mô hình dự đoán mỗi lần | `chunk_size` |
| **K** | số bước chạy trước khi dự đoán lại (K ≤ H) | `n_action_steps` |

> **Tuổi hành động:** từ lúc chụp ảnh tới lúc hành động chạy. Sinh từ ảnh quá cũ thì bỏ — cảnh có thể đã đổi.

### Mô hình 6 · Cách 3: khử nhiễu ra chuyển động

*Slide 21/37*

**Nhiễu ngẫu nhiên** → đoạn hành động thô → **Chỉnh lần 1** → **Chỉnh lần 2** → **Đường mượt** (mọi điểm chỉnh cùng lúc).

Như nhà điêu khắc đẽo dần khối đá. **π0**: VLM ~3B + "chuyên gia hành động" ~300M, ra lệnh tới 50 lần/giây.

**Bẫy trung bình: hai cách đi, một thanh chắn**

- Người A vòng trái, người B vòng phải thanh chắn.
- Học trung bình → đi giữa → đâm thẳng vào thanh chắn.
- Mô hình sinh lấy mẫu trọn một cách đi → tránh được.

> **Hệ quả cho an toàn:** lấy mẫu được thì rút được K mẫu cho cùng một cảnh — K mẫu bất đồng là dấu hiệu không chắc (Mô hình 8).

---

## Phần 03 — Vận hành an toàn (Mô hình 7–8)

> **03**
> Mô hình 7–8 · ba tầng ba nhịp, độ bất định, guard, người cầm lái

### Mô hình 7 · Ba tầng, ba nhịp: tầng càng thấp càng nhanh

*Slide 23/37 · mục "MÔ HÌNH 7 · BA NHỊP"*

| Tầng | Vai | Nhịp |
|---|---|---|
| **Tầng 1 · VLM** (hệ chậm, System 2) | hiểu cảnh và câu lệnh, chọn mục tiêu | vài lần/giây |
| **Tầng 2 · Policy / VLA** (hệ nhanh, System 1) | ra từng đoạn hành động từ kết quả mới nhất của tầng 1 | 5–10 lần/giây |
| **Tầng 3 · Bộ điều khiển** (Buổi 10) | IK, PID biến hành động thành tín hiệu motor | hàng trăm–nghìn lần/giây |

**Đời thường.** Người dẫn đường thỉnh thoảng nói "rẽ phải"; tài xế chỉnh vô lăng liên tục; phanh chống bó cứng không chờ ai.

**Tính nhanh:** policy 5 lần/giây (200 ms), vòng điều khiển 500 lần/giây → **100 nhịp điều khiển** giữa hai lần cập nhật.

### Mô hình 7 · Hành động có hạn dùng; đừng nhầm hai loại "Hz"

*Slide 24/37*

| Hệ thống | Hệ chậm | Hệ nhanh |
|---|---|---|
| Helix (Figure) | 7–9 lần/giây | 200 lần/giây, điều khiển 35 bậc tự do |
| GR00T N1 (NVIDIA) | VLM 10 lần/giây | phần hành động ~120 lần/giây |

**Hành động có hạn dùng**

- Mỗi hành động mang dấu thời gian của ảnh sinh ra nó.
- Quá hạn thì bỏ — cảnh có thể đã đổi.
- Vật chắn chen vào → tầng dưới huỷ phần còn lại, giữ tay yên.

**Hai loại "Hz" khác nhau.** Qwen-Drive-1.0 dự đoán quỹ đạo 5 giây gồm 50 điểm → 10 điểm/giây. Đó là **mật độ điểm**, không phải tốc độ mô hình chạy lại. Tốc độ chạy lại phải đo riêng.

> **Nhớ:** quyền dừng nằm ở tầng dưới, chạy ngay trên robot — không chờ tầng trên.

### Mô hình 8 · Ai được cầm lái?

*Slide 25/37 · mục "MÔ HÌNH 8 · GIÁM SÁT"*

**Policy** (đề xuất K mẫu) → **Độ bất định u** (K mẫu bất đồng?) → **Guard** (kiểm bằng cảm biến) → **Người cầm lái** (u > τ hoặc bị từ chối) → **Trả quyền** (resume / replan)

| Khái niệm | Nội dung |
|---|---|
| **Độ bất định** | Hỏi policy K lần cho cùng một cảnh. Mẫu càng bất đồng, u càng cao; vượt ngưỡng τ thì không tin. |
| **Guard** | Kiểm khuôn, quan sát cũ, tốc độ, vùng làm việc, va chạm — trước khi cho chạy. |
| **Trả quyền** | **Resume:** chạy tiếp kế hoạch cũ. **Replan:** nhìn lại, lập kế hoạch mới. |

> **Đời thường:** học viên tập lái, thầy ngồi cạnh có phanh phụ. Thầy giành tay lái khi học viên lúng túng hoặc sắp vi phạm, rồi trả lại khi qua đoạn khó. Đoạn thầy lái là dữ liệu quý để dạy lại.

### Mô hình 8 · Cần cả độ bất định lẫn guard

*Slide 26/37*

| Tình huống | Độ bất định bắt? | Guard bắt? |
|---|---|---|
| Các mẫu chỉ mỗi hướng một kiểu | có | chỉ khi sắp va chạm |
| Mọi mẫu cùng giật mạnh một bước | không — vẫn đồng thuận | có (quá nhanh) |
| Ảnh đã cũ | không | có (quan sát cũ) |

**Guard chỉ được dùng cảm biến.** Cảm biến có thể ước vật cản nhỏ hơn thật, nên guard đúng luật vẫn có thể để va chạm xảy ra. Margin lớn hơn thì an toàn hơn.

**Đánh đổi cốt lõi**

- τ thấp / margin lớn → ít va chạm, nhiều lần giành quyền.
- τ cao / margin nhỏ → ít làm phiền, dễ lọt lỗi.

> Một lớp bỏ sót thì lớp kia bắt — hệ thống thật luôn có nhiều lớp kiểm.

### Mô hình 8 · Vòng hở, vòng kín và mô hình chọn đáp án

*Slide 27/37*

| Vòng hở (open-loop) | Vòng kín (closed-loop) |
|---|---|
| So dự đoán với đáp án có sẵn. Nhanh, dễ lặp lại — nhưng không thấy lỗi cộng dồn. | Cho chạy trong mô phỏng, quan sát lại. Đo có xong việc, có va chạm không. |

**Mô hình chỉ chọn đáp án ≠ VLA**

- Decisions API, Jev: chọn một đáp án có sẵn kèm xác suất — "nhìn lại", "chờ", "gọi người".
- Không sinh chuyển động; trễ vài chục tới vài trăm ms qua mạng.
- Robot 1 m/s, trễ 0,5 s → đi thêm 0,5 m trước khi có quyết định.

> **Ví dụ:** hai policy cùng sai số điểm cuối 0,2 m, một cái đi xuyên vật cản — chỉ vòng kín thấy.
>
> **Chỗ đứng đúng:** mô hình chọn đáp án hợp với nhánh quyết định chậm, có ghi log — **không bao giờ đứng giữa camera và phanh**.

---

## Phần 04 — Tổng kết

> **04**
> Bảng thuật ngữ · mười câu tự kiểm tra

### Bảng thuật ngữ

*Slide 29/37 · mục "TỔNG KẾT"*

| Thuật ngữ | Nghĩa ngắn gọn | Thuật ngữ | Nghĩa ngắn gọn |
|---|---|---|---|
| Token | đơn vị nhỏ nhất mô hình đọc, viết | Hindsight labeling | xem việc đã xảy ra rồi viết lệnh khớp |
| Patch | ô ảnh nhỏ 16 × 16 px | Episode | một lần làm mẫu trọn vẹn |
| Projector | bộ nối encoder ảnh với LLM | Policy π(a\|o) | thấy o thì làm a |
| Embedding | dãy số mô tả ảnh, ô hay câu | Behavior cloning | bắt chước hành động người mẫu |
| Zero-shot | làm việc mới không cần dạy lại | Action token | hành động chia ô, sinh như chữ |
| Visual grounding | chỉ đúng vùng ứng với cụm từ | Action chunk | đoán H bước, chạy K bước |
| Bounding box | hình chữ nhật bốn số khoanh vật | Flow matching | sinh hành động bằng khử nhiễu |
| SFT | tinh chỉnh bằng cặp hỏi–đáp mẫu | System 1 / 2 | hệ nhanh phản xạ / hệ chậm suy nghĩ |
| RL | làm, được chấm điểm, điều chỉnh | u, τ | độ bất đồng mẫu / ngưỡng không tin |
| IoU | tỷ lệ chồng nhau hai box, 0–1 | Takeover / hand-back | người giành quyền / trả quyền |
| Hallucination | nói ra thứ không có trong ảnh | Open / closed loop | so đáp án / cho chạy thật |

### Tự kiểm tra: mười câu

*Slide 30/37*

1. Ảnh 640 × 480 vào Qwen3-VL tốn khoảng bao nhiêu token?
2. Box Qwen3-VL (250, 100, 500, 400) trên ảnh 640 × 480 là những pixel nào?
3. VLM in ra JSON toạ độ gói hàng. Đó đã là VLA chưa?
4. Vì sao không để VLM tự chấm demo nào thành công?
5. Chia ngẫu nhiên từng khung vào tập học và tập kiểm. Sai ở đâu?
6. Chunk 4 bước × 100 ms, chạy 2 bước rồi dự đoán lại. Mấy lần mỗi giây?
7. Hai người vòng trái, vòng phải thanh chắn. Mô hình học trung bình làm gì?
8. Policy 5 lần/giây, điều khiển 500 Hz. Có bao nhiêu nhịp giữa hai lần cập nhật?
9. Mọi mẫu cùng giật mạnh ở một bước. Lớp nào bắt được?
10. Decisions API hay Jev nên đứng ở tầng nào?

---

## Phần 05 — Thực hành

> **05**
> 3 giờ · cá nhân · nhánh Robot hoặc AV · **nộp trước 23:59 ngày 12/12/2026**

### Thực hành: bạn xây runtime an toàn quanh một policy kiểu VLA

*Slide 32/37 · mục "THỰC HÀNH · TỔNG QUAN"*

**Policy** (đề xuất K mẫu) → **Độ bất định u** (K mẫu bất đồng?) → **Guard** (kiểm bằng cảm biến) → **Người cầm lái** (u > τ hoặc bị từ chối) → **Trả quyền** (resume / replan + nhãn)

| Nhánh Robot · tay Franka | Nhánh AV · lái hai hệ |
|---|---|
| Toy VLA sinh chunk 8 bước trong phòng 2D; tay Panda trong MuJoCo.<br>Guard: hợp đồng, quan sát cũ, tốc độ, vùng làm việc, va chạm theo đoạn quét.<br>Cần: NumPy, pytest, MuJoCo, Pillow, SciPy + tải model Panda ~33 MB một lần. | ToyVLM (hệ chậm) đề xuất KEEP / LEFT / RIGHT / SLOW mỗi ~0,5 s; executor (hệ nhanh) lái 20 Hz.<br>Guard: hợp đồng, quan sát cũ, làn đích, TTC với xe phía trước.<br>Cần: NumPy, pytest; mô phỏng chạy ngoại tuyến. |

> **Ba luật:** seed sinh từ MSSV · ghi dự đoán trước khi chạy (≥ 40 ký tự) · chọn trên 5 seed tuning, báo số trên 5 seed eval.

### Mỗi mô hình lý thuyết nằm ở TODO nào

*Slide 33/37 · mục "THỰC HÀNH · NỐI LÝ THUYẾT"*

| Ý từ lý thuyết | Nhánh Robot | Nhánh AV |
|---|---|---|
| Hành động là hợp đồng (MH 6) | TODO 1 · `check_contract`: chunk 8 × 2, số hữu hạn | TODO 1 · `check_proposal`: đúng kiểu, đúng giá trị |
| K mẫu bất đồng (MH 6, 8) | TODO 5 · `chunk_uncertainty` · TODO 7 · `acc_uncertainty` | TODO 2 · `vote_uncertainty` |
| Guard bằng cảm biến (MH 8) | TODO 2–4 · giới hạn, va chạm quét, guard | TODO 3–5 · TTC, `claim_reasons`, guard |
| Vòng kín + người cầm lái (MH 8) | TODO 6 · `run_episode` | TODO 6 · `run_episode` |
| Resume hay replan (MH 8) | TODO 8 · `hand_back` | TODO 7 · `hand_back` |
| Dữ liệu ai cầm lái (MH 4, 5) | TODO 9 · `takeover_segments` | TODO 8–9 · segments, `authority_frames` |
| Chuyển quyền có mượt? (MH 7) | TODO 10 · `switch_jerk` | TODO 10 · `switch_jerk` |

*Bonus: Robot có `repair_chunk`, `blend_switch` · AV có `fallback_plan`, `blend_switch`, `pre_window_labels`.*

### Bắt đầu nhanh: từ fork tới lệnh check

*Slide 34/37 · mục "THỰC HÀNH · CÀI ĐẶT"*

```bash
# 1. Fork Public rồi clone
git clone https://github.com/TAI_KHOAN/TEN_FORK.git
cd TEN_FORK/src/robot        # hoặc src/av
# 2. Môi trường
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
# 3. Chỉ nhánh Robot: tải model Panda
python run_all.py fetch-models
# 4. Kiểm môi trường + seed theo MSSV
python run_all.py check --mssv MSSV
python -m pytest -q -k todo1
```

**Windows**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

- PowerShell chặn? Dùng thẳng `.\.venv\Scripts\python.exe`.
- `fetch-models` báo 403? GitHub đang giới hạn lượt tải. Thử lại sau, hoặc dùng bản dự phòng của lớp (`ROBOT_LAB_MODELS`). Trong lúc chờ: TODO 1–6, TN A, B.

> **Tên fork:** `K5-<Level>-DAY26-HoVaTen-MSSV-VLMVLA-ROBOT` hoặc `…-AV`, để **Public**. `<Level>` là L3 hoặc L4.

### Bốn thí nghiệm: dự đoán trước, chạy sau

*Slide 35/37 · mục "THỰC HÀNH · THÍ NGHIỆM"*

| TN | Robot · lệnh | Robot · hỏi gì | AV · lệnh | AV · hỏi gì |
|---|---|---|---|---|
| A | `tau` | hạ ngưỡng τ thì va chạm và takeover đổi ra sao | `tau` | quét τ của cổng bất định |
| B | `margin` | tăng biên guard có bớt va chạm? | `guard` | so 6 thiết kế guard |
| C | `arm` | guard xét cả thân tay Panda | `stale` | độ trễ × cổng tuổi quan sát |
| E | `handback` | đích dời khi takeover: resume hay replan | `handback` | trả quyền lúc đường đông |

```bash
# Ví dụ TN A, nhánh Robot
python run_all.py predict A "Khi hạ tau, số takeover
    mỗi lượt có thể tăng vì..." --mssv MSSV
python run_all.py tau --mssv MSSV
```

> **Chọn trên tuning, báo trên eval.** Dùng seed eval để chọn cấu hình → bài bị giới hạn ở 60 điểm.

### Lịch 3 giờ và cách chấm

*Slide 36/37 · mục "THỰC HÀNH · LỊCH VÀ RUBRIC"*

| Mốc | Nhánh Robot | Nhánh AV |
|---|---|---|
| 0:00 | Cài đặt, `fetch-models`, check | Cài đặt, check (tới 0:05) |
| 0:10 / 0:05 | TODO 1–4 · guard | TODO 1–5 · guard |
| 0:50 | TODO 5–6 · bất định, vòng kín | TODO 6–7 · vòng kín, trả quyền |
| 1:30 / 1:35 | TN A, B (tau, margin) | TN A, B, C (tau, guard, stale) |
| 1:50 / 2:00 | TN C trên tay Panda (arm) | TODO 8–9, TN E (handback) |
| 2:10 | TODO 8–9, TN E (handback) | — |
| 2:35 | Báo cáo, `verify.py --rerun` | Báo cáo, `verify.py --rerun` |

| Phần | Điểm |
|---|---|
| TODO 1–10 qua test | 55 |
| TN A và B | 10 |
| TN C | 10 |
| TN E · trả quyền, dữ liệu | 15 |
| Báo cáo | 10 |
| Bonus (tổng ≤ 100) | +10 |

> **Trần 60 điểm:** số báo cáo không khớp kết quả, chọn cấu hình bằng seed eval, hoặc sửa tay kết quả, test hay file "given".

### Nộp bài và những điều dễ sai

*Slide 37/37 · mục "THỰC HÀNH · NỘP BÀI"*

**Chạy lại** (`python verify.py --rerun`, không còn FAIL) → **Báo cáo** (`report/individual/<MSSV>_<HoTen>.md`) → **Push** lên fork Public đúng tên → **Kiểm quyền** (mở fork bằng cửa sổ ẩn danh) → **Nộp LMS** (URL fork, trước 23:59 12/12).

| Triệu chứng | Cách xử lý |
|---|---|
| `verify.py` báo `solution_sha` lệch | code đã đổi sau khi sinh kết quả → chạy lại `run_all.py all --mssv …` |
| Nhánh Robot báo thiếu model Panda | `python run_all.py fetch-models` một lần khi có mạng |
| PowerShell chặn `Activate.ps1` | dùng thẳng `.\.venv\Scripts\python.exe` thay cho `python` |

> Báo cáo được chấm theo lập luận: "replan tốt hơn" thiếu metric (va chạm, takeover mỗi lượt…) và điều kiện (τ, guard, độ trễ…) thì không được điểm. 5 seed rất nhiễu — ghi cả kết quả ngược chiều.
