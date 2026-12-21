# Tài liệu thử cho mẫu prompt AI

Dùng cho P3-30 … P3-35 (xem [ai-template-log.md](../ai-template-log.md)). Các file thử **không** nằm trong repo (lớn, sinh lại được); file này ghi chúng là gì và cách sinh lại. Đáp án chuẩn duy nhất được commit là [`frontend/tests/fixtures/trietgk1-data.js`](../../../../frontend/tests/fixtures/trietgk1-data.js) (`window.QUIZ_DATA = { banks: [{ id, name, desc, qs: [{ n, q, o, a, k? }] }] }`, `a` đếm từ 0).

| File | Cỡ | Nội dung | Dùng cho |
| --- | --- | --- | --- |
| `triet-decuong.txt` | ~428 KB, 6 910 dòng, 1 149 câu | Đề cương Triết in ra văn bản từ `trietgk1-data.js`: 3 phần p1 (308 câu), p2 (641), s200 (200), đáp án đúng đánh dấu `*` | `quiz-extract` (P3-31, P3-34) |
| `triet-solve.txt` | ~11 KB, 30 câu | Đề không đáp án: p2 #101–130 đánh lại số 1–30 | `quiz-solve` (P3-33) |
| `triet-solve-key.json` | ~4,6 KB | Đáp án của đề trên: `[{ q, a: 'A'…'D' }]` theo thứ tự | Chấm P3-33 |
| `nmthck1.txt` | ~90 KB (69 272 ký tự) | Văn bản hiển thị của trang cũ `nmthck1/index.html` (Giải 3 đề thi mẫu Nhập môn tin học, xem [14-legacy-reference §2](../../baseline/14-legacy-reference.md)). Còn lẫn chữ của thanh công cụ trình đọc, thuật ngữ và định nghĩa dính liền nhau (kiểu `innerText`) | `quiz-generate` 40 câu (P3-32) |

Chưa có "một chương giáo trình" thật (P3-30). File `chuong2.txt` lấy từ trang luyện tập nhị phân chỉ có chữ giao diện (~1 KB), không dùng được, đã bỏ.

## Sinh lại

Không có file PDF gốc của đề cương, nên tài liệu thử là bản in văn bản của `data.js` (không có số trang, không có lỗi chuyển đổi PDF). Muốn thử lỗi PDF thật thì in file văn bản này ra PDF rồi đính kèm PDF.

### `triet-decuong.txt`

Lưu script dưới đây thành `make-triet.mjs` ở thư mục tạm, chạy `node make-triet.mjs <repo>/tests/fixtures/trietgk1-data.js triet-decuong.txt`. Kết quả khớp từng byte với bản đã dùng ở lần thử 1.

```js
import { readFileSync, writeFileSync } from 'node:fs';
const w = {};
new Function('window', readFileSync(process.argv[2], 'utf8'))(w);
const L = ['ĐỀ CƯƠNG ÔN TẬP GIỮA KỲ', 'TRIẾT HỌC MÁC – LÊNIN', '(Đáp án đúng được đánh dấu *)', ''];
for (const b of w.QUIZ_DATA.banks) {
  L.push('', b.name.toUpperCase(), b.desc, ''); // "PHẦN 1" / "Bài tập hỏi đáp Phần 1"
  for (const q of b.qs) {
    L.push(`Câu ${q.n}. ${q.q}`);
    q.o.forEach((o, i) => L.push(`${i === q.a ? '*' : ''}${String.fromCharCode(65 + i)}. ${o}`));
    L.push('');
  }
}
writeFileSync(process.argv[3], L.join('\n') + '\n');
```

### `triet-solve.txt` và `triet-solve-key.json`

`node make-solve.mjs <repo>/tests/fixtures/trietgk1-data.js triet-solve.txt triet-solve-key.json` (khớp từng byte bản đã dùng):

```js
import { readFileSync, writeFileSync } from 'node:fs';
const w = {};
new Function('window', readFileSync(process.argv[2], 'utf8'))(w);
const qs = w.QUIZ_DATA.banks.find((b) => b.id === 'p2').qs.filter((q) => q.n >= 101 && q.n <= 130);
const L = ['ĐỀ KIỂM TRA TRẮC NGHIỆM – TRIẾT HỌC MÁC – LÊNIN', 'Thời gian: 30 phút', ''];
qs.forEach((q, i) => {
  L.push(`Câu ${i + 1}. ${q.q}`);
  q.o.forEach((o, j) => L.push(`${String.fromCharCode(65 + j)}. ${o}`));
  L.push('');
});
writeFileSync(process.argv[3], L.join('\n') + '\n');
writeFileSync(process.argv[4], JSON.stringify(qs.map((q) => ({ q: q.q, a: String.fromCharCode(65 + q.a) }))));
```

Đề này nằm trong ngân hàng câu phổ biến nên Claude dễ đúng hết; lần sau nên thêm một đề ít phổ biến để đo câu sai mà không đánh dấu `confidence: low`.

### `nmthck1.txt`

Mở trang cũ `nmthck1/index.html` (bản trên GitHub Pages hoặc file tải về) trong trình duyệt, chờ nội dung hiện hết, mở DevTools và chạy `copy(document.body.innerText)`, dán vào file văn bản UTF-8. Hoặc dùng Playwright có sẵn trong repo:

```js
// node make-nmth.mjs <đường dẫn hoặc URL của nmthck1/index.html> nmthck1.txt
import { chromium } from '@playwright/test';
import { writeFileSync } from 'node:fs';
const browser = await chromium.launch();
const page = await browser.newPage();
await page.goto(process.argv[2].startsWith('http') ? process.argv[2] : `file://${process.argv[2]}`);
writeFileSync(process.argv[3], await page.evaluate(() => document.body.innerText));
await browser.close();
```

Bản sinh lại có thể lệch vài dòng chữ giao diện so với bản đã dùng; nội dung ba đề và phần tra từ là như nhau.

## Chạy thử và chấm

1. Lấy prompt đúng như wizard sinh: `getTemplate(id).render(options)` từ `src/ai` (chạy qua `jiti`, ví dụ `createJiti(import.meta.url).import('<repo>/src/ai/index.ts')`). Tuỳ chọn đã dùng ghi trong log.
2. Dán prompt + đính kèm tài liệu vào Claude; mỗi câu trả lời (mỗi lô) lưu một file `.md`.
3. Chấm: đọc từng file bằng `parseQuizInput` (`src/formats`), gộp các lô bằng `analyzeBatches` (`src/features/admin/import/analyze.ts`), so theo số câu với `trietgk1-data.js` (đề và phương án so sau khi gộp khoảng trắng, đáp án so theo chữ cái). Script chấm của lần 1 (`score.mjs`) nằm trong thư mục tạm của phiên, không commit; các bước trên đủ để viết lại.
