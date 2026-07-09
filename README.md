# williamjruss.com

Personal one-page site for Will Russ. Plain HTML/CSS, no build step. Deployed with GitHub Pages behind the custom domain `williamjruss.com` (registered at Porkbun).

## Before deploying

- Replace the two `TODO-LINKEDIN-URL` placeholders in `index.html` (link row, footer, and the JSON-LD `sameAs` array) with the real LinkedIn profile URL.
- Review all copy.

## Deploy: GitHub Pages

1. Create a **public** GitHub repository named `williamjruss.com` under the `iamthewillruss` account (do not initialize it with a README).
2. Push this repo:
   ```
   git remote add origin https://github.com/iamthewillruss/williamjruss.com.git
   git push -u origin master
   ```
3. On GitHub: **Settings → Pages** → under "Build and deployment", set **Source: Deploy from a branch**, **Branch: `master`**, **Folder: `/ (root)`**. Save.
4. The `CNAME` file in the repo root already contains `williamjruss.com`; GitHub Pages will pick it up as the custom domain. If the Pages settings page shows an empty "Custom domain" field, enter `williamjruss.com` and save.

## DNS: Porkbun

In the Porkbun dashboard for `williamjruss.com`, add these records:

| Type  | Host  | Answer                    |
|-------|-------|---------------------------|
| A     | (apex / blank) | 185.199.108.153 |
| A     | (apex / blank) | 185.199.109.153 |
| A     | (apex / blank) | 185.199.110.153 |
| A     | (apex / blank) | 185.199.111.153 |
| CNAME | www   | iamthewillruss.github.io  |

Delete any conflicting default records Porkbun created on the apex (parked-page A/ALIAS records).

## HTTPS

Back in **Settings → Pages**, wait for the DNS check to pass and the TLS certificate to issue (minutes to ~1 hour), then check **Enforce HTTPS**.

## Verify

- `nslookup williamjruss.com` returns the four 185.199.10x.153 addresses.
- `nslookup www.williamjruss.com` resolves via `iamthewillruss.github.io`.
- https://williamjruss.com/ loads the page with a valid certificate; http:// redirects to https://.
- https://www.williamjruss.com/ redirects to the apex.
- The GitHub Pages settings page shows "Your site is live at https://williamjruss.com/" with a green DNS check.
