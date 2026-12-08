# Kế hoạch: dàn ý và viết kịch bản theo module (12/10/2026)

**Trạng thái:** [CLAUDE] đề xuất, chờ người dùng duyệt.
**Đọc cùng:** `cach-giao-viec-writer.md` (công thức brief đã được người dùng xác nhận), `checkpoint-2026-10-11.md`.

## 0. Nhận định

[NGƯỜI DÙNG] muốn: dựng dàn ý, chia thành mẩu nhỏ, mỗi mẩu do một writer viết độc lập, chất lượng không suy giảm qua nhiều lần viết.

[CLAUDE] Hướng này đúng. Một writer mới, context sạch, không mệt và không trôi giọng, nên **chất lượng từng mẩu tự nó không suy giảm**. Rủi ro không mất đi mà **dời chỗ**: từ bên trong mẩu sang
1. **mối nối** giữa hai mẩu (gãy mạch, lặp lại lời chào, nói lại điều đã nói);
2. **lặp xuyên bài** (cùng một hình ảnh, cùng một kiểu so sánh, cùng một kiểu kết đoạn ở nhiều mẩu, vì các writer cùng một "tay");
3. **mạch lớn bị phẳng** (mẩu nào cũng hay, nhưng cả tập không có đà tăng dần, không có chỗ thở, không có cao trào);
4. **trôi dữ kiện** (writer tự thêm chi tiết mâu thuẫn với mẩu khác);
5. **người điều phối trôi**: trong một phiên dài, brief do Claude soạn dễ sơ sài dần. Lỗi "viết bản tóm tắt thay vì một đoạn" ngày 12/10 là lỗi brief, không phải lỗi writer.

Vì vậy kế hoạch dồn công sức vào hai đầu: **dàn ý đủ chi tiết để mỗi mẩu tự đứng được**, và **khâu ráp nối sau khi viết**.

## 1. Quy mô

| Thời lượng | Số từ (khoảng 145 từ/phút) | Số mẩu 300–400 từ |
| --- | --- | --- |
| 75 phút | khoảng 11.000 | khoảng 30 |
| 90 phút | khoảng 13.000 | khoảng 36 |
| 120 phút | khoảng 17.500 | khoảng 48 |

Mẩu cảnh có thể dài tới 450 từ; mẩu lời dẫn nên giữ quanh 300.

## 1b. CẬP NHẬT 12/10: chọn lại bối cảnh trước
- [NGƯỜI DÙNG] Chọn HoMM3 là do thiên vị cá nhân với trò chơi; HoMM3 chưa chắc là lựa chọn tốt để kể về nhân mã. Cách kể về nhân mã nên được chọn qua nghiên cứu hành vi, thói quen người xem. Bối cảnh và thông tin để kể khá tự do.
- [NGƯỜI DÙNG] Việc research và tổng hợp thông tin giao cho Gemini; Claude để lại prompt giao việc. Việc khác Claude tự quyết có dùng sub-agent hay không.
- **Giai đoạn 0 mới (trước giai đoạn A):** chọn bối cảnh theo khán giả, bằng prompt R4. Kết quả R4 quyết định nội dung giai đoạn A.

| Prompt | Nội dung | Trạng thái |
| --- | --- | --- |
| R4 | Chọn bối cảnh theo hành vi khán giả | **Chạy trước** |
| R3 | Cấu trúc toàn tập của Fall of Civilizations | Chạy song song, không phụ thuộc bối cảnh |
| R2 | Chất liệu thật: sinh học ngựa, dân du mục, dân tộc mất quê, thần thoại Hy Lạp | Chạy song song, đã sửa để không phụ thuộc bối cảnh |
| R1 | Kiểm canon HoMM3 | Tạm gác; chỉ chạy nếu R4 dẫn về HoMM3 |

## 2. Giai đoạn A: nền dữ kiện (trước dàn ý)

Dàn ý không vững nếu còn lỗ ở canon. Hai việc đang tồn từ checkpoint:
1. **Kiểm Timber Wars và Contested Lands** bằng nguồn gốc (MM7, Heroes Chronicles). Hiện chỉ ở mức wiki, mà đây là trục A của cả tập.
2. **Sổ vá** cho lỗ hổng 1 (nguồn gốc, xã hội, đời sống nhân mã) và lỗ hổng 2 (địa vị các loài không phải elf trong AvLee). Nguồn vá theo thứ tự đã chốt: canon → thần thoại công cộng → lịch sử và sinh học thật (dân du mục, ngựa) → tự sáng tác. Mỗi mục vá ghi loại và chờ người dùng duyệt.
3. Gộp lại thành **kinh thư thế giới** (world bible) một file, là nguồn duy nhất writer được dùng. Chạy kiểm mâu thuẫn bằng skill apodictic:world-bible.

**Người dùng duyệt:** các mục vá.

## 3. Giai đoạn B: dàn ý ba tầng

**Tầng 1, xương sống tập:** câu hỏi trung tâm, cung cảm xúc của cả tập, điểm kết. Claude đề xuất 2–3 phương án xương sống (ví dụ: kể theo thời gian từ đời sống tới mất quê; hoặc đan cảnh Tomas giữa các chương như FoC đan nguồn trích), kèm ưu nhược. **Người dùng chọn.**

**Tầng 2, chương:** 6–8 chương, mỗi chương 10–15 phút. Mỗi chương ghi: câu hỏi nhỏ chương này trả lời, điều người nghe biết thêm, cảm xúc mở và đóng, chương này đặt mìn gì cho chương sau. Tuân gu đã chốt: thế giới trước, sự kiện sau; mạch nhân quả; giọng người trong cuộc; dư âm, không đạo lý. **Người dùng duyệt.**

**Tầng 3, thẻ mẩu:** mỗi chương chia thành các thẻ, mỗi thẻ là một chuyển động duy nhất. Mẫu thẻ ở mục 4. Thẻ do Claude viết, một writer khác (context sạch) đọc lại cả bộ thẻ của chương để bắt chỗ trùng, chỗ hổng, chỗ đà bị phẳng. Người dùng xem lướt.

## 4. Thẻ mẩu (module)

Mỗi thẻ là một file, và brief cho writer được **ghép tự động** từ thẻ cộng các phần cố định. Claude không soạn brief tay mỗi lần, để brief không xuống cấp theo phiên.

| Trường | Nội dung |
| --- | --- |
| Mã | C3-05 (chương 3, mẩu 5) |
| Kiểu | Lời dẫn / cảnh / giải thích / nguồn trích trong thế giới / chuyển chương |
| Một chuyển động | Mẩu này làm đúng một việc gì |
| Người nghe vào mẩu biết gì | Tóm 2–3 dòng |
| Người nghe ra mẩu biết thêm / cảm gì | 1–2 dòng |
| Dữ kiện được dùng | Trích đúng mục trong kinh thư thế giới |
| Cấm | Những gì mẩu sau mới được nói ra; dữ kiện chưa kiểm |
| Hình ảnh đặt mìn / trả mìn | Ví dụ: bức tượng gỗ, ngưỡng cửa vết móng |
| Điểm vào | Đoạn cuối nguyên văn của mẩu trước (sau khi mẩu trước đã viết) |
| Điểm ra | Mẩu sau bắt đầu bằng gì, để writer dừng đúng chỗ |
| Độ dài | 300–450 từ |

**Phần cố định ghép vào mọi brief:** mô tả chương trình và người nghe; mô tả chất lượng mong muốn (theo `cach-giao-viec-writer.md`); hai đoạn neo giọng đã được người dùng khen (đoạn lời dẫn và đoạn cảnh của v5); danh sách hình ảnh đã dùng (mục 6).

## 5. Giai đoạn C: viết

- **Thí điểm trước:** viết trọn chương 1, ráp, người dùng đọc. Chỉ khi đạt mới nhân rộng.
- **Trong một chương: viết tuần tự**, vì mẩu sau cần đoạn cuối nguyên văn của mẩu trước để nối mạch. **Giữa các chương: chạy song song**, vì mỗi chương có thẻ mở đầu riêng.
- **Mỗi mẩu:** writer viết → người chấm (context sạch) so **từng cặp** với đoạn neo: "đoạn này có đạt mức của đoạn neo không, thua ở đâu". So cặp ổn định hơn chấm điểm tuyệt đối, và giữ được một thước đo cố định suốt 50 mẩu.
- **Trượt thì viết lại, không vá.** Sửa câu chữ từng chỗ là cách văn hỏng (bài học v4). Writer mới nhận brief cũ cộng một dòng ghi chú lý do trượt.
- **Mẩu quan trọng** (mở chương, cao trào, kết tập): cho 2–3 writer viết song song rồi chọn bản hay nhất.
- **Claude** kiểm dữ kiện từng mẩu, cập nhật sổ khai báo và danh sách hình ảnh.

## 6. Giai đoạn D: ráp nối

1. **Biên tập chương** (agent context sạch, đọc liền cả chương): chỉ được sửa mối nối, cắt lặp, chỉnh câu chuyển. Không được viết lại giọng. Mọi sửa phải liệt kê.
2. **Quét lặp bằng máy trên toàn kịch bản:** cụm từ 3–5 chữ lặp lại, so sánh "like…", kiểu câu kết đoạn giống nhau, từ đặc trưng xuất hiện quá dày. Đây là chỗ máy làm tốt hơn mắt.
3. **Đọc toàn tập** (agent context sạch, đóng vai người nghe Mỹ): chỉ chấm mạch lớn, đà, chỗ chán, chỗ quá dày thông tin.
4. **Người dùng đọc**, kèm bản dịch nghĩa tiếng Việt (dịch thô để kiểm nội dung, không để chấm văn) cho phần nào người dùng muốn soát kỹ.

## 7. Các biện pháp giữ chất lượng không suy giảm

| Rủi ro | Biện pháp |
| --- | --- |
| Writer trôi giọng sau nhiều lượt | Mỗi mẩu một writer mới, context sạch. Không cho writer viết nhiều mẩu liền trong một context |
| Đoạn neo bị "lai tạp" | Đoạn neo cố định, chỉ người dùng được thay. **Không** dùng output mới làm neo cho lượt sau, vì như vậy mỗi lượt lại học từ bản sao của bản sao |
| Người chấm trôi chuẩn | Chấm bằng so cặp với đoạn neo cố định; câu hỏi chấm giữ nguyên văn suốt dự án |
| Brief do Claude soạn xuống cấp theo phiên dài | Brief ghép tự động từ thẻ cộng phần cố định. Mỗi chương có thể chạy trong một phiên mới, đọc checkpoint |
| Lặp hình ảnh, kiểu câu xuyên bài | Danh sách hình ảnh đã dùng đưa vào brief; quét lặp bằng máy |
| Mạch lớn phẳng | Đà và cảm xúc được thiết kế ở tầng chương, ghi vào thẻ; đọc toàn tập ở cuối |
| Trôi dữ kiện | Writer chỉ được dùng mục dữ kiện ghi trong thẻ; Claude kiểm từng mẩu |
| Người dùng mất quyền thẩm định vì bản gốc là tiếng Anh | Bản dịch nghĩa tiếng Việt để soát nội dung; người dùng duyệt ở tầng dàn ý và thẻ, nơi tiếng Việt vẫn là ngôn ngữ làm việc |

## 8. Thứ tự và điểm người dùng duyệt

1. Giai đoạn A: kiểm canon, sổ vá → **duyệt mục vá**.
2. Xương sống tập: 2–3 phương án → **chọn**.
3. Dàn ý chương → **duyệt**.
4. Thẻ chương 1 → xem lướt.
5. Viết và ráp chương 1 (thí điểm) → **đọc và quyết có nhân rộng không**.
6. Các chương còn lại, song song theo chương.
7. Ráp toàn tập, quét lặp, đọc toàn tập → **người dùng đọc bản cuối**.
8. Viết lại cold open v5 cho khớp thân tập (cold open viết sau cùng thì mới biết nó hứa đúng điều thân tập làm được).

## 9. Hai điểm người dùng nắm chắc (12/10)
- [NGƯỜI DÙNG] Mục tiêu vẫn là một sản phẩm kể về **nền văn minh nhân mã**, theo phong cách kênh đã định hình.
- [NGƯỜI DÙNG] Chất lượng writer hiện tại (công thức `cach-giao-viec-writer.md`) **đã đủ để production**.
- Người dùng chưa có kế hoạch cụ thể ngoài hai điểm trên. Cách làm: Claude đưa phương án cụ thể, người dùng chọn hoặc gạt, thay vì người dùng phải tự thiết kế.

## 10. Mặc định tạm (Claude đặt, người dùng đổi bất cứ lúc nào)
- Thời lượng: **khoảng 90 phút**. Dễ co giãn vì viết theo mẩu.
- Người kể: được nói ở ngôi thứ nhất về suy nghĩ, việc đọc và việc suy luận của mình ("I have never read anything about…"). **Không** bịa sự kiện đời tư (đã đi đâu, chơi game hồi nào).

## 11. Quyết định đang chờ
- Người kể có được "có đời sống riêng" không ("Over the years I have come to realise…")? Ảnh hưởng tới mọi mẩu lời dẫn.
- Thời lượng mục tiêu: 75, 90 hay 120 phút.
