# Roadmap

Kế hoạch thực hiện dựa trên [baseline](../baseline/00-index.md). Mỗi phase có file riêng, gồm mục tiêu, task `P{n}-{nn}`, tiêu chí xong (Definition of Done) và sản phẩm bàn giao.

## 1. Các phase

| Phase | Tên | Kết quả nhìn thấy được | Phụ thuộc | Cỡ |
| --- | --- | --- | --- | --- |
| [0](phase-0-setup.md) | Khởi tạo | Repo, CI, một project Supabase + `supabase/README.md`, Netlify deploy trang "Hello" | — | S |
| [1](phase-1-foundation.md) | Nền tảng | Đăng nhập, admin, không gian + mục `link`, **phân quyền 4 mức + mở khoá mật khẩu** có test | 0 | L |
| [2](phase-2-quiz.md) | Quiz | Trình làm quiz ngang `trietgk1`, soạn câu hỏi, nhập `QUIZ_DATA` cũ | 1 | L |
| [3](phase-3-ai-import.md) | Nhập bằng AI | Wizard prompt → dán → kiểm tra → xem trước → lưu; prompt sửa lỗi | 2 | M |
| [4](phase-4-lessons-pdf.md) | Bài học, PDF, HTML | Soạn/đọc bài học Markdown, xem PDF, nhúng trang HTML cũ | 1 (song song được với 2–3) | L |
| — | **🚀 MVP release** | Chuyển `trietgk1` + `nmthck1` sang, chia sẻ cho bạn học | 0–4 | |
| [5](phase-5-progress.md) | Tiến độ học | Lượt làm bài, câu sai, `/me` đồng bộ mọi thiết bị | MVP | M |
| [6](phase-6-polish.md) | Hoàn thiện | PWA, tìm kiếm, nhật ký, editor, `restricted`, chế độ trang A4, OG | MVP | L |
| [7](phase-7-agent-onboarding.md) | Onboarding your agent | Trang `/admin/agent` dựng prompt cho AI của người dùng (mọi nhà cung cấp): quiz, bài học, đáp án đề PDF, file PDF (D-54, thay kế hoạch Claude API) | 3 | M |

Cỡ: S ≈ vài buổi · M ≈ 1–2 tuần · L ≈ 2–4 tuần, tính cho một người làm bán thời gian. Chỉ để so sánh tương đối.

```
Phase 0 ─► Phase 1 ─┬─► Phase 2 ─► Phase 3 ─┐
                    └─► Phase 4 ────────────┴─► MVP ─► Phase 5 ─► Phase 6
                                                          Phase 3 ─► Phase 7 (onboarding)
```

## 2. Mốc

| Mốc | Điều kiện | Kiểm bằng |
| --- | --- | --- |
| M0 · Có nhà | Phase 0 xong: `main` tự deploy, CI xanh | Mở URL Netlify thấy trang khung |
| M1 · Khoá chắc | Phase 1 xong: pgTAP ma trận quyền xanh | `npm run test:db` |
| M2 · Thay được `trietgk1` | Phase 2 xong: 1149 câu nhập vào, đủ L1–L26 | Danh sách đối chiếu [14](../baseline/14-legacy-reference.md) |
| M3 · Không viết JSON tay nữa | Phase 3 xong: tạo một quiz mới từ PDF chỉ bằng wizard | Kịch bản UC-03 |
| M4 · MVP | Phase 4 xong + [checklist bảo mật](../baseline/10-security-and-privacy.md#5-checklist-trước-khi-lên-production) | Chia sẻ link cho bạn học thật |
| M5 · Học mọi nơi | Phase 5 xong | Làm bài trên điện thoại, xem câu sai trên máy tính |

## 3. Nguyên tắc thực hiện

1. **Phân quyền trước, tính năng sau.** Phase 1 không đóng khi pgTAP chưa phủ hết ma trận ở [04](../baseline/04-access-control.md). Mọi bảng thêm ở phase sau phải đi kèm test quyền.
2. **Lát cắt dọc.** Mỗi task giao được từ SQL tới giao diện, có thể demo, thay vì làm xong cả backend rồi mới làm frontend.
3. **Dữ liệu thật sớm.** Từ Phase 2 dùng ngay 1149 câu của `trietgk1` để thử hiệu năng và giao diện.
4. **Deploy liên tục.** Mỗi PR có Deploy Preview (trỏ chính prod, D-19). `main` luôn deploy được. Migration chạy lên prod bằng `npm run db -- migrate` trước khi gộp (D-17, D-27).
5. **Tài liệu đi cùng code.** Task xong thì tích ở file phase. Đổi quyết định thì thêm dòng `D-xx`.

## 4. Theo dõi

- Mỗi file phase có bảng task với cột **Trạng thái**: `☐` chưa làm · `◐` đang làm · `☑` xong · `—` bỏ (ghi lý do).
- Lỗi / ý tưởng phát sinh ngoài phạm vi phase → [backlog.md](backlog.md).
- Rủi ro → [risks.md](risks.md).
- Có thể chuyển task sang GitHub Issues / Projects khi repo lên GitHub. Lúc đó file phase giữ vai trò đặc tả, issue giữ trạng thái.

## 5. File khác trong thư mục này

| File | Nội dung |
| --- | --- |
| [testing-strategy.md](testing-strategy.md) | Kim tự tháp test, pgTAP cho RLS, Vitest, Playwright, kiểm tay |
| [deployment-and-ops.md](deployment-and-ops.md) | Netlify, Supabase (một project), quy trình migration (`npm run db`), CI, sao lưu, giữ project không bị dừng |
| [reinstall-playbook.md](reinstall-playbook.md) | Cài lại hoặc chuyển backend sang máy khác, kèm dữ liệu từ bản sao lưu R2 |
| [legacy-migration.md](legacy-migration.md) | Kế hoạch chuyển `trietgk1`, `nmthck1` và các trang cũ |
| [backlog.md](backlog.md) | Ý tưởng chưa xếp lịch |
| [risks.md](risks.md) | Rủi ro và phương án |
