# Chuyển nội dung cũ sang StudyVault

Nguồn: `D:\daongochuy2516.github.io` (repo GitHub Pages). Phân tích chi tiết ở [14-legacy-reference.md](../baseline/14-legacy-reference.md).

## Bước 1 · `trietgk1` → quiz (Phase 2)

1. Tạo không gian `triet-gk1`, tiêu đề "Triết học Mác – Lênin · Giữa kỳ 1", mức truy cập theo ý chủ dự án (đề xuất `password` hoặc `public` như hiện nay).
2. Tạo mục quiz `ngan-hang-cau-hoi`.
3. Tab Nhập → chọn file `trietgk1-assets/data.js` → kiểm tra: 3 phần, 1149 câu, 48 câu khoá thứ tự → lưu (chế độ `replace_all`).
4. Cài đặt quiz: chế độ luyện tập + thi thử, số câu mặc định 40, thời gian mặc định "không giới hạn" (như cũ).
5. Đối chiếu L1–L26, so ngẫu nhiên 30 câu với bản cũ (đề, phương án, đáp án).
6. (Tuỳ) dùng mẫu `quiz-solve` hoặc nhờ Claude viết **giải thích** cho từng câu theo lô, nhập lại bằng prompt sửa lỗi kiểu "chỉ thêm explanation", giữ nguyên `key` + `n`.

Lưu ý: tiến độ cũ của người học nằm trong localStorage của origin `daongochuy2516.github.io`, **không chuyển được** sang origin mới. Thông báo trước cho bạn học.

## Bước 2 · `nmthck1` → mục HTML (Phase 4, nhanh)

1. Tạo không gian `nmth-ck1` "Nhập môn tin học · Cuối kỳ 1".
2. Thêm mục `html` "Giải 3 đề thi mẫu (bản gốc)", upload `nmthck1/index.html` (~2.9 MB).
3. Kiểm: trang chạy, tìm kiếm / phóng to / theme hoạt động trong iframe. Ghi chú tay không lưu giữa các lần mở: ghi điều này ở `summary`.

## Bước 3 · `nmthck1` → bài học SVLF (Phase 4, đúng hướng)

1. Dùng mẫu `lesson-solve-exam` với đề gốc, **hoặc** đưa thẳng `index.html` cho Claude kèm yêu cầu "chuyển nội dung sang SVLF v1, giữ nguyên lời giải, lưu đồ chuyển sang Mermaid, code giữ nguyên".
2. Chia thành 4 bài học: "Cách đọc & công thức", "Đề 1", "Đề 2", "Đề 3" (bài dài quá thì Claude dễ cắt). Nhóm `group_label` = "Giải đề mẫu".
3. Ảnh base64 trong file cũ: lưu ra `.png`, upload làm asset.
4. So từng câu với bản gốc. Xong thì đặt mục HTML bản gốc thành nháp (hoặc giữ làm "bản in").

## Bước 4 · Trang tương tác khác (Phase 4)

| Trang | Hướng |
| --- | --- |
| `chuong2.html` (Luyện tập nhị phân) | Mục `html` trong không gian "Nhập môn tin học" |
| `c2e.html` (Phòng Lab Nhị Phân) | Mục `html` cùng không gian |
| `bubblesort.html` | Mục `html` (minh hoạ thuật toán) |
| `kernel-input-mode.html`, `pj1_bom.html` | Hỏi chủ dự án có cần không |

Trang nào gọi file ngoài (`<script src="...">` tương đối) phải gộp thành một file tự chứa trước khi upload.

## Bước 5 · Trang cũ trên GitHub Pages (sau MVP, Q-08)

- Giữ nguyên trang cũ (link đã gửi đi vẫn chạy).
- Thêm banner nhỏ đầu trang: "Bản mới, có tài khoản và đồng bộ tiến độ: StudyVault →" trỏ tới không gian tương ứng.
- Không xoá trang cũ ít nhất tới hết học kỳ.
