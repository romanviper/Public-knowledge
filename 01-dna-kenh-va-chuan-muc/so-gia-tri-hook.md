# Sổ giá trị đã chứng minh (bản gộp 2, soát sâu 17/11/2026)

**Vì sao có sổ này:** chủ kênh chỉ ra (17/11) rằng Claude làm rơi những giá trị đúng đã tìm ra qua nhiều lần thử. Nguyên nhân là mỗi phát hiện mới được viết thành một bản chuẩn "delta" (bản 3→7) đè lên bản cũ thay vì cộng dồn. Đây cũng là lỗi đã được chỉ ra từ đợt kiểm toán 20/10: mỗi phản hồi biến thành một luật mới, thay vì được gộp vào hệ thống. Ví dụ: bản 7 lấy "đổi hành động" làm trung tâm và đánh rơi va chạm (G4); bốn cửa lọc của lượt 1 đánh rơi G7 và G9.

**Bản gộp 2** là kết quả một vòng soát sâu (mục cuối ghi những tài liệu đã đối chiếu). So với bản 1, bản này thêm 37 giá trị bị bỏ sót, trong đó có hai nhóm mới: S (cấu trúc kể, 4 giá trị) và P (mở đầu, 5 giá trị). Trước khi lưu, bản gộp 2 được đối chiếu từng dòng với bản 1 trên Project, và 9 chi tiết của bản 1 suýt bị rơi đã được đưa lại (ví dụ đúng của G9, IOED ở G7, ví dụ gấu mẹ ở L5, bảng lượt 1 bị loại).

**Quy tắc của sổ:**
1. Đây là nguồn duy nhất. Các file chuẩn bản 1–7 và các phép thử chỉ còn là hồ sơ.
2. Mọi phát hiện mới phải **gộp vào** sổ.
3. Chỉ được xóa hoặc sửa một giá trị khi chủ kênh nói nó sai, hoặc một phép thử bác bỏ nó. Ghi vào nhật ký thay đổi (cuối file).
4. Mỗi lượt tìm ý tưởng bắt đầu bằng việc đọc lại sổ. Mỗi ứng viên được chấm bằng chữ theo **từng** giá trị trong nhóm G, L, C và B.
5. Khi một phát hiện mới có vẻ mâu thuẫn với giá trị cũ, phải hỏi chủ kênh trước khi thay, không tự thay.

Mỗi giá trị ghi nguồn gốc trong ngoặc: phản hồi của chủ kênh, phép thử, nghiên cứu, hoặc dữ liệu thị trường. **[MỚI]** là giá trị bị bỏ sót ở bản 1.

---

## Nhóm M: mục tiêu và định vị

- **M1. Khán giả là số đông không có hứng thú ban đầu** với con vật. Kênh phải tạo ra tò mò, không phục vụ cầu sẵn có. Fall of Civilizations không xuất sắc về hook; nó làm sản phẩm chỉn chu cho một cầu có sẵn. *(chủ kênh, 16–17/11)*
- **M2. Chủ kênh là người thử đúng đối tượng.** Chủ kênh vốn ít hứng thú với động vật; "nếu một video hiệu quả với tôi thì sẽ hiệu quả với phần lớn khán giả". *(chủ kênh)*
- **M3. Viết hay không cứu được một mồi kém.** Câu hỏi trung tâm phải có sức kéo thật, như một nền văn minh nổi tiếng trong FoC, và gieo được hứng thú trong 30 giây đến 1 phút đầu. *(review mở đầu tập voi; T1)*
- **M4. Sản phẩm là một câu chuyện hoàn chỉnh, trí tuệ cao, hơn một video khoa học.** Hook hứa một câu trả lời; video giao câu trả lời đó trung thực bằng biên niên dòng dõi. *(chủ kênh, 17/11)*
- **M5 [MỚI]. Không cạnh tranh bằng thông tin.** Chatbot đã giải quyết thông tin theo yêu cầu; format thắng phải giải trọn một nhu cầu cốt lõi. *(DNA 13/10)*
- **M6 [MỚI].**
  - Nhắm người xem từ **đề xuất và trang chủ**, không từ tìm kiếm.
  - **Không** làm nội dung để nghe ngủ.
  - Tiêu đề kiểu "rise and fall", kiểu lore, hay danh mục ("The Evolution of X") đã mòn.
  - *(DNA 13/10; bằng chứng: "elephant evolution" kéo yếu, 16/11)*
  - **[QUYẾT ĐỊNH 18/11, chủ kênh 15:27] Thay ở tầng tiêu đề:** dùng tiêu đề truyền thống kiểu Fall of Civilizations (ví dụ dạng "The Evolution of Bears"), sạch, không giật gân, không bait.
    - Lý do: tiêu đề hook đang bị video rác AI spam (G10). Chủ kênh chấp nhận khởi đầu chậm để không cạnh tranh trong thị trường đó, đổi lại vẻ chỉn chu của một kênh khoa học lớn.
    - Hook không bỏ: nó thành phần mở đầu dẫn vào chương 1 và là câu hỏi xương sống mà cả video trả lời.
    - Các nhóm G vẫn áp cho câu hỏi của hook và phần mở đầu, không áp cho chữ của tiêu đề.
    - Đánh đổi đã biết: lệch với M1 (khán giả không có hứng thú ban đầu tìm tới qua đề xuất). Có bằng chứng về cầu sẵn có của dạng "evolution of" (DNA mục 1: voi 2,9 triệu, họ mèo 4,6 triệu; khảo sát 18/11: "The Evolution of Bears" của Moth Light 2,2 triệu).
- **M7 [MỚI]. Nhu cầu tự nhiên đến từ một mất mát có thật cộng với thông tin bị thiếu**, tức "biết là có, không biết vì sao". Đây là lý do kênh kể sinh vật có thật, không kể thế giới hư cấu. *(chủ kênh, 08–12/10)*
- **M8 [MỚI]. Chỉ làm đề tài đủ gần để chủ kênh tự đánh giá được.** Điều này khác với việc chủ kênh có sẵn hứng thú với đề tài. *(điều kiện cứng từ đầu dự án)*

## Nhóm G: giải phẫu của một hook (cửa lọc)

- **G1. Hiểu trong vài giây, cụ thể, ít ma sát.**
  - Tiêu đề và thumbnail hiểu ngay; đối thủ có hook hiểu ngay trong vài giây, còn hook của Claude giống một câu chuyện trọn vẹn cần 30 giây mới hiểu. *(chủ kênh, case orca)*
  - [MỚI] Người xem hình dung được ngay, không chỉ nghe một khẳng định. *(T3)*
  - [MỚI] Không tên lạ, không dựng bối cảnh dài, không bắt người xem giữ một chồng dữ kiện trước khi tới điều đáng nói. *(T4; bài học tên "Tarangire")*
  - [MỚI] Không "xa xôi": không con số lớn hay thời gian sâu đứng một mình (Trope & Liberman: cái xa bị nghĩ trừu tượng). *(chủ kênh: ba hook đầu "xa xôi"; T2)*
- **G2. Chuỗi chấp nhận.**
  - Mệnh đề đầu neo vào văn hóa đại chúng, chỉ khuếch đại một nấc, được chấp nhận không nghi ngờ. Kiến thức người xem gần bằng văn hóa đại chúng.
  - Mỗi mệnh đề tự rõ nghĩa, không có ngụ ý ẩn.
    - [KIỂM 17/11, lượt 2] Lỗi lặp lần thứ hai: "Chimpanzees Share Almost All Our DNA. In Uganda, They Are Taking Children." Hai mệnh đề không liên quan nếu người xem không tự thêm tiền đề "họ hàng thì không hại nhau" (chủ kênh: "2 mệnh đề lại không liên quan"). Vì lỗi lặp ở khâu Claude viết, DNA 0.7 có thêm bước kiểm mối nối bắt buộc.
    - [KIỂM 17/11] Ví dụ sai do chính Claude viết: "The Big Bad Wolf Has Killed Two People in North America in 50 Years. Where Did the Monster Go?". Chữ "the monster" ngụ ý những con sói ăn thịt người trong lịch sử mà tiêu đề không hề nhắc tới; lại dồn con số, vùng địa lý và mốc thời gian vào một mệnh đề. Chủ kênh chấm 4/10: hiểu ngụ ý nhưng trình bày kém nên không hấp dẫn.
  - Ngoài văn hóa đại chúng là **vùng tối** (bạch tuộc canh trứng, chim học hót).
  - [KIỂM 18/11, chủ kênh 10:14] **Tình huống và câu hỏi phải nằm trong bối cảnh của người xem đại chúng.** Claude viết lại ý báo hoa mai thành "Catching a Dangerous Leopard Should Make You Safer. Why Does It Make Attacks Worse?"; chủ kênh: "vẫn đang lặp lỗi tối nghĩa". Người xem không nhận ra bắt một con báo khác gì tấn công nó, cũng không hiểu vì sao lại đặt câu hỏi như vậy: không ai chủ động làm việc đó với một con báo, nên nó nằm ngoài bối cảnh của người xem đại chúng. Hành động hay khái niệm chuyên môn (di dời thú hoang, quản lý quần thể) là vùng tối, dù câu chữ đã có "you".
  - [MỚI] Trước khi viết hook, lập **bản đồ văn hóa đại chúng** cho chủ thể: niềm tin không nghi ngờ (kể cả niềm tin sai nhưng phổ biến, vốn là mỏ để lật), cảm xúc, quan hệ với người, vùng tối, cặp va chạm. Mẫu: `claude/pop-maps.md`. *(chuẩn bản 3)*
  - [MỚI] Hook dễ hiểu nhất tự nêu ra ba thứ bằng lời của nó: quy luật bình thường, ngoại lệ, và mối nối nhân quả giữa hai thứ đó. Không dựa vào dữ kiện bên ngoài để nối các mảnh. *(phép thử hiểu, phép thử 3)*
  - [MỚI] Bắt đầu từ thứ người xem đang có trong đầu, không từ thứ Claude thấy kỳ diệu sau nhiều tuần đọc (lời nguyền của người biết nhiều). *(nghiên cứu 16/11)*
  - *(chủ kênh, "rất chính xác", 17/11)*
- **G3. Kéo người xem vào.**
  - Có một mệnh đề về con người hoặc chính người xem, để họ tự soi mình (mất mát, gia đình, sinh tồn, nỗi sợ).
  - Thesis phải mang tính người hơn.
  - *(chủ kênh; T8)*
- **G4. Va chạm là hệ số nhân mạnh** (từ 17/11 không còn là cửa loại; xem dòng [DUYỆT 17/11] bên dưới).
  - Hai điều người xem đều tin là đúng va vào nhau thành nghịch lý, nằm ngay trong tiêu đề. *(T5, T11)*
  - Cách làm: hé lộ một phần mơ hồ, cụ thể hóa nó, rồi phát hiện nghịch lý ngay trong phần đó; người xem biết thêm mà lại hiểu ít đi. *(chủ kênh; T7)*
  - Bằng chứng: Berlyne (mọi yếu tố gợi tò mò đều quy về xung đột); tò mò "vì sao" sinh ra từ sự không khớp.
  - *(phép thử 1, 2, 4, 8)*
  - [KIỂM 17/11] Chỗ mù đã biết: danh sách hoặc bảng xếp hạng có cái giá cấp 1, gắn với nơi người xem sống ("8 Animals in Canada That Will Actually Hunt You Down": 83 lần), vẫn thắng mà không có va chạm. Kênh không làm định dạng này (trượt L2), nên giữ G4 làm cửa đầu. *(kiem-chung-bo-loc.md)*
  - [DUYỆT 17/11, chủ kênh 21:43] **G4 là hệ số nhân, không phải cửa loại; G6 là cửa đầu.** Bằng chứng thứ hai: ý "Why Bears Get More Dangerous Every Autumn" không có va chạm, nhưng chủ kênh chấm mù 9/10. Nó có cái giá cấp 1, cụ thể, gắn với một tình huống người xem có thể gặp, và câu mở đầu giữ kín đáp án.
- **G5. Sức nặng của niềm tin bị thách thức.**
  - Niềm tin bị lật phải được giữ chắc và phổ biến; lật một niềm tin hời hợt thì không gây chấn động. *(phép thử 2, T10)*
  - Lật một niềm tin mạnh, nhiều cảm xúc (nỗi sợ) kéo mạnh hơn hẳn lật một niềm tin nhẹ nhàng, tích cực ("voi hiền"). *(phép thử 1)*
- **G6. Cái giá sống chết, đo trên câu trả lời.**
  - Ba cấp:
    - **cấp 1:** con vật này có giết mình không, vì sao có hoặc không;
    - **cấp 2:** cơ chế sinh tồn của chính mình;
    - **cấp 3:** sống chết của chính con vật. Cấp 3 là fun fact khoác áo sống chết.
  - Đo cái giá **của câu trả lời**, không phải của đề tài. "Người mình bảo vệ" (con cái) cũng tính.
  - Fun fact không có cái giá thì não tự đoán đại "chắc là thế này" để tiết kiệm năng lượng.
  - **[DUYỆT 17/11] G6 là cửa đầu của bộ lọc:** câu trả lời không liên quan sống chết tới người xem (cấp 3 hoặc không có cái giá) thì loại. Va chạm (G4) nhân sức kéo lên, nhưng không bắt buộc. "Câu trả lời đổi hành động" là điểm cộng, không bắt buộc.
  - (Cũ, đã thay ngày 17/11: "Cái giá là hệ số nhân của va chạm (G4), không thay được va chạm.")
  - [KIỂM 17/11, chấm mù lượt 2] **Đo cái giá từ ghế của người xem.** Câu trả lời phải liên quan tới sống chết của con người ("you", "us", "humans" nói chung). Khi câu trả lời chỉ liên quan tới con vật hoặc người khác, người xem đứng ngoài quan sát, và động lực bấm giảm mạnh. Chủ kênh chỉ ra điều này ở hai ý đối chứng cấp 3 (báo săn gần như sinh đôi, tinh tinh nội chiến). *(Đính chính 18/11: ban đầu Claude gán thêm ý báo hoa mai và ý tinh tinh bắt trẻ em vào lỗi này. Thực ra chủ kênh nêu ý báo hoa mai vì kiểu bản tin, ý tinh tinh vì hai mệnh đề không có mối nối.)*
  - [ĐÍNH CHÍNH 18/11, chủ kênh 10:14] **Không đòi người xem phải có khả năng gặp con vật.** Claude từng đặt phép thử "người xem có thể thật sự rơi vào tình huống trong tiêu đề không", và dùng nó hạ ý "Chimpanzees Are Our Closest Living Relatives. Why Are They So Dangerous to Us?". Chủ kênh bác: lập luận này là ngộ nhận và chặn oan các ý khác; ý tinh tinh vẫn ổn vì người xem đại chúng hiểu được nó. "Nguy hiểm với chúng ta" (con người nói chung) là đủ cho G6. Lỗi thật của ý báo hoa mai nằm ở G2 (xem dòng [KIỂM 18/11] ở G2).
  - Bằng chứng: Golman & Loewenstein (mức độ quan trọng); Sharot & Sunstein (giá trị hành động); Nairne (xử lý sinh tồn, kể cả việc nuôi con); EPPM (mức nghiêm trọng × khả năng xảy ra với mình); Dubey et al. 2022 (nói rõ vì sao nó quan trọng với người xem thì tăng tò mò).
  - *(chủ kênh; phép thử 4, 5, 7, 8)*
  - [KIỂM 17/11] Thị trường mù xác nhận: 5 tiêu đề có va chạm mà không có cái giá có trung vị 1,2 lần, không video nào đạt 5 lần. Đối chứng cùng kênh BeyondTheBlue: orca không giết người 13 lần; orca sợ hải mã 1,2 lần; kẻ săn mồi sợ cá heo 0,7 lần. *(kiem-chung-bo-loc.md)*
- **G7. Không có phỏng đoán qua loa nào đóng được khoảng trống.**
  - Câu trả lời phải **lật phỏng đoán đầu tiên** của người xem (ảo tưởng hiểu sâu, IOED). *(T12)*
  - [MỚI] Câu hỏi nằm ở vùng "đoán được nhưng không chắc": không có ý niệm gì thì không tò mò, chắc chắn rồi cũng không (đường cong chữ U ngược, Kang et al. 2009).
  - Nếu short đã trả lời câu bề mặt thì phải mở câu hỏi sâu hơn.
  - [KIỂM 17/11] Cách áp: chỉ loại khi người xem *chắc chắn* về đáp án. Có phỏng đoán mà chưa chắc thì vẫn còn trong vùng tò mò. Claude từng loại sai "Why Are Some People Mosquito Magnets?" (thực tế 7,8 lần, 3,1 triệu lượt). *(kiem-chung-bo-loc.md)*
  - [KIỂM 17/11, chủ kênh chấm mù] **Claude không được tự phán G7 bằng kiến thức của mình.** Claude hạ ý hà mã ("bảo vệ lãnh thổ") và ý gấu mùa thu ("đói trước khi ngủ đông") vì nghĩ người xem sẽ tự đoán ra; chủ kênh chấm cả hai 9/10. Đây là lời nguyền của người biết nhiều (G2) áp vào khâu chấm. G7 phải dựa vào bằng chứng về niềm tin đại chúng (pop-maps, câu hỏi có sẵn trên vidIQ, short đã trả lời chưa), hoặc để chủ kênh chấm.
  - *(chủ kênh; phép thử 2, 4, 8)*
- **G8. Có lối thoát hoặc sự thấu hiểu.** Đe dọa mà không có lối thoát thì người xem né (EPPM). Hook mạnh hứa một trong hai: một mối nguy tha cho bạn, hoặc một mối nguy bạn không ngờ, kèm lời giải thích. *(nghiên cứu 17/11)*
- **G9. Tiêu đề và câu mở đầu không tự trả lời.**
  - Tiêu đề mang va chạm, không mang đáp án hay hành động. Sai: "Never Play Dead With a Polar Bear" tự trả lời luôn. Đúng: "Fight a Black Bear. Never Fight a Grizzly. Why?" giữ nguyên va chạm. *(lượt 1 kho ý tưởng)*
  - [MỚI] Tiêu đề là câu hỏi hoặc chứa nghịch lý, không phải câu khẳng định tự trả lời. *(phép thử 2)*
  - [MỚI] **Câu mở đầu cũng không được trả lời câu hỏi của tiêu đề.** *(phép thử 3: orca đực)*
  - [MỚI] Bất ngờ phải được đặt thành câu đố, không phải câu trả lời; một sự thật gây sốc tự đóng lỗ hổng của nó (Gruber & Ranganath). *(nghiên cứu 16/11)*
  - [KIỂM 17/11, chấm mù lượt 2] **Không viết tiêu đề kiểu bản tin vắn.** Tiêu đề tường thuật một sự kiện có địa danh, mốc thời gian, số liệu ("Mumbai Kept Moving Its Leopards Away. The Attacks Got Worse.") đọc như tin tức: người xem nhận một thông báo, không mang theo một câu hỏi. Tiêu đề phải là một quy luật hoặc câu hỏi người xem tự đặt cho mình; sự kiện cụ thể là bằng chứng trong câu mở đầu. *(chủ kênh: "nghe cứ như một bản tin vắn")*
  - [ĐỀ XUẤT 17/11, CHỜ CHỦ KÊNH DUYỆT] Điều bị cấm là tiêu đề *đóng câu "vì sao"*. Tiêu đề được nêu một luật trái trực giác nếu luật đó làm câu "vì sao" sắc hơn. Bằng chứng: "Why Predators Don't Chase You... Until You Run" đạt 128 lần, video thắng lớn nhất trong phép thử mù, dù tiêu đề lộ ra hành động. "Never Play Dead With a Polar Bear" thì hỏng vì người xem tự đóng ngay câu "vì sao". *(kiem-chung-bo-loc.md)*
- **G10. Vỏ chữ không phải cơ chế.**
  - Mỗi ý viết theo ít nhất 3 ngữ pháp; không đổ vào một khuôn (bài học khuôn orca). *(chủ kênh)*
  - [MỚI] Câu đố phải có thật trong chủ thể, không phải khuôn chép từ video khác. *(T6)*
  - [chủ kênh 18/11, 14:59] **Không đặt tiêu đề cùng phân khúc với video rác do AI tạo.** Nhiều người dùng AI để lấy hook, nên ra cùng một khuôn. Kiểm vidIQ xác nhận: 20 video mới trong 48 giờ cho câu "play dead hay fight", gần như toàn bộ là short AI trên kênh vài chục sub. Có cả một video dài trùng cả tên chương với dàn ý của Claude. Trước khi chốt tiêu đề, kiểm cung 24–72 giờ cho từng biến thể. Tránh bộ từ vựng của cụm spam. Lấy chất liệu tiêu đề từ phần chỉ kênh có (lời giải dòng dõi), để câu hỏi sinh tồn cho thumbnail và câu mở đầu.
- **G11 [MỚI]. Con vật ai cũng biết.**
  - Một phần sức kéo đến từ độ nổi tiếng của con vật; chim ít người xem, tê giác Sumatra hay gharial quá lạ.
  - Biết tên chưa đủ; vẫn phải qua G4–G7.
  - *(DNA 13/10, bài học R8; người chấm phép thử 3)*
- **G12 [MỚI]. Phạt độ bão hòa.** Dữ kiện đã lan truyền rộng ("chim là khủng long", "voi không ngà") mất sức kéo dù đúng. *(phép thử 2, 3)*
  - [KIỂM 17/11] Chỉ phạt *dữ kiện đã được trả lời*. Một câu hỏi chưa có lời đáp đang nóng thì nhiều kênh cùng làm vẫn thắng ("kẻ săn mồi không tấn công người đang ngủ": 24 lần, 43 lần). *(kiem-chung-bo-loc.md)*

## Nhóm L: lời giải và câu chuyện

- **L1. Phát hiện khoa học là câu trả lời, không phải mồi.** *(phép thử 3; chủ kênh 17/11)*
- **L2. Lời giải mang tính lịch sử, không phải cơ chế chụp nhanh.**
  - Bỏ một chương thì lời giải gãy. Lời giải đúng chỉ vì những gì đã xảy ra với tổ tiên.
  - Phát hiện về cơ chế (một protein, thêm bản sao gen) thường cho câu trả lời trùng phỏng đoán đầu, hoặc bị nói luôn trong mở đầu.
  - *(chủ kênh; phép thử 3, 6)*
- **L3. Mảnh cuối của lời giải nằm ở chương muộn nhất** (suy tàn, hiện tại), trùng đỉnh cảm xúc. *(phép thử 6)*
- **L4. Từ "cái giá của tôi" sang "số phận của chúng".** Được thấu hiểu nhờ soi chiếu, không nhờ lời giảng; không có câu kiểu "cũng giống như bạn…". *(DNA; phép thử 6)*
- **L5. Hình mẫu mạnh cho câu trả lời:** một cái giá sinh ra từ chính thành công của dòng dõi, mà con vật không thể tự chọn khác. Ví dụ: gấu mẹ không có cây để trèo phải hóa thành cơn thịnh nộ. *(phép thử 3)*
- **L6. Câu hỏi trước, con vật sau.**
  - Bắt đầu từ câu hỏi phục vụ người xem, rồi mới tìm dòng dõi trả lời; biên niên là bao bì.
  - Không để tầng dòng dõi kéo về câu hỏi nội tại của con vật.
  - [MỚI] Không bẻ câu hỏi cho vừa với dàn ý có sẵn, kể cả ở khâu chấm. *(T9; phép thử 1)*
  - *(chủ kênh 17/11)*
- **L7 [MỚI]. Một con vật hơn một triệu con.** Cho người xem thương một nhân vật cụ thể, rồi để kết cục bỏ ngỏ: hồi hộp giữ người ta ở lại (Slovic 2007; Kaspar 2016). *(nghiên cứu 16/11; DNA "máy quay bám nhân vật")*
- **L8 [DUYỆT 18/11, chủ kênh 14:24]. Payoff phải lớn hơn hook rất nhiều.** Hook là một bài toán sinh tồn và người xem nhận được kỹ năng sinh tồn thật. Nhưng payoff chính là toàn bộ lịch sử dòng dõi cùng những cảm xúc khi người xem trải qua sự thay đổi lịch sử của loài. Qua đó video lật những thiên kiến của văn hóa đại chúng về con vật và mở ra cầu nối cảm thông giữa con người với nó. Lịch sử tiến hóa không lan man khi mỗi chương đều cần thiết để trả lời câu hỏi sinh tồn. *(chủ kênh, khi duyệt tinh thần tập gấu: `claude/gau-dan-y-so-duyet-v1.md`)*
  - [chủ kênh 18/11, 14:44] **Xương sống của chương là quá trình và quỹ tích tiến hóa** để trả lời câu hỏi ở hook. Thiên kiến đại chúng không làm trục chương; chúng là lớp phụ tự lộ ra khi dòng dõi được kể đúng.
  - [chủ kênh 18/11, 14:59] **Phép thử phạm vi:** một đoạn hay một loài chỉ được giữ nếu nó phục vụ câu chuyện tiến hóa trả lời hook, hoặc trả một payoff đáng giá so với lời hứa. Ví dụ ở tập gấu: cắt đoạn mùa thu và gấu Bắc Cực.
  - [chủ kênh 19/11, 10:30] **Câu hỏi xương sống phải đủ rộng để cần tới cả lịch sử tiến hóa.** Câu hỏi so trực tiếp hai loài (gấu xám và gấu đen) không cần kể nhiều triệu năm, và khi đó các loài khác cùng chặng tiến hóa dài thành thông tin nhiễu. Hai trường hợp cụ thể vẫn dùng ở cảnh mở, làm ví dụ dẫn vào câu hỏi lớn ("vì sao hành vi các dòng gấu không nhất quán").
  - [chủ kênh 23/11, 15:58] **Tập gấu: phần mở đầu đổi từ bài toán sinh tồn sang câu hỏi bậc thang.** Các loài gấu trông giống nhau ở dáng tổng thể → nhưng sống khác hẳn nhau (ăn lá, ăn mối, ăn thịt) → và đối xử với con người cũng không nhất quán. Kỹ năng sinh tồn chuyển thành nấc cuối của câu hỏi và một lớp của payoff. Nấc về con người phải nằm trong cảnh mở để câu hỏi vẫn qua G6. (`claude/gau-dan-y-so-duyet-v3.md`)
  - [chủ kênh 18/11, 14:44] Hình ảnh đại chúng về một con vật có thể **tồn tại song song và chồng chập** (gấu: thú dữ ăn thịt người, và đồng thời con vật ngây ngô dễ thương như gấu Pooh). Không giả định người xem chỉ giữ một hình ảnh.

## Nhóm S [MỚI]: cấu trúc kể (đã được chủ kênh xác nhận ở các vòng kịch bản)

- **S1.** Cấu trúc thám tử: manh mối → suy luận → câu hỏi mới. Không liệt kê dữ kiện theo trình tự thời gian. *(chủ kênh 10/2026)*
- **S2.** Mỗi chương **đặt vấn đề trước khi dựng bối cảnh**. Một bản cũ bị chê vì tả "hiện trường" quá lâu mà chưa cho biết vì sao. *(chủ kênh 10/2026)*
- **S3.** Không đặt mục tiêu thông tin đầy đủ. Tập trung phục dựng; máy quay bám nhân vật; dựng bản sắc, rồi mất mát bản sắc, bất lực, buộc phải đổi thay; cuối cùng là sự mệt mỏi của cả giống loài. *(DNA 1b, 13/10)*
- **S4.** Không để cấu trúc "một ngày trong đời" dạng danh mục chui vào dàn ý. Không để chỉ dẫn của bản thiết kế lộ ra thành giàn giáo trong câu chữ. *(chủ kênh; kiểm toán 20/10)*

## Nhóm P [MỚI]: mở đầu (30 giây đến 5 phút)

- **P1.** FoC mở bằng một năm cụ thể, một người cụ thể, chuyển động và nguy hiểm trong 30–60 giây đầu. Câu hỏi được đặt ở phút 2–5; phút đầu sống nhờ lời hứa của tiêu đề. *(phân tích 5 cold open, 16/11)*
- **P2.** Xác nhận lời hứa của tiêu đề thật nhanh; nói sớm vì sao chuyện này đáng quan tâm. *(nghiên cứu 16/11)*
- **P3.** Nêu một ngộ nhận rồi sửa nó thắng giải thích thẳng (luận án Derek Muller). *(nghiên cứu 16/11)*
- **P4.** Cho trải nghiệm thay vì tuyên bố; đừng bảo người nghe rằng con vật kỳ lạ, hãy để họ tự thấy. *(ngộ nhận đã chỉ ra 16/11)*
- **P5.** Mốc giữ chân: còn ít nhất 60% người xem ở giây thứ 30; trên 65% là hook mạnh. *(nghiên cứu 16/11)*

## Nhóm C: cảm xúc và DNA

- **C1.** Tủi thân, bất lực, rồi được thấu hiểu. Cho thấy thế giới dửng dưng, không lên án.
  - [MỚI] Con người hiện diện như một biến cố nữa của thế giới dửng dưng, không phải kẻ phản diện bị giảng giải; không kêu gọi bảo tồn.
  - *(DNA 13/10)*
- **C2.** Gam "dark" (sống chết) được chấp nhận. Buồn bấm tốt hơn sợ (Robertson 2023), khớp tủi thân. *(chủ kênh 17/11)*
- **C3.** Một dòng hậu duệ là nhân vật chính. Cung truyện: khởi nguồn → đi lên → đỉnh → suy tàn. Mỗi chương một con vật của một thời đại. Có mô-típ xuyên suốt. *(DNA)*
- **C4 [MỚI].** Các tập mở đầu dùng sinh vật **đang sống**, gần tuyệt chủng hoặc đang trên đà tuyệt chủng; không dùng loài tuyệt chủng xa lạ; tránh loài tuyệt chủng nổi tiếng đã bão hòa. *(chủ kênh 13/10; quy tắc này chưa được chủ kênh nới)*

## Nhóm B: bằng chứng và thị trường

- **B1.** Mọi khẳng định trong hook và lõi lời giải đều có nguồn. Ghi trạng thái: đã kiểm, giả thuyết, chưa kiểm. Loại ngay bài đã bị rút lại (Corbit 2014). *(17/11)*
- **B2.** Lời khuyên sinh tồn trích đúng nguồn chính thức, kèm giới hạn. *(17/11)*
- **B3. Thị trường.**
  - Đo bằng mức vượt trội so với chính kênh, không chỉ lượt xem.
  - Short xem nhiều là la bàn cầu, nhưng [MỚI] **lượt chia sẻ hay lượt xem short đo việc lan truyền, không đo việc ở lại** một video dài (Berger & Milkman).
  - [MỚI] Mức gấp khoảng 262 lần của video orca là hiếm; không dùng nó làm vạch chấm hook. Một phần sức kéo của nó đến từ độ nổi tiếng của orca.
  - Kiểm xem dạng dài kể theo dòng dõi đã có ai làm chưa. Tìm kiếm chủ động thấp là bình thường, vì cầu đến từ đề xuất.
  - *(16–17/11)*
- **B4 [MỚI]. Sinh ứng viên từ nguồn đã kiểm, không từ những "sự thật thú vị" Claude nhớ sẵn.** Ở phép thử 2, ba trên mười ba tiêu đề sai sự thật, và cả ba nằm trong top 4 Claude tự dự đoán. *(phép thử 2)*
- **B5 [MỚI].** Phân tầng: điều đã biết (hóa thạch), điều suy luận, điều tái dựng. Cảnh dựng phải khai báo là tái dựng. *(DNA)*

## Nhóm Q: quy trình làm việc

- **Q1.** Chủ kênh là người chấm duy nhất cho khả năng hiểu và độ tò mò. Agent AI không chấm được, vì tự lấp chỗ trống. *(kiểm chứng 17/11)*
- **Q2.** Phép thử của chủ kênh: một câu cho biết video nói về gì; chỗ khựng; muốn bấm không; não có tự đoán đáp án không.
  - [MỚI] Phép thử phải có bối cảnh (tiêu đề kèm câu mở đầu). Bấm theo tiêu đề trơ trọi là "phép thử rỗng context". *(chủ kênh 17/11)*
- **Q3.** Tìm root cause, không biến từng phản hồi thành công thức. *(chủ kênh)*
- **Q4.** Dùng bằng chứng, không tự suy luận; kết luận có thể vội, phải đối chiếu thêm nguồn. *(chủ kênh)*
- **Q5.** Không sợ phép thử. *(chủ kênh)*
- **Q6 [MỚI]. Không tin tự chấm của Claude.** Claude luôn lệch về phía ứng viên khớp dàn ý, khớp cảm xúc kênh, hoặc dựa trên fun fact phổ biến (phép thử 1–3). Viết dự đoán ra trước rồi so với phản hồi thật.
- **Q7 [MỚI]. Nguyên tắc MVP gốc của dự án:** ra một sản phẩm thật để lấy dữ liệu khán giả thật, thay vì sửa vòng lặp nội bộ. *(kiểm toán 20/10)* Hiện tại chủ kênh khoanh phạm vi là kịch bản (16/11), nên áp nguyên tắc này ở mức: đi tới một kịch bản hoàn chỉnh sớm.

---

## Ứng viên giá trị chờ chủ kênh duyệt (17/11)
Các giá trị dưới đây tìm thấy khi dọn tài liệu cũ (`claude/luu-tru-tai-lieu-da-xoa.md`) hoặc trong phép thử mù. Phần lớn đã được chủ kênh nói ở tháng 10, nhưng ở hướng kênh cũ. Chưa dùng làm cửa lọc cho tới khi chủ kênh xác nhận.
- **U1.** Dạng "Why X…" chỉ chạy khi vế sau là điều người xem *đã tự nhận ra*, không phải tiền đề người làm video tự đặt ra. *(chủ kênh 09/10)*
- **U2.** Phép thử "không mặc định kiến thức": khách vãng lai có phải biết trước điều gì để hiểu từng chữ của tiêu đề không. *(chủ kênh 09/10)*
- **U3.** Tiêu đề là đề bài, cold open là mở bài; câu nào trong cold open không phục vụ câu hỏi của tiêu đề là lạc đề. *(chủ kênh 09/10)*
- **U4.** Quy tắc setup: setup đặt trước hành động tạo đồng cảm, setup đặt sau hành động tạo tò mò; mỗi chương có ít nhất một chỗ "kết quả trước". *(chủ kênh 02/10)*
- **U5.** Mỗi phút tối đa một tên riêng mới; có khoảnh khắc "à, ra thế" trong 3–5 phút đầu. *(06/10)*
- **U6.** Đẩy mạnh "khả năng xảy ra với mình" (EPPM) bằng cách gắn với nơi người xem sống hoặc tình huống họ gặp (đi bộ đường dài, cắm trại, ngủ ngoài trời). *(phép thử mù 17/11)*

## Đối chiếu: các trường hợp thắng

| | G2 | G4 va chạm | G5 | G6 | G7 | G9 | G11 |
|---|---|---|---|---|---|---|---|
| Orca | "kẻ săn mồi đáng sợ nhất" | đáng sợ nhất ↔ không giết người | sợ hãi, mạnh | 1 | "chắc nó không thích vị người" là chưa đủ | đạt | orca nổi tiếng |
| Gấu | luật giả chết và chống trả | hai luật ngược nhau | sợ hãi, mạnh | 1 | "con to hơn nguy hiểm hơn" sai | đạt | gấu nổi tiếng |
| Rắn né người (short) | "rắn là sát thủ" | sát thủ ↔ bỏ chạy | sợ hãi, mạnh | 1 | một phần | đạt | đạt |

## Lượt 1 kho ý tưởng bị loại vì rơi giá trị nào (giữ từ bản 1)

| Ý | Giá trị bị rơi |
|---|---|
| Gấu Bắc Cực săn người | G4 (không có va chạm), G7 ("vì nó đói"), G9 (tiêu đề tự trả lời) |
| Ong chờ trên mặt nước | G4 (chỉ lật một mẹo sai), G9, C1 (không có suy tàn) |
| Mặt nạ sau gáy | G4 yếu, G7 ("thú săn mồi thích bất ngờ"), L2 yếu |

## Nhật ký thay đổi và các quyết định đã bị thay

| Ngày | Nội dung cũ | Thay bằng | Lý do |
|---|---|---|---|
| 17/11 | Cửa vào là sự tò mò có sẵn về một chủ thể có tên (DNA 13/10) | Cửa vào là câu hỏi sinh mệnh có va chạm (G4, G6); độ nổi tiếng giữ lại thành G11 | M1: khán giả không có hứng thú ban đầu |
| 17/11 | Ràng buộc "câu trả lời = lịch sử dòng dõi" đặt trước câu hỏi | L6: câu hỏi trước; lịch sử là hành trình dẫn tới câu trả lời | chủ kênh |
| 17/11 | Dơi, muỗi, rắn (B, C, E) đủ tốt để sản xuất | Dơi và muỗi bị hạ (G6 cấp 3, kéo người xem vào yếu) | chủ kênh |
| 17/11 | Voi và ung thư được đánh giá cao (vòng 5) | Hạ xuống cấp 3 (G6) | chủ kênh |
| 17/11 | Bản 7: "đổi hành động" là trung tâm | G4 va chạm là động cơ; G6 là hệ số nhân | chủ kênh: lượt 1 rơi giá trị |
| 17/11 | Phép thử chọn sinh vật 3 điều kiện (13/10) | Gộp vào G11, G4–G7 và L2 | quy trình mục 0 |
| 17/11 | G4 va chạm là cửa đầu (ghi chú [17/11] DNA 0.1, 0.3) | G6 là cửa đầu; G4 là hệ số nhân | chủ kênh duyệt 21:43; bằng chứng: phép thử mù thị trường + chủ kênh chấm mù (gấu mùa thu 9/10 không có va chạm) |
| 23/11 | L8 (18/11): "Hook là một bài toán sinh tồn" (áp cho tập gấu) | Tập gấu mở bằng câu hỏi bậc thang: cùng dáng → khác cách sống → khác cách đối xử với người. Sinh tồn thành nấc cuối và một lớp payoff | chủ kênh 15:58 (`claude/gau-dan-y-so-duyet-v3.md`) |
| 19/11 | Tập gấu: câu hỏi "vì sao gấu xám và gấu đen cần hai cách sống sót ngược nhau"; phạm vi hai dòng | Câu hỏi "vì sao hành vi các dòng gấu không nhất quán"; tiêu đề "The Evolution of Bears"; phạm vi cả họ gấu (`claude/gau-dan-y-so-duyet-v2.md`). Thêm ghi chú L8 | chủ kênh 10:30 |
| 18/11 | M6: tiêu đề danh mục ("The Evolution of X") đã mòn; tiêu đề phải mang hook | Tiêu đề truyền thống kiểu Fall of Civilizations; hook chuyển vào phần mở đầu và làm câu hỏi xương sống | chủ kênh 15:27: tránh thị trường tiêu đề hook bị video rác AI spam, chấp nhận đi chậm |
| 18/11 | (thêm, không thay) | G10: không đặt tiêu đề cùng phân khúc video rác AI, kiểm cung 24–72 giờ; L8: phép thử phạm vi | chủ kênh 14:59 |
| 18/11 | (thêm, không thay) | L8 bổ sung: xương sống chương là quỹ tích tiến hóa, thiên kiến không làm trục; hình ảnh đại chúng có thể chồng chập | chủ kênh 14:44 |
| 18/11 | (thêm, không thay) | L8: payoff lớn hơn hook (lịch sử dòng dõi, cảm xúc, lật thiên kiến đại chúng, cầu nối cảm thông) | chủ kênh 14:24, duyệt tinh thần tập gấu |
| 18/11 | Bộ lọc ở trạng thái thử | **Chủ kênh phê duyệt chính thức bộ lọc (13:58).** Các mục [ĐỀ XUẤT] và U1–U6 vẫn chờ duyệt riêng | sau hai lượt chấm mù và phép thử mù thị trường |
| 18/11 | Phép thử "người xem phải có thể thật sự gặp tình huống" (Claude đặt 10:09) | Bỏ. Lỗi ý báo hoa mai chuyển sang G2: tình huống và câu hỏi ngoài bối cảnh người xem đại chúng | chủ kênh 10:14: phép thử là ngộ nhận, chặn oan ý tinh tinh |
| 17/11 | (thêm, không thay) | Chấm mù lượt 2: ghi chú ở G2 (lỗi mối nối lặp lại), G6 (đo từ ghế người xem), G9 (không viết kiểu bản tin vắn) | chủ kênh 22:33 (`claude/kiem-chung-luot-2.md`) |
| 17/11 | (thêm, không thay) | Ghi chú [KIỂM 17/11] ở G2, G4, G6, G7, G12; đề xuất chỉnh G9 và đổi cửa đầu G4 → G6 (chờ duyệt); mục ứng viên U1–U6 | phép thử mù 42 tiêu đề (`claude/kiem-chung-bo-loc.md`) và dọn tài liệu |

## Tài liệu đã đối chiếu trong vòng soát sâu

**Chuẩn và phép thử:**
- `voi-chuan-hook-va-phep-thu-1.md` (T1–T12)
- `phep-thu-2-cau-hoi-truoc.md`
- `phep-thu-3-phat-hien-truoc.md`
- phép thử hiểu (round3)
- `chuan-hook-ban-3` tới `chuan-hook-ban-7` (đã xóa khỏi Project ngày 17/11; nội dung nằm trong sổ, tóm tắt ở `claude/luu-tru-tai-lieu-da-xoa.md`)
- `phep-thu-4` tới `phep-thu-8`
- `buc-tranh-lon-su-chu-y.md`
- `kho-y-tuong.md`

**Nghiên cứu:**
- `voi-nghien-cuu-hung-thu-va-hook-tri-nho.md` (8 nguyên lý, ngộ nhận, thực hành của người làm nghề)
- `voi-bang-chung-chu-de.md`
- `thi-truong-ran-doi-muoi.md`
- `claude/pop-maps.md`

**DNA:** `dna-kenh.md` bản 1 (13/10) và bản 2.

**Phiên trước trong Project (10/2026):**
- bài học R8;
- nhận định về nhu cầu lịch sử và fiction;
- cấu trúc thám tử, đặt vấn đề trước bối cảnh;
- kiểm toán 20/10 (5 mẫu lỗi lặp, nguyên tắc MVP).

**Lịch sử phản hồi của chủ kênh** trong phiên hiện tại (16–17/11).

**Không đối chiếu:** `review.md`, bản chấm mù hai bản nháp, thuộc khâu viết, không thuộc khâu ý tưởng. Writer kit giữ các giá trị về văn phong.
