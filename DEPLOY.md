# Edge Stack Static Tool Deployment (`pages.dev` / `netlify.app/drop` / `vercel.app`)

1. Deploy this folder via:
   - **Netlify Drop (`0 USD`, instant):** Drag the `edge-stack-site` folder onto `https://app.netlify.com/drop`
   - **Cloudflare Pages (`*.pages.dev`):** Upload folder directly inside Cloudflare Dashboard -> Workers & Pages -> Create -> Pages -> Direct Upload
2. Once you see your assigned URL (e.g. `https://uk-tv-speed-check.pages.dev`), replace `https://YOUR-SUBDOMAIN.pages.dev` inside `robots.txt` and `sitemap.xml` and re-upload.
3. **Mandatory Crawl-Budget Fix (`Dev.to` May 2026 insight):**
   - Verify the deployed `*.pages.dev` / `*.netlify.app` subdomain in **Google Search Console** + **Bing Webmaster Tools** and submit its `sitemap.xml`.
   - Link to this diagnostic tool from your **GitHub Repo**, **Google Site**, or **Fazier / Twelve Tools** submission (clean standalone utility URL — keeps third-party launch directory submissions crisp!).
