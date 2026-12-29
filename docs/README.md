# Tài liệu StudyVault

```
docs/
└─ project/
   ├─ baseline/   sản phẩm cần làm và cách làm về mặt kỹ thuật (chốt trước khi code)
   ├─ plan/       kế hoạch thực hiện: roadmap, từng phase, test, vận hành, rủi ro
   └─ examexmode/ Thi thật (chống gian lận) và đồng bộ bài làm qua WebSocket: plan tạm gác, làm sau
```

| Bắt đầu từ | Để |
| --- | --- |
| [baseline/00-index.md](project/baseline/00-index.md) | Hiểu sản phẩm và thiết kế |
| [baseline/13-open-questions.md](project/baseline/13-open-questions.md) | Xem các câu hỏi đang chờ chủ dự án trả lời |
| [plan/00-roadmap.md](project/plan/00-roadmap.md) | Biết đang ở phase nào, làm gì tiếp |

Mã nguồn nằm trong hai submodule: [`frontend/`](https://github.com/daongochuy2516/StudyVault-frontend) (SPA React, Cloudflare Workers) và [`backend/`](https://github.com/daongochuy2516/StudyVault-backend) (Supabase, migration, pgTAP, Worker). Trong tài liệu, đường dẫn `src/…`, `public/…`, `tests/e2e/…`, `netlify.toml` tính từ `frontend/`; `supabase/…`, `workers/…`, `scripts/db.mjs` tính từ `backend/`.
