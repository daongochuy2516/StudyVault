# Phase 3 · Trợ lý nhập liệu AI

**Mục tiêu:** tạo quiz mới từ tài liệu bất kỳ **chỉ bằng wizard**: chọn mẫu → copy prompt → dán vào Claude → dán kết quả → sửa lỗi (tại chỗ hoặc bằng prompt sửa lỗi) → xem trước → lưu. Không phải mở JSON ra sửa tay.

**Đầu vào:** Phase 2 xong (đã có `parseSvqf`, `import_quiz`, trình làm quiz).

**Tham chiếu:** [08-ai-import-assistant](../baseline/08-ai-import-assistant.md), [07](../baseline/07-content-formats.md).

## Task

### A. Mẫu prompt

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P3-01 | `ai/templates/types.ts`, `specs.ts` | Kiểu `PromptTemplate`, `SPEC_SVQF`, `SPEC_SVQF_RULES_SHORT` dùng chung | ☑ |
| P3-02 | Mẫu `quiz-extract` | Theo [08 §4.2](../baseline/08-ai-import-assistant.md#42-quiz-extract-trích-câu-hỏi-có-sẵn-trong-tài-liệu) | ☑ |
| P3-03 | Mẫu `quiz-generate` | §4.3 | ☑ |
| P3-04 | Mẫu `quiz-solve` | §4.4 | ☑ |
| P3-05 | `buildFixPrompt(errors)` | §4.7; nhóm lỗi theo phần/câu, tối đa 50 lỗi một lần (còn nữa thì ghi "và N lỗi khác, sẽ gửi sau") | ☑ |
| P3-06 | Test mẫu | Không còn `{{…}}` sau `render()`; `example` qua zod; snapshot nội dung prompt để thấy rõ khi prompt đổi | ☑ |

### B. Wizard

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P3-10 | Route `/admin/import`, thanh bước, lưu nháp wizard vào localStorage | | ☑ |
| P3-11 | Bước 1: thẻ mẫu | Mô tả, cần đính kèm gì, ví dụ đầu ra (gập) | ☑ |
| P3-12 | Bước 2: form tuỳ chọn sinh từ `options` của mẫu | | ☑ |
| P3-13 | Bước 3: xem prompt + Copy + hướng dẫn | Nút copy đổi trạng thái; link claude.ai; mẹo chia lô | ☑ |
| P3-14 | Bước 4: dán kết quả, nhiều lô | Danh sách lô có xoá từng lô; dán kết quả prompt sửa lỗi thì **thay** câu trùng (`key` + `n`) | ☑ |
| P3-15 | Bước 5: bảng kiểm tra | Trạng thái từng câu, lọc "chỉ có vấn đề", sửa tại chỗ (dùng lại trình soạn câu P2-51), "Sửa tự động", "Tạo prompt sửa lỗi" | ☑ |
| P3-16 | So với quiz đích | Cảnh báo trùng với câu đã có trong quiz (`W_DUP_STEM`), số câu theo phần | ☑ |
| P3-17 | Bước 6: xem trước | Mở trình làm quiz với dữ liệu chưa lưu, chế độ luyện tập | ☑ |
| P3-18 | Bước 7: lưu | Chọn quiz đích (hoặc tạo mục quiz mới trong không gian), chế độ lưu; xác nhận khi thay; gọi `import_quiz`; ghi `quizzes.source` (`via`, mẫu, version mẫu) | ☑ |
| P3-19 | Nút "Nhập bằng AI" ở trang soạn quiz và trang không gian | | ☑ |

### C. Claude Project instructions

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P3-20 | Sinh file `studyvault-claude-instructions.md` | §5: vai trò, đặc tả SVQF + SVLF, bảng lệnh ngắn | ☑ |
| P3-21 | Trang /help mục "Nhập bằng AI" | Ảnh minh hoạ từng bước, cách tạo Claude Project, lỗi thường gặp | ☑ (ảnh 7 bước wizard theo theme ở `public/help/`; phần Claude Project chỉ có hướng dẫn chữ, không chụp giao diện claude.ai) |

### D. Thử với Claude thật

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P3-30 | Tạo `plan/fixtures/` và `plan/ai-template-log.md` | Tài liệu thử: đề cương Triết (nếu còn file gốc; không thì in `data.js` ra PDF), một chương giáo trình, đề `nmthck1` | ☑ |
| P3-31 | Chạy `quiz-extract` trên đề cương Triết | Mục tiêu ≥ 99% câu khớp `data.js` (đề + đáp án) | ☑ |
| P3-32 | Chạy `quiz-generate` 40 câu | Không có lỗi `E_*`; không có `W_ANSWER_SKEW` | ☑ |
| P3-33 | Chạy `quiz-solve` trên một đề không đáp án | Câu `confidence: low` được gắn cờ và lọc được | ☑ |
| P3-34 | Thử lô lớn (300+ câu) | Claude chia lô đúng, gộp lô đúng, không mất câu ở chỗ nối | ☑ |
| P3-35 | Sửa prompt theo kết quả, tăng `version` mẫu | Ghi lại trong log | ☑ |

## Definition of Done

- [ ] Kịch bản UC-03 làm trọn trên prod trong < 15 phút với một tài liệu mới chưa từng thử.
- [x] UC-04: một kết quả có lỗi cố ý → prompt sửa lỗi → dán lại → hết lỗi. (e2e `tests/e2e/import-wizard.spec.ts`)
- [x] P3-31…P3-34 đạt mục tiêu, có ghi trong `ai-template-log.md` (P3-34 đạt sau khi sửa prompt v2 + chốt chặn trùng khoá phần trong wizard).
- [x] Test mẫu prompt xanh.
