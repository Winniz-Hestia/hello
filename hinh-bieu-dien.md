# Hình biểu diễn, tỉ lệ, chữ, vật liệu và các quy ước vẽ đơn giản

## 1. Tỉ lệ (TCVN 7286:2003 ≡ ISO 5455)

- Nguyên hình: **1:1**
- Thu nhỏ: **1:2 · 1:5 · 1:10 · 1:20 · 1:50 · 1:100 · 1:200** … (TCVN cũ còn cho phép 1:2,5; 1:4; 1:15; 1:25; 1:40; 1:75)
- Phóng to: **2:1 · 5:1 · 10:1 · 20:1 · 50:1**
- Ghi trong khung tên dạng `1:10`. Hình trích hoặc hình có tỉ lệ khác ghi ngay dưới tên hình, ví dụ `A (5:1)`.
- Kích thước luôn ghi **giá trị thật**, không phụ thuộc tỉ lệ.
- Gợi ý: chi tiết máy nhỏ dùng 1:1 hoặc 2:1; thiết bị (tháp, bồn) dùng 1:10 hoặc 1:20, kèm hình trích 1:2 hoặc 1:5; sơ đồ công nghệ ghi "Không tỉ lệ".

## 2. Chữ viết (TCVN 7284:2003 ≡ ISO 3098)

- Dãy chiều cao chữ h: **1,8 · 2,5 · 3,5 · 5 · 7 · 10 · 14 · 20 mm**.
- Chữ kiểu B: bề rộng nét chữ = h/10, dựng đứng hoặc nghiêng 75°.
- Dùng trên bản vẽ A3: chữ số kích thước 3,5; ghi chú 3,5; chữ ký hiệu hình cắt và tên hình 5; số vị trí 5–7; tiêu đề yêu cầu kỹ thuật 5.
- Trong AutoCAD dùng font **Arial** (TTF, hiển thị đủ tiếng Việt). Style `VKT_CHU` (width 0,8) cho chữ thường và kích thước; khung tên dùng `VKT_KT05` / `VKT_KT05B` (width 0,5) theo quy định Khoa.

## 3. Hình chiếu (TCVN 8-30 / ISO 128-30, 5456-2)

- Việt Nam dùng **phương pháp chiếu góc thứ nhất (phương pháp E)**: hình chiếu bằng đặt **dưới** hình chiếu đứng, hình chiếu cạnh (từ trái) đặt **bên phải**.
- Hình chiếu đứng chọn hướng thể hiện nhiều đặc trưng nhất, đặt vật ở vị trí làm việc hoặc gia công (trục nằm ngang khi tiện).
- Dùng ít hình chiếu nhất mà vẫn đủ xác định vật thể. Hạn chế nét khuất khi đã có hình cắt.
- Hình chiếu riêng phần, hình chiếu phụ (theo hướng mũi tên, ký hiệu chữ hoa) dùng cho mặt nghiêng.
- Vật đối xứng có thể vẽ **một nửa hoặc một phần tư**, giới hạn bằng trục đối xứng có hai gạch song song ngắn ở mỗi đầu.
- Vật dài, đều (trục, ống, tháp) được vẽ **cắt lìa** bằng nét dích dắc hoặc lượn sóng; kích thước vẫn ghi chiều dài thật.

## 4. Hình cắt và mặt cắt (TCVN 8-40, 8-44 / ISO 128-40, 128-44)

- **Hình cắt** thể hiện phần vật thể sau mặt phẳng cắt; **mặt cắt** chỉ thể hiện phần nằm trên mặt phẳng cắt.
- Các loại: hình cắt toàn phần; **nửa hình chiếu – nửa hình cắt** (vật đối xứng, ranh giới là trục đối xứng); hình cắt riêng phần (giới hạn bằng nét lượn sóng); hình cắt bậc; hình cắt xoay.
- Mặt cắt rời: vẽ bằng nét liền đậm, đặt trên đường kéo dài của vết cắt hoặc ở chỗ khác có ghi ký hiệu. Mặt cắt chập: đường bao vẽ bằng nét liền mảnh, chồng lên hình chiếu.
- Ghi chú: vết cắt có ký hiệu `A` ở hai đầu kèm mũi tên; tên hình cắt ghi `A-A` (không gạch dưới). Được bỏ ký hiệu khi mặt phẳng cắt trùng mặt đối xứng và hình cắt đặt đúng vị trí chiếu.
- **Không cắt dọc** (dù mặt phẳng cắt đi qua trục): trục đặc, bu lông, vít, đai ốc, vòng đệm, then, chốt, bi, con lăn, nan hoa, gân mỏng, răng bánh răng. Các chi tiết này vẫn vẽ như hình chiếu.

### Đường gạch mặt cắt (TCVN 7:1993 ký hiệu vật liệu)

- Nét liền mảnh, nghiêng **45°** so với trục chính hoặc đường bao, khoảng cách 2–10 mm tùy diện tích (thường 2–4 mm trên giấy).
- Cùng một chi tiết: **cùng hướng, cùng khoảng cách** trên mọi hình cắt. Hai chi tiết kề nhau: gạch **ngược hướng** hoặc lệch khoảng cách.
- Mặt cắt hẹp (bề dày trên giấy < 2 mm): **tô đen**, giữa các chi tiết tô đen kề nhau để khe ≥ 0,7 mm. Thường gặp ở thành thiết bị mỏng, gioăng, tấm.
- Có thể chỉ gạch dải dọc theo đường bao với diện tích lớn.

| Vật liệu | Ký hiệu | Mẫu hatch AutoCAD (gợi ý) |
|---|---|---|
| Kim loại (mọi loại) | Gạch nghiêng 45° | `ANSI31` |
| Phi kim (cao su, nhựa, gioăng, amiăng) | Gạch chéo lưới | `ANSI37` |
| Gỗ (cắt ngang thớ) | Vòng thớ gỗ | vẽ tay hoặc `AR-...` (hiếm dùng) |
| Thủy tinh, vật trong suốt | Gạch nghiêng ngắn từng nhóm 3 nét | `ANSI33` tùy chỉnh hoặc vẽ tay |
| Chất lỏng | Gạch ngang song song | `LINE` (0°) |
| Bê tông (bệ máy) | Chấm và tam giác | `AR-CONC` |
| Đất | Gạch nghiêng kèm chữ | `EARTH` |
| Vật liệu cách nhiệt (bông khoáng…) | Gạch chéo lưới hoặc lượn sóng | `ANSI37`, `INSUL` |

Tỉ lệ hatch: với `ANSI31` khoảng cách mặc định là 3,175 mm × scale. Đặt `HPSCALE` hoặc scale ≈ 0,8–1,2 × N (N = mẫu số tỉ lệ) để khoảng cách trên giấy còn 2,5–4 mm.

## 5. Hình trích (chi tiết phóng to)

Khoanh vùng trên hình gốc bằng vòng tròn nét liền mảnh và chữ hoa (`A`). Vẽ hình trích ở chỗ trống với tên `A (5:1)`, giới hạn bằng nét lượn sóng hoặc vòng tròn.

## 6. Quy ước vẽ các chi tiết tiêu chuẩn

### Ren (TCVN 0204:1993 ≡ ISO 6410)
- **Ren ngoài** (trục): đỉnh ren nét **liền đậm** (đường kính d), chân ren nét **liền mảnh** (≈ 0,85d), chân ren kéo vào tới vát mép. Trên hình chiếu từ đầu trục, chân ren là **3/4 vòng tròn nét mảnh**; không vẽ vòng vát mép.
- **Ren trong** (lỗ): đỉnh ren (D1 ≈ 0,85D) nét liền đậm, chân ren (D) nét liền mảnh (3/4 vòng trên hình chiếu đầu). Đáy lỗ khoan có góc 120°.
- Đường giới hạn ren: nét liền đậm. Ren khuất: toàn bộ vẽ nét đứt.
- **Mối ghép ren**: ren ngoài che ren trong (phần ăn khớp vẽ theo ren ngoài). Gạch mặt cắt kéo tới đường đỉnh ren.
- Ký hiệu: `M20` (ren hệ mét bước lớn), `M20×1,5` (bước nhỏ), `M20×1,5-6g` (miền dung sai), `M20-LH` (ren trái), `Tr40×7` (ren thang), `G1/2` (ren ống trụ), `R1/2` (ren ống côn).

### Bánh răng (ISO 2203)
- Vòng đỉnh: nét liền đậm. **Vòng chia: nét gạch chấm mảnh**. Vòng chân: nét liền mảnh trên hình chiếu (có thể bỏ), nét liền đậm trên hình cắt.
- Trên hình cắt dọc trục: răng **không gạch** mặt cắt. Có bảng thông số (m, z, α, x, cấp chính xác) ở góc trên bên phải.

### Ổ lăn (ISO 8826) – vẽ đơn giản
Vẽ hình chữ nhật đường bao nét liền đậm, bên trong có chữ thập đứng nét liền đậm (biểu diễn đơn giản chung). Ổ lăn không bị cắt, vòng trong và vòng ngoài gạch theo hai hướng khác nhau nếu vẽ chi tiết.

### Lò xo (ISO 2162)
Lò xo xoắn trụ: vẽ 1–2 vòng đầu và cuối, phần giữa thay bằng nét gạch chấm mảnh đi qua tâm dây. Trên sơ đồ, vẽ bằng nét liền đậm dạng zig-zag.

### Then, chốt, bu lông
- Then bằng: ghi `Then 10×8×40 TCVN…`; rãnh then trên trục có mặt cắt rời ghi `t1` và `b`; trên moay-ơ ghi `d + t2`.
- Bu lông, đai ốc trên bản vẽ lắp vẽ theo **quy ước tỉ lệ với d**: đầu bu lông cao 0,7d, đai ốc cao 0,8d, cạnh lục giác đối đỉnh 2d, vòng đệm Ø 2,2d dày 0,15d; ren hở dài 2d.
