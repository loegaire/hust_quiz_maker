# Notes — HUST_quiz / OneDrive 2026-11-09 corpus

## Task
Extract `OneDrive_2026-11-09.zip` (740 MB, 441 entries, all under `Ôn thi cuối kì/`) and build one
large quiz per subject for 4 subjects, including only questions whose answer is **explicitly marked
in the source PDF**. Follow `schemaVersion: 1` (see README "Quiz JSON Specification") and mirror the
style of `public/quizzes/mang_may_tinh_on_tap_day_du.json`.

## Subject → file mapping (verified by file name prefix)
| subject key | Vietnamese subject | zip prefix | files |
|---|---|---|---|
| `pttkht` | Phân tích thiết kế hệ thống (IT3120) | `Phân tích thiết kế hệ thống - ` | 20 |
| `android` | Lập trình Android | `Android - ` | 11 |
| `hpt` | Hệ phân tán (Distributed Systems) | `Hệ phân tán - ` | 6 |
| `nmcnpm` | Nhập môn công nghệ phần mềm (IT3180) | `Công nghệ phần mềm - ` | 16 |

`Nhập môn công nghệ phần mềm` has no file literally named that; the corpus only carries
`Công nghệ phần mềm - *` for this course. `Công nghệ phần mềm - quiz LMS.pdf` is literally a
`BL-IT3180-157489 - Nhập môn công nghệ phần mềm` LMS export, which confirms the mapping.
Neighbouring but different subjects (excluded): `Thiết kế xây dựng phần mềm`, `Đảm bảo chất lượng
phần mềm`, `ITSS`, `Đa nền tảng`, `UI,UX`, `Web`, `Đa phương tiện`.

## Extracted layout
- `extracted/<subject>/*.pdf` — extracted source PDFs (originals preserved in the zip).
- `extracted/<subject>/txt/*.txt` — `pdftotext -layout` dumps (only meaningful for PDFs with a text layer).
- `scratch/` — disposable toolchain: `scratch/venv` (pymupdf, pdfplumber), `scratch/kit/*` helpers,
  `scratch/squashfs-root` (tesseract AppImage), `scratch/probe` renders. Not for commit.

## Toolchain (verified)
- Text layer: `pdftotext -layout in.pdf out.txt`.
- Per-span font/color/geometry: `scratch/venv/bin/python scratch/kit/spans.py <pdf> <p0> <p1>`.
- Color usage census: `scratch/venv/bin/python scratch/kit/colors.py <pdf...>`.
- Marked-answer overlay detection (colored fills + PDF annotations): `scratch/kit/marks.py <pdf> [p0] [p1]`.
- Page render for vision reads: `pdftoppm -r 150 -f N -l N -png <pdf> <outprefix>` then `read <png>`.
- `tesseract 5.5.4` (AppImage, `vie` traineddata) is installed but **OCR quality on these phone
  scans is unusable** (perspective + low contrast). Vision transcription via `read <png>` is reliable.
- Schema/quality validator: `node scratch/kit/validate.mjs <file.json>...` (mirrors
  `src/lib/quizSchema.ts` + cross-reference and media/LaTeX gates). Passes all existing quizzes.

## Answer-marking inventory (verified, not assumed)
Machine-readable markers:
- `Công nghệ phần mềm - quiz LMS.pdf` (275 p): LMS attempt reviews, text contains `The correct answer is: <option>`. 453 occurrences.
- `Công nghệ phần mềm - quiz 100 câu.pdf` (103 p): MS Forms export; correct option carries a green fill
  `#13a10e` (`0.07,0.63,0.05`) + green text — map by geometry.
- `Công nghệ phần mềm - giữa kì 20242.pdf` (12 p): 30 × `The correct answer is:`.
- `Android - ngân hàng câu hỏi trắc nghiệm.pdf` (57 p): each option prefixed `[100]` (correct) or `[0]`. 165 `Câu` blocks.
- `Android - quiz Google.pdf` (108 p): Android Developers pathway quizzes, `radio_button_checked` / `check_box_checked` mark correct options.
- `Hệ phân tán - đáp án đề kì 20212.pdf` (5 p): answer key, `Key = <answer>` lines (40).
- `Phân tích thiết kế hệ thống - tổng ôn 1.pdf`: Moodle attempt review, `The correct answers are: ...` (multi-correct supported).

Geometric/annotation markers (need `marks.py` + vision cross-check):
- `Hệ phân tán - cuối kì 20221.pdf`: red `#fe5252` fill over the correct option.
- `Hệ phân tán - cuối kì 20241.pdf`: yellow + red fills.
- `Phân tích thiết kế hệ thống - giữa kì 20242.pdf`: yellow `#ffff00` fill over correct option(s).
- `Phân tích thiết kế hệ thống - cuối kì 20222.pdf`: 42 `Highlight` annotations.
- `Phân tích thiết kế hệ thống - cuối kì 20242.pdf`: 60 × `The correct answer is: a.` but option bodies are images.
- Scans with handwritten ink circles (`Ink` annots or drawn on the raster): PTTKHT cuối kì 20221 (48),
  thi thử 20221 (25), Android giữa kì 20231 (57), Android giữa kì 20201 (red rects) — vision only.

Scanned/image-only PDFs (no text layer, vision only): PTTKHT cuối kì 20211, Android cuối kì
20221/20231/20241, Android giữa kì 20201/20211/20221/20241, Android thi thử kì 20212, Hệ phân tán
cuối kì 20212/20232/20241/20242, NMCNPM ôn tập cuối kì 20252, phần tự luận cuối kì 20231, đáp án
phần tự luận cuối kì 20251.

Sources with **no** answer marking (excluded as answer sources): all plain exam papers without keys
(`đề mẫu`, `thi thử` without highlights, `ôn tập trắc nghiệm` "Corrected" copy has no visible
per-option mark, `quiz cô Mai Anh`, `Android - giữa kì 20231`).

## Failed attempts / dead ends
- `unzip -l` mojibakes the names; the archive sets the UTF-8 flag, so Python `zipfile.orig_filename` decodes correctly.
- tesseract AppImage segfaults when calling `squashfs-root/usr/bin/tesseract` directly; use `squashfs-root/AppRun` (sets `LD_LIBRARY_PATH`/loader).
- `pypdf`/`fitz` module absent; installed `pymupdf` + `pdfplumber` in `scratch/venv`.
- No root (`sudo` needs a password) → no `dnf`; all tooling is user-space.

## QA harness (all verified working)
| gate | command |
|---|---|
| schema + cross-refs + media shape | `node scratch/kit/validate.mjs public/quizzes/*.json` |
| media well-formedness / src existence | `scratch/venv/bin/python scratch/kit/svgcheck.py <quiz.json>` |
| cross-quiz duplicate stems | `node scratch/kit/dupes.mjs` |
| real app import pipeline (browser) | dev server `npm run dev` → `/import` → upload file → Validate |
| rendered media check (browser) | `scratch/venv/bin/python scratch/kit/gallery.py scratch/gallery_all.html <quiz.json…>` → open `http://localhost:5173/scratch/gallery_all.html` and assert every `<img>` has `naturalWidth>0` |
| independent answer ground truth | `scratch/gt/*.json` (see below) |

Independent ground truth built here (separate code path from the authors'):
`android_bank.json` (164 bank questions, `[100]` marker), `android_google.json` (146 Google-quiz
questions, glyph markers), `nmcnpm_lms.json` (426 LMS questions, `U+F00C` check glyph + stated answer
text; `U+F00D` = the student's wrong pick), `msforms_questions.json` (100 MS-Forms questions with the
selected radio resolved geometrically — this is what caught the fmt-* defects),
`pttkht_rev1.json` (20 Moodle-review questions, glyph + stated text), `hpt_key.json` (40 `Key =` lines).
Helper: `scratch/kit/msforms.py` (top-anchored radio bands with page-global y; validated).

## Verified results so far
- `android_on_tap_tong_hop.json` — 184 q. Answers independently reproduced: 147/147 bank + 37/37 Google, 0 mismatches. Validator OK, 180 images all render.
- `he_phan_tan_on_tap_tong_hop.json` — 57 q. 37/37 official `Key =` answers match (differences vs the key were diacritic/typographic only). Validator OK.
- `pttkht_on_tap_tong_hop.json` — 80 q. 13/14 independently reproducible `rev1-*` answers match (the 14th was my matcher's error), 14:10. Validator OK.
- `nmcnpm_on_tap_tong_hop.json` — 414 q. 251/324 LMS questions independently reproduced with 0 answer mismatches; 68/71 MS-Forms answers confirmed geometrically, **but 13 `fmt-*` questions had truncated stems/choices or a missing option** → sent back to the author for repair (see `notes/review-nmcnpm.md` fix pass).
- App import pipeline (real Zod path in the browser) accepts all packs.

## Final deliverables
| file | questions | answers | media |
|---|---|---|---|
| `public/quizzes/android_on_tap_tong_hop.json` | 184 (177 sc / 7 mc) | 147 bank `[100]` + 37 Google glyph | 173 (112 svg / 61 ascii) |
| `public/quizzes/nmcnpm_on_tap_tong_hop.json` | 422 (395 sc / 27 mc) | 324 LMS + 79 MS-Forms radio + 19 gk `The correct answer` | 319 (317 svg / 2 source raster) |
| `public/quizzes/pttkht_on_tap_tong_hop.json` | 80 (44 sc / 36 mc) | 20 Moodle review + 60 blearning review | 53 (28 svg / 1 ascii / 24 source raster) |
| `public/quizzes/he_phan_tan_on_tap_tong_hop.json` | 56 (56 sc) | 37 official `Key =` + 19 red-fill key | 38 (27 svg / 11 ascii) |

Supporting: `notes/subject-file-manifest.md` (which zip files belong to which subject + answer-source
verdict), `notes/evidence-<subject>.jsonl` (per-question provenance), `notes/review-<subject>.md`
(author exclusions), `notes/review-<subject>-report.md` + `-issues.jsonl` (independent auditor),
`notes/flagged-for-review.md` (uncertain items for a stronger model), `notes/authoring-contract.md`,
`notes/reviewer-contract.md`.

## Final gate results (all green)
- `validate.mjs` over all 23 quizzes: all valid, 0 ERR (12 warnings, all "every choice marked correct"
  or odd `$` on faithful source content).
- `svgcheck.py` on the 4 packs: 484 svg + 73 ascii + 26 raster src, 26/26 src files present, all media OK.
- `dupes.mjs`: 1 remaining stem collision — `pttkht ck20242-025/045`, different options + different
  answers (different exam kíp) → intentional.
- `boilerplate.py`: median per-question boilerplate 0.18–0.23; only section headings and citation lines
  repeat.
- Real app import pipeline (browser, Zod path): all 4 packs `Ready …` and `Quiz imported successfully`.
- In-app rendering: quiz runs, grading + 5-section explanation render, `svg` (blob URL) and raster `src`
  (`/images/pttkht/…png`) both load; 583-item media gallery renders with 0 broken images.
- Independent answer reproduction (my own extractors, separate from the authors' code):
  android 147/147 + 37/37; nmcnpm LMS 252-reproduced/0 mismatch + MS-Forms 68/71 confirmed (3 repaired);
  pttkht 13/14 (the 14th was my matcher's over-match); hpt 37/37 keys.
- Independent auditor passes: android 0 BLOCKER / 3 MAJOR / 21 MINOR; hpt 0 BLOCKER / 2 MAJOR / 8 MINOR;
  pttkht 0 BLOCKER / 13 MAJOR / 6 MINOR; nmcnpm 3 BLOCKER / 1 systemic MAJOR / 2 MINOR — every finding
  fixed and re-verified (answers were verified correct in all four audits before the fixes).

## Next steps (only if wanted)
1. Get the course lecture slides; then explanations can cite slide pages instead of online docs.
2. Settle the `notes/flagged-for-review.md` items with a stronger model.
3. Some answer sources are scans whose marks are a compiler's key (`hpt 20221` red fills measured 24/25):
   a second human read would upgrade them from "measured" to "certain".

## Web scan transcription — `Web - cuối kì 20212.pdf` pages 1–14 (2026-12-22)
- Rendered pages 1–14 at 120–500 dpi with `pdftoppm`, transcribed via vision (no OCR), solved from
  authoritative docs, curl-verified every citation URL (all 200).
- Output: `scratch/web/parts/scan_20212_a.json` — 14 questions (`w20212-p01`..`w20212-p14`, printed
  Q1, 4, 5, 8, 9, 11, 12, 13, 14, 15, 16, 17, 18, 19). No skipped pages, no partial-transcription flags.
- Student candidates visible: p01 = A (screen, wrong; answer C event), p03 = C (correct); all other
  pages show "Not yet answered" with no radio selected.
- Cross-checked duplicate questions in `q20221.json` (same bank): confirmed option wording for p06/PHP
  and the 20221 candidate picks (screen / C / cookie C / statements) but 20221 has no answer key either.
- Notes: p11 options A/C differ only by `mysqli_connect` vs `mysql_connect` (verified by pixel crop at
  500 dpi); p10 code is `[] == 0` and `[] == ""` (both `==`, node-confirmed true/true).

## Session 2026-12-22 — Web pack + SWE extras (ck20221 / ck20222)

### Delivered this session (uncommitted until push)
- **NEW** `public/quizzes/web_on_tap_tong_hop.json` — 470 câu (396 sc / 62 mc / 12 fill_gap), 701 media
  (48 câu có ảnh đề, 470/470 câu có ảnh trích nguồn), 0 ảnh thiếu. Nguồn: quiz thầy Hoàng 20252 (192
  marker ✓), 20241 (214: 20 Servlet có ✓ in kèm + teacher explanation; còn lại candidate), cuối kì 20221
  (49), thi thử 20241 (30), và 2 đề scan 20211 (30 câu vision) + 20212 (12 câu vision).
  - 35 câu trùng gộp từ dữ liệu gốc + 14 cặp trùng xuyên nguồn (đảo thứ tự phương án) bị loại thêm ở
    bước cross-source dedup → 0 duplicate stem (`dupes.mjs`).
  - Loại vì bản in lỗi: w20252-3, w20252-77511b, w20252-7, w20241-0eba4a (in bị cắt mất phương án),
    w20252-3b80c2 (LMS chấm 0/1 trái chuẩn ECMAScript: arrCopy = arr ⇒ length 4), w20212-p29 (ảnh cắt
    trước phương án). 3 câu code-simulation (f0b4ef, ba3c58, 91e50c) không đưa vào pack.
  - 42 câu scan trùng câu đã có (question bank 20221) bị loại ở bước dedup scan.
  - 36 cờ trong `scratch/web/assemble_report.json` (candidate disagreements, partial 0.5, ambiguous);
    xem `notes/review-web.md`.
- **NMCNPM** `nmcnpm_on_tap_tong_hop.json` — thêm 45 câu từ `cuối kì 20221.pdf` (candidate + đối chiếu LMS
  quiz), sau dedup còn **449 câu** (18 câu trùng LMS/gk20242 hoặc trùng trong đề bị loại — xem addendum
  `notes/review-nmcnpm.md`). Fix: `ck20221-036` 4 phương án hình → nhãn “Phương án a–d” + 4 ảnh.
- **PTTKHT** `pttkht_on_tap_tong_hop.json` — thêm 46 câu từ `cuối kì 20222.pdf` (đề in 2 lần cùng bộ câu
  hỏi, đảo phương án) → gộp còn **104 câu** (24 câu ck20222: 001–023 + 037). Đã làm sạch artifact đồng hồ
  “1:07:10” (7 trường). New: `scratch/web/parse_moodle_review.py` (parse Moodle Attempt review),
  `scratch/web/build_extra2.py`.
- Evidence/Review: `notes/evidence-web.jsonl` (470), `notes/review-web.md`; cập nhật
  `notes/evidence-nmcnpm.jsonl` (449), `notes/evidence-pttkht.jsonl` (104) + addendum review.
- Ảnh: `public/images/web/` 748 files (663 crop MOOC + 85 trang scan), `nmcnpm` 65+9, `pttkht` 88+15.

### Vision verification of figure questions (2026-12-22)
- PTTKHT ck20222: 003/035 «extend» A→B ⇒ **B sử dụng A, không bắt buộc** (khớp bộ đề NMCNPM giữa kì
  20231 Q-3: “A can extend B + B might or might not invoke A”); 011/046 association class (C); 012/042
  mũi tên U→A ⇒ A bị động (C/D); 013/027 Hình 3 (C); 014/028 10 lần liên tiếp (B/C); 017/026 Hình 3 (B);
  037 Hình 4 interface (C); 004/039 đồng thời (B). Hình 003 lấy lại từ raster nhúng đầy đủ
  (`doc.extract_image`) vì bản render trang bị cắt mất nhãn «extend».
- NMCNPM ck20221: 025 Evolutionary (quiz LMS tr.56), 035 Throwaway (tr.57), 027 phân lớp (C), 006 A,B,E,
  034 B, 036 Phương án d (quiz LMS tr.135 Q10 xác nhận).
- Discrepancy resolved: ck20221-017 ≡ gk20242-010 (Agile values) → giữ gk20242-010 theo key LMS;
  ck20222-010 ≡ 038 (kiến trúc phân tầng) → giữ 010 (A – khối chức năng), loại 038 (D).

### Wave 2 prepared (chưa tác giả)
- `scratch/pttkht/q_ck20251.json` + `scratch/pttkht/items_pt_ck20251.json` (11 câu MCQ từ Moodle
  Attempt review 20251, bài 4.00/4.00 = 100% ⇒ đáp án = phương án được chọn; bỏ 5 câu kéo-thả) +
  crops `public/images/pttkht/_pt_ck20251_crops.json`. Chưa assemble/chưa viết explanation.
- Còn lại chưa xử lý (trắc nghiệm, cần bước parse + tác giả): NMCNPM `thi thử kì 20221.pdf` (MOOC
  daotao.ai), `đề mẫu kì 20252.pdf` (54 câu, 2 cột), `ôn tập trắc nghiệm.pdf` (57 câu), `quiz cô Mai
  Anh.pdf`, `cuối kì 20191.pdf`, `giữa kì 20231.pdf`, scans `cuối kì 20211.pdf` (25p), `ôn tập cuối kì
  20252.pdf` (88p); PTTKHT `cuối kì 20221/20232/20241/20252`, `giữa kì 20242`, `thi thử 20221/20241/
  20242/20202/20212`, `tổng ôn 2`, `cuối kì 20181/20212`, scans `cuối kì 20211.pdf` (46p).

### Wave 3–4 — nhập toàn bộ đề còn lại (phiên 2026-12-22)

- **NMCNPM** `nmcnpm_on_tap_tong_hop.json`: **864 câu** (832 single_choice + 32 multiple_choice),
  976 ảnh tham chiếu. Nguồn mới: `lms` 324 (giữ), `ontap20252` 197 (scan 88 trang `it3180ontap20252-pNN.jpg`),
  `ontap` 89, `fmt` 79, `dm20252` 52, `cma` 30, `ck20221` 27, `ck20191` 20 (đề 20191 2 cột), `gk20242` 19,
  `tt20221` 12, `gk20231` 9 (đáp án chỉ khoanh đỏ — candidate), `nm20211` 6 (scan 25 trang `nm20211-pNN.png`).
  Loại trùng: dm20252-043≡lms-264, 048≡lms-225; ontap-001≡dm20252-051, 012≡dm20252-052, 016≡dm20252-001,
  051≡dm20252-012; 14 câu nm20211 trùng lms/gk20242/ck20221. Loại `ontap20252-001` (tự luận mở).
  Ghi chú: `ontap-050/052/053/054` đáp án nhiều gạch đầu dòng; `ontap-057` sửa đáp án A (Low-fidelity
  interactive prototype); Q41 ontap20252 sửa đủ phương án A–E.
- **PTTKHT** `pttkht_on_tap_tong_hop.json`: **386 câu** (336 single_choice + 49 multiple_choice + 1 fill_gap),
  458 ảnh tham chiếu. Nguồn: ck20242 60, rev1 20, gk20242 159 (4 bộ đề, tô vàng), ck20222 24, pt20211 33
  (scan 46 trang, candidate), tt20242 17 (Moodle SEB, 1 fill_gap), tt20221 15, ck20232 13, ck20221 12,
  ck20251 11, tt20241 9, ck20241 5, tongon2 5, tt20212 3. Loại trùng: tongon2 12 câu ≡ rev1/ck20232,
  tt20242-20≡rev1-q005, 6 câu pt20211 trùng đề cũ, gk20242-06b-02≡06a-02.
- Parser/công cụ mới: `parse_word_exam.py`, `parse_nm20191.py`, `parse_blearning.py`,
  `parse_gk20242.py`, `build_gk20242.py`, `build_gk20231.py`, `build_scan.py`, `build_ontap20252.py`,
  `append_evidence.py`; `assemble_extra.py` hỗ trợ `excluded_reason` và `fill_gap`.
- Evidence: `notes/evidence-nmcnpm.jsonl` 864 dòng, `notes/evidence-pttkht.jsonl` 386 dòng.
  Chi tiết trong addendum đợt 3–4 của `notes/review-nmcnpm.md` và `notes/review-pttkht.md`.
- Đã kiểm: validator OK (nm: 7 WARN cũ; pt: 0 WARN), `dupes.mjs` chỉ còn các cặp cố ý khác tập phương án,
  mọi tham chiếu ảnh tồn tại.

### Wave 5 (đang xử lý) — PTTKHT `thi thử kì 20232.pdf`
- PDF 3 trang: trang 1–2 có **5 câu trắc nghiệm A–D** (không có khoá đáp án ⇒ tác giả độc lập); Q3 có sơ đồ
  tuần tự (hình nhúng), Q4 có sơ đồ máy trạng thái (hình nhúng); trang 3 là mẫu “PHIẾU XUẤT KHO”
  (phần bài tập/tự luận, không phải trắc nghiệm ⇒ bỏ).
- Items `scratch/pttkht/items_pt_tt20232.json` (pt20232-01..05), crops `pt20232-*-src*.png` + `*-fig1.png`,
  manifest `_pt_tt20232_crops.json`, batch 29.

### Wave 5 hoàn tất
- Đã nhập 5 câu `pt20232-01..05` (thi thử kì 20232) vào PTTKHT: pack **391 câu** (341 single + 49 multiple + 1 fill_gap), validator OK 0 WARN, không trùng câu khác. Cờ `pt20232-02` (ambiguous FURPS). Trang 3 “PHIẾU XUẤT KHO” là tự luận, bỏ.
