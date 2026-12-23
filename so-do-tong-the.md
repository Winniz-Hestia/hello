# Thiết bị trên sơ đồ tổng thể (sơ đồ công nghệ, PFD, P&ID)

Bổ sung cho mục 3 của [thiet-bi-han-so-do.md](thiet-bi-han-so-do.md). Script: [scripts/vkt_sodo.lsp](../scripts/vkt_sodo.lsp); ví dụ chạy được: [scripts/vidu_sodo_xuly_khi.lsp](../scripts/vidu_sodo_xuly_khi.lsp).

## ★ BẮT BUỘC: kiểu MẪU GIẢNG VIÊN (ưu tiên hơn mọi kiểu ở các mục dưới)

Học từ sơ đồ GV vẽ trên bảng (hệ xử lý khí thải lò hơi, 12/2026). Sơ đồ đồ án **phải giống kiểu này mới đạt**. Các mục 1–4 bên dưới (ký hiệu ISO, ô ký hiệu 2 ngăn) chỉ dùng tham khảo, không dùng thay mẫu GV.

**Cách vẽ thiết bị: hình vẽ đơn giản nhìn ra thiết bị thật**, không dùng ký hiệu ISO trừu tượng:

| Thiết bị | Cách vẽ theo mẫu | Block |
|---|---|---|
| Lò hơi | Hộp chữ nhật, tên "Lò hơi" ghi bên trong; mũi tên "Than" vào, "Hơi" ra, "Tro xỉ" xuống | `VKT_GV_LOHOI` |
| TB giải nhiệt (TĐN ống chùm) | Nằm ngang: thân 2 đường, 2 đáy elip, vỉ ống kéo dài ra ngoài thân, ống chùm vẽ nét mảnh. Khí vào đáy trái, ra đáy phải; nước vào đáy thân, ra đỉnh thân (ngược chiều) | `VKT_GV_TDN` |
| Tháp giải nhiệt nước | Hộp vai vát, quạt + động cơ trên đỉnh, nước nóng vào sườn, nước nguội rơi xuống bể | `VKT_GV_THAPGN` |
| Bể chứa / bể tuần hoàn | Bể hở miệng, mặt thoáng vẽ đường sóng; bể 2 ngăn có vách giữa | `VKT_GV_BE1`, `VKT_GV_BE2` |
| Bơm | Vòng tròn + tam giác chỉ chiều đẩy | `VKT_GV_BOM` |
| Máy nén khí | Bình nằm trên bánh xe, động cơ trên lưng | `VKT_GV_MAYNEN` |
| Lọc bụi túi vải | Vẽ **to, chi tiết nhất**: thân + chân đỡ có ký hiệu nền, túi lọc hình chữ U treo trên vỉ, ống thổi khí nén có ống góp tròn, tấm hướng dòng ở cửa vào, phễu, **van quay** (tròn + chữ X + mũi tên quay, giữa 2 bích), **thùng chứa bụi** ghi chữ bên trong, cửa ra có bích | `VKT_GV_LOCTUI` |
| Tháp hấp thụ | Thân đứng, 2 đáy elip, đường bích kéo dài ra ngoài, ống khí vào có bích ở chân trái, khí ra ở đỉnh, dung dịch vào sườn trên, ra đáy | `VKT_GV_THAPHT` |
| Bồn pha NaOH | Bồn có cánh khuấy + động cơ, ống "dd NaOH" và "H2O" vào đỉnh | `VKT_GV_BONKHUAY` |
| Quạt hút | Vỏ xoắn ốc tròn trên đế, miệng đẩy loe xiên lên | `VKT_GV_QUAT` |
| Ống khói | Hai đường thẳng đứng cao, có nét cắt lìa ở giữa, ký hiệu nền dưới chân, mũi tên "Khí sạch" ở miệng | `VKT_GV_ONGKHOI` |

**Đường ống và bố cục:**

- Dòng đi **từ trái sang phải** theo thứ tự xử lý; mọi đường chỉ gồm đoạn **ngang/đứng**, gấp góc vuông (chỉ đoạn quạt → ống khói được xiên).
- Đường khí: nét đậm. Nước, dung dịch, khí nén: nét mảnh (layer `SD_NUOC`; GV dùng phấn xanh). Mũi tên ở đầu vào thiết bị.
- Chỗ hai đường cắt nhau: đường vẽ sau **nhảy cầu** (nửa vòng tròn nhỏ). Trong `vkt-sd-ong` viết điểm đó là `(x y "C")`.
- Thông số dòng vào ghi ở góc trên trái: nhiệt độ, nồng độ bụi, SO2.
- Không cần ô ký hiệu, van, đồng hồ, vòng điều khiển. Những chữ GV ghi cạnh thiết bị trên bảng ("Tính", "Chọn", "TKế") chỉ là phân công tính toán, **không** vẽ vào bản vẽ.
- Ghi chú thiết bị bằng **số vị trí trong vòng tròn** (`vkt-sd-sovt`) và lập **bảng kê thiết bị** STT | Tên thiết bị | SL trên khung tên (`vkt-sd-bang`). Khung tên ghi "SƠ ĐỒ CÔNG NGHỆ", tỉ lệ "–" (đặt `*vkt-tenbv*`, `*vkt-tile-txt*` trước `vkt-khung`).
- Mẫu đầy đủ: `(vkt-vidu-sodo)` cho A3, `(vkt-vidu-sodo-A1)` cho A1 (sơ đồ phóng ×2, nét 0,7/0,35, khung tên giữ 160×56). Cả hai đã in kiểm tra.

**Bổ sung bắt buộc theo yêu cầu đồ án của các trường** (ĐH Bách khoa Hà Nội: sơ đồ dây chuyền vẽ *"thiết bị chính và phụ, kể các dụng cụ đo cần thiết"*, *"chú thích đầy đủ các loại thiết bị, đường ống, bơm"*, thiết bị chọn theo catalog *"ghi rõ mã hiệu"*). Vẽ gọn, nét mảnh, để không làm sai mẫu GV:

- **Dụng cụ đo** `vkt-sd-do` (vòng tròn r3,5 kèm chữ TI/PI/PDI/LI/pH): nhiệt độ khói sau lò và sau thiết bị giải nhiệt (bảo vệ túi vải), chênh áp qua lọc túi, mức bể, áp suất đầu đẩy bơm, pH bể tuần hoàn (điều khiển bơm định lượng NaOH).
- **Van** `vkt-sd-van`: trên đường đẩy của mỗi bơm và trên đường xả.
- **Dòng ra phải khép kín cân bằng vật chất:** xả cặn ở bể tuần hoàn ("Xả cặn đi xử lý", có van), bụi ra khỏi thùng chứa ("Bụi đi xử lý"), tro xỉ của lò.
- **Tháp hấp thụ vẽ phần bên trong:** lưới đỡ, lớp đệm (hình chữ nhật có chéo X), ống phân phối lỏng, bộ tách giọt (block `VKT_GV_THAPHT` đã có sẵn).
- **Chú giải** đặt trên khung tên: nét khí, nét nước/dung dịch, ký hiệu van, ký hiệu dụng cụ đo.
- **Bảng kê 4 cột** STT | Tên thiết bị | SL | Ghi chú (Thiết kế / Tính toán / Chọn catalog / Có sẵn). Khi đã chọn được thiết bị thì thay bằng mã hiệu catalog.
- Công thức hóa học (SO₂, H₂O) viết bằng `vkt-sd-mt` với `vkt-sd-cs`. Chữ cao tối thiểu 2,5 mm.

## 0. Nguồn đã đọc

| Nguồn | Loại |
|---|---|
| ISO 10628-2:2012 *Diagrams for the chemical and petrochemical industry — Graphical symbols*. Đọc bản xem trước chính thức (iteh): phần cấu trúc, nhóm 1 bồn và nhóm 2 tháp. | Tiêu chuẩn |
| CAD Schroer, bảng ký hiệu sơ đồ A0 xếp theo đúng 24 nhóm của ISO 10628-2 | Thư viện ký hiệu của hãng phần mềm CAD |
| PFD dây chuyền gạch AAC (nhà thầu Trung Quốc, song ngữ), trong hồ sơ cấp phép WV DEP (2017) | Sơ đồ thật |
| PFD xử lý tro bay Mt. Storm, ST Equipment & Technology, trong hồ sơ cấp phép WV DEP (2016) | Sơ đồ thật |
| Nevada NDEP, *Guidance Document for Process Flow Diagrams* | Hướng dẫn của cơ quan quản lý |
| PIP PIC001 (tiêu chuẩn P&ID của Process Industry Practices): chỉ đọc được mục lục, không có toàn văn | Tiêu chuẩn |

Bảng CAD Schroer **không ghi tên từng ký hiệu**. Tên ở mục 2 do mình nhận dạng theo hình dạng và nhóm ISO. Muốn trích dẫn số hiệu ký hiệu (X8xxx) trong thuyết minh thì phải đối chiếu bản ISO 10628-2 đầy đủ.

## 1. Có hai kiểu sơ đồ trong bản vẽ thật

| | **Kiểu ký hiệu** (ISO 10628 / P&ID) | **Kiểu hình vẽ đơn giản** (sơ đồ dây chuyền) |
|---|---|---|
| Ví dụ thật | P&ID nhà máy hóa chất | PFD AAC và PFD Mt. Storm (WV) |
| Thiết bị | Ký hiệu chuẩn, kích thước tương đối | Đường bao giản lược, **giữ đúng hình dạng và tỉ lệ tương đối**: silo có côn, lọc túi có phễu, cyclone có trụ và côn |
| Dùng khi | P&ID, sơ đồ có thiết bị đo, van | Sơ đồ công nghệ đồ án, hồ sơ môi trường, sơ đồ hệ thống xử lý khí |

**Đồ án ngành CNKT Hóa học thường dùng kiểu hình vẽ đơn giản**, kèm ký hiệu ISO cho van, bơm, quạt và thiết bị đo. Block `VKT_SD_*` được vẽ theo kiểu này.

## 2. Ký hiệu thiết bị theo nhóm ISO 10628-2

| Nhóm ISO | Thiết bị | Hình dạng ký hiệu |
|---|---|---|
| 1 Bồn, thùng | Bồn, bể, silo | Chữ nhật hoặc trụ, đáy chỏm hoặc côn; bồn mái côn; silo có côn và cửa xả |
| 2 Tháp có bộ phận bên trong | Tháp đĩa | Trụ có hai đáy elip, đĩa vẽ nét đứt ngang |
| | Tháp đệm, lớp cố định | Đường chéo hình **X** trong vùng đệm |
| | Lớp tầng sôi | Vùng chấm |
| 3 Thiết bị trao đổi nhiệt | Ký hiệu chung | **Vòng tròn có đường zic zắc** xuyên qua |
| | Ống chùm | Chữ nhật có các đường ống, đầu hộp phân phối |
| | Ống chữ U | Chữ nhật có ống uốn U |
| | Tấm bản | Chữ nhật có các vạch |
| | Kiểu ống lồng ống | |
| 4 Lò hơi, lò đốt, tháp làm mát kiểu khô | Nồi hơi / thiết bị sinh hơi | Chữ nhật có **vòm hơi** trên đỉnh |
| | Lò đốt | Chữ nhật có **ngọn lửa tam giác** |
| | Đuốc (flare) | Que đứng có ngọn lửa |
| | **Ống khói** | Hình thang cao, thon lên trên |
| 6 Thiết bị lọc (lỏng, khí) | Lọc nói chung | Chữ nhật có hai đường nét đứt ngang (môi trường lọc) |
| | Lọc khí có cửa xả bụi | Đáy có chữ V |
| | Lọc túi / lọc nến | Chữ T ngược bên trong |
| 8 Thiết bị tách | Thân chung | **Ngũ giác nhọn đáy** (khối chữ nhật + mũi nhọn xuống) |
| | Cyclone | Có **đường xoắn** bên trong |
| | Lọc tĩnh điện | Hai bản cực |
| | Tách ướt | Đường sóng |
| | Tách trọng lực | Mũi tên xuống |
| 15 Bơm chất lỏng | Bơm ly tâm | **Vòng tròn**; đường từ tâm hoặc chữ V chỉ hướng đẩy, miệng đẩy tiếp tuyến |
| 16 Máy nén, bơm chân không | | Vòng tròn có hai đường hội tụ |
| 17 Quạt, máy thổi | Quạt | **Vòng tròn có cánh quạt** |

Thiết bị trong đường ống (in-line), theo bảng CAD Schroer:
- **Van**: hai tam giác đối đỉnh (van chặn). Biến thể: van cầu có chấm tròn ở giữa, van bướm có đường chéo, van một chiều.
- **Van an toàn**: có lò xo.
- Phụ kiện ống: mặt bích, côn thu, ống mềm (đường sóng), lỗ thoát (vent), phễu thoát nước.

## 3. Quy ước học từ sơ đồ thật

1. **Ô ký hiệu thiết bị 2 ngăn** (PFD AAC): `[số hiệu | tên]`, có đường dẫn mảnh chỉ vào thiết bị.
   - Số hiệu theo cụm: 1.1.3, 1.1.5… tức công đoạn.thiết bị.
   - Tên song ngữ đặt hai dòng.
   - Đồ án ghi: `[1 | Lò hơi]` hoặc mã `LH-01`.
2. **Bảng chú giải (LEGEND)**: số thứ tự | ký hiệu | tên. Nội dung gồm:
   - các loại đường: đường công nghệ, đường bùn/nước thải, đường vận chuyển bột, nước, hơi;
   - các loại van: van bướm khí nén, van bướm tay, van cầu ba ngả, van chặn tay;
   - thiết bị đo: báo mức cao **H** và báo mức thấp **L** (vòng tròn nhỏ nối vào thành silo), ống thủy **LG**, lưu lượng kế.

   **Mỗi ký hiệu dùng trên sơ đồ phải có trong bảng chú giải.**
3. **Phân cấp nét**: dòng công nghệ chính **đậm** (PFD AAC: đường vận chuyển bột và bùn đậm hơn đường nước, đường hơi). Dòng nước, hơi, phụ trợ **mảnh**. Tín hiệu điều khiển **nét đứt**.
4. **Mũi tên chiều dòng** đặt trên đường ống, ở chỗ đổi hướng và trước khi vào thiết bị. **Tên dòng** đặt ở đầu và cuối đường (Nevada và cả hai PFD WV đều làm vậy): "Feed Ash from Unit 1", "Dung dịch NaOH", "Bụi", "Khí sạch".
5. **Thông số dòng ghi ngay trên đường**: PFD Mt. Storm ghi 40 tph, 1275 cfm, 750 cfm. Mẫu Nevada ghi tph cho từng băng tải. Đồ án ghi lưu lượng (m³/h hoặc kg/h), nhiệt độ, nồng độ cho các dòng chính, hoặc đánh số dòng và lập **bảng cân bằng vật chất**.
6. **Lọc bụi phụ** (lọc trên nóc silo, lọc ở điểm đổ liệu) cũng được vẽ và đánh số riêng: PFD AAC mục 1.1.8, 1.3.2, 1.3.7. Đường hút bụi về lọc vẽ **nét đứt** (Nevada: "Baghouse Flow").
7. **Ký hiệu nguồn thải** (hồ sơ môi trường): mỗi thiết bị xử lý và ống khói có mã khung đỏ `ST-S1, ST-E1, ST-C1`, tức nguồn / điểm thải / thiết bị kiểm soát. Đồ án xử lý khí có thể ghi mã điểm thải tại ống khói.
8. **Phân vùng giai đoạn**: dùng khung hai chấm gạch để khoanh nhóm thiết bị theo giai đoạn (PFD Mt. Storm: "PHASE I / PHASE II EQUIPMENT") hoặc theo cụm công đoạn.
9. **Bố trí**: dòng chính đi từ trái sang phải. Cao độ tương đối giữ đúng: silo cao, bể và bơm ở dưới cùng, ống khói cao nhất. Đường ống chỉ vẽ ngang và đứng. Thiết bị phụ (máy nén khí, máy sấy khí) đặt cạnh thiết bị dùng nó.
10. Sơ đồ **không theo tỉ lệ**: ô tỉ lệ ghi "Không tỉ lệ" hoặc "–". Khung tên đầy đủ.

## 4. Block có sẵn trong `vkt_sodo.lsp`

Kích thước tính bằng mm trên giấy (khổ A3, N = 1). Trên A1 đặt N = 1 rồi chèn với hệ số 1,4 – 2 nếu muốn ký hiệu to hơn.

| Block | Thiết bị | Điểm nối, tọa độ so với điểm chèn |
|---|---|---|
| `VKT_SD_LOHOI` | Lò hơi (vòm hơi + ngọn lửa) | khói ra (21, 18) · hơi (0, 33) · nước cấp (-20, 6) · nhiên liệu (-20, 12) |
| `VKT_SD_CYCLONE` | Cyclone | khí vào (-16, 36) · khí ra (0, 45) · bụi (0, 0) |
| `VKT_SD_LOCTUI` | Lọc bụi túi vải (pulse-jet) | khí vào (-21, 25) · khí ra (21, 43.25) · bụi (0, 0) |
| `VKT_SD_QUAT` | Quạt ly tâm | hút (-12, 0) · đẩy (11, 5.25) |
| `VKT_SD_THAPHT` | Tháp hấp thụ đệm | khí vào (-15, 9) · khí ra (0, 70) · lỏng vào (15, 47) · lỏng ra (0, -9) |
| `VKT_SD_ONGKHOI` | Ống khói cao 60 | khí vào (-10, 8) · đỉnh (0, 60) |
| `VKT_SD_TDN` | Thiết bị trao đổi nhiệt (ký hiệu chung) | ống (-11, 0) → (11, 0) · vỏ (0, ±11) |
| `VKT_SD_BOM` | Bơm ly tâm | hút (-8, 0) · đẩy (0, 9) |
| `VKT_SD_BON` | Bồn chứa 20 × 24 | |
| `VKT_SD_VAN` | Van chặn | tâm |
| `VKT_SD_MUITEN` | Mũi tên dòng | đỉnh mũi tên |
| `VKT_SD_TAG` | Ô ký hiệu 52 × 7 (`SO`, `TEN`) | |
| `VKT_SD_MUC` | Báo mức H/L | |

Layer:

| Layer | Dùng cho | Nét |
|---|---|---|
| `SD_THIETBI` | Thiết bị | 0,5 |
| `SD_DONG_CHINH` | Dòng chính | 0,5 |
| `SD_DONG_PHU` | Dòng phụ | 0,25 |
| `SD_TINHIEU` | Tín hiệu | nét đứt 0,25 |

**Cách dùng** (gọi qua `send_command`):
```
(load ".../vkt_setup.lsp") (load ".../vkt_sodo.lsp")
(vkt-setup 1) (vkt-sd-setup) (vkt-khung "A3" 1)
(vkt-sd-tb "VKT_SD_CYCLONE" 115 95 0)                       ; thiết bị
(vkt-sd-ong '((81 128) (90 128) (90 131) (99 131)) "C")    ; dòng chính + mũi tên
(vkt-sd-ong '((115 95) (115 82)) "P")                       ; dòng phụ
(vkt-sd-tag 88 222 "2" "Cyclone" 115 140)                   ; ô ký hiệu + đường dẫn
(vkt-sd-ghi 117 80 "B\\U+1EE5i" 2.5)                        ; tên dòng (chữ Việt viết bằng mã \\U+)
(vkt-pdf "A3" 1 "C:/.../so_do.pdf")
```
Quy trình: tính tọa độ điểm nối từ bảng trên (điểm chèn + độ lệch), rồi vẽ đường ống nối đúng các điểm đó. Đường dẫn của ô ký hiệu tự xuất phát từ cạnh ô gần thiết bị nhất.

## 5. Checklist sơ đồ tổng thể

- [ ] Dòng chính từ trái sang phải; đường ống chỉ ngang và đứng; các đường song song cách nhau ≥ 10 mm.
- [ ] Mỗi thiết bị có ô ký hiệu (số + tên), số khớp với bảng thiết bị.
- [ ] Mũi tên chiều dòng trên mọi đường; tên dòng ở đầu vào và đầu ra hệ thống.
- [ ] Nét đậm cho dòng chính, nét mảnh cho dòng phụ, nét đứt cho tín hiệu hoặc đường hút bụi; có bảng chú giải.
- [ ] Đủ van, bơm, quạt, thiết bị đo cơ bản (báo mức, áp kế, nhiệt kế) ở vị trí hợp lý.
- [ ] Cao độ tương đối hợp lý: ống khói cao nhất, bơm và bể ở thấp, thiết bị trên cao có đường xả xuống.
- [ ] Ghi thông số dòng chính hoặc đánh số dòng kèm bảng cân bằng vật chất.
- [ ] Ô tỉ lệ trong khung tên: "Không tỉ lệ".
