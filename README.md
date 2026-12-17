# IZC ModSkin — bản GitHub Pages (đã bỏ cổng nhập key)

Bản dump tĩnh đầy đủ của `https://modskin-pv7k.web.zaka.live/`, đã vá để vào thẳng giao diện chính mà không qua màn hình nhập key.

## Có gì trong repo

```
index.html                      # trang chính (đã bỏ izc-hw.js + beacon Cloudflare, đường dẫn tương đối)
assets/index-CHXos6c9.js        # bundle React đã vá
assets/index-lZ-Qx8bH.css       # style gốc
models/scene.glb                # model 3D preview iOS
models/aimchar.glb              # model 3D preview AIM
logo.png, favicon-*.png, apple-touch-icon.png, ic-apple.svg, ic-android.svg
.github/workflows/pages.yml     # workflow deploy GitHub Pages
.nojekyll
```

## Đã vá những gì

1. **Bỏ màn hình nhập key**: `Ie` (cờ mở khoá) mặc định `true` — `<Hm>` render thẳng app chính, không hiện `<hm>` gate.
2. **Bỏ kiểm tra key phía client**: `Pr()` (gọi `/api/key/check`) được thay bằng stub trả về `state:"ok"`, `limit:2`, hạn 1 năm. `ge()` trong app vẫn chạy bình thường vì nhận `state:"ok"`.
3. **Ẩn nút đổi key** trên header bằng CSS (`.keychip{display:none}`); không còn đường quay lại màn hình key.
4. **Tắt route `#admin`**: state `Pt` cố định `false`, hashchange không bật admin nữa.
5. **Bỏ `<script src="/izc-hw.js">`**: không còn hook `window.fetch` ký request bằng khoá thiết bị.
6. **Đường dẫn tương đối** (`./assets/...`, `./logo.png`, `./models/...`, `./ic-*.svg`) để chạy được cả ở project page `username.github.io/repo/` lẫn custom domain / user page.
7. **Bỏ Cloudflare beacon** khỏi `index.html`.

## Deploy lên GitHub Pages

Cách 1 — tự động (workflow có sẵn):

1. Tạo repo mới trên GitHub, push toàn bộ thư mục này lên nhánh `main`.
2. Vào **Settings → Pages → Build and deployment → Source**, chọn **GitHub Actions**.
3. Push xong workflow `Deploy to GitHub Pages` chạy → web ở `https://<username>.github.io/<repo>/`.

Cách 2 — khỏi cần Actions:

1. Push code lên GitHub.
2. **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

Lưu ý: file phải nằm ở **root repo** (hoặc trỏ Pages tới thư mục chứa nó). Hash route hoạt động sẵn: `#ios`, `#adr`, `#aim`, mặc định là `#ios`.

## Giới hạn phía máy chủ (đọc trước khi hỏi vì sao tạo file lỗi)

Phần tạo file (`/api/gen`) **không nằm trong source web** — nó chạy trên server riêng của chủ site (`103-124-94-89.sslip.io` / `.nip.io`), không có trong bundle và không dump được từ trình duyệt. Server gốc đang chặn 3 lớp:

- **Key**: bắt buộc `code` hợp lệ + session từ `/api/key/check`; request không key bị từ chối.
- **Chữ ký khoá thiết bị**: `izc-hw.js` v30 buộc request `/api/gen` phải kèm chữ ký ECDSA P-256 / WebAuthn của khoá đã bind qua `/api/dev/nonce` + `/api/dev/bind`. Bỏ script này thì server trả `hwreq`.
- **CORS khoá origin**: `access-control-allow-origin` chỉ trả về đúng `https://modskin-pv7k.web.zaka.live`, nên gọi trực tiếp từ `*.github.io` sẽ bị trình duyệt chặn ở preflight.

Hệ quả: bản này chạy đủ giao diện, chọn style, preview 3D, nhập màu, upload file gốc ADR… nhưng bấm **Tạo file** sẽ lỗi kết nối/từ chối từ server. Muốn tạo file thật thì phải có một trong hai:

- quyền truy cập server gốc (key + thiết bị đã bind + origin hợp lệ), hoặc
- tự dựng backend `/api/gen` riêng (thay logic thay shader trong Unity asset bundle) rồi trỏ base API trong bundle sang backend đó.

## Ghi chú

- Bản gốc chưa vá nằm ở thư mục `../modskin-dump/` (gồm cả `izc-hw.js` và file APK tải từ site).
- Không có source map `.js.map` trên site (request trả về fallback `index.html`).
- APK `IZC_ModSkin_v2.8.apk` không nằm trong repo này.
