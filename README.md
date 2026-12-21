# xlang-site

Static site served at https://xlang.in via GitHub Pages.

- `index.html`: xlang home page (hero, GubbiGo feature, app cards, about). Add a card per app.
- `app-ads.txt`: AdMob seller declaration. Must stay at the site root and be served as plain text.
- `CNAME`: custom domain. Do not delete.

## Deploy

1. Push to GitHub, then Settings > Pages > deploy from branch `main`, folder `/ (root)`.
2. Custom domain `xlang.in`; tick Enforce HTTPS once the certificate is issued.
3. Cloudflare DNS: four `A` records for `@` to 185.199.108.153, .109.153, .110.153, .111.153 (DNS only until HTTPS is issued).
4. Verify: `curl -i https://xlang.in/app-ads.txt` returns 200 with the `google.com, pub-…` line.
