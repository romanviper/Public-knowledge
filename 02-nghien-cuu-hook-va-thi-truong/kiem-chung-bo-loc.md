# Kiểm chứng bộ lọc ý tưởng (17/11/2026)

**Câu hỏi của chủ kênh:** bộ lọc (sổ giá trị + mục 0 của DNA) có giữ được giá trị hook không, hay chỉ là một bộ lọc chỉn chu mà không dùng được.

Ba phép thử, theo thứ tự từ yếu tới mạnh:
1. Chấm lại các ý đã biết kết quả. Đây là phép thử yếu, vì sổ được rút ra từ chính các ý này.
2. Chấm mù 42 tiêu đề thật trên YouTube mà sổ chưa từng thấy, rồi so với mức vượt trội thật.
3. Chạy một lượt ý tưởng mới qua bộ lọc, trộn ý qua lọc với ý trượt lọc, và để chủ kênh chấm mù.

---

## 1. Chấm lại các ý đã biết kết quả (phép thử yếu)

| Ý | Kết quả thật | Bộ lọc | Giá trị quyết định |
|---|---|---|---|
| Orca không giết người (8,4 triệu, khoảng 262 lần) | thắng | qua | G4, G6 cấp 1, G9 |
| Gấu xám và gấu đen (chủ kênh tò mò) | thắng | qua | G4, G6 cấp 1, G7 |
| Short "Why Do Snakes Avoid Humans?" (38,2 triệu) | thắng | qua | G4, G6 cấp 1 |
| Dơi mang virus, voi và ung thư | chủ kênh hạ | trượt | G6 cấp 3 |
| Muỗi chuyên đốt người, voi giết người | chủ kênh hạ | trượt | G7 (có phỏng đoán đại chúng) |
| Gấu Bắc Cực săn người, ong chờ trên mặt nước | chủ kênh trả về | trượt | G4, G9 |

Khớp hoàn toàn, nhưng điều này gần như hiển nhiên: sổ được viết ra từ chính các trường hợp này. Phép thử này chỉ cho biết sổ không tự mâu thuẫn.

## 2. Chấm mù 42 tiêu đề thị trường (phép thử chính)

**Cách làm.**
- Một agent lấy 42 video dài về động vật nguy hiểm, kẻ săn mồi và "vì sao động vật làm X" từ vidIQ (25 credit). Agent trộn thứ tự và chỉ đưa cho Claude danh sách tiêu đề, giấu số liệu.
- Claude chấm từng tiêu đề theo G4 (va chạm), G6 (cái giá), G9 (không tự trả lời) và G11 (con vật quen), rồi ghi phán quyết qua/trượt vào file.
- Chỉ sau đó Claude mới mở khóa để xem mức vượt trội thật, tức số lượt xem chia cho mức thường của kênh.

**Kết quả.**

| Nhóm | Số tiêu đề | Trung vị mức vượt trội | Số video từ 5 lần trở lên | Số video dưới 1,5 lần |
|---|---|---|---|---|
| Bộ lọc cho qua (không tính video orca) | 10 | **8,3 lần** | **7/10** | **0/10** |
| Bộ lọc loại | 29 | 1,3 lần | 5/29 | 15/29 |
| Cả mẫu | 42 | | 14/42 (33%) | 15/42 |

Ý qua lọc có tỷ lệ thắng 70%, gấp hơn hai lần tỷ lệ chung 33%, và không có ý nào thua hẳn. Các ý qua lọc thắng nhiều nhất:
- "Why Wild Predators Never Attack Sleeping Humans?": 43 lần
- "Why Do Predators Ignore Sleeping Humans?": 24 lần, 2,2 triệu lượt
- "Do Wild Animals See Humans As Weak?": 13 lần
- "Why You Should Be Terrified of Orangutans": 13 lần

**Phát hiện 1: G6 (cái giá sống chết) là bắt buộc, đúng như sổ ghi.**
- 5 tiêu đề có va chạm mà không có cái giá cho người xem có trung vị 1,2 lần, và không video nào đạt 5 lần. Ví dụ: hổ sợ sư tử, orca sợ hải mã, kẻ săn mồi sợ cá heo, côn trùng giết rắn.
- Đây là phép thử có đối chứng sạch. Kênh BeyondTheBlue làm cả ba video với cùng khâu sản xuất:
  - orca không giết người (va chạm + cái giá): 13 lần
  - orca sợ hải mã (va chạm, không có cái giá): 1,2 lần
  - kẻ săn mồi sợ cá heo (va chạm, không có cái giá): 0,7 lần

**Phát hiện 2: G9 đang hơi chặt.**
- Video thắng lớn nhất của cả mẫu là "Why Predators Don't Chase You... Until You Run", đạt **128 lần**. Claude đã xếp nó vào nhóm lưỡng lự vì tiêu đề lộ ra hành động (đừng chạy).
- Nó vẫn thắng, vì tiêu đề lộ ra một *luật trái trực giác* nhưng câu "vì sao" vẫn mở và không đoán được.
- Còn "Never Play Dead With a Polar Bear" hỏng vì nó đóng luôn câu "vì sao": người xem tự đoán ngay "vì gấu Bắc Cực săn người".
- Đề xuất chỉnh G9: tiêu đề không được *đóng câu hỏi vì sao*; được phép nêu một luật trái trực giác nếu luật đó làm câu "vì sao" sắc hơn.

**Phát hiện 3: chỗ mù của bộ lọc nằm ngoài định dạng của kênh.**
5 video thắng bị bộ lọc loại:
- Hai danh sách có cái giá cấp 1 và gắn với nơi người xem đang sống: "8 Animals in Canada That Will Actually Hunt You Down" (83 lần), "11 Wild Animals That Genuinely Hate Humans Ranked…" (46 lần). Không có va chạm, nhưng "ở ngay nước bạn" đẩy mạnh khả năng xảy ra *với mình*, đúng vế "khả năng xảy ra" của EPPM.
- Một video dựa vào cảnh quay (kiến hạ cóc mía, 24 lần) và một bảng xếp hạng (vượn lớn, 8,8 lần).
- "Why Are Some People Mosquito Magnets?" (7,8 lần, 3,1 triệu): **Claude áp sai G7.** Người xem có phỏng đoán nhưng không chắc chắn, tức vẫn nằm trong vùng tò mò (Kang 2009), nên không được loại.

Bốn trong năm trường hợp là danh sách, bảng xếp hạng hoặc cảnh quay. Kênh không làm các định dạng này, vì chúng trượt L2 (lời giải theo lịch sử dòng dõi). Trường hợp còn lại là lỗi áp dụng của Claude, không phải lỗi của giá trị.

**Phát hiện 4: G12 (phạt độ bão hòa) cần nói rõ hơn.**
- Cùng một chủ đề, "kẻ săn mồi không tấn công người đang ngủ", xuất hiện ở nhiều kênh và đều thắng (24 lần, 43 lần).
- Một *câu hỏi chưa có lời đáp* đang nóng thì vẫn kéo được người xem. Phạt bão hòa chỉ áp cho *dữ kiện đã được trả lời và lan rộng* ("chim là khủng long").

**Phát hiện phụ:**
- "How To Survive Being Eaten" (SciShow) đạt 0,8 lần. Bộ lọc loại nó vì không có con vật cụ thể (G11), trong khi trực giác của Claude đoán nó cao. Bộ lọc đúng, trực giác sai.
- "Why Do Wild Animals Follow Humans for Miles Without Ever Attacking?" qua lọc nhưng chỉ đạt 1,6 lần. Đây là trường hợp dương tính giả duy nhất có mức thấp.

**Giới hạn.**
- Công cụ outlier của vidIQ giấu phần lớn video kém. Để có video dưới 1,5 lần, agent phải lọc kênh lớn. Vì vậy nhóm thấp thiên về kênh lớn, nhóm cao thiên về kênh nhỏ.
- Mức vượt trội của kênh lớn tự nhiên thấp hơn. Một phần chênh lệch có thể đến từ quy mô kênh, không chỉ từ tiêu đề.
- Phép so trong cùng kênh BeyondTheBlue không bị nhiễu này, và cho kết quả cùng chiều.
- Mẫu nhỏ (42), chỉ xét tiêu đề, không xét thumbnail.
- Phép thử này chỉ kiểm nhóm G (hook). Nhóm L và C (lời giải theo dòng dõi, cảm xúc kênh) chưa được thị trường kiểm.

**Kết luận phép thử 2:** các giá trị cốt lõi của nhóm G giữ được giá trị hook trên dữ liệu chưa từng thấy. Bộ lọc không làm hook nhạt đi. Nó loại đúng những ý thị trường cũng không thưởng, và chỉ bỏ sót những định dạng kênh không làm.

## 3. Lượt ý tưởng mới qua bộ lọc (chủ kênh đã chấm mù)

### 3.1 Mười hai ứng viên thô, chấm theo sổ

Cột "Nguồn" là nguồn đã kiểm cho dữ kiện mồi (B4).

| # | Ứng viên | G4 | G6 | G7 | G9 | G11 | L2 (lời giải dòng dõi) | Phán quyết | Nguồn |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Báo sư tử (cougar) chạy trốn khi nghe tiếng người, vậy sao luật là "đừng bao giờ chạy" | có: sát thủ phục kích ↔ sợ giọng bạn ↔ nhưng bạn chạy thì nó đuổi | 1 | không đoán ngay được | đạt | đạt (Mỹ) | khá: tổ tiên báo sư tử từng sống cùng sư tử Mỹ, báo săn Mỹ, hổ răng kiếm; có giả thuyết nó tuyệt chủng ở Bắc Mỹ rồi quay lại từ Nam Mỹ (Culver 2000, đang tranh luận); 13.000 năm bị người săn | **qua** | Smith 2017 Proc B: 83% lần báo sư tử bỏ chạy khi nghe giọng người, 1 lần với tiếng ếch; NPS: đừng chạy, chạy kích hoạt bản năng đuổi |
| 2 | "Sói hung ác" đã giết 2 người ở Bắc Mỹ trong 50 năm: con quái vật đã đi đâu | có, chỉ bằng văn hóa đại chúng (Big Bad Wolf) | 1 | không | đạt | đạt | mạnh: Pháp có gần 3.000 nạn nhân của sói săn mồi (1580–1830); sói bị diệt hàng thế kỷ; sói quay lại châu Âu và bắt đầu bạo dạn; mảnh cuối nằm ở hiện tại | **qua** | Linnell 2021 (NINA 1944): 2 ca tử vong ở châu Âu và Bắc Mỹ 2002–2020; Mech: 2 ca trong 50 năm với khoảng 70.000 con sói; Moriceau: gần 3.000 nạn nhân sói săn mồi ở Pháp |
| 3 | Hà mã chỉ ăn cỏ, vậy sao giết hàng trăm người mỗi năm | có | 1 | **rủi ro**: "vì nó bảo vệ lãnh thổ" | đạt | đạt | yếu: họ hàng gần nhất là cá voi, nhưng tính hung dữ chưa có lời giải lịch sử rõ | **lưỡng lự** | khoảng 500 người/năm (Discover, đã mở) |
| 4 | Động vật ở Kruger sợ giọng bạn hơn tiếng sư tử | có | 2 | không | đạt | đạt | khá, nhưng nhân vật là cả thảo nguyên, không phải một dòng dõi | trượt L6/C3 (không có một dòng hậu duệ) | Zanette & Clinchy 2023, Current Biology: 95% loài |
| 5 | Cá mập cắn người lướt sóng rồi nhả ra | có | 1 | **bão hòa**: "nhầm với hải cẩu" | đạt | đạt | trung bình | trượt G7, G12 | AMNH |
| 6 | Cá sấu nước mặn giết người, cá sấu Mỹ hầu như không | có (M2) | 1 | không | đạt | khá | chưa rõ, khoa học còn mỏng | trượt B (chưa có nguồn cho lời giải) | chưa kiểm |
| 7 | Nai sừng tấm giết nhiều hơn gấu mà không ai sợ | có | 1 | một phần | đạt | đạt | trung bình | lưỡng lự; thị trường 3,6 lần | chưa kiểm số tử vong |
| 8 | Đười ươi đáng sợ | có | 1 | không | đạt | đạt | yếu | trượt B (đười ươi hoang dã hiếm khi tấn công người, mồi gây hiểu lầm) | |
| 9 | Vì sao muỗi đốt bạn nhiều hơn người khác | có | 2 | có phỏng đoán, nhưng không chắc | đạt | đạt | yếu với một dòng dõi | trượt L2 | thị trường 7,8 lần |
| 10 | Kẻ săn mồi không tấn công người đang ngủ | có | 1 | không | đạt | chung chung | không có một dòng dõi | trượt L6, G11 | thị trường 24–43 lần |
| 11 | Nước mắt cá sấu: cá sấu khóc thật khi ăn | có | **0** | không | đạt | đạt | yếu | **trượt G6** (đối chứng) | Mental Floss: 5/7 con chảy nước mắt khi ăn |
| 12 | Vì sao gấu nguy hiểm hơn vào mùa thu | **không** | 1 | **có**: "vì đói trước khi ngủ đông" | đạt | đạt | yếu | **trượt G4, G7** (đối chứng) | ăn tăng mạnh vào mùa thu (hyperphagia) |

**Qua lọc:** #1 báo sư tử, #2 sói. **Lưỡng lự:** #3 hà mã. **Đối chứng trượt lọc:** #11 (có va chạm, không có cái giá), #12 (có cái giá, không có va chạm, có phỏng đoán rẻ).

Ghi chú C4: sói không nguy cấp trên toàn cầu, chỉ từng bị diệt ở nhiều vùng. Báo sư tử ít lo ngại ở mức loài, nhưng báo Florida thì nguy cấp. Cả hai đều lệch C4 ("loài đang mất dần"). Chủ kênh cần quyết có nới C4 cho các tập đầu hay không.

### 3.2 Bài chấm mù cho chủ kênh
Năm ý trong 3.1 (#1, #2, #3, #11, #12) được trình bằng tiêu đề kèm câu mở đầu, trộn thứ tự, không gắn nhãn. Khóa giải nằm ở mục 3.3, chỉ điền sau khi chủ kênh chấm.

### 3.3 Khóa và kết quả

**Khóa** (thứ tự trình cho chủ kênh):
1. Hà mã (#3): lưỡng lự, rủi ro G7
2. Sói (#2): qua lọc
3. Nước mắt cá sấu (#11): đối chứng, trượt G6
4. Báo sư tử (#1): qua lọc
5. Gấu mùa thu (#12): đối chứng, trượt G4 và G7

**Kết quả (chủ kênh, 17/11, 20:42):** "5 ý mới dù tương đối chênh lệch nhau về chất lượng nhưng nhìn chung thì đã ổn định hơn nhiều so với những lần chấm mù ứng viên trước, tức là khả năng chọn ứng viên đã ổn định hơn 1 chút."

Đọc kết quả:
- Đây là lần đầu một lượt chấm mù không bị chủ kênh trả về vì lặp lỗi cũ. Ở lượt 1 kho ý tưởng (17/11), chỉ ý gấu đạt; các lượt trước đó đều bị trả về.
- Chất lượng vẫn chênh nhau, đúng như thiết kế: bài có 2 ý đối chứng cố tình trượt lọc.
- Chưa có điểm theo từng ý, nên chưa biết bộ lọc có xếp đúng thứ tự trong nội bộ 5 ý (2 ý qua lọc > ý lưỡng lự > 2 ý đối chứng) hay không. Cần chủ kênh xếp hạng 5 ý để kiểm điều này.

**Điểm từng ý (chủ kênh, 21:39, thang 10):**

| Ý | Bộ lọc dự đoán | Chủ kênh | Lời chủ kênh |
|---|---|---|---|
| 1 Hà mã | lưỡng lự (rủi ro G7) | **9** | |
| 2 Sói | qua | **4** | "câu title không làm rõ được ý… tôi hiểu bạn ngụ ý gì nhưng cách trình bày kém khiến nó không hấp dẫn" |
| 3 Nước mắt cá sấu | đối chứng, trượt G6 | **5** | "thiếu hứng thú nhất" |
| 4 Báo sư tử | qua | **7** | |
| 5 Gấu mùa thu | đối chứng, trượt G4 và G7 | **9** | "tương đối hay ho và tương đối gây tò mò" |

**Phân tích lỗi:**
1. **G6 đứng vững.** Ý duy nhất không có cái giá cho người xem (cá sấu) là ý chủ kênh thấy thiếu hứng thú nhất. Bốn ý có cái giá cấp 1 đều từ 7 điểm trở lên, trừ ý sói, và ý sói hỏng vì cách viết chứ không vì ý.
2. **Claude áp sai G7 hai lần trong cùng một lượt, cùng một kiểu.** Claude cho rằng người xem sẽ tự đoán "hà mã bảo vệ lãnh thổ" và "gấu đói trước khi ngủ đông", nên hạ hai ý đó. Cả hai được 9 điểm. Đây đúng là lỗi "Mosquito Magnets" trong phép thử thị trường (7,8 lần). Root cause: Claude biết các đáp án đó, nên tưởng người xem cũng biết. Đây là lời nguyền của người biết nhiều (G2), áp vào khâu chấm G7. Hệ quả: Claude không được tự phán G7 bằng kiến thức của mình. G7 phải dựa vào bằng chứng về niềm tin đại chúng (pop-maps, câu hỏi có sẵn trên vidIQ, short đã trả lời chưa) hoặc để chủ kênh chấm.
3. **G4 không phải điều kiện bắt buộc.** Ý gấu mùa thu không có va chạm vẫn được 9 điểm, khớp với phép thử thị trường (danh sách có cái giá cấp 1 gắn với nơi người xem sống vẫn thắng 46–83 lần). Điểm chung: cái giá cấp 1, cụ thể, gắn với một tình huống người xem có thể gặp (mùa thu, đi bộ đường dài), và câu mở đầu giữ kín đáp án. Đề xuất: G6 là cửa đầu; G4 là hệ số nhân mạnh, không phải điều kiện loại. Đề xuất này mâu thuẫn với ghi chú [17/11] trong DNA 0.1 và cửa đầu ở 0.3, nên **phải chờ chủ kênh duyệt** (quy tắc 5 của sổ).
4. **Ý sói hỏng ở khâu viết tiêu đề, không ở bộ lọc.** Tiêu đề vi phạm G2: chữ "the monster" ngụ ý những con sói ăn thịt người trong lịch sử, nhưng tiêu đề không hề nhắc tới chúng (ngụ ý ẩn). Tiêu đề còn dồn con số, vùng địa lý và mốc thời gian vào một mệnh đề (ma sát G1). Bộ lọc đúng, Claude viết sai.

**Kết luận phép thử 3:** chủ kênh thấy khả năng chọn ứng viên đã ổn định hơn. Hai lỗi còn lại đều là lỗi Claude *áp dụng* giá trị (G7 nhiễm kiến thức của Claude; tiêu đề vi phạm G2), không phải giá trị sai. Riêng G4 có hai nguồn bằng chứng độc lập (thị trường mù và chủ kênh chấm mù) cho thấy nó không nên là cửa loại.
