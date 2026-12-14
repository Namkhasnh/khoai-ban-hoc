# Đồng hồ Khoai (khoai-ban-hoc)

Web app đồng hồ để bàn có linh vật Khoai, dành cho iPhone 7 Plus (Safari iOS 15).

- Chọn hoặc tự thêm tên phiên, bấm **Bắt đầu**: màn hình chỉ còn giờ hiện tại thật to và nút **Dừng**. Bấm Dừng để quay lại xem thống kê. Nên để điện thoại xoay ngang.
- Thời gian phiên = lúc bấm Dừng trừ lúc bấm Bắt đầu, tính một lần khi bấm Dừng (không đếm ngầm).
- Lưu trên máy (localStorage, khóa `khoai-ban-hoc-v1`): phiên hôm nay, tổng giờ ngày, tuần (từ thứ Hai) và theo từng tên.

Các mục chuyển bằng nút, mỗi mục vừa một màn hình: **Đồng hồ**, **Hôm nay**, **Tổng giờ**, **Mục tiêu** (đặt số giờ cho từng tên phiên trong ngày, xem % đã làm), **Hẹn giờ**, **Bấm giờ**.

Có thêm 2 chế độ: **Hẹn giờ** (đếm ngược, đổ chuông khi hết giờ nếu trang đang mở) và **Bấm giờ** (có vòng). Cả hai chỉ lưu mốc thời gian và tính bằng phép trừ, không đếm ngầm.

`index.html` là một file duy nhất, tự chứa (CSS, JS, biểu tượng nhúng sẵn). Có thể mở trực tiếp hoặc tự host (ví dụ GitHub Pages) rồi Safari > Chia sẻ > Thêm vào MH chính để chạy toàn màn hình.

Màn hình không tự giữ sáng: tắt Tự động khóa và cắm sạc.
