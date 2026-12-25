# Playbook: cài lại hoặc chuyển backend sang máy khác

Dùng khi VPS hỏng, đổi nhà cung cấp, hoặc muốn dựng một bản mới. File này là **thứ tự việc phải làm**; chi tiết từng bước cài nằm ở [`backend/supabase/README.md`](https://github.com/daongochuy2516/StudyVault-backend/blob/main/supabase/README.md) (ghi tắt là README).

| Tình huống | Làm |
| --- | --- |
| A. VPS cũ còn chạy, muốn chuyển đi | Mục 1 → 2 → 3 → 4A → 5 → 6 |
| B. VPS cũ mất, chỉ còn bản sao lưu | Mục 1 → 2 → 3 → 4B → 5 |
| C. Chỉ hỏng dữ liệu, máy vẫn chạy | Không cần file này: [khôi phục từ R2](deployment-and-ops.md#51-khôi-phục-từ-r2-p6-35-d-67) |

Frontend và hai Worker (`studyvault-files`, `studyvault-sandbox`) chạy trên Cloudflare nên **không bị ảnh hưởng** khi đổi VPS, miễn là giữ nguyên tên miền và `.env`. Đổi tên miền hoặc tài khoản Cloudflare thì xem thêm mục 7.

## 1. Phải có trong tay

| Thứ | Lấy ở đâu | Thiếu thì sao |
| --- | --- | --- |
| `.env` của `supabase-project` | Bản cất ngoài VPS, hoặc máy cũ. **Không** nằm trong bản sao lưu R2 | Phải sinh khoá mới, xem mục 2.1 |
| `backup-r2.key` | Như trên | **Không giải mã được bản sao lưu nào trên R2** |
| Token của Cloudflare Tunnel | Máy cũ: `/etc/cloudflared/token`. Hoặc Zero Trust → Networks → Tunnels → tunnel → Configure | Lấy lại trên dashboard |
| Khoá SSH vào máy mới, Tailscale (nếu dùng) | Nhà cung cấp VPS | |
| Máy dev có repo và submodule | `git clone --recurse-submodules` | |

Mỗi lần sửa `.env` trên VPS thì chép lại một bản ra ngoài ngay. Cất trong trình quản lý mật khẩu, không commit.

## 2. Dựng máy mới

Ubuntu 24.04, ≥ 4 vCPU, ≥ 8 GB RAM, ≥ 40 GB trống, user `ubuntu` có sudo. Chưa cài cloudflared ở bước này.

### 2.1 Supabase

1. Cài Docker: README §1.1.
2. Lấy bộ Docker của Supabase: README §1.2. Dùng **đúng tag đang chạy** (dòng `ref=` trong `.supabase-version` của máy cũ; không còn máy cũ thì tag ghi trong README §1.2), không nâng cấp cùng lúc.
3. **Dùng lại `.env` cũ, chép vào trước lần chạy đầu tiên.** Bỏ qua phần sinh khoá ở README §1.3:

   ```bash
   # từ máy dev
   scp studyvault-vps.env ubuntu@<ip-mới>:workspace/studyvault/supabase-project/.env
   # trên máy mới
   chmod 600 ~/workspace/studyvault/supabase-project/.env
   ```

   Mất `.env` cũ thì sinh khoá theo README §1.3 và chấp nhận: mọi người phải đăng nhập lại (mật khẩu vẫn đúng), và phải sửa publishable key trong `frontend/.env.deploy.local` rồi `npm run deploy`.

4. Chép file của dự án từ máy dev, trong `backend/`:

   ```bash
   VPS=ubuntu@<ip-mới>; DIR=workspace/studyvault
   ssh $VPS "mkdir -p $DIR/supabase-project/volumes/studyvault/edge-gw"
   scp supabase/selfhost/docker-compose.studyvault.yml $VPS:$DIR/supabase-project/
   scp supabase/selfhost/edge-gw/* $VPS:$DIR/supabase-project/volumes/studyvault/edge-gw/
   scp supabase/selfhost/*.sh $VPS:$DIR/
   ssh $VPS "chmod +x $DIR/*.sh"
   ```

5. Bật lớp phủ và chạy: README §1.4, §1.5. Đợi **mọi** dịch vụ `healthy`: Realtime tạo role riêng ở lần chạy đầu, thiếu role đó thì không khôi phục được.
6. Kiểm cổng: `sudo ss -tlnp | grep -E ':(8000|8001|8100|5432|6543)\b'` phải toàn `127.0.0.1`.
7. `.env` có `STUDYVAULT_MAIL_HOOK=true` thì thư chỉ gửi được sau khi chép Edge Functions (mục 2.3).
8. Có định chạy stack test của Supabase CLI trên máy này thì cài lớp chặn cổng trước: README §1.9.

### 2.2 Khoá giải mã

```bash
# từ máy dev
scp studyvault-backup-r2.key ubuntu@<ip-mới>:/tmp/k
# trên máy mới
sudo install -o root -g root -m 600 /tmp/k ~/workspace/studyvault/backup-r2.key && rm /tmp/k
```

### 2.3 Edge Functions

Trên máy dev, đổi `SUPABASE_SSH` trong `backend/.env.local` **và** `frontend/.env.local` sang máy mới, rồi trong `backend/`: `npm run functions:deploy`.

> Từ lúc này `npm run db` cũng trỏ sang máy mới. Cần thao tác máy cũ thì SSH thẳng vào nó.

## 3. Nạp dữ liệu và thử, chưa đổi đường vào

Không cần chạy migration trước: bản sao lưu có cả cấu trúc lẫn dữ liệu.

```bash
cd ~/workspace/studyvault
sudo ./restore-r2.sh --list
sudo ./restore-r2.sh --key studyvault/backups/studyvault-<stamp>.tar.enc
```

Rồi kiểm trên máy mới:

```bash
cd ~/workspace/studyvault/supabase-project
docker compose ps                                        # mọi dịch vụ healthy
K=$(grep '^SUPABASE_PUBLISHABLE_KEY=' .env | cut -d= -f2-)
curl -s http://127.0.0.1:8001/auth/v1/health -H "apikey: $K"                          # có "version"
curl -s "http://127.0.0.1:8001/rest/v1/spaces?select=slug&limit=3" -H "apikey: $K"    # không gian công khai
```

Trên máy dev: `npm run db -- status`. Còn file chờ thì `npm run db -- migrate`.

## 4. Chuyển đường vào

Cả hai máy dùng **cùng một token tunnel**, nên tên miền, đường dẫn và Cloudflare Access giữ nguyên. **Không để cloudflared chạy ở hai máy cùng lúc**: Cloudflare chia request cho cả hai, dữ liệu ghi mỗi nơi một ít.

### 4A. Máy cũ còn chạy

Làm liền một mạch, web ngừng vài phút.

1. Máy cũ, chặn đường vào: `sudo systemctl disable --now cloudflared`.
2. Máy cũ, sao lưu lần cuối lên R2 (web đã tắt nên xếp yêu cầu bằng SQL, cron nhận trong 1 phút):

   ```bash
   cd ~/workspace/studyvault/supabase-project
   docker exec -i -e PGPASSWORD="$(grep '^POSTGRES_PASSWORD=' .env | cut -d= -f2-)" supabase-db \
     psql -h 127.0.0.1 -U supabase_admin -d postgres -c 'insert into public.backup_requests default values'
   sudo tail -f /var/log/studyvault-backup.log            # đợi "Sao lưu R2 #… xong", nhớ tên bản
   ```

3. Máy mới: `sudo ./restore-r2.sh --key …` với đúng bản vừa tạo.
4. Máy mới, bật tunnel (4B bước 2 và 3).

### 4B. Bật tunnel trên máy mới

1. Máy cũ hỏng mà có thể sống lại: thu hồi token cũ trước (Zero Trust → Tunnels → tunnel → Refresh token), dùng token mới ở bước sau.
2. Cài cloudflared theo [hướng dẫn của Cloudflare](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/), rồi `sudo cloudflared service install <token>`. `systemctl status cloudflared` phải là `active`.
3. Cho tunnel chạy HTTP/2 và bật BBR: mục 4C.

Dựng tunnel mới hoàn toàn (không còn tunnel cũ): README §1.6 và §1.7, xoá bản ghi DNS cũ của `stvapi` và `stvstudio` trước.

### 4C. Tunnel chạy HTTP/2, bật BBR

VPS đang dùng (2026-12-24) mất 6–17% gói ở chiều gửi ra quốc tế, mà tunnel đi qua Cloudflare ở Singapore. Đổi từ QUIC (mặc định) sang HTTP/2 cộng BBR làm thời gian tải một đề quiz 117 KB giảm từ khoảng 1,6 giây xuống 0,9 giây. Máy mới có đường quốc tế tốt thì mục này không bắt buộc; kiểm bằng `ping -c 100 -i 0.2 -q 1.1.1.1`.

```bash
# BBR, tự bật lại sau khi reboot (áp dụng cho cả máy)
echo tcp_bbr | sudo tee /etc/modules-load.d/studyvault-bbr.conf
echo 'net.ipv4.tcp_congestion_control = bbr' | sudo tee /etc/sysctl.d/90-studyvault-bbr.conf
sudo modprobe tcp_bbr && sudo sysctl -p /etc/sysctl.d/90-studyvault-bbr.conf

# tunnel dùng HTTP/2 (API ngừng vài giây lúc khởi động lại)
sudo mkdir -p /etc/systemd/system/cloudflared.service.d
printf '[Service]\nEnvironment=TUNNEL_TRANSPORT_PROTOCOL=http2\n' \
  | sudo tee /etc/systemd/system/cloudflared.service.d/10-http2.conf
sudo systemctl daemon-reload && sudo systemctl restart cloudflared
```

Kiểm:

```bash
sysctl net.ipv4.tcp_congestion_control                                            # bbr
sudo journalctl -u cloudflared -n 50 --no-pager | grep 'Registered tunnel'        # 4 dòng, protocol=http2
```

HTTP/2 cần máy gọi ra được cổng TCP 7844 (QUIC dùng UDP 7844).

Hoàn tác: xoá ba file trên, `sudo sysctl -w net.ipv4.tcp_congestion_control=cubic`, rồi `sudo systemctl daemon-reload && sudo systemctl restart cloudflared`.

## 5. Kiểm sau khi chuyển

- [ ] Bốn lệnh `curl` ở cuối README §1.6 cho đúng kết quả.
- [ ] Mở web bằng cửa sổ ẩn danh: xem được không gian công khai, làm được một quiz.
- [ ] Đăng nhập admin, mở một PDF và một bài có ảnh.
- [ ] "Quên mật khẩu?" gửi được thư. Không gửi được thì thử cổng SMTP từ máy mới: `nc -zvw5 smtp.resend.com 465`. Không mở được thì chuyển sang gửi qua HTTP API (README §3.1).
- [ ] `/admin/status`: dịch vụ đều "Ổn", migration không thiếu, có đủ job định kỳ.
- [ ] `https://stvstudio.daongochuy.qzz.io` vào được Studio.
- [ ] Đặt lại **ba dòng cron** của root (README §1.8), rồi bấm "Sao lưu lên R2" và thấy "Xong".
- [ ] Nếu `.env` có đổi: chép lại một bản ra ngoài.

## 6. Quay lui và dọn máy cũ

**Quay lui** (chỉ khi máy mới chưa có ai ghi dữ liệu): máy mới `sudo systemctl disable --now cloudflared`, máy cũ `sudo systemctl enable --now cloudflared`. Đã có dữ liệu mới ở máy mới thì phải sao lưu máy mới và khôi phục về máy cũ, theo đúng mục 4A.

Trong lúc giữ máy cũ dự phòng, bỏ ba dòng cron StudyVault của root trên máy đó và `sh run.sh stop`. Chạy ổn khoảng một tuần thì xoá: trên máy cũ còn `.env`, khoá sao lưu, bản dump ở `/var/backups/studyvault` và token tunnel.

## 7. Đổi tên miền hoặc tài khoản Cloudflare

Chỉ cần khi không giữ được `*.daongochuy.qzz.io`. Tên miền ghi cứng ở các chỗ sau:

| Repo | File |
| --- | --- |
| backend | `supabase/selfhost/docker-compose.studyvault.yml` (mẫu thư, `FILES_BASE_URL`), `supabase/selfhost/edge-gw/envoy.template.yaml` (Studio), `supabase/functions/_shared/http.ts`, `supabase/functions/admin-users/index.ts`, `workers/files/cloudflare.config.ts`, `workers/sandbox/cloudflare.config.ts` |
| frontend | `public/_headers` (CSP), `netlify.toml`, `worker/cloudflare.config.ts`, `src/api/files.ts`, `src/lib/og/core.ts`, `src/components/html/protocol.ts`, `src/components/markdown/imageOrigin.ts`, `.env.deploy.local` |
| VPS | `.env`: `SUPABASE_PUBLIC_URL`, `API_EXTERNAL_URL`, `SITE_URL`, `ADDITIONAL_REDIRECT_URLS`, `SMTP_ADMIN_EMAIL` (tên miền gửi phải xác minh ở Resend), `CF_ACCESS_*` |

Tìm cho hết: `git grep -n "daongochuy.qzz.io"` trong từng repo. Thứ tự: sửa và push cả hai repo → `sh run.sh recreate` trên VPS → `npm run functions:deploy` → deploy hai Worker (README §4.2, §4.4) → `npm run deploy` ở frontend → thêm tên miền mới vào widget Turnstile.

## 8. Đã thử tới đâu

| Phần | Trạng thái |
| --- | --- |
| Giải mã và khôi phục bản thật từ R2 vào Postgres trống, quay lui khi lỗi | Đã thử 2026-12-23 |
| HTTP/2 và BBR (4C) trên VPS đang chạy | Đã thử 2026-12-24, reboot 2026-12-25 |
| Lớp chặn cổng stack test (README §1.9) trên VPS đang chạy | Đã thử 2026-12-25 (IPv4, IPv6, reboot) |
| Làm trọn mục 2 → 5 trên một VPS khác | **Chưa** |

Lần đầu làm thật, gặp chỗ nào sai thì sửa thẳng vào file này.
