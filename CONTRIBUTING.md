# Contributing

Thanks for helping make Visual Search + Stylist more useful. You can contribute code, clearer setup instructions, bug reports, or ideas for making the photo workflow easier to understand.

## Before you start

- Search existing issues to avoid duplicating a report.
- For a large change, open an issue first and describe the user problem and the change you have in mind.
- Keep API keys, `.env` files, uploaded photos, generated images, and model weights out of commits.
- Prefer focused changes with clear labels and helpful error messages.

## Local development

The backend and mobile app are separate projects. Follow the setup instructions in the root [README](README.md), then install the development dependencies in `backend/`:

```powershell
python -m pip install -r requirements-dev.txt
```

Run the backend checks from `backend/`:

```powershell
python -m unittest test_product_search test_search_api test_tryon_cloudflare test_style_advice -v
node test_web_tryon.cjs
node test_web_style.cjs
```

Run the mobile checks from `mobile/`:

```powershell
flutter analyze
flutter test
```

Tests should use mocked provider responses. Never put real credentials or personal photos in test fixtures.

## Pull requests

- Explain the user problem and what changed.
- Include steps to reproduce or review the change.
- Mention any provider, privacy, or setup impact.
- Update the README when setup or user-visible behavior changes.
- Keep screenshots free of personal data and API keys.

## Reporting a security issue

Please do not publish credentials, personal photos, or an exploitable security report in a public issue. Contact the repository owner privately through GitHub so the issue can be reviewed before public disclosure.

