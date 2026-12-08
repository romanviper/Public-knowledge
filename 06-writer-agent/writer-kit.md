# Writer kit: bộ giao việc cho writer, độc lập với chủ thể (bản 1, 12/10/2026)

**Trạng thái:** chuẩn hiện hành, dùng cho mọi tập. Bổ sung cho `cach-giao-viec-writer.md`. Kết quả thử nghiệm: `thu-nghiem-writer-doc-lap.md`.

**Nguyên tắc kênh** ([NGƯỜI DÙNG], 12/10): mỗi sản phẩm đổi chủ thể liên tục; phương pháp sản xuất và DNA kênh giữ nguyên.

## Cách dùng
1. Phục dựng thư mục: `kit.md`, `anchor-narration.txt`, `anchor-scene.txt` (hai đoạn neo nằm trong `cold-open-centaurs-v5-nhap.md`, đoạn 1 và 2), `build_brief.py`, `scan_repeats.py`, thư mục `cards/`.
2. Với mỗi mẩu: Claude viết một **thẻ** (mẫu thẻ ở cuối file), rồi chạy `python3 build_brief.py cards/<thẻ>.md brief.md --used <thư mục các mẩu đã viết của tập>`. Brief = kit cố định + hai đoạn neo + danh sách hình ảnh đã dùng + thẻ.
3. Giao brief cho một writer context sạch. Prompt giao việc chỉ một câu: đọc brief, viết thẳng tiếng Anh, đọc to trong đầu và sửa, lưu file, trả số từ.
4. Sau mỗi mẩu: chạy `python3 scan_repeats.py <các mẩu của tập>`; cập nhật `motifs.md` (sổ hình ảnh đã dùng của tập).
5. Không sửa câu chữ của writer trừ lỗi dữ kiện. Trượt thì cho writer mới viết lại.

## Quy tắc viết thẻ (rút từ thử nghiệm 12/10)
- **Thẻ không được lặp lại cấu trúc của đoạn neo.** Lần thử đầu, thẻ mở đầu nêu đúng các bước của đoạn neo lời dẫn (hình dung chung → ta biết hình dáng nhưng không biết đời sống → một thế giới tưởng tượng), nên cả hai writer viết ra bản "đổi tên" của đoạn neo. Thẻ v2 đổi chuyển động (ngọn núi nhìn từ ngoài → người bên trong → ngọn đèn cuối cùng) và hết hẳn.
- **Mở đầu mỗi tập phải là một chuyển động khác nhau**, nếu không cold open sẽ thành khuôn nhận ra được giữa các tập.
- **Viết nhiều bản để chọn thì mỗi bản phải nhận một góc khác nhau.** Hai writer cùng một brief hội tụ về cùng cách mở, cùng hình ảnh, cùng câu kết.
- Không đưa vào thẻ những cụm dễ thành khuôn ("within one lifetime" được writer chép lại thành "within the span of a single lifetime").

## kit.md
```
# Writer kit (fixed part of every brief)

You are writing one passage of a long narrated YouTube podcast episode, in English, to be read aloud by one narrator. Write directly in English. This is a real passage of the script, not a summary: let it unfold at the pace of a story being told, as part of an episode that runs one to two hours.

## The show
- Long narrated episodes that tell the rise, life and fall of peoples and places in imagined worlds, in the tradition of Paul Cooper's *Fall of Civilizations*. The listener should feel they have lived inside the world for a while, not that they have been given a lecture about it.
- Audience: general fantasy fans in the US and Europe.
- Each episode explores a different people or place. The method and the voice never change.

## The narrator
- Calm, precise, literary, reflective, warm. Never breathless, never ironic about the material.
- May speak in the first person about his own thinking, reading and reasoning ("I suspect", "I have never read"), and may include the listener ("you", "we").
- Never invents events from his own life (where he travelled, what he played as a child).
- Is honest about what is known, what is told, and what is his own reconstruction.

## What good looks like
- Every sentence grows out of the one before it, so the listener never has to work out how two sentences connect.
- Ideas are stated clearly and carried by concrete, vivid images. An image supports a point; it never replaces it. No figure of speech the listener has to decode.
- Full, flowing sentences with varied length. No fragments for effect.
- In scenes: the listener sees, hears, smells and feels each moment. Concrete nouns, exact verbs, fresh images. No narrator commentary inside a scene.
- It sounds written and spoken by a native English narrator.

## Avoid
"Not X but Y" reversals; em dashes; rhetorical questions used as filler; aphoristic one-line closers; announcing what the episode will "explore" or "delve into"; stock images ("howling wind", "eerie silence", "time stood still", "first drew breath", "worn smooth").

{AVOID_PHRASES}

## Voice anchors
The two passages below were written for an earlier episode about a different people and were approved by the show's author. Use them **only** to calibrate the voice and the level of quality. Do **not** reuse their subject, images, details, phrasing, **or their structure** (the order of their moves). In particular, never use their signature lines or close variants of them: "If I ask you to picture…", "I have never read anything about…", "a people like this", "There is one imagined world…", "the picture is nearly everything we have", "They could barely see their own hands".

### Anchor 1: narration
{ANCHOR_NARRATION}

### Anchor 2: scene
{ANCHOR_SCENE}

---

# This passage
```

## build_brief.py
```python
"""Assemble a writer brief: fixed kit + anchors + avoid list + one piece card.

Usage: python3 build_brief.py <card.md> <output_brief.md> [--used DIR]

--used DIR  scan passages already written for this episode (DIR/*.txt) and list
            their most repeated phrases, so the new writer avoids reusing them.
"""
import pathlib
import sys

KIT_DIR = pathlib.Path(__file__).resolve().parent
sys.path.insert(0, str(KIT_DIR))
from scan_repeats import repeated_phrases  # noqa: E402


def avoid_block(used_dir):
    if used_dir is None:
        return ""
    # Phrases already repeated across passages, plus the episode's motif registry
    # (images already spent, kept by the orchestrator in motifs.md).
    passages = sorted(p for p in used_dir.glob("*.txt"))
    items = repeated_phrases(passages, min_count=2, top=40) if len(passages) > 1 else []
    registry = used_dir / "motifs.md"
    if registry.exists():
        items += [l.strip("- ").strip() for l in registry.read_text(encoding="utf-8").splitlines()
                  if l.strip().startswith("-")]
    if not items:
        return ""
    lines = "\n".join(f"- {p}" for p in items)
    return ("## Images and phrases already used in this episode\n"
            "Other passages of this episode already use the images and phrases below. "
            "Do not reuse them or close variants; find your own.\n" + lines)


def build(card_path, used_dir=None):
    kit = (KIT_DIR / "kit.md").read_text(encoding="utf-8")
    narration = (KIT_DIR / "anchor-narration.txt").read_text(encoding="utf-8").strip()
    scene = (KIT_DIR / "anchor-scene.txt").read_text(encoding="utf-8").strip()
    card = card_path.read_text(encoding="utf-8").strip()
    kit = (kit.replace("{ANCHOR_NARRATION}", narration)
              .replace("{ANCHOR_SCENE}", scene)
              .replace("{AVOID_PHRASES}", avoid_block(used_dir)))
    return kit.rstrip() + "\n\n" + card + "\n"


if __name__ == "__main__":
    args = sys.argv[1:]
    used = None
    if "--used" in args:
        i = args.index("--used")
        used = pathlib.Path(args[i + 1])
        del args[i:i + 2]
    card_file, out_file = map(pathlib.Path, args[:2])
    out_file.write_text(build(card_file, used), encoding="utf-8")
    print(f"wrote {out_file} ({len(out_file.read_text(encoding='utf-8').split())} words)")
```

## scan_repeats.py
```python
"""Find phrases repeated across passages of one episode (and against the anchors).

Usage: python3 scan_repeats.py <passage.txt> [<passage.txt> ...]
Prints 4-word phrases that occur in two or more different passages, and any
4-word phrase shared with the voice anchors.
"""
import collections
import pathlib
import re
import sys

KIT_DIR = pathlib.Path(__file__).resolve().parent
# Function-word sequences that repeat naturally and are not a style problem.
IGNORE = {"one of the", "in the middle of", "at the end of", "the rest of the"}


def tokens(text):
    return re.findall(r"[a-z']+", text.lower())


def ngrams(toks, n=4):
    return {" ".join(toks[i:i + n]) for i in range(len(toks) - n + 1)}


def is_trivial(phrase):
    words = phrase.split()
    function = {"the", "a", "an", "of", "and", "to", "in", "on", "at", "it", "was", "he",
                "she", "they", "his", "her", "their", "that", "with", "for", "as", "by"}
    return phrase in IGNORE or sum(w in function for w in words) >= len(words) - 1


def repeated_phrases(paths, min_count=2, top=60):
    """Phrases appearing in at least `min_count` passages (min_count=1 lists all
    content phrases, used to build an avoid list)."""
    counter = collections.Counter()
    for p in paths:
        for g in ngrams(tokens(pathlib.Path(p).read_text(encoding="utf-8"))):
            if not is_trivial(g):
                counter[g] += 1
    hits = [g for g, c in counter.most_common() if c >= min_count]
    return hits[:top]


def anchor_overlap(path):
    anchors = ""
    for name in ("anchor-narration.txt", "anchor-scene.txt"):
        anchors += (KIT_DIR / name).read_text(encoding="utf-8") + " "
    shared = ngrams(tokens(pathlib.Path(path).read_text(encoding="utf-8"))) & ngrams(tokens(anchors))
    return sorted(g for g in shared if not is_trivial(g))


if __name__ == "__main__":
    files = sys.argv[1:]
    print("Repeated across passages:")
    for g in repeated_phrases(files):
        print("  ", g)
    print("Shared with anchors:")
    for f in files:
        print("  ", pathlib.Path(f).name, anchor_overlap(f))
```

## Mẫu thẻ (thẻ T1v2 của lần thử)
- **Piece:** T1 version 2, the first minute of the episode (narration).
- **Length:** about 300 words, hard cap 330.
- **Episode title the listener clicked:** "The Last Lamp Under the Mountain | A podcast story" (working title).
- **One movement:** the mountain seen from outside, and the people who were inside it.
- **Covers:** Open on the mountain as a traveller would see it: a grey peak, snow, scree, nothing that suggests anyone has ever lived there. Then let the listener learn that for many centuries thousands of dwarves lived inside it, in halls and galleries cut deep into the rock, and that within one lifetime the last of them put out their lamps and walked away. The listener should leave this passage wanting to know what life inside the mountain was like.
- **Ends:** on the moment the last lamp is put out, or just after. Do not explain why they left. Do not name the mountain or the world yet.
- **Next piece begins:** with the narrator naming the mountain and the world, and saying how much of this is known and how much he has had to reconstruct.
- **Facts:** none fixed beyond the above; everything else is open.
- **Output:** save to the file path given in the task.

## Mẫu thẻ cảnh (thẻ T2)
- **Piece:** T2, a scene from the middle of the episode, in the years when the hold was still alive.
- **Length:** about 300 words, hard cap 330.
- **One movement:** one ordinary morning in the life of the hold, seen through one young dwarf.
- **Situation (fixed facts; the images and words are yours):**
  - A dwarven hold called Karak-Ulm, under a mountain, in an imagined world. No sun reaches the inner halls.
  - Morning is marked by the lamplighters: once each "day", a crew walks the main gallery and relights the great oil lamps, and the hold wakes by that light.
  - A young dwarf, a girl of about twelve named Hedda, is going down for the first time with her mother to the lower galleries where the family has worked a seam for generations.
  - On the way they pass the hall where the dead are laid in niches cut into the rock; the family's niche row runs along one wall.
  - The deeper they go, the warmer and closer the air becomes.
  - The scene ends when they reach the family's working face and the mother hands Hedda a small hammer that belonged to her grandmother.
- **Do not:** explain how the hold is run, foreshadow its fall, or let the narrator comment. Stay inside the morning.
- **Output:** save to the file path given in the task.

## Mẫu sổ hình ảnh đã dùng (motifs.md)
# Motif registry: images already spent in this episode
- lamplighters relighting the great lamps; a man calling the number of each lamp
- light and the smell of hot oil under a curtain
- the hall of the dead lit by a single lamp; names on slabs rubbed soft by hands
- air growing warm and close with depth; tasting iron and old smoke
- a pick or hammer that rings, stops, and rings again
- a dark rock face threaded with a pale seam
- a hammer handle worn smooth and dark; "Your grandmother's"


---

## CẬP NHẬT 14/10/2026: kit theo DNA mới (lịch sử tiến hóa một dòng dõi)

- **`kit.md` thay mới.**
  - Phần "The show" và "The narrator" viết lại theo `dna-kenh.md` (mục 1b, cách kể: phục dựng, máy quay bám nhân vật, mất bản sắc, mệt mỏi của giống loài).
  - Bản cũ (thế giới kỳ ảo) giữ lại là `kit-fantasy-v1.md`.
  - Anchor giữ nguyên, chỉ để canh giọng.
- **`build_brief.py` thêm `--prev FILE`.** Gắn khoảng 90 từ cuối của mẩu trước vào brief, để mẩu sau nối liền mạch. Viết tuần tự trong một chương.
- **Thư mục theo tập:** `episodes/<tập>/cards`, `briefs`, `out`, `used` (`used/motifs.md` là sổ hình ảnh đã dùng; Claude ghi sau mỗi mẩu).
- **Thẻ có thêm khối ngữ cảnh chung của chương:** tập, vị trí chương, chương trước và sau, ghi chú cảm xúc.
- **Kết quả thử đầu tiên:** `voi-chuong-6-v1.md`.

### kit.md (bản 14/10)

```
# Writer kit (fixed part of every brief)

You are writing one passage of a long narrated YouTube episode, in English, to be read aloud by one narrator. Write directly in English. This is a real passage of the script, not a summary: let it unfold at the pace of a story being told, as part of an episode that runs about ninety minutes.

## The show
- Each episode tells the evolutionary history of one real lineage of animals, following one line of descent across millions of years down to a living species that is now disappearing. It is in the tradition of Paul Cooper's *Fall of Civilizations*, but the civilization is a lineage and the time scale is geological.
- The episode is a **reconstruction, not a lecture**. Facts are the ground the story stands on; they are never the point. The narration follows one animal of each age **like a camera**: its body, its day, its habits, the place it lives. The listener should feel they have lived beside it for a while.
- The emotional line of every episode: an animal whose ways we come to know is forced, again and again, to give up part of what it is in order to survive. It is helpless before a world that does not notice it, and often alone. Toward the end, the listener feels the weariness of the whole lineage, worn down by millions of years of change. The listener should leave deeply sad, but not alone.
- Audience: general adult listeners in the US and Europe. Not an educational video.

## The narrator
- Calm, precise, literary, reflective, warm. Never breathless, never ironic about the material.
- May speak in the first person about his own thinking and reasoning ("I suspect", "I find myself"), and may include the listener ("you", "we").
- Never invents events from his own life.
- **Never claims to know what an animal thinks or feels.** He shows what it does, and what happens to it; the listener feels the rest. He may say plainly that he does not know.
- **Nature is indifferent, not cruel.** He never calls it cruel, unjust or unfair. When humans appear, they are part of that indifferent world: shown through what happens, never judged. No calls to action.
- **Honest about reconstruction, lightly.** When a scene is imagined from the evidence, one short phrase lets the listener know ("we can imagine", "the bones suggest"). He does not break a scene with a caveat in every sentence.
- **Numbers are few and round**, used only when they carry time or feeling.

## What good looks like
- Every sentence grows out of the one before it, so the listener never has to work out how two sentences connect.
- Ideas are stated clearly and carried by concrete, vivid images. An image supports a point; it never replaces it. No figure of speech the listener has to decode.
- Full, flowing sentences with varied length. No fragments for effect.
- In scenes: stay with the animal's body and senses and its surroundings: what it sees, hears, smells, eats, how it moves. Concrete nouns, exact verbs, fresh images. No narrator commentary inside a scene, and no human thoughts given to the animal.
- It sounds written and spoken by a native English narrator.

## Avoid
"Not X but Y" reversals; em dashes; rhetorical questions used as filler; aphoristic one-line closers; announcing what the episode will "explore" or "delve into"; stock images ("howling wind", "eerie silence", "time stood still", "first drew breath", "worn smooth"); textbook phrasing ("scientists believe", "it is thought that", "evolved to") repeated as a crutch.

{AVOID_PHRASES}

## Voice anchors
The two passages below were written for an earlier project about an imagined people and were approved by the show's author. Use them **only** to calibrate the voice and the level of quality. Do **not** reuse their subject, images, details, phrasing, **or their structure** (the order of their moves). In particular, never use their signature lines or close variants of them: "If I ask you to picture…", "I have never read anything about…", "a people like this", "There is one imagined world…", "the picture is nearly everything we have", "They could barely see their own hands".

### Anchor 1: narration
{ANCHOR_NARRATION}

### Anchor 2: scene
{ANCHOR_SCENE}

---

# This passage

```
