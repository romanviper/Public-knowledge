# Thử nghiệm: writer viết trực tiếp tiếng Anh (12/10/2026)

**Lý do:** [NGƯỜI DÙNG] bắt writer nghĩ bằng tiếng Việt là không thể; muốn thử viết thẳng tiếng Anh, dù thẩm quyền thẩm định của người dùng giảm. Phạm vi: đoạn dẫn dắt, khoảng 300 từ.

**Thiết kế:** writer (sub-agent, context sạch) nhận brief tiếng Anh gồm danh sách ý (không câu viết sẵn), dữ kiện khóa, mẫu giọng FoC/LEMMiNO, đoạn mốc vàng tiếng Việt của người dùng chỉ để chỉ hướng (cấm dịch). Bỏ toàn bộ luật ngôn ngữ cũ. Sau đó một sub-agent khác chấm mù, so với lời dẫn của v4-en.

## Kết quả chấm mù (biên tập viên kịch bản bản ngữ)
| Tiêu chí (theo ưu tiên của người dùng) | Bản mới, viết thẳng tiếng Anh | v4-en (chuyển từ bản Việt) |
| --- | --- | --- |
| Câu nối câu, mạch logic | 8 | 7 |
| Ý rõ, hình ảnh đỡ ý | 7 | 6 |
| Câu đầy đủ, liền mạch | 9 | 4 |
| Nghe như viết bằng tiếng Anh | 7 | 9 |
| **Tổng** | **7,5** | **6,5** |

**Lưu ý quan trọng:** phép thử đổi hai biến cùng lúc (ngôn ngữ viết và cách giao brief), nên chưa thể quy công cải thiện cho riêng việc viết bằng tiếng Anh. Điểm "nghe như tiếng Anh bản ngữ" của bản mới lại thấp hơn: giọng văn trang trọng, liền mạch mà người dùng muốn kéo bản Anh về phía cứng (không rút gọn "I'll", vài cụm như "risen and fallen away", "remains a blank").

**Ba sửa quan trọng nhất phản biện đề xuất:** gộp đoạn 2 (đang nói một ý ba lần) và mang hình ảnh "nhân mã ở bìa rừng" vào để trả ở cuối; tách "Antagarich là continent" khỏi "world" và bỏ Erathia ở đây; dùng dạng rút gọn (I'll, I'm) khi đọc. Thêm: rào nhẹ "seem to have had" ở chỗ nhắc quê lần đầu.

## Nhận xét của người dùng (12/10)
[NGƯỜI DÙNG] Công bằng mà nói, bản tiếng Việt ở các đoạn sau (cảnh) kể chuyện và mô tả rất tốt; chỉ phần mở đầu lủng củng, không tự nhiên. Bản viết thẳng tiếng Anh giải quyết phần lớn sự không tự nhiên, nhưng mất phần lớn sự đặc sắc trong dùng từ, tính điện ảnh, giàu mô tả và kể chuyện của bản tiếng Việt.

[CLAUDE] Rút ra: lỗi tập trung ở **lời dẫn** (lập luận, nối ý, tu từ), không ở **cảnh** (vật, động tác, giác quan). Cảnh tả bằng danh từ và động từ cụ thể nên ít bị cú pháp tiếng Anh chen vào, và chuyển ngữ sang tiếng Anh vẫn giữ được chất (phản biện tiếng Anh chấm riêng phần cảnh khoảng 8,5). Brief của phép thử này nghiêng hẳn về rõ ràng, liền mạch nên writer đổi hình ảnh lấy độ rõ.

## Bản viết thử
Almost all of us share the same picture of a centaur: half human, half horse, glimpsed in old books and on the cinema screen.

For most of us, though, that picture is where our knowledge ends. We have never really known how centaurs lived from day to day, how their customs took shape, or how a centaur civilization might have risen and fallen away. What it was like to live as one of them remains a blank.

There is one imagined world, however, where the centaurs had a homeland: a stretch of open country between a human kingdom and the forest of the elves. For around a century and a half, those two neighbours fought over it, and neither side won. When the fighting stopped, the land between them was a wasteland, and there were no centaurs left on it.

That world is Antagarich, a continent created in 1999 for the video game Heroes of Might and Magic III, and the human kingdom there is called Erathia. The question at the heart of this story is simple. How did the centaurs lose their home?

I should be honest from the start, because the game itself tells us almost nothing. There is a picture, a handful of numbers, and a few lines in the manual, and not one centaur is given a name. The game never even says they lived on that land. That is my own reading of what this world left behind. Where it falls silent, I will draw on the history of real nomadic peoples, and whenever I am guessing, I will tell you.

By the end, I hope you will see the centaurs as a people, with homes and children and a way of life, right up to the day they had to leave. I want to begin, though, with a story of my own invention, set on one stormy night on that same land.

## Brief đã dùng
# Writing brief: opening narration, "Fall of the Centaurs | A podcast story"

You are writing the first ~300 words (hard cap 320) of a long-form YouTube podcast, read aloud by one narrator. Write directly in English, as a native English-speaking documentary narrator would. Do not write in another language first.

## The show
- Long narrated episodes (1–2 hours), in the tradition of Paul Cooper's *Fall of Civilizations* and LEMMiNO: calm, intelligent, warm, unhurried, precise. The narrator speaks in the first person ("I") and may address the listener ("you") or include them ("we").
- Audience: general fantasy fans on YouTube (US/Europe). They know what a centaur looks like. They have NOT played the game below and don't need to.
- Title they clicked: "Fall of the Centaurs | A podcast story".

## What this passage must do, in this order (ideas, not sentences; use your own words)
1. Everyone shares the same picture of a centaur: half human, half horse, glimpsed in books and films.
2. But our knowledge stops at that surface. We don't know how they lived day to day, how their culture formed, or how a centaur civilization might have risen and fallen. Their lived experience is a blank.
3. In one imagined world, the centaurs had a homeland: a stretch of land between a human kingdom and the forest of the elves.
4. The two sides fought over that land for generations. When the fighting ended, there were no centaurs left on it.
5. Where this is: the continent of Antagarich, created for the video game Heroes of Might and Magic III (1999). Present it as the answer to "where", not as "this is a video about a game".
6. The central question, stated plainly once: how did the centaurs lose their home?
7. Honesty: the game itself says almost nothing about centaurs (a picture, a few numbers, a few lines in the manual; not one centaur has a name). The game never says they lived on that land; that is the narrator's own inference from what the world left behind. Gaps are filled with the history of real nomadic peoples, and the narrator will say clearly whenever something is a guess.
8. Promise: by the end, the listener will see the centaurs as a people, with homes, children and a way of life, up to the day they had to leave.
9. Hand-off: the narrator says he will begin with a story of his own invention, set on one stormy night on that same land. (The next passage, not yours, starts: "Some forty years after the humans and the elves stopped fighting, five merchants set out from Erathia...")

## Facts (do not add world facts beyond these)
- Antagarich; Heroes of Might and Magic III, released 1999.
- Human kingdom: Erathia. Elves: the forest kingdom of AvLee (you may say "the elves" without naming it).
- The war lasted roughly a century and a half; no side won; the land in between became a wasteland. (Do not give exact years.)
- Do not say centaurs were weak, cheap, or minor. Do not use game terms (units, tiers, factions, stats).

## On voice
The author's own sense of direction for the opening, written in Vietnamese, is below. Do NOT translate it. Read it only to understand what the author values: ideas stated clearly and in a logical chain, each sentence visibly connected to the one before; imagery that supports a point rather than replacing it; full, flowing sentences rather than clipped fragments; a reflective, slightly literary documentary tone.

> Nhắc đến nhân mã, có lẽ ai trong chúng ta cũng lập tức bật ra cùng một hình dung: một sinh vật nửa người nửa ngựa lướt qua những trang sách hay khung hình điện ảnh quen thuộc. Nhưng dường như mọi hiểu biết chỉ dừng lại ở lớp vỏ ngoại hình ấy. Chúng ta chưa từng thực sự biết tập tính sinh hoạt của họ ra sao, văn hóa của họ hình thành thế nào; càng xa lạ hơn với việc nền văn minh ấy đã manh nha trỗi dậy rồi lụi tàn ra sao theo dòng thời gian. Đằng sau cái bóng của huyền thoại, trải nghiệm sống thực sự của từng cá thể nhân mã trong thế giới của riêng họ vẫn là một khoảng trống mờ mịt đối với số đông.

## Avoid
Throat-clearing openers, "not X but Y" reversals, em dashes, filler rhetorical questions (the one central question is required), aphoristic one-line closers, and announcing what the episode will "explore" or "delve into".

## Output
Save your passage to /home/claude/en-test/draft.txt (plain text, paragraphs separated by blank lines). Then reply with: the word count, and two or three sentences on the choices you made. Nothing else.

