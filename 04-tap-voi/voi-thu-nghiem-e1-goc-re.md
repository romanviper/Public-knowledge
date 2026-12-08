# Thử nghiệm E1: kết quả và gốc rễ của lỗi "catalogue" (15/10/2026)

Thiết kế thử nghiệm ở `README.md`, bản chấm mù tóm tắt ở `eval/reports-condensed.md`, các bản viết ở `out/`.

## Kết quả

Hai agent chấm mù làm độc lập. Agent thứ hai đọc theo thứ tự ngược. Cả hai cho thứ hạng gần như trùng nhau.

Thang 0–5; điểm catalogue càng cao càng tệ. Các cột điểm ghi trung bình của hai agent.

| Điều kiện | Thay đổi so với bản 1 | Catalogue | Mục đích người kể | Ý triển khai | Lượng thông tin | Nối nhân quả | Hạng |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **O**, bản 1 | (gốc) | **5** | 1 | 1 | khoảng 20 | 4/24 | 8 |
| **A** (2 bản) | viết cả chương, đủ ngữ cảnh | **4–5** | 2–3 | 2–3 | khoảng 30 | 4/23 | 6–7 |
| **B** | A + kit mới | **3** | 4 | 4 | khoảng 28 | 8/20 | 5 |
| **C** | A + khung chương | **2** | 4 | 4 | khoảng 32 | 12/22 | 3–4 |
| **D** | C + chất liệu dày | **2** | 4 | 4 | **khoảng 58** | 14/26 | 3–4 |
| **E** (2 bản) | khung + kit mới + chất liệu dày | **2** | 4–5 | 4 | **khoảng 55** | 12–16/~20 | **1–2** |

## Gốc rễ

### 1. Gốc chính: bản kế hoạch (dàn ý và thẻ) do Claude viết
- **Bằng chứng:** điều kiện A cho writer viết trọn chương, đủ ngữ cảnh, nhưng giữ dàn ý cũ. Kết quả vẫn là catalogue, gần như y nguyên. Một agent chấm: *"khoảng 1.950 từ đầu khớp gần như nguyên văn mô tả của chủ kênh"*. Ngược lại, chỉ cần đổi sang khung chương (C), với kit cũ và chất liệu mỏng, lỗi giảm từ 5 xuống 2.
- **Cơ chế:** dàn ý tóm tắt v2 do Claude viết đã mã hóa "bản sắc" thành sinh hoạt hằng ngày. Nguyên văn: *"Sáng sớm, nó lần ra bãi triều tìm lá non; khi nắng lên, nó lùi vào bóng rễ cây"*. Dàn ý cũng xếp chương theo trạm loài. Thẻ khuếch đại thêm: *"one day in the life… from early morning to dusk"*. Writer làm đúng điều được giao, và văn hay che mất lỗi kiến trúc, như anh đã nhận ra.

### 2. Gốc phụ: kit dịch phương pháp thành "một ngày, tập tính"
- Câu trong kit: *"follows one animal of each age like a camera: its body, its day, its habits"*.
- Riêng đổi kit (B) đã giúp người kể có mục đích (1 lên 4). Nhưng nửa đầu chương vẫn là catalogue, vì dàn ý vẫn ra lệnh như vậy.

### 3. Đơn vị 300 từ, ngữ cảnh rỗng: không phải gốc
- Từ O sang A chỉ cải thiện chút ít. Viết cả chương mà kế hoạch vẫn là catalogue thì kết quả vẫn là catalogue, chỉ dài hơn.
- Viết cả chương vẫn đáng giữ, vì nó là điều kiện để triển khai một ý xuyên suốt. Nhưng tự nó không chữa được lỗi.

### 4. Chất liệu mỏng: gốc của sự mỏng và lặp, không phải của catalogue
- Từ C sang D, lượng thông tin gần gấp đôi (32 lên 58), còn cấu trúc giữ nguyên.
- Rủi ro: chất liệu dày dễ thành độn (D có một đoạn liệt kê linh trưởng và *Arsinoitherium* mà không dẫn tới đâu).

## Những điều thử nghiệm làm lộ thêm (cả bản tốt nhất vẫn mắc)

1. **Khung chương của Claude vẫn còn dấu trạm loài.**
   - Cả 8 bản đều có đoạn Fayum theo khuôn: "nay/xưa → Phiomia → 'chúng không một mình' → Moeritherium → cảnh".
   - Đoạn *Deinotherium* đứng lạc như một mục catalogue.
   - Đoạn kết nối bằng "Meanwhile".
   - Nguyên nhân: khung vẫn liệt kê loài, chẳng hạn ghi "Deinotherium, magnificent and then gone" chỉ vì nó có trong dữ kiện. **Mọi mục trong kế hoạch đều thành một đoạn văn.**
2. **Writer chọn cùng một biến cố khi khung để ngỏ.**
   - Khung chỉ ghi "một điều xảy ra". Kết quả: cả 4 bản có khung đều chọn "vật dài trong nước, con vật chạy, rồi quay lại", và "voi con trượt xuống lạch, mẹ đẩy lên".
   - Áp ra cả tập, mọi chương sẽ có cảnh giống nhau. **Biến cố phải được thiết kế trong kế hoạch, không giao cho writer chọn.**
3. **Câu chữ trong brief rò thẳng vào lời kể.**
   - "I would like to tell you why, and I cannot" và "the first time the line lost a home" xuất hiện ở cả 8 bản, vì brief có những ý đó.
   - Brief phải viết ý, không viết câu mẫu.
4. **Mất mát chưa rơi vào nhân vật.** Con vật máy quay theo luôn sống sót; mất mát rơi vào "dòng giống" hoặc họ hàng vô danh. *Moeritherium*, mất mát duy nhất của chương, chỉ được 45–135 từ. Đây là điểm yếu lớn nhất còn lại.
5. **Chỉ một bản nối lại phần mở đầu** (con voi già, Gorongosa).

## Kết luận cho quy trình

- Chất lượng kiến trúc bị chặn trên bởi kế hoạch. Writer là bộ khuếch đại: kế hoạch catalogue cho ra văn catalogue đẹp. Việc cần làm vì thế nằm ở tầng thiết kế chương, không nằm ở writer.
- Khung chương gồm câu hỏi, ý triển khai, các nhịp nối bằng nhân quả và trục nhân vật. Nó cùng kit mới và chất liệu dày đã cho kết quả tốt nhất ở cả hai bản E.
- Khung cần sửa thêm theo các mục 1–4 ở phần trên:
  - không liệt kê loài nào không phục vụ ý chương;
  - thiết kế sẵn biến cố;
  - cho mất mát rơi vào một nhân vật đã được theo;
  - không viết câu mẫu trong brief.
