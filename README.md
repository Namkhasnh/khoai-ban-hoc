# Đồng hồ Khoai (khoai-ban-hoc)

Web app đồng hồ để bàn có linh vật **Khoai** (củ khoai lang tím vẽ bằng SVG), làm cho chiếc **iPhone 7 Plus dự phòng** (Safari iOS 15) đặt trên bàn học. App vừa là đồng hồ to, vừa ghi lại các **phiên học/làm việc** do người dùng tự đặt tên, rồi cộng giờ theo ngày, tuần và tổng từ 14/12/2026, kèm **mục tiêu trong ngày** theo từng tên phiên.

Tài liệu này mô tả đầy đủ app hiện tại để có thể làm tiếp bằng Claude Code. Giao diện hiện là bản đơn giản, chủ ý để chỉnh lại sau.

---

## 1. Nguyên tắc cốt lõi (không được phá)

1. **Không đếm ngầm.** App không có bộ đếm thời gian chạy nền nào. Lúc bấm **Bắt đầu** chỉ lưu mốc `start = Date.now()`. Lúc bấm **Dừng** lưu `end = Date.now()`. Thời lượng phiên = `end - start`, tính bằng phép trừ. Mục đích là đỡ tốn pin và không sai khi Safari bị treo nền hay máy khoá màn hình.
2. **Không hiện đồng hồ đếm giờ (elapsed) khi đang làm.** Màn hình tập trung chỉ hiện **giờ hiện tại** trong ngày. Khánh không muốn thấy số phút đang chạy.
3. **Phiên đang chạy không được cộng vào tổng.** Mọi con số tổng chỉ tính các phiên đã bấm Dừng.
4. **Hẹn giờ gắn với phiên**, không phải tính năng riêng. Có thể hẹn trước thời lượng (ví dụ 2 giờ học LLM). Đến mốc `start + plan` thì kêu và nháy màn hình, nhưng phiên vẫn chạy tới khi bấm Dừng mới lưu. Việc "đến giờ chưa" cũng chỉ là so mốc thời gian, không đếm.
5. **Không cuộn dọc cả trang.** Mỗi mục vừa đúng một màn hình. Chỉ có vùng danh sách bên trong mục được cuộn.
6. **Ưu tiên màn hình xoay ngang.**
7. Giao diện tiếng Việt.

`setInterval(tick, 500)` trong code chỉ để **vẽ lại** giờ hiện tại trên màn hình và kiểm tra mốc hẹn giờ. Nó không cộng dồn thời gian.

---

## 2. Cấu trúc file

```
index.html   # toàn bộ app: HTML + CSS + JS + biểu tượng PNG nhúng base64, một file tự chứa
README.md    # tài liệu này
```

- Không có build, không có thư viện ngoài, không có server. Mở trực tiếp `index.html` là chạy.
- Có một bản giống hệt đang chạy dưới dạng **artifact trên claude.ai** (link riêng của Khánh). Bản artifact và bản tự host từ file này là **hai nơi khác nhau, lịch sử phiên không dùng chung** (localStorage theo từng origin).
- Repo này để **riêng tư**. Chưa bật GitHub Pages.

### Chạy và cài lên iPhone

- Mở `index.html` qua một địa chỉ web (tự host, ví dụ GitHub Pages hay máy chủ riêng, tuỳ Khánh chọn), rồi trên Safari chọn **Chia sẻ > Thêm vào MH chính**. App mở toàn màn hình nhờ các thẻ `apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style=black-translucent`, `apple-mobile-web-app-title=Khoai`, và icon `apple-touch-icon` (PNG 180×180 nhúng sẵn).
- Để màn hình luôn sáng: Cài đặt > Màn hình & Độ sáng > Tự động khóa > Không bao giờ, và cắm sạc. App không tự giữ sáng màn hình (iOS 15 không có Wake Lock API).

---

## 3. Giao diện

Toàn bộ nằm trong `<section id="top">`, là một cột flex có chiều cao bằng chiều cao thật của màn hình (`--h`, xem mục 6).

Thứ tự từ trên xuống:

1. `#date`: thứ và ngày, ví dụ `Thứ Hai, 14/12/2026`.
2. `#khoai`: linh vật SVG ở góc phải trên, chỉ hiện ở mục Đồng hồ.
3. `#tabs`: hàng nút chọn mục.
4. Ba "pane" (`.pane`), mỗi lúc chỉ hiện một.
5. `#rot`: dòng nhắc "Xoay ngang điện thoại để đồng hồ to hơn", chỉ hiện khi máy đang dọc.

### 3.1 Hàng nút mục `#tabs`

Ba nút **chia đều chiều ngang** (`flex:1 1 0`), không bao giờ phải kéo ngang, kể cả màn hình hẹp khoảng 360px:

| Nút | `data-t` | Pane |
|---|---|---|
| Đồng hồ | `s` | `#pS` |
| Hôm nay | `d` | `#pD` |
| Tổng & mục tiêu | `g` | `#pG` |

- Mục đang chọn lưu vào `st.tab`, nên mở lại app vẫn ở mục cũ.
- Khi đang có phiên chạy, hàng nút bị ẩn và bấm vào không có tác dụng (luôn ở mục Đồng hồ).
- Dữ liệu cũ có `tab: 'm'` (mục Mục tiêu trước đây) được tự đổi thành `'g'`. Giá trị lạ khác thì về `'s'`.

### 3.2 Mục Đồng hồ (`#pS`), lúc chưa chạy

- `#clock`: giờ hiện tại `HH:MM` cỡ rất to, số giây nhỏ bên cạnh (`<small>`). Chữ mảnh (font-weight 200), số đều nhau (`tabular-nums`).
- `#status`: `Sẵn sàng: <tên phiên đang chọn>`, hoặc `Thêm một tên phiên để bắt đầu` khi chưa có tên nào.
- `#chips`: các **tên phiên** dạng nút bo tròn, cuộn ngang được nếu nhiều. Chip đang chọn tô màu hổ phách. **Chọn tên trước rồi mới bấm Bắt đầu.** Mặc định có sẵn `Học LLM` và `VSTEP`.
- `#addf`: ô `#newname` (tối đa 30 ký tự) cùng nút **Thêm** để tự thêm tên phiên. Tên trùng không thêm lần hai. Thêm xong thì tên mới được chọn luôn.
  - Nút **Sửa** (`#editb`): bật chế độ sửa, mỗi chip hiện dấu `×` để xoá tên. Bấm **Xong** để tắt. Xoá tên **không xoá** các phiên đã lưu của tên đó.
- `#btns`:
  - `#plan`: **Hẹn** `[giờ]` `[phút]`, hai ô số (`#planH` 0–12, `#planM` 0–59). Để trống là phiên tự do, không hẹn.
  - `#startb` **Bắt đầu** (màu hổ phách). Bị khoá khi chưa chọn tên.
- `#warn`: báo đỏ nếu trình duyệt không cho lưu (ví dụ tab riêng tư).

Khi máy dọc, ô Hẹn xuống một dòng riêng phía trên nút. Khi máy ngang, chips và ô thêm tên nằm cùng một hàng, còn nút ở hàng dưới.

### 3.3 Màn hình tập trung (đang có phiên)

Bấm Bắt đầu thì `body` nhận class `focus`:

- Ẩn hết: ngày, Khoai, hàng nút mục, chips, ô thêm tên, ô Hẹn, nút Bắt đầu.
- Chỉ còn **giờ hiện tại thật to** (khi ngang, cỡ chữ `min(20vw, 60% chiều cao)`) và nút đỏ **Dừng** (`#endb`) ở giữa.
- Dòng trạng thái `#status`:
  - Phiên **không hẹn**: ẩn hẳn (`body.noplan`), màn hình chỉ có đồng hồ và nút Dừng.
  - Phiên **có hẹn**, chưa tới giờ: `<tên> · xong lúc HH:MM`.
  - Đã tới giờ: `Đã đủ giờ <tên>, bấm Dừng để lưu`. Kèm 6 tiếng bíp 880 Hz (WebAudio) và nền nháy đỏ (`body.ring`). Với người bật "giảm chuyển động" thì nền chỉ đỏ, không nháy.
- Tải lại trang giữa chừng vẫn giữ phiên (lưu trong `st.running`). Nếu lúc mở lại đã quá giờ hẹn thì chỉ đổi chữ trạng thái, không kêu.

Bấm **Dừng**:
1. Lưu phiên `{name, start, end}` vào `st.sessions`.
2. Xoá `st.running`, xoá ô Hẹn, tắt nháy.
3. Tự chuyển sang mục **Hôm nay** để xem ngay thông số.

### 3.4 Linh vật Khoai (`#khoai`)

SVG 120×140: củ khoai tím có hai lá xanh.
- **Chưa chạy**: mắt nhắm, có chữ "z z" nhấp nháy (đang ngủ).
- **Đang chạy** (class `run`): mắt mở, má hồng, miệng cười, lấp lánh màu hổ phách, thân đổi màu và nhún lên xuống. Nhưng trong màn hình tập trung, Khoai bị ẩn.
- Tôn trọng `prefers-reduced-motion`.

### 3.5 Mục Hôm nay (`#pD`)

- Tiêu đề `Phiên hôm nay` với tổng hôm nay (`#tday2`).
- `#list`: các phiên có giao với hôm nay, mới nhất ở trên. Mỗi dòng có tên, giờ `HH:MM – HH:MM`, và thời lượng `H:MM:SS`. Danh sách cuộn bên trong nếu dài.
- `#tip`: nhắc cách để màn hình luôn sáng.
- Chỉ hiện phiên **hôm nay**. Hiện chưa có màn xem lại các ngày trước.

### 3.6 Mục Tổng & mục tiêu (`#pG`)

**Phía trên, cố định:**
- `#tot`: hai ô.
  - **Hôm nay**: `#tday`, kèm dòng `#gAll`, ví dụ `83% mục tiêu (1 giờ 30 phút)` hoặc `Chưa đặt mục tiêu`.
  - **Tuần này (từ thứ Hai)**: `#tweek`.
- Tiêu đề `Theo tên phiên, hôm nay` và nút **Đặt mục tiêu** (`#gEdit`).

**Vùng cuộn được (`.fill`):**
- `#goals`: mỗi tên phiên một dòng (`.grow`), lưới 3 cột:
  1. Tên phiên.
  2. Thanh tiến độ hôm nay so với mục tiêu (màu hổ phách). Khi bấm **Đặt mục tiêu** (class `editg` trên `#pG`), thanh được thay bằng hai ô **giờ** và **phút**, ví dụ 2 giờ 30 phút. Bấm **Xong** để quay về thanh.
  3. Chữ: `1 giờ 15 phút / 1 giờ 30 phút · 83%`, dòng dưới là `tuần 1 giờ 15 phút`. Đạt từ 100% trở lên thì chữ đổi màu hổ phách. Chưa đặt mục tiêu thì chỉ hiện số giờ hôm nay.
  - Danh sách tên = `st.names`, cộng thêm tên đã bị xoá nhưng còn phiên trong tuần này hoặc từ 14/12/2026 (biến `gNames`).
- `#allsec`: kéo xuống **dưới cùng** là phần **Tổng từ 14/12/2026**.
  - Tổng chung (`#tall`) ở tiêu đề.
  - `#allnames`: tổng của từng tên phiên, xếp từ nhiều đến ít.

Mục tiêu nhập xong lưu ngay, không cần nút Lưu. Để cả hai ô bằng 0 hoặc trống là bỏ mục tiêu. Tối đa 24 giờ.

---

## 4. Dữ liệu (localStorage)

Một khoá duy nhất: **`khoai-ban-hoc-v1`**, giá trị JSON của biến `st`:

```js
{
  names: ['Học LLM', 'VSTEP'],      // tên phiên người dùng tự thêm, theo thứ tự hiện
  sel: 'Học LLM',                   // tên đang chọn
  running: null | {                 // phiên đang chạy
    name: 'Học LLM',
    start: 1797230000000,           // ms, Date.now() lúc bấm Bắt đầu
    plan: 7200000,                  // ms hẹn trước, 0 = không hẹn
    alerted: false                  // đã báo hết giờ chưa
  },
  sessions: [                       // mọi phiên đã Dừng, không giới hạn, không tự xoá
    { name: 'Học LLM', start: 1797230000000, end: 1797237200000 }
  ],
  tab: 's' | 'd' | 'g',             // mục đang mở
  goals: {                          // mục tiêu theo ngày (giờ máy), đơn vị PHÚT
    '2026-12-14': { 'Học LLM': 150, 'VSTEP': 90 }
  }
}
```

- Mỗi ngày mới có khoá ngày mới trong `goals`, nên mục tiêu tự về trống mỗi ngày. Mục tiêu ngày cũ vẫn giữ trong dữ liệu.
- Lúc tải, các khoá cũ `timer` và `sw` (của tab Hẹn giờ/Bấm giờ riêng trước đây, đã bỏ) bị xoá.
- Nếu `localStorage` lỗi (tab riêng tư, bị chặn) thì `canSave = false` và hiện cảnh báo `#warn`. App vẫn chạy nhưng tải lại trang sẽ mất phiên.
- Sự kiện `storage` giúp hai tab cùng mở tự đồng bộ.

---

## 5. Cách tính

Các hàm chính trong `<script>`:

| Hàm | Việc |
|---|---|
| `overlap(s, e, a, b)` | Độ dài phần giao của phiên `[s, e)` với khoảng `[a, b)` |
| `dayStart(t)` | 0 giờ của ngày chứa `t` (giờ máy) |
| `weekStart(t)` | 0 giờ thứ Hai của tuần chứa `t` |
| `dayKey(t)` | `'YYYY-MM-DD'` để tra `goals` |
| `human(ms)` | `0 phút`, `45 giây`, `25 phút`, `2 giờ 05 phút` |
| `hms(ms)` | `H:MM:SS`, dùng ở danh sách Hôm nay |
| `hm(t)` | `HH:MM` |

- **Hôm nay** = tổng `overlap(start, end, 0h hôm nay, 0h ngày mai)`. Phiên vắt qua nửa đêm được chia đúng phần cho mỗi ngày.
- **Tuần này** = tổng `overlap` từ 0h thứ Hai tới 0h ngày mai.
- **Tổng từ 14/12/2026** = tổng `overlap(start, end, SINCE, Infinity)`, với `SINCE = new Date(2026, 11, 14).getTime()`. Phiên thử trước ngày đó **không tính**. Muốn đổi mốc thì sửa hằng `SINCE`.
- **% mục tiêu của một tên** = `round(giờ hôm nay / mục tiêu × 100)`, có thể vượt 100%. Thanh tiến độ dừng ở 100%.
- **% mục tiêu chung** (`#gAll`) = tổng `min(giờ hôm nay, mục tiêu)` của các tên có mục tiêu, chia cho tổng mục tiêu. Làm dư ở tên này không bù cho tên khác.
- Chỉ tính phiên đã Dừng (`st.sessions`). `st.running` không bao giờ được cộng.

### Vòng vẽ lại

- `tick()` chạy mỗi 500 ms: cập nhật giờ, ngày, trạng thái, các con số tổng, và gọi `checkPlan`.
- Danh sách và mục tiêu chỉ vẽ lại khi dữ liệu đổi hoặc sang phút mới (khoá `lastStatsKey`), để đỡ tốn pin.
- `visibilitychange`: quay lại tab thì `tick()` ngay.

### Âm thanh hẹn giờ

iOS chỉ cho phát âm thanh sau một lần chạm. Vì vậy `unlockAudio()` được gọi ngay trong lúc bấm Bắt đầu (khi có hẹn) để mở `AudioContext`. `beep()` phát 6 tiếng ngắn. Khi Safari bị đưa xuống nền hoặc máy khoá màn hình thì **không kêu** (không có thông báo đẩy). Lúc mở lại, trạng thái sẽ hiện "Đã đủ giờ".

---

## 6. Bố cục và màn hình

- `html, body` có `overflow:hidden`. `#top` cao bằng `--h`, được `fitH()` đặt bằng `window.innerHeight` (khi tải trang, `resize`, và 300 ms sau `orientationchange`), vì `100vh` trên Safari tính cả thanh địa chỉ.
- `.pane` dùng `flex:1; min-height:0; overflow:hidden`. Vùng `.fill` bên trong mới cuộn (`-webkit-overflow-scrolling:touch`).
- Bảng màu (biến CSS trong `:root`): nền `--bg #17101c`, ô `--panel #241a2b`, viền `--line #3a2c44`, chữ `--ink #f7efe7`, chữ phụ `--mute #b6a6bd`, nhấn `--amber #ffb54a`, tím `--plum #b06ab3`, đỏ `--red #e8607a`. Giao diện chỉ có nền tối.
- Font hệ thống (`-apple-system`). Nút cao tối thiểu 44px.
- Media query đáng chú ý: `(orientation:landscape)`, `(orientation:landscape) and (max-height:430px)` cho màn ngang thấp như iPhone 7 Plus (khoảng 414px), `(max-width:480px)`, và `(prefers-reduced-motion:reduce)`.
- Có `env(safe-area-inset-*)` cho tai thỏ/viền máy đời sau.

### Tương thích iOS 15 Safari

Tránh dùng: `light-dark()`, `:has()`, `dvh`/`svh`, `Array.prototype.at`, `structuredClone`, top-level `await`, `dialog`. Code hiện viết bằng JS thường (arrow function, `const`/`let`, template string thì được), không module.

---

## 7. Giới hạn đã biết

- **Chưa kiểm tra trên iPhone thật.** Logic đã chạy thử bằng jsdom (bắt đầu/dừng, tải lại trang giữa phiên, qua nửa đêm, xoá tên, hẹn giờ, mục tiêu giờ/phút, tổng từ 14/12, nâng cấp dữ liệu cũ). Còn giao diện và cỡ chữ thật trên màn 7 Plus chưa ai nhìn.
- **Mất dữ liệu** khi: xoá lịch sử hoặc dữ liệu trang web trong Safari, dùng tab riêng tư, hoặc Safari tự dọn bộ nhớ của trang lâu không mở (khoảng 7 ngày). Bản thêm ra màn hình chính an toàn hơn. Chưa có sao lưu/xuất dữ liệu.
- Không xem lại được các ngày trước. Mục Hôm nay chỉ có hôm nay, còn phần tổng chỉ có tuần và tổng từ 14/12.
- Không sửa hay xoá được một phiên đã lưu, kể cả phiên bấm nhầm.
- Hết giờ hẹn khi Safari đang ở nền thì không kêu.
- Màn hình không tự giữ sáng.
- Trong CSS còn sót vài lớp không dùng của tab Hẹn giờ/Bấm giờ cũ (`.big`, `.sub`, `.prow`, `.pbtn`, `#laps`) và lớp `.row` cũ. Có thể xoá an toàn.

---

## 8. Làm tiếp bằng Claude Code

Gợi ý câu mở đầu cho Claude Code:

> Đọc README.md và index.html của repo khoai-ban-hoc. Giữ nguyên các nguyên tắc ở mục 1 (không đếm ngầm, không hiện thời gian đang chạy, chỉ trừ mốc thời gian, mỗi mục vừa một màn hình, ưu tiên xoay ngang, chạy được trên Safari iOS 15). Việc cần làm: …

Các việc có thể làm tiếp:

1. **Hoàn chỉnh giao diện**: làm lại bảng màu, font, kích thước cho màn ngang 736×414 của iPhone 7 Plus. Vẽ Khoai đẹp hơn, có thể thêm biểu cảm khi đạt mục tiêu. Dọn các lớp CSS thừa ở mục 7.
2. **Sửa/xoá phiên đã lưu** (vuốt hoặc bấm giữ trong mục Hôm nay).
3. **Xem lại theo ngày**: chọn một ngày bất kỳ để xem danh sách phiên và % mục tiêu ngày đó (dữ liệu `goals` cũ vẫn còn).
4. **Sao lưu và khôi phục**: xuất/nhập file JSON của khoá `khoai-ban-hoc-v1`, để chuyển giữa bản artifact và bản tự host.
5. **Biểu đồ tuần** theo ngày hoặc theo tên phiên.
6. **Mục tiêu lặp lại**: đặt một lần, áp dụng cho mọi ngày, hoặc riêng từng thứ trong tuần.
7. Có thể tách `index.html` thành `style.css` + `app.js` nếu muốn, nhưng phải giữ được việc chạy không cần build.

Cách thử nhanh trên máy tính: mở `index.html` trong Safari hoặc Chrome, bật chế độ thiết bị với kích thước 736×414 (ngang) và 414×736 (dọc). Có thể chỉnh `Date.now` trong console để giả lập qua ngày hoặc qua giờ hẹn.
