# seam-landing

Landing page for [Seam](https://seam.gg) — a Minecraft project planner.

## Hosting

A static Cloudflare Worker (`wrangler.jsonc`) serves the files in `public/` at `seam.gg`.
`www.seam.gg` redirects to the apex through a Redirect Rule in the seam.gg zone.

Preview locally: `npx wrangler@4 dev`. Deploy: `npx wrangler@4 deploy`.
