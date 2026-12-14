# Đồng hồ Khoai (khoai-ban-hoc)

Web app đồng hồ để bàn có linh vật Khoai, dành cho iPhone 7 Plus (Safari iOS 15).

- Chọn hoặc tự thêm tên phiên, bấm **Bắt đầu**: màn hình chỉ còn giờ hiện tại thật to và nút **Dừng**. Bấm Dừng để quay lại xem thống kê. Nên để điện thoại xoay ngang.
- Thời gian phiên = lúc bấm Dừng trừ lúc bấm Bắt đầu, tính một lần khi bấm Dừng (không đếm ngầm).
- Lưu trên máy (localStorage, khóa `khoai-ban-hoc-v1`): phiên hôm nay, tổng giờ ngày, tuần (từ thứ Hai) và theo từng tên.

Các mục chuyển bằng nút, mỗi mục vừa một màn hình: **Đồng hồ**, **Hôm nay**, **Tổng & mục tiêu** (giờ hôm nay và tuần này của từng tên phiên; kéo xuống dưới cùng là phần "Tổng từ 14/12/2026": tổng chung và tổng từng tên phiên; % mục tiêu trong ngày; nút "Đặt mục tiêu" để nhập giờ và phút).

Lịch sử phiên lưu trong localStorage của trình duyệt, không giới hạn số phiên và không tự xoá. Xoá dữ liệu Safari hoặc dùng tab riêng tư thì mất.

Có thể hẹn trước thời lượng cho phiên (ví dụ 2 giờ học LLM): đến giờ thì kêu và nháy màn hình, phiên vẫn chạy tới khi bấm Dừng. Không hẹn thì phiên chạy tự do. Mọi thứ chỉ lưu mốc thời gian và tính bằng phép trừ, không đếm ngầm.

`index.html` là một file duy nhất, tự chứa (CSS, JS, biểu tượng nhúng sẵn). Có thể mở trực tiếp hoặc tự host (ví dụ GitHub Pages) rồi Safari > Chia sẻ > Thêm vào MH chính để chạy toàn màn hình.

Màn hình không tự giữ sáng: tắt Tự động khóa và cắm sạc.
