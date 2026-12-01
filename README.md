# nowirefees.com

Single-page campaign landing page for **NoWireFees.com** — zero international wire fees for US SMBs paying overseas contractors and vendors from their existing US bank.

## Deployment (GitHub Pages)

1. Push `index.html` and `CNAME` to `main`.
2. In GitHub repo **Settings → Pages**:
   - **Source:** Deploy from a branch → `main` / `/ (root)`.
   - **Custom domain:** `nowirefees.com` (auto-detected from `CNAME`).
   - Enable **Enforce HTTPS** once DNS propagates.
3. Point `nowirefees.com` DNS records at your registrar:
   - **A records** (`@`):
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **CNAME record** (`www`): `pushhandle.github.io`
