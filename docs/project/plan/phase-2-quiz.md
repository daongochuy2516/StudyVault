# Phase 2 · Quiz

**Mục tiêu:** mục loại `quiz` hoàn chỉnh: soạn tay, nhập SVQF / `QUIZ_DATA` cũ, làm bài ngang `trietgk1` (L1–L26), có giải thích và Markdown/KaTeX trong đề.

**Đầu vào:** Phase 1 xong.

**Tham chiếu:** [03 §3–4](../baseline/03-features.md), [05 §6](../baseline/05-architecture.md#6-engine-quiz), [06 §4](../baseline/06-data-model.md), [07 §1](../baseline/07-content-formats.md), [14 §1](../baseline/14-legacy-reference.md).

## Task

### A. Dữ liệu

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P2-01 | Migration `quizzes`, `quiz_sections`, `questions` | Ràng buộc, index, trigger đếm `question_count`, RLS theo `can_view_item` / `can_edit_space` | ☑ |
| P2-02 | RPC `get_quiz(item_id)` | Trả một JSON: settings + sections + questions đã sắp xếp. Kiểm `can_view_item` | ☑ |
| P2-03 | RPC `save_question`, `delete_questions`, `reorder_questions`, CRUD phần | Kiểm ràng buộc kiểu câu ở server | ☑ |
| P2-04 | RPC `import_quiz(item_id, payload, mode)` | Nhận SVQF đã chuẩn hoá; `append` / `replace_section` / `replace_all`; ghép theo `key` phần; một transaction; trả số câu thêm/thay | ☑ |
| P2-05 | RPC `export_quiz(item_id)` | Trả SVQF v1 | ☑ |
| P2-06 | pgTAP cho các bảng/RPC trên | Đọc theo mức truy cập; chỉ admin ghi; `get_quiz` không lộ quiz nháp / không gian khoá | ☑ |

### B. Định dạng

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P2-10 | `formats/svqf.ts` | Schema zod v1, `parseSvqf()` → `{ data, errors, warnings }` với đường dẫn lỗi; chuyển chữ cái ↔ id phương án | ☑ |
| P2-11 | `formats/extractJson.ts` | Bóc khối ```json, nhiều lô, JSON5 dự phòng, chuẩn hoá NFC | ☑ |
| P2-12 | Cảnh báo | `W_DUP_STEM`, `W_DUP_OPTION`, `W_NUMBER_GAP`, `W_PREFIX`, `W_LOCK_SUGGEST`, `W_ANSWER_SKEW`, `W_LOW_CONFIDENCE`; sửa tự động cho `W_PREFIX`, `W_LOCK_SUGGEST` | ☑ |
| P2-13 | `formats/legacyQuizData.ts` | Đọc `window.QUIZ_DATA` (chuỗi `.js` hoặc JSON) → SVQF | ☑ |
| P2-14 | Vitest cho P2-10…13 | Bao gồm file `data.js` thật của `trietgk1` (copy vào `tests/fixtures/`): ra đúng 3 phần, 1149 câu, 48 câu `lockOptions` | ☑ |
| P2-15 | `lib/text.ts` | `fold()` bỏ dấu tiếng Việt (gồm đ/Đ), chuẩn hoá khoảng trắng, `slugify()`, tô sáng từ khớp. Có test | ☑ |

### C. Engine

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P2-20 | `engine/session.ts` | `buildSession` (lọc phần, khoảng, số câu, trộn câu + phương án có seed, tôn trọng `lockOptions`), `answer`, `skip`, `flag` | ☑ |
| P2-21 | `engine/grade.ts` | Chấm `single`, `multiple` (đúng khi chọn đủ và không thừa), `true_false` | ☑ |
| P2-22 | `engine/summary.ts` | Đúng/sai/bỏ trống/thời gian, danh sách sai | ☑ |
| P2-23 | `engine/persist.ts` | Lưu / khôi phục phiên (`sv:quiz:{itemId}`), tập câu sai và tuỳ chọn của khách (`sv:progress:v1`), xuất/nhập JSON | ☑ |
| P2-24 | Vitest engine | Trộn có seed ổn định; câu khoá không bị trộn; chấm `multiple`; khôi phục phiên sau khi quiz bị sửa (câu bị xoá thì bỏ qua) | ☑ |

### D. Giao diện người học

| ID | Việc | Đối chiếu | Trạng thái |
| --- | --- | --- | --- |
| P2-30 | Màn Thiết lập | L1, L4–L7 | ☑ |
| P2-31 | Màn Làm bài: luyện tập + thi thử, đồng hồ, tự nộp khi hết giờ | L2, L3, L10, L13 | ☑ |
| P2-32 | Phương án: chọn một / chọn nhiều (nút "Kiểm tra" cho `multiple` ở luyện tập), Đúng/Sai | — | ☑ |
| P2-33 | Đánh dấu, lưới câu (bottom sheet trên mobile) | L9, L12 | ☑ |
| P2-34 | Phím tắt | L11 | ☑ |
| P2-35 | Màn Kết quả + Làm lại câu sai / đề | L14, L15 | ☑ |
| P2-36 | Xem lại có lọc + giải thích | L16 | ☑ |
| P2-37 | Kho đáp án 3 chế độ, tìm không dấu, Ctrl K | L17–L20 | ☑ |
| P2-38 | Hỏi tiếp tục phiên dở | L21 | ☑ |
| P2-39 | Quản lý dữ liệu của khách (dung lượng, xoá câu sai, đặt lại, xuất/nhập) | L22–L24 | ☑ |
| P2-40 | `Markdown` thêm KaTeX + Shiki (tải lười) cho đề / phương án / giải thích | F-45 | ☑ |
| P2-41 | Trạng thái chế độ xem trên URL (`?view=`) | F-124 | ☑ |

### E. Giao diện admin

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P2-50 | Trang soạn quiz: cột phần + danh sách câu + trình soạn | Theo [09 §3.7](../baseline/09-ui-ux.md#37-admin-soạn-quiz) | ☑ |
| P2-51 | Trình soạn câu | Loại câu, đề (CodeMirror + xem trước), phương án kéo thả, đáp án, giải thích, thẻ, độ khó, nguồn, khoá thứ tự; kiểm lỗi ngay. Làm theo D-29: `textarea` + xem trước, nút lên / xuống thay kéo thả | ☑ |
| P2-52 | Thao tác hàng loạt | Chọn nhiều: chuyển phần, gắn thẻ, xoá; lọc câu có cờ | ☑ |
| P2-53 | Tab Cài đặt quiz | Chế độ được phép, thời gian mặc định, số câu mặc định, hiện giải thích khi thi thử | ☑ |
| P2-54 | Tab Xuất / Nhập file | Tải SVQF; nhập file `.json` hoặc `data.js` cũ (dùng chung khung kiểm tra sẽ làm đầy đủ ở Phase 3) | ☑ |

### F. Kiểm tra với dữ liệu thật

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P2-60 | Nhập `trietgk1` vào prod | 1149 câu, vào một không gian để `private` / nháp tới khi kiểm xong. Đã nhập 2026-12-21: không gian `triet-hoc-gk1` (private, nháp), mục `trac-nghiem-giua-ky`, 3 phần 308 + 641 + 200 câu | ☑ |
| P2-61 | Đo hiệu năng | `get_quiz` < 1 s trên 4G; mở màn làm bài 1149 câu (chế độ "Tất cả") mượt trên điện thoại tầm trung; ảo hoá lưới câu nếu cần. Đo 2026-12-21: `get_quiz` 1149 câu 0,2–0,36 s phía máy chủ, 858 KB (gzip 98 KB); CPU chậm 4×, 375px: mở màn làm bài "Tất cả" 0,1 s, chọn / sang câu < 170 ms, mở lưới 0,34 s, tìm trong kho 0,3 s. Không cần ảo hoá | ☑ |
| P2-62 | Đi hết danh sách L1–L26 bằng tay | Ghi kết quả vào [14](../baseline/14-legacy-reference.md) (thêm cột ✅) . Đã ghi 2026-12-21 (Supabase thử, cùng dữ liệu prod) | ☑ |
| P2-63 | Playwright | Luyện tập 5 câu; thi thử hết giờ tự nộp; làm lại câu sai; Ctrl K | ☑ |

## Definition of Done

- [ ] L1–L26 đều ✅ trên prod (không gian nháp), kiểm ở cả 375px và desktop.
- [x] Nhập `data.js` → xuất SVQF → nhập lại: dữ liệu giống hệt (round-trip test: `tests/e2e/roundtrip.spec.ts`).
- [x] Vitest + pgTAP + Playwright xanh.
- [x] Quiz trong không gian `password` không đọc được qua `get_quiz` khi chưa mở khoá (có test: ma trận đọc trong `007_quizzes.test.sql`).
