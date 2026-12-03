# ZISTEA D2C

Customer-facing website: landing page, reservation flow, My Booking, and responsive animations. No admin code and no database access.

## Live

- Vercel: https://zistead2c.vercel.app
- GitHub: https://github.com/YOGESH11K/zistead2c

## Local development

Requires Node 22.5+.

```bash
npm install
cp .env.example .env.local
npm run dev      # http://localhost:3000
```

The shared backend must be running at `ZISTEA_API_URL` (default `http://localhost:4000`). In production this repo uses `https://zisteaapi.vercel.app`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `ZISTEA_API_URL` | Backend base URL; all browser `/api/*` calls are proxied here server-side. |
| `NEXT_PUBLIC_SITE_URL` | Public site URL for metadata/canonical links. |

Pushes to `main` are connected to the Vercel project `zistead2c` and deploy automatically.
