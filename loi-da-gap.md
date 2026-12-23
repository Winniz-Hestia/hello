# Lỗi đã gặp và việc cần kiểm tra (bản vẽ chi tiết thiết bị)

File này tổng hợp các lỗi mà người dùng đã chỉ ra khi làm bản vẽ cyclone Lapple D1250 (A1, 1:25, tháng 12/2026), cùng cách sửa đã dùng. Phải đối chiếu từng mục **trước khi gửi bản vẽ**. Code tham khảo nằm trong `scripts/src/vidu_cyclone_lapple.src.lsp`.

## 1. Bám theo bản mẫu của người dùng

Khi người dùng đưa bản mẫu (của giảng viên hoặc bài mẫu), **kiểu trình bày của mẫu được ưu tiên hơn thói quen ISO**. Trước khi vẽ, phóng to bản mẫu (PyMuPDF, dpi 400–900) và đo trực tiếp bằng `page.get_drawings()`: kích thước ký hiệu, chu kỳ nét, cách vẽ khung, chân, mối ghép.

| Lỗi đã gặp | Cách làm đúng |
|---|---|
| Tự thêm bảng "đặc tính kỹ thuật", "yêu cầu kỹ thuật", khối "ghi chú" | Không thêm nếu mẫu không có hoặc người dùng không yêu cầu. Chỉ giữ hình vẽ, kích thước, số vị trí và bảng kê. |
| Khung đỡ vẽ bằng nét hai chấm, chân chỉ là một nét que | Vẽ giống mẫu: hai chân có bề rộng (khoảng 100), có bản đế, có dầm trên đỡ thân và dầm giữa; dùng nét liền mảnh. |
| Thân thiết bị không có gì đỡ lên khung | Phải có mối ghép hợp lý: vành đỡ cộng gân tăng cứng gác lên dầm trên, và có hình chi tiết riêng cho mối ghép này. |
| Ký hiệu cắt kiểu ISO (nét đậm cộng mũi tên) | Vẽ đúng ký hiệu của mẫu (mục 2). |
| Nét tâm và nét cắt lìa khác mẫu | Theo mục 3. |

## 2. Ký hiệu mặt phẳng cắt kiểu bản mẫu (hàm `cy-kh-cat`)

Kích thước đo từ file mẫu, tính bằng mm trên giấy A1:

- **Vết cắt:** đoạn giữa là nét gạch chấm mảnh (layer `TAM`); ở mỗi đầu có một đoạn **nét liền mảnh** dài 14 mm nằm trên đường cắt.
- **Mũi tên:** tam giác vuông cân tô đen, cao 7 mm, cạnh đáy 14 mm và song song với vết cắt. Đỉnh tam giác chỉ hướng nhìn và cách vết cắt 1,5 mm.
- **Vòng tròn:** bán kính 4,5 mm, nét mảnh, tâm đặt giữa cạnh đáy tam giác. Chữ hoa cao 4,5 mm nằm trong vòng tròn. Phần tam giác nằm trong vòng tròn để trắng: biên hatch là polyline có một cung (bulge = 1).
- **Vị trí:** ký hiệu đặt bên cạnh đoạn nét liền ở đầu vết cắt, không đè lên đường bao hình. Tên hình cắt ghi "MẶT CẮT A-A".
- Kiểm tra hướng: người nhìn đứng phía đáy tam giác, nhìn về phía đỉnh. Phần nằm sau mặt cắt phải khớp với hình cắt đã vẽ (ví dụ cửa vào nằm bên trái).

## 3. Ba loại nét người dùng đã bắt lỗi

| Nét | Cách làm đúng (theo mẫu) | Trong script |
|---|---|---|
| **Đường tâm** | Gạch chấm mảnh **dày**: gạch khoảng 8,5 mm, khe 1,7 mm, chấm 1,7 mm (tỉ lệ 5:1:1:1). Kiểu `ACAD_ISO04W100` với `LTSCALE = 0,7N` cho gạch khoảng 17 mm, quá thưa. | `cy-net-tam-mau`: đặt layer `TAM` sang linetype `CENTER` và đặt linetype scale riêng cho từng đối tượng, `k = 8,5·N / (31,75·LTSCALE)`. Gọi một lần ở cuối chương trình. |
| **Nét cắt lìa** | Hình chữ Z: nét ngang, chéo xuống, thẳng đứng lên (trùng đường tâm), chéo xuống nối lại nét ngang. Nhô ra ngoài đường bao 2–4 mm. | Polyline `NET_MANH`, ví dụ `(-20 400) (0 375) (0 425) (20 400)` ở tỉ lệ 1:5. |
| **Vết mặt phẳng cắt** | Nét liền mảnh ở hai đầu, gạch chấm mảnh ở giữa (không dùng nét đậm). | `cy-kh-cat` cộng `(cy-l 0 -850 0 850 "TAM")`. |

Kiểm tra thêm:
- Đường tâm chỉ vượt đường bao 2–5 mm trên giấy.
- Vòng tâm lỗ nhỏ hơn 12 mm trên giấy thì dùng nét liền mảnh.
- Hai vòng tròn cách nhau dưới 0,7 mm trên giấy thì chỉ vẽ một vòng và ghi kích thước dạng "Ø630×2,5".

## 4. Chồng lấn chữ, kích thước, số vị trí

Lỗi này lặp lại nhiều vòng, nhất là ở hình chi tiết tỉ lệ lớn (1:2) trong vòng tròn chi tiết.

- Mỗi kích thước đặt **ở một phía riêng của vật thể** (trên, dưới, trái, phải). Không đặt đường kích thước đi xuyên qua bên trong chi tiết hay gân. Ví dụ chi tiết II: 125 ở dưới, 112 ở trên, 90 ở bên trái, 15 ở bên phải.
- Đường dẫn ghi chú và đường dẫn số vị trí **không được cắt đường gióng hay đường kích thước**. Kiểm tra bằng tọa độ: tại x của đường gióng, y của đường dẫn phải nằm ngoài đoạn gióng.
- Bóng số vị trí đặt ở vùng trống. Kiểm tra khoảng cách tới đường bao, đường kích thước và chữ: tối thiểu 3 mm trên giấy.
- Hai kích thước dài bắt đầu từ cùng một điểm (ví dụ 155 và 625): tách thành hai chuỗi, đặt ở hai khoảng cách khác nhau.
- Ghi chú không được vượt khung bản vẽ hoặc chạm khung tên, bảng kê.
- Hình chiếu bằng kiểu bản mẫu: ghi đường kính cho mọi vòng tròn chính (thân, vành đỡ, bích, ống trung tâm) bằng đường kích thước đi qua tâm. Mỗi đường một hướng, lệch nhau ít nhất 20°, tránh các góc 45° vì sẽ đi qua chân khung. Chữ đặt ngoài hình.
- Cùng một chi tiết phải **có cùng kích thước ở mọi hình**. Lỗi đã gặp: bích cửa vào vẽ rộng 440 ở hình chiếu đứng và hình chiếu bằng, trong khi hình chi tiết và bảng kê ghi 445.
- Kiểm tra tự động: mọi điểm đặt kích thước phải nằm trên một nét vẽ, sai số 0,3 mm giấy. Điểm tâm lỗ là ngoại lệ hợp lệ. Sau đó đọc `Measurement` của từng kích thước và so với số ghi.
- Các hình xếp **theo hàng, cách đều nhau**; tên hình và tỉ lệ cách hình ít nhất 8 mm và không chạm hình khác.

## 5. Quy ước vẽ thiết bị (đã sửa theo góp ý)

- Thành thép mỏng, bích, gioăng mỏng dưới khoảng 2 mm trên giấy khi bị cắt thì **tô đen**. Mặt cắt rộng hơn thì gạch `ANSI31`, scale khoảng 12.
- Bulông, đai ốc, gân tăng cứng khi cắt dọc thì **không gạch mặt cắt**.
- Chi tiết lân cận (bích đối diện, ống nối thiết bị kế bên) vẽ nét hai chấm mảnh, không ghi kích thước.
- Số liệu tự giả định (ví dụ gân δ = 8) phải nói rõ với người dùng là giả định.
- Kiểm tra lại phép tính thiết kế trước khi vẽ (Q, số cyclone, kích thước Lapple) và giữ các kích thước trên hình khớp với bảng kê.

## 6. Lỗi kỹ thuật AutoCAD / LISP

| Triệu chứng | Nguyên nhân / cách xử lý |
|---|---|
| `DIMDIAMETER` không chọn được đối tượng | Phải truyền `(list ename diem-tren-duong-tron)`, không truyền ename trần. |
| Kích thước ở hình chi tiết ra sai số | Mỗi hình có `f` riêng: đặt `DIMLFAC = 1/f` trước mỗi lệnh dim (`cy-dl` và `cy-dd` đã làm việc này). |
| AutoCAD tắt sau `vla-saveas` (lỗi "RPC failed"), hiện bảng "Autodesk CER - System Error: cer_dialog.exe is missing" | Nguyên nhân là lệnh lưu gọi qua COM. Bảng lỗi xuất hiện vì AutoCAD sập và gọi `senddmp.exe`, mà thư mục `AutoCAD 2025\CER` thiếu `cer_dialog.exe` (bộ cài thiếu thành phần báo lỗi; muốn khắc phục hẳn thì chạy Repair AutoCAD trong Control Panel). **Không dùng `vla-saveas`.** Lưu bằng `(progn (setvar "FILEDIA" 0) (command "_.SAVEAS" "" "đường/dẫn.dwg" "_Y") (setvar "FILEDIA" 1))` hoặc `_.QSAVE`; đã kiểm chứng ngày 5/12/2026 là không sập. Nếu vẫn sập: file thường đã được ghi; đóng `senddmp`, rồi khởi động lại AutoCAD bằng `Start-Process acad.exe /nologo` và chờ `GetActiveObject("AutoCAD.Application")`. |
| `ERASE ALL` rồi chạy lại script thì báo `"DIMBLK" ""` bị từ chối | Không đặt DIMBLK = `""` khi đang dùng `_OBLIQUE`; dùng `"."` (đã sửa trong `vkt-dimstyle`). |
| Lệnh `create_new_drawing` báo lỗi mở template | AutoCAD đang kẹt một lệnh (ví dụ PAN). Bấm Esc rồi thử lại, hoặc `ERASE ALL` để vẽ lại trên bản hiện tại. |
| Sửa file nguồn bằng chuỗi thay thế nhiều dòng làm hỏng dấu ngoặc | Sau mỗi lần sửa, kiểm tra cân bằng ngoặc (script Python đếm ngoặc, bỏ qua chuỗi và chú thích). Lệnh `load` lỗi thì cả `progn` dừng mà không báo gì: đặt `USERS1` = "x" trước khi chạy để phát hiện. |
| Thay chuỗi trong file nguồn không ăn | File src dùng xuống dòng LF; mẫu tìm kiếm có CRLF sẽ không khớp. |
| Chữ tiếng Việt lỗi | Sửa file `src/*.src.lsp` (viết `\U+XXXX`), rồi sinh file chạy bằng `.Replace('\U+','\\U+')`, ghi UTF-8 không BOM. |
| Sinh file chạy bằng Python qua heredoc của Git Bash: `\U+` không được nhân đôi, hoặc Python báo lỗi `unicodeescape` | Sinh file chạy bằng PowerShell `[IO.File]::ReadAllText(...).Replace('\U+','\\U+')` rồi ghi UTF-8 không BOM. Sau đó kiểm tra file chạy phải chứa `\\U+`. |
| `send_command` báo "Unable to connect" | AutoCAD đã tắt. Khởi động lại bằng `Start-Process acad.exe /nologo`, chờ `GetActiveObject`, rồi nạp lại `vkt_setup`, `vidu_cyclone_lapple` và script. |
| Python in tiếng Việt báo lỗi cp1252 | Chạy `python -I -X utf8 ...` (biến môi trường bị bỏ qua khi dùng `-I`). |
| `USERS1` rỗng sau khi chạy | Bình thường nếu hàm kết thúc bằng `(princ)`. Khi có lỗi, `vl-catch-all-apply` trả về chuỗi lỗi. |

## 7. Cách kiểm tra bắt buộc trước khi gửi

1. Mở PDF bằng PyMuPDF và render toàn trang (60 dpi) để xem bố cục và khoảng cách giữa các hình.
2. Render từng vùng ở 130–200 dpi (hình chính, các chi tiết, hình chiếu bằng, bảng kê). Xem từng vùng để tìm chữ chồng, đường dẫn cắt nhau, nét tâm và ký hiệu cắt.
3. Đặt ảnh crop của bản mẫu cạnh ảnh crop của bản vẽ cùng loại chi tiết để so nét và ký hiệu.
   - **Bắt buộc phóng to chi tiết nhỏ.** Bản mẫu render ở 1000–1100 dpi, bản vẽ của mình ở 450–600 dpi, mỗi crop chỉ khoảng 20–60 mm giấy. Ở 130–200 dpi không thấy các lỗi dưới đây.
   - Phải so từng vùng: đỉnh túi hoặc mặt sàng, ống vào và ra, đáy phễu hoặc vít tải, bình tích áp và giá đỡ, van, góc vỏ.
   - Lỗi người dùng bắt được khi phóng to (lọc túi vải, 12/2026):
     - Miệng phun là một nét đơn lơ lửng. Đúng ra phải là 2 nét chạm mặt sàng.
     - Venturi vẽ thẳng. Đúng ra là loa cong, có vành cổ túi rộng hơn túi nằm trên mặt sàng.
     - Thiếu nét khuất nan khung bên trong túi.
     - Ống vào và ra không thò vào trong vỏ. Mẫu cho thò 50 mm và ghi kích thước 50.
     - Trục vít vẽ một nét. Đúng ra là 2 nét, có gối đỡ.
     - Van trên mặt bằng thiếu dấu X; thiếu hộp che bình tích áp và tai góc.
   - Vòng sửa thứ hai, người dùng bắt tiếp:
     - **Túi vải phải vẽ đúng như mẫu.** Mẫu chỉ có 2 nét chấm dày (linetype `DOT`, chấm cách nhau khoảng 0,6 mm giấy), nối tiếp 2 cạnh cổ venturi và chạy tới tận đáy túi. Vòng đai vẽ nét đậm. Vành cổ là Ø254. Không tự thêm nét gạch hay nét ±115.
     - **Thiếu đường ngang nối phễu với thân** ở A-A và B-B. Mỗi chỗ nối đoạn thân (mặt bích) phải vẽ một nét liền chạy ngang hết chiều rộng thân.
     - **Số đo nằm sai vị trí.** Chữ nằm lơ lửng ngoài đoạn được đo, như 225 đầu chuỗi hay 300 của cửa thăm, khiến người đọc không biết chữ thuộc đoạn nào. Cách sửa: chữ vừa thì để trong đoạn (`TextMovement` 2); đoạn ngắn thì đưa chữ ra ngoài có đường dẫn (`TextMovement` 1), như 225 và 250 ở bản mẫu.
     - **Chi tiết ống dẫn khí vào/ra phải vẽ theo kiểu mẫu.**
       - Hình cạnh: vách thân là 1 nét, kèm 1 nửa cung tròn ở phía trong buồng. Ống thò vào trong 50 mm. Ống vào có bích bên trái, ống ra có bích bên phải.
       - Kích thước hình cạnh: 250, 15, 50 và Ø400 (chữ nằm trong ống).
       - Mặt bích: vẽ cả vòng Ø400 và Ø410 của ống. Ghi Ø đi qua tâm cho bích, vòng lỗ và 2 vòng ống.
       - Cung tròn là đường giới hạn mảnh vách quanh lỗ ống. Nếu ống nằm sát nóc hoặc sát mối ghép (như ống ra nằm sát nóc), vẽ cả nét nóc. Cung bị nét nóc cắt nên thành khoảng 3/4 vòng, và ghi kích thước từ mép ống tới nóc (mẫu ghi 95, bài này 195).
       - Lần đầu tôi vẽ cung bán kính 430 có tâm ở tâm ống. Người dùng chê "chưa hợp lí" vì vách quá to và lệch hẳn so với ống vào. Cách đúng:
         - Cung đi qua đầu nét nóc, cách vách 160 mm, và qua điểm cuối vách, cách mép ống 120 mm.
         - Tâm cung lệch theo phương đứng (tính trong hàm `tv-bich`).
         - Hai hình cùng tỉ lệ thì mảnh vách phải cùng cỡ. Người dùng bắt lỗi "cùng tỉ lệ mà cái lớn cái nhỏ" khi cung ống ra phình 380 còn ống vào chỉ 293. Cung ống ra phải phình đúng 293 vào trong buồng và vách dưới cũng dừng ở −293; chỉ phía trên dài hơn vì nóc thật nằm ở 400.
         - **Chỉ sửa đúng chi tiết người dùng nêu.** Tôi từng tự áp quy tắc này sang cả ống vào, và người dùng đã bắt lỗi. Ống vào giữ nửa cung tròn như mẫu (bán kính 293, kích thước 250 / 15 / 50 / Ø400).
       - Chi tiết phải khớp với hình chính: A-A có ống thò vào 50 thì chi tiết cũng phải có.
       - Số liệu được phép khác mẫu (ống, bích) phải lấy theo tính toán và tiêu chuẩn; khi người dùng hỏi thì nói rõ lý do.
     - **Lan can trên mái** phải là khung ống 2 nét theo mẫu, không vẽ thành các ô chữ nhật rời nhau như cửa sổ:
       - cột hai đầu và tay vịn trên vẽ 2 nét (ống 40);
       - cột giữa 2 nét;
       - thanh giữa vẽ 1 nét chạy suốt;
       - đường tâm không vẽ đè lên cột giữa.
   - Hai nét song song cách nhau dưới khoảng 1 mm trên giấy sẽ dính thành một vệt đen khi in. Khi đó tăng khoảng cách, ví dụ hộp che 2 nét lệch 45 ở tỉ lệ 1:40.
   - Kích thước nhỏ ở chỗ chật (50 cạnh 250, Ø400 trên đoạn ống 10 mm giấy): AutoCAD tự đẩy chữ ra ngoài và làm chữ đè nhau. Đặt chữ bằng tay: `TextMovement` = 2, rồi đặt `TextPosition` (hàm `tv-dlt`).
4. Kiểm tra kích thước trang PDF (A1 = 841 × 594 mm) và thời gian sửa của file PDF và DWG.
5. Ghi lại vào file này mỗi lỗi mới mà người dùng chỉ ra.

## 8. Chuyển bản vẽ sang khổ A3 để nộp (cyclone + lọc túi vải, 06–07/12/2026)

Người dùng nộp **khổ A3**. Yêu cầu: "sửa lại 2 bản vẽ chứ không phải vẽ lại từ đầu", rồi soát từng chi tiết nhỏ nhất. Các lỗi dưới đây được người dùng bắt qua nhiều vòng.

### 8.1. Cách chuyển khổ mà không phá bản cũ

- Dùng biến `*cy-kho*`: để `nil` thì vẽ A3 (mặc định); `"A2"` thì vẽ lại bản cũ. Mọi tọa độ, vị trí chữ, cỡ chữ khác nhau giữa 2 khổ đều viết dạng `(if (= *cy-kho* "A2") a b)`. File lọc túi có hàm gọn `(tv-k a b)`.
- **Chỉ đổi đúng chỗ người dùng nêu.** Bỏ hay thêm chi tiết chỉ cho A3; giữ nguyên nhánh A2.
- Tỉ lệ A3: cyclone 1:40 (ống trung tâm và cửa vào 1:20, ống xả bụi 1:15, chi tiết I 1:2,5, chi tiết II 1:4); lọc túi 1:50 (ống phun 1:40, túi và ống dẫn khí 1:25).

### 8.2. Cỡ chữ ở A3

| Lỗi đã gặp | Cách làm đúng |
|---|---|
| Chữ ghi chú (đường dẫn) còn to như bản A2, chiếm chỗ | Ghi chú, số kích thước ở A3 cao **2,5 mm** (`*cy-hg*` 2,5; `DIMTXT` 2,5; `DIMASZ` 1,5). |
| Chữ trong bảng kê chạm đường kẻ dòng | A3: dòng cao 5 mm, chữ 2,5 mm; dời chữ lên 0,35 mm để nằm giữa dòng (chân chữ tiếng Việt và dấu đều không chạm). |
| Đường dẫn ký hiệu chi tiết I, II đâm vào chữ | Rút ngắn đường dẫn, dừng trước chữ. |
| Chữ Ø trên hình chiếu bằng đè lên nét khung đỡ | Kéo chữ ra hẳn ngoài hình. |

### 8.3. Số chạm nét: phải kiểm tra bằng máy, không chỉ bằng mắt

Người dùng nhấn mạnh: "đặc biệt là bản túi vải, các chi tiết số bị dính vào đường kẻ". Mắt thường dễ bỏ sót, nên dùng **`scripts/kiemtra/chk.py`**:

```
python -I -X utf8 scripts/kiemtra/chk.py ban_ve.pdf 0
```

- Script lấy hộp mực của từng ký tự (PyMuPDF `rawdict`, có tính dấu tiếng Việt), rồi so với mọi đoạn nét trong PDF.
- Nó in ra `x= y= chữ  cham: <ký tự>` (tọa độ mm trên giấy) và dòng `tong N`. **Phải đạt `tong 0`**.
- Chữ xoay (ví dụ Ø1250 nằm nghiêng) có thể báo nhầm. Phóng to chỗ đó để xác nhận.
- Sau khi sửa một con số, chạy lại. Mỗi lần dời chữ có thể làm chạm chỗ khác. Ví dụ: kích thước 300 của cửa thăm phải sửa 3 lần (đường gióng chạm phễu, rồi chữ chạm đường kích thước, rồi chạm dấu gạch xiên).
- Cách sửa: đặt chữ bằng tay (`tv-dlt`, `TextMovement` 2 + `TextPosition`), hoặc đổi vị trí đường kích thước. Với kích thước chuỗi, nhánh giữa có thể kéo đường gióng tới mép ống thay vì tới vách.
- Ký hiệu mặt cắt (tam giác + vòng tròn chữ B) cũng đã chạm nét: dời ký hiệu ra vùng trống.

### 8.4. Mặt bích và kích thước trùng

| Lỗi đã gặp | Cách làm đúng |
|---|---|
| Hình chính diện mặt bích ghi 4 đường kính (Ø540, Ø495, Ø410, Ø400), tất cả **chụm ở tâm**, rối | A3 chỉ ghi 3 đường kính của bích: Ø540, Ø495, Ø410. Mỗi cái một hướng cách nhau khoảng 60° hoặc hơn, chữ ra ngoài vòng tròn. Ø400 của ống đã ghi ở hình cạnh. |
| Tự bỏ số **2525** ở hình bằng ống phun vì cho là "trùng" với hình đứng | **Sai.** Người dùng nói "bản mẫu có số đo chỗ này". Nếu bản mẫu có kích thước nào thì giữ kích thước đó. Lỗi người dùng chỉ ra là vị trí đặt, không phải việc ghi. Cách đúng: đo từ tâm bình tích áp tới đầu ống; đường kích thước nằm giữa 2 ống, chữ không chạm ống (A3: cách ống dưới 105 mm thật, ống cách nhau 350). |

**Bài học:** khi người dùng nói "lỗi đo hình này", trước hết **mở lại bản mẫu** xem kích thước đó có trong mẫu không. Sau đó sửa vị trí, cách ghi. **Không tự xóa.**

### 8.5. Kiểm tra lại giá trị mọi kích thước (khi người dùng yêu cầu "kiểm tra kỹ số đo")

1. Xuất toàn bộ kích thước ra file:
   ```
   (progn (setvar "USERS3" "C:/.../dims.txt") (load ".../scripts/kiemtra/dumpdim.lsp") (c:DUMPDIM) (princ))
   ```
2. In gọn theo vị trí trên giấy:
   ```
   python scripts/kiemtra/lsdim.py dims.txt 50
   ```
   Số cuối lệnh là mẫu số tỉ lệ hình chính (cyclone 40, lọc túi 50).
3. `Measurement` của AutoCAD **chính là số hiển thị** (đã nhân `DIMLFAC`). Không nhân thêm.
4. Đối chiếu:
   - **Tổng chuỗi:**
     - lọc túi: 225 + 9×350 + 225 = 3600; 225 + 6×350 + 225 = 2550; 425 + 6×350 = 2525; 100 + 4×550 + 200 = 2500;
     - chiều cao: 800 + 1500 + 800 + 2500 + 800 = 6400;
     - cyclone: 1200 + 250 + 2500 + 2500 + 250.
   - **Cùng chi tiết có cùng số ở mọi hình.**
   - **Khớp với hằng số thiết kế trong script và bảng kê.**
   - **Khớp tỉ lệ:** khoảng cách trên giấy chia cho tỉ lệ phải bằng số đo.

### 8.6. Lưu file: bẫy bản chỉ đọc

| Triệu chứng | Nguyên nhân / cách xử lý |
|---|---|
| PDF có bản mới nhưng DWG giữ giờ sửa cũ; `QSAVE` không báo lỗi | Gọi `open_drawing` lên file **đang mở** thì AutoCAD mở thêm một bản **chỉ đọc**, và `QSAVE` thất bại âm thầm. Không `open_drawing` file đang mở. Sau khi lưu, **luôn kiểm tra giờ sửa** của DWG (`ls -la --time-style=+%H:%M:%S`) hoặc thuộc tính `ReadOnly` của tài liệu đang hoạt động. |
| Cần chạy script trên một bản vẽ khác đang mở | `activate_workspace_drawing` của MCP chỉ đổi ngữ cảnh MCP, không đổi bản vẽ đang hoạt động của AutoCAD. Dùng `(vla-activate doc)` trong **một** `send_command` riêng, rồi kiểm tra `DWGNAME` trong lệnh tiếp theo trước khi `ERASE ALL`. |
| Lỡ có bản chỉ đọc | Đóng bản trùng bằng `vla-close`. Lưu sang tên tạm rồi dùng PowerShell `Move-Item` ghi đè bản gốc. Mở lại và `QSAVE`, rồi kiểm tra giờ sửa. |
| Liệt kê các bản vẽ đang mở | `vlax-for d (vla-get-documents (vlax-get-acad-object))` lấy `FullName` và `ReadOnly`, ghi vào `USERS1`. |
| Người dùng đổi tên file PDF nộp (ví dụ "BẢN VẼ THIẾT BỊ LỌC TÚI VẢI - <tên SV> - <MSSV>.pdf") | `vkt-pdf` vẫn in ra tên cũ. Sau mỗi lần in lại, phải đổi tên lại cho đúng tên đã nộp. |

### 8.7. Lỗi công cụ khi sửa script

- Viết script Python có chuỗi `\U+` qua heredoc của Bash, hoặc qua `python -c`, sẽ lỗi `unicodeescape` hoặc lỗi regex `incomplete escape \U`. Hãy **viết file `.py` bằng công cụ Write**, rồi chạy file đó.
- Mỗi lần sửa nguồn dùng hàm `rep(a, b)` có `assert t.count(a) == 1`, rồi sinh file chạy bằng `.replace('\\U+', '\\\\U+')`. Kiểm tra ngoặc bằng `python scripts/kiemtra/par.py <file chạy>`; phải ra `final depth 0`.
- Đọc chữ tiếng Việt trong nguồn: `python scripts/kiemtra/dec.py <file.src.lsp> <dòng đầu> <dòng cuối>`.
- AutoCAD có lúc tự khởi động lại (mất kết nối COM). Khi đó không bản vẽ nào mở, và có thể có thêm một tiến trình AutoCAD ẩn. **Không tự tắt tiến trình.** Mở lại file cần làm rồi chạy tiếp.

### 8.8. Thuyết minh tính toán, tài liệu Word kèm bản vẽ

- **Thuyết minh PDF:**
  - Viết HTML (Times New Roman 13, A4, lề trái 30 mm), rồi in bằng Edge headless: `msedge --headless=new --no-pdf-header-footer --print-to-pdf="out.pdf" file:///.../x.html`.
  - Ghi lại đề bài.
  - Mỗi kích thước phải có: công thức, phép thay số, lý do chọn, nguồn tra (tên sách và chương; không bịa số trang hay số bảng).
  - Giá trị tự giả thiết (khối lượng riêng bụi, độ nhớt, vận tốc chọn) phải ghi rõ là giả thiết.
- **File Word:**
  - Dùng npm `docx`. Trên máy này chưa cài sẵn: chạy `npm install docx` trong thư mục scratch.
  - Xem trước bằng Word COM `SaveAs2(pdf, 17)`. `soffice.py` của skill docx lỗi vì thiếu `defusedxml`.
- **Số liệu thiết kế dùng cho 2 bản vẽ:**
  - Cyclone: Q = 120 000 m³/h, 8 cyclone Lapple, D = 1250. Vận tốc vào 21,2 m/s, d50 ≈ 9 µm, ΔP ≈ 2170 Pa. Thu hồi 62,4 kg/h bụi (η 65 %).
  - Lọc túi: S = Q/(v·η) = 139,6 m², túi Ø250×2500 (S1 = 2,013 m²), 70 túi bố trí 7×10. Khi rũ 1 dãy, 63 túi còn lọc ở 59,5 ≤ 60 m³/(m²·h). Nếu lấy 63 hoặc 64 túi thì lúc rũ lên 66,9. Đây là lý do chọn 70 túi.

### 8.9. Kiểm tra kích thước chồng nhau: `dimchong` (thêm 10/12/2026)

Ý tưởng lấy từ lệnh DIMOVERLAP (Lee Mac, bản gốc lưu ở `thu_vien_tham_khao/LISP/`). Công cụ được viết lại, chỉ đọc bản vẽ và không sửa gì.

- **Cách chạy** (bản vẽ đang mở):
  ```
  (load "C:/Users/Windows/Desktop/AutoCAD/.claude/skills/ve-ky-thuat-co-khi/scripts/kiemtra/dimchong.lsp")
  (setvar "USERS3" "C:/.../scratchpad/dims.txt") (c:DIMCHONG)   ; USERS1 = số kích thước đã xuất
  python -I -X utf8 scripts/kiemtra/dimchong.py dims.txt [tol=0.5] [gap]
  ```
- **Các lỗi được báo:**
  - `TRUNG`: 2 kích thước giống hệt nhau. DIMOVERLAP gốc bỏ sót trường hợp này.
  - `CHONG`: 2 đường kích thước nằm trên cùng một đường và phủ lên nhau.
  - `CHU`: chữ số của 2 kích thước đè lên nhau. Hộp bao lấy từ MTEXT trong block ẩn của kích thước, theo tọa độ thật.
  - `SAT`: chỉ báo khi có tham số `gap`. 2 đường kích thước song song cách nhau ít hơn `gap`. Tỉ lệ 1:N thì đặt gap ≈ 2·N, tức 2 mm trên giấy.
- Chuỗi kích thước nối tiếp, chỉ chạm nhau ở đầu mút, **không** bị báo.
- **Giới hạn:** không phát hiện chữ số đè lên nét vẽ. Phần đó vẫn dùng `chk.py` trên PDF và zoom kiểm tra bằng mắt.
- **Kết quả 10/12/2026:**
  - `loctuivai_A3.dwg`: 90 kích thước, `tong 0`, cả khi có `gap 100` (1:50).
  - `cyclone_lapple_D1250_A3.dwg`: 49 kích thước, `tong 0`, cả khi có `gap 80` (1:40).
  - Chép trùng 1 dòng vào file dữ liệu thì báo đúng `TRUNG` và `CHU`.
- **Bẫy:** **không mở bản vẽ thứ hai bằng `(vla-open (vla-get-documents ...))` trong `send_command`**. AutoCAD 2025 tắt ngay (RPC failed). Hãy dùng `open_drawing` của MCP, hoặc khởi động `acad.exe` kèm đường dẫn file. Sau khi AutoCAD sập, xóa file `.dwl`/`.dwl2` còn sót của bản vẽ, rồi gọi `restart_mcp` để kết nối COM lại.
- **Lỗi `<unknown>.Count` / `.Name` khi gọi COM:** AutoCAD đang bận, tức `GetAcadState().IsQuiescent = False`. Thường là đang ở giữa một lệnh (ví dụ PAN do người dùng bấm) hoặc cửa sổ bị thu nhỏ (`WindowState = 2`).
  - Phóng cửa sổ lên bằng COM: `a.WindowState = 3`.
  - Bấm Esc để thoát lệnh đang chạy, rồi gửi lệnh lại.

## 9. AutoCAD bị sập khi chạy lệnh: nguyên nhân và quy tắc phòng tránh (điều tra 10/12/2026)

Công cụ: `scripts/kiemtra/acad_an_toan.py` (chạy bằng `.venv/Scripts/python.exe -I`). Lệnh `crash [phút]` đọc nhật ký Windows và tự phân loại.

### 9.1. Loại 1: sập ở luồng nền khi mở file (coreclr.dll, AccessViolation)
- **Nhật ký:**
  - `System.AccessViolationException`
  - `at acrxLoadModule`
  - `at Autodesk.AutoCAD.Internal.WSUtils.IsLoggedIn()`
  - `at SharedRecentFilesHandlers.ShareRecentFile`
- **Cơ chế:**
  - Mỗi khi mở một bản vẽ, AutoCAD 2025 chạy một luồng nền để "chia sẻ file gần đây" lên tài khoản Autodesk.
  - Luồng này gọi `IsLoggedIn`, và hàm đó nạp `AcConnectWebServices.arx`.
  - Trên máy này module đó **không nạp được**: `(arxload "AcConnectWebServices.arx")` báo `ARXLOAD failed`.
  - Việc nạp hỏng diễn ra ở luồng nền, đồng thời với luồng chính đang làm việc, nên **thỉnh thoảng** gây truy cập bộ nhớ sai và sập.
  - Lỗi xảy ra ngẫu nhiên: thử lại cùng thao tác `vla-open` thì không sập.
- **Dấu hiệu cài đặt không nguyên vẹn:**
  - Chuỗi phiên bản là `25.0s (LMS Tech)`, không phải nhãn phát hành của Autodesk.
  - Thư mục `CER` thiếu `cer_dialog.exe`.
  - Module đăng nhập không nạp được.
- **Cách khắc phục tận gốc:** cài lại AutoCAD bản chính thức. Sinh viên có giấy phép Autodesk Education miễn phí. Việc này người dùng tự quyết.
- **Khi chưa cài lại:** chỉ giảm được rủi ro bằng các quy tắc ở 9.4.

### 9.2. Loại 2: sập trong acdb25.dll
Xảy ra khi gọi thao tác tài liệu qua COM bên trong LISP: `vla-saveas` (05/12) và `vla-open` (10/12). Xem mục 6.

### 9.3. Treo (AppHang, 07/12)
AutoCAD không phản hồi rồi bị Windows đóng. Không có thêm thông tin trong nhật ký.

### 9.4. Sáu quy tắc bắt buộc
1. **Không gọi thao tác tài liệu qua `vla-*` trong `send_command`:** không dùng `vla-open`, `vla-saveas`, `vla-close`.
   - Mở file bằng `open_drawing` của MCP. Đã thử 5 lần trên bản sao, không sập.
   - Lưu bằng `_.QSAVE`, hoặc `(command "_.SAVEAS" ...)` với `FILEDIA 0`.
   - Đóng file bằng `close_drawing` của MCP.
2. **Sau mỗi lần mở, lưu hoặc đóng file, chạy `acad_an_toan.py cho`** rồi mới gửi lệnh tiếp.
   - Ngay sau khi mở file, AutoCAD báo rảnh rồi lại bận thêm vài giây vì luồng nền ở 9.1.
   - Gọi COM đúng lúc đó sẽ bị `Call was rejected by callee` hoặc `<unknown>.Count`, và tăng nguy cơ va chạm với luồng nền.
   - `cho` chỉ trả về khi AutoCAD rảnh liên tục khoảng 5 giây. Nó cũng tự phóng to cửa sổ nếu đang bị thu nhỏ.
3. **Mỗi lúc chỉ mở ít bản vẽ:** bản nào xong thì đóng. Mỗi lần mở là một lần luồng nền 9.1 chạy, tức thêm một lần có thể sập.
4. **`close_drawing` có thể báo `关闭失败: <unknown>.Count` dù file đã đóng.** Kiểm tra lại bằng `acad_an_toan.py trang_thai`, đừng đóng lần nữa vì sẽ đóng nhầm bản vẽ khác.
5. **Lưu sớm, lưu thường xuyên:** in PDF xong là `QSAVE` ngay, rồi kiểm tra giờ sửa của file DWG (mục 8.6). Nếu AutoCAD sập, phần đã lưu không mất.
6. **Khi AutoCAD sập:**
   - Chạy `acad_an_toan.py crash 30` để biết loại lỗi.
   - Chạy `acad_an_toan.py khoi_dong <file.dwg>`: tự xóa `.dwl`/`.dwl2` còn sót (chỉ khi không còn tiến trình acad.exe), mở lại và chờ sẵn sàng.
   - Gọi `restart_mcp` nếu MCP vẫn báo không kết nối.
   - Bảng Drawing Recovery Manager có thể hiện bên trái. Không cần làm gì với nó.
