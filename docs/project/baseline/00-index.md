# Baseline: mục lục

Baseline là bản mô tả **sản phẩm cần làm và cách làm về mặt kỹ thuật**, chốt trước khi viết code. Kế hoạch thực hiện từng giai đoạn nằm ở [`../plan/`](../plan/00-roadmap.md).

| File | Nội dung | Đọc khi |
| --- | --- | --- |
| [01-vision-and-scope.md](01-vision-and-scope.md) | Mục tiêu, không phải mục tiêu, phạm vi MVP, ràng buộc, thuật ngữ | Đầu tiên |
| [02-users-and-use-cases.md](02-users-and-use-cases.md) | Vai trò, persona, tình huống `UC-xx`, hành trình chính | Thiết kế luồng |
| [03-features.md](03-features.md) | Danh sách tính năng `F-xx`, ưu tiên, phase | Lập kế hoạch, review phạm vi |
| [04-access-control.md](04-access-control.md) | Mức truy cập, mở khoá bằng mật khẩu, ma trận quyền, Storage | Trước khi đụng SQL / RLS |
| [05-architecture.md](05-architecture.md) | Stack, cấu trúc thư mục, luồng dữ liệu, engine quiz, môi trường | Khởi tạo repo |
| [06-data-model.md](06-data-model.md) | Bảng, cột, ràng buộc, RPC, quy ước migration | Viết migration |
| [07-content-formats.md](07-content-formats.md) | SVQF (quiz JSON), SVLF (bài học Markdown), chuyển dữ liệu cũ | Làm nhập liệu, prompt |
| [08-ai-import-assistant.md](08-ai-import-assistant.md) | Trợ lý nhập liệu AI: wizard, mẫu prompt, prompt sửa lỗi | Phase 3 |
| [09-ui-ux.md](09-ui-ux.md) | Nguyên tắc, route, màn hình, thành phần, theme, trợ năng | Làm giao diện |
| [10-security-and-privacy.md](10-security-and-privacy.md) | Mô hình đe doạ, CSP, bí mật, dữ liệu cá nhân, checklist lên prod | Trước khi release |
| [11-conventions.md](11-conventions.md) | Lệnh, luật không được phá, phong cách, git | Mỗi ngày |
| [12-decisions.md](12-decisions.md) | Nhật ký quyết định `D-xx` | Khi định đổi hướng |
| [13-open-questions.md](13-open-questions.md) | Câu hỏi `Q-xx` chờ chủ dự án trả lời | Trước mỗi phase |
| [14-legacy-reference.md](14-legacy-reference.md) | Phân tích `trietgk1`, `nmthck1`: danh sách đối chiếu tính năng | Phase 2, 4 |

## Mã tham chiếu

| Tiền tố | Ở đâu | Ví dụ |
| --- | --- | --- |
| `G-` / `G1` | Mục tiêu (01) | G3: phân quyền chặn ở DB |
| `UC-` | Tình huống sử dụng (02) | UC-21: mở không gian có mật khẩu |
| `F-` | Tính năng (03) | F-64: kiểm tra SVQF bằng zod |
| `D-` | Quyết định (12) | D-06: mật khẩu qua phiên ẩn danh |
| `Q-` | Câu hỏi mở (13) | Q-02: thành viên có bỏ qua mật khẩu? |
| `L` / `N` | Tính năng trang cũ (14) | L8: không trộn đáp án câu có `k` |
| `P{phase}-{nn}` | Task trong kế hoạch | P1-07: hàm `can_view_space` |
| `R-` | Rủi ro ([plan/risks.md](../plan/risks.md)) | R-05: CSP chặn trang HTML cũ |

## Sửa baseline

Baseline là tài liệu sống. Sửa khi quyết định thay đổi, nhưng:
- Đổi phạm vi (thêm/bớt tính năng M) → cập nhật 03 + roadmap.
- Đổi kiến trúc → thêm dòng `D-xx` mới, không xoá dòng cũ.
- Đổi định dạng SVQF/SVLF → tăng `version` (07) và sửa mẫu prompt (08).
