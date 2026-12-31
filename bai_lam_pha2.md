# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Nguyễn Đức Tài
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/dLxeUdusA4Zt

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | img { height: 300px; } (dòng 4) | Mọi bề rộng (< 768px, 768–1023px, >= 1024px): ảnh bị ép chiều cao cố định 300px kết hợp width: 100%, dễ méo/bóp tỷ lệ hoặc cắt mất nội dung nếu không có object-fit. | Thêm object-fit: cover; display: block; max-width: 100%; (hoặc dùng height: auto; / aspect-ratio nếu không bắt buộc khung cao cố định). |
| 2 | @media (min-width: 1024px) { .card { flex-basis: 33.33%; } } (dòng 16–18) bị @media (min-width: 768px) đứng sau ghi đè | Ở bề rộng >= 1024px: .card không lên 3 cột (33.33%) mà vẫn bị nhận flex-basis: 48% (2 cột/hàng) do cascade đứng sau. | Đưa khối @media (min-width: 768px) lên trước @media (min-width: 1024px), dùng flex: 0 0 48% ở 768px và flex: 0 0 33.333% ở 1024px. |
| 3 | @media (min-width: 768px) { .hero-img { width: 45%; } } (dòng 28–30) & .hero thiếu display: flex | Ở mọi bề rộng (< 768px và >= 768px): .hero thiếu display: flex nên flex-direction không có tác dụng; ở >= 768px, .hero-img chỉ đổi width: 45% mà thiếu flex / max-width / gap, dễ lệch bố cục hàng ngang. | Thêm display: flex; gap: 16px; cho .hero, đổi .hero-img ở >= 768px thành flex: 0 0 45%; max-width: 45%; (và thêm gap / flex-wrap cho container của .card nếu có). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 158.1 | không |
| 768px | 1 | 311.04 | không |
| 1280px | 1 | 486 | không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
