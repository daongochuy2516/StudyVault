# 14 · Tham chiếu: các trang cũ

Phân tích hai trang trên `daongochuy2516.github.io` (clone tại `D:\daongochuy2516.github.io`) để StudyVault **không làm kém hơn**. Đây là danh sách đối chiếu cho Phase 2 (quiz) và Phase 4 (bài học / PDF).

## 1. `trietgk1`: ôn trắc nghiệm Triết học Mác–Lênin

**File:** `trietgk1.html` (khung), `trietgk1-assets/app.js` (~51 KB, JS thuần), `data.js` (~432 KB), `style.css`.

**Dữ liệu:** `window.QUIZ_DATA = { banks: [ { id, name, desc, qs: [ { n, q, o: [4 chuỗi], a: 0-based, k?: 1 } ] } ] }`. 3 bank, 1149 câu, 48 câu có `k` (khoá thứ tự phương án). Khoá câu nội bộ là `bankId:n`.

**Lưu trữ:** localStorage (theme `triet_theme`, câu sai, tuỳ chọn, phiên đang làm, kết quả).

### Danh sách đối chiếu tính năng

| # | Tính năng ở `trietgk1` | StudyVault | Mã | Kiểm (2026-12-21) |
| --- | --- | --- | --- | --- |
| L1 | Chọn bộ câu hỏi (từng phần hoặc tất cả) | Chọn phần, chọn nhiều | F-30 | ✅ |
| L2 | Chế độ Luyện tập (biết đúng sai ngay, bỏ qua được) | Giữ + hiện giải thích | F-31 | ✅ |
| L3 | Chế độ Thi thử (làm hết rồi nộp, xem điểm và đáp án) | Giữ | F-32 | ✅ |
| L4 | Số câu 20/40/60/100/Tất cả | Giữ | F-30 | ✅ |
| L5 | Khoảng câu (từ câu … đến câu …) | Giữ | F-30 | ✅ khoảng câu chỉ hiện / áp dụng khi chọn đúng một phần (số câu đánh lại từ 1 mỗi phần) |
| L6 | Thời gian: không giới hạn / 15 / 30 / 45 / 60 phút | Giữ + mặc định theo quiz | F-30, F-53 | ✅ |
| L7 | Trộn thứ tự câu hỏi / trộn đáp án | Giữ | F-30 | ✅ |
| L8 | Không trộn đáp án ở câu có `k` | `lockOptions` | F-33 | ✅ |
| L9 | Đánh dấu câu ⚑ | Giữ | F-34 | ✅ |
| L10 | Câu trước / câu tiếp, nộp bài, xác nhận nộp | Giữ | F-32 | ✅ câu cuối chỉ một nút kết thúc trên mobile |
| L11 | Phím tắt 1–4 / A–D, Enter / →, ← | Giữ | F-35 | ✅ |
| L12 | Danh sách câu (lưới, đã làm / đánh dấu) | Giữ; mobile là bottom sheet | F-34 | ✅ |
| L13 | Thống kê trực tiếp khi làm | Giữ | F-36 | ✅ |
| L14 | Kết quả: Đúng / Sai / Bỏ trống / Thời gian | Giữ | F-36 | ✅ |
| L15 | Làm lại câu sai / Làm lại đề này / Trang chủ | Giữ | F-36 | ✅ |
| L16 | Xem lại đáp án, lọc Tất cả / Sai / Bỏ trống / Đúng | Giữ | F-37 | ✅ mở sẵn bộ lọc Sai (rồi Bỏ trống) như bản cũ |
| L17 | Kho đáp án theo thứ tự gốc, không trộn | Giữ | F-38 | ✅ |
| L18 | Kho đáp án 3 chế độ: Đầy đủ / Chỉ đáp án đúng / Thẻ | Giữ | F-38 | ✅ |
| L19 | Đi tới câu (Ctrl K), Enter đi tới, Esc đóng | Giữ | F-39 | ✅ gõ nhanh số câu + Enter; Enter lặp lại đi qua các phần có cùng số |
| L20 | Tìm không dấu (`fold`), tô sáng từ khớp | Giữ (`lib/text.ts`) | F-39 | ✅ |
| L21 | Lưu và khôi phục phiên đang làm | Giữ | F-40 | ✅ |
| L22 | Lưu tập câu đã sai, xoá được | Giữ; Phase 5 đồng bộ server | F-41 | ✅ luyện tập lưu câu sai ngay khi chấm từng câu |
| L23 | Quản lý dữ liệu: dung lượng đã dùng, xoá câu sai, đặt lại tuỳ chọn, xoá toàn bộ | Giữ cho khách; thành viên quản lý ở `/me` | F-42 | ✅ dung lượng đo đúng tập dữ liệu mà "Xoá toàn bộ" xoá |
| L24 | Xuất / nhập sao lưu JSON | Giữ cho khách | F-42 | ✅ tên file theo ngày giờ máy |
| L25 | Sáng / tối / theo hệ thống, chống nháy, hiệu ứng chuyển theme | Giữ | F-120 | ✅ menu Sáng / Tối / Theo hệ thống cho cả khách; hiệu ứng vòng tròn (bỏ khi giảm chuyển động) |
| L26 | Nút lên đầu trang | Giữ | — | ✅ |

Kiểm 2026-12-21 bằng Playwright trên bản build thật (375px và 1280px, sáng / tối) với Supabase thử có đúng dữ liệu 1149 câu như prod; lần đầu 21/26 đạt, 9 lỗi tìm được đã sửa và kiểm lại (kịch bản, ảnh trong nhật ký phiên). Kiểm lại trên prod khi có tài khoản admin (không gian nháp `triet-hoc-gk1`).

**Không có ở `trietgk1`, StudyVault thêm:** giải thích đáp án; nhiều loại câu; công thức / ảnh trong đề; đồng bộ nhiều thiết bị; phân quyền; soạn không cần code.

## 2. `nmthck1`: Giải 3 đề thi mẫu Nhập môn tin học

**File:** `nmthck1/index.html` (~2.9 MB, một file tự chứa: CSS + JS + nội dung + một ảnh base64).

**Bản chất:** trình đọc tài liệu kiểu PDF viewer viết tay. Nội dung là HTML (mục "Cách đọc", "Khung đề", "Chia giờ", "Công thức", rồi `de1`…`de3`, mỗi đề có các câu `d1c1`…), được JS **chia thành các trang A4** (794×1122) lúc chạy. Có tô màu code và lưu đồ.

### Danh sách đối chiếu tính năng

| # | Tính năng ở `nmthck1` | StudyVault | Mã | Phase |
| --- | --- | --- | --- | --- |
| N1 | Thanh công cụ: tiêu đề, số trang / tổng, phóng to / thu nhỏ, chọn mức phóng | Trình đọc bài học: cỡ chữ. Trình xem PDF: đủ | F-84, F-91 | 4 |
| N2 | Thanh bên 3 tab: Mục lục / Ảnh thu nhỏ / Dấu trang | Bài học: mục lục. PDF: mục lục + ảnh thu nhỏ. Dấu trang: Phase 6 | F-83, F-91 | 4 / 6 |
| N3 | Trang trước / trang sau | Chế độ `paged` | F-86 | 6 |
| N4 | Tìm trong tài liệu, đếm kết quả, nhảy giữa kết quả | Giữ | F-85, F-91 | 4 |
| N5 | Chia trang A4, xem 2 trang, xoay | Chế độ `paged` (không xoay) | F-86 | 6 |
| N6 | Công cụ tay (kéo), bút tô sáng, bút vẽ, tẩy (SVG ink) | Ghi chú tay | F-87 | 6 |
| N7 | Chế độ đọc | Mặc định của trình đọc bài học | F-84 | 4 |
| N8 | Đọc to | Web Speech API | F-88 | 6 |
| N9 | Sáng / tối | Giữ | F-120 | 1 |
| N10 | Toàn màn hình | Giữ | — | 4 |
| N11 | Tải về | In / lưu PDF từ chế độ `paged` | F-86 | 6 |
| N12 | Tô màu code, lưu đồ | Shiki, Mermaid | F-81 | 4 |
| N13 | Hộp thông tin tài liệu, toast, thanh tiến độ | Giữ ở mức cơ bản | — | 4 |
| N14 | Phản hồi chạm kiểu app trên mobile (commit gần nhất) | Nguyên tắc chung của giao diện | F-121 | 1 |

### Hai cách đưa `nmthck1` sang

1. **Nhanh, giữ nguyên:** tải `index.html` lên làm mục loại `html` (F-93). Chạy trong iframe cách ly. Mất: lưu ghi chú tay giữa các lần mở (vì không có `localStorage` same-origin). Có thể vướng CSP với script inline (rủi ro R-05).
2. **Đúng hướng:** chuyển nội dung sang bài học SVLF bằng mẫu `lesson-solve-exam` (hoặc nhờ Claude chuyển thẳng HTML cũ sang SVLF). Được: tìm kiếm, phân quyền, theme, mobile, tiến độ. Mất tạm thời: chế độ trang A4 và ghi chú tay (tới Phase 6).

Kế hoạch: làm cách 1 ngay khi có mục `html` để không gián đoạn, sau đó làm cách 2 ([legacy-migration](../plan/legacy-migration.md)).

## 3. Các trang khác

| Trang | Là gì | Đưa sang? |
| --- | --- | --- |
| `chuong2.html` | "Luyện tập nhị phân": bài tập tương tác | Mục `html` |
| `c2e.html` | "Phòng Lab Nhị Phân": công cụ tương tác | Mục `html` |
| `bubblesort.html`, `kernel-input-mode.html`, `pj1_bom.html` | Trang minh hoạ / tài liệu | Tuỳ, mục `html` hoặc bài học |
| `esp32*`, `extreme.html`, `save.html` | Không phải tài liệu học | Không |

Những trang tương tác (mô phỏng, lab) là lý do giữ loại mục `html` lâu dài, không chỉ để chuyển dữ liệu cũ.
