# CoolCat — Tyre Job Card (Demo)

Mobile prototype for fitters to create a tyre job card:

- Select **Truck**, **Trailer**, or **Both** — this drives the tyre layout shown.
- Tap each tyre position to log a replacement.
- Capture **before (tyre removed)** and **after (tyre fitted)** photos per tyre.
- Review and submit the job card.

## Run locally

```bash
npm start
```

Then open http://localhost:3000

## Deploy on Railway

1. Push this folder to a GitHub repo.
2. In Railway: **New Project → Deploy from GitHub repo** → pick the repo.
3. Railway auto-detects Node, runs `npm start`, and serves the site.
4. Under the service's **Settings → Networking**, click **Generate Domain** to get a public URL.

No database or environment variables required. This is a front-end demo — nothing is saved or sent.
