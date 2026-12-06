# Kịch bản giảng dạy · Lập trình web · Buổi 3

## Tổng quan buổi học

Buổi 3 nối trực tiếp từ Buổi 2 (*"Máy chủ XAMPP và Ngrok đã chạy, nhưng trang web vẫn đang tĩnh"*) để trang bị "não bộ" xử lý logic cho website: ngôn ngữ **PHP (Phần 1)**. Trọng tâm của buổi học là biến, hằng, 8 kiểu dữ liệu, chuỗi nháy đơn/nháy kép, hệ thống toán tử (cùng các bẫy độ ưu tiên kinh điển) và cấu trúc rẽ nhánh `if/elseif`, `switch...case`.

Buổi học áp dụng công thức **30% Đề cương (Cú pháp PHP, Biến/Hằng, 8 kiểu dữ liệu, Bảng toán tử & Điều kiện) + 70% Thực chiến (Đấu trường Trace Code bằng tay, Audit code AI tính sai hoá đơn TMĐT, và Code-along bộ máy tính hoá đơn `hubshop`)**. Lời giảng chi tiết từng nhịp nằm sẵn trong deck (phím P); tài liệu này bổ sung phân bổ thời gian, cách điều phối lớp đông, đáp án gợi ý và lưu ý phòng máy.

**Mục tiêu.** Cuối buổi, mỗi sinh viên:

1. Viết đúng cú pháp nhúng PHP (`<?php ... ?>`, `<?= ... ?>`), câu lệnh xuất `echo` / `print`, và 3 cách viết chú thích (`//`, `#`, `/* */`).
2. Áp dụng chính xác quy tắc đặt tên biến (`$`), phân biệt biến với hằng (`define()` vs `const`), và sử dụng `var_dump()` để kiểm tra 8 kiểu dữ liệu.
3. Giải thích được sự khác nhau giữa chuỗi nháy đơn `' '` và nháy kép `" "`, xử lý triệt để lỗi nháy lồng nhau trong `echo`.
4. Tính toán chính xác bằng tay các biểu thức có tiền tố/hậu tố (`++$x`, `$x++`), so sánh lỏng vs đồng nhất (`==` vs `===`), bẫy độ ưu tiên (`$kq = $x and $y`), và toán tử 3 ngôi (`?:`).
5. Dùng `if...elseif...else` và `switch...case` (tránh lỗi quên `break` và lỗi thứ tự điều kiện) để xây dựng logic tính hoá đơn tự động cho `hubshop`.

| Bối cảnh lớp | Chi tiết |
| --- | --- |
| Đối tượng | Sinh viên chuyên ngành Thương mại điện tử, Trường ĐH Ngân hàng TP.HCM |
| Trọng số thi cử | Chương 3 chiếm **12/40 câu** đề thi cuối kỳ; riêng Buổi 3 có **64 câu** trong Ngân hàng câu hỏi LMS |
| Sĩ số | Trên 70: thảo luận cặp đôi/nhóm 3-4 bạn, thi đoán kết quả trace code trên giấy/nháp trước khi chạy máy |
| Thời lượng | 5 tiết (225 phút, chia 2 nửa với 1 lần giải lao 10 phút) |

**Chuẩn bị trước giờ**

- [ ] Mở `lap-trinh-web-buoi-3-motion.html` bằng Chrome hoặc Edge; nhấn **F** toàn màn hình, **P** để mở cửa sổ người giảng.
- [ ] Bật sẵn **XAMPP (Apache)** trên máy giảng viên, chuẩn bị sẵn thư mục `C:\xampp\htdocs\hubshop` để demo live-coding.
- [ ] Nhắc sinh viên chuẩn bị giấy nháp/bút để tham gia phần **Đấu trường Trace Code bằng tay** (không gõ máy trước).

Điều khiển deck: `→` hoặc `Space` sang câu tiếp, `←` lùi, `P` cửa sổ người giảng, `F` toàn màn hình, `E` tự sửa vị trí và chữ, `C` bật/tắt phụ đề. Đồng hồ trên slide: bấm để chạy hoặc dừng, giữ 1 giây để đặt lại.

## Tiến trình theo phút

| Phút | Phần | Slide | Nội dung | Sinh viên làm gì |
| --- | --- | --- | --- | --- |
| 0–15 | 0 · Khởi động | 1–4 | Bìa, Nối từ Buổi 2 (Web đang "câm"), Tầm quan trọng Chương 3 (12/40 câu thi), 3 câu hỏi nguyên bản | Nghe, đối chiếu mục tiêu đề thi và tình huống giá tĩnh trên `hubshop` |
| 15–65 | 1 · Cú pháp, Biến, Hằng & Kiểu dữ liệu (Đề cương) | 5–11 | Cú pháp nhúng PHP, Biến (`$`) & Thử thách đặt tên, Hằng (`define` vs `const`), 8 kiểu dữ liệu & `var_dump`, Nháy đơn vs Nháy kép & Lỗi nháy lồng nhau | Giơ tay chọn tên biến hợp lệ; tìm 3 cách sửa lỗi `echo "<img ...>"` |
| 65–115 | 2 · Toán tử & Đấu trường Trace Code | 12–18 | 7 nhóm toán tử & Bảng độ ưu tiên, Bẫy `==` vs `===`, Tiền tố/Hậu tố `++$x`/`$x++`, Bẫy `$kq = $x and $y` & `?:`, Đấu trường Trace Code 3 câu + Chữa | Tính bằng tay trên giấy trong 8 phút (không chạy XAMPP trước), đối chiếu đáp án |
| 115–125 | Giải lao | 19 | Đồng hồ 10 phút | Nghỉ giữa giờ, khởi động sẵn Apache trên XAMPP |
| 125–175 | 3 · Rẽ nhánh & Audit Code AI | 20–24 | `if / elseif / else` (thứ tự từ trên xuống), `switch...case` & bẫy quên `break`, Thử thách Audit Code AI tính hoá đơn sai + Chữa | Thảo luận nhóm 3-4 bạn tìm 3 lỗi logic chết người trong code AI viết cho `hubshop` |
| 175–210 | 4 · Thực hành Lab 3 mức | 25–26 | Live-coding & Lab 3 mức: Cơ bản (Max 3 số, Ngày tháng), Nâng cao (Đổi tiền mệnh giá), Thử thách (Hoá đơn `hubshop` HTML) | Code trực tiếp trên máy trong `htdocs\hubshop`, chạy kiểm thử với nhiều bộ dữ liệu |
| 210–225 | 5 · Tổng kết & Cầu nối | 27–28 | Cầu nối sang Buổi 4 (1.000 sản phẩm không thể tạo 1.000 biến), Bài về nhà & Quiz 64 câu trên LMS | Ghi nhận bài tập về nhà và chuẩn bị cho bài Vòng lặp & Mảng |

---

## Phần 0 · Khởi động & Tình huống mở màn (phút 0–15, slide 1–4)

- **Slide 1 · Bìa:** Giới thiệu tổng quan Buổi 3: kết thúc giai đoạn "dựng khung và bật server", hôm nay cấp "não bộ" cho website bằng PHP.
- **Slide 2 · Tình huống mở màn:** Buổi 2 `hubshop` đã chạy trên XAMPP và Ngrok, nhưng giá áo `159.000đ` đang nằm chết cứng trong HTML. Khách mua 5 cái muốn giảm 5%, mua từ 1 triệu muốn giảm 10%, đơn trên 700k miễn phí ship thì HTML bó tay.
- **Slide 3 · Trọng số đề thi & Thoả thuận 30/70:** Nhắc sinh viên Chương 3 chiếm **12/40 câu** đề thi cuối kỳ, riêng Buổi 3 có **64 câu** Quiz trên LMS. Học kỹ nền tảng hôm nay là nắm chắc điểm thi lẫn năng lực kiểm toán code AI.
- **Slide 4 · Ba bài toán nguyên bản:** (1) Lưu và phân biệt dữ liệu đúng kiểu, (2) Tính toán biểu thức không sập bẫy độ ưu tiên, (3) Rẽ nhánh điều kiện để tự động hoá quy tắc bán hàng.

## Phần 1 · 30% Đề cương: Cú pháp, Biến, Hằng & Kiểu dữ liệu (phút 15–65, slide 5–11)

- **Slide 5 · Cú pháp nhúng PHP:** Nhấn mạnh 5 điểm nhớ: cặp thẻ `<?php ... ?>` (và thẻ rút gọn `<?= $x ?>`), dấu `;` cuối lệnh, phát triển từ **Perl và C**, `echo` / `print`, và 3 kiểu chú thích `//`, `#`, `/* */`.
- **Slide 6 · Biến (`$`) & Quy tắc đặt tên:** Cho cả lớp làm nhanh bài kiểm tra 4 tên biến (`$2name`, `$_tong`, `$Ho-Ten`, `$ten_sv`). Chốt: chỉ `$_tong` và `$ten_sv` hợp lệ; biến phân biệt hoa/thường (`$gia` khác `$Gia`).
- **Slide 7 · Hằng (`define()` vs `const`):** So sánh với biến (không có `$`, không đổi được giá trị). Lưu ý đi thi: `const` không đặt được trong `if`/vòng lặp; `define("TEN", "giá trị", true)` có thể tuỳ chọn không phân biệt hoa/thường.
- **Slide 8 · 8 kiểu dữ liệu & `var_dump()`:** Liệt kê đủ 8 kiểu (`String`, `Integer`, `Float`/`Double`, `Boolean`, `Array`, `Object`, `NULL`, `Resource`). Nhấn mạnh mẹo thi: PHP **không** có kiểu tên là `Single`. Dùng `var_dump($x)` để soi cả kiểu lẫn giá trị (đặc biệt khi `echo false` chỉ ra khoảng trắng).
- **Slide 9 · Chuỗi nháy đơn `' '` vs Nháy kép `" "`:** Nháy kép nội suy biến (`"Xin chào $name"` → `Xin chào HUB`); nháy đơn giữ nguyên văn (`'Xin chào $name'` → `Xin chào $name`).
- **Slide 10–11 · Lỗi nháy lồng nhau & 3 cách sửa:** Đưa câu lỗi `echo "<img src="logo.png">";` để sinh viên tự sửa theo 3 cách: đổi nháy ngoài sang `' '`, đổi nháy trong sang `' '`, hoặc dùng `\"`.

## Phần 2 · Toán tử & Đấu trường Trace Code (phút 65–115, slide 12–18)

- **Slide 12 · Bức tranh 7 nhóm toán tử & Bảng độ ưu tiên:** Giới thiệu nhanh 7 nhóm và thứ tự ưu tiên từ `**`, `++ --`, `!`, `* / %`, `+ - .`, so sánh, `&&`, `||`, `?:`, `=`, rồi mới tới `and / xor / or`.
- **Slide 13 · Bẫy 1: So sánh `==` vs `===`:** Giải thích `5 == "5"` là `true` (chỉ xét giá trị), nhưng `5 === "5"` là `false` (xét cả kiểu). Liên hệ TMĐT: kiểm tra mã giảm giá hoặc quyền admin mà dùng `==` rất dễ dính lỗi ép kiểu ngầm.
- **Slide 14 · Bẫy 2: Tiền tố `++$x` vs Hậu tố `$x++`:** Minh hoạ quy tắc "trước thì đổi trước rồi lấy, sau thì lấy trước rồi mới đổi".
- **Slide 15 · Bẫy 3: `=` mạnh hơn `and` & Toán tử 3 ngôi `?:`:** Phân tích `$kq = $x and $y;` thực chất là `($kq = $x) and $y`. Giới thiệu `?:` để viết gọn `if/else` gán giá trị.
- **Slide 16–18 · Đấu trường Trace Code bằng tay (10 phút làm + 5 phút chữa):**
  - Câu (a): `$a=4; $b=10; $c=15; $kq = ++$a + $c/$b;` -> `5 + 1.5 = 6.5`.
  - Câu (b): `$x=true; $y=false; $kq = $x and $y;` -> `true` (vì `=` ưu tiên hơn `and`).
  - Câu (c): `$a=4; $b=10; $c=15; $kq = ++$a * $b-- + $c / $a++ - --$b;` -> `5 * 10 + 15 / 5 - 8 = 45` (cuối cùng `$a=6, $b=8`).

## Giải lao 10 phút (phút 115–125, slide 19)

## Phần 3 · Rẽ nhánh & Audit Code AI (phút 125–175, slide 20–24)

- **Slide 20 · Cấu trúc `if / elseif / else`:** Nhấn mạnh nguyên tắc xét **lần lượt từ trên xuống**, gặp nhánh đúng đầu tiên là chạy rồi thoát luôn. Luôn viết cặp ngoặc nhọn `{ }`.
- **Slide 21 · Cấu trúc `switch...case` & Bẫy quên `break`:** Dùng khi so khớp nhiều giá trị rời rạc (ví dụ số ngày của tháng, chọn đơn vị vận chuyển). Nhấn mạnh: thiếu `break` sẽ bị "rơi xuống" (fall-through) chạy luôn case bên dưới.
- **Slide 22–24 · Thử thách Audit Code AI tính hoá đơn `hubshop` (10 phút thảo luận + 5 phút chốt):**
  - Đưa đoạn code PHP do AI sinh ra bị 3 lỗi logic:
    1. Đặt `if ($tong >= 500000)` lên trước `elseif ($tong >= 1000000)` -> đơn 2 triệu chỉ được giảm 5% thay vì 10%.
    2. Dùng nhầm phép gán `if ($vip = true)` thay vì `===` -> khách thường cũng thành VIP.
    3. Quên `break;` trong `switch ($ship)` -> chọn Giao Nhanh (30k) nhưng bị rơi xuống case Giao Hoả Tốc (50k).

## Phần 4 · Thực hành Lab 3 mức (phút 175–210, slide 25–26)

- Giảng viên live-coding nhanh khung `hoa-don.php` trong `htdocs\hubshop`, sau đó cho lớp làm Lab 3 mức:
  - **Mức Cơ bản:** Bài 3.8 (Tìm số lớn nhất trong 3 số) & Bài 3.9 (In số ngày của tháng bằng `switch...case`).
  - **Mức Nâng cao:** Bài 3.10 (Đổi số tiền `$so_tien` ra các tờ 50.000, 20.000, 10.000, 5.000, 1.000 bằng `intdiv()` và `%`).
  - **Mức Thử thách (Đồ án TMĐT):** Bài 3.11 (Hoá đơn `hubshop` tính thành tiền, giảm 5%/10%, freeship từ 700k, in bảng HTML).

## Phần 5 · Tổng kết & Cầu nối sang Buổi 4 (phút 210–225, slide 27–28)

- **Slide 27 · Cầu nối sang Buổi 4:** Hôm nay tính 1 đơn hàng, 1 sản phẩm dùng 1 biến `$gia`. Nếu tuần sau shop có 1.000 sản phẩm, chẳng lẽ khai báo `$gia1` đến `$gia1000`? Hẹn gặp ở Buổi 4: **Mảng & Vòng lặp**.
- **Slide 28 · Nhiệm vụ về nhà & LMS:** Đọc Ebook Chương 3 (phần 3.1–3.2.5a), làm trọn vẹn Quiz Buổi 3 (64 câu) trên LMS và hoàn thành Lab 3 mức.
