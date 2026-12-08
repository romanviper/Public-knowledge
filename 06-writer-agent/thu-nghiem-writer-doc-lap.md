# Thử nghiệm: writer viết "from scratch" trên chủ thể mới (12/10/2026)

**Yêu cầu của người dùng:** kiểm tra writer có hoạt động độc lập tốt không khi đổi chủ thể, vì kênh sẽ đổi chủ thể mỗi tập nhưng giữ nguyên phương pháp và DNA.

**Chủ thể thử:** người lùn trong một thế giới tự dựng (chỉ để thử, **chưa phải** quyết định chủ thể tập 1).

## Thiết kế
- Kit cố định (`writer-kit.md`) không nhắc gì tới nhân mã ngoài hai đoạn neo, được ghi rõ là chỉ để chỉnh giọng.
- Hai thẻ: T1 lời dẫn mở đầu, T2 cảnh một buổi sáng trong thành dưới núi. **Mỗi thẻ hai writer độc lập** để đo độ ổn định.
- Một biên tập viên mù so với đoạn neo; script quét cụm từ chép từ neo và cụm trùng giữa các writer.
- Sau khi sửa kit và thẻ, chạy lại T1 (bản v2) để kiểm cách sửa.

## Kết quả
| Mẩu | So với đoạn neo | Ghi chú |
| --- | --- | --- |
| T1-a lời dẫn | Ngang về câu chữ, **thua về độc lập** | Là bản "đổi tên" của đoạn neo: cùng thứ tự bước, cùng "I have never read", "a people like this", "one imagined world" |
| T1-b lời dẫn | Ngang, hình ảnh tươi hơn T1-a | Vẫn chép khuôn câu kết của đoạn neo; một lỗi chữ ("hilt" của rìu) |
| T2-a cảnh | Ngang | Chi tiết giác quan tốt ("warm as bread"); "the family's face" dễ nghe nhầm thành khuôn mặt |
| T2-b cảnh | Ngang, cảnh tốt hơn | Cả thành sống trong buổi sáng; vài lỗi nhỏ |
| **T1v2 lời dẫn (sau khi sửa)** | Mạnh, khác hẳn đoạn neo | **0 cụm 4 từ trùng neo, 0 cụm trùng cảnh T2.** Còn "within the span of a single lifetime" do thẻ gợi |

**Kết luận:**
1. **Chất lượng câu chữ giữ được khi đổi chủ thể.** Cả năm đoạn đều ngang mức đoạn neo người dùng đã duyệt.
2. **Hai writer cùng brief hội tụ mạnh:** cùng cách mở cảnh (nằm nghe tiếng thắp đèn), cùng chi tiết ("left-hand wall", "rang… and rang again", "worn smooth and dark"), cùng câu kết ("Your grandmother's"). Đây là rủi ro lặp xuyên bài của tập dài, không phải lỗi chất lượng.
3. **Bản "đổi tên" đoạn neo do thẻ, không do writer:** thẻ T1 đã kể lại cấu trúc đoạn neo. Đổi thẻ là hết.

## Đã sửa trong kit
- Cấm tái dùng **cấu trúc** và các câu đặc trưng của đoạn neo, liệt kê đích danh.
- Thêm **sổ hình ảnh đã dùng** của tập (motifs.md) và danh sách cụm lặp, tự ghép vào brief.
- Thêm script `scan_repeats.py` quét cụm lặp giữa các mẩu và với đoạn neo.
- Bỏ khỏi danh sách cấm câu "they could barely see their own hands" vì nó nằm trong chính đoạn neo đã duyệt (hai tín hiệu mâu thuẫn); thay bằng lệnh không dùng lại câu đặc trưng của neo.

## Rủi ro còn lại
- Hội tụ giữa các writer chỉ được giảm, chưa được đo trên một tập dài. Cần chạy quét lặp trên cả chương thí điểm.
- Một kho cụm dễ thành khuôn qua nhiều tập: "within the span of", "laid to rest", "worn smooth", "faintly…", "somewhere below, a … rang", mở cảnh bằng dấu hai chấm và ba âm thanh, kết cảnh bằng một câu thoại kèm động tác trao đồ. Nên đưa dần vào danh sách tránh khi chúng xuất hiện lần hai.

## Các đoạn
### T1v2 (bản sau khi sửa, 314 từ)
Seen from the valley on a clear morning, the mountain looks like any other in the range. Its peak is a blunt grey wedge, and snow lies in the gullies beneath it well into summer. Lower down, the slopes are covered in scree, long fans of broken stone that slide and clatter whenever a goat picks its way across them. A traveller on the road below might glance up at it while he rests his legs, and then walk on. There is no smoke rising from it and no path climbing towards it, and nothing in its face would tell him that anyone had ever lived there.

And yet, for many centuries, thousands of people lived inside it. They were dwarves, and over the generations they cut their way deep into the rock, opening halls broad enough to hold a market and galleries that ran on for miles, one level beneath another, further down than any of them could have walked in a day. They raised their children in those halls and buried their dead there. They kept their own laws and their own calendar, and they counted their hours by water dripping through a great clock, because no sunrise ever reached them.

Then, within the span of a single lifetime, they left. The halls emptied slowly, family by family, until only a few hundred remained, and then only a few dozen. At the end, one small group gathered near the gate with everything they could carry on their backs. An old woman took down the last lamp that was still burning, held it for a moment while the others waited, and pinched out the wick. For the first time in all those centuries there was no light anywhere inside the mountain, from the gate to the deepest gallery, and the people walked out into the cold air without closing the door behind them.

### T2-b (322 từ)
The lamplighters came down the main gallery a little before the hold woke. Hedda heard them from her bed: the scrape of a ladder against stone, the clink of a brass taper on glass, and a man calling the number of each lamp as it caught. Light crept under the curtain of her alcove, yellow and smelling of hot oil, and her mother was already waiting outside it with two packs.

They ate their oatcakes as they walked. The gallery was filling with people, with the smell of bread and the knock of boots on worn flagstones. Then her mother turned into a side passage, and the noise fell away behind them.

The stair went down in a long spiral, and at the foot of the first turn it opened into the hall of the dead. Hedda had seen it only on feast days, full of candles and singing. This morning a single lamp burned beside the door. Niches were cut into the rock in rows, each closed with a slab, and her family's row ran along the left-hand wall. Her mother walked along it, laying her palm flat on each slab in turn, and Hedda did the same behind her. The rock was cool and faintly damp, and the names cut into it had been rubbed soft by other hands.

Below the hall the stair narrowed, and the air grew warmer and closer at every turn, until Hedda's shirt clung to her back and she could taste iron and old smoke. Somewhere ahead water was dripping, and farther off a pick rang, stopped, and rang again.

The passage ended at a face of dark rock threaded with a pale grey seam. Her mother set down her lamp and took from her pack a hammer wrapped in oiled cloth. Its head was small, and the handle was worn smooth and dark where other fingers had held it.

"Your grandmother's," she said, and put it in Hedda's hand.

### T2-a (322 từ)
In Karak-Ulm the morning began with the lamplighters. Hedda lay awake and listened for them: the scrape of iron-shod boots on the gallery floor, the creak of the long ladder, and the soft cough of each wick as it caught. One by one the great bronze lamps flared along the main gallery, and their yellow light slid under the curtain and across the floor to her bed.

Her mother was already dressed. She pulled a felt cap down over Hedda's ears and tied it under her chin. Hedda had never been further down than the hall of the dead, and today they were going below it.

They took the old stair, where the steps were worn so deep in the middle that Hedda watched every foot she put down. Halfway down, the stair opened into the hall, a long, low room whose walls were cut with rows of niches, each closed with a slab of grey stone and a name scratched into its face. Along the left-hand wall her mother touched four of the slabs with two fingers. Hedda did the same, and the stone was cold and faintly greasy where many fingers had touched it before hers.

Below the hall the air changed. It grew warm and heavy, and it smelled of lamp oil, wet rock and the sweat of people working out of sight. Somewhere below, a hammer rang, paused and rang again. The passage narrowed until Hedda could lay both palms against the walls, and the rock under her hands was as warm as bread.

The family's face lay at the end of a short gallery, a wall of dark stone threaded with a pale vein that glittered when her mother raised the lamp. She set the lamp on a ledge, reached inside her coat and brought out a small hammer, its handle worn smooth and dark.

"This was your grandmother's," she said, and closed Hedda's fingers around it.

### T1-b (bản trước khi sửa, 323 từ)
Say the word "dwarf" to almost anyone who has read a fantasy novel or played a fantasy game, and a picture arrives before you have finished saying it. He is short and broad across the shoulders, with a beard that reaches his belt and is sometimes braided with rings of iron. He carries an axe or a heavy hammer, he keeps a grudge for generations, and he would rather die than give ground. Behind him, somewhere deep inside a mountain, lie the great halls his ancestors carved, with pillars as thick as old oaks and long tables that run back into the dark. And below those halls the digging never quite stops, because his people are hungry for gold, and they have a habit of going deeper than they should.

We know this figure remarkably well. We know how he fights, shoulder to shoulder behind a wall of shields, and we know what he guards, down to the gems set in the hilt of his axe. Yet when I try to follow him home, I find that the picture has almost nothing to show me. I do not know how a people with no sun above them would tell morning from night, or who among them decided when a day had ended. I do not know what they ate in a place where nothing green could grow, or how they made their stores last from one year to the next. I cannot picture a dwarven child taking its first steps on bare stone, in a home where it might never once see the sky. And I have never read what it meant to such a people to be laid to rest in the same rock they had been born inside.

There is one imagined world, though, where a dwarven people lived beneath a single mountain for many centuries, and where, within the span of one lifetime, they put out their lamps and left.

### T1-a (bản trước khi sửa, 323 từ)
Most of us meet the dwarves when we are young, and we meet them so often afterwards that we stop noticing them at all. The picture hardly changes from one book to the next. He is short and broad across the shoulders, with a beard that falls to his belt and a stubbornness that no argument can shift. He carries an axe or a hammer, and behind him there is usually a great hall carved out of a mountain, its pillars cut from the rock itself and its far end too distant for the torchlight to reach. He loves gold, and he loves to dig, and in many of the old tales he digs deeper than he should.

We know a great deal about this figure. We know how he fights, shoulder to shoulder with his kin behind a wall of shields, and we know what he hoards and how jealously he guards it. Yet when I try to imagine how a people like this would actually have lived beneath the ground, I find that I know almost nothing. I have never read how they told day from night in a place the sun could never reach, or what they ate when every field lay far above their heads. I cannot say how a child was raised who had never seen the sky, or what that child was told about it. Nor do I know what it meant, at the end of a long life, to be laid to rest in the same stone you were born in, perhaps a few hundred paces from the room where you first drew breath.

In one imagined world, at least, a people like this were given a history. They lived under a single mountain for many centuries, cutting their halls and raising their children and burying their dead, and then, within the span of one lifetime, they put out their lamps, one after another, and left.
