# 07 · Định dạng nội dung

Ba định dạng trao đổi:

- **SVQF** (*StudyVault Quiz Format*): JSON cho quiz.
- **SVLF** (*StudyVault Lesson Format*): Markdown có front matter cho bài học.
- **SVAF** (*StudyVault Answer-key Format*, batch E, D-53): JSON chỉ chứa bảng đáp án của một đề thi PDF (§3).

Cả ba được thiết kế để **AI viết ra đúng dễ dàng** (khoá dễ đọc, đáp án bằng chữ cái thay vì chỉ số 0-based, ít lồng nhau) và để **web kiểm tra chặt** bằng zod. Schema zod ở `src/formats/` là nguồn sự thật. File này mô tả bằng lời và ví dụ. Prompt mẫu ở [08](08-ai-import-assistant.md) chép lại phần đặc tả rút gọn từ đây, nên **đổi định dạng thì phải tăng `version` và sửa prompt cùng lúc**.

## 1. SVQF v1

### 1.1 Ví dụ

```json
{
  "format": "studyvault.quiz",
  "version": 1,
  "title": "Triết học Mác – Lênin · Giữa kỳ 1",
  "language": "vi",
  "sections": [
    {
      "key": "p1",
      "title": "Phần 1",
      "description": "Bài tập hỏi đáp Phần 1",
      "questions": [
        {
          "n": 1,
          "stem": "Hình thức tồn tại của vật chất là gì?",
          "options": ["Không gian, thời gian", "Vận động, phát triển", "Nguyên nhân, kết quả", "Linh hồn, ý niệm"],
          "answer": "A",
          "explanation": "Vận động là **phương thức** tồn tại; không gian và thời gian là **hình thức** tồn tại.",
          "source": "Đề cương tr. 3"
        },
        {
          "n": 2,
          "type": "multiple",
          "stem": "Những phạm trù nào thuộc cặp phạm trù của phép biện chứng duy vật?",
          "options": ["Cái chung – cái riêng", "Vật chất – ý thức", "Nguyên nhân – kết quả", "Tồn tại – tư duy"],
          "answer": ["A", "C"]
        },
        {
          "n": 3,
          "type": "true_false",
          "stem": "Ý thức có trước, vật chất có sau là quan điểm duy vật.",
          "answer": false
        },
        {
          "n": 4,
          "stem": "Điều kiện ra đời của triết học?",
          "options": ["Nguồn gốc nhận thức", "Nguồn gốc xã hội", "Cả A và B", "Không có đáp án đúng"],
          "answer": "C",
          "lockOptions": true,
          "confidence": "low",
          "note": "Tài liệu không ghi đáp án câu này, đáp án do AI suy luận."
        }
      ]
    }
  ]
}
```

### 1.2 Trường cấp gốc

| Trường | Bắt buộc | Kiểu | Ghi chú |
| --- | --- | --- | --- |
| `format` | ✅ | `"studyvault.quiz"` | |
| `version` | ✅ | `1` | |
| `title` | | string | Gợi ý tên quiz khi tạo mới |
| `language` | | string, mặc định `"vi"` | |
| `sections` | ✅ | mảng ≥ 1 | |

### 1.3 Phần (`sections[]`)

| Trường | Bắt buộc | Kiểu | Ghi chú |
| --- | --- | --- | --- |
| `key` | | string `^[a-z0-9_-]{1,32}$` | Khoá ổn định. Không có thì sinh từ `title`. Hai lần dán cùng `key` thì **gộp** vào cùng một phần (để chia lô) |
| `title` | ✅ | string | |
| `description` | | string | |
| `questions` | ✅ | mảng ≥ 1 | |

### 1.4 Câu hỏi (`questions[]`)

| Trường | Bắt buộc | Kiểu | Ghi chú |
| --- | --- | --- | --- |
| `n` | | số nguyên ≥ 1 | Số câu theo tài liệu gốc. Không có thì đánh số tiếp theo |
| `type` | | `"single"` (mặc định) · `"multiple"` · `"true_false"` · `"short_text"` | |
| `stem` | ✅ | string Markdown, ≤ 5000 ký tự | Công thức `$...$`, code fence, bảng, khối ```` ```mermaid ````, ảnh `asset:` (§1.8) |
| `options` | ✅ trừ `true_false`, `short_text` | mảng string 2–10 phần tử | **Không** ghi tiền tố "A.", "B." trong nội dung |
| `answer` | ✅ | xem bảng dưới | |
| `explanation` | | string Markdown | Như `stem`. Ảnh chỉ có ở lời giải là dữ liệu đáp án: với quiz kín chỉ mở sau khi nộp, khi công tắc bật (§1.8) |
| `lockOptions` | | boolean | Không trộn phương án. Bật khi có phương án kiểu "Cả A và B", "Tất cả đều đúng", "Không có đáp án nào đúng" |
| `tags` | | string[] | Ví dụ `["chương 2", "phép biện chứng"]` |
| `difficulty` | | 1 · 2 · 3 | Dễ · vừa · khó |
| `source` | | string | Vị trí trong tài liệu |
| `confidence` | | `"high"` (mặc định) · `"low"` | `low` = AI không chắc (tài liệu thiếu đáp án, đề mờ). Web gắn cờ `ai_unsure` để admin duyệt |
| `note` | | string | Ghi chú cho admin, không hiện cho người học |

**Đáp án theo loại:**

| `type` | `answer` | Ví dụ |
| --- | --- | --- |
| `single` | một chữ cái | `"B"` |
| `multiple` | mảng chữ cái, ≥ 1, không trùng | `["A", "C"]` |
| `true_false` | boolean | `true` |
| `short_text` | mảng string các đáp án chấp nhận | `["Hồ Chí Minh", "Nguyễn Ái Quốc"]` |

Chữ cái `A`…`J` ứng với phương án thứ 1…10. Khi lưu, web đổi phương án thành `[{ id: "a", md }, …]` và đáp án thành id tương ứng ([06](06-data-model.md)).

### 1.5 Kiểm tra

**Lỗi (chặn lưu):**

| Mã | Điều kiện |
| --- | --- |
| `E_JSON` | Không bóc được JSON hợp lệ (đã thử cả JSON5) |
| `E_FORMAT` | Thiếu / sai `format`, `version` |
| `E_REQUIRED` | Thiếu trường bắt buộc |
| `E_OPTIONS_COUNT` | Số phương án ngoài 2–10 với `single` / `multiple` |
| `E_ANSWER_RANGE` | Chữ cái đáp án vượt số phương án |
| `E_ANSWER_TYPE` | Kiểu `answer` không khớp `type` |
| `E_EMPTY` | Đề hoặc phương án rỗng sau khi bỏ khoảng trắng |
| `E_LIMIT` | > 2000 câu trong một lần nhập, hoặc vượt độ dài |

`E_EMPTY` còn bắt đáp án `short_text` có ký tự nhưng chuẩn hoá ra rỗng (chỉ dấu kết hợp, khoảng trắng lạ như NEL, U+001C…), kèm `params.reason = 'normalized'`: cùng phép chuẩn hoá với lúc chấm (`normalizeShortText` = `progress_normalize_text`), khớp trigger `questions_short_text_check` của `013_srs.sql`. Không đổi định dạng (server đã từ chối từ 013), nên không tăng `version`.

**Cảnh báo (cho lưu, hiện để duyệt):**

| Mã | Điều kiện |
| --- | --- |
| `W_DUP_STEM` | Đề trùng với câu khác (trong lần dán hoặc trong quiz có sẵn), so sau khi bỏ dấu, viết thường, gộp khoảng trắng |
| `W_DUP_OPTION` | Hai phương án giống nhau trong một câu |
| `W_NUMBER_GAP` | Số `n` nhảy cóc hoặc trùng trong một phần |
| `W_PREFIX` | Phương án bắt đầu bằng "A.", "B)", … (web đề nghị bỏ tự động) |
| `W_LOW_CONFIDENCE` | `confidence: "low"` |
| `W_LOCK_SUGGEST` | Có phương án kiểu "tất cả / cả A và B" mà chưa bật `lockOptions` (đề nghị bật) |
| `W_MISSING_ASSET` | Có `asset:` chưa có trong không gian |
| `W_ANSWER_SKEW` | Đáp án dồn về một chữ cái > 60% (dấu hiệu AI sinh lệch) |
| `W_ASSET_NAME` | Tên sau `asset:` sai dạng (chỉ `a-z`, `0-9`, `.`, `-`, `_`, ≤ 120 ký tự, khớp `assets.name`) (batch E) |
| `W_LATEX_ESCAPE` | Khối JSON có dấu `\` của LaTeX đã được tự sửa trước khi parse (§1.6 bước 1b); một cảnh báo mỗi khối kèm số chỗ sửa, lệnh đầu tiên và dòng. Nhắc người soạn xem lại công thức ở bước Xem trước |
| `W_MATH_DELIM` | Công thức viết bằng `\( \)` / `\[ \]` ngoài code (KaTeX của web chỉ đọc `$…$`, `$$…$$`); "Sửa tự động" đổi sang `$` |
| `W_AI_ARTIFACT` | Còn dấu trích dẫn của giao diện chat (`【4:0†nguồn】`, `[cite: 3]`, `:contentReference[oaicite:…]`) ngoài code; "Sửa tự động" bỏ đi |
| `W_NUMERIC_VARIANT` | Đáp án `short_text` là số thập phân mà thiếu cách viết kia (`0,5` ↔ `0.5`; bỏ qua số có đúng 3 chữ số sau dấu khi phần nguyên khác 0, có thể là phân cách hàng nghìn). Chấm không coi hai cách viết là một (giữ khớp bộ mẫu chấm 013), nên phải liệt kê cả hai; "Sửa tự động" thêm vào |
| `W_SHARED_EXPLANATION_ASSET` | Quiz đích là quiz kín và lời giải dùng ảnh dùng chung (`_shared`) của không gian: ai xem được không gian ký được ảnh đó trước khi nộp (D-52). Dùng ảnh riêng của mục |

Bảng đáp án SVAF có thêm cảnh báo riêng (§3.4). Mỗi lỗi/cảnh báo có **đường dẫn**: `sections[0].questions[12].answer`, hiển thị thành "Phần 1 · Câu 13 · Đáp án".

### 1.6 Bóc JSON từ văn bản dán vào

`src/formats/extractJson.ts`, theo thứ tự:

1. Nếu có khối ```` ```json ```` (hoặc ```` ``` ````): lấy **tất cả** các khối, mỗi khối là một lô.
   **Bước 1b: sửa dấu `\` của LaTeX** (batch E, D-52, `src/formats/jsonRepair.ts`): AI hay viết `"$\frac{1}{2}$"` thay vì `"$\\frac{1}{2}$"`; `JSON.parse` đọc `\f` thành form feed (công thức hỏng lặng lẽ), JSON5 đọc escape lạ (`\s`, `\c`) thành chữ trơn. Chỉ quét bên trong chuỗi (`"…"`, `'…'`) và nhân đôi dấu `\` chắc chắn là của LaTeX:
   - `\"`, `\'`, `\\`, `\/`, `\` + xuống dòng (nối dòng JSON5), `\u` + 4 chữ số hex: escape hợp lệ, giữ nguyên. `\u` không kèm hex (`\underline`, `\uparrow`): nhân đôi.
   - `\b`, `\f` + ít nhất một chữ cái ASCII (`\frac`, `\beta`, `\binom`, `\forall`): nhân đôi ở mọi chỗ.
   - `\r`, `\t` + chữ cái (`\times`, `\theta`, `\text`, `\right`): nhân đôi chỉ trong công thức.
   - `\n` + một lệnh LaTeX bắt đầu bằng n (`\neq`, `\nabla`, `\notin`…) không có chữ dính sau: chỉ trong công thức.
   - Còn lại (`\c`, `\s`, `\{`, `\,`, `\$`, chữ số, khoảng trắng…) là escape sai của JSON: nhân đôi (`\$` thành ký hiệu đô la thoát của Markdown).
   - "Trong công thức": `$` / `$$` bật tắt, `$` đứng sau một dấu `\` không tính. Ba luật `r` / `t` / `n` là mơ hồ (`\n` + `u` có thể là xuống dòng rồi chữ u), nên theo dấu hiệu của cả văn bản: có cặp `\\` + chữ (người viết đã nhân đôi đúng) mà không có chỗ sửa chắc chắn nào → bỏ luật mơ hồ; có chỗ sửa chắc chắn mà không có `\\` + chữ → áp dụng hết; còn lại áp dụng, trừ `\n` ngay sau `$$` mở công thức.
   - Bản đã sửa vẫn không parse được thì thử lại bản gốc (vị trí lỗi tính trên bản gốc). Có sửa → cảnh báo `W_LATEX_ESCAPE`. Rủi ro còn lại: `$` tiền tệ làm "trong công thức" bật nhầm tới hết chuỗi; cảnh báo đưa người soạn tới bước xem trước.
2. Không có khối: tìm `{` đầu tiên tới `}` khớp cuối cùng (cũng qua bước 1b).
3. `JSON.parse`. Lỗi thì thử `JSON5.parse` (chịu dấu phẩy thừa, chú thích, nháy đơn).
4. Vẫn lỗi: báo `E_JSON` kèm dòng/cột và 2 dòng xung quanh.
5. Nhiều lô: gộp theo `sections[].key` (hoặc `title`), nối câu theo thứ tự.

Không đổi định dạng (JSON viết đúng vẫn đọc như cũ), nên không tăng `version`.

Chuẩn hoá trước khi kiểm tra: bỏ khoảng trắng đầu/cuối, đổi `\r\n` thành `\n`, chuẩn hoá Unicode NFC (tiếng Việt dán từ PDF hay bị dạng NFD).

### 1.7 Chuyển từ dữ liệu cũ `window.QUIZ_DATA`

Dữ liệu `trietgk1-assets/data.js`:

```js
window.QUIZ_DATA = { banks: [ { id, name, desc, qs: [ { n, q, o: [..], a: 0, k?: 1 } ] } ] }
```

| Cũ | SVQF |
| --- | --- |
| `banks[].id` | `sections[].key` |
| `banks[].name` | `sections[].title` |
| `banks[].desc` | `sections[].description` |
| `qs[].n` | `n` |
| `qs[].q` | `stem` |
| `qs[].o` | `options` |
| `qs[].a` (0-based) | `answer` = chữ cái `"ABCDEFGHIJ"[a]` |
| `qs[].k` truthy | `lockOptions: true` |

`src/formats/legacyQuizData.ts` nhận cả nội dung file `.js` (bỏ tiền tố `window.QUIZ_DATA=` và dấu `;` cuối) lẫn JSON thuần.

### 1.8 Ảnh và Mermaid trong quiz (batch E, D-52)

SVQF **giữ v1**: `asset:` trong đề / phương án / lời giải đã hợp lệ từ v1, Mermaid là tính năng hiển thị.

- Markdown gọn của quiz (đề, phương án, lời giải) vẽ khối ```` ```mermaid ```` và ảnh `asset:` (qua `MarkdownAssetsProvider`, URL ký theo danh sách `assets` trong payload của `get_quiz_content`).
- Mẫu prompt dặn AI: bảng số liệu → bảng Markdown; lưu đồ, sơ đồ khối, cây → khối `mermaid`; hình học, đồ thị hàm số, hình TikZ, mạch điện, ảnh chụp → ảnh `![Hình: mô tả ngắn](asset:<tên>)`. Không bao giờ chép mã TikZ, không bịa URL, không dùng ảnh ngoài. Tên ảnh: `<key>-c<n>.png` cho hình của câu (thêm `-2`, `-3`…), `<key>-c<n>-<a|b|…>.png` cho hình của một phương án, `<key>-c<n>-giai.png` cho hình chỉ có trong lời giải; tên và mô tả ảnh không được lộ đáp án. Sau khối JSON là danh sách `Ảnh cần tải lên:` (mỗi dòng `- <tên>: <hình nào, câu mấy, trang mấy>`) để wizard đối chiếu.
- Luồng quiz (wizard, trình soạn câu) luôn tải ảnh vào thư mục của chính quiz (ảnh riêng của mục). Ảnh là duy nhất theo (không gian, tên), nên tên trùng ảnh của mục khác thì wizard đề nghị thêm tiền tố (`renameQuizAssets`, rủi ro E-R15).
- Ảnh **chỉ** có trong lời giải là dữ liệu đáp án: với quiz kín chỉ mở sau khi nộp, khi công tắc `showExplanationInExam` bật (04 §5). Ảnh dùng chung trong lời giải của quiz kín → `W_SHARED_EXPLANATION_ASSET`.
- Client dò `asset:` bỏ qua code fence và code inline (`markdownScan.ts`, chung với SVLF); server (`markdown_asset_refs`) không bỏ code, nên tên ảnh viết trong code span của đề vẫn tính là ảnh của đề (rủi ro nhỏ, ghi ở 10 §4c).

## 2. SVLF v1 / v2 (bài học)

### 2.1 Ví dụ

````markdown
---
format: studyvault.lesson
version: 2
title: Giải đề thi mẫu số 1 · Nhập môn tin học
summary: Lời giải chi tiết 5 câu, có lưu đồ và code C.
tags: [đề thi mẫu, lưu đồ]
---

## Câu 1. Đổi hệ cơ số

Đổi $45_{10}$ sang hệ nhị phân:

$$45 = 32 + 8 + 4 + 1 = 101101_2$$

> [!TIP]
> Chia liên tiếp cho 2, đọc số dư từ dưới lên.

## Câu 2. Lưu đồ tính tổng

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[/Nhập n/]
  B --> C[S = 0, i = 1]
  C --> D{i <= n?}
  D -- Đúng --> E[S = S + i; i = i + 1] --> D
  D -- Sai --> F[/In S/] --> G([Kết thúc])
```

```c
int sum(int n) {
    int s = 0;
    for (int i = 1; i <= n; i++) s += i;
    return s;
}
```

![Hình 1: Sơ đồ khối máy tính](asset:so-do-khoi.png)

<details>
<summary>Xem đáp án gợi ý</summary>

Đáp án là **15** khi n = 5.

</details>

<!-- pagebreak -->

## Câu 3. …
````

### 2.2 Front matter

| Trường | Bắt buộc | Ghi chú |
| --- | --- | --- |
| `format` | ✅ | `studyvault.lesson` |
| `version` | ✅ | `1` hoặc `2`. `2` bắt buộc khi thân bài có khối `:::quiz` ([§2.7](#27-câu-hỏi-nhúng-quiz-svlf-v2)). Mẫu prompt và Claude Skill ghi `2` (`SVLF_VERSION`; `serializeSvlf` cũng vậy, hiện chưa có nơi gọi ngoài test). Trình soạn bài học chỉ sửa thân bài, không ghi lại front matter; bài `1` cũ vẫn được nhận |
| `title` | ✅ | Thành `items.title` |
| `summary` | | Thành `items.summary` |
| `tags` | | |
| `layout` | | `flow` (mặc định) · `paged` |

### 2.3 Cú pháp được hỗ trợ

| Cú pháp | Hiển thị bằng |
| --- | --- |
| GFM: heading, danh sách, bảng, danh sách việc, gạch ngang, link tự động, chú thích cuối | remark-gfm |
| `$…$`, `$$…$$` | remark-math + rehype-katex. Một `$` trơn luôn mở công thức, nên dấu `$` thường (giá tiền, biến shell) viết `\$`; trong code fence và `` `…` `` thì giữ nguyên |
| Code fence có tên ngôn ngữ | Shiki, nút copy |
| ```` ```mermaid ```` | Mermaid (tải lười) |
| `> [!NOTE]` `> [!TIP]` `> [!IMPORTANT]` `> [!WARNING]` `> [!CAUTION]` | Callout kiểu GitHub |
| `<details><summary>` | Khối gập (thẻ được phép trong sanitize) |
| `![alt](asset:ten.png)` | Ảnh trong Storage, đổi sang signed URL |
| `<!-- pagebreak -->` | Ngắt trang ở chế độ `paged` / khi in |
| `:::quiz …` (v2) | Câu hỏi nhúng chấm ngay trong bài ([§2.7](#27-câu-hỏi-nhúng-quiz-svlf-v2)) |
| HTML khác | **Bị lọc bỏ** (rehype-sanitize), trừ `details`, `summary`, `kbd`, `sub`, `sup`, `mark`, `br` |

Heading cấp 2 (`##`) là mục chính của mục lục; cấp 3 là mục con. Không dùng `#` trong thân bài (tiêu đề lấy từ front matter).

### 2.4 Kiểm tra

- Lỗi: thiếu front matter / `format` / `title`; YAML hỏng.
- Cảnh báo: có `# ` trong thân bài; `asset:` chưa upload (`W_MISSING_ASSET`, liệt kê để upload ngay trong wizard); khối Mermaid không dựng được (thử dựng trong lúc xem trước); code fence không có tên ngôn ngữ; HTML sẽ bị lọc; khối `:::quiz` hỏng (`W_QUIZ_*`, [§2.7](#27-câu-hỏi-nhúng-quiz-svlf-v2)).

### 2.5 Front matter: tập con YAML

`src/formats/svlf.ts` không dùng thư viện YAML mà đọc một tập con, đủ cho sáu khoá ở §2.2. Mẫu prompt bài học ([08 §4.5–4.6](08-ai-import-assistant.md#45-lesson-convert-chuyển-tài-liệu-thành-bài-học)) dạy Claude viết đúng tập con này.

| Được | Không được (báo `E_YAML`) |
| --- | --- |
| Mỗi khoá một dòng `khoá: giá trị`, sát lề trái | Thụt đầu dòng, khoá con lồng bên trong (map lồng nhau), `{…}` |
| Chuỗi trơn, kể cả có `: ` ở giữa (`title: Câu 1: Đổi hệ`) | Chuỗi trơn bắt đầu bằng `[` (bị đọc thành danh sách) |
| Chuỗi trong nháy kép (escape như JSON: `\"`, `\\`) hoặc nháy đơn (`''` là một dấu `'`) | Nháy không đóng, chữ thừa sau dấu nháy đóng |
| Số, `true` / `false`, `null` / `~` | Anchor, tag, khoá trùng |
| Danh sách `[a, "b, c"]` hoặc các dòng `- a` ngay dưới khoá | Danh sách lồng danh sách |
| Khối `\|` / `>` (thụt đầu dòng) | |

- `#` đứng đầu giá trị hoặc sau một khoảng trắng mở chú thích: `title: Bài 3 #2` chỉ còn `Bài 3`. Giá trị có `#` (hoặc bắt đầu bằng `[ { " ' | >`) thì đặt trong nháy kép.
- Khoá ngoài §2.2: cảnh báo `W_UNKNOWN_KEY`, bị bỏ.
- Giới hạn (`SVLF_LIMITS`): `title` ≤ 200 ký tự, `summary` ≤ 500, `tags` ≤ 20 thẻ mỗi thẻ ≤ 50; thân bài ≤ 500.000 ký tự (> 200.000 thì cảnh báo `W_LARGE`); tên sau `asset:` theo `^[a-z0-9](?:[a-z0-9._-]*[a-z0-9_-])?$`, ≤ 120 ký tự (sai thì `W_ASSET_NAME`).

### 2.6 Bóc từ câu trả lời của Claude và chia lô

**Bóc** (`extractMarkdownBlocks` / `parseLessonInput`):

- Mẫu prompt yêu cầu **một** khối mở bằng ````` ````markdown ````` (bốn dấu `` ` ``) và đóng bằng ````` ```` `````, để các khối ```` ``` ```` bên trong (code, mermaid) không làm đứt khối ngoài.
- Claude lỡ dùng ```` ```markdown ```` (ba dấu): lấy tới dòng ```` ``` ```` trơn cuối cùng của câu trả lời. Không có khối: lấy từ dòng `---` mở front matter.
- Chữ ngoài khối (danh sách ảnh cần tải lên, dòng trạng thái lô) bị bỏ qua.

**Chia lô** (tài liệu dài, mỗi lượt "tiếp" một lô, giống SVQF):

- Mỗi lô là một tài liệu SVLF đầy đủ: front matter **chép y nguyên** lô 1, thân bài nối tiếp chỗ lô trước dừng (không lặp, không tóm tắt lại).
- Chỉ cắt lô ở ranh giới heading: `lesson-convert` cắt ở đầu một mục `##` (mục quá dài thì ở đầu một `###`); `lesson-solve-exam` cắt ở đầu một câu `###`. Lô bắt đầu giữa một mục `##` không lặp lại heading `##` đó, nên khi kiểm riêng lô đó có thể có `W_HEADING_SKIP`.
- Sau khối: danh sách "Ảnh cần tải lên:" (mỗi dòng `- <tên>: <hình nào, trang mấy>`) nếu lô có `asset:`, rồi dòng trạng thái `Còn tiếp — trả lời 'tiếp' để lấy lô sau` hoặc `HẾT` ở lô cuối.
- Wizard (P4-21) lấy front matter của lô 1, nối thân bài các lô theo thứ tự (cách một dòng trống) rồi kiểm tra trên bài đã nối; front matter các lô sau khác lô 1 thì cảnh báo.

### 2.7 Câu hỏi nhúng `:::quiz` (SVLF v2)

P6-16, [D-46](12-decisions.md). Khối đứng riêng (dòng mở thụt ≤ 3 dấu cách, có thể nằm trong trích dẫn / callout `> `), ngoài code fence (kể cả fence nằm trong trích dẫn / callout). Hai dạng:

```markdown
:::quiz item="trac-nghiem" ref="p1/12, p1/13"

:::quiz
{
  "stem": "Phương thức tồn tại của vật chất là gì?",
  "options": ["Không gian", "Vận động", "Thời gian"],
  "answer": "B",
  "explanation": "Vận động là phương thức tồn tại của vật chất."
}
:::
```

- **Tham chiếu** (một dòng; dòng `:::` ngay sau nếu có thì thuộc khối): `item` = slug của một quiz **trong cùng không gian** với bài học, `ref` = danh sách `<khoá phần>/<số câu>` cách nhau bằng dấu phẩy (hoặc chấm phẩy), tối đa 50 câu một khối, trùng thì bỏ. Thuộc tính viết `"…"`, `'…'` hoặc không nháy; thuộc tính khác `item` / `ref` là lỗi.
- **Viết thẳng (inline)**: dòng `:::quiz` trơn, rồi **một** câu hỏi SVQF dạng JSON object (các trường của §1.4: `type`, `stem`, `options`, `answer`, `explanation`, `lockOptions`; `n`, `tags`, `difficulty`, `source`, `confidence`, `note` được nhận nhưng không dùng), rồi dòng `:::`. JSON chuẩn (không dấu phẩy thừa, không chú thích); khối ```` ```json ```` bọc ngoài được bỏ. Kiểm bằng chính `svqfQuestionSchema` (cùng mã lỗi `E_*` như nhập quiz).
- Trình đọc: tham chiếu tải bằng RPC `get_embedded_questions` (020_embeds): quiz phải xem được (quiz nháp ẩn với người học dù bài đã xuất bản) và không nằm trong thùng rác (kể cả với người soạn). Câu không tìm thấy bị ẩn với người học, người soạn thấy khung báo lỗi. Phương án giữ thứ tự gốc (không trộn). **Không ghi lượt làm**, không tính vào tiến độ / ôn tập. "Làm lại" để thử lại.
- **Câu tham chiếu chấm ở server** (batch E, D-56): trả lời xong, trình đọc gọi `check_embedded_answers` (≤ 50 câu mỗi lần, không ghi gì) và hiện đúng / sai, đáp án, lời giải từ kết quả đó. Chỉ chấm được khi quiz nguồn cho luyện tập (người sửa được bỏ qua); câu của quiz kín hiện "không có" với người không sửa được (`missing`), người soạn thấy ghi chú riêng (`learner_hidden`). Bước 2 của batch E bỏ hẳn đáp án khỏi `get_embedded_questions`.
- **Câu viết thẳng** vẫn chấm ngay trên máy (đáp án nằm sẵn trong thân bài): ẩn tới khi trả lời chỉ là việc của giao diện.
- Xem trước trong trình soạn / wizard: câu inline hiện và thử được; câu tham chiếu hiện khung giữ chỗ (chưa tải quiz).
- Khối inline **chưa đóng**: trước dòng `:::` gặp một dòng `:::quiz` khác, một heading, một code fence (ngoài fence bọc JSON), hay chữ sau khi JSON đã đóng ngoặc, hoặc hết trích dẫn / hết bài. Khi đó khối lỗi chiếm dòng mở **cùng phần JSON ngay sau** (tới ngoặc `}` cân bằng, tới fence đóng nếu có fence bọc, hoặc tới dòng trống nếu ngoặc không cân) để người học không thấy JSON / đáp án dưới dạng chữ; phần sau đó hiện bình thường.
- Khối `:::quiz` không chứa heading và không tính vào mục lục; các dòng của nó không ghép với dòng kế bên thành heading setext.
- Chỉ có trong thân bài học. Ở chỗ khác dùng Markdown (mô tả không gian, ghi chú link, đề quiz) khối hiện thành chữ thường.

**Cảnh báo** (không chặn lưu; khối hỏng trong trình đọc: người soạn thấy khung lỗi, người học không thấy gì):

| Mã | Khi nào |
| --- | --- |
| `W_QUIZ_V1` | Tài liệu `version: 1` có khối `:::quiz` (trình đọc mới vẫn hiện câu hỏi) |
| `W_QUIZ_SYNTAX` | Thuộc tính lạ / sai cú pháp, thiếu `ref`, `item` không phải slug, `ref` sai dạng, khối inline không có dòng `:::` đóng, khối rỗng, JSON dài quá 60.000 ký tự (`params.reason`; `params.detail` = đoạn sai đúng như người soạn viết, vd. `p1/x`, tên thuộc tính lạ) |
| `W_QUIZ_REFS` | Quá 50 tham chiếu trong một khối |
| `W_QUIZ_JSON` | JSON inline hỏng (báo đúng dòng nếu trình duyệt cho biết vị trí) |
| `W_QUIZ_QUESTION` | Câu inline sai schema SVQF (`params.field`, `params.code`; tối đa 5 lỗi mỗi câu, ở dòng của trường) |
| `W_QUIZ_ESCAPE` | JSON đọc được nhưng có lệnh LaTeX viết một dấu `\` thành escape JSON hợp lệ: `\b` `\f` `\r` `\t` + chữ (`\frac`, `\times`, `\beta`, `\right`…) hoặc `\n` + tên lệnh LaTeX bắt đầu bằng n (`\neq`, `\nabla`…; `\n` + chữ khác coi là xuống dòng thật). Công thức hỏng lặng lẽ (form feed + "rac"), nên báo lần đầu trong khối, ở dòng đó, `params.seq` = lệnh như người soạn viết. Escape không hợp lệ (`\cdot`, `\sqrt`) đã là `W_QUIZ_JSON`. Chỉ trình soạn kiểm; trình đọc vẫn hiện câu |
| `W_QUIZ_PREFIX` | Câu inline `single` / `multiple` có phương án còn tiền tố "A." / "B)" (cùng luật `W_PREFIX` của SVQF; trình đọc sẽ hiện chữ cái hai lần), ở dòng `"options"` |

**Triển khai hai bước** (mọi bản web đang chạy phải hiện được trước khi Claude được dạy viết `:::quiz`):

1. (Đã làm, P6-16 bước 1) Parser nhận cả v1 và v2; trình đọc và xem trước hiện câu hỏi nhúng. Lúc đó `SVLF_VERSION` vẫn là `1`; `serializeSvlf` tự ghi `version: 2` khi thân bài có `:::quiz`.
2. (Đã làm 2026-12-21, sau khi bước 1 lên site Netlify prod) `SVLF_VERSION` = 2 (mẫu prompt và Claude Skill luôn ghi `version: 2`; `serializeSvlf` cũng vậy nhưng chưa có nơi gọi). `SPEC_SVLF` có mục "Câu hỏi nhúng": chỉ dạy dạng **viết thẳng** (Claude không biết slug / số câu của quiz trên web; dạng tham chiếu chỉ khi người dùng đưa sẵn), **chỉ thêm khi nhiệm vụ hoặc người dùng yêu cầu**, khối sát lề trái ngoài danh sách / callout / code, JSON chuẩn với dấu `\` của LaTeX viết `\\` trong chuỗi (một dấu `\` như `"\frac"` là escape JSON, đọc sai hoặc hỏng). `lesson-convert` v3 có tuỳ chọn "Câu hỏi kiểm tra cuối mỗi mục" (`withQuiz`, mặc định tắt): 1–3 câu cuối mỗi mục `##`, sau callout ý cần nhớ, trước `### Tự kiểm tra`. `lesson-solve-exam` v3 chỉ đổi theo đặc tả (không tự thêm khối). Trình soạn thêm `W_QUIZ_ESCAPE` (dấu `\` LaTeX viết một lần mà JSON vẫn đọc được) và `W_QUIZ_PREFIX`. Hướng dẫn Claude Project v5, Claude Skill v2, nhật ký ở [ai-template-log](../plan/ai-template-log.md).

**Bản web cũ** (trước bước 1) hiện khối `:::quiz` thành chữ thường: dòng tham chiếu hiện nguyên văn, khối inline hiện nguyên JSON, **kể cả đáp án** (chấp nhận: đáp án của câu viết thẳng vốn nằm trong thân bài). Không lỗi, không vỡ trang.

## 3. SVAF v1 (bảng đáp án đề PDF)

Batch E, [D-53](12-decisions.md). Đề thi PDF là một mục `quiz` có thêm file đề PDF (`item_files`, 06 §4); người học đọc PDF và tô phiếu trả lời theo số câu, server chấm (D-51). SVAF chỉ chứa **đáp án theo số câu in trên đề**, không chép đề hay nội dung phương án. Parser `src/formats/svaf.ts` là nguồn sự thật; mẫu prompt `pdf-exam-key` (08 §3.1).

### 3.1 Ví dụ

```json
{
  "format": "studyvault.answerkey",
  "version": 1,
  "title": "Đề thi thử THPT môn Toán",
  "language": "vi",
  "examCode": "101",
  "pages": 6,
  "answerPages": [6],
  "sections": [
    {
      "key": "p1",
      "title": "Phần I. Trắc nghiệm nhiều lựa chọn",
      "type": "single",
      "options": 4,
      "count": 12,
      "questions": [
        { "n": 1, "answer": "B", "page": 1 },
        { "n": 2, "answer": "D", "page": 1, "explanation": "$\\Delta = b^2 - 4ac = 0$ nên phương trình có nghiệm kép." }
      ]
    },
    {
      "key": "p2",
      "title": "Phần II. Trắc nghiệm đúng sai",
      "type": "true_false",
      "count": 16,
      "questions": [
        { "n": 1, "label": "1a", "answer": true, "page": 3 },
        { "n": 2, "label": "1b", "answer": false, "page": 3, "confidence": "low", "note": "Chữ mờ" }
      ]
    },
    {
      "key": "p3",
      "title": "Phần III. Trả lời ngắn",
      "type": "short_text",
      "count": 6,
      "questions": [{ "n": 1, "answer": ["0,5", "0.5", "1/2"], "page": 4 }]
    }
  ]
}
```

### 3.2 Trường

| Cấp | Trường | Bắt buộc | Kiểu | Ghi chú |
| --- | --- | --- | --- | --- |
| gốc | `format` | ✅ | `"studyvault.answerkey"` | Dán SVQF vào trình nhập đề PDF → `E_FORMAT` (và ngược lại) với thông điệp chỉ đúng trình nhập |
| gốc | `version` | ✅ | `1` | |
| gốc | `title`, `language` | | string | Như SVQF |
| gốc | `examCode` | | string ≤ 32 (chữ, số, khoảng trắng, `.`, `_`, `-`) | Mã đề. Các lô khác mã đề → lỗi `E_INVALID` ở `examCode`. File nhiều mã đề: AI hỏi lại, mỗi lần một mã |
| gốc | `pages` | | số nguyên 1..2000 | Tổng số trang của file PDF theo AI |
| gốc | `answerPages` | | mảng ≤ 50 số trang | Trang của file có bảng đáp án / lời giải: phải bỏ trước khi giao đề (`W_KEY_ANSWER_PAGES`) |
| gốc | `sections` | ✅ | mảng ≥ 1 | |
| phần | `key`, `title`, `description` | `title` ✅ | | Như SVQF; đề đánh số lại từ 1 ở mỗi phần thì mỗi phần một `section` |
| phần | `type` | | như SVQF | Mặc định của câu trong phần; không ghi = `single` |
| phần | `options` | | số nguyên 2..10 | **Số** phương án mặc định; không ghi = 4 |
| phần | `count` | | số nguyên 1..2000 | Số câu **phải có trong `questions` của phần** theo đề: mỗi ý a), b)… của câu đúng / sai tính là một câu (đề in 4 câu đúng / sai, mỗi câu 4 ý → `count` = 16). Chỉ để đối chiếu (`W_KEY_COUNT`), không lưu |
| câu | `n` | ✅ | số nguyên ≥ 1, không trùng trong phần | Số câu **in trên đề** |
| câu | `label` | | string ≤ 16 (chữ, số, `.`, `(`, `)`, `/`, `-`) | Nhãn in trên đề khi khác `n` (`1a`, `1b`…) |
| câu | `type`, `options` | | | Chỉ ghi khi khác phần |
| câu | `answer` | ✅ | như SVQF | `single`: một chữ cái in hoa (kể cả đề in a, b, c); `multiple`: mảng chữ cái; `true_false`: boolean; `short_text`: mảng mọi cách viết được chấp nhận (`0,5` và `0.5`) |
| câu | `page` | | số nguyên 1..2000 | Trang **trong file PDF** (trang đầu = 1), không phải số in ở chân trang |
| câu | `explanation` | | Markdown | Lời giải; ảnh `asset:<key>-c<n>-giai.png` |
| câu | `confidence`, `note` | | | Như SVQF |

Giới hạn khác (độ dài, số phần, ≤ 2000 câu mỗi lần nhập) như SVQF. Trường lạ bị từ chối.

### 3.3 Đổi sang câu hỏi

Mỗi lô SVAF được đổi thành một tài liệu SVQF "giả" rồi đi đúng đường của SVQF (kiểm đáp án, gộp lô theo `key`, cảnh báo, prompt sửa lỗi, `import_quiz`, chấm ở server); đường dẫn lỗi giữ chỉ số phần / câu của lô SVAF:

| SVAF | Câu hỏi lưu |
| --- | --- |
| `label ?? n` | `stem_md` = `"Câu {nhãn}"` (ngôn ngữ khác tiếng Việt: `"Question {nhãn}"`); `number` = `n` |
| `type` (câu → phần → `single`) | `type` |
| `options` (câu → phần → 4) | phương án `A`, `B`, … (chữ cái làm nội dung) với `single` / `multiple` |
| — | `lock_options = true` (phiếu trả lời không trộn) |
| `page` | `source_ref` = `"tr. N"` (`"p. N"` với ngôn ngữ khác) |
| `explanation`, `confidence`, `note` | như SVQF |

Cảnh báo `W_DUP_STEM`, `W_DUP_OPTION`, `W_PREFIX`, `W_LOCK_SUGGEST` bị bỏ với bảng đáp án (luôn đúng với đề giả). Trình nhập đề PDF ghi chế độ "chỉ thi" (`modes: ["exam"]`) trước khi nhập đáp án; thứ tự lưu: tạo mục (nháp) → `save_quiz_settings` → tải PDF → `set_item_file` → `import_quiz`.

### 3.4 Cảnh báo riêng

| Mã | Khi nào |
| --- | --- |
| `W_KEY_COUNT` | Số câu của phần (sau khi gộp lô) khác `count` ghi trên đề |
| `W_KEY_LABEL_DUP` | Hai câu cùng nhãn hiển thị trong một phần |
| `W_KEY_PAGE_RANGE` | `page` / `answerPages` lớn hơn số trang của file PDF đã chọn (pdf.js), hoặc `pages` khác số trang thật |
| `W_KEY_ANSWER_PAGES` | File PDF còn trang đáp án (`answerPages`): trình nhập **chặn Lưu** cho tới khi người soạn bỏ các trang đó bằng công cụ cắt trang trên máy (pdf-lib, chunk lười) hoặc tích xác nhận rõ ràng |

Cắt trang dọn mọi tài nguyên (XObject, Pattern, Shading, ExtGState, Font, ColorSpace, Properties) theo tên mà nội dung của các trang còn lại thực sự dùng, đệ quy qua form, tiling pattern, font Type3, nhóm SMask; kiểm lại file ra và từ chối nếu còn tài nguyên không ai gọi; luồng nội dung không giải mã được → lỗi `unsafe` (không cắt được an toàn, người soạn tự xử lý file).

### 3.5 Để sau

Chấm theo nhóm cho Phần II đề THPT (thang điểm phi tuyến theo số ý đúng của một câu): hiện mỗi ý là một câu `true_false` chấm riêng (rủi ro E-R12). Có thể thêm trường tuỳ chọn sau mà không tăng `version`.

## 4. Phiên bản định dạng

- `version` là số nguyên. Thêm trường **tuỳ chọn** thì giữ nguyên version. Đổi nghĩa / bỏ / bắt buộc thêm trường thì tăng version.
- Parser hỗ trợ mọi version cũ (nâng cấp tuần tự `v1 → v2 → …`), xuất luôn ra version mới nhất.
- Hiện tại: SVQF v1, SVLF v2, SVAF v1.
- Mẫu prompt ghi rõ version nó sinh ra. Đổi định dạng mà quên sửa prompt sẽ bị test bắt: test chạy schema zod trên ví dụ chép trong mỗi mẫu prompt.

## 5. Để sau (backlog)

- Định dạng văn bản thuần kiểu Aiken/GIFT (`*B.` đánh dấu đáp án đúng) cho ai không muốn JSON.
- Nhập CSV/Excel (cột: phần, số, đề, A, B, C, D, đáp án, giải thích).
- Xuất SCORM / Quizlet.
