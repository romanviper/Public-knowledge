# Review báo cáo Gemini R8: chọn sinh vật cho tập 1 (13/10/2026)

Báo cáo gốc: `claude/r8-bao-cao-gemini.md`. Prompt: `claude/prompt-r8-chon-sinh-vat-tap-dau.md`.

Cách ghi: **[GEMINI]** khẳng định của báo cáo; **[CLAUDE]** nhận định của Claude (dựa trên hiểu biết tới giữa 2026, chưa tra lại); **[CẦN KIỂM]** phải xác minh trước khi dùng vào kịch bản.

---

## 1. Kết luận nhanh

- Báo cáo **dùng được để chọn hướng**, không dùng được làm cơ sở dữ kiện cho kịch bản. Dữ kiện phải đi qua một vòng research riêng (bước "facts base" của quy trình module).
- [CLAUDE] Đồng ý với Gemini: **tê giác Sumatra là ứng viên tập 1 mạnh nhất**, nhưng vì lý do khác với lý do Gemini nêu. Lý do thật là nó khớp cảm xúc kênh tốt nhất, không phải vì "đế chế 50 triệu năm".
- Con lười là ứng viên tập 2 tốt. **Gharial yếu hơn báo cáo nói**: cái móc chính "sống sót qua tiểu hành tinh" đang bị khoa học tranh cãi.

## 2. Độ tin cậy của báo cáo

1. **Điểm số bị thổi phồng.** Prompt cấm cho điểm tối đa khi dữ liệu không ủng hộ, vậy mà top 3 được 29, 28 và 27 trên 30. Có 15 ô điểm 5, kể cả "Khoảng trống 5" vốn không có số liệu kiểm chứng. Bảng còn xếp sai thứ tự: vaquita 21 điểm đứng hạng 9, trên năm loài 22–23 điểm.
2. **Phần lớn link là link bọc `google.com/search?q=…`**, nên không chứng minh được nguồn đã thực sự được mở: Prothero 2005, Liu 2021, Delsuc 2019, Brochu 2003, Janke 2005, Bemis 1997, Meyer 2017, Lord 2020, IUCN pháp lý về cá tầm, NatGeo 2019, Cincinnati Zoo. Chỉ vài link trỏ thẳng: rhinos.org, IUCN 6553, IUCN 8966, Nature (Presslee), PNAS (Gheerbrant).
3. **Trích dẫn ghép nhầm.** "Delsuc et al., 2019, Nat. Ecol. Evol." lại trỏ tới bài của Presslee. [CLAUDE] Delsuc 2019 đăng ở *Current Biology*.
4. **Nhận diện và độ bão hòa không có số liệu thật.** Google Trends dạng "75–100 điểm" là chỉ số tương đối, không có mốc so sánh nên vô nghĩa. Các video và lượt xem nêu ra không có link: "The Tale of the Megarhino", kênh "Anthöny Pain", "Sloth crosses the street 25M". Câu "hoàn toàn chưa có video dài" là khẳng định phủ định, không có bằng chứng tìm kiếm. **[CẦN KIỂM]** toàn bộ.
5. **Báo cáo viết lời kể dù prompt cấm**, với những cụm như "đế chế", "thành trì cuối cùng", "chiến binh thảo nguyên băng giá", "bình thản bơi qua". Phần này bỏ qua, chỉ lấy dữ kiện.

## 3. Lỗi và điểm đáng ngờ về dữ kiện

| Khẳng định [GEMINI] | Nhận định [CLAUDE] |
| --- | --- |
| *Paraceratherium* tuyệt chủng ở giữa Miocene (~14 triệu năm) do cỏ C4 | Sai mốc. *Paraceratherium* biến mất khoảng cuối Oligocene, đầu Miocene (~23 triệu năm). Nó cũng là **nhánh bên** (họ Paraceratheriidae), không phải tổ tiên tê giác hiện đại. Điều này lại hợp cấu trúc "nhánh bị cắt". |
| *Hyrachyus* là tổ tiên nguyên thủy của dòng tê giác | Vị trí của *Hyrachyus* còn tranh cãi; có tác giả xếp nó gần nhóm heo vòi. [CẦN KIỂM] |
| Gharial thuộc dòng rẽ nhánh từ kỷ Phấn trắng, sống sót qua K-Pg | **Đang tranh cãi mạnh.** Định tuổi phân tử cho thấy *Gavialis* và *Tomistoma* tách nhau muộn hơn nhiều. Các "gharial" kỷ Phấn trắng (*Thoracosaurus*…) có thể chỉ là cá sấu mõm dài hội tụ hình thái, không phải tổ tiên. Báo cáo có nhắc vụ *Tomistoma* nhưng không nhận ra nó làm lung lay chính cái móc "vượt tiểu hành tinh". |
| Voi rừng châu Phi tiến hóa "không mọc ngà" | Hiện tượng được ghi nhận rõ nhất ở **voi đồng cỏ** (Gorongosa, Mozambique). Đàn voi vào hang Kitum ở núi Elgon cũng là voi đồng cỏ, không phải voi rừng. |
| Lười lùn hạ nhịp tim xuống 1/3 khi bơi | Không có nguồn, chưa từng thấy. [CẦN KIỂM] |
| "Hơn một nửa số cá thể lười bị giết khi xuống đất đi vệ sinh" | Diễn đạt sai một khẳng định vốn đã yếu nguồn. [CẦN KIỂM] |
| Lười lùn còn "dưới 100 đến 500" | Các đợt khảo sát cho con số rất khác nhau (đợt đầu chỉ đếm được vài chục con trong rừng ngập mặn; về sau có ước tính cao hơn nhiều). [CẦN KIỂM], ghi rõ là ước tính. |
| Cá tầm: 27 loài, 100% bị đe dọa | Cập nhật IUCN 2022 ghi **26 loài** còn lại, tất cả đều bị đe dọa. Phần hồn của dữ kiện vẫn đúng. |
| Tê giác Sumatra 34–47 con | Hợp với con số IRF hay dùng. Bản thân báo cáo ghi đây là ước tính mô hình (bẫy ảnh, dấu chân). Khi kể phải nói là ước tính. |
| Tam (5/2019), Iman (11/2019): tê giác Sumatra hết ở Malaysia | Khớp hiểu biết của Claude. Vẫn cần nguồn mở thật trước khi dùng. |
| Tê giác lông mượt tuyệt chủng do khí hậu, không do người (Lord et al. 2020) | Khớp hiểu biết của Claude, và đây là dữ kiện **rất quý** cho kênh (xem mục 4). |

## 4. Độ khớp với DNA kênh (phần quan trọng nhất)

Tiêu chí lấy từ `claude/dna-kenh.md`: cửa vào là một cái tên quen; sinh vật đang sống, sắp mất; một dòng hậu duệ; cảm xúc tủi thân, bất lực, được thấu hiểu; không giảng đạo đức; một người làm được hình ảnh.

### Tê giác Sumatra: khớp nhất

- **Cảm xúc khớp gần như tuyệt đối, theo cách khoa học nói thẳng ra.** Loài này không chết vì bị săn hàng loạt nữa. Nó chết vì **quá ít để tìm thấy nhau**: các cá thể sống rải rác trong những mảnh rừng cách biệt. Con cái lâu không sinh sản thì phát triển bệnh ở đường sinh sản: cơ thể hỏng đi vì chờ. Đó chính là "bị bỏ rơi, lạc lõng, bất lực" mà không cần người kể nói ra.
- **Chúng là loài tê giác "hay nói" nhất**, kêu những tiếng cao, như tiếng huýt, vang trong rừng. Một tiếng gọi vào khu rừng không ai đáp là hình ảnh trung tâm tự nhiên của tập. Đây là chỗ người xem tự thấy mình, không cần câu "cũng giống như bạn". [CẦN KIỂM] chức năng của tiếng kêu, không được gán "gọi bạn tình" nếu nguồn không nói vậy.
- **Có cá thể có tên:** Tam và Iman, cặp cuối cùng của Malaysia, không bao giờ sinh sản được với nhau. Đây là chất liệu cho cold open hoặc kết tập.
- **Thế giới dửng dưng mà không có kẻ ác.** Người họ hàng gần nhất, tê giác lông mượt, biến mất khi khí hậu đổi, không phải do người. Thời nay, nguyên nhân chính là sự rời rạc. Cách kể đặt con người vào **một phần của thế giới dửng dưng** (đường, đồn điền) chứ không phải phản diện, nên giữ được kênh khỏi giọng tuyên truyền.
- **Cửa vào:** ai cũng biết "rhino"; nhiều người biết "woolly rhino". Mối nối "tê giác lông mượt vẫn còn một người họ hàng đang sống, và nó có lông" là một cú bất ngờ có sẵn.
- **Cấu trúc nhánh bị cắt rất giàu:** *Paraceratherium* (lớn nhất), *Teleoceras* (dạng hà mã, hóa thạch Ashfall), *Elasmotherium*, tê giác lông mượt, tê giác ở Bắc Mỹ biến mất hẳn.
- **Rủi ro:**
  - (a) Đường hậu duệ trực tiếp từ đầu Eocene tới *Dicerorhinus* mờ ở nhiều đoạn. Phải khai báo đâu là tổ tiên, đâu là họ hàng.
  - (b) **Hình ảnh của chính loài này hiếm.** Nó gần như không thể quay ngoài tự nhiên; tư liệu chủ yếu là cá thể nuôi (Cincinnati, Way Kambas). Mục "HA 4" và "footage USFWS" của Gemini là đáng ngờ. Bù lại, phần lớn tập là các nhánh hóa thạch, có tranh Charles R. Knight và ảnh bảo tàng. [CẦN KIỂM] số lượng ảnh CC của tê giác Sumatra trên Wikimedia Commons và tranh hang động tê giác lông mượt có thể dùng.

### Con lười: ứng viên tập 2 tốt

- Cửa vào mạnh nhất: lười là con vật được yêu thích nhất mạng. Cú lật "chúng từng là những gã khổng lồ" rất mạnh.
- Rủi ro về giọng: hình ảnh văn hóa của lười là **hài, dễ thương**. Người bấm vào có thể chờ một tông khác, nên việc giữ nỗi buồn da diết khó hơn tê giác.
- Cấu trúc "một dòng": hai chi lười trên cây là **hai dòng riêng** cùng leo lên cây. Đây là một chi tiết đẹp nhưng làm cấu trúc rối hơn.
- Lười đất khổng lồ chết chủ yếu do người (giả thuyết săn quá mức), nên nguy cơ giảng đạo đức cao hơn.
- Số liệu lười lùn mù mờ; tư liệu hình ảnh lười lùn hiếm (lười nói chung thì nhiều).

### Gharial: để sau

- Hình ảnh rất đẹp (con đực cõng bầy con), nhưng nhận diện thấp hơn. Cái móc "vượt tiểu hành tinh" lại đứng trên một nền khoa học đang tranh cãi. Không hợp làm tập mở kênh.

### Cá tầm: đáng giữ cho tập giữa

- Chuỗi hơn 200 triệu năm, "cả bộ đều bị đe dọa". Hình ảnh con cá bơi đi bơi lại dưới chân đập là hình ảnh bất lực rất mạnh. Nhưng nhận diện lịch sử thấp và nguyên nhân hoàn toàn do người (đập, trứng cá muối), nên dễ thành phim vận động.

## 5. Tiêu đề

- Gợi ý tiêu đề của Gemini rơi đúng dạng người dùng đã loại: "The Fall of the Rhino Empire", "…Dynasty", "Rulers of…". Một tiêu đề còn **sai dữ kiện**: "The Tragic Extinction of the Rhinoceros", trong khi tê giác chưa tuyệt chủng.
- [CLAUDE] Hướng đáng thử là đóng gói **mối nối bất ngờ và con số**, không đóng gói "đế chế". Chỉ để minh họa, việc đóng gói làm sau:
  - *The Woolly Rhino Has One Living Relative*
  - *The Last Hairy Rhinos Can't Find Each Other*

## 6. Đề xuất bước tiếp

1. Người dùng chọn sinh vật tập 1. Claude đề xuất tê giác Sumatra.
2. Viết prompt R9 cho Gemini: **facts base dòng dõi tê giác**. Nội dung: đường hậu duệ trực tiếp với từng mốc có nguồn mở thật, các nhánh bị cắt, tầng bằng chứng (chứng minh / đồng thuận / tranh cãi), hành vi, cá thể có tên, nguồn hình ảnh CC cụ thể có link. Kèm một mục kiểm bão hòa YouTube có link thật.
3. Song song: chỉnh phần "The show" và giọng trong writer kit sang DNA mới, rồi cho writer viết thử một đoạn về tê giác Sumatra để kiểm giọng "tủi thân, bất lực, được thấu hiểu".
