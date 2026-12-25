# DataHegemon — Apartment Management System website

Marketing website for the **Apartment Management System**: maintenance dues, receipts and
reminders for housing societies, on WhatsApp.

🌐 **Live:** https://datahegemon.co.in · Contact: info@datahegemon.co.in

The app itself (WhatsApp bot and admin portal at `app.datahegemon.co.in`) lives in a separate
project. This repository is only the public website; it links to the app's privacy page.
Associations start on WhatsApp (the free demo button), so there is no login link.

## What's on the page

- Features, the monthly cycle and the full flow (resident · committee · system)
- Free demo section, with a button that opens WhatsApp with "HI" ready to send
- Five narrated 1080p videos: overview, free demo, admins, apartment managers and residents
  (`public/videos/`)
- Contact form on **Netlify Forms** (form `contact`): submissions appear under Forms → contact in
  Netlify and are emailed to info@datahegemon.co.in. The hidden `<form name="contact">` in
  `index.html` must list the same fields as the form in `src/App.jsx`, or Netlify drops them.

Everything described must match the **current** app code. Features removed from the app
(e.g. the join selfie, the 2-minute chat close, Update/Remove a resident) must not appear here.

## Develop

```bash
npm install
npm run dev      # http://localhost:3000
npm run lint
npm run build    # output in dist/
```

React 19 + Vite. Page: `src/App.jsx`, styles: `src/styles.css`.

## Deploy (Netlify)

The site is the Netlify project **datahegemoncoin**, deployed manually (no Git link):

```bash
npm run build
npx netlify-cli deploy --dir dist --site bea76d44-969c-49c0-9837-4d400e7018ed --prod
```

Netlify keeps every deploy; roll back from the project's **Deploys** tab.

## Videos

The videos are made in the app's own project (`slides/video/`), not here. Copy the
`*-guide-voice.mp4` files to `public/videos/` with these names:

| From `slides/video/` | As |
|---|---|
| `overview-guide-voice.mp4` | `overview.mp4` |
| `demo-guide-voice.mp4` | `start-free-demo.mp4` |
| `admin-guide-voice.mp4` | `admin-guide.mp4` |
| `manager-guide-voice.mp4` | `manager-guide.mp4` |
| `resident-guide-voice.mp4` | `resident-guide.mp4` |

Each one has a poster picture with the same name. After changing a video, make it again:

```bash
ffmpeg -y -ss 2 -i overview.mp4 -frames:v 1 -vf scale=1280:-2 -q:v 4 overview.jpg
```

`.narration/` made the videos of November 2026, from guides that are no longer on the site. It is
not used any more.

## Archive

`archive/automation-studio/index.html` is the previous site (DataHegemon — Automation & Data
Engineering Studio), live until 16 Nov 2026. It is self-contained and is not deployed.
