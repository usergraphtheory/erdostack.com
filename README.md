# erdostack.com

Source for [erdostack.com](https://erdostack.com), the landing page for
[erdostack](https://github.com/usergraphtheory/erdostack): graph skills for coding agents.

- `public/index.html` is the page. One file, fonts embedded, no build step.
- `public/og.png` is the social share image. The favicon files, `robots.txt` and `sitemap.xml` sit beside it.
- `public/_headers` sets a content security policy that blocks every third-party load.
- `wrangler.jsonc` deploys `public/` to Cloudflare Workers as static assets.

The page loads nothing from any other server. Its only extra request is its own favicon. If you find another, open an issue.

The skills live in [the main repository](https://github.com/usergraphtheory/erdostack), not here.
