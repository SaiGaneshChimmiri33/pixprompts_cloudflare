# PixPrompts on Cloudflare Pages

```
functions/   Cloudflare Pages Functions (the /api/* backend)
public/      The website (this is the folder Cloudflare publishes)
package.json Optional: `npm run dev` / `npm run deploy` via Wrangler
```

## 1. Deploy

**Git (recommended):** push this folder to GitHub, then in Cloudflare go to
*Workers & Pages → Create → Pages → Connect to Git* and use:

| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | *(leave empty)* |
| Build output directory | `public` |

**Or with the CLI:** `npm install` then `npm run deploy`.
Do not use the dashboard's drag-and-drop upload: it skips the `functions/` folder, so the
admin, forms and API would return 404.

## 2. Create the KV store (holds prompts, images, messages, subscribers)

1. *Storage & Databases → KV → Create a namespace* (name it `pixprompts`).
2. Open your Pages project → *Settings → Bindings → Add → KV namespace*.
   - Variable name: `PIXPROMPTS` (exactly this)
   - KV namespace: the one you just created
3. Add the binding for **Production** (and Preview if you use it).

## 3. Set the admin password

Pages project → *Settings → Variables and Secrets → Add*:
- Name `ADMIN_PASSWORD`, type **Secret**, value = a long random password (32+ characters).

Then **redeploy** (Deployments → ⋯ → Retry deployment) so the binding and secret take effect.
Never commit the password to Git. If it is missing, the admin API fails closed (401).

## 4. Use it

- Public site: `https://your-domain/`
- Admin: `https://your-domain/admin` (sign in with `ADMIN_PASSWORD`)
  - **Prompts** tab: add, edit, hide, delete prompts, upload preview images, download a JSON backup.
    On first save it publishes the starter prompts from `public/prompts.json`.
  - **Inbox** tab: contact-form messages and newsletter sign-ups (CSV download).
- Prompt changes appear on the site within about a minute (KV and cache delay).

## 5. Custom domain

Pages project → *Custom domains → Set up a domain* (`pixprompts.com`). If the domain's DNS is
already on Cloudflare this is one click.

## Local development

```
cp .dev.vars.example .dev.vars   # then edit the password
npm install
npm run dev                      # http://localhost:8788
```

## What changed from the Netlify version

| Netlify | Cloudflare |
|---|---|
| `netlify.toml` | `public/_headers` (security headers, noindex on admin) |
| Netlify Blobs | Workers KV (`PIXPROMPTS` binding) |
| `netlify/functions/prompts.mjs`, `img.mjs` | `functions/api/prompts.js`, `functions/api/img/*` |
| Netlify Forms (`data-netlify`) | `functions/api/contact.js`, `subscribe.js` → saved in KV, shown in admin Inbox |
| Cookiebot edge function | Cookiebot tag written directly into every page's `<head>` + "Cookie settings" link |
| `admin.mjs`, `admin-logout.html` | Removed (the cookie dashboard replaced the real admin page and did nothing) |
| `.github/DO_NOT_COMMIT_ADMIN_PASSWORD.txt`, `NETLIFY_ADMIN_SETUP.md` | Removed |

Contact messages are kept for 180 days. KV free tier allows 1,000 writes per day, which is far
above normal use here.

## Notes

- Preview images: put files in `public/img/<prompt-title-slug>.jpg` (e.g. `soft-anime-portrait.jpg`)
  or upload them in the admin. Cards without an image show a colour gradient.
- `og.png` is the social-share image; replace it with your own 1200×630 image any time.
