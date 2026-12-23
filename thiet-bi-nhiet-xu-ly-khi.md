# Bản vẽ thiết bị nhiệt và xử lý khí thải (học từ bản vẽ thật)

Phạm vi: lò hơi, thiết bị trao đổi nhiệt ống chùm, cyclone đơn và cụm cyclone, lọc bụi túi vải, tháp hấp thụ / tháp rửa khí, quạt ly tâm (quạt hút). Đọc thêm [thiet-bi-han-so-do.md](thiet-bi-han-so-do.md) cho bảng đặc tính, bảng ống nối, ký hiệu hàn.

## 0. Nguồn đã đọc (bản vẽ và tài liệu thật, không phải mô phỏng)

| Thiết bị | Nguồn | Loại tài liệu |
|---|---|---|
| Thiết bị trao đổi nhiệt | Pressure Vessel Engineering Ltd. cho H&C Heat Transfer, "Hot Oil Heater E101", bộ 7 tờ khổ B, ASME VIII-1 (pveng.com, HeatExchanger_Drawing.pdf) | Bản vẽ chế tạo thật |
| Bố trí trao đổi nhiệt | University of Missouri, *Campus wide heat exchanger details* (umsystem.edu) | Bản vẽ lắp đặt thật |
| Lò hơi ống lửa | Bosch Industrial, data sheet DA023 *UNIVERSAL steam boiler ZFR*, bản 12/2019 | Bản vẽ kích thước của hãng |
| Quạt ly tâm | Aerovent Catalog 720 (2024), Fantech *Centrifugal Fans SWSI/DWDI* (2023) | Bản vẽ kích thước của hãng |
| Lọc túi vải | US EPA *Air Pollution Control Cost Manual*, Sec. 6 Ch. 1 Baghouses; Donaldson *Dalamatic DLM* manual (trong hồ sơ cấp phép EPA Ireland); BHEL, hồ sơ thầu lọc túi silo đá vôi (2022) | Tài liệu cơ quan / hãng / hồ sơ thầu |
| Cyclone, multicyclone | J. P. Guyer, *Cyclone Collectors* (hình lấy từ sổ tay US Army TM 5-815-1) | Tiêu chuẩn thiết kế |
| Tháp hấp thụ | US EPA Cost Manual Sec. 5.2 Ch. 1 Gas Absorbers; Tri-Mer *Packed Bed Tower Scrubbers*; Mapco (Midwest Air) *Wet Scrubbers* | Tài liệu cơ quan / catalog hãng |

Không lấy được bản GA lọc túi và tháp rửa trong hồ sơ cấp phép bang Utah (máy chủ không phân giải được tên miền). Phần lọc túi, cyclone, tháp hấp thụ vì vậy dựa trên tài liệu EPA/US Army và catalog hãng, không có bản GA đầy đủ kích thước.

## 1. Quy ước chung rút ra từ bản vẽ thiết bị thật

1. **Một bộ bản vẽ, không phải một tờ.** Bộ trao đổi nhiệt E101 có 7 tờ: tờ 1 là bản vẽ tổng thể (GA); tờ 2 là cụm bên trong (ống, tấm ngăn, thanh giằng); tờ 3–5 là chi tiết; tờ 6 là chân đỡ yên ngựa. Mỗi tờ có khung tên riêng, ô "Tờ x / 7". Với đồ án A1: tờ GA thiết bị chính, các tờ chi tiết (mặt bích, chân đỡ, đáy) để riêng.
2. **Bản vẽ tổng thể (GA) luôn có:**
   - ít nhất 2 hình chiếu chính: hình chiếu đứng và hình chiếu cạnh/bằng. Lò hơi Bosch có 3 hình: trước, cạnh, sau;
   - hình trích có ghi tỉ lệ riêng ("DETAIL A, SCALE 1:12"; theo TCVN viết `A (1:5)`);
   - **bảng ống nối** (nozzle schedule), **bảng thông số thiết kế** (design data), **bảng kê** (BOM), **ghi chú / yêu cầu kỹ thuật**, bảng sửa đổi (revision).
3. **Ký hiệu ống nối:** chữ + số đặt trong **lục giác** (E101: `S1, S2, S3` phía vỏ, `T1…T4` phía ống) hoặc trong **vòng tròn** (`N1…N9`, hồ sơ BHEL). Cùng ký hiệu đó xuất hiện trên mọi hình chiếu và trong bảng ống nối. Số vị trí trong bảng kê thì dùng **vòng tròn** có đường dẫn. Hai loại không được trùng hình dạng.
4. **Bảng ống nối thật** (E101), các cột:

   | Ký hiệu | Cỡ | SL | Schedule (bề dày) | Công dụng | Kiểu mối hàn | Cỡ mối hàn | Chiều dài nhô | Kiểu bích | Cấp áp | Số vị trí BOM |
   |---|---|---|---|---|---|---|---|---|---|---|

   Với đồ án, rút gọn thành: Ký hiệu, Tên gọi (công dụng), DN, PN, kiểu bích, chiều dài nhô (mm), SL.
5. **Bảng thông số thiết kế thật** (E101), tách cột vỏ và ống:
   - tiêu chuẩn thiết kế;
   - áp suất làm việc tối đa và nhiệt độ;
   - nhiệt độ kim loại tối thiểu;
   - lượng dư ăn mòn;
   - mức chụp X-quang (RT1);
   - có/không ủ khử ứng suất (PWHT);
   - áp suất thử thủy lực;
   - dung tích;
   - khối lượng rỗng và khối lượng khi vận hành.

   Khi chuyển sang tiếng Việt: Tiêu chuẩn thiết kế (vd. TCVN 8366:2010 hoặc ASME VIII-1), P làm việc / P thiết kế, T làm việc, môi chất, hệ số bền mối hàn, lượng dư ăn mòn C, P thử thủy lực, thể tích, khối lượng rỗng / khi đầy nước.
6. **Kích thước tổng thể ghi đủ ba chiều**: dài, rộng, cao toàn bộ ("O/A"). Dùng chữ `REF` cho kích thước tham khảo (tính ra từ kích thước khác), `TYP` (điển hình) cho chi tiết lặp lại. Theo TCVN: kích thước tham khảo đặt trong ngoặc đơn, vd. `(87,50)`; chi tiết lặp ghi `4 lỗ Ø16`.
7. **Kích thước kiểu chữ cái + bảng**: catalog hãng ghi chữ (L1, B1, H1… như Bosch; A, B, C… như Aerovent/Fantech) trên hình, giá trị ở bảng theo từng model. Cách này chỉ dùng cho catalog nhiều cỡ. **Bản vẽ đồ án cho một thiết bị cụ thể phải ghi số thật.**
8. **Hướng ống nối trên mặt bằng**: vòng tròn thân thiết bị chia góc `0° / 90° / 180° / 270°` (BHEL), mỗi ống nối ghi góc phương vị và khoảng cách đến tâm.
9. **Không gian bảo trì**: bản vẽ lắp đặt ĐH Missouri gạch chéo vùng phải để trống:
   - vùng thao tác 3'-0" (≈ 900 mm);
   - vùng rút chùm ống, dài bằng chùm ống.

   Trên bản vẽ bố trí (mặt bằng phân xưởng), thể hiện vùng này bằng hatch nét mảnh hoặc nét hai chấm gạch.
10. **Biển cảnh báo** (Bosch): điện nguy hiểm, móc cẩu chỉ tại vị trí quy định, bề mặt nóng. Trên bản vẽ đồ án ghi vị trí **tai cẩu** và trọng tâm nếu thiết bị lớn.
11. **Ghi chú chung** (E101): đơn vị kích thước, yêu cầu mối hàn, làm sạch trước khi thử thủy lực, bo cạnh ống nối, mài phẳng mối hàn dưới tấm tăng cứng, độ lệch mép mối hàn giáp mối, tiêu chuẩn mặt bích, "lỗ bu lông mặt bích bố trí **đối xứng qua trục chính** (straddle)" — lỗ bu lông không nằm trên đường tâm.

## 2. Thiết bị trao đổi nhiệt ống chùm (vỏ–ống)

**Ký hiệu kiểu TEMA**: 3 chữ, lần lượt là đầu trước, kiểu vỏ, đầu sau.
- Đầu trước: `A` hộp có nắp tháo được; `B` nắp chỏm liền.
- Vỏ: `E` một lối; `F` hai lối có vách dọc; `J` chia dòng; `K` kiểu nồi đun; `X` dòng cắt ngang.
- Đầu sau:
  - `L`, `M`, `N`: vỉ ống cố định;
  - `S`: đầu nổi có vòng kẹp;
  - `T`: đầu nổi rút được;
  - `U`: ống chữ U;
  - `P`, `W`: đầu nổi kín bằng tết.
- Ví dụ:
  - `BEM`: vỉ cố định, rẻ nhất;
  - `AES`: đầu nổi, vệ sinh được ống và vỏ;
  - `BEU`: ống chữ U.

**Thành phần phải thể hiện** (theo E101):
- vỏ;
- hộp phân phối (channel) có vách ngăn chia lối;
- vỉ ống (tube sheet) dày;
- chùm ống;
- tấm ngăn (baffle) dạng viên phân;
- thanh giằng + ống cữ (tie rod, spacer);
- tấm/thanh chắn va đập tại ống nối vào phía vỏ (impingement);
- **khớp giãn nở trên vỏ** khi vỉ ống cố định và chênh nhiệt lớn;
- 2 chân đỡ yên ngựa;
- mặt bích thân, gioăng, bu lông, vít cấy;
- ống nối có tấm tăng cứng (repad) ở lỗ khoét lớn.

**Cách vẽ tờ GA**:
- Hình chiếu đứng: nằm ngang, cắt cục bộ để thấy vỉ ống và ống.
- Hình chiếu cạnh: nhìn từ đầu hộp phân phối, thấy bích và các ống nối.
- Kích thước chính:
  - chiều dài toàn bộ;
  - khoảng cách hai chân đỡ;
  - khoảng cách từ mặt bích đến từng ống nối;
  - chiều cao tâm thiết bị;
  - khoảng nhô của ống nối từ tâm;
  - đường kính vỏ.

**Tờ cụm bên trong**:
- Vẽ chùm ống giữa hai vỉ.
- Vị trí tấm ngăn ghi bằng **kích thước chuẩn chung**, tính từ mặt vỉ ống: 15,74 / 31,49 / 47,24 … in trong E101, tức bước đều.
- Ghi chú công nghệ: hàn đính đai ốc thanh giằng, ren thanh giằng vào vỉ ống.
- Bảng kê riêng cho chi tiết bên trong, ví dụ ống 1,000 × 0,11 × 96,00 lg, 104 ống.

**Chân đỡ yên ngựa** (E101, tờ 6):
- **Góc ôm 120°**, tấm lót ôm rộng hơn (132°).
- Một chân **cố định** có lỗ tròn, một chân **trượt** có lỗ ô van để vỏ giãn nở nhiệt.
- Gân tăng cứng hai bên.
- Ký hiệu hàn góc hai phía.

**Bố trí ống trên vỉ**: tam giác 30° hoặc 60° (nhiều ống, khó vệ sinh ngoài ống); vuông 90° hoặc 45° (vệ sinh cơ học được). Bước ống thường t ≥ 1,25 d_ngoài.

## 3. Lò hơi ống lửa – ống khói (3 pass)

Theo Bosch DA023:
- 3 hình chiếu: **mặt trước** (cửa buồng đảo khói, đầu đốt), **mặt cạnh**, **mặt sau** (hộp khói, ống khói ra).
- Ký hiệu trang bị bằng mã: `A01` đầu đốt, `D03` cổ nối ống khói, `D05` cửa kiểm tra, `D06` khung đế, `D08` van an toàn, `D09` van hơi chính, `D12` van xả đáy, `D13` van cấp nước + van một chiều, `D14` áp kế, rơ le áp suất, `D15` ống thủy, cảm biến mức, `D16` van xả muối. Có bảng chú giải bên dưới hình.
- Kích thước:
  - dài L1…L11, rộng B1…B4, cao H1…H3;
  - **khung đế** (L5…L10, B3);
  - cổ nối khói (L11, B4, H3).
- Khung đế bằng **thép hình chữ H (HEB 260–300, DIN 1025)**.
- Ghi chú đáng học:
  - dung sai kích thước ± 1 %;
  - chiều dày cách nhiệt: 150 mm hai đầu, 175 mm đầu sau, 100 mm thân;
  - kích thước vận chuyển nhỏ nhất (đã tháo phụ kiện);
  - kích thước lỗ đưa thiết bị vào nhà lò: H + 100 mm, B + 200 mm;
  - lối đi trên sàn thao tác cao ≥ 2 m.

Trên bản vẽ đồ án lò hơi, cần thể hiện:
- thân trụ, hai mặt sàng (vỉ ống);
- ống lò (buồng đốt) và hai lượt ống lửa;
- buồng đảo khói;
- dome hơi hoặc ống góp hơi;
- vị trí mức nước thấp nhất và cao nhất (nét gạch chấm mảnh có ghi chú);
- các ống nối theo bảng.

## 4. Cyclone đơn và cụm cyclone (multicyclone)

**Tỉ lệ kích thước chuẩn theo đường kính thân D.**

Ký hiệu:
- a, b: chiều cao, chiều rộng cửa vào;
- De: đường kính ống thoát khí;
- S: chiều sâu ống thoát cắm vào thân;
- h: chiều cao phần trụ;
- H: chiều cao tổng;
- B: đường kính cửa xả bụi.

| Kiểu | a/D | b/D | De/D | S/D | h/D | H/D | B/D |
|---|---|---|---|---|---|---|---|
| Hiệu suất cao Stairmand | 0,5 | 0,2 | 0,5 | 0,5 | 1,5 | 4,0 | 0,375 |
| Hiệu suất cao Swift | 0,44 | 0,21 | 0,4 | 0,5 | 1,4 | 3,9 | 0,4 |
| Thông dụng Lapple | 0,5 | 0,25 | 0,5 | 0,625 | 2,0 | 4,0 | 0,25 |

Kiểm chứng: hình US Army (TM 5-815-1) cho cyclone hiệu suất cao ghi:
- cửa vào 0,5D × 0,2D, ống ra 0,5D;
- trụ 1,5D, côn 2,5D;
- vận tốc vào 50–70 ft/s (15–21 m/s);
- D < 3 ft (≈ 0,9 m);
- tổn thất áp 2–6 in H₂O (0,5–1,5 kPa).

Khớp với cột Stairmand.

**Bản vẽ cyclone cần có**:
- hình chiếu đứng có cắt để thấy ống thoát cắm sâu S;
- **hình chiếu bằng** thấy cửa vào tiếp tuyến (cuộn xoắn) và chiều xoáy;
- mặt bích cửa vào chữ nhật a × b, ống ra tròn De;
- côn, cửa xả bụi;
- **van xả kín**: van quay (rotary valve) hoặc van lật kép. Hệ chạy áp âm thì phễu và van phải kín khí;
- chân đỡ hoặc tai treo;
- cửa kiểm tra.

**Cụm cyclone (multiclone)**, theo US Army:
- nhiều ống cyclone nhỏ D = 6–12 in (150–300 mm) đặt song song;
- **cánh hướng dòng dọc trục** (axial vanes) ở đầu mỗi ống;
- **hai tấm sàng**: tấm dưới giữ ống cyclone, tấm trên giữ ống thoát khí;
- buồng phân phối khí vào chung, buồng khí ra chung, **phễu bụi chung**;
- lưu lượng 30 000–100 000 ft³/min, Δp 3–6 in H₂O.

Vẽ:
- mặt bằng bố trí lưới ống (hàng × cột, bước ống);
- hình cắt đứng qua một hàng ống;
- phễu chung với góc nghiêng;
- cửa xả.

**Phễu bụi** (US Army): kín khí, đủ lớn để mức bụi không chạm miệng xả cyclone; dạng côn hoặc tháp chóp; có xả liên tục và báo mức (bin level alarm).

## 5. Lọc bụi túi vải (baghouse), kiểu giũ bụi khí nén (pulse-jet)

**Cấu tạo theo thứ tự từ trên xuống** (EPA, Donaldson, CECO Flex-Kleen):
1. **Buồng khí sạch** (clean air plenum), có nắp hoặc cửa thăm để rút túi từ trên.
2. **Ống thổi** (blow pipe) có lỗ hoặc vòi phun thẳng tâm mỗi túi, đôi khi kèm ống venturi.
3. Ống góp khí nén, **van màng** (diaphragm valve), van điện từ, bộ điều khiển theo thời gian hoặc chênh áp.
4. **Tấm sàng túi** (tube sheet), khoét lỗ theo lưới.
5. **Túi lọc + khung xương** (cage) trong buồng khí bẩn; khí đi từ ngoài vào trong túi.
6. Cửa khí vào (thường ở phễu hoặc thân dưới), có tấm chắn phân phối.
7. **Phễu** dạng tháp chóp hoặc máng: **góc vách ≥ 60°** so với phương ngang (thông số GA của hồ sơ Utah, đọc từ kết quả tìm kiếm). Có búa rung hoặc đệm khí, sấy phễu nếu khí ẩm.
8. **Van quay hoặc vít tải** xả bụi.
9. Khung đỡ, thang, sàn thao tác, lan can.

Số liệu tham khảo (EPA):
- túi pulse-jet đường kính 4½–6 in (≈ 115–150 mm), khung xương dài 8–20 ft;
- lọc túi giũ ngược (reverse-air) có túi Ø 1 ft × 30 ft;
- lọc chia **ngăn** (compartment) để giũ hoặc bảo trì từng ngăn.

Dữ liệu catalog EPA và Donaldson:
- vỏ thép tấm chịu chân không đến −500 mmH₂O;
- túi dạng tấm dẹt dài 1,5 m hoặc 1,0 m.

Hồ sơ BHEL:
- lọc đặt trên nóc silo, khung đế 1900 × 1900 mm;
- **mặt bằng định vị** trên vòng tròn silo có góc 0/90/180/270°, ống nối `N1…N9`.

**Bản vẽ GA lọc túi cần có**:
- hình chiếu đứng mặt trước + cạnh;
- mặt bằng thấy **lưới túi**: số hàng × số túi/hàng, bước túi, ống thổi theo từng hàng;
- hình cắt đứng thấy túi, khung xương, tấm sàng, ống thổi;
- cao độ (EL.) các mặt: đáy phễu, mặt bích vào, tấm sàng, mặt nóc;
- chiều cao rút túi phía trên: ≥ chiều dài túi nếu rút từ trên;
- bảng đặc tính:
  - lưu lượng (m³/h);
  - nhiệt độ;
  - số túi, kích thước túi, vật liệu túi;
  - diện tích lọc (m²);
  - tỉ số khí/vải (m/min);
  - Δp;
  - áp suất khí nén.

Túi vẽ **giản lược**: vẽ đủ vài túi đầu và cuối hàng, các túi còn lại vẽ đường tâm (nét gạch chấm mảnh) và ghi số lượng.

## 6. Tháp hấp thụ / tháp rửa khí đệm (packed tower)

**Thành phần** (EPA Fig. 1.1 và danh mục tính giá EPA):
- thân tháp;
- cửa khí vào (dưới), khí ra (đỉnh);
- **bộ tách sương** (mist eliminator) ở đỉnh;
- **bộ phân phối lỏng** (ống nhánh có vòi phun hoặc máng);
- tấm chặn đệm;
- **lớp đệm** (đệm rời hoặc đệm cấu trúc);
- **bộ phân phối lại** giữa hai lớp đệm;
- **lưới đỡ đệm**;
- **bể chứa đáy** (sump) có ống xả, tràn và ống hút bơm tuần hoàn;
- sàn thao tác, thang.

**Quy tắc kích thước** (EPA):
- Đường kính tháp **≥ 15 lần** cỡ hạt đệm.
- Chiều cao tháp tính gần đúng: **H_tháp = 1,40·H_đệm + 1,02·D + 2,81 ft**. Công thức tuyến tính, đổi sang mét thì hằng số là 0,86 m. Áp dụng cho D = 2–12 ft (0,6–3,7 m) và H_đệm = 4–12 ft (1,2–3,7 m).
- Tri-Mer: chiều cao ước tính đã gồm bể đáy chứa **≥ 1,5 lần lưu lượng tuần hoàn** (tính theo phút lưu lượng) và lớp đệm 5 ft. Ví dụ tháp Ø 1,2 m (4'-0") cao ≈ 4,4 m (14'-6").
- Vật liệu cho môi trường ăn mòn: PP, FRP, PVC (Tri-Mer, Mapco); thép không gỉ khi nhiệt độ cao.

**Bản vẽ tháp cần có**:
- hình chiếu đứng cắt dọc, cắt lìa phần đệm nếu tháp cao;
- **cao độ từng bộ phận**: đáy, mức chất lỏng, cửa khí vào, lưới đỡ, mặt đệm, bộ phân phối, bộ tách sương, cửa khí ra;
- **cửa người chui / cửa nạp và tháo đệm** (Mapco: cửa nạp đệm, cửa tháo đệm, cửa rút tấm tách sương);
- mặt bằng định hướng ống nối;
- hình trích: lưới đỡ đệm, bộ phân phối lỏng, mối ghép bích thân;
- bảng đặc tính, gồm loại đệm, kích thước đệm và chiều cao mỗi lớp.

Lớp đệm vẽ trên hình cắt bằng **ký hiệu vật liệu rời** (chấm hoặc vòng nhỏ rải đều, nét mảnh) giới hạn giữa lưới đỡ và tấm chặn, **không** gạch mặt cắt 45°.

## 7. Quạt ly tâm (quạt hút, quạt ID)

**Quy ước AMCA**, dùng trong catalog Aerovent và Fantech:
- **Chiều quay CW / CCW** (Fantech ghi CW / ACW) xác định khi **nhìn từ phía truyền động**, kể cả quạt hai cửa hút.
- **Vị trí miệng thổi**: Fantech ghi góc 0, 45, 90, 135, 180, 225, 270°, vd. `CW.90`. Aerovent ghi bằng chữ:

  | Mã | Hướng miệng thổi |
  |---|---|
  | THD | ngang phía trên |
  | UBD | thổi thẳng lên |
  | DBD | thổi thẳng xuống |
  | TAU / TAD | xiên trên, hướng lên / hướng xuống |
  | BAU | xiên dưới hướng lên |
  | BHD | ngang phía dưới |

  Ví dụ `CW THD`.
- **Kiểu truyền động (Arrangement)**:

  | Arrangement | Kết cấu |
  |---|---|
  | 1 | bánh công tác treo đầu trục, 2 ổ trên giá |
  | 3 | ổ đỡ hai bên vỏ |
  | 4 | bánh công tác lắp thẳng trục động cơ |
  | 8 | như 1, có giá kéo dài để nối khớp trực tiếp với động cơ |
  | 9 | như 1, động cơ đặt trên giá ổ, truyền đai |

  Quạt hai cửa hút (DWDI) thường dùng Arrangement 3 hoặc 7.
- Ký hiệu thường gặp: `SWSI` = một cửa hút, `DWDI` = hai cửa hút.

**Bản vẽ kích thước quạt** (Aerovent, Arr. 9):
- hình chiếu nhìn theo trục, thấy vỏ xoắn ốc;
- hình chiếu cạnh, thấy cửa hút, trục, ổ, động cơ;
- **mặt bằng móng** có tim trục, tim vỏ quạt, lỗ bu lông móng;
- các kích thước:
  - tâm trục đến mặt móng;
  - mặt bích miệng thổi (kích thước trong + lỗ bu lông);
  - đường kính ngoài cửa hút;
  - đường kính trục, rãnh then;
  - chiều dày vỏ xoắn và vách bên (gauge).
- Ghi chú: "kích thước không dùng để thi công; bản vẽ được chứng nhận (certified) cấp theo yêu cầu".

Trên bản vẽ đồ án cần thêm:
- **ống nối mềm** (khớp nối vải) ở cửa hút và cửa thổi;
- **đệm chống rung** dưới khung đế;
- che chắn dây đai;
- van điều chỉnh lưu lượng (damper) ở cửa hút.

Quạt hút sau lọc bụi phải đặt **sau** thiết bị lọc, tức phía khí sạch; ghi rõ nhiệt độ khí.

## 8. Bản vẽ hệ thống xử lý khí thải (lắp đặt tổng thể)

Thứ tự điển hình: chụp hút → ống dẫn → (cyclone tách thô) → lọc túi hoặc tháp hấp thụ → quạt hút → ống khói.

- **Hình chiếu đứng hệ thống**:
  - mỗi thiết bị vẽ đường bao đúng tỉ lệ;
  - ống dẫn vẽ hai nét, ghi Ø hoặc a × b;
  - **mũi tên chiều khí**;
  - cao độ tâm ống, cao độ đỉnh ống khói;
  - mặt nền ±0,000.
- **Mặt bằng**: vị trí thiết bị, khoảng cách tim–tim, móng, lối đi, **vùng bảo trì** (rút túi, rút chùm ống, thay đệm).
- Khác với sơ đồ công nghệ (không tỉ lệ, ký hiệu ISO 10628), bản vẽ lắp đặt **theo tỉ lệ** (1:20 – 1:50 trên A1).
- Bảng thiết bị: ký hiệu, tên, số lượng, thông số chính (lưu lượng, Δp, công suất động cơ).

## 9. Tỉ lệ và khổ giấy gợi ý cho đồ án

| Bản vẽ | Khổ | Tỉ lệ thường dùng |
|---|---|---|
| Tháp hấp thụ cao 6–12 m | A1 | 1:20 – 1:50; hình trích 1:5 – 1:10 |
| Cyclone D 0,3–1 m | A3 / A1 | 1:10 – 1:20 |
| Lọc túi | A1 | 1:20 – 1:30 |
| Thiết bị trao đổi nhiệt dài 2–6 m | A1 | 1:10 – 1:20 |
| Quạt ly tâm | A3 | 1:10 |
| Hệ thống lắp đặt | A1 | 1:50 – 1:100 |

## 10. Checklist riêng cho thiết bị

- [ ] Có ít nhất 2 hình chiếu + mặt bằng định hướng ống nối (0/90/180/270°).
- [ ] Mọi ống nối có ký hiệu (khung lục giác hoặc chữ cái) trùng khớp giữa các hình chiếu và **bảng ống nối**.
- [ ] Có **bảng đặc tính kỹ thuật** (P, T, môi chất, vật liệu, thể tích hoặc lưu lượng, P thử).
- [ ] Ghi đủ kích thước tổng thể, cao độ từng ống nối hoặc từng bộ phận, khoảng cách chân đỡ, kích thước bu lông móng.
- [ ] Thiết bị nằm ngang: một chân đỡ cố định, một chân trượt (lỗ ô van).
- [ ] Cyclone, lọc túi: phễu ≥ 60°, van xả kín, cửa kiểm tra.
- [ ] Tháp: cửa người chui hoặc cửa nạp/tháo đệm, bộ tách sương, bộ phân phối lỏng, lưới đỡ.
- [ ] Quạt: ghi chiều quay, vị trí miệng thổi, kiểu truyền động, khớp nối mềm, chống rung.
- [ ] Các phần tử lặp (ống, túi, đĩa, đệm) vẽ giản lược + ghi số lượng.
- [ ] Không chép số liệu catalog của hãng làm số liệu thiết kế: kích thước phải lấy từ tính toán trong thuyết minh.
