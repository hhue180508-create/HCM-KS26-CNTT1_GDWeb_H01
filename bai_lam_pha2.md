# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Nguyễn Thị Hồng Huệ
- **Lớp:**CNTT1
- **Link repository:**https://github.com/hhue180508-create/HCM-KS26-CNTT1_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |height: 300px; và width: 100%; |Ở mọi bề rộng, ảnh có thể bị kéo méo, không giữ đúng tỉ lệ ban đầu. |Đổi thành max-width: 100%; và height: auto;. |
| 2 |@media (min-width: 768) |Từ 768px trở lên, Media Query không hoạt động. Header không chuyển ngang, thẻ không chuyển thành 2 cột. |Thêm đơn vị px: @media (min-width: 768px). |
| 3 |Đặt @media (min-width: 1024px) trước @media (min-width: 768px) |Từ 1024px trở lên, quy tắc 48% ghi đè 31%, khiến chỉ bố trí được 2 thẻ thay vì 3 thẻ mỗi hàng. |Đưa Media Query 768px lên trước 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| 351px|không |
| 768px |2 |368,64px |không |
| 1280px |3 |396,8px |không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
