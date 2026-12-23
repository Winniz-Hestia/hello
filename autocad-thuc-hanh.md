# Thực hành AutoCAD qua MCP `autocad`

## 1. Bảng layer (tạo bởi `vkt-setup`)

Lưu ý: TCVN/ISO **không quy định màu**. Màu chỉ để phân biệt trên màn hình và để mỗi layer tự mang bề dày nét. Bảng dưới là quy ước của skill này, dựa theo AutoCAD Mechanical và thói quen ở VN; khi in luôn dùng `monochrome.ctb` (mực đen) như quy định của Khoa.

| Layer | Nội dung | Màu (ACI) | Linetype | LW A3 (mm) |
|---|---|---|---|---|
| `DUONG_BAO` | Cạnh thấy, đường bao, đỉnh ren | 7 trắng/đen | Continuous | **0,50** |
| `NET_MANH` | Chân ren, giao tuyến tưởng tượng, đường bao mặt cắt chập, nét lượn sóng/dích dắc | 4 cyan | Continuous | 0,25 |
| `KHUAT` | Cạnh khuất | 6 magenta | ACAD_ISO02W100 | 0,25 |
| `TAM` | Đường tâm, trục, vòng chia | 1 đỏ | ACAD_ISO04W100 | 0,25 |
| `GACH_CHAM_DAM` | Vết mặt phẳng cắt, bề mặt xử lý nhiệt | 30 cam | ACAD_ISO04W100 | 0,50 |
| `HAI_CHAM` | Chi tiết lân cận, vị trí giới hạn | 5 xanh dương | ACAD_ISO05W100 | 0,25 |
| `MAT_CAT` | Hatch mặt cắt | 8 xám | Continuous | 0,25 |
| `KICH_THUOC` | Dim, dung sai, nhám, ký hiệu hàn | 3 xanh lá | Continuous | 0,25 |
| `CHU` | Ghi chú, số vị trí, yêu cầu kỹ thuật, bảng | 2 vàng | Continuous | 0,25 |
| `KHUNG` | Khung bản vẽ, đường đậm khung tên/bảng kê | 7 | Continuous | 0,50 |
| `KHUNG_MANH` | Đường mảnh trong khung tên, bảng kê | 7 | Continuous | 0,25 |
| `DUONG_PHU` | Đường dựng hình (xline…) – **không in** | 9 | Continuous | 0,13 |

A1: `(vkt-setup N)` rồi `(vkt-nhom-net 0.7)` để đổi nhóm nét thành 0,70 / 0,35.

## 2. Biến hệ thống quan trọng (đã đặt sẵn)

`INSUNITS=4` (mm) · `MEASUREMENT=1` · `LTSCALE=0,5×N` · `PSLTSCALE=1` · `MSLTSCALE=1` · `CELTSCALE=1` · `LWDISPLAY=1` · `DIMSCALE=N` · `HPSCALE` ≈ N · `DIMSTYLE=TCVN` · `TEXTSTYLE=VKT_CHU`.

## 3. Các tool MCP hay dùng

| Việc | Tool |
|---|---|
| Kiểm tra AutoCAD | `check_runtime_environment` (check_autocad=True), `is_autocad_idle` |
| Tạo hoặc mở file | `create_new_drawing`, `open_drawing`, `save_drawing` |
| Chạy LISP, lệnh thô | `send_command` (vd. `(load "…/vkt_setup.lsp") `, `(vkt-setup 1) `) – kết thúc chuỗi bằng dấu cách hoặc `\n` |
| Chọn layer hiện hành | `set_current_layer` |
| Vẽ | `draw_line`, `draw_polyline`, `draw_circle`, `draw_arc`, `draw_rectangle`, `draw_spline`, `draw_polygon` |
| Sửa | `offset_entity`, `trim_entity`, `extend_entity`, `fillet_entities`, `chamfer_entities`, `mirror_entity`, `array_polar`, `array_rectangular`, `move_entity`, `copy_entity` |
| Gán layer, thuộc tính | `set_entity_properties` |
| Mặt cắt | `add_hatch` (pattern `ANSI31`, scale ≈ N) |
| Kích thước | `add_linear_dimension`, `add_rotated_dimension`, `add_diametric_dimension`, `add_radial_dimension`, `add_angular_dimension`, `add_baseline_dimension`, `add_continue_dimension`, `set_dimension_text_override` (vd. `%%c40H7`) |
| Dung sai hình học | `draw_tolerance` |
| Chữ | `draw_text`, `draw_mtext`, `replace_text` |
| Block nhám | `insert_block_with_attributes` (block `VKT_NHAM`, attr `RA`, scale N) |
| Bảng (bảng kê, ống nối) | `add_table`, `edit_table_cell`, `format_table` |
| Xem kết quả | `render_drawing_view`, `export_view_image`, `zoom_extents` |
| Xuất | `export_pdf`, `plot_to_file` |

## 4. Mã ký tự đặc biệt trong chữ và dim

`%%c` = Ø · `%%d` = ° · `%%p` = ± · `\U+2205` Ø · `\U+00B0` ° · `\S+0,025^-0,010;` = sai lệch xếp chồng · `{\Fgdt;j}` = ký hiệu GD&T.

## 5. In PDF đúng chuẩn

Cách nhanh nhất: `(vkt-pdf "A3" N "C:/.../ban_ve.pdf") ` (trong `vkt_setup.lsp`). Hàm này gọi `-PLOT` với các thiết lập dưới đây. Không dùng tool `export_pdf` của MCP vì nó ra khổ Letter.

- Máy in `DWG To PDF.pc3`, giấy `ISO full bleed A3 (420.00 x 297.00 MM)` (A1: `ISO full bleed A1 (841.00 x 594.00 MM)`), khổ ngang.
- Plot area: Window theo **mép giấy** (hình chữ nhật ngoài cùng: 0,0 → 420N, 297N), plot scale `1:N`, offset 0, **plot style `monochrome.ctb`**, bật *Plot object lineweights*.
- Kiểm tra PDF: nét đậm phải rõ gấp đôi nét mảnh, chữ tiếng Việt đúng.

## 6. Lỗi thường gặp

- Nét đứt hoặc gạch chấm hiện như nét liền: `LTSCALE` sai (phải ≈ 0,5×N) hoặc đối tượng quá ngắn. Với đường ngắn đặt riêng `CELTSCALE` hoặc `LTSCALE` của đối tượng là 0,5.
- Chữ tiếng Việt thành "?": text style đang dùng font `.shx`; đổi sang `arial.ttf`.
- Dim quá nhỏ hoặc quá to: `DIMSCALE` khác N.
- Hatch đặc hoặc quá thưa: chỉnh scale hatch theo N.
- Gán màu hoặc linetype trực tiếp cho đối tượng thay vì ByLayer: in sai bề dày. Dùng `reset_entity_color` hoặc `set_entity_properties` để trả về ByLayer.
- `send_command` khi AutoCAD đang chờ lệnh khác: gọi `is_autocad_idle` trước. Nếu `is_quiescent=false`, AutoCAD đang kẹt trong một lệnh (vd. PAN): phải bấm Esc trong cửa sổ AutoCAD. Lỗi "无打开的文档" (không có tài liệu mở) thường cũng do nguyên nhân này.
- TEXT tạo bằng `entmake` **không** tự lấy width factor của style: phải đặt nhóm 41 (`vkt-tx` đã làm).
- Chuỗi tiếng Việt trong file `.lsp`: viết `\\U+1EA0` (hai dấu gạch chéo).
- `rtos` bị `DIMZIN` ảnh hưởng (DIMZIN=8 cắt số 0 cuối), nên đừng dùng nó để ghép tên khổ giấy.
- Tạo block nhiều đối tượng: dùng ActiveX (`vla-add` vào Blocks rồi `vla-addline`…, như `vkt_sodo.lsp`), **không** dùng chuỗi `entmake` BLOCK…ENDBLK. Nếu một đối tượng bị từ chối, AutoCAD kẹt ở chế độ định nghĩa block, mọi `entmake` sau đó biến mất (bản vẽ trống, `ssget` trả về nil). Gặp tình trạng này thì mở bản vẽ mới.
- Lỗi LISP không hiện qua `send_command`: ghi kết quả vào biến `USERS1` (`(setvar "USERS1" ...)`) rồi đọc bằng `get_variable`, hoặc bấm F2 trong AutoCAD để xem lịch sử lệnh. Không bọc hàm có `(command ...)` trong `vl-catch-all-apply`: hàm sẽ dừng ngay sau lệnh đó.
- Công thức hóa học (SO₂, H₂O): **không** dùng ký tự `\U+2082` trong TEXT. Arial nhúng vào PDF thiếu ký tự này nên in ra chỗ trống ("H  O"). Phải dùng MTEXT với mã chỉ số dưới `{\H0.7x;\S^2;}`: dùng `(vkt-sd-mt x y (strcat "H" (vkt-sd-cs "2") "O") h 5)` trong `vkt_sodo.lsp`. Chữ trên bản vẽ cao tối thiểu 2,5 mm.
- Cửa sổ AutoCAD bị thu nhỏ: đưa lên bằng COM `$a.WindowState = 3` (PowerShell, `GetActiveObject("AutoCAD.Application")`).
