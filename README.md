# reverse-proxy

Single-target reverse proxy. Requests are forwarded as-is to the
target origin; other domains referenced by the page are left alone.

## Node.js (VPS / PaaS)

Requires Node >= 20. No dependencies.

```
npm start
```

Configuration via environment variables or a `.env` file
(see `.env.example`; or `node server.js --env-file=<path>`):

- `TARGET_ORIGIN` — upstream origin (a default is built in)
- `PORT` — listen port (default 3000)
- `HOST` — listen address (default 0.0.0.0)

## Cloudflare Workers

```
npx wrangler deploy
```

## Vercel

Import this repository as a project (Framework Preset: Other)
and deploy. `middleware.js` intercepts every path.
