# Phase 8 · Thi thật (chống gian lận mạnh) và đồng bộ bài làm qua WebSocket

> **Trạng thái: TẠM GÁC (2026-12-29), chủ dự án để làm sau; 9 câu ở mục 1 chưa chốt.** Chưa viết mã, chưa có migration. Duyệt xong mới ghi quyết định D-76, D-77 vào [12-decisions.md](../baseline/12-decisions.md) và thêm phase vào [roadmap](../plan/00-roadmap.md).

**Mục tiêu:** người soạn bật được "Thi thật" cho một quiz. Thí sinh thi trên máy tính, toàn màn hình, chuột thật bị khoá và thay bằng chuột ảo, phím hệ thống bị khoá. Thoát ra là bị cộng điểm vi phạm; đủ ngưỡng thì tự nộp hoặc huỷ bài. Mỗi tài khoản có số lượt thi giới hạn, giám khảo cấp lại được. Bài làm của cả thi thật lẫn thi thử được đồng bộ liên tục qua WebSocket.

## 1. Cần chủ dự án chốt

Trả lời "duyệt hết theo đề xuất" là đủ, hoặc ghi số câu muốn đổi.

| # | Câu hỏi | Đề xuất | Phương án khác |
| --- | --- | --- | --- |
| 1 | Giữ Esc một lần làm mất **cả** toàn màn hình lẫn khoá chuột. Tính mấy điểm? | **+1 cho mỗi lần thoát ra**, nhật ký ghi đủ các lý do | +2 (mỗi thứ một điểm): ngưỡng 3 thì hai lần lỡ tay là hết bài |
| 2 | Thoát ra rồi ở luôn ngoài đó thì sao? | Đồng hồ thi vẫn chạy, **cứ đủ 15 giây ở ngoài +1**. Với ngưỡng 3, ở ngoài 30 giây là hết bài | Khoảng dài hơn (30 hoặc 60 giây), hoặc chỉ +1 lúc thoát |
| 3 | Tải lại trang, trình duyệt sập, đổi máy? | Vào lại **đúng lượt đó**, câu đã lưu còn nguyên, **+1**. Nếu đã thoát ra rồi mới đóng trang thì cả quãng vắng tính như câu 2, để tắt trình duyệt đi tra bài không rẻ hơn ngồi ở ngoài | Mất lượt, chờ giám khảo cấp lại |
| 4 | Ai là giám khảo? | **Ai sửa được quiz** (chủ không gian, đồng soạn, admin): xem tên, điểm, vi phạm của thí sinh và cấp lại lượt. Hiện chỉ admin xem được từng người; email vẫn chỉ admin thấy | Chỉ admin |
| 5 | Bài bị huỷ? | Tốn lượt, thí sinh thấy "Bài bị huỷ" không kèm điểm; giám khảo vẫn thấy bài và **khôi phục được** nếu huỷ oan | Huỷ hẳn, không khôi phục |
| 6 | Trình duyệt nào? | **Chrome và Edge trên máy tính.** Firefox, Safari bị từ chối, có lời giải thích | Cho cả Firefox, Safari bản mới; phải làm và thử thêm một nhánh khoá phím khác |
| 7 | Máy có hai màn hình? (mở sẵn tài liệu ở màn hình kia, liếc sang mà không cần thoát ra) | **Không cho bắt đầu** tới khi rút hoặc tắt màn hình phụ; cắm thêm giữa bài tính như thoát ra | Vẫn cho thi, chỉ ghi nhật ký |
| 8 | Để đáp án đi thật qua WebSocket cần thêm **một dịch vụ nhỏ chạy thường trực trên VPS** và sửa cổng vào API. Lúc bật, cả trang mất kết nối vài giây. Đồng ý? | **Đồng ý**, bật vào giờ vắng. Dịch vụ chỉ chuyển tiếp, không giữ dữ liệu hay khoá bí mật; nó hỏng thì trang tự chuyển sang HTTPS | Không thêm gì: lưu qua HTTPS như hiện nay nhưng dày hơn, WebSocket chỉ báo trạng thái |
| 9 | Đề PDF? | Làm ở **đợt cuối** của phase; trước đó quiz đề PDF chưa bật được Thi thật | Làm cùng lúc, đợt đầu dài hơn |

**Đã chọn sẵn, nói lại nếu muốn khác:**

- Mặc định khi bật: 1 lượt, ngưỡng 3 vi phạm, đủ ngưỡng thì tự nộp, mọi thí sinh làm tất cả câu. Giám khảo đổi được cả bốn.
- Lượt thi bị trừ lúc bấm Bắt đầu, không phải lúc nộp.
- Bật Thi thật là bắt buộc có tài khoản, có giờ cố định và tắt luyện tập.
- Bàn phím chỉ để gõ chữ vào ô trả lời. Chọn đáp án và bấm nút phải bằng chuột ảo.
- Nộp xong thấy điểm ngay; đề và đáp án chỉ xem lại được khi giám khảo công bố. Nếu không, người có 2 lượt sẽ mở lại đề giữa hai lần để tra.
- Mất mạng không cộng điểm. Sao chép, dán, chuột phải, in chỉ bị chặn, không cộng điểm.
- Thí sinh không tự xoá được bài thi thật bằng nút "Xoá dữ liệu của tôi"; bài chỉ mất khi xoá tài khoản hoặc xoá hẳn quiz.

## 2. Chống được gì, không chống được gì

Trang web không có quyền như phần mềm thi cài vào máy (Safe Exam Browser). Tính năng này răn đe và để lại bằng chứng, không chứng minh được thí sinh trung thực.

| Tình huống | Kết quả |
| --- | --- |
| Alt+Tab, phím Windows, Win+Tab, Ctrl+T / W / N (Windows, Chrome / Edge) | Chặn được, theo mã nguồn Chromium; chưa thử trên máy thật, kiểm ở P8-01 |
| Giữ Esc 1,5 giây | Thoát được (luật của trình duyệt), +1. **Bấm Esc ngắn không thoát và không bị tính** |
| Ctrl+Alt+Del; nhiều khả năng cả Win+L | Không chặn được, nhưng mất tiêu điểm nên +1 |
| macOS: Cmd+Tab, Spotlight, chụp màn hình | Chrome trên macOS không khoá được phím hệ thống. Rời cửa sổ thì +1, chụp màn hình thì không biết |
| Phím PrintScreen, điện thoại chụp màn hình, người ngồi cạnh, máy thứ hai | Không chặn, không phát hiện được |
| Tiện ích trình duyệt, cửa sổ AI đè lên mà không lấy tiêu điểm, máy ảo | Không phát hiện chắc chắn được |
| Người biết lập trình gọi thẳng API | Giấu được vi phạm. Server vẫn giữ được: số lượt, giờ thi, bộ câu hỏi, đáp án, và cho giám khảo thấy khoảng mất liên lạc |
| Màn hình thứ hai của cùng máy | Phát hiện được trên Chrome / Edge, xử lý theo câu 7. Màn hình nhân bản (duplicate) có thể không nhận ra |
| Touchpad laptop | Trình duyệt báo y như chuột nên không phân biệt được: vẫn vào thi được |

Mất mạng **không** cộng điểm: đường VPS ra Cloudflare đang chập chờn, tính vào là oan. Khoảng mất liên lạc được ghi cho giám khảo xem.

## 3. Thí sinh thấy gì

1. **Màn chuẩn bị.** Điện thoại, máy tính bảng, Firefox, Safari, màn hình quá nhỏ (dưới khoảng 800px sau khi tính phóng to): nút Bắt đầu tắt, kèm lý do và cách sửa. Máy hợp lệ: danh sách luật, số lượt còn lại, ngưỡng và hậu quả, thử chuột ảo và chỉnh tốc độ, ô gõ thử tiếng Việt nếu đề có câu điền chữ (phím bật / tắt UniKey có thể không ăn khi đang khoá phím, nên phải bật trước). Thí sinh không chọn số câu, phần hay độ khó.
2. **Bấm Bắt đầu.** Khoá phím, khoá chuột, vào toàn màn hình. Đủ cả ba mới xin đề. Khoá không được thì không mất lượt. Mạng đứt đúng lúc này: bấm lại nhận đúng lượt vừa mở, không trừ thêm lượt và không bị +1; đồng hồ tính từ lúc server mở lượt.
3. **Trong lúc thi.** Không có menu, liên kết ra ngoài, tìm kiếm, đổi giao diện, nút Thoát. Nút Back của trình duyệt và của chuột bị chặn; lối ra duy nhất là **Nộp bài**. Thanh trạng thái luôn hiện:

   `Đã lưu 18/20 câu · Ping 45 ms · Vi phạm 1/3 · Còn 32:10`

   Mất mạng: "Mất kết nối, 2 câu đang chờ gửi". Vẫn làm bài tiếp được.
4. **Thoát ra ngoài.** Đề bị che ngay, chuột thật hiện lại. Trang báo "Bạn đã rời bài thi. Vi phạm 2/3", đếm ngược 15 giây tới điểm tiếp theo và nút **Quay lại bài thi**. Đây là nút duy nhất bấm bằng chuột thật, mở sau khoảng 1,5 giây vì Chrome không cho khoá chuột lại sớm hơn.
5. **Tải lại trang hoặc mở ở máy khác.** Bắt đầu ở màn "ở ngoài", chưa thấy đề. Bấm Quay lại bài thi, khoá xong mới nhận lại đề và đáp án đã lưu.
6. **Đủ ngưỡng.** Server nộp hoặc huỷ bài ngay trong lần ghi vi phạm đó; trang mở khoá và nói rõ lý do kết thúc. Đang mất mạng mà đủ ngưỡng thì đề bị che, chờ có mạng để server chốt.

Thi thử chỉ có thêm phần lưu và ping trên thanh trạng thái, không khoá gì. Bắt đầu lúc mất mạng vẫn được: trên máy ghi "Đang lưu trên máy này", có mạng lại thì tự đồng bộ tiếp. Mở cùng bài ở hai tab: tab cũ hiện nút "Làm tiếp ở đây". Luyện tập không đổi.

## 4. Giám khảo thấy gì

**Tab Cài đặt** của quiz, khi chọn "Chỉ thi": công tắc **Thi thật**, mở ra số lượt (1–50), số câu mỗi đề (tất cả, hoặc N câu server bốc ngẫu nhiên), ngưỡng vi phạm (1–20), hành động khi đủ ngưỡng (Tự nộp / Huỷ bài). Bật thì bắt buộc kèm: thời gian cố định, chỉ tài khoản, chỉ thi (không luyện tập). "Cho xem đáp án sau khi nộp" bị tắt lúc bật Thi thật; bật lại khi mọi người thi xong để công bố đáp án, có cảnh báo nếu còn người đang thi hoặc còn lượt.

**Tab Phòng thi** (mới, tự làm mới mỗi 5 giây):

- Danh sách thí sinh: tên, trạng thái (đang thi, đang ở ngoài, mất liên lạc, đã nộp, tự nộp vì vi phạm, bị huỷ), số câu đã lưu, vi phạm, lượt đã dùng / N, điểm.
- Mở một người: từng vi phạm (giờ, lý do, ở ngoài bao lâu), khoảng mất liên lạc, lần vào lại.
- Thao tác, đều hỏi lại và ghi nhật ký: **Cấp lại lượt**, **Nộp ngay**, **Huỷ bài**, **Khôi phục bài bị huỷ**. Cấp lại lượt không xoá bài cũ. Huỷ được cả bài đã nộp (thường đọc nhật ký sau khi thi). Khôi phục chỉ trả lại điểm của phần đã làm, không trả giờ; muốn thi lại thì cấp lượt.

## 5. Thiết kế

### 5.1 Chế độ

`settings.modes` giữ nguyên `['exam']`, thêm khoá phẳng `proctored`, `maxAttempts`, `violationLimit`, `violationAction` (`submit` | `void`). Không thêm giá trị thứ ba vào `modes`: tab và PWA bản cũ sẽ không đọc được quiz, và khoảng 15 chỗ so sánh `=== 'exam'` phải sửa tay. `quiz_settings_clean` kiểm luật chéo nên ghi thẳng qua REST cũng không lách được.

Tên trong mã là `proctored`, vì `strict` đã có nghĩa "cố định thời gian" (D-68). Tiếng Việt: "Thi thật". Tiếng Anh: "Proctored exam", vì "Exam mode" đang là "Thi thử".

### 5.2 Đồng bộ

```
Trình duyệt ──wss──► Cloudflare ─► tunnel ─► edge-gw ─► exam-ws ──HTTP──► PostgREST ─► exam_sync()
     └────────────── HTTPS, chỉ khi WebSocket hỏng ──────────────────────────►  cùng exam_sync()
```

- Một RPC mới `exam_sync` nhận `{ session_id, secret?, page_id, epoch, seq, answers[], events[], final? }`, trả `{ applied, seq, answered, score, limit, status, deadline_at, server_now }`. `applied: true` nghĩa là **đã ghi vào Postgres**; chỉ khi đó câu mới được tính vào "Đã lưu 18/20".
- **`exam-ws`** chỉ chuyển tiếp: nhận token ở tin đầu tiên (kể cả phiên ẩn danh của khách, vì quyền mở khoá mật khẩu gắn với nó) và bí mật phiên nếu là khách, rồi gọi RPC bằng chính quyền của người đó. Không có mật khẩu DB, không có `service_role`. Trình duyệt gửi token mới qua socket mỗi khi được làm mới; gặp 401 thì xin token mới, không coi là lỗi lưu.
- **Đường vào** đặt dưới tiền tố tunnel đã cho phép (`/functions/v1/exam-ws`, khớp trước route chung ở `edge-gw`), nên không phải sửa Cloudflare và CSP. Không chạy trong Edge Function vì bị cắt sau 400 giây.
- **Không có `exam-ws`** (container chết, máy dev, bản fork): chạy bằng HTTPS với cùng RPC, ping lấy từ thời gian trả lời. Thi thật vẫn bắt đầu được.
- **Gói tin:** gom thay đổi 1 giây, mỗi lúc một gói. Mỗi lần gửi dùng một `seq` mới và mang mọi câu, mọi sự kiện chưa xác nhận. Gói có `seq` hoặc `epoch` cũ thì server bỏ đáp án nhưng vẫn ghi sự kiện (trùng id thì thôi) và trả `applied: false`.
- **Một trang được ghi:** trang nhận `epoch` khi vào màn làm bài, không phải khi mở quiz. Trang cũ ngừng lưu, ngừng đồng hồ và **không tự nộp** nữa. Nối lại WebSocket, hay gọi lại cùng `page_id`, giữ nguyên `epoch`.
- **Câu chờ gửi và vi phạm chờ gửi** nằm trong `localStorage` kèm `epoch` lúc tạo. Khi vào lại, lấy bản server trước rồi chỉ gửi lại câu chờ thuộc đúng `epoch` liền trước; còn lại bỏ. Nhờ vậy làm ở máy A, sang máy B, quay về A không đè đáp án của B. Vi phạm chờ gửi thì luôn gửi.
- **Nộp bài:** thi thật nộp bằng `exam_sync` với `final: true`, trong một transaction: kiểm `epoch`, gộp đáp án, ghi vi phạm, xét ngưỡng, rồi mới nộp. `submit_exam` từ chối phiên thi thật. Thi thử vẫn nộp bằng `submit_exam`, thêm `epoch`; phiên chưa từng có `epoch` (tab bản cũ) chạy như hiện nay.
- **Nhịp:** thi thật ping mỗi 5 giây và cứ 10 giây gửi một `exam_sync` rỗng để ghi "còn sống" và nhận lệnh của giám khảo, nên lệnh có hiệu lực sau tối đa khoảng 10 giây khi còn mạng. Thi thử chỉ nối khi đang ở màn làm bài và tab đang hiện, chỉ ghi khi có thay đổi.
- Trần 20 lần lưu của thi thử không áp cho `exam_sync`; hàm mới giới hạn theo nhịp gửi, giữ trần dung lượng của phiên khách. Thi thử bắt đầu lúc mất mạng: có mạng lại thì tạo phiên muộn theo giờ bắt đầu trình duyệt báo (`time_unverified`, như lúc nộp hiện nay) rồi đồng bộ.

### 5.3 Khoá và chuột ảo

- Thứ tự trong cùng một cú bấm: `navigator.keyboard.lock()` → `requestPointerLock()` → `requestFullscreen()`, đều trên `documentElement`. Gọi toàn màn hình trước thì khoá chuột bị từ chối (đã thử bằng Chromium).
- Máy trạng thái: `chuẩn bị → đang thi ⇄ ở ngoài → kết thúc`. Mất khoá chuột, mất toàn màn hình, ẩn tab hoặc mất tiêu điểm đều đưa sang "ở ngoài". Một lần chuyển là một vi phạm, nên một cú Alt+Tab bắn ra bốn sự kiện vẫn chỉ +1. Trang có phiên thi thật dang dở luôn mở ở "ở ngoài".
- **Rời "đang thi" bằng bất cứ đường nào cũng tự mở khoá chuột, phím và toàn màn hình**: ra ngoài, kết thúc, xin đề lỗi, component bị gỡ. Thiếu bước này thì mất toàn màn hình mà chuột vẫn bị khoá, không bấm được nút Quay lại. Bấm Nộp bài là kết thúc ngay, kể cả khi đang chờ mạng.
- Thời gian ở ngoài tính theo giờ thật, không đếm nhịp, để máy ngủ hay tab bị bóp nhịp không né được. Server giữ `outside_since`; vào lại bằng trang mới khi cột này còn giá trị thì cộng bù theo 15 giây. Đóng trang cũng ghi một sự kiện rời bài vào `localStorage`.
- **Chuột ảo** cộng dồn `movementX/Y`, tìm phần tử bằng `elementFromPoint`, phát sự kiện lên nút gần nhất và chuyển tiêu điểm như chuột thật. Tự làm lại: hiệu ứng rê chuột, con lăn (huỷ cuộn gốc, cuộn vùng dưới chuột ảo), kéo thanh cuộn (tiếp tục gửi sự kiện cho phần tử đã nhấn), đặt con trỏ vào ô chữ.
- **Bàn phím theo danh sách cho phép:** huỷ mọi phím ở pha bắt sự kiện, trừ phím gõ và sửa chữ khi đang ở ô trả lời (kể cả ký tự UniKey chèn vào). Enter trong ô trả lời không làm gì. Phím tắt 1–9, mũi tên, F, Ctrl+K của trình làm quiz tắt.
- Chặn mọi `pointer` / `mouse` / `click` thật, nút chuột phụ (Back / Forward), chuột phải, sao chép, dán, in; chặn chuyển trang bằng `useBlocker`.
- Khung thi riêng, giữ `?view=play` để PWA không tự tải lại trang. Liên kết trong đề hiện thành chữ thường. Tắt tự tải lại khi thiếu chunk và tải sẵn mọi chunk trước khi khoá. Đề thi thật **không** lưu vào `localStorage` (thi thử hiện có lưu).

### 5.4 Dữ liệu và luật ở server

| Thứ | Cách làm |
| --- | --- |
| `exam_sessions`, migration 038 | `page_id`, `epoch`, `last_seq`, `last_seen_at`, `shuffle_seed` (hiện thứ tự phương án chỉ nằm trong trình duyệt nên máy khác không dựng lại được). `exam_sync` bản này bỏ qua `events` |
| `exam_sessions`, migration 039 | `proctored`, `violation_limit`, `violation_action` (chụp lúc bắt đầu, sửa cài đặt sau không ảnh hưởng người đang thi), `violation_score`, `outside_since`, `end_reason` (`candidate` · `time` · `violations` · `examiner`), `voided_at`, `voided_by` |
| Bảng `exam_events` | Vi phạm và sự kiện, id do trình duyệt sinh nên gửi lại không cộng hai lần. Vi phạm luôn được ghi; trần 200 dòng chỉ áp cho sự kiện không cộng điểm |
| Bảng `exam_entries` | Sổ lượt thi: mỗi lượt một dòng, tính từ lúc **bắt đầu**. Cấp lại lượt = đánh dấu bỏ qua các dòng cũ, không xoá |
| Lách số lượt | `delete_my_progress`, việc dọn "tối đa 20 phiên dở" và job dọn phiên đều bỏ qua phiên thi thật và dòng `attempts` của nó. Bắt đầu song song: khoá theo (người, quiz); đang có phiên mở thì trả lại phiên đó. Trần 20 lượt / ngày hiện có không áp cho thi thật, sổ lượt thay nó |
| Chọn câu | Server chọn bộ câu theo cài đặt (hiện trình duyệt chọn, gọi API có thể xin đề một câu dễ); trình duyệt lấy nguyên danh sách server trả |
| Đủ ngưỡng, giám khảo nộp | Ghi sự kiện, cộng điểm, nộp hoặc huỷ trong **một** transaction. Các hàm kết quả trả thêm `end_reason` để màn kết quả không báo nhầm "Hết giờ" |
| Bài huỷ | Phiên huỷ vẫn có `submitted_at` và `results`, nên phải sửa mọi hàm đang coi "đã nộp" là hợp lệ: `exam_result`, `get_exam_review`, `exam_revealed_ids`, `my_exam_history`, `quiz_stats`, `quiz_asset_allowed`. Thí sinh chỉ nhận "đã huỷ" |
| Huỷ / khôi phục | Tách phần ghi `attempts` khỏi `exam_finalize`. Huỷ bài đang làm: chấm, không ghi. Huỷ bài đã nộp: xoá dòng `attempts`. Khôi phục: ghi lại từ `results`, chạy lại không tạo hai dòng |
| Xem lại đề | `get_exam_paper` và `readable_exam_assets` chỉ mở phiên thi thật đã nộp khi giám khảo bật công bố đáp án |
| Tab bản cũ | `start_exam` từ chối trình duyệt không báo hỗ trợ thi thật, hiện "Tải lại trang" |

Bảng mới bật RLS, không cấp quyền đọc thẳng cho client. Mọi thao tác giám khảo kiểm `can_edit_item`.

## 6. Task

Mỗi đợt tự đứng được và lên prod riêng. Chưa bật "Thi thật" cho quiz nào thì người dùng hiện tại chỉ thấy khác ở phần đồng bộ thi thử.

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| **Đợt A** | **Thử trước** | | |
| P8-01 | Trang thử tay trên máy thật | Trang tạm ngoài repo: Esc ngắn / giữ, Alt+Tab, Win, Win+L, UniKey / EVKey, touchpad, Ctrl+W / T / N / R, F5, F11, hai màn hình, phóng to 125–150%, con lăn. Trang này **sẽ khoá chuột thật**: chỉ mở khi chủ dự án sẵn sàng, giữ Esc 2 giây để thoát, tự mở khoá sau 60 giây. **Chủ dự án bấm thử theo danh sách.** Kết quả sai với mục 2 thì sửa plan trước khi làm đợt C | ☐ |
| **Đợt B** | **Đồng bộ, áp dụng cho thi thử** | | |
| P8-02 | Migration 038 | `exam_sync`, `epoch` / `seq`, `shuffle_seed`, RPC vào lại, `epoch` ở `submit_exam`; pgTAP: gói cũ tới muộn, mất phản hồi, máy A → B → A, khách ở không gian có mật khẩu, bắt đầu lúc mất mạng, quá giờ | ☐ |
| P8-03 | Container `exam-ws` | Mã, cứng hoá như `edge-gw`, test chuyển tiếp (kể cả token hết hạn giữa bài), job CI chạy cạnh Supabase, playbook cài lại. Image dựng ở máy dev / CI rồi chép qua SSH vì VPS từng không kéo được từ Docker Hub. Bật `edge-gw`: sao lưu cấu hình, kiểm cấu hình mới, tạo lại container, có cách quay lui | ☐ |
| P8-04 | Client đồng bộ | Tách phần tự lưu khỏi `useExamClock`; WebSocket trước, HTTPS dự phòng; thanh trạng thái; quiz thường và đề PDF; e2e thi thử hai tab, tải lại lúc mất mạng | ☐ |
| P8-05 | Thử tải và mất mạng | 100 thí sinh giả trên stack thử, ngắt socket giữa chừng, quiz 1149 câu. Đo thêm qua tunnel thật vào giờ vắng: 30–100 lượt nhận đề cùng lúc, vì đường ra của VPS yếu và đồng hồ đã chạy khi đề đang tải | ☐ |
| **Đợt C** | **Thi thật** | | |
| P8-06 | Migration 039 | Cài đặt, sổ lượt, sự kiện, ngưỡng, huỷ / khôi phục, RPC giám khảo, chặn các đường lách, sửa các hàm đọc phiên huỷ; pgTAP từng quyền, từng hàm | ☐ |
| P8-07 | Khoá và chuột ảo | Máy trạng thái, chuột ảo, khung thi, lớp che; unit test phần logic, e2e trên Chromium **chỉ chạy trong CI** (kể cả chạy ẩn cũng có thể khoá chuột thật của máy đang dùng) | ☐ |
| P8-08 | Luồng thí sinh | Màn chuẩn bị, bắt đầu, vào lại, kết thúc vì vi phạm, lịch sử bài huỷ | ☐ |
| P8-09 | Màn giám khảo | Tab Cài đặt, tab Phòng thi, bốn thao tác, nhật ký | ☐ |
| P8-10 | Tài liệu và quyền riêng tư | D-76 (thi thật; thay phần "không cảnh báo gian lận" của D-68, sửa D-20 và D-36), D-77 (WebSocket); baseline 01–06, 09, 10, 13 (Q-11); bỏ dòng "thi thật" khỏi backlog; `/help`; lời báo dữ liệu ghi nhận ở trang đăng ký, tài khoản và các hộp xác nhận xoá dữ liệu. Lời báo phải lên **trước** khi quiz thật đầu tiên bật Thi thật | ☐ |
| P8-11 | Thi thử nghiệm | Một quiz nháp, 2–3 người thật trên Windows Chrome / Edge, bản ghi vi phạm khớp với việc họ làm | ☐ |
| **Đợt D** | **Đề PDF** | | |
| P8-12 | Thi thật với đề PDF | Cuộn và phóng to PDF bằng chuột ảo, bỏ nút toàn màn hình và tải về của trình xem | ☐ |

## 7. Rủi ro riêng

- **Phạt oan:** thông báo hệ thống, cập nhật Windows, hộp thoại UAC cướp tiêu điểm. Giảm bằng ngưỡng mặc định 3, mặc định "Tự nộp" thay vì "Huỷ", và nút khôi phục / cấp lại lượt.
- **Đường truyền VPS còn lỗi** (issue nhà cung cấp chưa đóng): ping xấu, lưu chậm. VPS sập đúng lúc hết giờ thì chỉ câu đã lưu trước hạn 60 giây được chấm; cách xử lý là cấp lại lượt.
- **Gõ tiếng Việt khi khoá phím** mới suy ra từ mã nguồn, chưa thử. P8-01 mà hỏng thì chỉ khoá một số phím thay vì tất cả.
- **Người dùng công nghệ hỗ trợ** (phóng to, đọc màn hình) không thi được kiểu này; giám khảo cho họ làm bản sao quiz ở chế độ thi thử.
- **Sửa đề khi có người đang thi** làm lệch chấm điểm (có từ trước): trang soạn thêm cảnh báo.
- Khởi động lại `cloudflared`, `edge-gw`, `exam-ws` hoặc deploy frontend làm rớt socket: không làm trong giờ thi.

## 8. Ngoài phạm vi

Giờ mở / đóng đề, mật khẩu phòng thi, cộng thêm giờ, webcam, quay màn hình, bắt buộc Safe Exam Browser. Cần thì thêm sau, thiết kế trên không cản.

## 9. Definition of Done

- [ ] Hai trình duyệt mở cùng một lượt: chỉ trang vào sau ghi và nộp được; đi máy A → B → A không câu nào bị đáp án cũ đè.
- [ ] Rút mạng giữa bài, làm tiếp 5 câu, cắm lại: đủ 5 câu trên server, điểm vi phạm không đổi.
- [ ] Thí sinh không tự lấy lại được lượt bằng cách xoá dữ liệu, mở nhiều phiên hay bắt đầu song song (pgTAP).
- [ ] Đủ ngưỡng: bài được nộp hoặc huỷ đúng cài đặt, kể cả khi thí sinh đóng tab ngay sau đó, miễn là vi phạm đã tới server.
- [ ] Tắt mạng, thoát ra, tải lại trang, bật mạng: vi phạm vẫn tới server.
- [ ] Chuột thật không bấm được gì trong lúc thi, trừ nút Quay lại bài thi; không có đường nào rời bài thi mà chuột vẫn bị khoá.
- [ ] Bài huỷ: thí sinh không lấy được điểm, đáp án qua lịch sử, xem lại hay gọi API (pgTAP).
- [ ] Giám khảo cấp lại lượt, thí sinh thi lại được, bài cũ và nhật ký còn nguyên.
- [ ] Người không sửa được quiz gọi thẳng RPC giám khảo đều bị từ chối (pgTAP).
