# Phase 7 · Onboarding your agent

**Mục tiêu:** người dùng có gói AI nào (Claude, ChatGPT, Gemini…) cũng dùng được để tạo nội dung cho StudyVault mà không phải hiểu định dạng. Trang `/admin/agent` dựng một prompt chi tiết, trung lập nhà cung cấp, theo mục tiêu người dùng chọn; người dùng dán vào AI của mình, nhận về SVQF / SVLF / SVAF hoặc file PDF, rồi đi tiếp vào đúng chỗ nhập trong web. Thiết kế ở [08 §5.2](../baseline/08-ai-import-assistant.md#52-trang-hướng-dẫn-ai-của-bạn-adminagent-phase-7-d-54), quyết định D-54.

Không migration, không Edge Function mới, không khoá API, không phí theo token.

## Đã thay: kế hoạch "Gọi Claude API trong web"

Bản cũ (file `phase-7-claude-api.md`, tuỳ chọn theo Q-07) định làm Edge Function `ai-import` nhận PDF tải lên, gọi Claude Messages API bằng `service_role`, ràng buộc đầu ra bằng structured outputs, chia lô tài liệu dài, bảng `ai_usage` + trần token / ngày, khoá `ANTHROPIC_API_KEY` trong secrets. Chủ dự án bỏ hướng này ngày 2026-12-21 (D-54): phí API do chủ dự án trả, gắn một nhà cung cấp, vướng giới hạn thời gian chạy của Edge Function, trong khi người dùng đã có sẵn gói AI chat đọc được PDF / ảnh và một số tạo được file. Luồng copy-paste (D-10) giữ nguyên; Phase 7 chỉ làm nó dễ dùng hơn với mọi AI.

## Task

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P7-01 | Lời dặn chung + mục tiêu | `src/ai/onboarding.ts`: `AGENT_PREAMBLE` v1, 8 mục tiêu (`quiz-extract`, `quiz-generate`, `quiz-solve`, `lesson-convert`, `lesson-solve-exam`, `paper-key`, `pdf-reading`, `pdf-exam`) với tuỳ chọn cố định / ẩn, bước tiếp theo (`wizard` · `paper` · `pdf-item`), mục tiêu thay thế khi AI không tạo được PDF; trần `ONBOARDING_MAX_CHARS` 24 000 ký tự | ☑ Đã lên prod 2026-12-22 |
| P7-02 | Mẫu mới cho PDF | `pdf-exam-key` v1 (SVAF cho đề PDF có sẵn, [07 §3](../baseline/07-content-formats.md#3-svaf-v1-bảng-đáp-án-đề-pdf)) và `pdf-document` v1 (AI tạo file PDF để đọc hoặc đề thi kèm SVAF; không tạo được thì trả đúng "KHÔNG TẠO ĐƯỢC PDF"); `SPEC_SVAF`, `SPEC_PDF` trong `specs.ts` ([08 §4.8–4.9](../baseline/08-ai-import-assistant.md#48-pdf-exam-key-bảng-đáp-án-cho-đề-thi-pdf-batch-e-d-53)) | ☑ Đã lên prod 2026-12-22 |
| P7-03 | Trang `/admin/agent` | Chọn mục tiêu, tuỳ chọn, prompt dựng sẵn (Copy / Tải .md, số ký tự), hướng dẫn gửi 4 bước, khung "Mẹo theo từng AI" (chuỗi giao diện, không vào prompt), nút bước tiếp theo; 375px, cả hai theme ([09 §3.9](../baseline/09-ui-ux.md#39-admin-hướng-dẫn-ai-của-bạn-phase-7-d-54)) | ☑ Đã lên prod 2026-12-22 |
| P7-04 | Lối vào và nối luồng | Nav "AI của bạn" (editor, admin), thẻ ở Tổng quan, ô ở bước 1 + liên kết ở bước 3 của wizard, `/help#ai-cua-ban`; wizard ghép cùng lời dặn chung (`withPreamble`); `/admin/import?template=<id>&step=paste` mở thẳng bước Dán | ☑ Đã lên prod 2026-12-22 |
| P7-05 | File hướng dẫn chung + Skill | `studyvault-ai-instructions.md` v6 trung lập nhà cung cấp (thêm SVAF, PDF, ảnh, LaTeX); Claude Skill v3 thêm `reference/svaf.md`, `reference/pdf.md` ([08 §5, §5.1](../baseline/08-ai-import-assistant.md#5-file-hướng-dẫn-chung-cho-ai-f-69)) | ☑ Đã lên prod 2026-12-22 |
| P7-06 | Chạy thật với AI của người dùng | Mỗi mục tiêu chạy ít nhất một lần trên 2–3 trợ lý phổ biến (gói miễn phí và trả phí), ghi kết quả vào [ai-template-log](ai-template-log.md) (mục batch E): lỗi định dạng, PDF mất dấu / chỉ là ảnh, số trang sai, prompt bị cắt | ◐ 2026-12-22: đã chạy với Claude, đủ 8 mục tiêu, mọi câu trả lời qua parser ([log](ai-template-log.md#chạy-thật-với-claude-2026-12-22)); còn 1–2 trợ lý khác (chủ dự án) |

Test đã có: snapshot prompt mặc định từng mục tiêu, mọi tổ hợp tuỳ chọn không còn `{{…}}`, mọi bản trong code dưới trần, prompt không nêu tên nhà cung cấp; e2e `tests/e2e/onboarding.spec.ts`.

## Rủi ro riêng

- AI khác nhau làm theo prompt khác nhau: có trợ lý cắt đầu ra dài, có trợ lý thêm lời dẫn quanh JSON. Wizard đã gỡ phần thừa và cảnh báo `W_AI_ARTIFACT`; lô dài nhắn "tiếp" như luồng cũ.
- PDF do AI tạo có thể mất dấu tiếng Việt hoặc chỉ là ảnh chụp chữ (E-R11 ở [risks.md](risks.md)); `SPEC_PDF` dặn dùng phông có dấu và chữ thật, người dùng kiểm trước khi tải lên.
- Số trang AI ghi trong SVAF có thể lệch PDF thật; trình nhập đề PDF so với số trang thật (`W_KEY_PAGE_RANGE`, `W_KEY_ANSWER_PAGES` chặn Lưu).

## Definition of Done

- [ ] Với mỗi mục tiêu, một người chưa từng thấy SVQF / SVLF / SVAF tạo được nội dung lưu vào web chỉ bằng trang `/admin/agent` và AI của mình (P7-06).
- [x] Prompt mặc định của mọi mục tiêu dưới 24 000 ký tự và không nêu tên nhà cung cấp (test).
- [x] Không có khoá API, không gọi dịch vụ AI nào từ web.
