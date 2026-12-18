# Phase 7 · Gọi Claude API trong web (tuỳ chọn)

**Mục tiêu:** bỏ bước copy-paste. Admin upload tài liệu ngay trong wizard, chọn mẫu, bấm "Tạo bằng AI"; kết quả đi thẳng vào bước Kiểm tra (bước 5) của wizard hiện có.

**Chỉ làm khi** Q-07 = có, và Phase 3 cho thấy copy-paste thật sự vướng (ví dụ tài liệu dài phải chia nhiều lô). Phí API tính theo token, do chủ dự án trả.

## Thiết kế

```
Wizard (bước 1–2 như cũ, thêm ô upload tài liệu)
  → upload PDF vào Storage tạm: content/{space_id}/_imports/{uuid}.pdf
  → supabase.functions.invoke('ai-import', { template, options, storagePath })
Edge Function ai-import (Deno, TypeScript)
  1. Kiểm JWT người gọi là admin / can_edit_space
  2. Tải PDF từ Storage bằng service_role
  3. Gọi Claude Messages API qua SDK chính thức @anthropic-ai/sdk
       - model: claude-opus-5-5 (mặc định, chỉnh trong cài đặt)
       - PDF gửi dạng khối document base64 (giới hạn: 32 MB mỗi request, 600 trang)
       - prompt = render() của cùng mẫu ở Phase 3
       - đầu ra ràng buộc bằng structured outputs (output_config.format, JSON schema sinh từ zod SVQF)
       - streaming để không bị timeout với đầu ra dài
  4. Kiểm lại bằng schema, trả SVQF + usage (token vào/ra) cho client
  5. Xoá file tạm
Client: đưa SVQF vào bước 5, hiện chi phí ước tính của lần gọi
```

## Task

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P7-01 | Spike: Edge Function gọi API với một PDF nhỏ | Xác nhận SDK chạy trên Deno, đo thời gian chạy so với giới hạn thời gian của Edge Function | ☐ |
| P7-02 | Schema JSON cho structured outputs sinh từ zod SVQF | Kiểm các ràng buộc mà structured outputs không biểu diễn được (đáp án nằm trong phạm vi phương án) vẫn do zod kiểm sau | ☐ |
| P7-03 | Function `ai-import` đầy đủ | Theo thiết kế; xử lý `stop_reason` (`max_tokens` → chia lô và gọi tiếp; `refusal` → báo lỗi rõ ràng) | ☐ |
| P7-04 | Giới hạn chi phí | Bảng `ai_usage` (người gọi, model, token, chi phí); trần token / ngày trong `site_settings`; từ chối khi vượt | ☐ |
| P7-05 | Wizard: chế độ "Tạo trong web" | Upload, tiến độ (stream trạng thái), huỷ | ☐ |
| P7-06 | Tài liệu dài | Chia theo trang (ví dụ 50 trang / lần) với cùng `key` phần, gộp bằng logic đa lô của Phase 3 | ☐ |
| P7-07 | Bí mật | `supabase secrets set ANTHROPIC_API_KEY`; không bao giờ trả khoá về client; log không chứa nội dung tài liệu | ☐ |

## Rủi ro riêng

- Thời gian chạy của Edge Function có giới hạn. Tài liệu dài + đầu ra dài có thể vượt. Phương án: chia nhỏ (P7-06), hoặc chuyển sang Message Batches API (bất đồng bộ, rẻ hơn) với bảng job và polling từ client.
- Trước khi viết code: đọc lại tài liệu Claude API hiện hành (model, giới hạn PDF, structured outputs) vì API thay đổi nhanh. Thông tin ở đây ghi ngày 2026-12.

## Definition of Done

- [ ] Tạo quiz 40 câu từ một PDF 20 trang hoàn toàn trong web, không rời trang.
- [ ] Chi phí mỗi lần gọi hiện cho admin; vượt trần thì bị từ chối.
- [ ] Không có khoá API trong bundle client (CI quét).
