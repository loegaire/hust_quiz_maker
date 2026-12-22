# Review — Phân tích thiết kế hệ thống (IT3120)

Pack: `public/quizzes/pttkht_on_tap_tong_hop.json` (`id = pttkht-on-tap-tong-hop`), **80 câu**,
**53 media item** (28 svg + 1 ascii + 24 raster trích từ PDF: 10 bộ phương án-ảnh + 14 hình đề),
trải trên 49 câu (28 câu có hình trong `question.images`).

Inclusion rule enforced: a question enters the pack **only** when the source carries an explicit
authoritative marker. Handwritten ink / coloured student highlights / "Đáp án" words were never used.

## Included sources (markers)

| source file | marker | questions kept |
|---|---|---|
| `Phân tích thiết kế hệ thống - tổng ôn 1.pdf` (Moodle `Trắc nghiệm: Attempt review`) | `Your answer is correct.` + `The correct answer is:` / `The correct answers are:` and the green correct-answer tick (`U+F058`) on each correct option | 20 (ids `rev1-q001`…`rev1-q020`) |
| `Phân tích thiết kế hệ thống - cuối kì 20242.pdf` (bLearning `Đề thi kíp 3/4/5: Attempt review`) | `The correct answer is: <letter>.` / `The correct answers are: …` | 60 (ids `ck20242-001`…`ck20242-060`) |

Image-only option sets: `tổng ôn 1` questions 7, 8, 9, 16 (options are vector UML figures) were
re-drawn faithfully as inline `svg` (self-contained). The 10 image-option questions of
`cuối kì 20242` (K1Q1, K1Q2, K1Q4, K1Q9, K2Q3, K2Q9, K3Q1, K3Q9, K3Q11, K3Q19) had their option
figures extracted from the PDF (`page.get_pixmap(clip=…)`) into `public/images/pttkht/`. Choices are
kept as `A/B/C/D` labels and the stem states that the figure shows options a–d.

### Excluded image-option questions
**None.** All 10 image-option questions of `cuối kì 20242` and all 4 of `tổng ôn 1` were reproduced
faithfully (crops verified visually; SVGs re-drawn from the rendered source). No image question was
dropped for irreproducibility.

## (a) Ambiguous marker
- **`cuối kì 20242` questions 1–20 per kíp that carry a marker but whose option bodies are images:** the
  marker is an unambiguous letter (`a.`/`b.`/`c.`/`d.`). Where the option body is an image the letter was
  mapped to the visually-confirmed figure (every one of the 10 was rendered and inspected). No ambiguity.
- **`tổng ôn 1` Q7/Q8/Q9/Q16:** the Moodle marker prints `The correct answer is:` with **empty text**
  (the answer is a figure). The correct option was recovered from (i) `Your answer is correct.` for that
  item and (ii) the green `U+F058` tick position in the text layer, then confirmed by rendering pages
  6/7/8/14. Result: Q7→c, Q8→c, Q9→b, Q16→c. No guesswork.

## (b) Marker contradicting authoritative knowledge
**None found.** Every marked answer was checked against UML 2.5 semantics / standard SA&D. Two items are
*defensible-but-course-specific* and are flagged for a stronger reviewer:
- `rev1-q009` — "quan hệ chặt nhất" is marked as **generalization** (hollow triangle), not composition.
  This matches the course's teaching (inheritance couples a subclass to its superclass most tightly) and
  the UML meaning of the symbol; a reviewer preferring "composition = strongest" would disagree, but the
  source symbol is unambiguously generalization.
- `ck20242-031` (K2Q11) — "bản thực được sử dụng trên SSD" marked **b (Tác Nhân)** and **d (Hệ thống giao
  dịch ngân hàng)**. This is course-specific: the external co-operating system is modelled as an actor
  instance on the SSD. It does not contradict UML.

## (c) Unreadable scan
None for the two included sources — both have a clean machine-readable text layer and vector/raster
figures that were extracted directly.

## (d) Question type not representable in the schema
- The **essay** items of both sources were excluded by design: `tổng ôn 1` "Tự luận" questions 1–3
  (use-case/class/UI-design drawing tasks) and `cuối kì 20242` questions 21–23 of each kíp
  ("Sơ đồ thành phần…", "vẽ lại theo quy chuẩn UML", marked out of 20.00). Free-drawing answers are not
  representable as `single_choice`/`multiple_choice`/`fill_gap`.

## Highlight-based source — measured agreement (`Phân tích thiết kế hệ thống - cuối kì 20222.pdf`)
The MOOC daotao.ai exam view (21 pages) carries 42 `Highlight` + 24 `Ink` + 1 `FreeText` annotations and
**no text answer key**. Each Highlight rect was mapped by bbox overlap to the option paragraph it covers
(option column x0≈293 pt); 42 raw rects collapse to 27 distinct highlighted options.

Agreement against an independent UML 2.5 / SA&D judgement of the correct option:

| metric | value |
|---|---|
| determinable highlights | 24 |
| agree with authoritative answer | 19 |
| disagree (wrong option highlighted) | 5 |
| undeterminable / unclear | 3 |
| **agreement fraction** | **19/24 = 0.79** |

0.79 is far above chance (~0.31 for four options) but clearly below 1.0, and the highlight set contains a
contradiction (both "Hình 2" and "Hình 3" highlighted on the same question) plus duplicated / 4-pt-wide
fragment rects. **Verdict: the highlights are a single annotator's own (largely correct, occasionally
wrong) answers, not an authoritative key → the file is excluded.** The independent `Ink` marks on the
first (shuffled) attempt view agree with the highlights on some questions (waterfall, business-process,
UI-prototype, DB-design, dynamic diagrams) but disagree on others (layered-architecture, PTKTTG,
domain-class), which further rules out a curated key. Raw data: `scratch/probe/highlight20222.json`.

## Other pttkht files (not answer sources)
- `Phân tích thiết kế hệ thống - tổng ôn 2.pdf` — bLearning `ExamDemo / Preview`, every item shows
  "Not yet answered", **no marker at all**. Excluded (also duplicates `tổng ôn 1` content).
- `Phân tích thiết kế hệ thống - giữa kì 20242.pdf` — plain exam paper ("ĐỀ THI GIỮA KỲ…") with a
  yellow `#ffff00` fill over some options → **student highlight, not a key**. Excluded.
- `cuối kì 20221`, `thi thửkì 20221`, `cuối kì 20211`, etc. — exam scans whose ink circles / coloured
  marks are student markings. Excluded (no authoritative marker).
- `cuối kì 20181/20202/20212/20232/20241/20251/20252`, `thi thử 20202/20212/20232/20241/20242` — exam
  papers without any per-option key. Excluded.

## Note on a shared stem (not a duplicate)
`ck20242-025` (K2Q5) and `ck20242-045` (K3Q5) share the stem "Chọn các yêu cầu chức năng?" but have
**different option sets and different correct answers** (K2: a,c; K3: c,d). They are distinct questions
from different exam kíp, so both are kept (the contract only drops byte-identical duplicates).

## Gates run
1. `node scratch/kit/validate.mjs public/quizzes/*.json` → **`OK pttkht_on_tap_tong_hop.json: … n=80
   types={"multiple_choice":36,"single_choice":44} images=40 tagged=80`**, zero `ERR`.
2. Duplicate sweep: only the shared-stem pair above (distinct questions); no byte-identical duplicates.
3. Answer/transcription audit: every stem and every choice re-checked byte-for-byte against the parsed
   source records (0 mismatches); every `correctChoiceIds` recomputed from the source marker (0
   mismatches). Visual page audit of the sample **`ck20242-002, -003, -007, -008, -012, -013, -018,
   -019, -024, -025, -030, -031, -032, -033, -042, -043, -044, -058`** and **`rev1-q002, q003, q012,
   q017, q018`**, plus **all 14 image-option questions** (rendered and read) — all transcriptions and
   markers confirmed.
4. Media audit: all 28 inline `svg` parse as XML; all 24 `src` files exist on disk under
   `public/images/pttkht/`; the single `ascii` (DFD) is text.
5. Counts: single_choice 44, multiple_choice 36; media 53 across 49 questions (61% of questions carry
   media); tagged 80/80; excluded items: essay items of both sources, and the files listed under
   "Other pttkht files".

## Fix pass (integrator QA gate, after independent audit)
The independent audit (`notes/review-pttkht-report.md`, `notes/review-pttkht-issues.jsonl`) re-derived
all 80 markers from source (80/80 answers correct, 80/80 stems+choices byte-identical, 14/14
image-option items ok) and raised 13 MAJOR + 6 MINOR findings, all media/citation. Fixes applied
**without changing any stem, choice, answer or id**:

### MAJOR — 12 stem-figure questions now carry the source figure in `question.images`
Figure crops were extracted from the named source page (300 dpi, padding 3 pt) to
`public/images/pttkht/<id>-fig.png` and attached; each was verified by rendering + reading.
| id | source page | figure |
|---|---|---|
| `rev1-q005` | `tổng ôn 1` p.4 | khung `[XOR]` View1/View2 |
| `ck20242-011` | `cuối kì 20242` p.7 | khung SSD, ô `[X]` |
| `ck20242-018` | p.11 | sơ đồ tuần tự a:A/b:B/c:C/d:D |
| `ck20242-028` | p.23 | lớp «Mặt Hàng» |
| `ck20242-035` | p.27 | cây kế thừa làm phẳng (đếm thuộc tính) |
| `ck20242-038` | p.29 | lớp Circle (r, x, y, draw, area) |
| `ck20242-043` | p.38 | sơ đồ giao tiếp :a/:b/:c, m1/m2, 1a/1b |
| `ck20242-046` | p.40 | ca sử dụng ô `[X]`/`[Y]` |
| `ck20242-047` | p.40 | ca sử dụng ô `[Y]` |
| `ck20242-050` | p.42 | SSD :Giảng Viên/:Hệ thống, `[X]`/`[Y]` |
| `ck20242-055` | p.45 | sơ đồ lớp, ô bội số `[X]`/`[Y]` |
| `ck20242-058` | p.46 | cấu trúc lớp Bài Kiểm Tra–Câu hỏi |

### MAJOR — off-topic media removed/replaced
- `ck20242-022` (generalization "Kế thừa"): removed the unrelated component SVG + DFD ASCII; attached a
  new accurate `generalization.svg` (subclass A → superclass B, hollow triangle).
- The DFD ASCII was moved to `ck20242-027` (functional/use-case scope) instead of being dropped.

### MINOR
- `rev1-q002` — citation corrected `trang 1` → `trang 2`.
- `ck20242-023` — citation corrected UML 2.5.1 `mục 17.3` → `mục 17.9` (verified against the
  official UML 2.5.1 TOC: §17.3 = Lifelines, §17.9 = Communication Diagrams).
- `ck20242-024` — source figure (p.21, glyph X on a lifeline) now attached; the on-topic
  `sequence.svg` remains in the explanation.
- `ck20242-042` — source figure (p.38, link A—x—B) now attached.
- `ck20242-026` — off-topic `client-server` SVG replaced by a new `blackbox.svg` (actor → black-box
  system), matching the "biểu diễn hộp đen" question.
- `ck20242-045` — off-topic `sequence` SVG removed.
- `ck20242-043` — self-drawn `communication` SVG removed (the exact source figure is now attached).

### Gates after the fix pass
- `node scratch/kit/validate.mjs public/quizzes/*.json` → **OK**, `n=80 types={"multiple_choice":36,
  "single_choice":44} images=53 tagged=80`, 0 ERR / 0 WARN.
- `scratch/venv/bin/python scratch/kit/svgcheck.py public/quizzes/pttkht_on_tap_tong_hop.json` →
  `media totals {'svg': 28, 'ascii': 1, 'src': 24}, referenced src files 24` → **all media OK**.
- `notes/evidence-pttkht.jsonl` regenerated — only change: `rev1-q002` page `1 → 2` (all other 79
  records unchanged; the evidence schema has no media field).

## Addendum (bổ sung ck20222, phiên 2026-12-22)

- Nguồn mới: **Phân tích thiết kế hệ thống - cuối kì 20222.pdf** — thêm **24** câu vào pack (tổng pack: **104** câu).
- Mỗi câu có ảnh trích nguồn (trang bản in) đính kèm trong phần giải thích; câu có hình có thêm ảnh hình trong `question.images`.
- Đáp án: bản in MOOC ẩn kết quả; mực khoanh/đánh dấu tay trên bản in không được dùng làm đáp án. Toàn bộ câu được xác định độc lập theo chuẩn UML/kiến thức học phần, có trích dẫn tài liệu.
- Câu trùng đã loại (22): `ck20222-025` ≡ `ck20222-008`, `ck20222-026` ≡ `ck20222-017`, `ck20222-027` ≡ `ck20222-013`, `ck20222-028` ≡ `ck20222-014`, `ck20222-029` ≡ `ck20222-021`, `ck20222-030` ≡ `ck20222-023`, `ck20222-031` ≡ `ck20222-020`, `ck20222-032` ≡ `ck20222-006`, `ck20222-033` ≡ `ck20222-019`, `ck20222-038` ≡ `ck20222-010`, `ck20222-039` ≡ `ck20222-004`, `ck20222-041` ≡ `ck20222-015`, `ck20222-042` ≡ `ck20222-012`, `ck20222-043` ≡ `ck20222-007`, `ck20222-044` ≡ `ck20222-001`, `ck20222-024` ≡ `ck20222 twin (timer artifact in key)`, `ck20222-034` ≡ `ck20222 twin (timer artifact in key)`, `ck20222-035` ≡ `ck20222 twin (timer artifact in key)`, `ck20222-036` ≡ `ck20222 twin (timer artifact in key)`, `ck20222-040` ≡ `ck20222 twin (timer artifact in key)`, `ck20222-045` ≡ `ck20222 twin (timer artifact in key)`, `ck20222-046` ≡ `ck20222 twin (timer artifact in key)`.
- Câu có cờ cần lưu ý (7):

  - `ck20222-007` — candidate-disagreement: mực khoanh bản in chọn B ('lớp thực thể') nhưng lớp lĩnh vực thể hiện khái niệm nghiệp vụ → A
  - `ck20222-008` — ambiguous: tài liệu tổng quát có thể gán 'hành vi nhiều đối tượng' cho sơ đồ tương tác/cộng tác; học phần dùng cụm này cho Activity Diagram → D
  - `ck20222-010` — candidate-disagreement: mực khoanh bản in chọn B ('mức độ tương tác') nhưng kiến trúc phân tầng chia theo khối chức năng → A
  - `ck20222-011` — candidate-disagreement: mực khoanh bản in chọn B (Link) nhưng Category là lớp liên kết (association class) → C
  - `ck20222-012` — candidate-disagreement: mực khoanh bản in chọn B ('U cung cấp thông tin cho A') nhưng liên kết không biểu diễn dòng tin và A tham gia bị động → C
  - `ck20222-014` — candidate-disagreement: mực khoanh bản in chọn A ('10 lần cùng lúc') nhưng 1*[i=0..9] là vòng lặp 10 lần liên tiếp → B
  - `ck20222-015` — candidate-disagreement: bản in tích A, C, E nhưng C (biểu đồ thành phần) không thuộc deployment → chỉ A, E

### Lưu ý đã xử lý khi hợp nhất

- Bản in 20222 chứa **2 lần** cùng bộ câu hỏi (hai phần trang 1–11 và 12–21, phương án đảo thứ tự); đã gộp còn 1 câu cho mỗi câu hỏi (24 câu: `ck20222-001`…`ck20222-023` và `ck20222-037`).
- `ck20222-010` ≡ `ck20222-038` (cùng câu “Kiến trúc phân tầng thường được sử dụng để…”): hai bản tác giả độc lập chọn khác nhau (A. khối chức năng / D. xu thế phát triển); pack giữ bản `ck20222-010` với đáp án **A — phân chia theo các khối chức năng** (khớp mô hình 5 tầng của học phần: tương tác người–máy / lĩnh vực nghiệp vụ / quản lý dữ liệu / nền tảng / kiến trúc vật lý). Đã loại bản trùng `ck20222-038`.
- Kiểm tra bằng vision các câu có hình: `003` («extend» A→B ⇒ B sử dụng A, không bắt buộc — B), `004` (2a/2b/2c ⇒ đồng thời — B), `011`/`046` (Category gắn nét đứt vào association ⇒ association class — C), `012`/`042` (mũi tên U→A ⇒ A tham gia bị động — C/D), `013`/`027` (Hình 3 — `List<SinhVien>` — C), `014`/`028` (`1*[i=0..9]` ⇒ 10 lần liên tiếp — B/C), `017`/`026` (Hình 3 — B), `035` («extend» — B), `037` (gói A→B, chèn interface ⇒ Hình 4 — C), `039` (đồng thời — B), `046` (C).
- Đã làm sạch artifact đồng hồ “1:07:10” lẫn trong stem/lựa chọn của 7 trường thuộc 6 câu (`ck20222-003`, `005`, `009`, `011`, `016`, `018`, `022`).
- 2 câu kéo-thả/không có radio trong đề 20222 (`753b87`, `3bd63a`) bị bỏ qua vì không phải trắc nghiệm có phương án chuẩn.

## Addendum (bổ sung đợt 3 — ck20232, ck20241, ck20221, tt20241, tt20221, ck20251, tổng ôn 2, thi thử 20212; phiên 2026-12-22)

- Nguồn mới đã nhập (pack tăng lên **186 câu** trước đợt giữa kì 20242):
  - **cuối kì 20232.pdf**: 26 câu trích (14 trắc nghiệm + 12 dạng kéo-thả/tự luận bị bỏ); loại `ck20232-010` ≡ `rev1-q019` → **13 câu** (`ck20232-001`…`014` trừ 010). Đáp án theo bảng "Lời giải tham chiếu" in trong PDF (1A 2C 3C 4A 5C 6A 7A 8D 9B 10D 11A 12B 13B 14C 15D 16D 17A 18C 19B 20A).
  - **cuối kì 20241.pdf**: 19 câu trích → **5 câu** trắc nghiệm (`ck20241-001`…`005`) nhập, 14 câu tự luận bỏ; đối chiếu bảng đáp án chính thức tr.5 (12-C, 13-C, 16-D).
  - **cuối kì 20221.pdf**: 52 câu trích (2 đề Lẻ/Chẵn), 18 câu trắc nghiệm; loại 6 câu Chẵn trùng Lẻ (`chan-03`…`chan-08`) → **12 câu** (`ck20221-le-01`…`09`, `ck20221-chan-01/02/09`). Bản scan chỉ có mực khoanh tay (không phải khoá chính thức): 3 câu lệch kết quả phân tích được ghi cờ (`ck20221-le-08`, `ck20221-chan-01`, `ck20221-chan-09`).
  - **thi thử kì 20241.pdf**: 18 câu trích → **9 câu** trắc nghiệm (`tt20241-001`…`009`), phần không có phương án bị bỏ.
  - **thi thử kì 20221.pdf**: 24 câu trích → **15 câu** (`tt20221-001`…`015`), không có đáp án in kèm, tác giả xác định độc lập; cờ `tt20221-015` (ambiguous).
  - **cuối kì 20251.pdf** (Moodle Attempt review, bài 4.00/4.00 = 100%): **11 câu** (`ck20251-001`…`011`), 5 câu kéo-thả (0 radio) bỏ; đáp án = phương án được chọn (đúng 100%).
  - **tổng ôn 2.pdf** (blearning ExamDemo "Not yet answered"): 18 câu (Q17/Q18 tự luận vẽ sơ đồ bị bỏ); **14 câu** nhập (`tongon2-01`…`16` trừ `tongon2-07` ≡ `rev1-q016`, `tongon2-09` ≡ `rev1-q007` — trùng câu nhưng đảo thứ tự ảnh phương án); 4 câu checkbox (`08, 12, 15, 16`) có nhiều đáp án; 4 câu có hình (`07, 09, 10, 13`).
  - **thi thử kì 20212.pdf**: bản đề mẫu chỉ in 3/20 câu trắc nghiệm → **3 câu** (`tt20212-01`…`03`); `tt20212-01` chỉ có 3 phương án A–C trong bản in (không thêm D).
- Cờ đáng lưu ý: `tt20221-001` (khoá môn chọn 'Khoanh tròn'), `tt20221-002` (nuance), `ck20221-le-08/chan-01/chan-09` (ink disagreement), `tt20221-015` (ambiguous), `tongon2-06`/`tongon2-08` (khác chữ phương án so với `rev1-q011`/`rev1-q015` — giữ cả hai bản vì tập phương án khác nhau, đáp án tương đương ngữ nghĩa).
- Parser/công cụ: `scratch/web/parse_blearning.py`, `scratch/web/build_tongon2.py`, `scratch/web/parse_moodle_review.py`, `scratch/web/build_extra2.py`.
- Ảnh: mỗi câu có crop nguồn; câu có hình có thêm ảnh hình; các đường dẫn đều tồn tại.

## Addendum (bổ sung đợt 4 — giữa kì 20242, thi thử 20242, cuối kì 20211 scan; phiên 2026-12-22)

- **giữa kì 20242.pdf** (4 bộ đề: 06/06 bộ 1–2, 13/06 bộ 1–2; 160 câu): đáp án được **tô vàng** trong PDF (trích tự động bằng hình chữ nhật vàng, giao với bbox phương án). Kết quả: 157/160 câu có đúng 1 phương án tô vàng; 3 câu không tô (`gk20242-13a-21`, `gk20242-13a-32`, `gk20242-13b-28`) được giải độc lập; `gk20242-13b-29` bản in trùng nhãn "E." (đổi nhãn phương án cuối thành H, ghi chú trong giải thích); `gk20242-06b-25` bản in in nhầm "Q25D:" → stem chuẩn hóa "Một Use Case tốt nên có đặc điểm gì?". Loại 1 câu trùng `gk20242-06b-02` ≡ `gk20242-06a-02` → **159 câu**. Hình đề (7 câu: 06b-38, 13a-15, 13a-17, 13a-21, 13a-33, 13b-01, 13b-34) được crop từ ảnh nhúng. Cờ: `gk20242-06b-38` (marker E nhưng F cũng sai theo bội số chuẩn), `gk20242-13b-01` (marker F "Tất cả đều sai" dù sơ đồ cho thấy B–E đúng), `gk20242-13b-39` (marker F trái quy tắc BCE chuẩn) — giữ nguyên marker và ghi chú.
- **thi thử kì 20242.pdf** (Moodle SEB tryout): transcribe 20 câu; loại 2 câu dạng Dropdown ghép cặp (`tt20242-04`, `-05` — không biểu diễn được dạng trắc nghiệm đơn) → 18 câu; `tt20242-10` là câu Numerical Input (OCL `self.departingFlights->select(duration < 6)` trên sơ đồ đối tượng) → nhập dạng `fill_gap` (đáp án `1`). Đáp án là lựa chọn hiện trên màn hình (chấm xanh) — chỉ là `candidate`; tác giả kiểm chứng độc lập (nhiều câu lệch candidate được ghi cờ). Loại trùng `tt20242-20` ≡ `rev1-q005` → **17 câu** vào pack (13 single_choice + 3 multiple_choice + 1 fill_gap). Hình: 31 ảnh `tt20242-*-fig*.png` (phương án hình cho Q2,3,6,7,8,9; sơ đồ Q10, Q20) + 21 ảnh `*-src*.png`.
- **cuối kì 20211.pdf** (46 ảnh chụp màn hình Moodle): transcribe 40 câu (1 câu `pt20211-31` ảnh quá mờ → loại), 36 single + 4 multiple; đáp án là chấm xanh sinh viên chọn (`candidate`, kiểm chứng độc lập, nhiều câu lệch được ghi cờ). Loại 6 câu trùng với câu đã có (`ck20222-011`, `ck20222-016`, `ck20222-008`, `ck20222-019`, `tt20212-01`, `tt20212-03`) → thêm **33 câu** (`pt20211-*`). `pt20211-13` và `pt20211-25` cùng mẫu câu hỏi nhưng hình khác nhau/đáp án khác nhau nên giữ cả hai.
- Tổng pack cuối: **386 câu** (49 multiple_choice, 336 single_choice, 1 fill_gap). Ảnh: `pt20211-pNN.png` (46 trang), `gk20242-*`, `tt20242-*`; tổng ảnh tham chiếu trong pack: xem kiểm tra media.

## Addendum (bổ sung đợt 5 — thi thử kì 20232; phiên 2026-12-22)

- **thi thử kì 20232.pdf** (3 trang): trang 1–2 có **5 câu trắc nghiệm A–D**, không in khoá đáp án; trang 3 là mẫu “PHIẾU XUẤT KHO” (bài tập/tự luận, không phải trắc nghiệm ⇒ bỏ). Đã nhập đủ 5 câu `pt20232-01`…`pt20232-05` (`answer_source: none`, tác giả xác định độc lập).
- Q3 (`pt20232-03`) có sơ đồ tuần tự: đối tượng `b:Class`, thông điệp `doSomething()` xuất phát từ hình tròn đặc (found message) ⇒ không xác định được đối tượng gửi (**B**). Q4 (`pt20232-04`) có sơ đồ máy trạng thái: mũi tên từ initial pseudostate trỏ vào **B** ⇒ trạng thái ban đầu là **B**.
- Đáp án: 01-C (Tài liệu đặc tả hệ thống), 02-B (Vận hành — không thuộc FURPS), 03-B, 04-B, 05-C (Chức năng đơn — functional cohesion).
- Cờ: `pt20232-02` (`ambiguous` — FURPS chuẩn gồm Functionality/Usability/Reliability/Performance/Supportability; “Vận hành” (operability) thuộc ISO/IEC 9126 chứ không thuộc FURPS, còn “Thẩm mĩ” nằm trong Usability; nếu học phần dịch Usability là “Vận hành” thì khoá sẽ là D — cần đối chiếu slide môn).
- Hình: `pt20232-03-fig1.png` (sơ đồ tuần tự), `pt20232-04-fig1.png` (máy trạng thái); nguồn: `pt20232-0N-src*.png`. Không trùng câu nào khác trong pack.
- Tổng pack cuối: **391 câu** (49 multiple_choice, 341 single_choice, 1 fill_gap).
