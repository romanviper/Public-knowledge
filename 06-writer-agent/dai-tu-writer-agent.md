# Đại tu writer Agent: từ "đúng kiến trúc" tới "thi công tốt" (bản 2, 11/10/2026)

**Đọc cùng:** `mau-van-tham-chieu.md` (thư viện mẫu văn, bắt buộc với khâu Thi công và Nghiệm thu), `chuan-viet-cold-open.md`, `chuan-doan-mo-dau.md`, `cold-open-centaurs-v4.md`.

**Quyết định của người dùng (11/10):**
- Đồng ý chẩn đoán và quy trình ba vai trong file này.
- Tiếng Việt là bản gốc; tiếng Anh là bản chuyển ngữ riêng (hướng (a) ở mục 10).
- Writer không viết tự do: câu chữ phải tham chiếu từ tác phẩm văn học chất lượng cao (xem `mau-van-tham-chieu.md`).
- Trao toàn quyền cho Claude thực hiện tu sửa.
**Phạm vi:** file này không thay hai chuẩn cũ ở tầng cấu trúc (nhịp FoC, J1–J8, sổ dữ kiện). Nó thay **toàn bộ phần ngôn ngữ** và **thêm hai khâu mới** vào quy trình.

Cách ghi: **[NGƯỜI DÙNG]** là nhận định của người dùng; **[CLAUDE]** là chẩn đoán và đề xuất, chưa được duyệt.

---

> **ĐÃ BỊ THAY (12/10):** chuẩn hiện hành là `cach-giao-viec-writer.md` (writer viết thẳng tiếng Anh). File này giữ làm hồ sơ chẩn đoán và bài học.

## ĐÍNH CHÍNH 11/10, 23:40 (đọc trước mọi mục khác)

[NGƯỜI DÙNG] v4 "hoàn toàn chưa thể để người đọc được". Claude mới sửa ở tầng từ vựng; câu cú vẫn không tự nhiên, dùng từ không phù hợp. Ví dụ người dùng chỉ ra: "Bạn gặp họ như thế trong không biết bao nhiêu sách truyện, phim ảnh. Nhưng hiếm ai theo chân họ về tới nhà." Người dùng viết lại đoạn mở làm mẫu:

> Nhắc đến nhân mã, có lẽ ai trong chúng ta cũng lập tức bật ra cùng một hình dung: một sinh vật nửa người nửa ngựa lướt qua những trang sách hay khung hình điện ảnh quen thuộc. Nhưng dường như mọi hiểu biết chỉ dừng lại ở lớp vỏ ngoại hình ấy. Chúng ta chưa từng thực sự biết tập tính sinh hoạt của họ ra sao, văn hóa của họ hình thành thế nào; càng xa lạ hơn với việc nền văn minh ấy đã manh nha trỗi dậy rồi lụi tàn ra sao theo dòng thời gian. Đằng sau cái bóng của huyền thoại, trải nghiệm sống thực sự của từng cá thể nhân mã trong thế giới của riêng họ vẫn là một khoảng trống mờ mịt đối với số đông.

**Mốc vàng số 1:** đoạn trên. Mọi khâu viết và nghiệm thu so với mốc của người dùng, không so với luật Claude tự đặt. Lý do: ở lần chạy v4, sub-agent nghiệm thu được đưa luật của Claude nên chỉ xác nhận lại gu của Claude (chấm 8,25), trong khi người dùng thấy không đọc được.

**Bãi bỏ (chính các luật này đẩy văn v4 thành vụn, gượng):**
- Mục 4.1 tư thế "kể bên bếp lửa", khẩu ngữ nghiêng miền Bắc; mục 4.3 khuyến khích tiểu từ, cặp từ đôi, thành ngữ dân gian.
- Luật 5.1 số 1, 2, 4 ("một", "Đó là một", "đã") và các số đo "một/đã/ấy". Mốc vàng dùng "một", "đã", "Đó là" bình thường. Số đo từ vựng không bắt được lỗi thật.
- Giới hạn câu một hơi dưới 30 âm tiết; cấm "chúng ta"; né Hán Việt; cấm từ trừu tượng, từ cảm xúc ("lụi tàn"…) và dấu hai chấm ở phần người kể.
- "Mỗi câu phải quay phim được" chỉ còn áp cho cảnh, không áp cho lời người kể.

**Nguyên tắc rút từ mốc vàng:**
1. Mạch lập luận liền: câu sau nối câu trước bằng quan hệ nói ra được (nhưng, dường như, càng… hơn, đằng sau…). Người nghe không phải tự suy ra quan hệ.
2. Nói thẳng ý trước; hình ảnh chỉ đỡ cho ý, không thay ý. Ẩn dụ phải tự hiểu được ngay ("lớp vỏ ngoại hình", "khoảng trống mờ mịt"), không ẩn dụ phải giải mã ("theo chân họ về tới nhà").
3. Câu đủ thành phần, có chủ ngữ. Không viết kiểu nén, lược chủ ngữ ("Mình người thân ngựa, tay lăm lăm cây cung, phi dọc bìa rừng…").
4. Giọng người dẫn chuyện có học, trang trọng vừa phải. Hán Việt thông dụng là bình thường (hình dung, tập tính, văn hóa, văn minh, huyền thoại, trải nghiệm). Gọi người nghe là "chúng ta".
5. Kết hợp từ đúng sắc thái: "bật ra cùng một hình dung", "dừng lại ở", "manh nha trỗi dậy rồi lụi tàn". Không "gặp họ trong sách".
6. Câu được phép dài, nhiều vế, có dấu chấm phẩy, miễn mạch lạc. Liệt kê song song được dùng để mở rộng ý.
7. Khiêm tốn bằng từ rào ("có lẽ", "dường như"), không bằng khẩu ngữ.
8. Lỗi văn dịch nguy hiểm nhất không nằm ở từ mà ở **phép tu từ tiếng Anh bê sang** (ví dụ "the story never follows them home").

---

## 1. Vấn đề người dùng nêu

[NGƯỜI DÙNG] Bố cục và thiết lập đã đúng ý, nhưng cách xử lý ngôn ngữ và dùng từ còn kém. "Bám đúng kiến trúc nhưng thi công kém": nhìn tổng thể thì đúng hình, nhưng chất lượng nội dung chưa cao.

## 2. Chẩn đoán gốc: vì sao quy trình hiện tại sinh ra văn "đúng hình, kém chất" [CLAUDE]

Lỗi không nằm ở một lần viết. Nó nằm ở cách quy trình được dựng. Có năm nguyên nhân.

### R1. Không có ai chịu trách nhiệm về câu chữ
- Quy trình có kiến trúc sư (chuẩn, J1–J8), có giám sát (phản biện mù), nhưng **không có thợ hoàn thiện**. Người viết cấu trúc tự viết luôn câu chữ, rồi Claude chỉ "áp sửa tối thiểu".
- Thang chấm cho ngôn ngữ **1/10** (đoạn dẫn dắt) và **1,5/10** (cold open). Phần còn lại là cấu trúc. Người viết tối ưu cho thứ được chấm.

### R2. Chuẩn ngôn ngữ toàn là lệnh cấm, không có mẫu để bắt chước
- Mục 4 của chuẩn gốc là danh sách cấm, lấy từ catalog Unslop. Catalog này mô tả mẫu văn máy **tiếng Anh**.
- Phần "bắt buộc" chỉ có các câu chung chung: "từ thuần, giản dị", "nhịp nói".
- **Tránh được lỗi không có nghĩa là có giọng.** Một văn bản không phạm lệnh cấm nào vẫn có thể nhạt. Kết quả là văn sạch, an toàn, không có chữ nào "đắt".
- Mẫu duy nhất người viết được đọc là transcript **tiếng Anh** (FoC, LEMMiNO, Thought Potato…). Người viết học nhịp câu tiếng Anh rồi viết bằng chữ Việt.

### R3. Tiếng Việt được chấm qua bản tiếng Anh
- Vòng 1 của phản biện mù đóng vai người xem Mỹ, **nghe bản tiếng Anh**.
- Câu tiếng Việt càng dựng theo cú pháp tiếng Anh thì dịch càng trơn, nên điểm càng cao. **Quy trình ngầm thưởng cho văn dịch.**
- Hệ quả là **văn lai hai chiều**:
  - Bản Việt mang cú pháp Anh: "Có một thế giới, ở đó nhân mã từng có quê" (*There is a world where…*).
  - Bản Anh lại mang cú pháp Việt: "Even the idea that they once lived on that land, the game never says" (đề–thuyết kiểu Việt, nghe lạ với tai Mỹ); "I worked it out, as a guess".
  - Văn bản không thật sự sống trong ngôn ngữ nào.

### R4. Brief quá tải ràng buộc, nên người viết viết kiểu điền ô
- Người viết nhận cùng lúc 8 nhiệm vụ J, 6 cổng cứng, danh sách cấm và thang chấm. Họ viết để tick đủ ô.
- Lỗi "máy móc" của v1 (mỗi đoạn một chức năng) **không mất đi mà bị đẩy xuống tầng câu**. Ví dụ ba câu liền nhau trong v3 chính là ba ý của J5, xếp hàng:
  > "Tôi đoán ra, từ những dấu vết thế giới ấy để lại. Chỗ nào còn trống, tôi lấp bằng lịch sử… Chỗ nào là đoán, tôi sẽ nói là đoán."

### R5. Chưa ai định nghĩa giọng
- Người kể là ai, ngồi đâu, kể cho ai, nói giọng vùng nào: chưa có.
- Tomas (một lái buôn ghi sổ hàng) và người kể nói cùng một giọng.

---

## 3. Bằng chứng trong v3

### 3.1 Số đo văn dịch (toàn bài, 961 âm tiết)
| Dấu hiệu | Số lần | Trên 100 âm tiết | Ghi chú |
| --- | --- | --- | --- |
| "một" | 37 | 3,9 | Phần lớn là mạo từ kiểu Anh (*a/an*), không phải để đếm |
| "của" | 12 | 1,2 | |
| "đã" | 9 | 0,9 | Đánh dấu thì quá khứ kiểu Anh |
| "ấy" | 9 | 0,9 | Dùng như *that*; "vùng đất ấy" lặp 4 lần |
| "nó" / "chúng" chỉ vật | 6 / 3 | 0,9 | Đại từ kiểu *it/them*; tiếng Việt thường lặp danh từ hoặc lược |

### 3.2 Từng câu: lỗi gì, người Việt kể thì nói thế nào
| Câu trong v3 | Lỗi | Cách nói Việt (ví dụ) |
| --- | --- | --- |
| Hình dáng nhân mã thì ai cũng **thuộc**. | Kết hợp từ lệch: "thuộc" đi với bài, đường, mặt người | Nhân mã thì ai cũng hình dung ra. |
| **Có một thế giới, ở đó** nhân mã từng có quê. | Calque *There is a world where* | Ở một thế giới nọ, nhân mã từng có quê hẳn hoi. |
| Quê ấy **là một** vùng đất kẹp giữa **một** vương quốc… | Calque *It was a… a…* | Quê họ là dải đất nằm kẹp giữa vương quốc loài người và cánh rừng của người elf. |
| Hai bên **đánh nhau ngang qua** vùng đất ấy | Calque *went to war across* | Hai bên đánh nhau trên dải đất ấy, đời cha chưa dứt đã sang đời con. |
| …nằm trên Antagarich, **một lục địa** người ta vẽ ra cho **một** trò chơi năm 1999. | Đồng vị ngữ *X, a Y* | Dải đất đó thuộc lục địa Antagarich. Lục địa này người ta vẽ ra năm 1999, cho một trò chơi điện tử. |
| **Trò chơi ấy**, Heroes of Might and Magic III, **gần như không trả lời**. | Đồng vị ngữ; nhân hóa vật làm chủ ngữ của động từ người | Hỏi chính trò chơi thì gần như chẳng được gì. |
| **Tôi đoán ra, từ** những dấu vết… | Calque *I worked it out, from*; "đoán ra" lại mang nghĩa đã biết chắc | Đấy là tôi đoán, lần theo những dấu vết thế giới này còn để lại. |
| **Nếu tôi làm đúng**, nghe xong tập này… | Calque *If I get this right* | Nếu tôi kể khéo, thì nghe hết tập này… |
| …một chuyện do tôi dựng lên**, về một đêm có bão** trên chính vùng đất ấy. | Cụm giới từ treo cuối câu kiểu Anh | Tôi xin mở đầu bằng một chuyện tôi tự nghĩ ra, chuyện một đêm bão trên chính dải đất này. |
| Đường ngắn nhất cắt ngang **vùng đất cuộc chiến năm xưa đã đi qua**. | Mệnh đề quan hệ kiểu *the land the war passed through* | Đường gần nhất thì phải băng qua chỗ chiến trường năm xưa. |
| **Đó là một** ngôi nhà bằng đá… | Calque *It was a* | Hóa ra là một ngôi nhà đá, nửa vùi vào sườn gò. |
| Trên phiến đá ngưỡng cửa **có những** vết lõm hình móng guốc… | Calque *There were* | Phiến đá ngưỡng cửa lỗ chỗ vết móng guốc, vết nào cũng to hơn bàn tay, vết nọ đè lên vết kia. |
| Nó có bốn chân và thân sau **của một** con ngựa. Từ chỗ đáng lẽ là cổ ngựa, mọc lên nửa trên **của một** con người… | Giải thích thứ ai cũng biết (đúng lỗi chuẩn gốc đã cấm ở v1) | Thân ngựa, mình người, hai tay khoanh trước ngực. |
| Có đứa nào **đã** cầm nó lâu lắm. | "đã" thừa; câu nhạt cho một dòng ghi sổ | Đứa nào cầm lâu lắm mới mòn được thế. |
| …để đốn một loại gỗ làm cung **rất tốt**. | Tính từ nhạt | …để đốn gỗ làm cung. (Bỏ hẳn, hoặc thay bằng một chi tiết cụ thể nếu sổ dữ kiện có.) |
| **Có lẽ anh đã tự hỏi**, ai lại dựng… | Calque nguyên câu FoC *They must have wondered* | Hẳn anh cũng có lúc tự hỏi. Nhà gì mà không có lấy một bậc thang, một chỗ ngồi? |
| …như thể **chúng** có thật… dựng lại **chúng**… nhìn **chúng**… | "chúng" chỉ vật, 3 lần trong 2 câu | Tôi coi những thế giới tưởng tượng như có thật. Nhặt từng dấu vết còn sót lại, tôi dựng lại thế giới ấy, rồi kể sao cho bạn nhìn nó theo cách bạn chưa từng nghĩ tới. |
| Muốn trả lời Tomas, phải quay về vùng đất ấy, **từ hồi** nó còn chưa thành bụi. | "từ" sai nghĩa | Muốn trả lời Tomas, phải ngược về dải đất ấy, về hồi nó còn chưa thành bụi. |

### 3.3 Những câu đang tốt (giữ làm mẫu nội bộ)
Đây là các câu cho thấy người viết **có thể** viết tốt khi đứng bên trong cảnh. Chúng là mốc chuẩn cho giọng kênh.
- "bánh xe lún vào lớp bụi mịn như tro bếp"
- "Cát quất vào má rát buốt, lũ bò rống lên rồi đứng lì giữa đường."
- "Họ nắm dây dắt bò, dò từng bước"
- "tròn và rộng như sân đập lúa ở làng tôi"
- "Ai sống ở đây thì nấu ăn không cần cúi xuống, và có lẽ ăn đứng."
- "Tôi áp tay mình lên một dấu. Hai bàn tay vừa khít nhau."

Điểm chung: động từ thuần Việt cụ thể, so sánh bằng đồ quen tay của người Việt, không có mạo từ "một" thừa, người làm chủ ngữ.

---

## 4. Sổ tay giọng (thay cho phần "bắt buộc" chung chung)

Mỗi mục dưới đây có mẫu văn tương ứng trong `mau-van-tham-chieu.md`: người kể học Sơn Nam và Tô Hoài; nhân chứng học Lê Hữu Trác; cảnh học Thạch Lam và Đoàn Giỏi; truyền thuyết và lịch sử học Nguyễn Huy Thiệp.

### 4.1 Người kể [CLAUDE đề xuất; người dùng trao toàn quyền 11/10, đang áp dụng]
- **Tư thế:** một người lớn ngồi kể chuyện cho một người bạn bên bếp lửa. Không đọc bản tin, không giảng bài, không thuyết minh phim tài liệu.
- **Thái độ:** chân thành, hơi khiêm tốn ("Nếu tôi kể khéo…"), thành thật về chỗ mình đoán. Không kịch hóa.
- **Vùng giọng:** chọn một và giữ nguyên. Đề xuất: khẩu ngữ phổ thông nghiêng miền Bắc ("đấy", "dăm", "lũ bò"), vì v3 đã nghiêng sẵn về phía này.
- **Xưng hô:** "tôi" và "bạn". Không "chúng ta", không "các bạn".

### 4.2 Giọng nhân chứng (ví dụ Tomas)
- Lái buôn biết chữ đủ để ghi sổ hàng. Câu ngắn, ghi sự việc, đo bằng đồ quen tay: gang tay, bước chân, sân đập lúa.
- Không bình luận cảm xúc. Cho phép đúng một câu riêng tư ở cuối mỗi lần ghi.
- Phải nghe khác người kể. Phép thử: che tên đi, vẫn biết câu nào của ai.

### 4.3 Chất liệu tiếng Việt cần dùng (có chừng mực)
- **Tiểu từ khẩu ngữ:** thì, mà, chứ, đấy, hẳn hoi, cơ, đâu. Đây là chỗ giọng kể Việt sống nhất. Văn dịch gần như không có tiểu từ.
- **Cặp từ đôi và từ láy:** có nhà có cửa, có con có cái, lỗ chỗ, thoai thoải, lăm lăm.
- **Động từ chuỗi:** lần xuống, dò từng bước, thò tay vào túi.
- **Thành ngữ dân gian khi khớp nghĩa:** đời cha sang đời con. Không dùng thành ngữ Hán Việt sáo, không văn biền ngẫu.
- **Câu đề–thuyết:** "Lục địa này người ta vẽ ra năm 1999." "Chuyện họ từng có quê ở đó, trò chơi cũng không hề nhắc."

---

## 5. Luật thi công tiếng Việt (thay mục 4.2 của chuẩn gốc; mục 4.1 vẫn giữ)

### 5.1 Cấu trúc câu (có thể đếm)
1. **"một"** chỉ dùng khi đếm, hoặc trong "một… nào", "một… nọ". Mục tiêu tổng, kể cả các lần dùng hợp lệ: dưới 3 trên 100 âm tiết (v3: 3,9; đoạn mẫu mục 9: 2,7). Con số chỉ để báo động; tai mới là người quyết.
2. **Cấm** "Có một X, ở đó…", "Đó là một…", "Có những…" theo nghĩa *There is / It was a / There were*.
3. **Cấm đồng vị ngữ** "X, một Y" và "Y ấy, X,". Tách câu, hoặc dùng câu đề–thuyết.
4. **"đã"** chỉ dùng khi cần phân biệt thời và ngữ cảnh chưa đủ. Ưu tiên từ chỉ thời gian: hồi, năm xưa, lúc ấy, sáng ra.
5. **"nó" / "chúng" chỉ vật:** lặp lại danh từ, hoặc lược chủ ngữ. Tối đa một lần mỗi đoạn.
6. **"ấy"** không được thay cho *that* ở mọi chỗ. Đổi sang "đó / này / kia", gọi thẳng tên, hoặc bỏ.
7. **Chủ ngữ của động từ người phải là người.** Không viết "trò chơi trả lời", "câu chuyện theo họ về nhà".
8. **Không treo cụm giới từ dài sau dấu phẩy ở cuối câu** ("…, về một đêm có bão").
9. **Không xếp quá hai trạng ngữ trước chủ ngữ.**
10. **Không giải thích thứ người nghe đã biết** (hình dáng nhân mã, bão là gì…).

### 5.2 Chất lượng (đọc bằng tai)
11. Mỗi đoạn có ít nhất một chữ "đắt": một động từ, một so sánh hay một tiểu từ mà người dùng chỉ ra được.
12. Mỗi câu trong cảnh phải quay phim được (giữ từ chuẩn gốc).
13. **Phép thử người kể chuyện:** đọc to từng câu và hỏi "một người Việt kể chuyện có nói đúng câu này không?". Không thì viết lại, không vá.

---

## 6. Quy trình mới: tách ba vai [CLAUDE]

| Bước | Vai | Nhận gì | Làm gì | Ai chấm |
| --- | --- | --- | --- | --- |
| 1 | **Kiến trúc** (giữ như cũ) | Chuẩn cấu trúc, J1–J8, sổ dữ kiện | Ra **bản khung**: thứ tự nhịp, ý của từng câu, dữ kiện dùng. Được phép viết thô | Phản biện cấu trúc (thang chấm cũ, bỏ dòng ngôn ngữ) |
| 2 | **Thi công** (MỚI) | Bản khung đã duyệt + file này + mục 3.3. **Không** nhận J1–J8 hay thang chấm cấu trúc | Viết lại **mọi câu**. Khóa: ý, dữ kiện, thứ tự nhịp. Mở: toàn bộ câu chữ. Với đoạn khó, viết 2 phương án giọng | |
| 3 | **Nghiệm thu ngôn ngữ** (MỚI) | Bản thi công + file này. Đọc **tiếng Việt** | (a) Chạy số đo mục 3.1; (b) đánh dấu từng câu "người Việt không nói thế" kèm lý do; (c) chấm mục 7 | Trả về Thi công nếu trượt |
| 4 | **Chuyển ngữ** (MỚI, tách riêng) | Bản Việt đã nghiệm thu + mẫu FoC tiếng Anh | Chuyển ngữ (transcreation), không dịch sát. Được đổi cấu trúc câu để nghe tự nhiên với tai Mỹ | Phản biện vãng lai Mỹ chấm **chỉ bản này** |
| 5 | **Claude** | Tất cả | Kiểm dữ kiện. **Không** sửa câu chữ "tối thiểu"; lỗi câu chữ trả về bước 2 | |
| 6 | **Người dùng** | Bản Việt (và bản Anh) | Nghe như khán giả vãng lai, quyết định | |

**Quy tắc chặn:** không bao giờ chấm chất lượng tiếng Việt qua bản tiếng Anh, và ngược lại.

---

## 7. Thang chấm ngôn ngữ (dùng ở bước 3)

**Cổng cứng:** trượt bất kỳ luật nào ở mục 5.1 quá 2 lần trong toàn bài thì trả về, bất kể điểm.

| Tiêu chí | Điểm |
| --- | --- |
| Giọng người kể nhất quán, đúng tư thế mục 4.1 | 2 |
| Giọng nhân chứng khác người kể, đúng mục 4.2 | 1,5 |
| Không văn dịch (mục 5.1, đọc kèm số đo) | 2 |
| Chữ "đắt": động từ, so sánh, tiểu từ cụ thể và tươi | 2 |
| Nhịp đọc to: một hơi, xen dài ngắn, không vấp | 1,5 |
| Không câu nào phải nghe lại mới hiểu | 1 |

**Ngưỡng:** từ 8/10. Điểm cuối của một bản = điểm cấu trúc (bước 1) và điểm ngôn ngữ (bước 3), cả hai đều phải qua ngưỡng. Không cộng gộp để cái này bù cái kia.

---

## 8. Brief cho agent Thi công (dán thẳng làm prompt)

```
Bạn là thợ hoàn thiện câu chữ cho kịch bản podcast kể chuyện bằng tiếng Việt, đọc thành tiếng.

Bạn nhận một BẢN KHUNG đã được duyệt về cấu trúc. Thứ tự đoạn, ý của từng câu và mọi dữ kiện đã KHÓA. Bạn không được thêm dữ kiện, bớt ý hay đổi thứ tự.

Việc của bạn là viết lại TỪNG CÂU sao cho nghe như một người Việt đang kể chuyện cho bạn mình bên bếp lửa. Không phải văn dịch, không phải bản tin, không phải bài giảng.

Đọc kỹ sổ tay giọng, luật thi công và thư viện mẫu văn (đính kèm). Mỗi đoạn phải học kỹ thuật của mẫu được chỉ định cho phần đó: người kể học Sơn Nam và Tô Hoài, sổ nhân chứng học Lê Hữu Trác, cảnh học Thạch Lam và Đoàn Giỏi, đoạn lịch sử học Nguyễn Huy Thiệp. Học kỹ thuật, không chép câu neo, không nhại giọng tác giả. Các câu ở mục 3.3 là mốc chuẩn: viết sao cho cả bài đạt độ tươi của những câu đó.

Cách làm:
1. Với mỗi câu trong bản khung, tự hỏi: nếu tôi kể chuyện này bằng miệng, tôi sẽ nói câu này thế nào? Viết câu đó ra.
2. Rà lại theo mục 5.1. Câu nào mang cú pháp tiếng Anh (mạo từ "một", "Có một… ở đó", "Đó là một", đồng vị ngữ, "đã" và "nó/chúng" thừa, vật làm chủ ngữ cho động từ người) thì viết lại từ đầu, không vá.
3. Đọc to toàn bài. Câu nào vấp hoặc phải đọc lại thì sửa.
4. Với 2 đoạn khó nhất, viết 2 phương án giọng khác nhau.

Trả về:
- Bản hoàn thiện.
- Bảng đối chiếu: câu khung → câu mới, chỉ cho những câu đổi nhiều.
- Số đo mục 3.1 của bản mới.
- Với mỗi đoạn: tên mẫu đã học và kỹ thuật đã dùng.
```

---

## 9. Đoạn mẫu: đoạn dẫn dắt v3 sau khi thi công

Cùng bản khung, cùng dữ kiện, cùng thứ tự nhịp với v3. Chỉ đổi câu chữ.

> Nhân mã thì ai cũng hình dung ra. Mình người thân ngựa, tay lăm lăm cây cung, phi dọc bìa rừng rồi mất hút sau hàng cây. Bạn gặp họ như thế trong không biết bao nhiêu sách truyện, phim ảnh. Nhưng hiếm ai theo chân họ về tới nhà. Còn họ mất nhà ra sao, thì gần như chưa ai kể.
>
> Ở một thế giới nọ, nhân mã từng có quê hẳn hoi. Quê họ là dải đất nằm kẹp giữa vương quốc loài người và cánh rừng của người elf. Hai bên đánh nhau trên dải đất ấy, đời cha chưa dứt đã sang đời con. Đến lúc hai bên thôi đánh, trên đó chẳng còn bóng một nhân mã nào.
>
> Dải đất đó thuộc lục địa Antagarich. Lục địa này người ta vẽ ra năm 1999, cho một trò chơi điện tử.
>
> Vậy nhân mã mất quê ra sao?
>
> Hỏi chính trò chơi thì gần như chẳng được gì. Về nhân mã, Heroes of Might and Magic III để lại đúng một tấm hình, dăm con số, vài dòng trong sách hướng dẫn. Không nhân mã nào có tên. Chuyện họ từng có quê ở đó, trò chơi cũng không hề nhắc. Đấy là tôi đoán, lần theo những dấu vết thế giới này còn để lại. Chỗ nào trống, tôi lấy lịch sử các dân du mục có thật mà lấp vào. Chỗ nào đoán, tôi nói rõ là đoán.
>
> Nếu tôi kể khéo, thì nghe hết tập này, bạn sẽ thấy nhân mã là một dân tộc có nhà có cửa, có con có cái, rồi đến một ngày phải bỏ quê mà đi. Tôi xin mở đầu bằng một chuyện tôi tự nghĩ ra, chuyện một đêm bão trên chính dải đất này.

**Số đo (298 âm tiết):** "một" 2,7 (đoạn này trong v3: cao hơn, phần lớn là mạo từ); "đã" 0,3; "ấy" 0,3; "nó/chúng" 0.

**Thay đổi chính:**
- Bỏ calque: "Có một thế giới, ở đó", đồng vị ngữ, "Trò chơi ấy… không trả lời", "Nếu tôi làm đúng", cụm giới từ treo cuối câu.
- Thêm chất liệu Việt: tiểu từ (thì, hẳn hoi, đấy, mà), cặp từ đôi (có nhà có cửa, có con có cái), thành ngữ (đời cha chưa dứt đã sang đời con), từ láy (lăm lăm).
- "Vậy nhân mã mất quê ra sao?" nối thẳng sang "Hỏi chính trò chơi thì…": câu hỏi trung tâm và câu khai trung thực giờ là một mạch, không còn là hai ô J3, J5.
- "Mình người thân ngựa" ở đầu bài có thể được cảnh Tomas gọi lại ("Thân ngựa, mình người, hai tay khoanh trước ngực") khi tả bức tượng.

**Hệ quả cho bản tiếng Anh:** các cặp từ đôi và thành ngữ không dịch sát được. Đây chính là lý do bước 4 phải là chuyển ngữ, không phải dịch.

---

## 10. Kết quả chạy thử quy trình mới (11/10)

Cold open v3 đi qua khâu Thi công, Nghiệm thu và Chuyển ngữ, ra v4 (`cold-open-centaurs-v4.md`).

| Khâu | Kết quả |
| --- | --- |
| Nghiệm thu mù tiếng Việt (so v3 và v4, giấu nhãn) | v4: 8,25/10; v3: 5,0/10. Áp 13 sửa |
| Số đo văn dịch, toàn bài | "một" 3,9 → 2,2; "đã" 0,9 → 0; "ấy" 0,9 → 0,5; "chúng" 0,3 → 0 (trên 100 âm tiết) |
| Phản biện tiếng Anh (người xem Mỹ vãng lai, rồi biên tập viên) | Lần 1: 7/10; sau sửa: 8,5/10 |

**Bài học thêm:**
- Bản nháp đầu của v4 chép gần nguyên hai câu neo trong thư viện mẫu. Đã sửa thư viện: câu neo giờ dùng chất liệu khác cảnh trong kịch bản, và nghiệm thu đánh lỗi khi trùng từ bốn chữ liền.
- Phản biện tiếng Anh đề xuất ba thay đổi cấu trúc (cắt câu hỏi trung tâm, cắt khối trung thực, dời đoạn chiến tranh). Không áp dụng vì cấu trúc đã khóa; ghi lại để người dùng quyết.

## 11. Câu hỏi đã chốt
1. **Ngôn ngữ gốc:** tiếng Việt là bản gốc, tiếng Anh là bản chuyển ngữ riêng có phản biện riêng. [NGƯỜI DÙNG, 11/10]
2. **Sổ tay giọng mục 4.1 và đoạn mẫu mục 9:** người dùng trao toàn quyền; đang áp dụng, có thể chỉnh khi người dùng nghe v4.
