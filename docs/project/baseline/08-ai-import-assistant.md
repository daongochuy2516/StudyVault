# 08 · Trợ lý nhập liệu AI ("onboarding agent")

## 1. Ý tưởng

Admin có tài liệu gốc (PDF đề cương, ảnh chụp đề, file Word, slide bài giảng). Thay vì gõ tay hoặc viết HTML:

```
1. Web đưa sẵn một PROMPT MẪU, đã điền tuỳ chọn và đặc tả định dạng
2. Admin dán prompt + đính kèm tài liệu vào Claude (claude.ai, app, hoặc Claude Project)
3. Claude trả về nội dung đúng định dạng SVQF (quiz) hoặc SVLF (bài học)
4. Admin dán kết quả ngược vào web
5. Web bóc JSON/Markdown → kiểm tra → liệt kê lỗi/cảnh báo → xem trước → lưu
6. Có lỗi: sửa tại chỗ, hoặc bấm "Tạo prompt sửa lỗi" → dán lại cho Claude
```

MVP **không gọi API**: không tốn phí, không cần khoá, dùng được gói Claude sẵn có, và Claude trên claude.ai đọc được PDF/ảnh trực tiếp. Gọi API ngay trong web là [Phase 7](../plan/phase-7-claude-api.md), tuỳ chọn.

Tên trong giao diện: **"Nhập bằng AI"**. Trong code: `features/import`, mẫu prompt ở `src/ai/templates/`.

## 2. Wizard

Route `/admin/import?item=<itemId>` (mở từ nút "Nhập bằng AI" của một mục quiz/bài học), hoặc `/admin/import` rồi chọn đích sau.

| Bước | Màn hình | Chi tiết |
| --- | --- | --- |
| 1. Chọn mẫu | Thẻ các mẫu (mục 4) | Mỗi thẻ: dùng khi nào, cần đính kèm gì, ví dụ đầu ra |
| 2. Tuỳ chọn | Form sinh từ khai báo của mẫu | Số câu, độ khó, ngôn ngữ, có giải thích, giữ thứ tự gốc, chia phần theo…, tên phần, thẻ mặc định |
| 3. Copy prompt | Khung prompt (chỉ đọc, xem được) + nút **Copy** lớn + hướng dẫn 3 bước có ảnh | "Mở Claude → Đính kèm tài liệu → Dán prompt → Gửi". Link mở claude.ai ở tab mới. Gợi ý: tài liệu dài thì Claude sẽ trả nhiều lô, gõ "tiếp" để lấy lô sau |
| 4. Dán kết quả | Ô CodeMirror lớn. Dán nhiều lần được (mỗi lô thêm vào danh sách "Lô 1, Lô 2…") | Bóc và kiểm tra ngay khi dán (debounce 300 ms) |
| 5. Kiểm tra | Bảng câu hỏi: mỗi dòng có trạng thái ✅ / ⚠️ / ⛔, lọc "chỉ có vấn đề" | Bấm dòng để sửa tại chỗ. Nút **Sửa tự động** cho cảnh báo sửa được (bỏ tiền tố "A.", bật `lockOptions`). Nút **Tạo prompt sửa lỗi** |
| 6. Xem trước | Chính trình làm quiz / trình đọc bài học, dữ liệu chưa lưu | |
| 7. Lưu | Chọn đích + chế độ: **Thêm vào phần có sẵn** · **Tạo phần mới** · **Thay toàn bộ quiz** (hỏi xác nhận, ghi rõ số câu sẽ bị xoá) | Gọi RPC `import_quiz` (một transaction). Thành công → toast + chuyển tới trang soạn quiz |

Bản nháp của wizard (mẫu, tuỳ chọn, các lô đã dán) lưu `localStorage` theo `itemId`, để lỡ tải lại trang không mất.

## 3. Mẫu prompt: cách tổ chức trong code

```ts
// src/ai/templates/types.ts
export type PromptTemplate = {
  id: 'quiz-extract' | 'quiz-generate' | 'quiz-solve' | 'lesson-convert' | 'lesson-solve-exam';
  version: number;              // tăng khi sửa nội dung prompt
  output: 'svqf' | 'svlf';
  outputVersion: 1;             // version định dạng mà prompt yêu cầu
  title: string; description: string; attachHint: string;
  options: TemplateOption[];    // khai báo form ở bước 2
  render(opts: Record<string, unknown>): string;
  example: string;              // ví dụ đầu ra, test chạy schema trên nó
};
```

- Mỗi mẫu là một file `.ts`. Phần đặc tả định dạng dùng chung lấy từ `src/ai/templates/specs.ts`, để mọi mẫu nói cùng một thứ.
- Test (Vitest): với mỗi mẫu, `render()` với tuỳ chọn mặc định không còn `{{…}}` chưa điền, và `example` qua được schema zod. Đổi định dạng mà quên sửa prompt là test đỏ.
- Admin sửa mẫu ngay trong web (lưu DB, ghi đè bản trong code) để ở [backlog](../plan/backlog.md).

## 4. Các mẫu (bản nháp nội dung)

Nội dung dưới đây là bản nháp. Bản chính thức nằm trong code và sẽ được thử với Claude thật ở Phase 3. `{{…}}` là chỗ điền từ form.

### 4.1 Phần đặc tả dùng chung (`SPEC_SVQF`)

```text
ĐỊNH DẠNG ĐẦU RA: StudyVault Quiz Format (SVQF) v1, là JSON, đặt trong một khối ```json.

{
  "format": "studyvault.quiz",
  "version": 1,
  "title": "<tên bộ câu hỏi>",
  "language": "{{language}}",
  "sections": [
    {
      "key": "<mã phần, chữ thường không dấu, ví dụ p1>",
      "title": "<tên phần>",
      "questions": [
        {
          "n": <số câu theo tài liệu>,
          "type": "single" | "multiple" | "true_false" | "short_text",
          "stem": "<đề bài, Markdown>",
          "options": ["<phương án 1>", "<phương án 2>", ...],
          "answer": "B" | ["A","C"] | true | ["đáp án chấp nhận"],
          "explanation": "<giải thích ngắn, Markdown>",
          "lockOptions": true,
          "tags": ["..."],
          "difficulty": 1 | 2 | 3,
          "source": "<vị trí trong tài liệu, ví dụ: tr. 12>",
          "confidence": "low",
          "note": "<ghi chú cho người soạn>"
        }
      ]
    }
  ]
}

QUY TẮC:
- "type" mặc định là "single", có thể bỏ. "single": answer là MỘT chữ cái. "multiple": mảng chữ cái.
  "true_false": không có options, answer là true/false. "short_text": không có options, answer là mảng đáp án chấp nhận.
- Chữ cái A, B, C… ứng với phương án thứ 1, 2, 3… trong "options".
- KHÔNG ghi tiền tố "A.", "B)", "a/" trong nội dung phương án.
- Giữ nguyên văn tiếng Việt có dấu. Công thức viết LaTeX trong $...$; code dùng ```ngôn-ngữ.
- Đặt "lockOptions": true nếu có phương án phụ thuộc vị trí như "Cả A và B", "Tất cả đều đúng",
  "Không có phương án nào đúng".
- Chỉ ghi "confidence": "low" khi bạn KHÔNG chắc (tài liệu không có đáp án, chữ mờ, đề có thể sai),
  kèm "note" giải thích. Câu chắc chắn thì bỏ trường này.
- Bỏ các trường tuỳ chọn không có thông tin. Không thêm trường lạ.
- JSON phải hợp lệ: dùng nháy kép, escape dấu " bên trong chuỗi thành \", không có dấu phẩy thừa.
- Nếu nội dung dài hơn {{batchSize}} câu: chia nhiều lô. Mỗi lô là một khối ```json đầy đủ (có "format",
  "version", "sections"), giữ nguyên "key" của phần. Hết một lô thì dừng và ghi: "Còn tiếp — trả lời 'tiếp'
  để lấy lô sau". Lô cuối ghi: "HẾT".
- Ngoài khối ```json và dòng trạng thái lô, không viết gì thêm.
```

### 4.2 `quiz-extract`: trích câu hỏi có sẵn trong tài liệu

Dùng khi: tài liệu **đã có** câu hỏi trắc nghiệm (đề cương, ngân hàng câu hỏi), có hoặc không có đáp án. Mục tiêu là chép **trung thành**, không sáng tác.

Tuỳ chọn: `language`, `batchSize` (mặc định 80), `sectionRule` (giữ phần như tài liệu / gộp một phần / chia theo chương), `withExplanation` (không / ngắn), `answerSource` (lấy từ tài liệu / tự giải câu thiếu đáp án và đánh dấu low).

```text
Bạn là trợ lý nhập liệu cho web học tập StudyVault. Tôi đính kèm tài liệu chứa câu hỏi trắc nghiệm.

NHIỆM VỤ: Chép lại TOÀN BỘ câu hỏi trong tài liệu sang định dạng SVQF bên dưới.
- Chép trung thành: giữ nguyên đề, phương án, thứ tự phương án và số câu như tài liệu.
  Chỉ sửa lỗi hiển thị rõ ràng do chuyển đổi PDF (vỡ dòng, khoảng trắng thừa, dấu tiếng Việt bị tách).
- Không bỏ sót câu nào, không thêm câu mới, không gộp câu.
- Chia phần: {{sectionRuleText}}
- Đáp án: {{answerSourceText}}
- Giải thích: {{explanationText}}

{{SPEC_SVQF}}

Trước khi trả lời, tự kiểm tra: số câu đã chép bằng số câu trong tài liệu; mỗi câu đúng số phương án;
mọi đáp án nằm trong phạm vi phương án.
```

### 4.3 `quiz-generate`: sinh câu hỏi mới từ tài liệu học

Dùng khi: tài liệu là bài giảng / giáo trình / tóm tắt, **chưa có** câu hỏi.

Tuỳ chọn: `count` (mặc định 40), `difficultyMix` (ví dụ 30% dễ, 50% vừa, 20% khó), `types` (chỉ single / có multiple / có true_false), `focus` (chủ đề cần nhấn), `withExplanation` (mặc định có), `language`, `batchSize`.

```text
Bạn là giảng viên ra đề cho web học tập StudyVault. Tôi đính kèm tài liệu học.

NHIỆM VỤ: Soạn {{count}} câu hỏi trắc nghiệm kiểm tra hiểu biết về tài liệu.
- Chỉ hỏi những gì CÓ trong tài liệu. Ghi "source" là vị trí (trang/mục) chứa kiến thức đó.
- Phân bố độ khó: {{difficultyMix}}. Loại câu: {{typesText}}. Tập trung: {{focus}}.
- Mỗi câu một ý; phương án nhiễu hợp lý, cùng độ dài và văn phong với đáp án đúng; tránh "Tất cả đều đúng"
  trừ khi thật cần (nếu dùng thì bật lockOptions).
- Phân bố đáp án đúng đều giữa A/B/C/D, không dồn vào một chữ cái.
- Giải thích: {{explanationText}}
- Chia phần theo chương/mục lớn của tài liệu, mỗi phần là một "section".

{{SPEC_SVQF}}
```

### 4.4 `quiz-solve`: tài liệu chỉ có đề, cần giải

Dùng khi: có đề trắc nghiệm (ảnh chụp, PDF) nhưng **không có đáp án**.

```text
Bạn là trợ lý giải đề cho web học tập StudyVault. Tài liệu đính kèm là đề trắc nghiệm KHÔNG có đáp án.

NHIỆM VỤ: Chép từng câu sang SVQF và chọn đáp án đúng.
- Chép đề và phương án trung thành như mục "trích" (không đổi thứ tự phương án).
- Với mỗi câu, suy luận cẩn thận rồi điền "answer" và "explanation" ngắn gọn nêu lý do.
- Câu nào không chắc chắn (kiến thức mơ hồ, đề có vẻ sai, nhiều đáp án hợp lý) thì ghi
  "confidence": "low" và "note" nói rõ vì sao. Người soạn sẽ duyệt lại các câu này.

{{SPEC_SVQF}}
```

### 4.5 `lesson-convert`: chuyển tài liệu thành bài học

Dùng khi: muốn biến slide / giáo trình / ghi chép thành một bài học dễ đọc trên điện thoại.

Tuỳ chọn: `style` (giữ sát tài liệu / tóm tắt ôn thi / giải thích kỹ), `length`, `withSelfCheck` (thêm mục "Tự kiểm tra" dạng `<details>` cuối mỗi phần), `language`.

```text
Bạn là người biên soạn tài liệu cho web học tập StudyVault. Tôi đính kèm tài liệu nguồn.

NHIỆM VỤ: Viết một bài học theo định dạng SVLF v1 (Markdown có front matter) từ tài liệu này.
Phong cách: {{styleText}}. Độ dài: {{lengthText}}.

ĐỊNH DẠNG (trả về trong MỘT khối ```markdown):
---
format: studyvault.lesson
version: 1
title: <tiêu đề>
summary: <một câu mô tả>
tags: [<thẻ>, <thẻ>]
---
<thân bài>

QUY TẮC THÂN BÀI:
- Mục chính dùng "## ", mục con "### ". KHÔNG dùng "# " (tiêu đề đã ở front matter).
- Công thức: $...$ trong dòng, $$...$$ riêng dòng (LaTeX). Code: ```ngôn-ngữ.
- Lưu đồ / sơ đồ: dùng khối ```mermaid (flowchart TD). Bảng: bảng Markdown.
- Ghi chú nổi bật: "> [!NOTE]", "> [!TIP]", "> [!IMPORTANT]", "> [!WARNING]".
- Đáp án / lời giải muốn giấu: <details><summary>Xem đáp án</summary> ... </details>.
- Hình trong tài liệu không chép được: chèn ![Hình N: mô tả ngắn](asset:hinh-N.png) đúng chỗ,
  người soạn sẽ tải ảnh lên sau. Không bịa URL ảnh.
- Không dùng HTML nào khác ngoài <details>, <summary>, <kbd>, <sub>, <sup>, <mark>, <br>.
{{selfCheckText}}
- Ngoài khối ```markdown, không viết gì thêm.
```

### 4.6 `lesson-solve-exam`: giải đề thi tự luận (kiểu `nmthck1`)

Như `lesson-convert`, nhưng nhiệm vụ là "giải chi tiết từng câu của đề đính kèm": mỗi đề là một `##`, mỗi câu là một `###`, có lời giải từng bước, code/lưu đồ nếu đề yêu cầu, ô "Đáp án cuối" ở cuối mỗi câu, và `<!-- pagebreak -->` giữa các đề.

### 4.7 Prompt sửa lỗi (tự sinh)

Sinh từ kết quả kiểm tra, không có form:

```text
Kết quả SVQF bạn gửi có lỗi. Hãy gửi lại CHỈ những câu bị lỗi đã sửa, giữ nguyên "key" của phần và "n"
của câu, theo đúng định dạng SVQF v1 (khối ```json đầy đủ có "format", "version", "sections").

LỖI CẦN SỬA:
- Phần "p1", câu 13: "answer" là "E" nhưng chỉ có 4 phương án.
- Phần "p1", câu 27: thiếu "answer".
- Phần "p2", câu 4: "type" là "multiple" nhưng "answer" không phải mảng.

Nhắc lại quy tắc: {{SPEC_SVQF_RULES_SHORT}}
```

Khi dán kết quả sửa vào, web **thay** các câu trùng (`key` của phần + `n`) thay vì thêm mới.

## 5. Claude Project instructions (F-69)

Nút "Tải hướng dẫn cho Claude Project" sinh file `studyvault-claude-instructions.md` gồm: vai trò, toàn bộ `SPEC_SVQF` + đặc tả SVLF, và bảng "khi tôi nói X thì làm Y" (ví dụ: "trích quiz" → mẫu 4.2, "soạn 30 câu" → 4.3, "giải đề" → 4.4, "làm bài học" → 4.5). Admin tạo một Project trên claude.ai, dán file vào phần instructions. Từ đó chỉ cần đính kèm tài liệu và gõ một câu ngắn, không phải copy prompt mỗi lần.

Biến thể: đóng gói thành **Claude Skill** (thư mục `SKILL.md` + ví dụ, nén `.zip`) để tải lên Claude. Để Phase 6.

## 6. Kiểm tra và an toàn

- Nội dung dán vào là **dữ liệu không tin cậy**: luôn qua zod, Markdown luôn qua sanitize khi hiển thị, không bao giờ `eval`.
- File `.js` cũ (`QUIZ_DATA`) **không chạy**: chỉ cắt chuỗi rồi parse JSON.
- Giới hạn kích thước một lần dán: 5 MB văn bản, 2000 câu.
- Lưu bằng RPC kiểm lại ràng buộc lần nữa ở server (client có thể bị sửa).
- `source` của quiz ghi `via: 'ai-paste'`, mẫu và version mẫu đã dùng, để sau này truy được câu nào đến từ đâu.

## 7. Đo chất lượng (Phase 3)

Bộ tài liệu thử cố định ở `docs/project/plan/fixtures/` (sẽ tạo):

1. Đề cương Triết có đáp án (file gốc nếu còn; không thì in `data.js` của `trietgk1` ra PDF), 1149 câu. Mẫu `quiz-extract`. Đối chiếu với `data.js`: ≥ 99% câu khớp đề + đáp án.
2. Một chương giáo trình bất kỳ. Mẫu `quiz-generate` 40 câu. Không có `E_*`. `W_ANSWER_SKEW` không xuất hiện.
3. Đề `nmthck1` (3 đề mẫu). Mẫu `lesson-solve-exam`. Không có lỗi SVLF, Mermaid dựng được.

Ghi kết quả từng lần thử (mẫu, version mẫu, model Claude, số lỗi/cảnh báo) vào `docs/project/plan/ai-template-log.md` để sửa prompt có căn cứ.
