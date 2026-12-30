# MemeGuard

A mobile-first web app, built to run as a **Telegram Mini App**, that helps people check a TON meme coin before they buy it. Paste a token address and MemeGuard shows its price, who holds it, who trades it and a simple security score.

**2nd place in the TON API track of the [TON Society Hackers League hackathon](https://eco.ton.org/en/opportunities/hackers-league-winter-2024) (Winter 2024), which received 1,200+ projects.** ([Winners announcement video, TON API track at 13:59](https://www.youtube.com/live/R2Cj_rhR3DA?t=839))

- **Live demo:** https://memegg.netlify.app/
- **Telegram bot:** https://t.me/Meme_guard_bot/MemeGuard
- **Community channel:** https://t.me/memeguardton

> MemeGuard was designed mainly for phones and for use inside Telegram, because that is where TON users are. It also works in a desktop browser, but the mobile layout is the primary one.

## What it does

- **Search by address.** The address is first checked on-chain to make sure it is a real jetton (token) master contract.
- **Hot tokens.** The home page lists a set of popular tokens for quick access.
- **Token page.** For each token you see:
  - price in USD and the 24-hour change
  - basic token info and social links
  - the top holders (the number shown can be increased) with a chart of how the supply is distributed
  - top traders and top buyers
- **Security score.** A gauge from 0 to 100 that sums up a few simple signals: whether ownership is revoked, whether the token has socials, whether it is on a verified whitelist, how many holders it has, and how concentrated the supply is in the top 5 and top 10 holders. It is a quick heuristic, not financial advice.
- **Telegram integration.** When opened inside Telegram, the app expands to full screen and follows Telegram's theme.

## Tech stack

- React 18 and Vite 5
- Mantine 6 for the UI
- TanStack Query 4 for data fetching and caching
- React Router 6
- `@ton/core` for TON address handling
- Chart.js and react-gauge-chart for the charts
- Data from the public [TON API](https://tonapi.io) and [DeDust API](https://api.dedust.io)

There is no backend in this repository. The Telegram bot itself is a separate project.

## How it is built

- `src/pages/Home`: search and hot tokens
- `src/pages/Tokens`: the token page (price card, score, socials, holders and trades tables, charts)
- `src/hooks`: one small TanStack Query hook per data source (price, holders, info, top traders, top buys, token validation)
- `src/apiConfig.js`: API base URLs and known exchange wallets

Each hook owns its own query key and request, so the token page simply composes them and shows loaders while data arrives.

## Getting started

```bash
npm install
npm run dev
```

Then open the local address that Vite prints. No environment variables or API keys are needed.

```bash
npm run build     # production build in dist/
npm run preview   # serve the production build locally
npm run lint
```

When deploying to Netlify, add a `public/_redirects` file with `/*    /index.html   200` so direct links to token pages work.

## Limits

- The public APIs are used without a key, so they can rate-limit requests.
- The security score is a simple heuristic. Meme coins are very risky and nothing here is financial advice.

## My role

I built the entire front end and all API integrations, including the score and the token pages.
