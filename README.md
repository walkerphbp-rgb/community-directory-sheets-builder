# Community Directory Sheets Builder

Mobile-first static business and community profile builder.

## Features

- Collects business and community-entity profile details.
- Generates a local ZIP containing four Markdown files:
  - `INDEX.md`
  - `01_entity_profile.md`
  - `02_offerings_and_proof.md`
  - `03_marketing_and_voice.md`
- Submits profile data to the Google Apps Script Web App for private review.
- Uses a `no-cors` POST; the browser cannot read the response. A dispatched message is not confirmation of storage. Verify submissions in the restricted Google Sheet.
- New submissions default to `pending` in the Apps Script backend.

## Netlify deployment

This is a static single-page site.

- Build command: leave empty
- Publish directory: `.`
- Production branch: `main`
- No build step or package installation is required.

The page loads JSZip 3.10.1 from cdnjs, so the ZIP library requires an internet connection on first load.

## Data and privacy

The Apps Script Web App URL is embedded in the public HTML and is therefore discoverable. Do not place passwords, API keys, or private Sheet URLs in this repository.

Keep the Google Sheet restricted. Submissions are not automatically published to a public directory or WhatsApp channel; review and publication remain manual.

## Project boundaries

This repository is separate from the D1 Mobile Dashboard and the existing Cloudflare Worker/D1 project. It does not contain credentials for those services.
