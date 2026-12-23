# Ghi kích thước, dung sai và độ nhám

## 1. Ghi kích thước (TCVN 5705:1993 / ISO 129-1)

- Đơn vị **mm**, không ghi đơn vị; số thập phân dùng **dấu phẩy** (`12,5`). Góc ghi độ, phút, giây (`30°`, `1°30'`).
- Mỗi kích thước chỉ ghi **một lần**, đặt ở hình biểu diễn thể hiện rõ yếu tố đó nhất. Không ghi kích thước vào cạnh khuất. Không dùng đường bao, đường tâm làm đường kích thước.
- **Đường gióng** (nét liền mảnh) vượt quá đường kích thước **2–5 mm**; theo ISO được để hở 0–1 mm với đường bao (thói quen VN: vẽ chạm).
- **Đường kích thước** (nét liền mảnh) cách đường bao ≥ **10 mm**, các đường song song cách nhau ≥ **7 mm**. Kích thước nhỏ đặt trong, kích thước lớn đặt ngoài để không cắt nhau.
- Mũi tên: dài ~ 2,5–3,5 mm (≥ 6d), góc mở ~ 15–20°, tô đặc. Chỗ chật thay mũi tên bằng chấm đậm hoặc gạch xiên 45°.
- **Chữ số** cao 3,5 mm (A3) / 5 mm (A1), đặt **trên** đường kích thước, ở giữa, cách ~1 mm. Chiều chữ số đọc được từ phía **dưới** hoặc từ phía **phải** bản vẽ. Không để nét nào cắt qua chữ số (ngắt nét hoặc hatch).
- **Ký hiệu trước số**: `Ø` đường kính · `R` bán kính · `SØ` / `SR` cầu · `□` mặt vuông (`□20`) · `M` ren · `⌒` cung (độ dài cung) · `s` chiều dày tấm (`s2`) · `◁ 1:10` độ côn · `∠ 1:50` độ dốc.
- Vát mép 45° ghi gộp: `2×45°`. Nhiều lỗ giống nhau: `4 lỗ Ø12` hoặc `4×Ø12`. Lỗ phân bố đều: `6×Ø10 cách đều` + đường kính vòng tâm.
- Chuỗi kích thước: tránh khép kín (bỏ một khâu ít quan trọng nhất). Thường ghi theo **chuẩn** (baseline) cho gia công.
- Bắt buộc có **kích thước bao** (dài × rộng × cao), kích thước định hình và định vị.

### Kiểu dim `TCVN` (do `vkt-setup` tạo, giá trị trên giấy, nhân `DIMSCALE = N`)

| Biến | Giá trị | Ý nghĩa |
|---|---|---|
| DIMTXT | 3,5 | Chiều cao chữ số |
| DIMTXSTY | VKT_CHU | Arial, width 0,8 |
| DIMASZ | 3 | Mũi tên |
| DIMEXE | 2 | Đường gióng vượt quá đường kích thước |
| DIMEXO | 0 | Hở đường gióng với vật (0 theo thói quen VN) |
| DIMGAP | 1 | Khe chữ – đường kích thước |
| DIMDLI | 7 | Khoảng cách baseline |
| DIMTAD | 1 | Chữ nằm trên đường |
| DIMTIH / DIMTOH | 0 / 0 | Chữ song song đường kích thước |
| DIMDSEP | `,` | Dấu thập phân phẩy |
| DIMZIN | 8 | Bỏ số 0 thừa phía sau |
| DIMLWD / DIMLWE | 0,25 | Nét mảnh |
| DIMCEN | 0 | Không đánh dấu tâm tự động |
| DIMSCALE | N | Mẫu số tỉ lệ (1:10 → 10) |

Hình có tỉ lệ khác tỉ lệ chung (hình trích 5:1 vẽ phóng thật) thì dùng `DIMLFAC = 1/5` cho các dim của hình đó (tạo style con `TCVN_5-1`).

## 2. Dung sai kích thước và lắp ghép (TCVN 2244 / ISO 286)

- Ghi trên bản vẽ chi tiết: `Ø40H7`, `Ø40g6`, hoặc `Ø40H7(+0,025/0)` hoặc sai lệch số `Ø40 +0,025/0` (chữ sai lệch nhỏ hơn một cỡ). Trên bản vẽ lắp: `Ø40 H7/g6`.
- AutoCAD: text dim dùng `\S+0,025^0;` (stack) hoặc dùng DIMTOL/DIMTP/DIMTM.
- Hệ **lỗ cơ bản H** là ưu tiên. Lắp ghép thường dùng:

| Lắp ghép | Đặc tính | Ví dụ dùng |
|---|---|---|
| H7/g6 | Lỏng, quay chính xác | Bạc trượt, bánh răng di trượt |
| H7/h6 | Trượt, định tâm tốt | Chi tiết tháo lắp thường xuyên |
| H7/js6, H7/k6 | Trung gian | Ổ lăn lắp lên trục (trục **k6/m6**), bánh răng + then |
| H7/n6 | Trung gian chặt | Bạc lắp cố định |
| H7/p6, H7/s6 | Có độ dôi (ép) | Mối ghép không tháo |
| Vỏ ổ lăn | **H7** | Lỗ thân hộp lắp vòng ngoài ổ |
| Then bằng | Rãnh trục **N9** (hoặc P9), rãnh moay-ơ **JS9**, then **h9** | |
| Ren | Đai ốc **6H**, bu lông **6g** | |

- Kích thước không ghi dung sai theo **ISO 2768-m** (ghi trong yêu cầu kỹ thuật: "Dung sai kích thước tự do theo ISO 2768-m").

## 3. Dung sai hình học (TCVN 10593 / ISO 1101)

Khung dung sai ghi trong ô chữ nhật: `[ký hiệu | trị số dung sai | chuẩn A, B]`, nối với bề mặt bằng đường dẫn có mũi tên. Ký hiệu chuẩn là tam giác tô đen + chữ hoa trong ô vuông.

| Nhóm | Đặc trưng | Ký hiệu | Mã gdt.shx |
|---|---|---|---|
| Hình dạng | Độ thẳng | ⏤ | `u` |
| | Độ phẳng | ⏥ | `c` |
| | Độ tròn | ○ | `e` |
| | Độ trụ | ⌭ | `g` |
| | Prôfin đường | ⌒ | `k` |
| | Prôfin mặt | ⌓ | `d` |
| Hướng | Độ song song | ∥ | `f` |
| | Độ vuông góc | ⊥ | `b` |
| | Độ nghiêng | ∠ | `a` |
| Vị trí | Vị trí | ⌖ | `j` |
| | Đồng tâm / đồng trục | ◎ | `r` |
| | Đối xứng | ⌯ | `i` |
| Độ đảo | Đảo hướng kính / mặt mút | ↗ | `h` |
| | Đảo toàn phần | ⌰ | `t` |
| Bổ sung | Ø vùng dung sai | Ø | `n` |
| | Max material (M) / Least (L) | Ⓜ Ⓛ | `m` / `l` |

Trong AutoCAD dùng lệnh `TOLERANCE` / `QLEADER` (MCP: `draw_tolerance`). Chuỗi mã: `{\Fgdt;j}%%v{\Fgdt;n}0,05{\Fgdt;m}%%vA`.
Ví dụ hay dùng: độ đảo hướng kính của cổ trục lắp ổ lăn `↗ 0,02 A-B`; độ vuông góc mặt bích với trục thiết bị `⊥ 0,1 A`; độ song song của hai mặt `∥ 0,05 A`.

## 4. Nhám bề mặt (TCVN 5707:2007 ≡ ISO 1302)

- Ký hiệu chữ V lệch, hai cạnh nghiêng 60°: **√** (chung), **√ có gạch ngang** (bắt buộc cắt gọt), **√ có vòng tròn** (không được cắt gọt / giữ nguyên bề mặt phôi).
- Kích thước ký hiệu theo chiều cao chữ h: cạnh ngắn H1 ≈ 1,4h, cạnh dài H2 ≈ 3h; với h = 3,5: H1 = 5, H2 ≈ 10,5 mm. Block `VKT_NHAM` (do `vkt-setup` tạo) dùng đúng các số này và có thuộc tính `RA`.
- Ghi theo ISO 1302:2002: `Ra 3,2` viết dưới đường nằm ngang kéo dài từ cạnh dài. Đỉnh ký hiệu chạm vào bề mặt (hoặc đường gióng, đường dẫn) **từ phía ngoài vật liệu**, đọc được từ dưới lên hoặc từ phải.
- Nhám chung cho các mặt còn lại ghi ở **góc trên bên phải** (hoặc gần khung tên): `√Ra 6,3 (√)`.
- Dãy Ra ưu tiên (µm): 0,025 · 0,05 · 0,1 · 0,2 · **0,4 · 0,8 · 1,6 · 3,2 · 6,3 · 12,5** · 25 · 50.

| Phương pháp / bề mặt | Ra (µm) |
|---|---|
| Đúc, rèn, cắt hơi (không gia công) | 25 – 50 (ký hiệu có vòng tròn) |
| Tiện, phay thô | 12,5 – 25 |
| Tiện, phay tinh; mặt tiếp xúc không lắp ghép | 3,2 – 6,3 |
| Mặt lắp ghép thường, mặt bích làm kín có gioăng | 1,6 – 3,2 |
| Cổ trục lắp ổ lăn, lỗ lắp H7 | 0,8 – 1,6 |
| Mài tinh, mặt làm kín cơ khí, mặt trượt chính xác | 0,2 – 0,4 |
