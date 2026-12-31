# 05 · Kiến trúc

## 1. Tổng quan

```
             Trình duyệt (React SPA, build tĩnh)
                 │  supabase-js (anon/publishable key + JWT của phiên)
                 ▼
 ┌───────────────────────── Supabase ─────────────────────────┐
 │ Auth      email/mật khẩu · phiên ẩn danh · Turnstile CAPTCHA│
 │ Postgres  bảng + RLS + RPC security definer + trigger       │
 │           pgcrypto (bcrypt) · pg_cron (dọn rác) · FTS       │
 │ Edge Fn   admin-users · files (ký URL R2) · (P7) ai-import  │
 └─────────────────────────────────────────────────────────────┘
                 ▲
 Cloudflare Worker studyvault-web: phục vụ dist/ (SPA) + header bảo mật + thẻ OG
 Cloudflare R2 (tiền tố studyvault/) ◄── Worker stvfiles (CORS, cache ảnh công khai), D-28
```

Không có server riêng. Giống shiftboard: **SPA React + Supabase**. Mọi luật có tính bảo mật nằm ở Postgres. Edge Function chỉ dùng cho việc cần `service_role` (quản lý tài khoản) hoặc cần bí mật phía máy chủ (khoá Claude API ở Phase 7).

## 2. Stack

| Lớp | Chọn | Ghi chú |
| --- | --- | --- |
| Ngôn ngữ | TypeScript 6 (`strict`, `verbatimModuleSyntax`, `erasableSyntaxOnly`) | Như shiftboard: `import type`, không `enum` |
| UI | React 19 | |
| Build | Vite 8 | Node 22 (`.nvmrc`) |
| Style | Tailwind CSS 4 (cấu hình trong `src/index.css`, không có `tailwind.config`) | Dark mode bằng biến CSS dưới `[data-theme='dark']`, như shiftboard |
| Router | react-router 7 (`createBrowserRouter`, lazy route) | Chia code theo route: trình soạn và pdf.js không vào bundle của người học |
| Dữ liệu từ server | **TanStack Query v5** | Khác shiftboard (tự viết store). Lý do ở D-03 |
| Backend | `@supabase/supabase-js` 2 | Kiểu sinh bằng `supabase gen types` |
| Kiểm tra dữ liệu | **zod 4** | Schema SVQF/SVLF, form, kết quả RPC |
| Markdown | react-markdown + remark-gfm + remark-math + rehype-katex + rehype-sanitize + Shiki (tô màu code) | Mermaid tải lười khi bài có khối `mermaid` |
| Trình soạn | CodeMirror 6 (`@uiw/react-codemirror` + `@codemirror/lang-markdown`, `lang-json`) | Dùng cho bài học và ô dán JSON |
| PDF | `pdfjs-dist` (tự dựng viewer gọn) | Tải lười theo route |
| Kéo thả | `@dnd-kit/sortable` | Sắp xếp mục, phương án, câu |
| Icon | lucide-react | |
| Ngày giờ | date-fns 4 | |
| Lint / format | oxlint + Prettier | |
| Test | Vitest (hàm thuần), pgTAP qua `supabase test db` (RLS), Playwright (smoke e2e) | Shiftboard không có test tự động; ở đây có, vì phân quyền là cốt lõi. pgTAP và e2e chạy trên Supabase local (Docker) trong CI, máy dev không bắt buộc có Docker |
| Migration | File SQL đánh số `supabase/migrations/NNN_ten.sql`, chạy lên prod bằng `npm run db -- migrate` (SSH vào VPS, D-27) | File đánh số giống shiftboard (D-17). CLI chỉ dùng trong CI để dựng DB local từ cùng các file |
| Deploy | Cloudflare Workers (`npm run deploy`, D-64) | Chạy tay; Netlify giữ làm dự phòng |

Phiên bản cụ thể sẽ chốt khi khởi tạo repo (Phase 0) và ghi vào `package.json`.

## 3. Cấu trúc thư mục dự kiến

```
StudyVault/
├─ CLAUDE.md                 luật cho Claude Code khi làm repo này
├─ README.md
├─ worker/                   Worker phục vụ trang (cloudflare.config.ts, thẻ OG)
├─ netlify.toml              site Netlify dự phòng
├─ .env.example              VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY
├─ docs/
│  └─ project/{baseline,plan}/
├─ public/                   favicon, theme-init.js (chống nháy theme, chạy trước React), icon PWA
├─ scripts/gen-types.mjs     sinh database.types.ts từ prod
├─ supabase/
│  ├─ config.jsonc           cấu hình Supabase local (CLI 3), chỉ dùng cho CI
│  ├─ README.md              hướng dẫn dựng Supabase self-host trên VPS: chạy file nào, bật gì, phong admin
│  ├─ migrations/            001_init.sql, 002_spaces.sql, ... (npm run db -- migrate chạy lần lượt)
│  ├─ tests/                 *.test.sql (pgTAP)
│  ├─ seed.sql               dữ liệu mẫu cho DB local trong CI (không chạy ở prod)
│  └─ functions/
│     ├─ admin-users/index.ts
│     └─ ai-import/index.ts  (Phase 7)
├─ src/
│  ├─ main.tsx · App.tsx · router.tsx · index.css
│  ├─ lib/
│  │  ├─ supabase.ts         tạo client duy nhất
│  │  ├─ database.types.ts   sinh tự động, không sửa tay
│  │  ├─ text.ts             bỏ dấu, chuẩn hoá chuỗi, slugify
│  │  └─ ...
│  ├─ api/                   MỌI truy vấn Supabase nằm ở đây
│  │  ├─ spaces.ts · items.ts · quizzes.ts · lessons.ts · files.ts
│  │  ├─ access.ts           unlock_space, signInAnonymously
│  │  ├─ admin.ts            gọi Edge Function admin-users
│  │  └─ keys.ts             query key của TanStack Query
│  ├─ auth/                  AuthProvider, useAuth, RequireRole
│  ├─ formats/               SVQF / SVLF: schema zod, parser, chuyển đổi legacy
│  │  ├─ svqf.ts · svlf.ts · legacyQuizData.ts · extractJson.ts
│  ├─ ai/                    trợ lý nhập liệu
│  │  ├─ templates/          mẫu prompt (.ts, có phiên bản)
│  │  ├─ buildPrompt.ts · buildFixPrompt.ts
│  ├─ features/
│  │  ├─ home/ · space/ · lock/
│  │  ├─ quiz/               player/, setup/, result/, answers/, editor/, engine/
│  │  ├─ lesson/             reader/, editor/
│  │  ├─ pdf/ · html/ · link/
│  │  ├─ import/             wizard nhập liệu
│  │  ├─ admin/              dashboard, users, settings
│  │  └─ me/                 (Phase 5)
│  ├─ components/            Modal, Select, Checkbox, Toast, Tooltip, Markdown, ...
│  ├─ i18n/                  vi.ts (nguồn của TranslationKey), t()
│  ├─ theme/
│  └─ storage/               localStorage có namespace + version (tiến độ khách)
└─ tests/e2e/                Playwright
```

## 4. Luồng dữ liệu

### 4.1 Đọc

```
Component → hook trong features/* (useSpace, useQuiz…) → useQuery(key, api.fn)
          → api/*.ts → supabase.from(...) / rpc(...) → Postgres (RLS)
```

- **Component không import `supabase` trực tiếp** (luật giống shiftboard). Mọi truy vấn qua `src/api/`.
- Query key tập trung ở `api/keys.ts`: `['space', slug]`, `['items', spaceId]`, `['quiz', itemId]`, …
- Không gian bị khoá: RLS trả rỗng chứ không báo lỗi. Vì vậy `api.getSpaceAccess(slug)` gọi RPC `space_access(slug)` trả `{ space, can_view, reason: 'ok' | 'need_password' | 'need_login' | 'not_invited' | 'not_found' }` để giao diện biết hiện trang nào.
- Tải quiz một lần cả gói (sections + questions) qua RPC `get_quiz(item_id)` trả JSON. 1000+ câu cỡ vài trăm KB, gửi một lần rồi engine chạy hoàn toàn ở client (như `trietgk1`). RPC tự gọi `can_view_item`.

### 4.2 Ghi

```
Form → mutation hook → api/*.ts → supabase → Postgres (RLS + trigger)
     → onSuccess: invalidate các key liên quan + toast
     → onError:   toast lỗi đã dịch, giữ form mở
```

- Thao tác nhiều bước phải nguyên vẹn (lưu cả quiz nhập từ AI, sắp xếp lại thứ tự) thì làm **một RPC** chạy trong một transaction: `import_quiz(item_id, payload jsonb, mode)`, `reorder_items(space_id, ids uuid[])`. Không gọi 300 lần insert từ client.
- Upload file: client xin URL ký từ Edge Function `files` (kiểm `can_write_content_object` bằng JWT người gọi) → PUT thẳng lên R2 qua Worker `stvfiles` → gọi RPC ghi siêu dữ liệu (D-28). File mồ côi (upload xong mà không ghi siêu dữ liệu, hoặc còn lại sau khi xoá cứng mục / không gian) được job dọn hằng tuần: so object R2 trong khu `content` với **cả** `item_files.storage_path` lẫn `assets.storage_path`.

### 4.3 Trạng thái phía client

| Loại | Ở đâu |
| --- | --- |
| Dữ liệu server | TanStack Query cache |
| Phiên đăng nhập | `AuthProvider` (lắng nghe `onAuthStateChange`) |
| Bộ lọc, tab, trang hiện tại | URL (`useSearchParams`) |
| Phiên làm quiz đang dở | `sessionStorage` / `localStorage` có namespace `sv:quiz:{itemId}` |
| Tiến độ của khách (câu sai, cài đặt) | `localStorage` `sv:progress:v1`, xuất/nhập JSON được |
| Theme | `localStorage` `sv.theme` + script chống nháy trong `index.html` |
| Hình nền (D-78) | Thành viên: `user_wallpapers` / `wallpaper_prefs` + file R2, bản nhớ `sv.wallpaper.account` + Cache API `sv-wallpapers`. Khách: `localStorage` `sv.wallpaper.guest`, `sv.wallpaper.guest.image` |

## 5. Cây provider

```
ThemeProvider → I18nProvider → QueryClientProvider → AuthProvider → RouterProvider
  AppLayout (header, menu tài khoản, BottomNav mobile, Toaster, TooltipLayer)
    /                          HomePage
    /login                     LoginPage
    /s/:spaceSlug              SpaceGate → SpacePage | LockScreen
    /s/:spaceSlug/:itemSlug    SpaceGate → ItemPage (theo type: QuizApp | LessonReader | PdfViewer | HtmlFrame | LinkCard)
    /me                        RequireAccount → MePage            (Phase 5)
    /account                   RequireAccount → AccountPage
    /admin/*                   RequireRole('admin') → AdminLayout (lazy)
```

Bảng route đầy đủ ở [09-ui-ux.md](09-ui-ux.md).

## 6. Engine quiz

Engine nằm ở `features/quiz/engine/`, **hàm thuần, không phụ thuộc React**, có test Vitest:

- `buildSession(quiz, config, rng)` → danh sách câu đã lọc / cắt khoảng / trộn, mỗi câu mang bảng hoán vị phương án (bỏ qua nếu `lockOptions`).
- `answer(session, qIndex, choice)` → trạng thái mới (bất biến).
- `grade(question, choice)` → đúng/sai/bỏ trống, theo từng loại câu.
- `summarize(session)` → điểm, thời gian, danh sách sai.
- `serialize` / `deserialize` để lưu phiên dở dang.
- RNG có seed (lưu seed vào phiên để mở lại giữ nguyên thứ tự).

Câu hỏi được tham chiếu bằng `question.id` (uuid) cộng số thứ tự hiển thị `number`, **không** dùng chỉ số mảng. Như vậy sửa quiz không làm hỏng tiến độ đã lưu.

## 7. Hiển thị nội dung người dùng soạn

- Markdown luôn qua `rehype-sanitize` với schema cho phép thêm class của KaTeX/Shiki. Không bao giờ `dangerouslySetInnerHTML` với nội dung chưa lọc (SVG Mermaid qua DOMPurify trước). HTML thô (chỉ thẻ trong danh sách cho phép, 07 §2.3) cần `rehype-raw` + parse5: chunk riêng, chỉ tải khi bài có thẻ HTML; quiz không bao giờ tải.
- Id heading chỉ gắn ở trình đọc bài học (`<Markdown headingIds>`), dạng `h-<slug>` với slug lấy từ `listHeadings` của `src/formats/svlf.ts` (cùng nguồn với `toc` đã lưu). Tiền tố `h-` bắt buộc: id trần như `turnstile`, `root` thành biến cùng tên trên `window` (DOM clobbering). Mục lục dựng link bằng `headingId(slug)` của `src/lib/slug.ts`. Mô tả không gian, ghi chú link không có id heading.
- Ảnh `asset:ten-file.png` được thay bằng signed URL (lấy theo lô, cache tới gần hết hạn).
- Mục `html` hiển thị trong `<iframe sandbox="allow-scripts allow-popups allow-modals allow-forms">`, **không có `allow-same-origin`**: script trong trang không đọc được phiên Supabase hay `localStorage` của app. Trang cũ đọc `localStorage` / `sessionStorage` thì loader chèn trước một kho trong bộ nhớ (origin mờ ném SecurityError, làm chết cả script): trang chạy được, chỉ không lưu được giữa các lần mở.
- Cách nạp: `srcdoc` / `blob:` **thừa hưởng CSP của app** nên script inline (như `nmthck1`) bị chặn. Vì vậy iframe trỏ tới **origin riêng** `stvsandbox` (Worker `workers/sandbox`, D-31): trang loader có CSP riêng (script inline được, `connect-src 'none'`), nhận HTML qua `postMessage` có nonce rồi ghi vào iframe con sandbox. Chưa cấu hình `VITE_SANDBOX_ORIGIN` thì lùi về `srcdoc` kèm cảnh báo (rủi ro R-05).

## 8. Môi trường

| Môi trường | Supabase | Frontend | Dùng khi |
| --- | --- | --- | --- |
| dev | project **prod** (D-19), hoặc `supabase start` nếu máy có Docker | `npm run dev` | Phát triển. Thử dữ liệu trong một không gian `private` riêng để không lộ cho người học |
| CI | `supabase start` (Docker trên GitHub Actions) | `vite preview` | pgTAP, e2e |
| xem thử | project **prod** | `vite build --mode deploy` rồi `vite preview` trên máy dev | Xem đúng bản sắp deploy. Ghi ở đây là ghi vào dữ liệu thật |
| production | project **prod** | Worker `studyvault-web`, nhánh `main` | Người dùng thật |

Chỉ có một project Supabase (D-19), nên migration phải tương thích ngược với frontend đang chạy và được chạy lên prod (`npm run db -- migrate`) **trước** khi gộp PR cần nó.

Biến môi trường (`.env.local` khi phát triển, `.env.deploy.local` khi deploy):

| Biến | Ở đâu | Ghi chú |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | client | |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | client | Chỉ publishable/anon. **Không bao giờ** `service_role` |
| `VITE_TURNSTILE_SITE_KEY` | client | CAPTCHA cho phiên ẩn danh |
| `SUPABASE_SERVICE_ROLE_KEY` | Edge Function (secret) | Supabase tự cấp trong runtime của function |
| `ANTHROPIC_API_KEY` | Edge Function secret (Phase 7) | Không bao giờ xuống client |

## 9. Hiệu năng

- Bundle người học (trang chủ, không gian, quiz) mục tiêu < 250 KB gzip. Trình soạn, pdf.js, Mermaid, KaTeX font tải lười.
- Quiz 1000+ câu: lưới điều hướng ảo hoá (chỉ vẽ ô trong khung nhìn) nếu đo thấy chậm trên điện thoại tầm trung.
- Ảnh bài học: nén/resize ở client trước khi upload (giới hạn 2000px, WebP).
- Index: `spaces(slug)`, `items(space_id, sort_order)`, `questions(quiz_id, section_id, sort_order)`, `space_grants(user_id, space_id)`, GIN cho FTS (Phase 6, xem §9b).

## 9b. Tìm kiếm toàn site (P6-10, D-45)

Postgres full-text search, cấu hình `simple`, không dùng extension `unaccent`: hàm riêng `search_normalize(text)` (immutable, cùng thân với `progress_normalize_text` của 013: NFD, bỏ các dải dấu kết hợp liệt kê trong hàm, `đ → d`, gộp khoảng trắng theo tập của ICU, chữ thường ICU). Nhờ vậy "triet hoc" khớp "Triết học" và ngược lại, kết quả không phụ thuộc từ điển của cụm Postgres. Với chữ Việt / Latin nó cho cùng kết quả với `normalizeForSearch` của client, nhưng **không giống hệt** (client bỏ mọi `\p{M}` và dùng `\s` của JS, có U+FEFF): vì vậy client gửi chữ tìm **thô** (chỉ bỏ khoảng trắng hai đầu) để server chuẩn hoá đúng như lúc dựng index; `normalizeForSearch` chỉ dùng để kiểm độ dài trước khi gọi và tô sáng.

- **Index GIN theo biểu thức, không thêm cột** (`019_search`) cho các chữ ngắn: `spaces` = tiêu đề (trọng số A) + mô tả (C); `items` = tiêu đề (A) + `summary` / `group_label` (B); `questions` = đề (B) + chữ phương án `question_options_text(options)` (C), không bao giờ `answer` / `explanation_md`. Không dùng cột sinh: `select *` của danh sách không gian không phải chở tsvector, và ghi thẳng không phụ thuộc quyền gọi hàm của cột sinh. Đổi lại hai hàm trong biểu thức index phải cấp cho `anon` / `authenticated` / `service_role` (mọi role ghi bảng). `search_normalize` khai `cost 10000`, `question_options_text` `cost 1000`: với cost mặc định planner chọn quét tuần tự (gọi hàm trên mọi dòng) thay vì index.
- **Thân bài học: bảng phụ `lesson_search`** (`item_id` → `lessons` cascade, `body_text`, `tsv`, index GIN trên `tsv`), trigger `lessons_search_sync` (security definer, sau insert / update đổi `body_md`) tính **một lần lúc ghi**; RLS bật, không policy, không cấp cho `anon` / `authenticated` (chỉ `search_content` đọc), không là cột của `lessons` nên `get_lesson` / `select *` không chở tsvector. Lý do (review W6): index biểu thức trên thân bài dài bị planner bỏ qua (quét tuần tự, tách từ lại ~90 ms mỗi bài 46 000 ký tự) và xếp hạng phải tách từ lại mọi bài khớp — 200 bài × 46 000 ký tự mất 65 s, quá `statement_timeout` của anon (3 s) / authenticated (8 s). `body_text = search_lesson_text(body_md)` (NFC): CRLF → LF; dòng trong code fence giữ chữ nhưng thụt 4 dấu cách (dòng `# chú thích` trong fence không thành heading); khối `:::quiz` (D-46, JSON có đáp án / giải thích) bị bỏ hẳn — dạng tham chiếu một dòng, dạng viết thẳng tới `:::`, khối chưa đóng tới heading / `:::quiz` kế tiếp / hết bài (bỏ dư hơn trình đọc, không bao giờ lộ JSON); heading setext đổi thành ATX. `tsv = search_lesson_tsv(body_text)`: tsvector tối đa 1 MB mà thân bài hợp lệ (≤ 500 000 ký tự, chữ 4 byte toàn từ khác nhau) vẫn có thể vượt → bắt `program_limit_exceeded` và cắt đôi phần chữ tới khi vừa, không bao giờ làm hỏng lần lưu bài.
- **RPC `search_content(p_q, p_space_id, p_types, p_limit = 20, p_offset = 0)`** (stable, security definer): chữ tìm sau chuẩn hoá 2..200 ký tự, `p_limit` 1..50, `p_offset` 0..500, loại lạ → `invalid_input` (detail `q` / `limit` / `offset` / `types`). Cú pháp `websearch_to_tsquery` (cụm trong ngoặc kép, `-loại trừ`, `or`); từ cuối đứng riêng khớp tiền tố (đang gõ dở). Chỉ có vế loại trừ hoặc chỉ dấu câu → không có kết quả (không quét toàn bảng). Xếp theo `ts_rank_cd(..., 1)` (chia theo độ dài: tiêu đề ngắn thắng thân bài dài nhắc nhiều lần); bài học = hạng tiêu đề / tóm tắt + hạng `lesson_search.tsv` (cộng hai hạng, không ghép hai tsvector để khỏi vượt 1 MB). Trả `{ hits, total_estimate }`.
- **Luật phạm vi** (S1–S4, kể cả admin): chỉ không gian + mục đã xuất bản, không trong thùng rác (tìm kiếm là góc nhìn người học, nháp không lên); mục qua `can_view_item` — viết thẳng thành điều kiện `items.status = 'published' and deleted_at is null` trên không gian đã qua `can_view_space` (đúng nhánh người học của `can_view_item`; gọi hàm security definer ~4 ms mỗi mục khớp làm 200 bài khớp tốn 0,8 s); không gian qua `can_view_space`; không gian `listed = false` chỉ hiện với người sửa được, thành viên (`space_members`), hoặc người có quyền mở khoá còn hạn đúng `password_version` (người lạ có link vẫn mở được, nhưng tìm kiếm không làm lộ); câu hỏi khớp đề + phương án, đoạn trích chỉ từ đề.
- **Đoạn trích** tính cho các hit của trang trả về (subquery `offset 0` để mỗi hit chỉ gọi `search_excerpt` một lần): tìm theo từng khúc 4096 ký tự của chữ gốc NFC, mỗi khúc gấp bằng NFD + bỏ dấu kết hợp + chữ thường + `đ → d` (giữ độ dài với chữ Việt / Latin; khúc lệch độ dài thì bỏ qua), dừng ở khúc đầu tiên có chỗ khớp, rồi cắt chuỗi gốc cùng vị trí, bỏ Markdown, ≤ 200 ký tự, `…` ở hai đầu khi bị cắt. Bài học trích từ `lesson_search.body_text` (không có khối `:::quiz`); chỉ khớp tiêu đề / tóm tắt (thân bài không khớp) thì trích từ đầu bài, khỏi tìm cả bài. Bài học kèm heading ATX gần nhất phía trên (`heading`, chữ thô, bỏ qua dòng trong fence, không dính `\r`, kể cả heading setext) và `heading_n` (số heading cùng chữ đứng trước); client tính slug bằng `createSlugger` / `headingText` của `formats/svlf.ts` + `lib/slug.ts` để link tới `#h-<slug>`.
- **Client**: `src/api/search.ts` (zod, `useInfiniteQuery`, key `queryKeys.search(q, filters)`, reset khi đổi danh tính), trang `/search` (`src/features/search/`), nút + phím `/` trên header (`SearchButton`, nằm trong chunk chính, trang tải lười). Câu hỏi mở Kho đáp án `?view=bank&q=` (cả câu tìm nếu đề chứa nguyên cụm, không thì số câu). Câu của quiz chỉ thi không có trong kết quả (034, D-73) vì quiz đó không có kho.
- **Hiệu năng đo trên bộ test** (gọi bằng anon, trang 50 hit): 200 bài × 46 000 ký tự, câu phổ biến khớp mọi bài ~0,5 s (trước khi sửa 65 s), chữ hiếm ~25 ms; 30 bài × 20 000 ký tự ~0,2 s (pgTAP 019 kiểm < 2 s, seqscan bật). Quiz 1149 câu công khai: câu phổ biến 400 hit ~0,3 s, chữ 2 ký tự khớp tiền tố gần 900 câu (`la`) ~1,2 s — câu hỏi vẫn index theo biểu thức nên hạng phải tách từ lại đề của từng câu khớp. Nếu chậm khi dữ liệu lớn: chuyển câu hỏi sang bảng phụ như `lesson_search`, hoặc chỉ khớp tiền tố khi từ cuối ≥ 3 ký tự.

## 10. Thẻ OG cho link chia sẻ (P6-21, D-41)

SPA chỉ có một `index.html`, bot xem trước link không chạy JS nên không thấy tiêu đề không gian. Worker `studyvault-web` (`worker/src/index.ts`, D-64) chạy mã **trước** file tĩnh với `/s/*` (`runWorkerFirst`), lỗi bất ngờ thì trả trang như thường. Site Netlify dự phòng dùng cùng logic qua Edge Function `og` (`netlify/edge-functions/og.ts`):

```
bot (UA facebookexternalhit / Facebot / Zalo / Twitterbot / Slackbot / Discordbot /
     TelegramBot / LinkedInBot / WhatsApp / Applebot / SkypeUriPreview), chỉ GET
     (trừ trình duyệt trong app Zalo: UA có Zalo android/ · Zalo iOS/ · ZaloTheme/ · ZaloLanguage/)
  ├─ next()          ──► index.html (song song)
  ├─ POST rest/v1/rpc/space_access {p_slug}        ┐ cùng một AbortController 1500 ms,
  ├─ GET  rest/v1/site_settings (cache 5 phút)      │ publishable key làm apikey,
  └─ GET  rest/v1/items?space_id&slug&status=published (chỉ /s/:space/:item, sau space_access) ┘
  → giàu khi reason = ok + visibility = public + status = published; còn lại thẻ chung của site
  → thay <title>, meta description; thêm og:* + twitter:card summary_large_image trước </head>
người dùng / bot tìm kiếm / HEAD → trả undefined (phục vụ file tĩnh, không tốn lượt gọi API,
  kiểm trước cả khi đọc biến môi trường)
```

- Logic thuần ở `src/lib/og/core.ts` (không import gì; edge function import bằng đường dẫn tương đối có đuôi `.ts`). `netlify/` nằm ngoài `include` của `tsc -b` nhưng `og.ts` vẫn được kiểm kiểu và chạy thử qua `src/lib/og/edge.test.ts` (import nó, giả `Netlify.env`); Vitest kiểm `core.ts` với fetch giả, `tests/e2e/og.spec.ts` kiểm hợp đồng với Supabase local có seed.
- Dữ liệu từ API không qua zod (file không được import gì): kiểm dạng bằng tay (`parseSpaceAccess`, `parseItem`, `parseSiteSettings`); sai dạng coi như lỗi.
- Lỗi bất kỳ (mạng, quá giờ, HTTP ≠ 2xx, JSON sai dạng): trả nguyên trang, không thêm thẻ. `site_settings` lỗi thì dùng tên mặc định "StudyVault" (không cache giá trị mặc định). Mục không có / nháp, hoặc đoạn mục sai dạng (vd. `/s/triet-hoc/Giao_Trinh`): dùng thẻ của không gian. Lỗi ngoài dự kiến thoát khỏi hàm: `onError: 'bypass'` cho Netlify phục vụ trang như không có hàm.
- Cache `Map` trong bộ nhớ của isolate: kết quả tra cứu theo slug (`space` hoặc `space/item`) 5 phút, tối đa 500 mục (bỏ mục hết hạn rồi mục cũ nhất); cài đặt site 5 phút. Header `Cache-Control` của trang giữ nguyên; bỏ `Content-Length`, `ETag` vì thân đã đổi.
- `og:image`: bìa không gian (khu `public` của R2 qua Worker stvfiles) → `site_settings.og_image_path` → `/icons/og-default.png` (1200×630, kèm `og:image:width/height`). Ảnh mặc định giữ dưới 200 KB (WhatsApp bỏ ảnh quá ~300 KB; Vitest kiểm). `og:url`: thẻ giàu dựng lại từ slug chuẩn (chữ thường); thẻ chung dùng nguyên pathname của request.

## 11. PWA và quiz offline (P6-20, D-40)

**Service worker.** `vite-plugin-pwa` (`generateSW`, `registerType: 'prompt'`, `injectRegister: null`) cấu hình trong `vite.config.ts`. `src/components/PwaUpdater.tsx` (một dòng trong `AppLayout`) import lười `virtual:pwa-register` khi `import.meta.env.PROD`, nên `index.html` không có script chèn thêm và CSP giữ nguyên. Manifest `manifest.webmanifest` (`lang: vi`, `display: standalone`, màu `--accent` / `--bg`); icon 192 / 512 / maskable 512 / apple-touch 180 sinh từ `public/icons/icon.svg` bằng `node scripts/gen-icons.mjs` (Chromium của Playwright), PNG được commit. Plugin `pwaHeadTags` thêm `theme-color` và `apple-touch-icon` vào head.

```
precache  index.html, theme-init.js, favicon, icon, font .woff2
          + chunk vào và import tĩnh của nó (pwaPrecacheSelection, tính lúc generateBundle)
          + đồ thị module từ src/features/quiz/QuizPage.tsx (tĩnh + lazy, chỉ đi qua code app):
            QuizPage, Markdown, KaTeX, svlf… trừ Mermaid / Shiki / pdf.js
          + chunk đăng ký SW (workbox-window)                       ≈ 70 file, ~2 MB
runtime   /assets/* cùng origin → CacheFirst "sv-assets" (150 mục, 60 ngày, bỏ text/html)
navigate  → /index.html đã precache, trừ /help/*.webp và đường dẫn có đuôi file
khác      URL khác origin (stvapi, stvfiles, stvsandbox, Turnstile): SW không đụng tới
```

Bản mới: SW mới chờ (`waiting`) → thẻ "Có bản mới · Tải lại" (ẩn khi URL có `view=play`, tức đang làm bài); bấm thì `updateSW(true)` (skipWaiting + tải lại). SW mới nắm quyền trang (tab khác bấm "Tải lại", hoặc lỗi chunk gửi `SKIP_WAITING`) → `onNeedReload` của `PwaUpdater`: không làm bài thì tải lại ngay, đang làm bài thì không tải lại mà chờ rời màn play rồi hiện thẻ để người học tự bấm. Tab mở lâu tự hỏi `/sw.js` mỗi giờ. `netlify.toml` đặt `no-cache` cho `/sw.js`, `/registerSW.js`, `/manifest.webmanifest`. Lỗi tải chunk lazy (Netlify deploy nguyên khối xoá chunk cũ) → `src/lib/offline/chunkReload.ts` (gắn trong `main.tsx`, nghe `vite:preloadError` + `unhandledrejection`) kích SW đang chờ (đợi worker đang cài tới `installed`, tối đa 5 giây) rồi tải lại một lần (dấu trong `sessionStorage`, 60 giây; mất mạng thì không tải lại).

**Quiz offline.** Dữ liệu người dùng không bao giờ nằm trong cache của SW, chỉ trong IndexedDB:

```
src/lib/offline/store.ts      OfflineStore (idb / memoryStore cho test / noop khi không có IndexedDB)
src/lib/offline/quizCache.ts  DB "studyvault": quizzes `${uid|guest}:${itemId}` → {quiz, slug, tiêu đề,
                              space_access, cachedAt, quizUpdatedAt}; access `${uid|guest}:${slug}` →
                              {space_access, slug mục → item + usedAt}; LRU 20 / 30 ngày mỗi danh tính
src/api/offline.ts            offlineIdentity(), đọc / xoá, useOfflineAccess, useOfflineItem,
                              useOfflineLibrary, usePurgeOfflineSpaceWhenDenied, useOfflineSignOutPurge
src/api/quizzes.ts            useQuiz(itemId, offline?) → getQuizWithOfflineCopy
```

- Danh tính = uid của phiên (tài khoản hoặc phiên ẩn danh đã mở khoá), không có phiên = `guest`. Mất mạng mà access token đã hết hạn thì `getSession()` thử làm mới token với backoff tới ~25-30 giây rồi mới trả: `navigator.onLine` false → không gọi `getSession()`, dùng thẳng uid của phiên đang lưu trong `localStorage` (`storageKey` của client); online thì chờ `getSession()` tối đa 1,5 giây rồi cũng lui về uid đó. `getQuizWithOfflineCopy` khi `navigator.onLine` false không gọi `get_quiz` (supabase-js cũng sẽ chờ làm mới token), đọc thẳng bản lưu.
- Ghi: `ItemPage` truyền `offline` (slug không gian / mục, tiêu đề, `space_access` lúc mở) cho `QuizPage`; mỗi lần `get_quiz` thành công ghi bản lưu (bỏ qua nếu phiên đổi giữa lúc tải). Trang soạn quiz và wizard không truyền nên không ghi / đọc.
- Đọc: chỉ khi lỗi mạng (hoặc `navigator.onLine` false) và query chưa có dữ liệu. `useQuiz` có `offline` chạy với `networkMode: 'always'` (bật lại `refetchOnReconnect`, vì `'always'` làm mặc định thành false), `structuralSharing: false`; quiz đọc ra qua `quizSchema` (zod), được đánh dấu (`src/lib/offline/copies.ts`) để `QuizPage` hiện "Đang dùng bản đã lưu lúc …". Đang hiện bản lưu thì `staleTime` = 0 và `refetchInterval` 30 giây (server chết mà trình duyệt vẫn báo online thì không có sự kiện `online`); về bản online thì lại 60 giây, thôi hỏi lại.
- `SpaceGate`: `space_access` không tới được server → component con `OfflineAccessLoader` (chỉ gắn khi mất mạng) đọc `space_access` đã lưu (chỉ bản `ok`, qua zod) và báo lên; không có → "Không kết nối được máy chủ". Bản lưu còn được dùng trong lúc query chạy lại sau khi có mạng, và `GateScreen` luôn ở cùng một chỗ trong cây nên có mạng lại React không dựng lại trang. Trang không gian (`SpaceHome`): danh sách mục không tới được → liệt kê quiz đã lưu của không gian đó. `ItemPage`: danh sách mục không tới được → `OfflineItemLoader` tra slug mục → item đã lưu; quiz online và quiz đã lưu cùng render qua `QuizItem` (cây giống hệt nhau).
- "Không tới được server" (`isUnreachable`): query chưa có dữ liệu và (tạm dừng, lỗi mạng, hoặc đang chạy trong lúc `navigator.onLine` false). Vế cuối cần vì onlineManager của TanStack v5 không đọc `navigator.onLine` lúc tải trang nên query vẫn chạy, và postgrest-js 2.x tự thử lại GET lỗi mạng 3 lần (1 s, 2 s, 4 s) trước khi TanStack thử thêm: không có vế này, tải lại trang lúc mất mạng chờ ~15 s mới thấy bản lưu. Server sập mà trình duyệt vẫn báo online thì vẫn phải chờ chừng đó.
- Trình duyệt báo offline (`useBrowserOffline`) và danh tính có bản lưu: `PwaUpdater` hiện nút "Đang offline · n quiz đã lưu" (ẩn khi đang làm bài và ở trang mục `/s/:space/:item`, nơi quiz đã lưu mở sẵn kèm băng "đang dùng bản đã lưu" và nút nổi sẽ che thanh "Bắt đầu" dính đáy; ẩn trong lúc hộp của nó mở) mở hộp liệt kê theo không gian (`useOfflineLibrary` → `QuizCache.listSpaces`). Cần cho bản cài (không có thanh địa chỉ) và trang chủ (danh sách không gian cần mạng).
- Xoá: `get_quiz` trả `not_found` / `forbidden` / `need_password`… → xoá quiz đó; `space_access` online ≠ `ok` → xoá cả không gian; `SIGNED_OUT` hoặc `SIGNED_IN` bằng uid khác → xoá mọi bản của danh tính cũ. `AuthProvider` reset `queryKeys.quizzes.all` và `queryKeys.offline.all` khi danh tính đổi.
- Quiz chỉ thi (D-74): bản lưu chỉ là bản `setup`, không có đề, nên mất mạng thì mở được màn Thiết lập nhưng không bắt đầu được. Bản `questions` do frontend cũ lưu bị xoá mỗi lần mở app (`purgeSavedExamPapers`). Đề của bài đang làm giữ riêng ở `localStorage` `sv:quiz:<id>:paper` tới khi có điểm; lần bấm Bắt đầu chưa có phản hồi ở `sv:quiz:<id>:start` (tối đa 12 giờ).
- Tiến độ: outbox `sv:progress-outbox:v1:<uid>` của tài khoản gửi lại khi có sự kiện `online` (trang quiz đang mở, `useAccountProgressStore`). Tải lại trang lúc offline thì hồ sơ chưa tải được nên trình làm bài chạy như khách.
- Ngoài phạm vi: bài học, PDF, HTML; trang chủ khi offline vẫn chờ mạng (lối vào là nút "Quiz đã lưu").
