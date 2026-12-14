# Đồng hồ Khoai (khoai-ban-hoc)

Web app đồng hồ để bàn tông **nâu khoai tối**, làm cho chiếc **iPhone 7 Plus dự phòng** (Safari iOS 15) đặt trên bàn học. App vừa là đồng hồ to, vừa ghi lại các **phiên học/làm việc** do người dùng tự đặt tên, cộng giờ theo ngày, tuần và tổng từ 14/12/2026, kèm **mục tiêu mỗi ngày** theo từng tên phiên với **tiến độ tuần có bù giờ**.

Giao diện theo thiết kế trên Figma Make ("Thiết kế trang Đồng hồ"), chỉ dùng màu tối, không có linh vật.

---

## 1. Nguyên tắc cốt lõi (không được phá)

1. **Không đếm ngầm.** Bấm **Bắt đầu** chỉ lưu `start = Date.now()`, bấm **Dừng** lưu `end = Date.now()`. Thời lượng = `end - start`. Đỡ tốn pin, không sai khi Safari bị treo nền hay khoá màn hình.
2. **Không hiện thời gian đang chạy (elapsed).** Màn tập trung chỉ hiện **giờ hiện tại**.
3. **Phiên đang chạy không được cộng vào tổng.** Mọi con số chỉ tính phiên đã Dừng.
4. **Hẹn giờ gắn với phiên.** Đến mốc `start + plan` thì kêu và nháy, phiên vẫn chạy tới khi bấm Dừng. Chỉ so mốc thời gian.
5. **Không cuộn dọc cả trang.** Mỗi mục vừa một màn hình, chỉ danh sách bên trong được cuộn.
6. **Ưu tiên màn ngang.** Có nút **Xoay ngang** khi máy đang dọc.
7. Giao diện tiếng Việt, chỉ một tông màu tối.

`setInterval(tick, 500)` chỉ để **vẽ lại** giờ và kiểm tra mốc hẹn giờ, không cộng dồn thời gian.

---

## 2. Cấu trúc file

```
index.html   # toàn bộ app: HTML + CSS + JS + icon PNG nhúng base64, tự chứa
README.md    # tài liệu này
icon.png     # icon 180×180 (đã nhúng sẵn trong index.html)
```

- Không build, không thư viện ngoài, không server. Mở `index.html` là chạy.
- Có bản giống hệt là **artifact trên claude.ai** để thử giao diện trước. Artifact và bản tự host **không dùng chung lịch sử phiên** (localStorage theo từng origin).
- Repo **riêng tư**.

### Cài lên iPhone

- Mở `index.html` qua một địa chỉ web (GitHub Pages hoặc host khác), trên Safari chọn **Chia sẻ > Thêm vào MH chính**. App mở toàn màn hình nhờ `apple-mobile-web-app-capable`, `status-bar-style=black-translucent`, `apple-mobile-web-app-title=Khoai`, `apple-touch-icon`.
- Màn hình luôn sáng: Cài đặt > Màn hình & Độ sáng > Tự động khóa > Không bao giờ, và cắm sạc (iOS 15 không có Wake Lock API).

---

## 3. Giao diện

`<section id="top">` là cột flex cao bằng màn hình thật (`--h`). Trên cùng là `#head` (ngày + nút `#rotb`), rồi `#tabs`, rồi 3 pane.

| Nút | `data-t` | Pane |
|---|---|---|
| Đồng hồ | `s` | `#pS` |
| Hôm nay | `d` | `#pD` |
| Tổng & mục tiêu | `g` | `#pG` |

Mục đang mở lưu ở `st.tab`. Khi có phiên chạy, hàng nút mục bị ẩn.

### 3.1 Nút Xoay ngang (`#rotb`)

- Chỉ hiện khi khung nhìn thật đang **dọc** (`html.realport`). Bấm thì `st.rot = true`: `fitH()` đổi chỗ chiều rộng/cao (`--w`, `--h`) và xoay cả `#top` 90° theo chiều kim đồng hồ (`html.rot`). Đặt máy nằm ngang, phím Home bên phải là đúng chiều. Bấm **Về dọc** để tắt.
- Bố cục ngang/dọc dùng lớp `.land` / `.port` / `.low` (ngang và cao ≤ 430px) do `fitH()` đặt, không dùng media query orientation, để đúng cả khi xoay bằng nút.
- Hạn chế: thanh trạng thái iOS và bàn phím vẫn theo chiều dọc.

### 3.2 Mục Đồng hồ (`#pS`)

- `#clock` giờ `HH:MM` rất to, giây nhỏ. `#status`: `Sẵn sàng: <tên>`.
- `#chips` tên phiên (chọn trước rồi mới Bắt đầu), `#addf` thêm tên (tối đa 30 ký tự), **Sửa** để xoá tên (không xoá phiên đã lưu).
- `#plan` **Hẹn** giờ/phút (để trống là không hẹn), `#startb` **Bắt đầu**.
- **Màn tập trung** (`body.focus`): chỉ còn giờ thật to và nút đỏ **Dừng**. Có hẹn thì hiện `<tên> · xong lúc HH:MM`. Hết giờ: `Đã đủ giờ <tên>, bấm Dừng để lưu`, 6 tiếng bíp 880 Hz và nền đỏ cam phập phồng (`body.ring`).
- Bấm **Dừng**: lưu phiên, tự chuyển sang mục **Hôm nay**.

### 3.3 Mục Hôm nay (`#pD`)

- Ngang: cột trái (60%) là `#lastc` **Phiên vừa xong** to, căn giữa, và `#tsum` tổng hôm nay gọn. Cột phải (40%) là `#tlist` danh sách phiên hôm nay nhỏ gọn như lịch sử. Dọc: xếp chồng.
- **Phiên vừa xong** = phiên kết thúc muộn nhất, nếu kết thúc hôm nay. Hiện thời lượng, khung giờ, nút tên `▾`: bấm để chọn tên khác (đổi là lưu ngay, báo `Đã đổi sang …`). **Xoá phiên này** có bước xác nhận.
- `#tsum`: tổng hôm nay, số phiên, phiên dài nhất, thanh màu chia theo tên.
- Danh sách: mới nhất ở trên. Bấm một dòng mở `#sheet` để đổi tên hoặc xoá phiên đó.
- Màn trống khi hôm nay chưa có phiên.

### 3.4 Mục Tổng & mục tiêu (`#pG`)

- 4 ô: **Hôm nay** (+ % mục tiêu ngày), **Tuần này** (+ % tuần, trung bình/ngày), **Tuần trước** (+ chênh lệch với tuần này), **Tổng từ 14/12/2026**.
- Mỗi tên phiên một dòng: thanh **Hôm nay** và **Tuần đến hôm nay**, dòng **Cả tuần**, nhãn trạng thái, thanh 7 ngày T2–CN, và `🔥 N ngày liền` khi đạt mục tiêu từ 2 ngày liền trở lên.
- **Đặt mục tiêu** mở bảng riêng `#gset`: mỗi tên một dòng `mỗi ngày [giờ] [phút]`, lưu ngay khi nhập, để trống/0 là bỏ.
- Cuối vùng cuộn: tổng từ 14/12/2026 theo từng tên.

---

## 4. Dữ liệu (localStorage)

Một khoá: **`khoai-ban-hoc-v1`**, JSON của `st`:

```js
{
  names: ['Học LLM', 'VSTEP'],
  sel: 'Học LLM',
  running: null | { name, start, plan /* ms, 0 = không hẹn */, alerted },
  sessions: [ { name, start, end } ],   // mọi phiên đã Dừng; start dùng làm id khi sửa/xoá
  tab: 's' | 'd' | 'g',
  rot: false,                            // đang bật Xoay ngang
  dgoals: { 'VSTEP': 120 },              // mục tiêu MỖI NGÀY theo tên, đơn vị phút, tự lặp lại
  goals: { '2026-12-14': { … } }         // dữ liệu cũ (mục tiêu theo từng ngày), chỉ còn để chuyển đổi
}
```

- Lần đầu chạy bản mới: nếu chưa có `dgoals`, lấy mục tiêu của ngày gần nhất trong `goals` làm mục tiêu mỗi ngày.
- Các khoá cũ `timer`, `sw`, `themeOv` bị xoá khi tải.
- `localStorage` lỗi (tab riêng tư) thì hiện cảnh báo `#warn`.
- Sự kiện `storage` đồng bộ giữa các tab.

---

## 5. Cách tính

| Hàm | Việc |
|---|---|
| `overlap(s, e, a, b)` | Phần giao của phiên `[s, e)` với `[a, b)` |
| `dayStart`, `weekStart`, `addDays`, `dayKey` | Mốc ngày, thứ Hai, cộng ngày, `'YYYY-MM-DD'` |
| `human(ms)` / `hms(ms)` / `cmp(ms)` | `2 giờ 05 phút` / `H:MM:SS` / `2g05` |
| `sumName(n, a, b)` | Tổng thời gian của tên `n` (hoặc tất cả nếu `null`) trong `[a, b)` |

- Hôm nay, tuần, tổng từ 14/12 đều cộng bằng `overlap`, phiên vắt qua nửa đêm được chia đúng. `SINCE = new Date(2026, 11, 14)`.
- **Mục tiêu tuần có bù giờ.** Với mục tiêu `g` mỗi ngày, hôm nay là ngày thứ `d` trong tuần (thứ Hai = 0):
  - Thanh tuần = `đã học trong tuần / (g × (d + 1))`.
  - **Còn nợ** = `g × d − đã học các ngày trước − max(0, hôm nay − g)`. Nghĩa là chỉ tính đủ đến hết hôm qua, phần học dư hôm nay bù vào nợ cũ. Buổi sáng không bị báo thiếu cả ngày hôm nay.
  - Nhãn: `Còn nợ … từ hôm trước` (nợ > 30 giây), `Dư …` (dư ≥ 1 phút so với cả hôm nay), `Đủ tiến độ`, hoặc `Hôm nay còn …`.
  - Ví dụ mục tiêu 2 giờ: thứ Hai 1g48, thứ Ba 2g12 → hết thứ Ba tuần đủ 100%.
- **Chuỗi ngày** = số ngày liền nhau (tính cả hôm nay nếu đã đạt) có thời gian ≥ mục tiêu.
- `% mục tiêu ngày` chung = tổng `min(hôm nay, mục tiêu)` / tổng mục tiêu.

`tick()` chạy mỗi 500 ms. Danh sách và mục tiêu chỉ vẽ lại khi dữ liệu đổi hoặc sang phút mới (`lastStatsKey`).

### Âm thanh hẹn giờ

iOS chỉ cho phát âm thanh sau một lần chạm, nên `unlockAudio()` chạy ngay lúc bấm Bắt đầu (khi có hẹn). Safari ở nền hoặc máy khoá màn hình thì không kêu.

---

## 6. Màu (tông nâu khoai tối)

Biến trong `:root`: nền `--bg #1a120c`, ô `--panel #2a1d14`, `--card #302116`, nổi `#3a2819`, viền `--line rgba(255,201,74,.14)`, chữ `--ink #f3d9a4`, phụ `--mute #a88b6e`, `--soft #d9b98c`, nhấn `#e8a93a`, caramel `--brown #c08a4e`, dừng `--red #c9533f`. Màu theo tên phiên: `.tone0` #e8a93a, `.tone1` #c08a4e, `.tone2` #e0bd7d, `.tone3` #b7683e (tên đã xoá).

### Tương thích iOS 15 Safari

Tránh: `light-dark()`, `:has()`, `dvh`/`svh`, `color-mix()`, `Array.prototype.at`, `structuredClone`, top-level `await`, `<dialog>`. JS thường, không module.

---

## 7. Giới hạn đã biết

- **Chưa kiểm tra trên iPhone thật.** Đã chạy thử bằng Chromium ở 736×414, 414×736 và chế độ Xoay ngang.
- Mất dữ liệu khi xoá dữ liệu trang web Safari, dùng tab riêng tư, hoặc Safari dọn trang lâu không mở. Bản thêm ra màn hình chính an toàn hơn. Chưa có sao lưu/xuất dữ liệu.
- Chưa xem lại được từng ngày cũ hay biểu đồ nhiều tuần.
- Hết giờ hẹn khi Safari ở nền thì không kêu. Màn hình không tự giữ sáng.

## 8. Làm tiếp

1. Sao lưu và khôi phục: xuất/nhập JSON của `khoai-ban-hoc-v1`, để chuyển giữa artifact và bản tự host.
2. Xem lại theo ngày, biểu đồ nhiều tuần.
3. Mục tiêu riêng cho từng thứ trong tuần (ví dụ nghỉ Chủ nhật).
