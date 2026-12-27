# Bàn giao dự án tuoitreduclinh (Bạn Đồng Hành)

Cập nhật: 28/12/2026. Tài liệu này giúp làm tiếp dự án bằng một tài khoản Claude khác, không cần xem lại các cuộc trò chuyện cũ.

## 1. Cách bắt đầu với tài khoản mới

1. Đăng nhập tài khoản Claude mới, mở Claude Code (claude.ai/code).
2. Liên kết GitHub tại https://claude.ai/connect-github bằng tài khoản GitHub `thanhsonglbt-coder`, cài Claude GitHub App cho repo `tuoitreduclinh` (và `comnha` nếu cần sửa trang comnha.io.vn).
3. Tạo dự án mới, thêm repo `https://github.com/thanhsonglbt-coder/tuoitreduclinh`, cấp quyền ghi.
4. Câu mở đầu gợi ý cho Claude: *"Đọc file BAN-GIAO.md trong repo rồi làm tiếp."*
5. Tải lại các skill riêng của thầy (xem mục 5).

## 2. Dự án là gì

- **Bạn Đồng Hành**: trợ lý AI trò chuyện và phát hiện sớm nguy cơ tâm lý cho học sinh THPT Đức Linh.
- Repo: https://github.com/thanhsonglbt-coder/tuoitreduclinh (công khai, nhánh chính `main`).
- Chạy trên **Vercel** (Node ≥ 18), tự triển khai khi `main` thay đổi. Mỗi PR có bản xem thử riêng trên Vercel. Trang: https://tuoitreduclinh.vercel.app (tên miền tuoitreduclinh.io.vn).
- Mã nguồn thường được thầy cập nhật bằng "Add files via upload" trên GitHub.

### Cấu trúc

| Tệp | Vai trò |
|---|---|
| `index.html` | Trang chat cho học sinh |
| `giaovien.html` | Trang giáo viên (cảnh báo, thống kê, lịch hẹn) |
| `doimatkhau.html` | Đổi mật khẩu giáo viên |
| `bimat.html` | Giải thích cách giữ bí mật |
| `api/chat.js` | API trò chuyện |
| `api/teacher.js` | API cho trang giáo viên |
| `api/booking.js` | Đặt lịch hẹn |
| `api/_lib.js`, `api/_screen.js` | Thư viện dùng chung; sàng lọc 2 lớp: từ khóa (xử lý teencode, bỏ dấu) và AI phân loại |

### Dịch vụ ngoài và biến môi trường (đặt trên Vercel, không ghi trong code)

- AI **Groq**: `GROQ_API_KEY`, `GROQ_MODEL`, `GROQ_CLASSIFY_MODEL`
- CSDL **Upstash Redis**: `KV_REST_API_URL`, `KV_REST_API_TOKEN` (hoặc `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`)
- Cảnh báo **Telegram**: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`
- Mật khẩu giáo viên: `TEACHER_PASSWORD`, `DEFAULT_TEACHER_PASSWORD`

Không bao giờ đưa giá trị các khóa này vào repo (repo đang công khai).

## 3. Việc đã làm

| Ngày | Việc | Kết quả | Trạng thái (28/12/2026) |
|---|---|---|---|
| 16/10/2026 | Kết nối GitHub, cấp quyền ghi repo | Xong | Xong |
| 16/10/2026 | Thêm bộ đếm lượt truy cập ẩn danh | [PR #1](https://github.com/thanhsonglbt-coder/tuoitreduclinh/pull/1), nhánh `claude/dem-luot-truy-cap` | **Chưa merge**, gộp được |
| 28/11/2026 | Sửa số đếm hiển thị sai ở comnha.io.vn | [comnha PR #1](https://github.com/thanhsonglbt-coder/comnha/pull/1) | Chưa kiểm tra được trạng thái, thầy xem trên GitHub |
| 03/12/2026 | Bỏ gợi ý hỏi bài/giải Toán, tải KaTeX không chặn | [PR #2](https://github.com/thanhsonglbt-coder/tuoitreduclinh/pull/2), nhánh `claude/project-thread-ueveuz` | **Chưa merge**, gộp được |

### Chi tiết PR #1: bộ đếm lượt truy cập

- Thêm `api/visit.js`; sửa `api/_lib.js`, `api/teacher.js`, `index.html`, `giaovien.html`, `bimat.html`.
- Trang chủ: chân trang hiện "Lượt truy cập · Hôm nay". Mỗi lần mở trang tính 1 lượt, tải lại không tính thêm.
- Trang giáo viên: ô lượt hôm nay, tuần này, tổng, và biểu đồ 30 ngày.
- Chỉ lưu con số trong Redis, không lưu địa chỉ IP. Chỉ đếm số thật, không cộng số ảo. Bộ đếm bắt đầu từ 0 khi merge.
- Việc có thể làm tiếp (đã đề xuất, chưa làm): ảnh xem trước khi chia sẻ link Zalo/Facebook, cải thiện SEO.

### Chi tiết PR #2: bỏ gợi ý hỏi bài Toán (chỉ sửa `index.html`)

- Gỡ nút "Mình muốn hỏi bài", dòng hướng dẫn gõ công thức `$…$`, câu "Hỏi bài Toán cũng được…".
- KaTeX tải sau để trang mở nhanh hơn.
- Giữ lại có chủ ý: học sinh tự gõ câu hỏi bài thì trợ lý vẫn giải; số liệu cũ của nút "hỏi bài" trên trang giáo viên vẫn còn. Nếu muốn trợ lý từ chối hẳn việc giải bài thì cần sửa thêm `api/chat.js`.

### Chi tiết comnha PR #1 (repo `thanhsonglbt-coder/comnha`)

- Dữ liệu đếm thật (dịch vụ abacus.jasoncameron.dev) không sai. Ngày 24/11 trang được thêm "số cộng thêm" chỉ để hiển thị nên chân trang hiện số lớn hơn thực tế. PR đặt các số cộng thêm về 0.
- Số đọc ngày 28/11: lượt truy cập 1.592 → thật 492; người xem 1.546 → thật 296; tương tác 1.607 → thật 557.

## 4. Việc còn dở, nên làm trước

1. Xem bản xem thử Vercel và **merge PR #1 và PR #2** của tuoitreduclinh. Cả hai cùng sửa `index.html`: merge PR này xong, PR kia có thể báo xung đột, khi đó nhờ Claude cập nhật nhánh.
2. Kiểm tra comnha PR #1 đã merge chưa.
3. Quyết định có làm tiếp ảnh chia sẻ và SEO không.

## 5. Skill riêng của thầy (gắn với tài khoản cũ)

Skill không tự chuyển sang tài khoản mới. Bản sao nằm trong thư mục "ban-giao/skills" ở Library của dự án cũ (tệp `tat-ca-skill.zip` chứa tất cả). Tải về trước khi tài khoản cũ hết hạn, rồi ở tài khoản mới vào Settings → Capabilities → Skills → Upload, tải từng tệp `.zip` lên.

- `advisor-tool`, `bao-cao-khkt-khxh-thpt`, `chia-chuong-theo-dang-smath`, `ho-so-skkn-duc-linh`, `khkt-hoc-sinh-duc-linh`, `tex-hoa-de-smath`, `thiet-ke-logo`, `ve-hinh-tikz-smath`

## 6. Quy ước làm việc

- Trả lời thầy bằng tiếng Việt, ngắn gọn.
- Sửa code trên nhánh `claude/...`, mở PR để thầy duyệt; không đẩy thẳng lên `main`.
- Không ghi khóa bí mật hay thông tin cá nhân vào repo (repo công khai).
- Dữ liệu học sinh là nhạy cảm: chỉ lưu tối thiểu, không lưu IP.
