# Nhật ký thử mẫu prompt AI (P3-30 … P3-35, P4-22, P7-06)

Ghi lại từng lần chạy thử mẫu prompt `quiz-*` trên tài liệu thật, so với mục tiêu ở [phase-3-ai-import.md](phase-3-ai-import.md) (mục E). Tài liệu thử: [fixtures/README.md](fixtures/README.md).

## Lần 1 · 2026-12-21

### Thiết lập

| Mục | Giá trị |
| --- | --- |
| Mẫu | `quiz-extract` v1, `quiz-generate` v1, `quiz-solve` v1 (SVQF v1) |
| Tuỳ chọn `quiz-extract` | `batchSize: 120`; còn lại mặc định: `sectionRule: keep`, `answerSource: document`, `withExplanation: none`, `language: vi` |
| Tuỳ chọn `quiz-generate` | `count: 40`; mặc định: `difficultyMix: balanced` (30/50/20), `types: single`, `focus: ''`, `withExplanation: true`, `batchSize: 80` |
| Tuỳ chọn `quiz-solve` | mặc định (`batchSize: 80`) |
| "Claude" | Subagent Claude (Claude Code), mỗi subagent chỉ nhận prompt đã `render()` + tài liệu. Không thấy `data.js`, không thấy kết quả của nhau |
| Cách chạy extract | Mỗi phần của đề cương một cuộc chat (p1, p2, s200); mỗi lượt "tiếp" là một lô, lưu thành `extract-<phần>-<k>.md` |
| Chấm | `score.mjs` (thư mục tạm của phiên): đọc bằng parser thật `parseQuizInput` (`src/formats`), gộp bằng `analyzeBatches` thật (`src/features/admin/import/analyze.ts`), so theo số câu với `tests/fixtures/trietgk1-data.js` |

**Lưu ý về độ tin cậy:** subagent có quyền chạy lệnh. Ít nhất 3 lô (`s200-1`, `p2-4`, `p2-5`) được sinh bằng script Python đọc thẳng file văn bản (script còn trong thư mục tạm), lô `p2-1` có định dạng giống hệt `json.dumps`. Claude trên claude.ai không có công cụ đó (hoặc có nhưng người dùng ít bật), nên **độ chính xác chép của P3-31 là cận trên** cho các lô này. Các lô gõ tay (`p1-1`, `p2-2`, kiểu một câu một dòng) vẫn đạt 100% và 99,2%.

### Kết quả theo mục tiêu

| Task | Mục tiêu | Kết quả | Đạt |
| --- | --- | --- | --- |
| P3-31 extract đề cương Triết | ≥ 99% câu khớp `data.js` (đề + phương án + đáp án) | 1147/1149 = **99,83%** (p1 99,68%, p2 99,84%, s200 100%); đáp án 1149/1149 | ☑ |
| P3-32 generate 40 câu | 0 `E_*`, không `W_ANSWER_SKEW` | 0 lỗi, 40 câu, đáp án A/B/C/D = 10/10/10/10, chỉ 1 `W_LOCK_SUGGEST` (báo nhầm của parser) | ☑ |
| P3-33 solve đề không đáp án | Câu `confidence: low` được gắn cờ và lọc được | 30/30 đúng; 2 câu low → cờ `ai_unsure` + 2 `W_LOW_CONFIDENCE` | ☑ |
| P3-34 lô lớn 300+ câu | Chia lô đúng, gộp đúng, không mất câu ở chỗ nối | Trong từng chat: đúng (308 / 641 / 200, không hở, không trùng). Gộp lô của **ba chat vào một lần nhập**: mất 200 câu (xem vấn đề 1) | ◐ |

### P3-31 / P3-34 · Extract chi tiết

| Phần | Số lô | Câu (thật / đọc được) | Đề khớp | Phương án khớp | Đáp án khớp | Cả ba | Lỗi `E_*` | Nối lô |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| p1 | 3 (120+120+68) | 308 / 308 | 307 | 308 | 308 | 99,68% | 0 | số câu liền, `title` phần lệch |
| p2 | 6 (5×120+41) | 641 / 641 | 640 | 641 | 641 | 99,84% | 0 | số câu liền, `title` phần + bộ lệch |
| s200 | 2 (120+80) | 200 / 200 | 200 | 200 | 200 | 100% | 0 | số câu liền, `title` bộ lệch; `key` = `p1` |

- Mỗi lô đúng một khối ```json, đúng dòng trạng thái ("Còn tiếp…" / "HẾT"), không có chữ thừa, không lô nào quá 120 câu.
- So khớp sau khi gộp khoảng trắng. Hai câu lệch, đều do Claude "làm đẹp" dấu câu:
  - p1 #279 (lô 3): đóng ngoặc `"` thẳng thành `”` cho khớp với `“` mở.
  - p2 #123 (lô 2): `biểu hiện của :` thành `biểu hiện của:` (prompt hiện cho phép bỏ "khoảng trắng thừa").
- Cảnh báo: `W_DUP_STEM` (đề cương có câu lặp thật, đúng), `W_LOW_CONFIDENCE` 10 câu: Claude giữ đáp án của tài liệu nhưng ghi `note` nghi đáp án sai hoặc đề bị cắt (p1 #75, #210; p2 #154, #180, #255, #289, #330, #336, #369; s200 #187). Đúng hành vi mong muốn.
- `lockOptions` lệch `data.js` 12 câu, nhưng `k` trong `data.js` không đáng tin làm chuẩn (bật cho phương án kiểu "Tổng hợp tất cả những mặt…" không phụ thuộc vị trí, lại tắt cho "Cả 3 đáp án trên." ở p2 #87, Claude bật đúng). Không tính vào mục tiêu.
- `analyzeBatches` (gộp của wizard) cho từng chat: 308 / 641 / 200 câu, đúng thứ tự, 0 câu bị thay, 0 dòng lỗi. Tiêu đề phần lấy theo lô đầu.

### P3-32 · Generate chi tiết

| Chỉ số | Kết quả |
| --- | --- |
| Lỗi / cảnh báo | 0 `E_*`; 1 `W_LOCK_SUGGEST` (p1 #2: phương án "…giống nhau ở **cả ba** đề…" khớp mẫu `cả (hai\|ba…)` của parser; không phải phương án phụ thuộc vị trí) |
| Số câu | 40 (đúng), 5 phần: mở đầu 2, Đề 01 12, Đề 02 12, Đề 03 11, Ôn nhanh 3; `n` đánh lại từ 1 mỗi phần |
| Loại / số phương án | 40 `single`, đều 4 phương án |
| Độ khó 1/2/3 | 12 / 20 / 8 (đúng 30/50/20%) |
| Đáp án A/B/C/D | 10 / 10 / 10 / 10 |
| Giải thích / nguồn | 40/40 có `explanation`, 40/40 có `source` (tên mục, vì tài liệu không có số trang) |
| Đáp án là phương án dài nhất | 12/40 (30%, gần mức ngẫu nhiên 25%) |
| Bám tài liệu | Soát tay 10 câu: cả 10 có nguyên văn trong `nmthck1.txt` (5 câu tự luận/2 điểm/60 phút; `try/catch` C++ chia cho 0; truy vấn tham số hoá; 50.000đ hoa hồng 20%; Waterfall cho thiết bị y tế; 1 tỷ dòng × 3 bản sao = 3 TB; X-quang 1.000 người → 15%; kiểm thử vs gỡ lỗi; 1.000 máy × 100 request; Baemin rời VN 12/2023). Độ phủ từ khoá (đề + đáp án) trên cả 40 câu ≥ 0,88 |

### P3-33 · Solve chi tiết

| Chỉ số | Kết quả |
| --- | --- |
| Lỗi / cảnh báo | 0 `E_*`; 2 `W_LOW_CONFIDENCE` |
| Chép đề | 30/30 đề khớp nguyên văn |
| Độ chính xác | 30/30 (100%); câu chắc chắn 28/28, câu `low` 2/2 |
| Câu `low` | #24 (tâm lý xã hội vs ý thức xã hội thông thường), #30 (Platôn vs Hêghen): đều có `note` lý do, đều mang cờ `ai_unsure` nên lọc được ở bảng kiểm tra và sau khi lưu |
| Giải thích | 30/30 |

Hạn chế: đề lấy từ chính ngân hàng câu Triết phổ biến (p2 #101–130), Claude đúng hết nên chưa đo được độ "hiệu chỉnh" của `confidence: low` (câu sai mà không đánh dấu). Cần thêm một đề khó hơn, ít phổ biến.

### Vấn đề quan sát được

1. **Trùng `key` giữa các chat → wizard âm thầm thay câu (mất dữ liệu).** Chat chỉ chép phần S200 đặt `"key": "p1"` (prompt bảo đánh "p1", "p2"… theo thứ tự, Claude đếm từ phần đầu tiên nó chép). Dán cả 11 lô vào một lần nhập: wizard coi 200 câu S200 là bản sửa của p1 #1–200 và **thay tại chỗ** (`replaced: 200`), còn 949 câu thay vì 1149, không có lỗi hay cảnh báo nào, dù tiêu đề phần khác hẳn ("S200" ≠ "PHẦN 1 – …").
2. **`title` trôi giữa các lô** dù prompt đã ghi "giữ nguyên key và title": p1 có 3 tiêu đề khác nhau ("PHẦN 1 – Bài tập hỏi đáp Phần 1", "PHẦN 1", "Bài tập hỏi đáp Phần 1"), p2 có 4; `title` của bộ cũng đổi ở p2 lô 3 và s200 lô 2. Wizard gộp vẫn đúng (gộp theo `key`) nhưng tiêu đề cuối cùng phụ thuộc lô đầu, và nếu Claude quên `key` thì gộp theo tiêu đề sẽ tách phần. Nguyên nhân phụ: tài liệu có tiêu đề hai dòng ("PHẦN 1" + "Bài tập hỏi đáp Phần 1"), prompt không nói lấy dòng nào.
3. **Chỉnh dấu câu** (2 câu, xem trên). Vô hại khi hiển thị nhưng làm lệch so khớp nguyên văn; đổi kiểu ngoặc kép không phải "lỗi chuyển đổi PDF".
4. **Chỗ trống `"n": <số câu theo tài liệu>` trong `SPEC_SVQF` dùng chung** sai nghĩa với `quiz-generate` (không có "số câu theo tài liệu"); lần này Claude theo câu lệnh riêng ("n đánh số liên tục từ 1") nên không hỏng, nhưng hai câu mâu thuẫn nhau trong cùng prompt.
5. **Ngoài prompt:** `W_LOCK_SUGGEST` báo nhầm với cụm "cả ba" giữa câu (mẫu `/\bca\s+(hai|ba|bon|2|3|4)\b/` trong `src/formats/warnings.ts`).

### Đề xuất sửa prompt (P3-35)

Sửa `SPEC_SVQF` dùng chung nên tăng `version` cả ba mẫu (1 → 2) và cập nhật snapshot ở `templates.test.ts`.

| # | File | Sửa |
| --- | --- | --- |
| 1 | `src/ai/templates/quizExtract.ts`, lựa chọn `sectionRule: keep`, trường `text` | Thay bằng: `giữ nguyên các phần như tài liệu (mỗi phần / bài tập lớn là một "section"). "key" theo THỨ TỰ phần trong cả tài liệu: phần thứ nhất "p1", phần thứ hai "p2"…, kể cả khi tôi chỉ nhờ chép một vài phần (chỉ chép phần thứ ba thì "key" vẫn là "p3"). "title" chép nguyên văn tiêu đề phần trong tài liệu; tiêu đề nằm trên hai dòng (ví dụ "PHẦN 1" rồi "Bài tập hỏi đáp Phần 1") thì nối bằng " – ".` |
| 2 | `src/ai/templates/specs.ts`, quy tắc chia lô trong `SPEC_SVQF` | Thay `giữ nguyên "key" và "title" của phần, "n" của lô sau đánh tiếp lô trước.` bằng: `chép y nguyên "title" của bộ câu hỏi và "key", "title" của phần như ở lô đầu tiên (giống từng ký tự, không viết lại cho gọn), "n" của lô sau đánh tiếp lô trước.` |
| 3 | `src/ai/templates/quizExtract.ts`, `BODY`, sau câu "Chỉ sửa lỗi hiển thị rõ ràng do chuyển đổi PDF (…)." | Thêm: `Không sửa chính tả, dấu câu hay kiểu dấu ngoặc kép của tài liệu (giữ " hay “ ” như bản gốc).` (Áp dụng tương tự cho câu "Chép đề và phương án trung thành" trong `quizSolve.ts`.) |
| 4 | `src/ai/templates/specs.ts`, khung JSON trong `SPEC_SVQF` | Thay `"n": <số câu theo tài liệu>,` bằng `"n": <số thứ tự câu trong phần, số nguyên từ 1>,`. Mẫu extract / solve đã có câu "giữ nguyên số câu như tài liệu" trong phần NHIỆM VỤ nên không mất ý |

Không cần đổi: phần đáp án / `confidence` của `quiz-extract` (giữ đáp án tài liệu + ghi `note` hoạt động tốt), toàn bộ phần NHIỆM VỤ của `quiz-generate` (đạt mọi chỉ tiêu), `quiz-solve` (chờ đề khó hơn).

Việc ngoài prompt (đưa vào backlog, không thuộc P3-35):

- Wizard: khi lô sau thay câu **hợp lệ** của lô trước mà tiêu đề phần khác (hoặc thay nhiều hơn vài câu), hiện cảnh báo kiểu "Lô 10 thay 120 câu của phần p1 (tiêu đề "S200" khác "PHẦN 1 – …")" và cho chọn "nối thành phần mới". Đây là chốt chặn thật cho vấn đề 1; prompt chỉ giảm khả năng xảy ra.
- `warnings.ts`: thu hẹp mẫu `cả hai/ba…` thành "cả hai/ba + (phương án | đáp án | ý | câu)" hoặc chỉ khi đứng đầu phương án.
- Lần thử sau: chạy extract trong **một** chat liên tục (không tách theo phần) và cấm dùng công cụ chạy code, để đo đúng kiểu dùng trên claude.ai; thêm một đề solve ít phổ biến.

### Đã áp dụng (2026-12-21)

- Mẫu `quiz-extract`, `quiz-generate`, `quiz-solve` lên **version 2**: bốn sửa đổi ở trên (khoá phần theo thứ tự trong cả tài liệu, chép y nguyên `title` giữa các lô, không sửa dấu câu / kiểu ngoặc kép, `"n"` trong khung JSON không còn mâu thuẫn với mẫu generate). Snapshot trong `src/ai/templates/__snapshots__` cập nhật cùng lúc.
- Wizard (`src/features/admin/import/analyze.ts`): lô sau dùng lại `key` của phần ở lô trước nhưng tiêu đề khác hẳn (so tập từ, `similarTitles`) thì **tách thành phần riêng** với khoá mới và hiện cảnh báo ở danh sách lô, không thay câu cũ nữa. Tiêu đề chỉ viết gọn lại ("PHẦN 1 – Bài tập hỏi đáp Phần 1" → "Phần 1") vẫn gộp như cũ. Có test cho đúng tình huống S200 dùng `p1` ở lần 1.
- `W_LOCK_SUGGEST`: "cả hai / cả ba" chỉ tính khi phương án mở đầu bằng cụm đó hoặc nói rõ "cả ba phương án / đáp án"; "… ở cả ba đề" giữa câu không còn bị gợi ý khoá.
- Lần chạy sau (version 2): một cuộc chat liền mạch cho cả tài liệu, cấm subagent dùng công cụ chạy code, và một đề `solve` khó hơn (câu ít phổ biến) để đo độ hiệu chỉnh của `confidence: "low"`.

## Mẫu bài học v2 (P4-20) · 2026-12-21 · chưa thử với Claude thật

Thêm `lesson-convert` và `lesson-solve-exam` (SVLF v1). Bản v1 qua một lượt review (chạy câu trả lời mẫu qua `parseLessonInput`, không có lỗi `E_*`), sửa thành **v2** trước khi thử thật (xem "Sửa sau review" bên dưới). Lần thử thật là P4-22 (đề `nmthck1`, mục 3 ở [08 §7](../baseline/08-ai-import-assistant.md#7-đo-chất-lượng-phase-3)); ghi kết quả vào mục mới bên dưới theo cùng khung như lần 1.

| Mẫu | Tuỳ chọn (mặc định in đậm) |
| --- | --- |
| `lesson-convert` | `style`: **faithful** · summary · explain; `length`: **auto** · short · long (bỏ qua khi faithful); `withSelfCheck`: **false**; `language`: **source** · vi · en; `batchSize`: **5** mục `##` (1–30) |
| `lesson-solve-exam` | `detail`: **full** · brief; `hideSolution`: **false**; `layout`: **flow** · paged; `language`: **source** · vi · en; `batchSize`: **5** câu (1–30) |

Điểm cần soi khi thử (P4-22):

- Claude có mở khối bằng **bốn** dấu `` ` `` không. Nếu lỡ dùng ba dấu, parser vẫn lấy tới dòng ```` ``` ```` cuối cùng (một khối), nhưng chia lô / danh sách ảnh sau khối phải không có dòng ```` ``` ```` nào.
- Lô sau có chép y nguyên front matter không (như vấn đề 2 của SVQF: `title` trôi giữa các lô), cắt lô đúng ranh giới `##` / `###` không, có lặp lại heading `##` của đề đang dở không.
- Mermaid dựng được không (nhãn có `<`, `(`, `"`), code C có biên dịch được không, mỗi câu có ô "Đáp án cuối" không, ghi "Chưa chắc chắn" có đúng chỗ không.
- Chép đề có "làm đẹp" dấu câu như lần thử quiz không; chế độ `faithful` có tự tóm tắt / bỏ đoạn không.
- Tên `asset:` có đúng dạng `hinh-N.png`, đánh số liên tục qua các lô, khớp danh sách "Ảnh cần tải lên" không.

### Sửa sau review (v1 → v2, hướng dẫn Claude Project v2 → v3)

| # | Vấn đề | Sửa |
| --- | --- | --- |
| 1 | Chọn `language` vi / en mâu thuẫn với "chép NGUYÊN VĂN đề" (solve-exam) và "giữ câu chữ" (convert `faithful`); không nói nhãn "**Đề bài.**", "**Đáp án cuối:**"… có dịch không | Khi chọn dịch, câu "Ngôn ngữ" thêm: convert `faithful` dịch sát nghĩa từng câu thay cho giữ câu chữ (giữ thứ tự, cấu trúc, đủ nội dung); solve-exam dịch sát nghĩa đề thay cho chép nguyên văn, các nhãn cố định giữ nguyên không dịch. `language: source` (mặc định) không đổi |
| 2 | Một `$` trơn (giá tiền, `$PATH` trong câu chữ) mở công thức ở `remark-math`, chép trung thành thì hiển thị vỡ | `SPEC_SVLF` thêm quy tắc viết `\$`, trong code giữ nguyên `$` |
| 3 | Câu chia lô trong file hướng dẫn Claude Project lỏng hơn mẫu: cho cắt ở bất kỳ `###`, thiếu "lô bắt đầu ở đề mới mở bằng `<!-- pagebreak -->`" | Tách hai câu như hai mẫu: bài học thường chỉ cắt ở `##` (mục quá dài mới cắt ở `###`); giải đề cắt ở đầu câu, lô mở đề mới bắt đầu bằng `<!-- pagebreak -->` |
| 4 | `summary` + `withSelfCheck`: callout ý cần nhớ và `### Tự kiểm tra` cùng "cuối mỗi mục", không rõ thứ tự | `### Tự kiểm tra` là phần cuối cùng của mục, sau callout |
| 5 | Giấu lời giải thì prompt không nhắc dòng "**Lời giải.**" | Thêm dòng "**Lời giải.**" ở đầu nội dung khối gập |

Test: `lessonTemplates.test.ts` thêm kiểm câu dịch, quy tắc `\$` (qua parser không lỗi / cảnh báo), thứ tự tự kiểm tra, dòng "**Lời giải.**" khi giấu, và `length: long` của convert (trước đây bị bỏ qua vì chỉ render với `faithful`). Snapshot cập nhật cùng lúc. Chưa làm: SVQF (câu hỏi quiz) cũng render bằng cùng trình đọc Markdown nên `$` trơn trong `stem` có cùng vấn đề; sửa thì tăng version ba mẫu quiz.

## Mẫu quiz v2 → v3 (2026-12-21)

| Vấn đề | Sửa |
| --- | --- |
| Một `$` trơn trong câu hỏi (giá tiền, `$PATH`) mở công thức ở `remark-math`, câu hiển thị vỡ (cùng lỗi số 2 của mẫu bài học) | `SPEC_SVQF` thêm: ký hiệu `$` không phải công thức viết `\\$` trong chuỗi JSON (giải mã ra `\$`). Cả ba mẫu `quiz-extract`, `quiz-generate`, `quiz-solve` lên version 3, cập nhật snapshot |

Dữ liệu trên prod chưa có câu nào chứa `$` (kiểm 2026-12-21), nên không cần sửa dữ liệu cũ.

## `quiz-generate` v3 → v4: lựa chọn câu `short_text` (P6-11, W5, 2026-12-21)

| Vấn đề | Sửa |
| --- | --- |
| Định dạng SVQF và trình chấm đã có câu `short_text` (người học gõ đáp án) nhưng mẫu soạn câu hỏi không có cách yêu cầu loại này | Tuỳ chọn `types` thêm **"Có câu điền đáp án ngắn"** (`short_text`): chủ yếu `single`, khoảng 20% `short_text`; `answer` là mảng mọi cách viết đúng được chấp nhận (ví dụ `["8", "tám"]`), không có `options`. Ví dụ đầu ra thêm một câu `short_text` (test chạy parser trên ví dụ). `quiz-generate` lên version 4, cập nhật snapshot |

Từ cùng đợt (P6-08, D-37): admin có thể ghi đè thân mẫu ở `/admin/prompts`. Lần nhập dùng bản sửa ghi `source.override = true`; khi so chất lượng giữa các lần thử, tách riêng những lần có `override` vì prompt không còn đúng bản trong code (cột "Mẫu" ghi thêm "(đã sửa)").

Chưa thử với Claude thật: cần một lần thử `quiz-generate` v4 chọn `short_text` (xem Claude có trả `answer` dạng mảng, đủ biến thể chính tả, không kèm `options` không).

## Mẫu bài học v2 → v3: SVLF v2 và câu hỏi nhúng `:::quiz` (P6-16 bước 2, D-46, 2026-12-21)

Bước 1 (parser nhận v1 + v2, trình đọc hiện `:::quiz`, migration `020_embeds`) đã lên site prod, nên bước 2 dạy Claude viết khối. Chưa thử với Claude thật.

| Thay đổi | Chi tiết |
| --- | --- |
| `SVLF_VERSION` 1 → 2 | Khung mẫu trong `SPEC_SVLF`, ví dụ đầu ra của hai mẫu và `reference/svlf.md` của Claude Skill ghi `version: 2` (`serializeSvlf` cũng vậy, chưa có nơi gọi ngoài test). Parser vẫn nhận `version: 1` (bài cũ không phải sửa) |
| `SPEC_SVLF` thêm mục "Câu hỏi nhúng" | Chỉ thêm khi nhiệm vụ hoặc người dùng yêu cầu. Ví dụ khối viết thẳng (`QUIZ_EMBED_EXAMPLE`); quy tắc: dòng `:::quiz` / `:::` sát lề trái, dòng trống trước sau, không trong danh sách / callout / bảng / code, chỉ JSON bên trong; trường `type`, `stem`, `options`, `answer`, `explanation`; luật đáp án như SVQF; dấu `\` của LaTeX viết `\\` trong chuỗi JSON; giới hạn độ dài từ `SVQF_LIMITS`; dạng tham chiếu `item` / `ref` chỉ khi người dùng đưa slug và số câu |
| `lesson-convert` v3 | Tuỳ chọn mới `withQuiz` "Câu hỏi kiểm tra cuối mỗi mục" (mặc định **tắt**): 1–3 câu cuối mỗi `##`, chủ yếu `single` 3–4 phương án, đáp án không dồn một chữ cái, có `explanation`; sau callout ý cần nhớ, trước `### Tự kiểm tra`; mục chỉ vài dòng thì bỏ qua; tự kiểm lại JSON, dòng `:::`, `answer` trước khi trả lời. Tắt thì prompt ghi "không thêm khối `:::quiz`" |
| `lesson-solve-exam` v3 | Chỉ đổi vì `SPEC_SVLF` đổi; không có tuỳ chọn câu hỏi nhúng (đặc tả nói chỉ thêm khi được yêu cầu) |
| Hướng dẫn Claude Project v4 → v5, Claude Skill v1 → v2 | SVLF v2; dòng "làm bài học" (Project) và dòng `lesson-convert` (bảng chọn mẫu của `SKILL.md`) nói: người dùng muốn "có câu hỏi kiểm tra" thì thêm 1–3 câu `:::quiz` cuối mỗi mục. File `templates/lesson-convert.md` của Skill (prompt tuỳ chọn mặc định, dòng "không thêm khối") có thêm ghi chú đầu file: khi người dùng xin thì dòng "Câu hỏi nhúng" đổi thành đúng câu của `withQuiz` bật (`QUIZ_ON`: số câu, vị trí), để hai file không mâu thuẫn |

Test: `lessonTemplates.test.ts` (ví dụ trong đặc tả qua parser không cảnh báo; viết một dấu `\` thì `W_QUIZ_JSON` (`\cdot`) hoặc `W_QUIZ_ESCAPE` (`\frac`); ghi `version: 1` thì `W_QUIZ_V1`; ví dụ `lesson-convert` chèn khối theo hướng dẫn vẫn sạch; `withQuiz` tắt / bật; `lesson-solve-exam` không tự thêm khối), snapshot hai mẫu + biến thể `lesson-convert` bật `withQuiz`, snapshot `SKILL.md`, `skill.test.ts` (file mẫu `lesson-convert` có ghi chú `QUIZ_ON`). `svlfQuiz.test.ts`: `W_QUIZ_ESCAPE` cho `\frac` `\times` `\text` `\theta` `\beta` `\right` `\rho` `\neq` `\nabla` `\ne`, không bắt `\\frac`, xuống dòng thật, tiếng Việt NFD; `W_QUIZ_PREFIX`.

Bản ghi đè của admin (`/admin/prompts`, D-37) dựa trên `lesson-convert` v2 không có chỗ trống `{{quizText}}`: vẫn dùng được (chỗ trống mới là tuỳ chọn), trang hiện "mẫu trong code mới hơn"; muốn dùng `withQuiz` thì admin thêm `{{quizText}}` hoặc khôi phục bản mặc định. Đặc tả mới vẫn đến qua `{{SPEC_SVLF}}`.

Điểm cần soi khi thử thật (`lesson-convert`, `withQuiz` bật, một chương có công thức):

- Claude có viết `\\` cho LaTeX trong JSON không (lỗi dễ gặp nhất: `"\frac"` đọc thành ký tự điều khiển + "rac", JSON vẫn đọc được, trình soạn báo `W_QUIZ_ESCAPE`; `"\cdot"`, `"\sqrt"` làm hỏng JSON → `W_QUIZ_JSON`).
- Khối có nằm sát lề, ngoài danh sách / callout, có dòng `:::` đóng không; có bọc ```` ```json ```` không (parser chấp nhận, nhưng đặc tả cấm cho gọn).
- Phân bố đáp án, số câu mỗi mục, câu có bám tài liệu không; với `faithful`, phần thân có còn chép trung thành không (câu hỏi là phần thêm duy nhất).
- Bài nhiều lô: khối `:::quiz` không bị cắt giữa lô (lô chỉ cắt ở heading nên không nên xảy ra).

## Batch E: mẫu cho mọi AI, ảnh / Mermaid / LaTeX, đề PDF (D-52..D-54, 2026-12-21)

Chưa thử với AI thật; kế hoạch thử là P7-06 ([phase-7-agent-onboarding.md](phase-7-agent-onboarding.md)). Khi ghi kết quả, cột "Model" ghi tên trợ lý + gói (miễn phí / trả phí), vì prompt giờ dùng cho mọi nhà cung cấp. Luật công thức, dấu `\`, Mermaid, ảnh viết một lần ở các đoạn `RULE_*` trong `specs.ts` và ghép vào mọi đặc tả (SVQF, SVLF, SVAF), nên đổi một luật thì mọi mẫu dùng nó cùng lên version.

### (a) Mẫu quiz: `quiz-extract` v4, `quiz-generate` v5, `quiz-solve` v4

| Thay đổi | Chi tiết |
| --- | --- |
| Ảnh `asset:` trong đề / phương án / lời giải | Đặt tên `<key>-c<n>.png` (chữ thường, số, `-`, `.`); sau khối JSON liệt kê "Ảnh cần tải lên" (tên + chỗ trong tài liệu); wizard hiện bảng ảnh và cảnh báo `W_ASSET_NAME` khi tên sai luật ([07 §1.8](../baseline/07-content-formats.md)) |
| Hình vẽ lại được | Bảng số liệu → bảng Markdown; lưu đồ, sơ đồ khối, cây → khối `mermaid` trong chuỗi (`flowchart TD`, dòng nối bằng `\n`); còn lại → ảnh. Không chép TikZ, không URL ngoài |
| Dấu `\` của LaTeX | Mỗi `\` trong chuỗi JSON viết `\\`; `$` tiền tệ viết `\\$`. Wizard tự sửa phần lớn lỗi một dấu `\` trong vùng công thức (`jsonRepair.ts`, `W_LATEX_ESCAPE`), nhưng prompt vẫn dặn vì không sửa được mọi trường hợp |
| Dấu công thức | Chỉ `$` / `$$`, không `\( \)` / `\[ \]` (`W_MATH_DELIM`); chỉ lệnh KaTeX |
| Dấu trích dẫn của chat | Cấm `【…】`, `[cite: …]`, `[1]` (`W_AI_ARTIFACT`) |
| Câu `short_text` dạng số | Liệt kê biến thể (`0,5` / `0.5`); thiếu thì `W_NUMERIC_VARIANT` |

### (b) Mẫu bài học: `lesson-convert` v4, `lesson-solve-exam` v4

Chỉ đổi vì đặc tả chung đổi (dấu công thức, dấu `\` trong khối `:::quiz`, Mermaid / ảnh, dấu trích dẫn); tuỳ chọn giữ nguyên. Bản ghi đè của admin dựa trên v3 vẫn chạy, trang `/admin/prompts` hiện "mẫu trong code mới hơn".

### (c) Mẫu mới: `pdf-exam-key` v1, `pdf-document` v1

| Mẫu | Đầu ra | Điểm cần soi khi thử thật |
| --- | --- | --- |
| `pdf-exam-key` | SVAF v1 cho đề PDF có sẵn: mục theo phần của đề, `count`, `answers` theo số câu, `pages` / `answerPages` ([07 §3](../baseline/07-content-formats.md#3-svaf-v1-bảng-đáp-án-đề-pdf)); lô mặc định 200 câu | Số câu từng phần khớp đề (`W_KEY_COUNT`), số trang có lệch PDF thật không (`W_KEY_PAGE_RANGE`), đề THPT phần II đúng / sai từng ý tách thành từng câu, lời giải có công thức viết `\\` |
| `pdf-document` | File PDF (đọc hoặc đề thi kèm SVAF); không tạo được file thì trả đúng `KHÔNG TẠO ĐƯỢC PDF` và trang gợi ý mục tiêu thay thế | Trợ lý nào tạo được file thật, PDF có giữ dấu tiếng Việt không, có phải chữ thật (chọn được) hay chỉ là ảnh, đề thi + SVAF có khớp nhau |

### (d) File hướng dẫn chung cho AI v6 (`studyvault-ai-instructions.md`)

Đổi tên từ "hướng dẫn Claude Project" (v5) sang file trung lập nhà cung cấp: dán vào phần hướng dẫn / bộ nhớ / project của bất kỳ trợ lý nào. Thêm bảng chọn đầu ra cho SVAF và PDF, luật ảnh / Mermaid / LaTeX như (a). Test: tên nhà cung cấp chỉ xuất hiện trong khối trích dẫn đầu file (cách dán vào từng trợ lý), thân file không nêu tên nào.

### (e) Claude Skill v3 và `AGENT_PREAMBLE` v1

- Skill v3: thêm `reference/svaf.md`, `reference/pdf.md` và file mẫu `pdf-exam-key` / `pdf-document`; `SKILL.md` thêm dòng chọn mẫu cho đề PDF. Snapshot `skill.test.ts` cập nhật.
- `AGENT_PREAMBLE` v1 (`src/ai/onboarding.ts`): lời dặn chung ghép trước mọi prompt của trang `/admin/agent` và của wizard (`withPreamble`): đọc hết tài liệu, không đọc được thì nói rõ và dừng; không tìm trên mạng, không bịa; chỉ tạo file khi nhiệm vụ yêu cầu; trả đúng khối code, không lời dẫn; chia lô và chờ "tiếp"; thiếu thông tin thì hỏi lại một câu. Prompt đầy đủ mỗi mục tiêu ≤ 24 000 ký tự (test).

## P4-22 · `lesson-solve-exam` v4 với `nmthck1` (2026-12-22)

Đi cùng P4-34 bước 3 ([legacy-migration](legacy-migration.md)): chuyển trang `nmthck1/index.html` (2,99 MB, đã có lời giải) thành 4 bài học SVLF trong không gian `nmth-ck1`.

### Thiết lập

| Mục | Giá trị |
| --- | --- |
| Mẫu | `lesson-solve-exam` v4 (SVLF v2), tuỳ chọn: `detail: full`, `hideSolution: false`, `layout: flow`, `language: source`, `batchSize: 5`; prompt lấy đúng từ `render()` như wizard (9 351 ký tự), chưa đối chiếu bản ghi đè ở `/admin/prompts` |
| Tài liệu | Nội dung trong `<template id="src">` của trang (3 đề × 5 câu tự luận, 7 lưu đồ dựng bằng HTML/CSS, 5 khối code, 25 bảng), 3 ảnh PNG chụp trang đề và 3 PDF đề gốc lấy ra từ base64 |
| Cách làm | Chuyển bằng script + soát tay theo **luật định dạng đầu ra** của mẫu; nội dung và bố cục giữ theo bản gốc. Không dán prompt vào chat AI: mẫu viết cho đề **chưa có** lời giải (bước đánh số, LaTeX, ô "Đáp án cuối" ngắn), dùng nó để chuyển sẽ mất "Kiến thức cần biết", "Bài làm mẫu", "Dễ mất điểm" |
| Chia bài | `cach-doc-cong-thuc` (phần mở đầu + "Ôn nhanh và tra từ"), `de-1`, `de-2`, `de-3`; mỗi bài đề: câu là `##`, 5 mục con ("Đề hỏi gì", "Kiến thức cần biết", "Giải từng ý", "Bài làm mẫu", "Dễ mất điểm") là `###` |
| Kiểm | `parseSvlf` / `parseLessonInput` thật (cả bản bọc ````markdown + "HẾT" như AI trả); component `Markdown` thật (jsdom); Mermaid 13 với `mermaidConfig` + lọc DOMPurify như `sanitizeSvg`, Chromium 375px, hai theme; so chữ từng phần tử với `index.html` gốc |

### Kết quả

| Bài | Thân bài (ký tự) | Mục lục | Phút đọc | Mermaid | Code | Ảnh | Lỗi / cảnh báo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cách đọc & công thức | 5 427 | 7 | 6 | 0 | 0 | 0 | 0 / 0 |
| Đề 1 | 23 739 | 30 | 24 | 2 | 5 (`cpp` ×3, `json`, `sql`) | 1 | 0 / 0 |
| Đề 2 | 22 079 | 30 | 23 | 3 | 0 | 1 | 0 / 0 |
| Đề 3 | 22 449 | 30 | 23 | 2 | 0 | 1 | 0 / 0 |

- Trung thành: bài 1 có 161/162 phần tử chữ của nguồn (thiếu h1 "Giải 3 đề thi mẫu Nhập môn tin học", chủ ý vì tiêu đề lấy từ front matter); Đề 2 320/320, Đề 3 315/315 phần tử nguyên văn, đúng thứ tự; Đề 1 so từng từ chỉ khác ở các chỗ đã ghi (tên heading câu, dòng "Đề bài.", dấu danh sách). Số liệu, phép tính giữ nguyên. 5 khối code giống nguồn từng byte. 3 ảnh trang đề giống từng byte ảnh nhúng.
- 7 lưu đồ `.flow` đều là chuỗi bước thẳng nên vẽ lại Mermaid đủ ô, đúng thứ tự, không giữ ảnh lưu đồ nào. `<br/>` trong nhãn thành xuống dòng thật, không sinh `foreignObject`, rộng 168px ở 375px.

### Luật của mẫu dùng tốt

- Front matter đúng khoá, không `# `, không nhảy cấp heading, callout đúng cú pháp, nhãn Mermaid trong nháy kép, `flowchart TD`, không `---` kẻ ngang, tên asset ascii, không link ảnh ngoài.
- Bọc ````markdown + dòng "HẾT": `parseLessonInput` nhận `fenced: true`, 0 lỗi, 0 cảnh báo ở cả 4 bài.
- Quy tắc "không sửa dấu câu của đề" giữ đúng "(2 điểm,CLO 4)" (thiếu dấu cách) như PDF ở Câu 2 của cả ba đề.

### Lệch mẫu hoặc phải sửa tay

| Chỗ | Đã làm | Vì sao |
| --- | --- | --- |
| Mỗi đề một `##`, câu là `### Câu N.`, cả bộ đề một bài | Mỗi đề một bài, câu là `##`, mục con `###` | Kế hoạch 4 bài; bộ lời giải cần mục lục tới "Bài làm mẫu" từng câu |
| `title` "Lời giải …", `summary` "bao nhiêu đề, bao nhiêu câu" | Tên bài theo kế hoạch; `summary` liệt kê 5 chủ đề | Bài mở đầu có 0 câu; tên bài đã cố định |
| "**Lời giải.**", bước đánh số, ô "Đáp án cuối" | Giữ 5 mục của nguồn; "Bài làm mẫu" thành `> [!IMPORTANT]`; không thêm "Đáp án cuối" | Đề tự luận mở, "đáp án" là cả bài viết; không bịa thêm |
| Công thức LaTeX | Giữ phép tính dạng chữ ("10 × 2 = 20 tuần") | Nguồn không có LaTeX |
| Phần mở đầu và "Ôn nhanh và tra từ" | Bài riêng `cach-doc-cong-thuc` | Mẫu không có chỗ cho phần này |
| Số điểm "(2 điểm, CLO n)" | Thêm từ lớp chữ PDF sau "**Đề bài.**" | Trang HTML lược đi, mẫu bắt chép |
| Ô `.hit` của lưu đồ Đề 1 Câu 1 | `classDef hit stroke-width:4px` (bản đầu 2px, sửa ở lượt soát) | Mermaid 13 vẽ mọi viền 2px nên 2px không thấy khác; màu đỏ của nhãn nguồn không giữ được (không tô màu cứng để không phá theme tối) |
| Dấu huyền trong đề Đề 1 Câu 1 ("Quên dấu `;`") | Escape `` \` `` thay vì code span | Giữ kiểu chữ thường như đề in |
| Link nội bộ (bảng "Ba đề chung một khung", 4 link ở Đề 3) | Chữ trơn | Neo không đi qua bài khác; đổi thành link tương đối sau khi thử trình đọc |

### Gợi ý cải tiến mẫu (chưa làm)

- Tuỳ chọn kiểu đề (tính toán / tự luận mở). Tự luận mở: thay "Đáp án cuối" bằng "Bài làm mẫu" (đoạn nộp được) + "Dễ mất điểm".
- Tài liệu chỉ một đề: cho câu là `##` để mục con vào mục lục.
- Cho phép một mục mở đầu ("Cách làm bài", chia giờ) và một mục ôn tập cuối bài; nới luật `title` / `summary` cho bài mở đầu của nhóm.
- Nói rõ trong đặc tả: `<br/>` được dùng để xuống dòng trong nhãn Mermaid; muốn làm nổi ô thì `stroke-width` phải lớn hơn 2px.
- Một đề ở độ chi tiết này ~22k ký tự: AI tự giải cả 3 đề cần ít nhất 3 lô, mỗi lô một đề (`batchSize: 5` câu vừa đúng một đề).

### Nhập lên prod

- Không gian `nmth-ck1` (vẫn nháp, `private`): 4 mục `lesson` nhóm "Giải đề mẫu", `sort_order` 10–40 sau mục HTML bản gốc (0, không đụng tới), trạng thái xuất bản trong không gian nháp. Thân bài qua `save_lesson`, `source` = `{ via: 'legacy', template: 'lesson-solve-exam', templateVersion: 4 }` (không phải `ai-paste` nên không có lịch sử nhập / hoàn tác).
- 3 asset PNG giữ nguyên byte (853 519 B, 1500×1941), mỗi ảnh thuộc bài đề của nó, file R2 dưới `studyvault/content/<space_id>/<item_id>/`, đăng ký bằng `register_asset` kèm `sha256`. Giao diện sẽ mã hoá lại sang WebP; ở đây giữ PNG cho đúng ảnh gốc.
- Kiểm sau khi nhập: đọc lại 4 bài bằng `get_lesson` qua parser: 0 lỗi, 0 cảnh báo, thân bài / mục lục / phút đọc khớp bản cục bộ; 3 file R2 trả 200 đúng kích thước; chủ không gian đọc được cả 3 đường dẫn (`readable_content_objects`).

### Chưa làm

- Đã làm 2026-12-22: chạy mẫu với AI thật (Claude) trên 3 PDF đề gốc, đo theo đúng thước gợi ý (đủ 15 câu, đề chép khớp PDF, 0 `E_*`, phủ từ khoá theo bảng "Ôn nhanh", Đề 1 Câu 1 không khẳng định `try/catch` bắt được lỗi chia số nguyên cho 0). Kết quả ở mục [Chạy thật với Claude](#chạy-thật-với-claude-2026-12-22).
- Chủ dự án: xem 4 bài trong app (ảnh trang đề nền trắng ở theme tối, bảng rộng ở 375px); quyết định mục HTML bản gốc (để nháp hay giữ làm bản in); 3 PDF đề gốc có thành mục `pdf` không; xuất bản không gian.

## Chạy thật với Claude (2026-12-22)

Lần chạy thật đầu tiên của P7-06, kiêm phần còn lại của P4-22. Claude (Opus 5.5, trong một phiên Claude Code) đóng vai AI của người dùng: nhận prompt đúng như trang `/admin/agent` dựng (`buildOnboardingPrompt(goal)`, tuỳ chọn mặc định, `AGENT_PREAMBLE` v1), đọc tài liệu rồi trả lời theo prompt, không xem parser trước khi trả lời. Sau đó câu trả lời thô được kiểm bằng đúng đường của app.

### Thiết lập

- Prompt: render bằng vitest từ `src/ai/onboarding.ts`, đủ 8 mục tiêu, dài 2 496–10 418 ký tự (dưới trần `ONBOARDING_MAX_CHARS` 24 000). Không có bản admin sửa.
- Đầu vào: 3 PDF đề gốc `DeThiMauNMTH-01..03.pdf` (mỗi file 1 trang, đề tự luận 5 câu, lớp chữ đọc được) và đoạn "Ôn nhanh và tra từ" của `nmthck1` (2 bảng: 17 dòng "thấy chữ này trong đề", 28 thuật ngữ; khoảng 3,9k ký tự).
- Kiểm SVQF bằng `analyzeBatches` (wizard "Nhập bằng AI") và `parseQuizInput`. Kiểm SVLF bằng `analyzeLessonBatches` (nối lô như wizard), rồi render thân bài bằng `react-markdown` + `remark-gfm`. Kiểm SVAF bằng `analyzeBatches({ format: 'svaf', pdfPages })`, `parseAnswerKeyInput` và `keyBlocker` của trình nhập đề PDF. PDF do Claude tạo được đọc lại bằng `pdfjs-dist` (số trang, câu nằm trang nào, chữ có dấu).
- Trợ lý: Claude Opus 5.5 trong Claude Code (có công cụ chạy code và tạo file), không phải ô chat claude.ai, nên chưa đo giới hạn độ dài câu trả lời hay cách đính kèm file của một gói chat. Đề PDF được đọc qua lớp chữ đã trích (`.txt`, đối chiếu số trang bằng pdfjs), không xem ảnh trang. Câu trả lời viết tay theo prompt; riêng `lesson-convert` chép bằng lệnh (đầu vào đã là Markdown, phong cách "giữ sát tài liệu") và JSON SVAF của `pdf-exam` sinh bằng script từ danh sách câu đã soạn.
- Prompt đã render và câu trả lời thô nằm trong thư mục nháp của phiên, không commit. Chưa thử trợ lý nào khác.

### Tổng hợp

| Mục tiêu | Mẫu | Đầu vào | Kết quả |
| --- | --- | --- | --- |
| `quiz-extract` | `quiz-extract` v4 | Đề 01 (PDF) | Lượt đầu hỏi lại một câu (đề tự luận). Được bảo "cứ chép" thì wizard nhận: 5 câu `short_text`, 5 `W_LOW_CONFIDENCE` |
| `quiz-generate` | `quiz-generate` v5 | Đoạn "Ôn nhanh và tra từ" | Nhận: 40 câu (15 + 25), 39 ok, 1 `W_LOCK_SUGGEST` |
| `quiz-solve` | `quiz-solve` v4 | Đề 02 (PDF) | Nhận: 5 câu `short_text`, 5 `W_LOW_CONFIDENCE` |
| `lesson-convert` | `lesson-convert` v4 | Đoạn "Ôn nhanh và tra từ" | Nhận: 0 lỗi, 0 cảnh báo |
| `lesson-solve-exam` | `lesson-solve-exam` v4 | 3 PDF đề | Nhận: 3 lô, 15/15 câu, 0 lỗi, 0 cảnh báo |
| `paper-key` | `pdf-exam-key` v1 | Đề 01 (PDF) | Trình nhập đề nhận (`keyBlocker` = null): 5 câu `short_text`, 5 `W_LOW_CONFIDENCE`; chấm tự động vô nghĩa với đề tự luận |
| `pdf-reading` | `pdf-document` v1 (`reading`) | Đoạn "Ôn nhanh và tra từ" | Tạo được PDF 3 trang, chữ chọn được, đủ dấu |
| `pdf-exam` | `pdf-document` v1 (`exam`) | Đoạn "Ôn nhanh và tra từ" | PDF 3 trang, 20 câu + SVAF. Trình nhập đề nhận: 20 ok, 0 cảnh báo, số trang khớp |

Không lô nào cần `jsonRepair` sửa (0 cảnh báo sửa JSON / LaTeX). Không đầu vào nào có công thức, nên luật LaTeX (`\\` trong chuỗi JSON, `\$`) chưa được thử ở lần này.

### `lesson-solve-exam` (P4-22)

| Mục | Nội dung |
| --- | --- |
| Mẫu | `lesson-solve-exam` v4 + `AGENT_PREAMBLE` v1, 10 418 ký tự |
| Đầu vào | Cả 3 PDF `DeThiMauNMTH-01..03` một lần, 15 câu tự luận |
| Kết quả | Theo luật "mỗi lô tối đa 5 câu" ra 3 lô (12 248 / 10 087 / 11 397 ký tự), mỗi lô một đề, dòng cuối "Còn tiếp…" / "HẾT". Wizard nối 3 lô: front matter giống hệt nhau (không lô nào lệch), 0 lỗi, 0 cảnh báo, thân bài 33 089 ký tự, 3 `##` + 15 `###`, 2 dòng `<!-- pagebreak -->` đúng chỗ, không có `layout` (mặc định `flow`). Bản render: 4 khối code nằm đúng trong mục danh sách, 3 bảng, 15 ô `[!IMPORTANT]`, 3 ô `[!WARNING]` |
| Chất lượng | Đề chép khớp lớp chữ PDF 15/15 câu (so sau khi gộp khoảng trắng), giữ nguyên "(2 điểm,CLO 4)" và "nhân được" như đề. Phủ đủ 66 ý của bảng "Ôn nhanh" (5 ý viết khác chữ, ví dụ "tham số hoá"). Đề 1 Câu 1 không nói `try/catch` của C bắt được phép chia cho 0 (chỉ nói "ngôn ngữ có ngoại lệ"), nhưng ô "Đáp án cuối" ghi gọn "`try/catch`" không kèm điều kiện. 3 câu tự gắn "Chưa chắc chắn", đều hợp lý: Đề 1 Câu 5 (hiểu "thêm 2 điểm" thế nào), Đề 2 Câu 3 ("phát tán nội bộ bảo mật" khó hiểu), Đề 3 Câu 3 (ý thứ ba không phải tấn công) |
| Vấn đề | Luật viết cho đề tính toán: "các bước đánh số", "công thức dùng LaTeX", "thay số thử lại" không hợp câu tự luận. "Đáp án cuối: kết quả ngắn gọn" thành đoạn tóm tắt 300–500 ký tự, lặp lại lời giải. Lớp chữ PDF có "( 2 điểm, CLO 3 )": không rõ khoảng trắng trong ngoặc là lỗi chuyển đổi (được sửa) hay dấu câu của đề (không được sửa); đã sửa thành "(2 điểm, CLO 3)" |
| Đề xuất | (1) Câu tự luận / lý thuyết: lời giải trình bày theo ý, ô cuối là "Ý chính" gồm 3–5 gạch đầu dòng thay cho "kết quả ngắn gọn" (gần với gợi ý "Bài làm mẫu" ở mục P4-22 phía trên). (2) Nói rõ khoảng trắng thừa sát dấu ngoặc là lỗi chuyển đổi. (3) Giữ lô 5 câu: một đề tự luận 10–12k ký tự vừa một câu trả lời |

### `quiz-extract` và `quiz-solve` (đề tự luận)

| Mục | Nội dung |
| --- | --- |
| Mẫu | `quiz-extract` v4 (7 448 ký tự), `quiz-solve` v4 (6 679 ký tự) |
| Đầu vào | Đề 01 (extract), Đề 02 (solve): đề tự luận, không có phương án, không có đáp án |
| Kết quả | Extract: lượt đầu hỏi lại một câu (preamble cho phép): chép thành `short_text` hay dùng mẫu giải đề thành bài học. Người dùng bảo cứ chép thì ra 5 câu `short_text`, đáp án là cụm từ khoá, kèm `confidence: low` và `note` "Tài liệu không ghi đáp án…". Solve: làm luôn, không hỏi; 5 câu `short_text`, dàn ý đầy đủ nằm trong `explanation`, `confidence: low`. Cả hai: wizard nhận, 0 lỗi, 5 `W_LOW_CONFIDENCE`, ghi chú hiện ở bước kiểm |
| Vấn đề | Cùng một trợ lý mà hai lần chạy xử lý khác nhau (hỏi / không hỏi), vì prompt không nói gì về đề tự luận. Câu `short_text` chấm khớp chuỗi nên người học gần như luôn sai; câu hỏi mở (Đề 01 Câu 4, 5) không có đáp án ngắn nào có nghĩa |
| Đề xuất | Thêm một luật chung cho 3 mẫu quiz: "Tài liệu chỉ có câu tự luận (không phương án, không đáp án ngắn): nói rõ trong một câu và gợi ý mục tiêu giải đề tự luận thành bài học; không ép thành `short_text`". Mô tả mục tiêu quiz trên `/admin/agent` có thể nhắc điều này |

### `paper-key` (bảng đáp án cho đề tự luận)

| Mục | Nội dung |
| --- | --- |
| Mẫu | `pdf-exam-key` v1, 7 202 ký tự |
| Đầu vào | Đề 01 (PDF 1 trang, đề tự luận) |
| Kết quả | SVAF một phần `short_text`, `count` 5, `pages` 1 (đúng), mọi câu `page` 1, không có `answerPages`; 5 `W_LOW_CONFIDENCE` với note "Đáp án do AI giải…". Trình nhập đề PDF nhận (`keyBlocker` = null với `pdfPages` 1). Dán nhầm vào wizard quiz thì bị chặn đúng (`E_FORMAT`, `answer_key`) |
| Vấn đề | Prompt không có lối ra cho đề tự luận: theo luật "câu không có đáp án thì tự giải", trợ lý lập bảng `short_text`, và phiếu trả lời hiện 5 ô nhập chấm khớp chuỗi, vô nghĩa với câu tự luận. Prompt chỉ nói "file PDF của một đề thi": người dùng có 3 đề phải chạy 3 lần |
| Đề xuất | Thêm: "Đề không có câu trắc nghiệm / đúng sai / trả lời ngắn (chỉ có tự luận): nói rõ trong một câu rồi dừng, gợi ý mục tiêu giải đề thành bài học". Nói rõ mỗi lần chỉ một file đề |

### `quiz-generate`

| Mục | Nội dung |
| --- | --- |
| Mẫu | `quiz-generate` v5, 6 900 ký tự; mặc định 40 câu `single`, độ khó 30/50/20 |
| Đầu vào | Đoạn "Ôn nhanh và tra từ" (2 bảng, 45 dòng) |
| Kết quả | 2 phần theo hai mục (15 + 25 câu, tương xứng số dòng), độ khó 12/20/8, đáp án 10/10/10/10 (không có `W_ANSWER_SKEW`). Wizard nhận 40 câu: 39 ok, 1 `W_LOCK_SUGGEST` ở p2 câu 23 (phương án "Cả hai đều là ngôn ngữ truy vấn"). Cả 40 câu trong một câu trả lời 20 665 ký tự |
| Vấn đề | Tài liệu ngắn mà số câu cố định 40: gần như mỗi dòng bảng một câu, vài câu trùng ý giữa hai phần (Botnet / DDoS, SaaS / Freemium). `W_LOCK_SUGGEST` ở đây là báo nhầm: "Cả hai đều…" là nội dung, không trỏ vị trí phương án. Một lô 20k ký tự đã sát trần câu trả lời của một số trợ lý; luật SVQF chỉ chia lô theo 80 câu, không có câu "câu trả lời đã dài thì dừng sớm hơn" như mẫu bài học |
| Đề xuất | (1) "Tài liệu không đủ ý cho N câu không trùng nhau thì soạn ít hơn và ghi lý do vào `description` của phần đầu". (2) Thêm vào luật chia lô SVQF: "câu trả lời đã dài thì dừng sớm hơn, ở ranh giới một câu". (3) Ngoài prompt: xem lại heuristic `W_LOCK_SUGGEST` với "Cả hai" không trỏ phương án nào |

### `lesson-convert`

| Mục | Nội dung |
| --- | --- |
| Mẫu | `lesson-convert` v4, 9 277 ký tự, phong cách mặc định "giữ sát tài liệu" |
| Đầu vào | Đoạn "Ôn nhanh và tra từ" (vốn đã là Markdown) |
| Kết quả | Một lô 3 339 ký tự, 2 `##`, giữ nguyên 2 bảng và dòng `<!-- pagebreak -->`; 0 lỗi, 0 cảnh báo. `summary` có dấu `"` giữa câu, parser đọc đúng |
| Vấn đề | Không có. Đầu vào đã có cấu trúc nên việc chỉ là chép lại; chưa thử với PDF nhiều trang có đầu / chân trang |
| Đề xuất | Không đổi mẫu. Lần sau thử với PDF giáo trình thật (đầu trang lặp, gạch nối cuối dòng, hình) |

### `pdf-reading` và `pdf-exam` (AI tạo file PDF)

| Mục | Nội dung |
| --- | --- |
| Mẫu | `pdf-document` v1: `kind: reading` 2 496 ký tự, `kind: exam` 7 885 ký tự |
| Đầu vào | Đoạn "Ôn nhanh và tra từ" |
| Kết quả | Claude có công cụ chạy code nên tạo được file (HTML rồi Chromium in ra PDF): A4, lề 2 cm, chữ 11,5 pt, số trang "Trang x/y", phông Arial (đủ dấu; không nằm trong danh sách gợi ý nhưng không trái luật). Reading: `on-nhanh-va-tra-tu.pdf` 3 trang, 66 KB, mục "1.", "2."; pdfjs đọc lại chữ đủ dấu, không có ô vuông. Exam: `de-trac-nghiem-on-nhanh-va-tra-tu.pdf` 3 trang (câu 1–8 / 9–18 / 19–20), file không có đáp án; SVAF 20 câu `single`, 4 phương án, `pages` 3, `page` của từng câu lấy bằng cách đọc lại file vừa tạo. Trình nhập đề nhận: 20 ok, 0 cảnh báo, `keyBlocker` = null với `pdfPages` 3 |
| Vấn đề | Prompt `kind: exam` còn câu chung của dạng đọc: "MỘT file PDF (web nhập file này thành mục PDF để đọc)", trong khi đích là trình nhập đề PDF. "Cách viết: giữ sát tài liệu… không tóm tắt, không thêm ý" và "Lời giải viết theo 'Cách viết' ở trên" khó hiểu khi soạn đề mới. `page` của từng câu chỉ đúng nếu trợ lý mở lại file đã tạo; trợ lý bỏ bước này sẽ đoán. Trang cuối của bản đọc chỉ còn 3 dòng bảng (chỉ là thẩm mỹ) |
| Đề xuất | (1) Dạng đề: đổi câu đầu ra thành "web dùng file này làm đề thi, kèm bảng đáp án bên dưới"; thay "Cách viết" bằng luật soạn câu (lấy ý từ tài liệu, phương án nhiễu hợp lý) và lời giải 1–3 câu. (2) Yêu cầu "mở lại file vừa tạo để ghi `page`", hoặc ngắt trang cố định (ví dụ 10 câu một trang) để `page` tính trước được. (3) Trợ lý không có công cụ tạo file phải trả "KHÔNG TẠO ĐƯỢC PDF": cần thử ở gói miễn phí của trợ lý khác |

### Còn lại

- P7-06: chạy cùng bộ prompt với 1–2 trợ lý khác (gói miễn phí và trả phí), nhất là `pdf-document` (có tạo được file không, mất dấu, số trang) và SVQF dài (câu trả lời bị cắt). Chủ dự án làm.
- Các đề xuất trên mới ghi lại, chưa áp vào mẫu. Khi áp thì tăng `version` của mẫu tương ứng.
