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
 Netlify: phục vụ dist/ + _redirects (SPA) + header bảo mật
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
| Deploy | Netlify (build `npm run build`, publish `dist`) | Deploy preview cho mỗi PR |

Phiên bản cụ thể sẽ chốt khi khởi tạo repo (Phase 0) và ghi vào `package.json`.

## 3. Cấu trúc thư mục dự kiến

```
StudyVault/
├─ CLAUDE.md                 luật cho Claude Code khi làm repo này
├─ README.md
├─ netlify.toml              build, header bảo mật, redirect SPA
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
| preview | project **prod** | Netlify Deploy Preview của PR | Xem thử giao diện trước khi gộp. Ghi ở đây là ghi vào dữ liệu thật |
| production | project **prod** | Netlify site chính, nhánh `main` | Người dùng thật |

Chỉ có một project Supabase (D-19), nên migration phải tương thích ngược với frontend đang chạy và được chạy lên prod (`npm run db -- migrate`) **trước** khi gộp PR cần nó.

Biến môi trường (Netlify + `.env.local`):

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
- Index: `spaces(slug)`, `items(space_id, sort_order)`, `questions(quiz_id, section_id, sort_order)`, `space_grants(user_id, space_id)`, GIN cho FTS (Phase 6).

## 10. Thẻ OG cho link chia sẻ (P6-21, D-41)

SPA chỉ có một `index.html`, bot xem trước link không chạy JS nên không thấy tiêu đề không gian. Netlify Edge Function `og` (`netlify/edge-functions/og.ts`; đường dẫn `/s/*` và `onError: 'bypass'` khai báo trong `export const config` của file, không khai báo trong `netlify.toml`) chạy **trước** luật SPA:

```
bot (UA facebookexternalhit / Facebot / Zalo / Twitterbot / Slackbot / Discordbot /
     TelegramBot / LinkedInBot / WhatsApp / Applebot / SkypeUriPreview), chỉ GET
     (trừ trình duyệt trong app Zalo: UA có Zalo android/ · Zalo iOS/ · ZaloTheme/ · ZaloLanguage/)
  ├─ context.next()  ──► index.html (song song)
  ├─ POST rest/v1/rpc/space_access {p_slug}        ┐ cùng một AbortController 1500 ms,
  ├─ GET  rest/v1/site_settings (cache 5 phút)      │ publishable key làm apikey,
  └─ GET  rest/v1/items?space_id&slug&status=published (chỉ /s/:space/:item, sau space_access) ┘
  → giàu khi reason = ok + visibility = public + status = published; còn lại thẻ chung của site
  → thay <title>, meta description; thêm og:* + twitter:card summary_large_image trước </head>
người dùng / bot tìm kiếm / HEAD → trả undefined (Netlify đi tiếp, không tốn lượt gọi API,
  kiểm trước cả khi đọc biến môi trường)
```

- Logic thuần ở `src/lib/og/core.ts` (không import gì; edge function import bằng đường dẫn tương đối có đuôi `.ts`). `netlify/` nằm ngoài `include` của `tsc -b` nhưng `og.ts` vẫn được kiểm kiểu và chạy thử qua `src/lib/og/edge.test.ts` (import nó, giả `Netlify.env`); Vitest kiểm `core.ts` với fetch giả, `tests/e2e/og.spec.ts` kiểm hợp đồng với Supabase local có seed.
- Dữ liệu từ API không qua zod (file không được import gì): kiểm dạng bằng tay (`parseSpaceAccess`, `parseItem`, `parseSiteSettings`); sai dạng coi như lỗi.
- Lỗi bất kỳ (mạng, quá giờ, HTTP ≠ 2xx, JSON sai dạng): trả nguyên trang, không thêm thẻ. `site_settings` lỗi thì dùng tên mặc định "StudyVault" (không cache giá trị mặc định). Mục không có / nháp, hoặc đoạn mục sai dạng (vd. `/s/triet-hoc/Giao_Trinh`): dùng thẻ của không gian. Lỗi ngoài dự kiến thoát khỏi hàm: `onError: 'bypass'` cho Netlify phục vụ trang như không có hàm.
- Cache `Map` trong bộ nhớ của isolate: kết quả tra cứu theo slug (`space` hoặc `space/item`) 5 phút, tối đa 500 mục (bỏ mục hết hạn rồi mục cũ nhất); cài đặt site 5 phút. Header `Cache-Control` của trang giữ nguyên; bỏ `Content-Length`, `ETag` vì thân đã đổi.
- `og:image`: bìa không gian (khu `public` của R2 qua Worker stvfiles) → `site_settings.og_image_path` → `/icons/og-default.png` (1200×630, kèm `og:image:width/height`). Ảnh mặc định giữ dưới 200 KB (WhatsApp bỏ ảnh quá ~300 KB; Vitest kiểm). `og:url`: thẻ giàu dựng lại từ slug chuẩn (chữ thường); thẻ chung dùng nguyên pathname của request.
