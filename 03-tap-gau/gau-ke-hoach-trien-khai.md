# Tập gấu: kế hoạch triển khai từng bước

Cập nhật 23/11. Leader (Claude) điều phối, giao việc cho sub-agent độc lập, kiểm tra đầu ra. Chủ kênh duyệt ở các cổng.

## Thu hồi

Mục A3 của dàn ý bản 3 (tối đa một tên Latin mỗi chương, tối đa ba con số, bắt buộc giọng nguồn ở ba chỗ) bị thu hồi. Những gì quan sát được từ văn kênh và FoC chỉ là xu hướng để tham khảo, không phải hạn mức hay điều bắt buộc. Mỗi chương tự quyết theo cái nó cần kể.

## Các bước

**Bước 1. Nền (đang chạy).** Ba việc độc lập, không agent nào thấy kết quả của agent khác.
- Agent A: kiểm chứng dữ kiện mở đầu và chương 1–4 của dàn ý bản 3. Ra bảng dữ kiện: đúng / cần sửa / chưa chắc, nguồn, cách nói an toàn.
- Agent B: như trên cho chương 5–8 và Kết.
- Agent C: quan sát văn kênh đã duyệt và FoC làm thay hình ảnh bằng lời thế nào; mô tả, không đặt luật. Sau đó chỉ ra những chỗ trong dàn ý gấu đang dựa vào hình mà tai không thấy, kèm vài hướng xử lý.
- Leader: đọc từng bản, đối chiếu ngẫu nhiên một số nguồn, ghi chỗ nào tin được, chỗ nào phải làm lại.

**Bước 2. Dàn ý sửa.** Leader sửa dàn ý theo kết quả bước 1, chỉ đổi những chỗ có lý do. Một agent "người nghe" chưa từng thấy dự án đọc dàn ý và kể lại nó nghe được gì, hụt ở đâu. **Cổng chủ kênh 1: duyệt dàn ý.**

**Bước 3. Thử mở đầu.** Hai writer viết mở đầu theo hai hướng khác nhau → một giám khảo đọc mù → ghép → kiểm dữ kiện lần cuối. **Cổng chủ kênh 2: đọc mở đầu.** Bài học từ đây được đưa vào brief cho các chương sau.

**Bước 4. Chương 1**, cùng quy trình. **Cổng chủ kênh 3.** Khi chương 1 đạt mới làm các chương còn lại, từng chương hoặc từng cặp.

## Nguyên tắc làm việc

- Mỗi agent nhận một việc nhỏ, có đủ ngữ cảnh trong brief, và ghi kết quả ra file riêng.
- Leader không sửa văn của writer, trừ lỗi dữ kiện.
- Xong mỗi bước mới mở bước sau; chỗ nào lệch thì quay lại bước trước, không chạy tiếp.
