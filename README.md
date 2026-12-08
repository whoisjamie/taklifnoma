# Taklifnoma

A Next.js wedding invitation template with an animated envelope, event details, a countdown, RSVP, and personalized invitation PDFs. The sample names, dates, venue, and artwork are intended to be replaced for each event.

## Local setup

```sh
npm ci
node create-dummy-pdf.mjs
npm run dev
```

Open `http://localhost:3000`. Edit event copy in `src/app/page.tsx`, venue details in `src/lib/venue.ts`, and the title and social metadata in `src/app/layout.tsx`. Replace `public/taklifnoma.svg` and the generated PDF with your invitation artwork.

## Telegram integration

Copy `.env.example` to `.env.local` and set your development bot token, bot username, and admin chat ID. The server uses these settings for RSVP notifications and personalized PDF delivery. The Telegram webhook endpoint is `/api/webhook/telegram`. Keep the bot token server-side and use a development chat for testing.

Run `npm run build` to verify the production build.

This migration snapshot is for development. Review and update dependencies before deploying it publicly.
