# SangYar AI | سنگ‌یار AI

A Persian-first, mobile-friendly PWA for natural-stone professionals.

## MVP features
- Visual stone identification suggestions from an uploaded image
- Visual surface observations (not laboratory quality certification)
- Catalog copy generation using only user-provided specifications
- Commercial translation for Persian, English and Arabic
- Installable Progressive Web App with a basic offline shell

## Deployment
This repository is configured for GitHub Pages through the **Deploy SangYar AI** GitHub Actions workflow.

After the first workflow run, open **Settings → Pages** and ensure the source is set to **GitHub Actions** if it was not enabled automatically.

Expected URL:
https://mahdimokhtari39161-svg.github.io/SangYar-AI-/

## API
The frontend currently calls the shared API:
- `POST https://wow-ai-api.onrender.com/api/stone/analyze`
- `POST https://wow-ai-api.onrender.com/api/stone/assist`

If the backend restricts CORS with `ALLOWED_ORIGINS`, add this origin:
`https://mahdimokhtari39161-svg.github.io`

Images are transmitted to the configured AI service for processing. Do not upload confidential customer or quarry information.

## Important limitations
AI image results are visual suggestions only, not verified stone identification, grading, engineering advice, lab tests, or certification. Commercial text must be checked before sending to customers. No accounts, payments, customer database, or subscription system are implemented in this MVP yet.
