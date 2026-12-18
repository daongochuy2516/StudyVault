# 02 · Người dùng và tình huống sử dụng

## 1. Vai trò

| Vai trò | Là ai | Có tài khoản? | Làm được gì (tóm tắt) |
| --- | --- | --- | --- |
| **Khách** (`visitor`) | Người mở link, chưa đăng nhập | Không | Xem không gian `public`. Thấy trang khoá của `password` / `members`. |
| **Khách đã mở khoá** (`anonymous`) | Khách đã nhập đúng mật khẩu một không gian | Phiên ẩn danh của Supabase (tự tạo, không có email) | Như khách, cộng thêm các không gian đã mở khoá, trong thời hạn của quyền. |
| **Thành viên** (`member`) | Bạn học được admin tạo tài khoản | Có | Xem `public` + `members` + `password` đã mở khoá. Phase 5: tiến độ học lưu trên server. |
| **Biên tập viên** (`editor`, Phase 6) | Cộng tác viên soạn tài liệu | Có | Như thành viên, cộng thêm tạo và sửa không gian của mình hoặc được giao. |
| **Admin** (`admin`) | Chủ site | Có | Mọi thứ: nội dung, người dùng, cài đặt. Xem được cả nội dung `private` và bản nháp. |

Chi tiết quyền từng thao tác nằm ở [04-access-control.md](04-access-control.md).

## 2. Persona

**Huy · admin, người soạn tài liệu.** Sinh viên, tự làm tài liệu ôn thi cho mình và bạn cùng lớp. Có tài liệu gốc dạng PDF/Word/ảnh chụp đề. Muốn biến nó thành quiz và bài giải đẹp trong vài phút, không muốn viết HTML nữa. Dùng Claude hằng ngày.

**Lan · bạn cùng lớp, thành viên.** Nhận link qua Zalo, học chủ yếu trên điện thoại lúc rảnh. Muốn làm lại câu sai, thi thử có giờ, xem đáp án nhanh trước giờ thi.

**Khách vãng lai.** Ai đó được chia sẻ link một bộ quiz công khai, hoặc một bộ có mật khẩu kèm mật khẩu trong nhóm chat. Không muốn tạo tài khoản.

## 3. Tình huống sử dụng

Mã `UC-xx` được dùng lại trong các file kế hoạch.

### Admin

| Mã | Tình huống | Kết quả mong muốn |
| --- | --- | --- |
| UC-01 | Tạo không gian mới cho một môn | Có slug, tiêu đề, mô tả, mức truy cập; ở trạng thái nháp tới khi xuất bản. |
| UC-02 | Đặt mật khẩu cho không gian / đổi mật khẩu | Đổi mật khẩu làm mọi quyền mở khoá cũ hết hiệu lực ngay. |
| UC-03 | Tạo quiz bằng trợ lý AI từ một file PDF đề cương | Chọn mẫu prompt → copy → dán vào Claude cùng PDF → dán kết quả → web báo lỗi (nếu có) → xem trước → lưu vào quiz. |
| UC-04 | Kết quả AI có lỗi (thiếu đáp án, sai số phương án) | Web liệt kê lỗi theo câu, cho sửa tay tại chỗ **hoặc** sinh "prompt sửa lỗi" để dán lại cho Claude. |
| UC-05 | Nhập lại bộ câu hỏi cũ của `trietgk1` (`data.js`) | Dán/tải file → nhận đủ 3 phần, 1149 câu, giữ cờ khoá thứ tự phương án. |
| UC-06 | Sửa tay một câu hỏi | Trình soạn câu hỏi: đề (Markdown), phương án, đáp án, giải thích, thẻ. |
| UC-07 | Viết bài học (bài giải đề, tóm tắt chương) | Trình soạn Markdown có xem trước; chèn ảnh; công thức; code; sơ đồ Mermaid. |
| UC-08 | Tạo bài học bằng trợ lý AI | Prompt mẫu "chuyển tài liệu thành bài học SVLF" → dán kết quả → xem trước → lưu. |
| UC-09 | Tải lên PDF | Upload ≤ 50 MB, xem trong trình xem PDF, có thể cho phép/không cho phép tải về. |
| UC-10 | Đưa nguyên một trang HTML tự chứa (như `nmthck1/index.html`) lên | Trang chạy trong iframe cách ly, chịu cùng phân quyền như mục khác. |
| UC-11 | Sắp xếp mục trong không gian, chia nhóm | Kéo thả thứ tự; nhãn nhóm (ví dụ "Chương 1", "Đề thi mẫu"). |
| UC-12 | Tạo tài khoản cho bạn | Nhập email + tên + mật khẩu tạm; **hoặc** tạo mã mời (một người hay cả lớp, có số lượt và hạn) rồi gửi link `/signup?code=...` qua Zalo / Messenger. |
| UC-13 | Khoá / xoá tài khoản, đổi vai trò | Không tự hạ quyền admin cuối cùng. |
| UC-14 | Xem ai đang học (Phase 5–6) | Số lượt làm bài theo quiz; mở từng người xem điểm, câu sai, bài đang đọc (D-20). |

### Người học (thành viên, khách)

| Mã | Tình huống | Kết quả mong muốn |
| --- | --- | --- |
| UC-19 | Nhận link mời, tự đăng ký | Nhập email, tên, mật khẩu (mã đã điền sẵn) → vào luôn, thấy các không gian `members`. Mã sai / hết lượt thì báo rõ. |
| UC-20 | Mở link không gian công khai | Thấy danh sách mục, vào học ngay, không cần đăng nhập. |
| UC-21 | Mở link không gian có mật khẩu | Trang khoá → nhập mật khẩu → vào học. Lần sau trên cùng trình duyệt không phải nhập lại tới khi quyền hết hạn. |
| UC-22 | Mở link không gian cần tài khoản khi chưa đăng nhập | Trang khoá → nút đăng nhập → quay về đúng trang sau khi đăng nhập. |
| UC-23 | Luyện tập quiz | Chọn phần, số câu, khoảng câu, trộn câu/đáp án; chọn là biết đúng sai; có giải thích. |
| UC-24 | Thi thử quiz | Có giờ, làm hết rồi nộp; xem điểm, xem lại theo lọc Đúng/Sai/Bỏ trống. |
| UC-25 | Làm lại câu sai | Từ kết quả một lượt, hoặc từ toàn bộ câu từng sai (Phase 5: đồng bộ mọi thiết bị). |
| UC-26 | Tra đáp án nhanh | Kho đáp án: đầy đủ / chỉ đáp án đúng / thẻ lật; tìm không dấu; nhảy tới câu (Ctrl K). |
| UC-27 | Đọc bài học trên điện thoại | Mục lục, cỡ chữ, sáng/tối, nhớ vị trí đang đọc. |
| UC-28 | Đọc PDF | Lật trang, phóng to, mục lục, tìm chữ. |
| UC-29 | Tiếp tục bài đang làm dở | Mở lại quiz → hỏi "Tiếp tục lượt trước?". |
| UC-30 | Xem tiến độ của mình (Phase 5) | Trang `/me`: các quiz đã làm, điểm gần nhất, số câu sai còn lại. |

## 4. Hành trình chính

### 4.1 Admin: từ tài liệu tới link chia sẻ (G1)

```
Tài liệu gốc (PDF/ảnh/Word)
  → /admin/spaces/new          tạo không gian "Triết GK1", mức password
  → thêm mục loại quiz         "Ngân hàng câu hỏi"
  → Nhập bằng AI               chọn mẫu "Trích quiz từ tài liệu"
  → Copy prompt                dán vào Claude + đính kèm PDF
  → Dán kết quả                kiểm tra → 2 cảnh báo → sửa tại chỗ
  → Xem trước                  bấm thử vài câu
  → Lưu                        quiz có 3 phần, 312 câu
  → Xuất bản không gian        copy link + mật khẩu gửi nhóm
```

### 4.2 Người học: từ link tới làm bài (UC-21 → UC-24)

```
Bấm link /s/triet-gk1
  → Trang khoá (tiêu đề, mô tả, ô mật khẩu)
  → Nhập đúng → phiên ẩn danh + quyền mở khoá 30 ngày
  → Danh sách mục → "Ngân hàng câu hỏi"
  → Màn thiết lập (phần, chế độ, số câu, thời gian)
  → Làm bài → Nộp → Kết quả → Làm lại câu sai
```
