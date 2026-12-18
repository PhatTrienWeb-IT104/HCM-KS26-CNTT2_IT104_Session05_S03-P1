
 
## 1+2:
 
| Phần chữ | Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
| 2. Tên nhà sinh hoạt | `#1d4e89` | `p`, (0, 0, 0, 1) | `rgb(29, 78, 137)` | Đúng |
| 3. "Bảng tin tuần 50" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 4. "Thứ Ba..." | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |
| 5. "Thứ Năm..." | `#a1341b` | `.note`, (0, 0, 1, 0) | `rgb(161, 52, 27)` | Đúng |
| 6. "Chủ nhật cắt điện..." | `#6a1b9a` | `#cat-dien`, (0, 1, 0, 0) | `rgb(106, 27, 154)` | Đúng |
| 7. Chữ "sơ đồ lối vào" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 8. "Liên hệ trực ban..." | `#4a4a4a` | `style=""` nội tuyến, (1, 0, 0, 0) | `rgb(74, 74, 74)` | Đúng |
| 9. Phần chữ còn lại của đoạn có "sơ đồ lối vào" | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |
 
Những chỗ dễ đoán sai:
 
- Dòng 3:dễ đoán nhầm màu của `h1 { color: #1f4e7 }` vì quy tắc này nằm cuối tệp. Khai báo đó không hợp lệ nên bị bỏ qua, màu thật là `#7a3b00`.
- Dòng 7: liên kết `a` có quy tắc riêng nên không kế thừa màu từ đoạn cha. Kế thừa chỉ xảy ra khi không có quy tắc nào khớp trực tiếp. `section p` chỉ chọn thẻ `p`, không chọn `a` bên trong.
- Dòng 5: `section p` (0, 0, 0, 2) thua `.note` (0, 0, 1, 0), vì cột lớp luôn lớn hơn mọi giá trị ở cột thẻ.
 
## 3: Khai báo bị trình duyệt bỏ qua
 
Đó là dòng 33 của `style.css`: `color: #1f4e7;` trong quy tắc `h1`.
 
Mã HEX hợp lệ phải có 3, 4, 6 hoặc 8 chữ số, còn `1f4e7` có 5 chữ số nên là giá trị không hợp lệ. Trình duyệt chỉ bỏ khai báo này, không bỏ cả quy tắc.
 
Trong ngăn Styles, dòng này bị gạch ngang và có biểu tượng cảnh báo hình tam giác vàng, với chú thích "Invalid property value".
 
## 4: Cho mọi dòng có lớp `note` cùng màu `#a1341b`, không dùng `!important`
 
Hai phần tử có lớp `note` đang sai màu: dòng cắt điện (6) và dòng liên hệ trực ban (8). Cách sửa ít dòng nhất là xóa hai khai báo đang ghi đè:
 
1. Trong `style.css`, xóa dòng `color: #6a1b9a;` của quy tắc `#cat-dien` (hoặc xóa cả quy tắc đó).
2. Trong `bang-tin.html`, xóa `style="color: #4a4a4a;"` ở thẻ `<p>` chân trang.
 
Khi đó cả ba phần tử `.note` đều nhận `#a1341b` từ quy tắc `.note`.
 
**Vì sao đổi thứ tự quy tắc không đủ:** thứ tự trong tệp chỉ phân thắng thua khi điểm độ ưu tiên bằng nhau. Ở đây `#cat-dien` có điểm (0, 1, 0, 0) cao hơn `.note` (0, 0, 1, 0), và style nội tuyến (1, 0, 0, 0) cao hơn tất cả. Dù đưa `.note` xuống cuối tệp thì nó vẫn thua cả hai.
 