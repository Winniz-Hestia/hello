# Nét vẽ (TCVN 8-20:2002 ≡ ISO 128-20:1996; ứng dụng cơ khí theo ISO 128-24 / TCVN 8-24)

## 1. Bề rộng nét

- Dãy bề rộng nét d (công bội √2): **0,13 – 0,18 – 0,25 – 0,35 – 0,5 – 0,7 – 1 – 1,4 – 2 mm** (ISO 128-20 §4.1, đã đối chiếu văn bản).
- Tỉ lệ **rất đậm : đậm : mảnh = 4 : 2 : 1**. Bản vẽ cơ khí chỉ dùng **đậm và mảnh** (2 : 1).
- Sai lệch bề rộng giữa hai nét cùng loại ≤ ±0,1d.

### Nhóm nét theo khổ giấy (đề xuất dùng)

| Khổ / mức chi tiết | Nét đậm | Nét mảnh | Chữ kích thước |
|---|---|---|---|
| A4, A3 (nộp thuyết minh) | **0,50** | **0,25** | 3,5 (2,5 cho chỗ chật) |
| A2, A1 (báo cáo) | **0,70** | **0,35** | 5 (3,5) |
| A0 | 0,70 – 1,0 | 0,35 – 0,5 | 5 – 7 |

## 2. Chiều dài phần tử nét (ISO 128-20 bảng 2, đã đối chiếu)

| Phần tử | Chiều dài |
|---|---|
| Chấm | ≤ 0,5d |
| Khe hở | 3d |
| Gạch ngắn | 6d |
| Gạch | 12d |
| Gạch dài | 24d |

Ví dụ tính với d = 0,5 mm: nét đứt = gạch 6 mm, khe 1,5 mm; nét gạch chấm = gạch dài 12 mm, khe 1,5, chấm, khe 1,5.
Thói quen theo TCVN cũ, vẫn dùng ở trường: nét đứt gạch 2–8 mm, khe 1–2 mm; nét gạch chấm gạch 5–30 mm, khe 3–5 mm. Hai cách cho kết quả gần nhau.

**Trong AutoCAD**, linetype `ACAD_ISO..W100` trong `acadiso.lin` định nghĩa cho d = 1 mm (gạch 12, khe 3). Vì vậy:
`LTSCALE = 0,5 × N` (N = mẫu số tỉ lệ; 0,5 là bề rộng nét đậm của A3), với `PSLTSCALE = 1`, `MSLTSCALE = 1`. Với A1 có thể dùng 0,7 × N. `vkt-setup` đã đặt sẵn giá trị này.

## 3. Loại nét và công dụng trên bản vẽ cơ khí

| Mã ISO | Tên | Dạng | Công dụng chính | Layer (skill) | Linetype AutoCAD |
|---|---|---|---|---|---|
| 01.2 | Nét liền **đậm** | ──── | Cạnh thấy, đường bao thấy; đỉnh ren thấy; đường giới hạn ren; khung bản vẽ, khung tên | `DUONG_BAO`, `KHUNG` | Continuous |
| 01.1 | Nét liền **mảnh** | ──── | Đường kích thước, đường gióng; đường gạch mặt cắt; đường dẫn, giá ghi chú; đường bao mặt cắt chập; chân ren; giao tuyến tưởng tượng; đường tâm ngắn (vòng nhỏ); đường chéo chỉ mặt phẳng | `NET_MANH`, `KICH_THUOC`, `MAT_CAT` | Continuous |
| 01.1 | Nét lượn sóng / dích dắc **mảnh** | 〜 / ─╱╲─ | Đường giới hạn hình cắt riêng phần, đường cắt lìa (nét lượn sóng vẽ tay, nét dích dắc khi dùng CAD) | `NET_MANH` | Continuous (vẽ bằng spline/polyline) |
| 02.1 | Nét **đứt mảnh** | ─ ─ ─ | Cạnh khuất, đường bao khuất | `KHUAT` | ACAD_ISO02W100 |
| 02.2 | Nét đứt đậm | ━ ━ ━ | Chỉ vùng được phép xử lý bề mặt | `GACH_CHAM_DAM` | ACAD_ISO02W100 |
| 04.1 | Nét **gạch chấm mảnh** | ── · ── | Đường tâm, trục đối xứng; vòng chia/đường chia bánh răng; vòng tâm lỗ; quỹ đạo | `TAM` | ACAD_ISO04W100 |
| 04.2 | Nét gạch chấm đậm | ━━ · ━━ | Bề mặt cần xử lý (nhiệt luyện, mạ); **hai đầu và chỗ gãy của vết mặt phẳng cắt** | `GACH_CHAM_DAM` | ACAD_ISO04W100 |
| 05.1 | Nét **gạch hai chấm mảnh** | ── ·· ── | Đường bao chi tiết lân cận; vị trí đầu/cuối của chi tiết chuyển động; đường bao trước khi uốn/tạo hình; phần nằm trước mặt phẳng cắt; đường trọng tâm | `HAI_CHAM` | ACAD_ISO05W100 |

## 4. Quy tắc vẽ nét

- Khi các nét **trùng nhau**, vẽ theo thứ tự ưu tiên: đường bao thấy > cạnh khuất > vết mặt phẳng cắt > đường tâm/trục > đường trọng tâm > đường gióng.
- Đường tâm: các nét gạch chấm **cắt nhau tại gạch**, không tại chấm hay khe; vượt quá đường bao **2–5 mm**. Vòng tròn có đường kính trên giấy < 12 mm thì dùng nét liền mảnh làm đường tâm.
- Nét đứt nối tiếp nét liền thì để hở chỗ nối; nét đứt gặp nét liền hoặc nét đứt thì chạm tại gạch.
- Khoảng cách tối thiểu giữa hai nét song song ≥ 0,7 mm (hoặc ≥ 2 lần bề rộng nét đậm).
- Bản vẽ thiết bị (cyclone, bồn, tháp), rút ra khi người dùng sửa bản vẽ cyclone tháng 12/2026:
  - Khung đỡ, bích lắp ghép của thiết bị kế bên là **chi tiết lân cận**: vẽ nét gạch hai chấm mảnh, không che thiết bị chính và không ghi kích thước. Đánh dấu "tham khảo" nếu đề không cho.
  - Mặt cắt hẹp (thành thép mỏng, bích, gioăng mỏng hơn khoảng 2 mm trên giấy) thì **tô đen**; mặt cắt rộng hơn thì gạch 45° (TCVN 3744, TCVN 8-50).
  - Lỗ bulông nhỏ hơn khoảng 2 mm trên giấy vẽ nét mảnh. Không vẽ hai vòng tròn cách nhau dưới 0,7 mm (ví dụ Ø630 và Ø625 ở 1:10): chỉ giữ một vòng và ghi "Ø630×2,5".
  - Đường tâm chỉ vượt đường bao 2–5 mm trên giấy. Bulông không cắt dọc trên hình cắt.
- **Nếu người dùng có bản mẫu của trường hoặc giảng viên thì theo mẫu** (đo từ bản mẫu cyclone, tháng 12/2026; chi tiết ở references/loi-da-gap.md):
  - Đường tâm: linetype `CENTER`, gạch khoảng 8,5 mm, khe và chấm khoảng 1,7 mm trên giấy.
  - Nét cắt lìa: hình chữ Z.
  - Vết cắt: nét liền **mảnh** dài 14 mm ở hai đầu, gạch chấm mảnh ở giữa. Ký hiệu là tam giác tô đen (cao 7, đáy 14, đỉnh chỉ hướng nhìn) cộng vòng tròn r 4,5 có chữ, tâm đặt giữa cạnh đáy tam giác.
- Vết mặt phẳng cắt theo ISO (dùng khi không có mẫu): hai đoạn nét đậm dài 8–12 mm (gạch chấm đậm hoặc liền đậm) ở hai đầu, không cắt vào đường bao; mũi tên chỉ hướng nhìn đặt cách đầu nét 2–3 mm; chữ hoa ký hiệu cao hơn chữ số kích thước một cỡ (5 mm trên A3).
