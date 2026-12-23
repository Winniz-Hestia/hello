# Quy định bản vẽ của Khoa (Phần B – mục 5)

Nguồn: *Quy định về hình thức trình bày báo cáo*, Khoa Khoa học ứng dụng, ĐH Tài nguyên và Môi trường TP.HCM (03/2026), ngành CNKT Hóa học và Công nghệ Vật liệu. File gốc: `2026.03.25 - Huong dan trinh bay bao cao (Ban in)_1.pdf`, trang 9–12.

## Yêu cầu chung

- Bản vẽ trình bày trên **khổ A3** để nộp kèm thuyết minh, và trên **khổ A1** khi báo cáo.
- Số lượng: **đồ án môn học 4 bản vẽ**, **khóa luận tốt nghiệp 8–10 bản vẽ**.
- Bản vẽ theo đúng quy định về bản vẽ kỹ thuật, **khổ ngang** (landscape).
- Hình vẽ trong thuyết minh phải sạch, **mực đen** (in đơn sắc), có số và tên hình.
- Bảng rộng trong thuyết minh có thể dùng A3 và gấp theo cách gấp bản vẽ A3.

## Khung bản vẽ

Theo hình mẫu A1 và A3 của Khoa: khung là hình chữ nhật nét đậm, lề trái rộng hơn (để đóng tập), khung tên ở góc phải dưới.
Hình mẫu không ghi kích thước lề, nên dùng quy ước TCVN quen thuộc (TCVN 2-74 / TCVN 7285:2003):

| Khổ | Kích thước giấy (mm) | Lề trái | Lề trên, phải, dưới |
|---|---|---|---|
| A0 | 1189 × 841 | 25 | 5 (cho phép 10) |
| A1 | 841 × 594 | 25 | 5 (cho phép 10) |
| A2 | 594 × 420 | 25 | 5 |
| A3 | 420 × 297 | 25 | 5 |
| A4 | 297 × 210 (thường dựng đứng 210 × 297) | 25 | 5 |

## Khung tên (kích thước cố định 160 × 56 mm, mọi khổ giấy)

```
 ←──────── 65 ────────→←──────────────── 95 ────────────────→
┌──────────────────────┬─────────────────────────────────────┐ ↑
│ (1) Trường, Khoa     │ (3) ĐỒ ÁN TỐT NGHIỆP                │ 24
│                      │    (ĐỒ ÁN QUÁ TRÌNH THIẾT BỊ & CN)  │ ↓
├────┬───────────┬─────┼───────────────────────────┬─────────┤ ↑
│GVHD1│  (2)     │     │ (4) Tên đề tài            │Số bản vẽ│ 8
├────┼───────────┼─────┤                           ├─────────┤
│GVHD2│          │     │                           │KH bản vẽ│ 8
├────┼───────────┼─────┼────────┬──────────────────┼─────────┤
│SVTH1│          │     │(7)Ngành│ (5) TÊN BẢN VẼ   │ Tỉ lệ   │ 8
├────┼───────────┼─────┤────────┤ (vd SƠ ĐỒ CÔNG   ├─────────┤
│SVTH2│          │     │CNKTHH/ │      NGHỆ)       │ Ngày HT │ 8
└────┴───────────┴─────┴────────┴──────────────────┴─────────┘ ↓
  10      40       15     20           50             25    (mm)
```

- Tổng: rộng 160 = 65 + 95; cao 56 = 24 + 4 × 8.
- Cột dưới bên trái: 10 | 40 | 15 (nhãn | họ tên | chữ ký).
- Cột dưới bên phải: 20 | 50 | 25. Ô (4) cao 16 rộng 70; ô (7) và (5) cao 16.
- Cạnh phải và cạnh dưới khung tên trùng với khung bản vẽ.

### Chữ trong khung tên (font Arial, width factor 0,5)

| STT | Nội dung | Kiểu | Cao chữ |
|---|---|---|---|
| 1 | Tên Trường, Khoa | Regular | 3 mm |
| 2 | Thông tin SV, GVHD | Regular | 3 mm |
| 3 | ĐỒ ÁN TỐT NGHIỆP (hoặc ĐỒ ÁN MÔN HỌC) | **Bold** | 5 mm |
| 4 | Tên đề tài | Regular | 3 mm |
| 5 | Tên bản vẽ | **Bold** | 4 mm |
| 6 | Thông tin chung bản vẽ (số BV, ký hiệu, tỉ lệ, ngày) | Regular | 3 mm |
| 7 | Ngành sinh viên đang học (CNKTHH / CNVL) | Regular | 3 mm |

Trong AutoCAD: text style `VKT_KT05` (arial.ttf, width 0,5) và `VKT_KT05B` (arialbd.ttf, width 0,5); `vkt_setup.lsp` tạo sẵn.

## Lưu ý A3 ↔ A1

Khung tên và cỡ chữ giữ **nguyên kích thước** trên mọi khổ. Nếu dựng bản A1 bằng cách phóng bản A3 lên ×2 thì nét và chữ cũng ×2 (khung tên thành 320×112), **sai quy định**. Hãy dựng riêng từng khổ: cùng hình vẽ, nhưng chèn khung đúng khổ, chọn tỉ lệ lớn hơn cho A1 và nhóm nét 0,7/0,35.
