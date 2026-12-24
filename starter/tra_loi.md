# Báo cáo kiểm tra — N4 (Thủy cung mini Sóng Biếc)

## Bề rộng và chiều cao 3 thẻ (`.stat-card`)
- Ở 390 px (2 thẻ đầu cùng hàng, thẻ thứ 3 xuống dòng; padding 12 px, border 0.800 px):
  - Thẻ 1 (126 loài cá nước ngọt): rộng 145.600 px, cao 83.200 px
  - Thẻ 2 (2 lần cho cá ăn mỗi ngày): rộng 145.600 px, cao 83.200 px
  - Thẻ 3 (1 bể chạm tay): rộng 332.800 px, cao 60.800 px
- Ở 1280 px (3 thẻ cùng hàng; padding 12 px, border 0.800 px):
  - Thẻ 1 (126 loài cá nước ngọt): rộng 379.725 px, cao 60.800 px
  - Thẻ 2 (2 lần cho cá ăn mỗi ngày): rộng 379.737 px, cao 60.800 px
  - Thẻ 3 (1 bể chạm tay): rộng 379.738 px, cao 60.800 px

## Vì sao hai thẻ cùng hàng cao bằng nhau mà không cần đặt `height`?
Trong `.stats`, `flex-direction` mặc định là `row` và `align-items` giữ giá trị mặc định là `stretch`. Khi các thẻ nằm trên cùng một hàng, Flexbox tự kéo giãn các thẻ còn lại theo chiều cao của thẻ có nội dung cao nhất trong hàng đó mà không cần đặt `height` cố định.

## Tự kiểm
- `python kiem_tra.py`: đã chạy trong thư mục bài.
- W3C HTML & CSS Validator: 0 lỗi, 0 cảnh báo (HTML) / 0 lỗi (CSS).