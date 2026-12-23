---
name: ve-ky-thuat-co-khi
description: Vẽ kỹ thuật CƠ KHÍ / THIẾT BỊ trong AutoCAD theo TCVN–ISO và quy định bản vẽ (Phần 5) của Khoa Khoa học ứng dụng – ĐH TN&MT TP.HCM. Dùng khi vẽ chi tiết máy, bản vẽ lắp, bản vẽ thiết bị hóa chất (tháp, bồn, thiết bị trao đổi nhiệt), thiết bị nhiệt và xử lý khí thải (lò hơi, cyclone/multicyclone, lọc bụi túi vải, tháp hấp thụ/tháp rửa khí, quạt hút ly tâm), sơ đồ công nghệ, hoặc khi cần nét vẽ, màu/layer, bề dày nét, chiều dài nét gạch, cỡ chữ, ghi kích thước, dung sai, nhám, ký hiệu hàn, khung tên A3/A1. KHÔNG dùng cho bản vẽ kiến trúc/xây dựng.
---

# Vẽ kỹ thuật cơ khí bằng AutoCAD (TCVN / ISO + quy định của Khoa)

Skill này điều khiển AutoCAD qua MCP server `autocad` (best-cad-mcp). Phạm vi: **chỉ vẽ kỹ thuật cơ khí và thiết bị**, không vẽ kiến trúc.

## Tài liệu tham chiếu (đọc khi cần)

| File | Khi nào đọc |
|---|---|
| [references/quy-dinh-khoa.md](references/quy-dinh-khoa.md) | **Luôn đọc trước** khi làm bản vẽ đồ án: khổ giấy, số bản vẽ, khung tên 160×56, font |
| [references/net-ve.md](references/net-ve.md) | Loại nét, bề dày, chiều dài nét gạch/khe, công dụng từng nét, nhóm nét theo khổ giấy |
| [references/hinh-bieu-dien.md](references/hinh-bieu-dien.md) | Hình chiếu, hình cắt, mặt cắt, ký hiệu vật liệu, tỉ lệ, quy ước vẽ ren, bánh răng, ổ lăn, lò xo |
| [references/kich-thuoc-dung-sai-nham.md](references/kich-thuoc-dung-sai-nham.md) | Ghi kích thước, kiểu dim, dung sai lắp ghép, dung sai hình học (GD&T), độ nhám |
| [references/thiet-bi-han-so-do.md](references/thiet-bi-han-so-do.md) | Ký hiệu hàn, bản vẽ thiết bị hóa chất, bảng ống nối, sơ đồ công nghệ (ISO 10628) |
| [references/thiet-bi-nhiet-xu-ly-khi.md](references/thiet-bi-nhiet-xu-ly-khi.md) | Lò hơi, trao đổi nhiệt ống chùm (TEMA, chân yên ngựa), cyclone (tỉ lệ Stairmand/Lapple), multicyclone, lọc túi vải, tháp hấp thụ, quạt ly tâm (AMCA), bản vẽ hệ thống xử lý khí; quy ước học từ bản vẽ chế tạo thật |
| [references/so-do-tong-the.md](references/so-do-tong-the.md) | Vẽ thiết bị trên **sơ đồ công nghệ / sơ đồ tổng thể / P&ID**: ký hiệu theo nhóm ISO 10628-2, kiểu sơ đồ hình vẽ đơn giản, ô ký hiệu, bảng chú giải, block `VKT_SD_*` có sẵn |
| [references/loi-da-gap.md](references/loi-da-gap.md) | **Bắt buộc đọc và đối chiếu trước khi gửi bản vẽ chi tiết thiết bị**: các lỗi người dùng đã bắt (bám bản mẫu, ký hiệu cắt, 3 loại nét, chồng chữ, khung/chân/mối ghép, lỗi AutoCAD), **mục 8: chuyển sang A3, số chạm nét, mặt bích, không tự xóa kích thước có trong mẫu, kiểm tra giá trị kích thước, bẫy lưu bản chỉ đọc, thuyết minh tính toán** |
| [references/autocad-thuc-hanh.md](references/autocad-thuc-hanh.md) | Bảng layer/màu, biến hệ thống, in PDF, công cụ MCP tương ứng, lỗi thường gặp |

Script: [scripts/vkt_setup.lsp](scripts/vkt_setup.lsp) — `(vkt-setup N)` tạo layer, kiểu chữ, kiểu dim `TCVN`, block nhám `VKT_NHAM`; `(vkt-khung "A3" N)` vẽ khung + khung tên mẫu Khoa; `(vkt-nhom-net 0.7)` đổi nhóm nét cho A1; `(vkt-pdf "A3" N path)` in PDF chuẩn. Đã chạy thử trên AutoCAD 2025 (03/12/2026).
Script sơ đồ: [scripts/vkt_sodo.lsp](scripts/vkt_sodo.lsp) — nạp sau `vkt_setup.lsp`; `(vkt-sd-setup)` tạo layer `SD_*` và block thiết bị (lò hơi, cyclone, lọc túi, quạt, tháp hấp thụ, ống khói, trao đổi nhiệt, bơm, bồn, van, mũi tên, ô ký hiệu); `vkt-sd-tb`, `vkt-sd-ong`, `vkt-sd-tag`, `vkt-sd-ghi`. Block kiểu **mẫu giảng viên** `VKT_GV_*` (bắt buộc dùng cho sơ đồ tổng thể), đường ống có cầu vượt `(x y "C")`, số vị trí `vkt-sd-sovt`, bảng kê `vkt-sd-bang` (3 hoặc 4 cột), dụng cụ đo `vkt-sd-do`, van `vkt-sd-van`, chữ có chỉ số dưới `vkt-sd-mt`/`vkt-sd-cs`. Khổ A1: `(vkt-vidu-sodo-A1)`. Ví dụ hoàn chỉnh theo mẫu GV: [scripts/vidu_sodo_xuly_khi.lsp](scripts/vidu_sodo_xuly_khi.lsp) `(vkt-vidu-sodo)` (đã in thử A3).

Ví dụ bản vẽ chi tiết thiết bị: [scripts/vidu_cyclone_lapple.lsp](scripts/vidu_cyclone_lapple.lsp) `(vkt-vidu-cyclone)`: cyclone Lapple D1250, A1, tỉ lệ 1:25, gồm hình chiếu đứng, mặt cắt A-A, hình chiếu bằng, các chi tiết 1:10 / 1:5 / 1:2 và bảng kê. Không có bảng đặc tính kỹ thuật, yêu cầu kỹ thuật hay ghi chú, theo yêu cầu của người dùng. Khung đỡ, ký hiệu cắt (`cy-kh-cat`), đường tâm (`cy-net-tam-mau`) và nét cắt lìa vẽ theo bản mẫu. Mỗi hình có gốc và tỉ lệ riêng qua `(cy-v px py f)`; `DIMLFAC = 1/f` nên số kích thước luôn là kích thước thật. Sửa file `scripts/src/*.src.lsp` (viết `\U+XXXX`), rồi đổi thành `\\U+XXXX` sang thư mục scripts.

Cả 2 ví dụ mặc định vẽ **khổ A3** (bản nộp: cyclone 1:40, lọc túi 1:50); đặt `(setq *cy-kho* "A2")` trước khi gọi để vẽ bản A2 cũ. Xem loi-da-gap.md mục 8.

Công cụ kiểm tra: [scripts/kiemtra/](scripts/kiemtra/) — `chk.py` (tìm chữ/số chạm nét trong PDF, phải ra `tong 0`), `z.py` (cắt vùng PDF theo mm giấy để phóng to), `dumpdim.lsp` + `lsdim.py` (xuất và đối chiếu giá trị mọi kích thước), `par.py` (kiểm tra ngoặc file LISP), `dec.py` (đọc chữ `\U+` trong file nguồn), `dimchong.lsp` + `dimchong.py` (tìm kích thước chồng/trùng nhau và chữ số kích thước đè nhau, phải ra `tong 0`; xem loi-da-gap.md mục 8.9), `acad_an_toan.py` (`trang_thai` / `cho` / `khoi_dong` / `crash`: khởi động, chờ AutoCAD rảnh ổn định, đọc nhật ký sập; mục 9).

Ví dụ thứ hai: [scripts/vidu_loctuivai.lsp](scripts/vidu_loctuivai.lsp) `(vkt-vidu-loctui)`: thiết bị lọc túi vải (pulse-jet), Q = 7540 m³/h, 70 túi Ø250 × 2500, A1, hình chính 1:40. Gồm mặt cắt A-A, B-B, mặt bằng, mặt cắt C-C, chi tiết ống phun khí (1:25), túi vải (1:15), ống dẫn khí vào/ra (1:10). Kiểu trình bày theo bản mẫu đồ án lọc túi: kích thước đầu gạch xiên, không có bảng kê. Phải nạp sau `vidu_cyclone_lapple.lsp` vì dùng lại các hàm `cy-*`.

**Sơ đồ tổng thể / sơ đồ công nghệ phải vẽ theo kiểu mẫu GV** (mục ★ đầu file references/so-do-tong-the.md): thiết bị vẽ hình đơn giản nhìn ra thiết bị thật, dòng trái → phải, gấp góc vuông, khí nét đậm, nước/dung dịch nét mảnh, nhảy cầu chỗ giao nhau. Không dùng ký hiệu ISO trừu tượng thay cho mẫu này.

## Quy trình bắt buộc

1. **Kiểm tra môi trường**: `check_runtime_environment(check_autocad=True)`. AutoCAD phải đang mở. Mở/chờ AutoCAD bằng `.venv/Scripts/python.exe -I scripts/kiemtra/acad_an_toan.py khoi_dong <file.dwg>` (hoặc `cho` nếu đang chạy). **Chống sập AutoCAD: theo đúng 6 quy tắc ở loi-da-gap.md mục 9** (chạy `cho` sau mỗi lần mở/lưu/đóng file; không `vla-open`/`vla-saveas`/`vla-close` trong LISP).
2. **Chốt đầu vào với người dùng** (nếu chưa rõ): loại bản vẽ (chi tiết / lắp / thiết bị / sơ đồ công nghệ), khổ giấy (A3 nộp kèm thuyết minh, A1 khi báo cáo), tỉ lệ, kích thước thật của vật thể, vật liệu, thông tin khung tên (đề tài, tên bản vẽ, SVTH, GVHD, số bản vẽ).
3. **Chọn tỉ lệ** theo dãy chuẩn (1:1, 1:2, 1:5, 1:10, 1:20, 1:50…; 2:1, 5:1, 10:1) sao cho các hình chiếu + kích thước chiếm khoảng 60–75 % vùng vẽ, chừa chỗ cho khung tên, bảng kê, yêu cầu kỹ thuật.
4. **Thiết lập bản vẽ** (một lần cho mỗi file) bằng `send_command`:
   ```
   (load "C:/Users/Windows/Desktop/AutoCAD/.claude/skills/ve-ky-thuat-co-khi/scripts/vkt_setup.lsp")
   (vkt-setup N)            ; N = mẫu số tỉ lệ, ví dụ 1 cho 1:1, 10 cho 1:10, 0.5 cho 2:1
   (vkt-khung "A3" N)       ; vẽ khung + khung tên tại gốc 0,0 (model space, phóng theo N)
   ```
   Sau đó điền khung tên bằng `replace_text` / `set_text_properties` (các ô đang chứa chữ mẫu).
5. **Vẽ theo thứ tự**: đường tâm/trục (layer `TAM`) → đường bao thấy (`DUONG_BAO`) → cạnh khuất (`KHUAT`) → hình cắt + mặt cắt (`MAT_CAT`) → kích thước (`KICH_THUOC`) → dung sai, nhám, ký hiệu → chú thích vị trí, bảng kê, yêu cầu kỹ thuật (`CHU`).
   - Vẽ hình học **đúng kích thước thật (1:1 trong model)**; tỉ lệ thể hiện bằng việc phóng khung và `DIMSCALE`/`LTSCALE` (do `vkt-setup` đặt).
   - Mỗi đối tượng đặt đúng layer; màu, linetype, lineweight để **ByLayer**.
   - Dùng công cụ chuyên dụng của MCP (draw_circle, add_linear_dimension, add_hatch, draw_tolerance, insert_block…) trước; `send_command` chỉ cho việc MCP không có.
6. **Kiểm tra** (bắt buộc trước khi báo xong): `render_drawing_view` hoặc `export_view_image` để xem hình. Với bản vẽ chi tiết, render **PDF** bằng PyMuPDF thành từng vùng ở 130–200 dpi và so với bản mẫu. Đối chiếu **checklist** dưới đây và references/loi-da-gap.md; sửa tối đa 2 vòng. Chạy `python -I -X utf8 scripts/kiemtra/chk.py ban_ve.pdf 0` cho tới khi `tong 0`, và chạy `DIMCHONG` + `dimchong.py` (loi-da-gap.md mục 8.9) cho tới khi `tong 0`; khi được yêu cầu kiểm tra số đo thì làm theo loi-da-gap.md mục 8.5.
7. **Lưu & xuất**: in PDF trước, lưu .dwg sau cùng. **Không dùng `vla-saveas`** (gọi qua COM): AutoCAD 2025 sập ngay sau khi ghi file và hiện bảng lỗi "cer_dialog.exe is missing". Lưu bằng lệnh trên dòng lệnh (đã kiểm chứng không sập):
   `(progn (setvar "FILEDIA" 0) (command "_.SAVEAS" "" "C:/duong/dan/ban_ve.dwg" "_Y") (setvar "FILEDIA" 1))`. Nếu bản vẽ đã có tên thì gửi `_.QSAVE`. Xem loi-da-gap.md mục 6. In PDF bằng `send_command`:
   `(vkt-pdf "A3" N "C:/duong/dan/ban_ve.pdf") ` → đúng khổ ISO full bleed, tỉ lệ 1:N, `monochrome.ctb`, có lineweight.
   **Không dùng `export_pdf` của MCP**: nó bỏ qua tên khổ giấy và xuất ra khổ Letter (đã kiểm chứng). Kiểm tra PDF bằng cách đọc kích thước trang (phải 420×297 mm với A3). **Sau khi lưu phải kiểm tra giờ sửa của file DWG**: nếu file đã được mở bằng `open_drawing` hai lần, AutoCAD mở bản chỉ đọc và `QSAVE` thất bại mà không báo (loi-da-gap.md mục 8.6).
   Ảnh `render_drawing_view` xuất qua WMF nên chữ tiếng Việt hiện "?". Đó là lỗi của ảnh xem trước, không phải của bản vẽ; muốn kiểm tra chữ thì xem PDF.

## Checklist bản vẽ đạt chuẩn

- [ ] Khổ giấy ngang, khung nét đậm cách mép trái 25 mm, các mép khác 5 mm; khung tên 160×56 ở góc phải dưới, đúng mẫu Khoa.
- [ ] Nhóm nét đúng: đậm 0,5 / mảnh 0,25 (A3); 0,7 / 0,35 (A1). Tỉ lệ đậm : mảnh = 2 : 1.
- [ ] Đường tâm vượt ra ngoài đường bao 2–5 mm, giao nhau tại nét gạch; vòng tròn nhỏ (Ø < 12 mm trên giấy) dùng nét liền mảnh làm tâm.
- [ ] Kích thước: chữ số 3,5 mm (A3) / 5 mm (A1), không trùng nét, không ghi lặp, đường kích thước cách đường bao ≥ 10 mm và cách nhau ≥ 7 mm; có Ø, R, M, kích thước bao.
- [ ] Mặt cắt gạch nghiêng 45° nét mảnh, cùng chi tiết cùng hướng và khoảng cách trên mọi hình cắt; chi tiết kề nhau gạch ngược hướng.
- [ ] Hình cắt có ký hiệu mặt phẳng cắt và tên `A-A`. Nếu có bản mẫu thì dùng ký hiệu của mẫu (tam giác tô đen cộng vòng tròn có chữ, vết cắt nét mảnh); nếu không thì theo ISO (nét cắt đậm, mũi tên, chữ hoa).
- [ ] Đã đối chiếu toàn bộ references/loi-da-gap.md: không chồng chữ hay kích thước, nét tâm và nét cắt lìa giống mẫu, không thêm bảng hay ghi chú ngoài mẫu, khung đỡ và mối ghép hợp lý, đã render PDF từng vùng để kiểm tra.
- [ ] Bề mặt gia công có ký hiệu nhám; mặt lắp ghép có dung sai; có yêu cầu kỹ thuật nếu cần.
- [ ] Bản vẽ lắp: chú thích vị trí (số 5–7 mm, xếp thẳng hàng), bảng kê đặt ngay trên khung tên, khớp số vị trí.
- [ ] Chữ tiếng Việt hiển thị đúng (font Arial), không có chữ "?".
- [ ] Không còn đối tượng ở layer `0` / `DUONG_PHU` sẽ in ra.
- [ ] Bản vẽ thiết bị (tháp, cyclone, lọc túi, lò hơi, trao đổi nhiệt, quạt): đạt thêm checklist mục 10 trong references/thiet-bi-nhiet-xu-ly-khi.md.

## Nguyên tắc làm việc

- Ưu tiên quy định của Khoa (references/quy-dinh-khoa.md) > TCVN > ISO > thói quen thường dùng. Chỗ nào chỉ là **thói quen/đề xuất** (vd. màu layer, bảng kê) thì đã ghi rõ trong tài liệu; không trình bày như tiêu chuẩn bắt buộc.
- Không tự bịa số liệu kỹ thuật (dung sai, vật liệu, DN/PN…) — hỏi người dùng hoặc ghi chú là giá trị giả định.
- Trước thao tác phá hủy (xóa nhiều đối tượng, purge, ghi đè file) phải xác nhận.
- Sau mỗi giai đoạn sửa đổi: quét lại (scan) rồi mới tin handle cũ.
