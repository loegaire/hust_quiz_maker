# Review — Xử lý tín hiệu (IT4172), pack `xlth_trac_nghiem_chuong_1_2.json` (31 câu)

## Phạm vi

- Nguồn duy nhất: `Xử lý tín hiệu - giữa kì 20241.pdf` (ảnh chụp MOOC `soict.daotao.ai`),
  trang 1–15 = `DeThi_QuaTrinh_Kip1` (45 câu), trang 16–34 = `DeThi_QuaTrinh_Kip2`.
- Giới hạn theo yêu cầu: chỉ nội dung **Bài 1–16** (Chương 1: Bài 1–6; Chương 2: Bài 7–16).
  Các câu về bộ lọc số (Bài 17 trở đi) bị loại.
- Chỉ lấy câu trắc nghiệm. Trong 6 PDF còn lại: 4 đề tự luận (`cuối kì 20202`, `20211`,
  `20221`, `giữa kì 20211`) và 2 đề trắc nghiệm dạng ảnh chụp không có khoá (`cuối kì 20231`,
  `cuối kì 20241`) — xem mục "Nguồn không dùng được".

## Vi phạm có chủ ý của `authoring-contract.md` §2 (cần người duyệt quyết định)

`authoring-contract.md` yêu cầu chỉ nhận câu có **marker đáp án chính thức** và **loại** câu
không có marker. Nguồn này **không có khoá đáp án**:

- Không có annotation (`page.annots()` = 0 trên cả 35 trang).
- Không có chuỗi `The correct answer is`, `Đáp án`, `Key =` trong text layer.
- Mỗi câu có một nút radio được tô xanh trong ảnh chụp, nhưng đó là **lựa chọn đã lưu của
  sinh viên làm đề** (LMS ghi "không hiển thị kết quả"), không phải khoá. Bằng chứng: các nút
  này mâu thuẫn với lời giải độc lập ở nhiều câu, ví dụ
  `#7e79ae` (chọn `A²`, đúng là `∞`), `#9bd76b` (chọn `tan^{-1}(nΦ)`, đúng là `nΦ`),
  `#9c274` và `#6d919b` (chọn 100 Hz, đúng là 50 Hz), `#851ad2` (chọn 1, đúng là 0),
  `#102ffa` (chọn 8, đúng là 9), `#adf0e0` (chọn tổng, đúng là tổng chập).

Vì vậy pack này **không** dựa vào marker: mỗi đáp án được giải lại và kiểm chứng độc lập
(xem "Answer audit"). Nếu giữ đúng §2 thì pack sẽ rỗng; người duyệt cần quyết định có chấp nhận
pack "đáp án tự giải + ghi rõ nguồn không có khoá" hay không.

## Answer audit (đã chạy, không phải suy đoán)

Kiểm tra bằng script độc lập với file JSON:

| câu | phép kiểm chứng | kết quả |
|---|---|---|
| q001 | `conv([1,2],[3,1])` | `[3,7,2]` khớp phương án A |
| q007 | `conv([3,2],[1,1,1])` | `[3,5,5,2]` khớp D |
| q008 | `conv([0,1,3],[1,2,1])` | `[0,1,5,7,3]` khớp C |
| q011 | tìm chu kỳ `2sin(120πn/360)` | `N=6` khớp C |
| q013 | so `2sin(120πn/360)` với `2sin(πn/3)` | sai số `2.8e-14` khớp D |
| q014 | `2·150 Hz` | 300 Hz khớp B |
| q017 | `[1,2]+[3,1]` | `[4,3]` khớp A |
| q019 | so `b/(1-ae^{-jω})` với 4 phương án tại ω = 0.3, 1.1, 2.4 | chỉ B trùng |
| q020 | đọc chu kỳ 20 mẫu; `1000/20` | 50 Hz khớp D |
| q021 | kiểm `y(n)=x(1-n)` trên 5 mẫu đọc từ đồ thị | khớp A; `y(n)=x(n+1)` không khớp |
| q024 | `10 + k·50` | 60 Hz khớp C |
| q026 | so dãy `cos(2π500n/400)` với `cos(2π·0.25n)` | trùng khớp C |
| q031 | `1/(1-0.75e^{-jω})` tại ω = 0.9 | khớp A |

Các câu lý thuyết (q002–q006, q009, q010, q012, q015, q016, q018, q022, q023, q025, q027–q030)
được kiểm bằng định nghĩa trong slide/giáo trình, đối chiếu từng phương án (xem mục
"Nguồn" trong giải thích của từng câu).

## (a) Marker mơ hồ / không có marker

Toàn bộ 31 câu. `notes/evidence-xltth.jsonl` ghi `"marker": "none — ..."` cho từng câu.

## (b) Marker (nút radio của sinh viên) mâu thuẫn với kiến thức

Các câu dưới đây **vẫn được giữ** vì đáp án trong pack là đáp án giải độc lập, không phải nút radio:
`#7e79ae`, `#9bd76b`, `#9c274`, `#6d919b`, `#2402d4`, `#851ad2`, `#102ffa`, `#adf0e0`.
Nếu ai đó coi nút radio là khoá thì đây là danh sách cần xem lại.

## (c) Không đọc được / không tái tạo được

Không có. Toàn bộ trang 1–15 có text layer; các trang 16–34 là ảnh chụp nhưng đọc được ở 100 dpi
(đã `read` trực tiếp từng trang cần dùng).

## (d) Câu bị loại vì đề khiếm khuyết

| mã | trang | lý do loại |
|---|---|---|
| `#a229d1` | 2 | `x(n)=(4/3)^n u(n)` với `|a|=4/3>1` nên DTFT **không tồn tại**; phương án A in công thức `1/(1-4e^{-jω}/3)` (chỉ đúng hình thức) còn D ghi `∞`. Không có phương án nào đúng theo nghĩa chặt. |
| `#e4ce95` | 13 | `x=sin(2π500t)`, `Fs=400` ⇒ dãy `sin(πn/2)`, nhưng cả 3 phương án đều là `cos(...)`; không phương án nào khớp. |
| `#aed4df` | 5 | Hai phương án B `y(n)=x(n+1)` và C `x(n)=y(n-1)` **tương đương đại số**, tức đề có 2 đáp án đúng. |
| `#2402d4` | 20 | `h=3δ(n)-2δ(n-1)`, `x=rect₃` cho `3δ(n)+δ(n-1)+δ(n-2)-2δ(n-3)`, không có trong 4 phương án. |
| `#98f714` | 20 | Ảnh chụp bị cắt mất phần đầu câu và phương án đầu; không tái tạo trung thực được. |

## Loại vì ngoài phạm vi Bài 1–16 (bộ lọc số, Chương 3)

Kíp 1: `#5d6d0f`, `#8e3bc6`, `#0f25d9`, `#b012bc`, `#32579f`, `#f28e04`, `#db53d9`, `#2e5535`,
`#d3`, `#d3ac1f`, `#ab0795`, `#cd8185` (12 câu).
Kíp 2: `#851ad2`, `#750b59`, `#e5e136`, `#5ad3fe`, `#102ffa`, `#c3c3d80`, `#f4e654`, `#aa3027`
(8 câu). Tổng 20 câu.

## Câu trùng giữa Kíp 1 và Kíp 2 (giữ 1 bản, đã gộp)

Kíp 2 lặp lại Kíp 1 với mã khác: `#6d919b`≈`#9c274`, `#69811f`≈`#63e`, `#f49e83`≈`#6cc6a1`,
`#750b59`≈`#32579f`, `#851ad2`≈`#0f25d9`, `#5ad3fe`≈`#d3`, `#abb5e6`≈`#a229d1`,
`#98f714`≈`#0ee605`, `#2402d4`≈`#0ba44e`, `#879337`≈`#3ca749`, `#ae2143`≈`#dc45c6`,
`#a1acf3`≈`#ea284a`, `#a5e5f5`≈`#adcbfa`, `#aa3027`≈`#ab0795`, `#c3c3d80`≈`#d3ac1f`.
Chỉ `#298e35` (Kíp 2, `(3/4)^n u(n)`) là câu **mới** trong phạm vi và được giữ (q031).

## Media audit

Nguồn chỉ có 4 câu trong phạm vi kèm hình: `#aed4df` (loại), `#c93d39` (1 hình),
`#9c274` (1 hình), `#dcd0` (2 hình). Vì vậy pack có 4 hình / 3 câu (≈10%), **không đạt**
mục tiêu ≥25% và ≥8 hình của `authoring-contract.md` §5. Không thêm hình nào được vẽ lại
vì sẽ là hình không có trong nguồn.

- `public/images/xlth/xltth-kip1-q016-signal.png` — trang 8, hình câu `#c93d39`.
- `public/images/xlth/xltth-kip1-q020-sine.png` — trang 10, hình câu `#9c274`.
- `public/images/xlth/xltth-kip1-q021-xn.png`, `...-q021-yn.png` — trang 11, hai hình câu `#dcd0`.

Đã kiểm: 4 file tồn tại trên đĩa, PNG 700×525, `alt` có ở cả 4 media object.

## Nguồn không dùng được (đề tự luận)

Đề tự luận: `Xử lý tín hiệu - cuối kì 20202.pdf` (1 trang), `- cuối kì 20211.pdf` (8 trang),
`- cuối kì 20221.pdf` (2 trang), `- giữa kì 20211.pdf` (10 trang).

Đề trắc nghiệm dạng ảnh chụp, **không có khoá đáp án**: `- cuối kì 20231.pdf` (68 trang,
~3 câu/trang) và `- cuối kì 20241.pdf` (26 trang). Hai file này chưa được transcribe trong pack
này: khối lượng lớn (ước tính hàng trăm câu), phải đọc từng ảnh, và phần đã khảo sát
(tr. 3 và tr. 10 của `20231`) cho thấy có lẫn cả câu Chương 1 và câu bộ lọc số. Nếu muốn phủ
hết, nên làm thành pack riêng và vẫn sẽ vướng cùng vấn đề thiếu khoá đáp án.

---

# Pack 2 — `xlth_trac_nghiem_cuoi_ki_20231.json` (11 câu)

Nguồn: `Xử lý tín hiệu - cuối kì 20231.pdf` (FinalExam-2023.1, 60 câu, 3 câu/trang).
Đề **không có khoá đáp án** và **không có lựa chọn nào được chọn** trong các ảnh chụp sạch
(khác với file quá trình: không có cả nút radio xanh). Toàn bộ 11 đáp án được giải độc lập.

## Đã làm

- Đọc trang 1–10 (tương ứng câu 1–30/60) ở 100 dpi, transcribe nguyên văn.
- Thu được 11 câu **mới** trong phạm vi Bài 1–16 (không trùng pack 1):
  `#cfdc1e`, `#8806d2`, `#f08e5a`, `#92093c`, `#d44a7a`, `#48bcb3`, `#d90b25`, `#ffc532`,
  `#3e261a`, `#d0c504`, `#779`.

## Loại ở 10 trang đã đọc

- Ngoài phạm vi (Chương 3 – bộ lọc số, Bài 17+): `#72f6ec`, `#ba2ff5` (bộ lọc tương tự),
  `#1d7e41`, `#452558`, `#2da713`, `#c8ab91`, `#9b82bd`, `#7d496e`, `#ee7dbd`, `##7b02d5`, `#678fb4`.
- Trùng pack 1: `#dfab72` (≈ DFT đối xứng), `#4af629` (≈ q029), `#b16e07` (≈ q010),
  `#19da9c` (≈ q014), `#8e68a6` (≈ q008), `#34e7ae` (≈ q001), `#d6128e` (≈ q025).
- Đề khiếm khuyết: `#09ab9d` (`(3/2)^n u(n)`: hai phương án A và D là cùng một biểu thức
  $1/(1-1.5z^{-1})=z/(z-1.5)$ ⇒ 2 đáp án đúng), `#2ae1d2` (DFT của `{0,1,2,3}`: các phương án in
  trùng nhau, không phân biệt được), `#016f22` (công suất trung bình: ảnh chụp cắt mất phương án
  cuối), `#412fc` (sơ đồ khối bị cắt mất phần trên nên không đọc được hệ số).

## Chưa làm (cần một phiên riêng)

- Trang 11–20 = câu 31–60 của đề sạch.
- Trang 21–68 = **ảnh chụp lại màn hình bằng điện thoại** (lóa, nghiêng, có dấu X vẽ tay của sinh
  viên trên màn hình). Các trang này chứa mã câu khác với 20 trang đầu (ví dụ `#7d496e`,
  `#9b82bd`, `#a3020f`, `#592093`) nên là một lượt/đề khác, chưa được transcribe.

# Pack `xlth_trac_nghiem_cuoi_ki_20241` — KHÔNG tạo

Đã khảo sát trang 1–11 của `Xử lý tín hiệu - cuối kì 20241.pdf` (26 trang): **toàn bộ là câu trùng
với pack 1** (cùng một ngân hàng 45 câu, chỉ đổi mã và đảo thứ tự phương án), ví dụ
`#fc5330`≈`#6cc6a1`, `#16f97e`≈`#7e79ae`, `#22ef99`≈`#2ef990`, `#08ae5b`≈`#5e08ae`,
`#c968fd`≈`#aed4df` (câu đã loại), `#fa5569`≈`#adcbfa`, `#45e107`≈`#ea11ce`, `#77747c`≈`#7ca8e8`.
Trang 12–26 chưa khảo sát. Vì vậy không tạo pack riêng cho file này; nếu cần thì nên
gộp phần còn lại sau khi khảo sát hết.

## Bổ sung pack 2 (trang 11–13)

Thêm 4 câu: `#397c40` (cách đọc dãy có mũi tên gốc thời gian), `#9` (hệ 3 khối: nối tiếp + song song),
`#c21ae0` (biến đổi Z của `u(n)−u(n−N)`), `#11a8bd` (`|X(e^{jω})|` = phổ biên độ). Tổng pack 2 = 15 câu.

- `#c21ae0`: bốn phương án đọc không rõ ở 100 dpi nên đã crop lại vùng phương án ở 400 dpi để đọc chính xác
  (`(1+z^{−N})/(1+z^{−1})`, `(1−z^{−N})/(1−z^{−1})`, `(1+z^{N})/(1+z^{−1})`, `(1−z^{N})/(1+z^{−1})`).
- Loại tiếp ở trang 11–14: `#e2`, `#662cb1` (FIR, Chương 3), `#f44ae3` (ảnh mờ, không phân biệt được
  `1/(z−a)` với `z/(z−a)`), `#0e08f6`/sơ đồ khối trang 14 (ảnh cắt mất phần trên),
  `#c875f6` (trùng nội dung q015 của pack 1), `#317ff5` (FIR loại I/IV, Chương 3).
- **Còn lại chưa transcribe:** trang 14–20 (câu ~42–60) và trang 21–68 (ảnh chụp điện thoại).

---

# Pack 3 — `xlth_on_tap_50_cau_chuong_1_2.json` (50 câu SINH)

Đây là pack **câu sinh** (không trích nguyên văn đề), soạn theo đúng phong cách các đề đã khảo sát
(câu ngắn, 4 phương án, ưu tiên tính toán), giới hạn **Bài 1–16**:
41 câu `single_choice` + 9 câu `multiple_choice` (chọn nhiều đáp án).

Vì là câu sinh, pack **cố ý không tuân** `authoring-contract.md` §2 (không có marker đáp án trong nguồn)
và không có hình (nguồn không có hình tương ứng). Người duyệt cần quyết định có nhận pack sinh hay không;
hai pack trước (46 câu trích đề) vẫn giữ nguyên và không bị ảnh hưởng.

## Kiểm chứng đáp án (chạy bằng script, không phải suy đoán)

`scratch` không có trong repo nên kiểm tra được thực hiện bằng Python/NumPy:

| nội dung | phép kiểm | kết quả |
|---|---|---|
| tổng chập `{1,2}*{1,1,1}` | `conv` | `[1,3,3,2]` |
| `{1,−1}*{1,1}` | `conv` | `[1,0,−1]` |
| song song `h1+h2` | cộng mẫu | `[2,0]` |
| hệ 3 khối | `0.5×1.5`, `0.5×2+1×1.5`, `1×2` | `0.75, 2.5, 2` |
| DFT `{1,1,1,1}`, N=4 | `np.fft.fft` | `[4,0,0,0]` |
| năng lượng `δ(n)+2δ(n−1)` | `1²+2²` | 5 |
| công suất `3e^{jπn/4}` | `|A|²` | 9 |
| chu kỳ `cos(0.2πn)` | `2π/ω0` | 10 |
| `cos(200πt)`, Fs=500 | `ω=2πF/Fs` | `0.4π` |
| `cos(100πt)`, Fs=250 | `N=2π/ω0` | 5 |
| Nyquist `2cos(40πt)+sin(120πt)` | `2Fmax` | 120 Hz |
| trùm phổ 30 Hz, Fs=100 | so dãy mẫu 70 Hz vs 30 Hz | trùng khớp |
| `cos(0.6πn)`, Fs=200 | `F=ω0Fs/2π` | 60 Hz |
| `Z{a^n u(n)}` | so tổng với `z/(z−a)` tại z=2.3 | khớp |
| `Z{n a^n u(n)}` | so tổng với `0.5z^{-1}/(1−0.5z^{-1})²` tại z=1.7; 2.3; 3.1 | khớp |
| điều kiện ổn định bậc 2 | `|a2|<1`, `a1<1+a2`, `a1>−1−a2` | đúng |
| mũi tên tại 3.5 trong `{5,3.5,4,2,2}` | chỉ số | `x(1)=4` |

Các câu lý thuyết (nhân quả, ổn định, ROC, tính chất Z/DFT, đáp ứng tần số, chuỗi Fourier) được đối chiếu
với trang slide ghi trong mục "Nguồn" của từng câu.

## Đã dedupe

Không dùng lại nguyên văn câu nào của pack 1/pack 2. Các câu cùng chủ đề nhưng khác tham số hoặc khác dạng
(ví dụ "Z của $2^nu(n)$" thay cho "$a^nu(n)$"; câu chọn nhiều đáp án về ổn định) được giữ vì không trùng nội dung.
