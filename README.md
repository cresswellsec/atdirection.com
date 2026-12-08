# atdirection.com

Static company site for At Direction, served by GitHub Pages.

- `index.html` – the whole site (no build step)
- `CNAME` – custom domain for GitHub Pages

## Publish

1. Push to `main`.
2. Repo **Settings → Pages**: Source = "Deploy from a branch", Branch = `main` / `/ (root)`.
3. At your domain registrar, add DNS records:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<owner>.github.io`
4. Back in **Settings → Pages**, tick **Enforce HTTPS** once the certificate is issued.
