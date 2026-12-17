<div align="center">

# Visual Search + Stylist

**Find the thing you saw. Try it on. Make it yours.**

An open-source shopping companion that turns a photo into similar product links, gives outfit ideas, and lets you preview a look with AI.

[Features](#what-you-can-do) · [Quick start](#quick-start) · [Privacy](#privacy--costs) · [Contribute](CONTRIBUTING.md)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-mobile-02569B?logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![Language](https://img.shields.io/badge/language-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-7c3aed)

[English](#what-you-can-do) · [Tiếng Việt](#tiếng-việt)

</div>

## What you can do

- **Search from a photo.** Detect an item with YOLO-World, then find visually similar products with Google Lens through SerpApi.
- **Build a shopping shortlist.** Save products in this browser, reopen the list later, and export it as a Markdown file. The list stays on your device.
- **Preview an outfit.** Send a clothing image and your photo to Cloudflare Workers AI to create a virtual try-on preview.
- **Get outfit ideas.** Ask for styling suggestions based on an image, an occasion, and your preferences.
- **Explore color traditions.** Generate a Vietnamese Can Chi / nạp âm palette locally from a birth date. Treat it as cultural inspiration, not a rule.
- **Use web or mobile.** The FastAPI backend serves a responsive web app; the Flutter client targets Android and iOS.

The project is designed to be self-hosted. It does not include a hosted demo or bundled provider credentials.

## How it works

```mermaid
flowchart LR
    A[Photo] --> B[FastAPI backend]
    B --> C[YOLO-World item detection]
    C --> D[Google Lens search via SerpApi]
    B --> E[Optional styling and try-on]
    E --> F[Cloudflare Workers AI]
    B --> G[Responsive web app]
    B <--> H[Flutter app]
```

## Quick start

### 1. Start the backend

You need Python 3.12 and internet access for model and package downloads.

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Add provider keys to `backend/.env` when you want those features:

```dotenv
SERPAPI_KEY=
CLOUDFLARE_API_TOKEN=
CLOUDFLARE_ACCOUNT_ID=
```

Start the local server:

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). On macOS or Linux, use `.venv/bin/python` instead of the Windows path.

### 2. Use the mobile app (optional)

Install Flutter with the Dart version required by `mobile/pubspec.yaml`, then run:

```powershell
cd mobile
flutter pub get
flutter run --dart-define=API_BASE_URL=http://YOUR-COMPUTER-IP:8000
```

For a physical phone outside your local network, expose only port 8000 through an HTTPS tunnel and use its URL. Keep the backend and tunnel running while the app is in use.

## Provider setup and costs

| Feature | Provider | Needed? | Notes |
| --- | --- | --- | --- |
| Item detection | YOLO-World | Yes | Runs on the backend; model weights are downloaded separately. |
| Similar-item search | SerpApi / Google Lens | Optional | Search needs a SerpApi key and is subject to its current plan and limits. |
| Styling and virtual try-on | Cloudflare Workers AI | Optional | Uses your own account, token, and applicable model limits. |
| Color palette | Local backend code | No | No provider account or API key. |

Provider terms, availability, pricing, and quotas can change. Review them before deploying for other people.

## Privacy & costs

- Keep real keys in `backend/.env`; the example file contains blank values.
- User photos are processed by the backend. Styling and try-on requests are sent to Cloudflare only after the app asks for consent.
- SerpApi must be able to fetch a public image URL for reverse image search. Configure `PUBLIC_BASE_URL` when your local server is behind a tunnel.
- Uploaded photos and generated results are stored locally for the running app and are excluded from Git.
- The color palette is calculated locally. Only a broad palette is used for AI styling; the full birth date is not sent to the provider.
- Height and weight suggestions are styling references, not medical or body-shape assessments. Check each shop's size chart.

## Contributing

Issues, small fixes, and thoughtful feature ideas are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue before a large change so we can agree on the approach.

## Tiếng Việt

Visual Search + Stylist là ứng dụng hỗ trợ mua sắm từ ảnh: nhận diện món đồ, tìm sản phẩm tương tự, thử trang phục bằng AI và gợi ý phối đồ. Dự án gồm backend FastAPI và ứng dụng Flutter; bạn tự chạy trên máy của mình và dùng khóa API của riêng bạn.

- **Tìm đồ từ ảnh:** YOLO-World phát hiện món đồ, SerpApi/Google Lens tìm kết quả tương tự.
- **Lưu danh sách mua sắm:** lưu sản phẩm trong trình duyệt này và tải danh sách Markdown; không đồng bộ lên máy chủ.
- **Thử đồ và tư vấn:** Cloudflare Workers AI xử lý khi bạn cấu hình tài khoản và đồng ý gửi ảnh.
- **Bảng màu:** gợi ý màu theo Can Chi và nạp âm chạy ngay trên backend, chỉ nên xem là nguồn cảm hứng văn hóa.
- **Bắt đầu:** xem [hướng dẫn chạy backend](#1-start-the-backend) và [ứng dụng Flutter](#2-use-the-mobile-app-optional).
- **Riêng tư:** ảnh thử đồ và tư vấn được gửi đến Cloudflare sau khi có đồng ý; khóa API ở trong `backend/.env` và không đưa lên Git.

---

Made to make the jump from “where did they find that?” to “I found one” a little easier.

