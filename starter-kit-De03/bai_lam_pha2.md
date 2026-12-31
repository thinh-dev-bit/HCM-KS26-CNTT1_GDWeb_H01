# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:**Trịnh Phú Thịnh
- **Lớp:**HCM_KS26-CNTT1
- **Link repository:**https://github.com/thinh-dev-bit/HCM-KS26-CNTT1_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
1. https://share.gemini.google/CRAV4k0G0oIM
2. https://share.gemini.google/lfcqIlWzC3RJ
3. https://share.gemini.google/wlPOlDuJNlDz

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [X] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [X] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 3–4: `width: 100%; height: 300px;` (trong `img`) | Ở **mọi bề rộng màn hình** (từ mobile đến desktop), mọi ảnh đều bị ép chiều rộng 100% và chiều cao cố định `300px`, khiến ảnh bị méo, biến dạng tỷ lệ gốc hoặc vỡ nét. | Đổi thành `max-width: 100%; height: auto;` để ảnh tự co giãn vừa khung chứa mà vẫn giữ đúng tỷ lệ gốc. |
| 2 | Dòng 19: `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối media query. Ở bề rộng **từ 768px trở lên** (tablet và desktop), `.hero` và `.card` vẫn xếp dọc (`column`), còn `.hero-img` vẫn chiếm 100% thay vì 45%. | Thêm đơn vị `px`: sửa thành `@media (min-width: 768px)`. |
| 3 | Dòng 35: `flex-basis: 50%;` (trong `@media (min-width: 1024px)`) | Ở bề rộng **từ 1024px trở lên** (desktop), khi container có `gap` và `flex-wrap: wrap`, tổng chiều rộng 2 thẻ cộng khoảng cách sẽ lớn hơn 100% (`50% + 50% + gap > 100%`). Thẻ thứ 2 bị rớt xuống dòng dưới, nên mỗi hàng chỉ hiện **1 thẻ** thay vì 2 thẻ như yêu cầu. | Giảm xuống `flex-basis: 48%;` hoặc trừ khoảng cách bằng `calc()`, ví dụ `flex-basis: calc(50% - 12px);` (tùy giá trị `gap` của container). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 336.6px | Không |
| 768px | 1 | 676.8px | Không |
| 1280px | 2 | 546.05px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số thẻ mỗi hàng (1 / 1 / 2) và tình trạng không cuộn ngang đạt yêu cầu, nhưng chiều rộng thẻ bị hụt nhẹ so với 90% viewport và ảnh trong `.card` đè lên chữ ở cả 3 kích thước. Nguyên nhân: dấu `.` thừa sau `}` ở dòng 6 `style.css` làm trình duyệt bỏ qua quy tắc `body { margin: 0; }` (còn lề mặc định 8px hai bên), đồng thời `.card-img` đang đặt nhầm `position: absolute` thay vì `position: relative` nên ảnh bị tách khỏi luồng Flexbox của thẻ.