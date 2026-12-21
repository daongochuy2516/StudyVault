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
  output: 'svqf' | 'svlf';      // TemplateOutput: wizard biết mẫu sinh quiz hay bài học
  outputVersion: 1 | 2;         // SVQF_VERSION (1) hoặc SVLF_VERSION (2), theo output
  title: string; description: string; attachHint: string;
  options: TemplateOption[];    // khai báo form ở bước 2
  body: string;                 // thân mẫu có chỗ trống {{tên}} (admin ghi đè được, P6-08)
  vars(opts?): Record<string, OptionValue>;  // giá trị mọi chỗ trống, tính từ tuỳ chọn
  render(opts?, body?): string; // fillTemplate(body ?? this.body, vars(opts))
  example: string;              // ví dụ đầu ra, test chạy schema trên nó
};
```

- Mỗi mẫu là một file `.ts`. Phần đặc tả định dạng dùng chung lấy từ `src/ai/templates/specs.ts` (`SPEC_SVQF`, `SPEC_SVLF`), để mọi mẫu nói cùng một thứ.
- Danh mục (`src/ai/templates/index.ts`): `QUIZ_TEMPLATES`, `LESSON_TEMPLATES`, `ALL_TEMPLATES`, `templatesFor(output)`, `findTemplate(id)` (mọi mẫu). Wizard dùng `TEMPLATES` / `getTemplate(id)`, hiện chỉ gồm mẫu quiz vì wizard mới đọc SVQF; P4-21 chuyển sang lọc `ALL_TEMPLATES` theo `output`.
- Test (Vitest): với mỗi mẫu, `render()` với tuỳ chọn mặc định không còn `{{…}}` chưa điền, và `example` qua được schema zod. Đổi định dạng mà quên sửa prompt là test đỏ.
- Test thêm: `render(opts) === fillTemplate(body, vars(opts))`, và tập khoá của `vars()` đúng bằng tập chỗ trống của `body`.

### 3.1 Admin sửa mẫu trong web (P6-08, D-37)

- Trang `/admin/prompts` (chỉ admin, mục "Mẫu prompt" trên thanh quản trị). Mẫu đang chọn và chế độ xem nằm trên URL: `?t=<id>&view=edit|preview|diff`.
- Bản sửa lưu ở bảng `prompt_overrides` (một dòng mỗi mẫu: `template_id`, `body`, `based_on_version`, `updated_by`, `updated_at`; xem [06](06-data-model.md)). Người tạo được không gian đọc được (`can_create_space()`: admin, biên tập viên — đúng những người mở được wizard); thành viên không đọc (Claude Skill tải ở /help khi đó dùng mẫu trong code); chỉ admin ghi.
- Chỗ trống hợp lệ của một mẫu = khoá của `vars()` (`PLACEHOLDERS[id]` trong `src/ai/overrides.ts`). Kiểm khi gõ (`checkOverride`): không có chỗ trống lạ, **bắt buộc** còn `{{SPEC_SVQF}}` (mẫu quiz) hoặc `{{SPEC_SVLF}}` (mẫu bài học), không rỗng, ≤ 50 000 ký tự. Sai thì không cho lưu.
- Áp dụng (`applyOverrides` / `withOverride`): wizard và Claude Skill dùng bản sửa **nếu hợp lệ**; bản lưu sai (code đổi chỗ trống, mẫu không còn) bị bỏ qua, dùng bản trong code, trang `/admin/prompts` báo "Bản sửa lỗi". Đọc `prompt_overrides` lỗi (chưa chạy 012, mạng) cũng coi như không có bản sửa.
- `version` vẫn là version của mẫu trong code; lần nhập dùng bản sửa ghi thêm `source.override = true` (hiện nhãn "Mẫu đã sửa" trong Lịch sử nhập).
- `based_on_version` = version code lúc lưu. Code lên version mới hơn → cảnh báo "Code mới hơn"; tab "So với bản gốc" so từng dòng bản trong code với bản đang soạn (`diffLines`). Lưu lại (kể cả không đổi chữ) để ghi version mới, hoặc "Đặt lại mặc định" (xoá dòng).
- Tab "Xem trước": `render({}, bản đang soạn)` với tuỳ chọn mặc định, như bước 3 của wizard.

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

Tuỳ chọn: `count` (mặc định 40), `difficultyMix` (ví dụ 30% dễ, 50% vừa, 20% khó), `types` (chỉ single / có multiple / có true_false / có `short_text`: khoảng 20% câu điền đáp án ngắn, `answer` là mảng mọi cách viết đúng, từ v4), `focus` (chủ đề cần nhấn), `withExplanation` (mặc định có), `language`, `batchSize`.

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

Dùng khi: muốn biến slide / giáo trình / ghi chép thành một bài học dễ đọc trên điện thoại. Code: `src/ai/templates/lessonConvert.ts` (v3).

| Tuỳ chọn | Mặc định | Lựa chọn |
| --- | --- | --- |
| `style` | `faithful` | `faithful` giữ sát tài liệu (chép trung thành, chỉ đổi cách trình bày) · `summary` tóm tắt ôn thi (cuối mỗi `##` có `> [!IMPORTANT]` ý cần nhớ) · `explain` giải thích kỹ (thêm ví dụ; kiến thức ngoài tài liệu đặt trong `> [!NOTE]` mở đầu "Ngoài tài liệu:") |
| `length` | `auto` | `auto` · `short` · `long`. **Không áp dụng với `faithful`** (prompt ghi "như tài liệu gốc"), vì chép trung thành thì không rút gọn hay thêm ý |
| `withSelfCheck` | `false` | Cuối mỗi `##` thêm `### Tự kiểm tra` 2–4 câu, đáp án trong `<details>`; là phần cuối cùng của mục, sau callout ý cần nhớ của `summary` |
| `withQuiz` | `false` | "Câu hỏi kiểm tra cuối mỗi mục" (v3, P6-16): cuối mỗi `##` thêm 1–3 câu hỏi nhúng `:::quiz` viết thẳng ([07 §2.7](07-content-formats.md#27-câu-hỏi-nhúng-quiz-svlf-v2)), chủ yếu `single` 3–4 phương án, có `explanation`; đặt sau callout ý cần nhớ, trước `### Tự kiểm tra`; mục chỉ vài dòng thì bỏ qua. Người học chọn đáp án ngay trong bài, web chấm trên máy, không ghi lượt làm |
| `language` | `source` | `source` giữ ngôn ngữ tài liệu · `vi` · `en` (dịch sát nghĩa, giữ code / công thức / tên riêng). Với `faithful`, prompt nói rõ dịch sát nghĩa từng câu thay cho "giữ câu chữ" (vẫn giữ thứ tự, cấu trúc, đủ nội dung). SVLF không có trường ngôn ngữ nên đây chỉ là câu lệnh |
| `batchSize` | 5 | 1–30 mục `##` mỗi lô |

Quy tắc chép trung thành (`faithful`): giữ thứ tự và câu chữ; chỉ sửa lỗi hiển thị do chuyển đổi PDF (vỡ dòng, khoảng trắng thừa, dấu tiếng Việt bị tách, gạch nối cuối dòng); không sửa chính tả, dấu câu, kiểu dấu ngoặc kép; không tóm tắt, không thêm ý; bỏ đầu trang / chân trang / số trang lặp lại. Ở mọi phong cách: giữ chính xác thuật ngữ, công thức, số liệu, tên riêng, code; hình đơn giản vẽ lại bằng Mermaid hoặc bảng.

Khung prompt:

```text
Bạn là người biên soạn tài liệu cho web học tập StudyVault. Tôi đính kèm tài liệu nguồn.

NHIỆM VỤ: Viết một bài học theo định dạng SVLF bên dưới từ tài liệu này, dễ đọc trên điện thoại.
- Phong cách: {{styleText}}
- Độ dài: {{lengthText}}
- Ngôn ngữ: {{languageText}}
- Cấu trúc: mỗi chương / mục lớn là một "## ", mục nhỏ là "### ". …
- Tự kiểm tra: {{selfCheckText}}
- Câu hỏi nhúng: {{quizText}}
- "title" … "summary" … "tags" …

{{SPEC_SVLF}}   ← batchRule: cắt lô ở đầu một mục "## " (mục quá dài thì ở đầu một "### ")

Trước khi trả lời, tự kiểm tra: không bỏ sót chương / mục nào; không có heading "# "; …
```

### 4.6 `lesson-solve-exam`: giải đề thi tự luận (kiểu `nmthck1`)

Dùng khi: có đề tự luận (một hoặc nhiều đề) chưa có lời giải. Đề trắc nghiệm thuần thì dùng `quiz-solve`. Code: `src/ai/templates/lessonSolveExam.ts` (v3; v3 chỉ đổi theo `SPEC_SVLF`, không tự thêm `:::quiz`).

| Tuỳ chọn | Mặc định | Lựa chọn |
| --- | --- | --- |
| `detail` | `full` | `full` chi tiết từng bước · `brief` ngắn gọn |
| `hideSolution` | `false` | Mọi thứ sau đề bài của câu (bắt đầu bằng dòng `**Lời giải.**`) nằm trong một `<details><summary>Xem lời giải</summary>` để người học tự làm trước |
| `layout` | `flow` | `flow` không ghi `layout` · `paged` ghi `layout: paged` (mỗi đề một trang nhờ `<!-- pagebreak -->`) |
| `language` | `source` | Như 4.5. Chọn `vi` / `en` mà đề khác ngôn ngữ thì đề bài dịch sát nghĩa thay cho chép nguyên văn; các nhãn `### Câu N.`, `**Đề bài.**`, `**Lời giải.**`, `**Đáp án cuối:**`, `**Chưa chắc chắn:**` giữ nguyên, không dịch |
| `batchSize` | 5 | 1–30 câu mỗi lô (đếm mọi đề) |

Cấu trúc bắt buộc:

````markdown
## Đề thi mẫu số 1

### Câu 1. <yêu cầu tóm tắt>

**Đề bài.** <chép nguyên văn, kể cả số điểm>

**Lời giải.**

1. …
2. …   (code chạy được; lưu đồ bằng ```mermaid nếu đề yêu cầu)

> [!IMPORTANT]
> **Đáp án cuối:** …

> [!WARNING]
> **Chưa chắc chắn:** …   (chỉ khi không chắc: đề mờ, có thể sai, thiếu dữ kiện, nhiều cách hiểu)

<!-- pagebreak -->

## Đề thi mẫu số 2
````

- Chép đề theo cùng quy tắc trung thành như `quiz-solve`; không bỏ sót câu.
- Câu nhiều ý: mỗi ý mở đầu `**a)**`, ô đáp án liệt kê từng ý. Câu trắc nghiệm lẫn trong đề: phương án thành danh sách `- A. …`, ô đáp án ghi chữ cái.
- Kiểm tra lại trước khi ghi đáp án (thay số, chạy tay code).
- Chia lô: chỉ cắt ở đầu một câu `###`; lô bắt đầu giữa đề không lặp lại `##` của đề; lô bắt đầu ở đề mới mở bằng `<!-- pagebreak -->`.

### 4.6a Phần đặc tả dùng chung cho bài học (`SPEC_SVLF`)

Trong `src/ai/templates/specs.ts`, chèn vào cuối cả hai mẫu bài học và vào file hướng dẫn Claude Project. Một chỗ trống `{{batchRule}}` (mỗi mẫu cắt lô một kiểu). Nội dung bám parser `src/formats/svlf.ts` ([07 §2](07-content-formats.md#2-svlf-v1--v2-bài-học)):

- Đầu ra là **một** khối mở bằng ````` ````markdown ````` (bốn dấu `` ` ``) để khối ```` ``` ```` bên trong không làm đứt; kèm khung mẫu front matter + `##` / `###` (test xác nhận khung qua parser không lỗi, không cảnh báo).
- Front matter: chỉ sáu khoá `format`, `version`, `title`, `summary`, `tags`, `layout`; một cấp, sát lề, không khoá con; giá trị có `#` hoặc bắt đầu bằng `[ { " ' | >` thì đặt trong nháy kép; `tags` dạng `[a, b]`; giới hạn lấy từ `SVLF_LIMITS` ([07 §2.5](07-content-formats.md#25-front-matter-tập-con-yaml)).
- Thân bài: không `# `, heading đầu là `##`, không nhảy cấp (`W_H1`, `W_HEADING_SKIP`); không dùng dòng `---` / `===` làm đường kẻ (thành heading setext); dấu `$` không phải công thức (giá tiền, biến shell) viết `\$` vì trình đọc (`remark-math`) coi một `$` trơn là mở công thức, trong code thì giữ nguyên; code fence luôn có tên ngôn ngữ, không có thì `text` (`W_CODE_LANG`); Mermaid `flowchart TD`, nhãn có ký tự đặc biệt đặt trong nháy kép; callout `NOTE` `TIP` `IMPORTANT` `WARNING` `CAUTION`; `<details>` có dòng trống quanh nội dung; chỉ HTML trong `SVLF_ALLOWED_HTML` (`W_HTML`); `<!-- pagebreak -->`.
- Phiên bản: `SVLF_VERSION` = 2 từ P6-16 bước 2 (khung mẫu và mọi ví dụ ghi `version: 2`); parser vẫn nhận bài `version: 1`.
- Câu hỏi nhúng `:::quiz` ([07 §2.7](07-content-formats.md#27-câu-hỏi-nhúng-quiz-svlf-v2)): **chỉ thêm khi nhiệm vụ của mẫu hoặc người dùng yêu cầu** (mẫu `lesson-convert` với `withQuiz`; hướng dẫn Project / Skill khi người dùng nói "có câu hỏi kiểm tra"). Đặc tả có ví dụ khối viết thẳng (`QUIZ_EMBED_EXAMPLE`, test chạy parser trên nó) và quy tắc: dòng `:::quiz` / `:::` sát lề trái, có dòng trống trước sau, không nằm trong danh sách / callout / bảng / code, chỉ có JSON bên trong (không bọc ```` ```json ````); trường `type` `stem` `options` `answer` `explanation` (không `lockOptions` vì câu nhúng không trộn phương án); luật đáp án như SVQF; JSON chuẩn, dấu `\` của LaTeX viết `\\` trong chuỗi (một dấu như `"\frac"` thành ký tự điều khiển, JSON vẫn đọc được: trình soạn báo `W_QUIZ_ESCAPE`; `"\cdot"` làm JSON hỏng: `W_QUIZ_JSON`); giới hạn độ dài lấy từ `SVQF_LIMITS`. Dạng tham chiếu `:::quiz item="…" ref="p1/12"` chỉ khi người dùng đưa sẵn slug quiz và số câu (Claude không biết dữ liệu trên web).
- Ảnh: không bịa URL; hình không vẽ lại được thì `![Hình N: mô tả](asset:hinh-N.png)`, tên chữ thường `[a-z0-9._-]` (`W_ASSET_NAME`), N liên tục qua các lô. Sau khối liệt kê "Ảnh cần tải lên:" `- <tên>: <hình nào, trang mấy>` để người soạn biết ảnh nào ứng với tên nào.
- Chia lô: mỗi lô là một khối đầy đủ, front matter chép y nguyên lô 1, thân bài nối tiếp; dòng trạng thái `Còn tiếp — trả lời 'tiếp' để lấy lô sau` / `HẾT` như mẫu quiz ([07 §2.6](07-content-formats.md#26-bóc-từ-câu-trả-lời-của-claude-và-chia-lô)).

Test (`src/ai/templates/lessonTemplates.test.ts`): snapshot prompt mặc định và một biến thể của mỗi mẫu (biến thể `lesson-convert` bật `withQuiz`); ví dụ `:::quiz` của đặc tả (inline + tham chiếu) qua parser không cảnh báo, viết một dấu `\` thì `W_QUIZ_JSON` (`\cdot`) hoặc `W_QUIZ_ESCAPE` (`\frac`), ghi `version: 1` thì `W_QUIZ_V1`; ví dụ `lesson-convert` chèn khối cuối mỗi mục `##` theo đúng hướng dẫn vẫn không cảnh báo; mọi tổ hợp tuỳ chọn không còn `{{…}}`; `example` của mỗi mẫu qua `parseLessonInput` không lỗi, không cảnh báo, danh sách ảnh khớp `asset:`; chia ví dụ `lesson-solve-exam` thành hai lô theo quy tắc rồi nối lại ra đúng bài gốc.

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

Nút "Tải hướng dẫn cho Claude Project" sinh file `studyvault-claude-instructions.md` (`src/ai/instructions.ts`, hướng dẫn v5; mẫu quiz v3 thêm quy tắc `\$`; v5: SVLF v2, dòng "làm bài học" của bảng lệnh nói khi nào thêm câu hỏi nhúng `:::quiz`) gồm: vai trò, toàn bộ `SPEC_SVQF` + `SPEC_SVLF`, và bảng "khi tôi nói X thì làm Y" (ví dụ: "trích quiz" → mẫu 4.2, "soạn 30 câu" → 4.3, "giải đề" → 4.4, "làm bài học" → 4.5, "giải đề tự luận" → 4.6). Admin tạo một Project trên claude.ai, dán file vào phần instructions. Từ đó chỉ cần đính kèm tài liệu và gõ một câu ngắn, không phải copy prompt mỗi lần.

### 5.1 Claude Skill (P6-25)

Nút "Tải Claude Skill (.zip)" (bước 3 của wizard, cạnh nút tải hướng dẫn Project; và mục `/help#claude-skill`) sinh `studyvault-import-skill.zip` ngay trên trình duyệt (`src/ai/skill.ts`, `buildSkillFiles(overrides)` + `buildSkillZip`; thư viện nén `fflate` tải lười khi bấm). Gói gồm bản mẫu admin đã sửa (nếu hợp lệ):

```text
studyvault-import/
  SKILL.md                    front matter name + description, bảng "khi nào dùng mẫu nào", quy trình
  templates/<id>.md           prompt của từng mẫu, điền tuỳ chọn mặc định (ghi chú nếu là bản admin sửa;
                              lesson-convert ghi chú cách bật câu hỏi nhúng khi người dùng xin)
  reference/svqf.md           đặc tả SVQF (như file hướng dẫn Project)
  reference/svlf.md           đặc tả SVLF
  examples/<id>.json | .md    ví dụ đầu ra của từng mẫu
```

- `name: studyvault-import` (≤ 64 ký tự, `[a-z0-9-]`, không chứa "claude" / "anthropic"); `description` ≤ 1024 ký tự, không có thẻ XML, ghi bằng chuỗi JSON trong YAML (có dấu `:`). Test kiểm các ràng buộc này, parse lại mọi ví dụ và giải nén lại zip.
- Cài: claude.ai → Settings → Capabilities → bật Skills → "Upload skill" → chọn file zip. Admin sửa mẫu (hoặc web cập nhật mẫu) thì tải lại và tải lên thay bản cũ.
- Khác Claude Project: skill dùng được trong mọi cuộc trò chuyện. `SKILL_VERSION` tăng khi đổi bố cục gói hoặc nội dung `SKILL.md` ngoài phần lấy từ mẫu / đặc tả (v2: SVLF v2, dòng `lesson-convert` của bảng chọn mẫu nhắc "có câu hỏi kiểm tra"). Prompt trong `templates/lesson-convert.md` điền tuỳ chọn mặc định nên ghi "không thêm khối `:::quiz`"; đầu file có ghi chú (`TEMPLATE_NOTES` trong `skill.ts`): người dùng xin "có câu hỏi kiểm tra" thì dòng "Câu hỏi nhúng" đổi thành câu của `withQuiz` bật (`QUIZ_ON`), để `SKILL.md` và file mẫu không mâu thuẫn.

## 6. Kiểm tra và an toàn

- Nội dung dán vào là **dữ liệu không tin cậy**: luôn qua zod, Markdown luôn qua sanitize khi hiển thị, không bao giờ `eval`.
- File `.js` cũ (`QUIZ_DATA`) **không chạy**: chỉ cắt chuỗi rồi parse JSON.
- Giới hạn kích thước một lần dán: 5 MB văn bản, 2000 câu.
- Lưu bằng RPC kiểm lại ràng buộc lần nữa ở server (client có thể bị sửa).
- `source` của quiz ghi `via: 'ai-paste'`, mẫu và version mẫu đã dùng, để sau này truy được câu nào đến từ đâu.
- Mỗi lần lưu bằng wizard (và mỗi lần nhập file SVQF) ghi một dòng `import_runs` kèm ảnh chụp phần bị ghi đè (P6-07, D-37). Bước Lưu xong không tự chuyển trang mà hiện "Đã lưu · Hoàn tác" (hoàn tác ngay lần vừa lưu), nút mở trang soạn và nút "Nhập lô khác"; thanh bước và nút Quay lại ẩn đi để không lưu trùng cùng lô (sau khi hoàn tác thì có "Sửa lại rồi lưu" để quay về bước Lưu với lô cũ). Trang soạn quiz (tab "Xuất / Nhập file") và trang soạn bài học có mục "Lịch sử nhập": hoàn tác được lần mới nhất chưa hoàn tác; mục đã sửa sau lần nhập (kể cả đổi tiêu đề / tóm tắt bài học ở tab Mục) thì hỏi lại trước khi ghi đè; ảnh chụp > 8 MB thì lần đó "quá lớn để hoàn tác".

## 7. Đo chất lượng (Phase 3)

Bộ tài liệu thử cố định ở `docs/project/plan/fixtures/` (sẽ tạo):

1. Đề cương Triết có đáp án (file gốc nếu còn; không thì in `data.js` của `trietgk1` ra PDF), 1149 câu. Mẫu `quiz-extract`. Đối chiếu với `data.js`: ≥ 99% câu khớp đề + đáp án.
2. Một chương giáo trình bất kỳ. Mẫu `quiz-generate` 40 câu. Không có `E_*`. `W_ANSWER_SKEW` không xuất hiện.
3. Đề `nmthck1` (3 đề mẫu). Mẫu `lesson-solve-exam`. Không có lỗi SVLF, Mermaid dựng được.

Ghi kết quả từng lần thử (mẫu, version mẫu, model Claude, số lỗi/cảnh báo) vào `docs/project/plan/ai-template-log.md` để sửa prompt có căn cứ.
